# Remote Compactin详设

# 背景

本地compaction是计算密集型操作包含大量的合并排序操作，会占用大量cpu，与此同时也会对磁盘进行读写， 因此也会占用磁盘io。当compaction的操作时间较长， 数据量较大时会出现读写延迟上涨，因此我们新增一个专用compaction集群，将本地compaction的计算操作offload到compaction集群，减少对读写的影响。

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/resources/Remote_Compactin_image_001.png)

# 整体流程

1. 当Store通过Schedule将compaction任务发送至Compaction Server

2. Compaction Server 在OpenAndCompact中通过DB::OpenAsSecondary，远程读store的rocksdb目录，加在manifest

3. Compaction Server 将compact完成的文件直接写到store中的tmp_rocksdb 目录中

4. 完成Compaction后返回请求

5. 请求发生错误、超时均退化为local compaction

# Store

#### 发送任务接口

```protobuf
service CompactionService {
    rpc do_compaction(RemoteCompactionRequest) returns (RemoteCompactionResponse);
}

message RemoteCompactionRequest {
  required bytes compaction_input_binary = 1;
  required string address         = 2; // ip:port
}

message RemoteCompactionResponse {
  required ErrCode errcode = 1; // 错误信息
  required bytes compaction_result_binary = 2;
}
```

#### Schedule和Wait实现

1. 通过doing_set, done_set, condition_value来保证当compaction请求返回Store时，对应的线程能被唤醒

2. store对compaction server 采用rr方式访问

```cpp
class CompactionService : public rocksdb::CompactionService {
public:
    class OnRPCDone : public google::protobuf::Closure {
    public:
        OnRPCDone(CompactionService* service, const std::string& job_id, pb::RemoteCompactionResponse* response)
            : service_(service), job_id_(job_id), response_(response) {}
    
        void Run() override {
            std::lock_guard<std::mutex> lock(service_->mutex_);
            // 将完成的任务从 doing_set 移到 done_set，并保存响应
            service_->doing_set.erase(job_id_);
            service_->done_set.insert(job_id_);
            service_->responses_[job_id_] = response_;
            service_->cv_.notify_all();  // 唤醒可能在等待的线程
            delete this;  // 回调完成后删除自身
        }
        
    private:
        CompactionService* service_;
        std::string job_id_;
        pb::RemoteCompactionResponse* response_;
    };

    CompactionServiceScheduleResponse Schedule(const CompactionServiceJobInfo& info,
                                             const std::string& compaction_service_input) override {
        std::string unique_id = Env::Default()->GenerateUniqueId();  
        {
            std::lock_guard<std::mutex> lock(mutex_);
            doing_set.insert(unique_id);
        }
        
        // 设置请求和回调
        pb::CompactionService_Stub stub;
        brpc::Controller cntl;
        pb::RemoteCompactionRequest request;
        auto* response = new pb::RemoteCompactionResponse();  // 动态分配 response
        
        request.set_job_id(unique_id);
        request.set_input(compaction_service_input);
        
        // 异步调用 RPC，并传入 OnRPCDone 回调
        stub(&channel).do_compaction(&cntl, &request, response, new OnRPCDone(this, unique_id, response));
        return CompactionServiceScheduleResponse(CompactionServiceJobStatus::kSuccess, unique_id);
    }

    CompactionServiceJobStatus Wait(const std::string& scheduled_job_id, std::string* result) override {
        ON_SCOPE_EXIT([this]() {
            done_set.erase(scheduled_job_id);
            delete responses_[scheduled_job_id];
            responses_.erase(scheduled_job_id);  // 清理已处理的响应
        }
    
        std::unique_lock<std::mutex> lock(mutex_);
        cv_.wait(lock, [this, &scheduled_job_id]() {
            return done_set.count(scheduled_job_id) > 0;
        });
        if (responses_[scheduled_job_id]->errcode() != pb::SUCCESS) {
            return CompactionServiceJobStatus::kUseLocal;
        }
   
        *result = responses_[scheduled_job_id]->compaction_result_binary();     
        return CompactionServiceJobStatus::kSuccess;
    }
private:
    std::map<std::string, std::string> doing_set;
    std::map<std::string, std::string> done_set;
    std::map<std::string, pb::RemoteCompactionResponse*> responses_;
    std::mutex mutex_;
    std::condition_variable cv_;
    baidu::rpc::Channel channel;
};
```

#### 触发Remote Compaction条件

L0数量和compaction bytes的关系

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/resources/Remote_Compactin%E8%AF%A6%E8%AE%BE_image_002.png)

所有input的文件大小

L0 input文件个数占比11.52%232.84%30.49%47.80%555.04%60.81%70.30%80.20%90.17%100.22%110.10%120.12%130.08%140.02%150.02%160.07%170.01%180.07%190.03%200.02%210.01%220.02%250.02%

compaction bytes和 compaction 时间的关系，时间单位为us, 基本 compaction bytes/ compaction time  =10 - 100 倍之间

