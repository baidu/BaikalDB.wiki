命令

```
`host=``'group.opera-e0-baikaldb-000-mix.FENGCHAO.all.serv'``port=``28282``user=``'root'``passwd=``'root'`  `tables=``32``table_size=``1000000``events=``0``time=``600``threads=``1024``requests=``1000000``interval=``10` `common_file=``"oltp_insert.lua"``storage_engine=``"rocksdb"` `../sysbench --auto-inc=off --create_secondary=``true` `--db-ps-mode=auto \`` ``--mysql-host=$host --mysql-port=$port --mysql-user=$user --mysql-password=$passwd \`` ``--mysql-storage-engine=$storage_engine --table_size=$table_size --tables=$tables \`` ``--percentile=``95` `--skip_trx=on --mysql-ignore-errors=``1022` `\`` ``--report-interval=$interval --events=$events --time=$time --threads=$threads --rand-type=uniform $common_file run`
```
