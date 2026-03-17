

编译参数：
增加：

CXXFLAGS('-fsanitize=address -fno-var-tracking ')
LDFLAGS('-lasan -static-libasan')

删除：

CXXFLAGS('-DBAIDU_RPC_ENABLE_CPU_PROFILER -DBAIDU_RPC_ENABLE_HEAP_PROFILER -DBAIKAL_TCMALLOC)

CONFIGS('baidu/third-party/tcmalloc@tcmalloc_V2.7.0.7_GCC820_4U3_K3_GEN_PD_BL@git_tag', Libraries('lib/libtcmalloc_and_profiler.a'))




运行方式：

export ASAN_OPTIONS="disable_coredump=0:unmap_shadow_on_exit=1:abort_on_error=1:halt_on_error=0:use_sigaltstack=1:verbosity=0:handle_segv=1:allow_user_segv_handler=1:detect_leaks=0:detect_stack_use_after_return=1:log_path=./asanlog"

LD_PRELOAD=/opt/compiler/gcc-12/lib64/[libasan.so](http://libasan.so) ./bin/baikaldb &




资料：

[AddressSanitizer](https://github.com/apache/brpc/blob/0565d8d2c7a1cde87e94aa222fe4946e6f20c358/docs/cn/sanitizers.md)




[https://github.com/google/sanitizers](https://github.com/google/sanitizers)