![图片](https://raw.githubusercontent.com/wiki/baidu/BaikalDB/BaikalDB%E7%A0%94%E5%8F%91%E8%AE%BE%E8%AE%A1/resources/Remote_Compactin%E8%AF%A6%E8%AE%BE_image_003.png)

结论：触发remote compaction的条件为L0文件数 > 5

# Compaction Server

```cpp
class CompactionServer : public pb::CompactionService {
    virtual void do_compaction(google::protobuf::RpcController* controller,
                   const pb::RemoteCompactionRequest* request,
                   pb::RemoteCompactionResponse* response,
                   google::protobuf::Closure* done) {
        options_override.env = rocksdb::NewCompositeEnv(std::make_shared<RocksdbFileSystemWrapper>(true, true)); // 添加一个参数来表示是不是compaction
        Status s = DB::OpenAndCompact(options, db_path_, db_path_ + "/" + scheduled_job_id,
                               request->compaction_input_binary(), response->mutable_compaction_result_binary(), options_override);
        return;
    }
}
```

# 文件系统

通过CompactionExtFileSystem在Compaction Server中注册文件系统

通过CompactionExtFileReader 通过rpc远程读取需要compaction的文件

通过CompactionExtFileWriter 将compaction得到的文件通过rpc远程写入

```cpp
class CompactionExtFileSystem : public ExtFileSystem {
    explicit CompactionExtFileSystem(std::string ip) : _ip(ip) {}
    virtual int open_reader(const std::string& full_name, std::shared_ptr<ExtFileReader>* reader) override;
    virtual int close_reader(std::shared_ptr<FileReader> file_reader) override;
    virtual std::shared_ptr<FileWriter> open_writer(const std::string& path, bool is_create) override;
    virtual int close_writer(std::shared_ptr<FileWriter> file_writer) override;
    virtual int create(const std::string& full_name) override;
    ...
}

class CompactionExtFileReader : public ExtFileReader {
    virtual int64_t read(char* buf, uint32_t count, uint32_t offset, bool* eof) override;
    virtual bool close() override;
}

class CompactionExtFileWriter : public ExtFileWriter {
    virtual int64_t append(const char* buf, uint32_t count) override;
    virtual int64_t tell() override;
    virtual bool sync() override;
    virtual bool close() override;
}
```

#### 读写文件rpc接口

```protobuf

service StoreService {
  rpc query_compaction_file(CompactionFileRequest) returns (CompactionFileResponse);
}

enum CompactionOpType {
    OP_COMPACTION_READ = 1;
    OP_COMPACTION_WRITE = 2;
    OP_COMPACTION_MKDIR = 3;
}

message CompactionFileRequest {
  required CompactionOpType op_type = 1;
  required string file_path = 2; // 文件路径
  optional uint64 offset = 3; // 文件的偏移量
  optional uint32 count = 4; // 需要读/写的字节数
}

message CompactionFileResponse {
  required CompactionErrCode errcode = 1; // 错误信息
  optional bytes data = 2;
}
```

#### Store实现本地文件读写

```cpp
class Store : public pb::StoreService {
public:
    void query_compaction_file(google::protobuf::RpcController* controller,
                          const pb::CompactionFileRequest* request,
                          pb::CompactionFileResponse* batch_response,
                          google::protobuf::Closure* done) override {
        switch (request->op_type()) {
            case OP_COMPACTION_READ:
                return read_compaction_file(request, response);
            case OP_COMPACTION_WRITE:
                return write_compaction_file(request, response);
            case OP_COMPACTION_MKDIR:
                return mkdir_compaction_file(request, response);
            default:
                response->set_errcode(ErrCode::INVALID_OP_TYPE);
        }
    }
private:
    void read_compaction_file(const CompactionFileRequest* request,
                                     CompactionFileResponse* response) {
        butil::FilePath file_path(request->file_path());
        butil::File file(file_path, butil::File::FLAG_OPEN | butil::File::FLAG_READ);
    
        if (!file.IsValid()) {
            response->set_errcode(FILE_NOT_FOUND);
            return;
        }
    
        int64_t offset = request->offset();
        int size = request->count();
        std::vector<char> buffer(size);
    
        int bytes_read = file.Read(offset, buffer.data(), size);
        if (bytes_read < 0) {
            response->set_errcode(READ_ERROR);
            return;
        }
    
        response->set_errcode(SUCCESS);
        response->set_data(buffer.data(), bytes_read);
        return;
    }

    void write_compaction_file(const CompactionFileRequest* request,
                               CompactionFileResponse* response) {
        butil::FilePath file_path(request->file_path());
        // 打开文件以进行读写操作，必须存在。
        butil::File file(file_path, butil::File::FLAG_OPEN | butil::File::FLAG_READ | butil::File::FLAG_WRITE);
    
        if (!file.IsValid()) {
            response->set_errcode(FILE_NOT_FOUND);
            return;
        }
    
        int64_t offset = request->offset();
        const std::string& data = request->data();
        int size = data.size();
    
        int bytes_written = file.Write(offset, data.data(), size);
        if (bytes_written < 0 || bytes_written != size) {
            response->set_errcode(WRITE_ERROR);
            return;
        }
    
        response->set_errcode(SUCCESS);
        return;
    }

    void mkdir_compaction_file(const CompactionFileRequest* request,
                                      CompactionFileResponse* response) {
        butil::FilePath output_path(request->file_path());
        if (!butil::DirectoryExists(output_path)) {
            if (!butil::CreateDirectory(output_path)) {
                DB_FATAL("FATAL create output_path fail.");
                return;
            }
        }
    }
};

```

# 参考

