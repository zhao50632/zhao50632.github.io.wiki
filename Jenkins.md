https://www.bilibili.com/video/BV1bS4y1471A?p=23&vd_source=87953672d0f24a89b08ac6ee2352ee60

1. 安装 https://pkg.jenkins.io/redhat-stable/

  按顺序执行下面的命令：

-   sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo --no-check-certificate
-   如果提示-bash: wget: command not found。使用命令：yum -y install wget
-   sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io.key
-   如果没有安装Java需要先进行安装。yum install fontconfig java-11-openjdk
-   yum install jenkins  执行之后输入y进行确认。

2. 修改默认端口 

- vi /etc/sysconfig/jenkins
- 找到JENKINS_PORT=8080 按“i”键进行编辑，改完之后按“esc”键，并输入“:wq”+“Enter”键进行保存并关闭

- 修改之后可以使用如下命令进行重启
    - service jenkins start
    - service jenkins stop
    - service jenkins restart
=========================================================================================================

3.Jenkins配置Git下载代码 1 499 833 986

- 在Jenkins插件管理中心安装git插件。
- 要有自己的git库地址，以及访问权限帐号。
- 执行git下载的任务的电脑，（需要安装git客户端 yum install git）。

4.Jenkins配置Maven编译代码
- 在Jenkins插件管理中心安装maven插件。
- 安装maven客户端 yum install maven。
- 需要设置下国内镜像源，以加快构建速度。
- 解决Maven打包时java版本不一致问题：使用自己下载的Maven而不是Jeninks自带的，然后进配置
  ![输入图片说明](../imgs/fixMavenIssue.png)

5.Jenkins配置Publish Over SSH将打好的包发布到运行服务器上
- 在Jenkins插件管理中心安装Publish Over SSH插件。
- 插件安装之后，在系统管理-系统配置里面会出现Publish Over SSH的相关配置
  ![输入图片说明](../imgs/Publish%20SSH%20setting.png)
![输入图片说明](../imgs/sshpushConfigSystem.png)
Remote Directory加上 / ,如果不写就只能在用户目录下了 …/退不出来
- 在Job的配置里面找到 ‘构建后操作’ , 点击‘增加构建后操作’选择‘Send build artifacts over SSH’。   
![输入图片说明](../imgs/packagesshpushsetting.png)

异常解决：
1. Failed to start Jenkins Continuous Integration Server.
配置jdk 位置 修改 /usr/lib/systemd/system/jenkins.service
-# The Java home directory. When left empty, JENKINS_JAVA_CMD and PATH are consulted.
Environment="JAVA_HOME=/usr/local/jdk"

2. 

打包完整的过程参考https://www.jb51.net/article/237384.htm 

Shell
before build package:

echo "start copy package to /usr/games"
cp /var/lib/jenkins/workspace/JMTEST/target/*.jar  /usr/games/emms.jar
cd /usr/games
nohup java -jar emms.jar &

Jenkins发布到Docker的三种方式

![输入图片说明](../imgs/Jenkins2Docker.png)
![输入图片说明](../imgs/Jenkins2Docker3.png)

Jenkins集成SonarQube实现代码审查

1.整合大体步骤
![输入图片说明](../imgs/Jenkins+Sonar.png)
a. 搜索并安装SonarQube Scanner插件
b. 在系统管理-全局工具配置里面找到SonarQube Scanner，点击新增‘SonarQube Scanner’选择最新版![输入图片说明](../imgs/config-tool-add%20sonarqube.png)
c. 在系统管理-配置管理里面-SonarQube installations addSoner
这里的凭证需要在sonerqube里面生成好，是一个字符串,然后在Jenkins里面添加一个凭证。
![输入图片说明](../imgs/SonerGenerateToken.png)
![输入图片说明](../imgs/config-sys-soner.png)
d. 使用需要编写脚本

```
# must be unique in a given SonarQube instance
sonar.projectKey=emms
# this is the name and version displayed in the SonarQube Ul. Was mandatory prior to SonarQube 6.1
sonar.projectName=emms
sonar.projectVersion=1.0
# Path is relative to the sonar-project.properties file. Replace "T" by "" on Windows.
# This property is optional if sonar.modules is set.
sonar.sources=.
sonar.exclusions=**/test/"*,*"/target/"
sonar.java.source=1.8
sonar.java.target=1.8
# Encoding of the source code. Default is default system encoding
sonar.sourceEncoding=UTF-8
sonar.java.binaries=target/classes
```

  ![输入图片说明](../imgs/using%20soner%20scan%20set.png)


![输入图片说明](../imgs/jenkins-svnimage.png)
package -Dmaven.test.skip=true

![输入图片说明](../imgs/jenkins4svn-1image.png)
![输入图片说明](../imgs/jenkins4svn-2image.png)

- target/*.war
- target/
- /usr/apache-tomcat-11.0.0-M4/webapps
- rm -rf /usr/apache-tomcat-11.0.0-M4/webapps/*
- /usr/apache-tomcat-11.0.0-M4/bin/startup.sh


![输入图片说明](../imgs/jenkins.sh_imgimage.png)

pid=`ps -ef | grep java | awk '{printf $2}'` 这里需要注意=后面的是``是键盘1左边的键而不是单引号

```
#!/bin/bash
#
#
echo 'start clean up webapps'

rm -rf /usr/apache-tomcat-11.0.0-M4/webapps/*

pid=`ps -ef | grep java | awk '{printf $2}'`
tomcat_pid=$(ps -ef | grep tomcat | grep -v grep | awk '{print $2}')
JBoss_pid=$(ps -ef | grep jboss | grep -v grep | awk '{print $2}')
echo $pid 

kill -9 $pin
```


```
#!/bin/bash
 # 定义JBoss的安装目录
JBOSS_HOME=/opt/jboss
 # 启动JBoss服务器并输出日志到文件
nohup $JBOSS_HOME/bin/standalone.sh >/dev/null 2>&1 &
 # 等待一段时间以确保服务器启动
sleep 60
 # 检查服务器是否正在运行
if ps -ef | grep -v grep | grep $JBOSS_HOME > /dev/null
then
    echo "JBoss has been started."
else
    echo "JBoss failed to start."
fi

```
