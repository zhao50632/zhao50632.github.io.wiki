下载解压，注意JDK版本新版需要openjdk11及以上

1. 必须使用sonar而不能使用系统root用户，否则启动时会报错

- `useradd sonar` //sonar文件夹 
- `cd /mydata/sonarqube`
- `chown -R sonar:sonar sonarqube`

2. 修改配置文件设置数据库连接信息，因为SonarQube需要保持扫描信息到DB
`vi sonar.properties`

```
sonar.jdbc.username=root
sonar.jdbc.password=123456
sonar.jdbc.url=jdbc:postgresql://localhost/sonarqube?currentSchema=public
```
默认初始化账号和密码
```
sonar.login=admin
sonar.password=admin
```

3. 使用sonar用户启动
`su sonar ./sonar.sh start`

4. 查看日志， 日志路径 /mydata/sonarqube/logs

![输入图片说明](../imgs/JenkinsWithSonarQube.png)



解决配置问题：
1. max virtual memory areas vm.max_map_count [65530] is too low, increase to at least [262144]

解决方法：

切换到root用户

执行命令：

sysctl -w vm.max_map_count=262144

查看结果：

sysctl -a|grep vm.max_map_count

显示：

vm.max_map_count = 262144

上述方法修改之后，如果重启虚拟机将失效，所以：

解决办法：

在   /etc/sysctl.conf文件最后添加一行

vm.max_map_count=262144

即可永久修改

2. Elasticsearch启动问题：max number of threads [XXX] for user [XX] is too low, increase to at least [4096]

解决方法：

修改配置文件/etc/security/limits.d/20-nproc.conf
增加 *  hard nproc 4096

然后重启服务器, 最终实现修改。

3. Elasticsearch启动问题:max file descriptors [4096] for elasticsearch process is too low, increase to at least [65536]

解决方法
修改配置文件 /etc/security/limits.conf
下面这行代码就添加到这个配置文件的末尾就好

```
*                soft    nofile          65536
*                hard    nofile          65536
```
