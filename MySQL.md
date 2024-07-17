mysql集群

1、学习了常见的集群方式,

-     a. mysql 主主复制管理器 MYSQl-MMM(Master-Master Replication Manager for MySQL)
-     b. mysql 主主复制管理器 MYSQL-MHA(Master High Availability)
-     c. InnoDB Cluster


2、主从配置

   
```
Master 配置文件内容
    server_id=1			#指定集群id
    log-bin=mysql-bin	     #打开二进制日志功能
    read-only=0       		#关闭只读,可读可写
    binlog-do-db=data_base_name	#指定mysql的binlog日志记录哪个db
    
    replicate-ignore-db=mysql  #用来设置不需要同步的库,此处指定的mysql系统库
    replicate-ignore-db=sys
    replicate-ignore-db=information_schema
    replicate-ignore-db=performance_schema
```


slaver 配置文件内容

```
    server_id=2                  #注意此处id不能与主节点相同
    log-bin=mysql-bin
    read-only=1
    binlog-do-db=data_base_name #需要进行主从同步的DB
    
    replicate-ignore-db=mysql  #用来设置不需要同步的库,此处指定的mysql系统库
    replicate-ignore-db=sys
    replicate-ignore-db=information_schema
    replicate-ignore-db=performance_schema
```


3、主从同步授权
#主机授权
`grant all privileges on *.* to 'root'@'%' identified by 'root' with grant option;`
#刷新权限

```
flush privileges;
GRANT REPLICATION SLAVE ON *.* to 'backup'@'%' identified by '123456';
```

backup为账号名,123456为账号密码

#从机授权
`grant all privileges on *.* to 'root'@'%' identified by 'root' with grant option;`
#刷新权限
`flush privileges;`
设置主库连接
`change master to master_host='192.168.157.128',master_user='backup',master_password='123456',master_log_file='mysql-bin.000001',master_log_pos=0,master_port=3307;`
参数说明
master_host:主节点虚拟机ip
master_user:用于连接主机的集群账号
master_password:用于连接主机的集群密码
master_log_file必须与3.3.4.3的File字段一致,Position不用一致后面会自动同步

`start slave;` #启用主从同步
`show slave status` #查看从库状态

4、mysql主从配置总结
主从数据库在自己配置文件中声明需要同步哪个数据库， 忽略哪个数据库等信息。并且 server-id 不能一样。
主库授权某个账号密码来同步自己的数据。
从库使用这个账号密码连接主库来同步数据。

 **ShardingSphere-Proxy**进行数据分片、读写分离、数据加密、影子库等功能，并且能够叠加使用 
https://shardingsphere.apache.org/document/current/cn/user-manual/shardingsphere-proxy/startup/bin/