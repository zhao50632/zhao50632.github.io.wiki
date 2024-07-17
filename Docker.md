1. Docker
镜像地址 https://hub.docker.com/
官方安装教程 https://docs.docker.com/engine/install/centos/
卸载旧版本 
```
sudo yum remove docker \
                  docker-client \
                  docker-client-latest \
                  docker-common \
                  docker-latest \
                  docker-latest-logrotate \
                  docker-logrotate \
                  docker-engine
```

 安装辅助工具`sudo yum install -y yum-utils`

 设置Docker安装源 
```
sudo yum-config-manager \
    --add-repo \
    https://download.docker.com/linux/centos/docker-ce.repo
```

安装Docker客户端
`sudo yum install docker-ce docker-ce-cli containerd.io docker-compose-plugin`

启动Docker `sudo systemctl start docker`

设置Docker开机自启动 `sudo systemctl enable docker`

设置镜像源 - todo

5. 使用Docker 安装Mysql
`sudo docker pull mysql:latest`
启动MySQL并设置mysql参数
`docker run -p 3306:3306 --name mysql803 -e MYSQL_ROOT_PASSWORD=123456 -d mysql:8.0.31 -v /mydata/mysql/log:/var/log/mysql -v /mydata/mysql/data:/var/lib/mysql -v /mydata/mysql/conf:/etc/mysql`
```
docker run -p 3306:3306 --name mysql \
-v /mydata/mysql/log:/var/log/mysql \
-v /mydata/mysql/data:/var/lib/mysql \
-v /mydata/mysql/conf:/etc/mysql \
-e MYSQL_ROOT_PASSWORD=123456 \
-d mysql:8.0.31
```

![image](https://github.com/user-attachments/assets/b1c93170-8ef7-497c-9a92-02e463125663)


6. 常用的Docker指令

-  `docker ps` 查看正在运行的Docker 
-  `docker images` 查看镜像 
-  `docker run` 运行镜像
-  `docker exec -it 服务id` 容器的交换模式
-  `docker start 1e560fca3906` 启动容器1e560fca3906
-  `docker stop 1e560fca3906` 停止容器1e560fca3906
-  `docker restart 1e560fca3906` 重启容器1e560fca3906
-  `docker rm -f 1e560fca3906` 删除容器1e560fca3906
-  `docker log -f 1e560fca3906` 查看log
-  `docker port 1e560fca3906` 查看端口
-  `docker top 1e560fca3906`  查看容器内部运行的进程
-  `docker inspect 1e560fca3906` 查看 Docker 的底层信息
-  `docker update rabbitmq --restart=always` 设置rabbitmq 随docker自动而自动启动

Docker核心功能
1、Docker是一个开源的容器引擎，可以使用它进行更快的打包、测试以及部署从而提高应用交付能力。Docker可将应用程序和基础设施层隔离，提高了系统的安全性。
2、dockerfile，类似于脚本文件，通过dockerfile内的指令来构建软件依赖、文件依赖、存储、设置等等，使用dockerfile可以快速构建一批docker镜像。
3、dockerfile实例详细信息：
	FROM 这个镜像的妈妈是谁?(指定基础镜像)
	MAINTAINER 告诉别人，谁负责养它? (指定维护者信息，可以没有)
	RUN 你想让它干啥 (在命令前面加上RUN即可)
	ADD添加宿主机的文件到容器内(COPY文件，会自动解压)
	COPY添加宿主机的文件到容器内(只COPY文件，能够保留源文件的元数据，如权限、访问时间等)
	WORKDIR 我是cd,目前切换 (设置当前工作目录)
	VOLUME 给它一个存放行李的地方 (设置卷，挂载主机目录)
	EXPOSE 它要打开的门是啥 (指定对外的端口)，在容器内暴露一个端口。 
	CMD 起飞！（指定容器启动后要干的事情）等同于命令行的直接操作，例如 CMD["cat"，"/etc/os-release"] 等同于 dockers run -it centos cat /etc/os-release

Docker常见问题和解决思路

1. 如何解决Docker容器出现“Out Of Memory”错误
解决方法：
a.检查服务器的内存占用情况，关闭不必要的进程。
b.重新调整Docker容器的内存限制，使其内存分配更合理。
c.检查服务器是否内存泄漏，尝试重启服务器以纠正问题。

2. docker-compose.yml文件无法启动
解决方法：
a.检查docker-compose.yml文件是否存在语法错误或者配置错误。
b.检查docker-compose.yml文件中定义的容器是否存在，以及容器是否未被正确构建和部署。
c.检查端口映射是否正确，以及容器之间的通信是否正常。

Dockerfile常见问题和解决思路

1. Dockerfile中没有指定端口映射，如何在容器中使用端口? 
 可以使用docker run时添加`--publish`参数，来实现容器端口和主机端口的映射。例如：docker run -p 8080:8080 image_name 
2. 如何在Dockerfile中指定容器启动时要执行的命令？ 
 当把应用作为镜像运行时，可以使用"CMD"或"ENTRYPOINT"指令来指定容器启动时要执行的命令。例如：CMD ["python", "app.py"]
3.Dockerfile编写优化：
	a.拉去镜像时如果可能最好添加版本号，因为默认会拉取最新版。
	b.在构建时使用外包命令需要先验证Docker内部是否存在这些命令，因为Docker并非完整的linux。
	c.避免整合多个服务到一个镜像，因为会导致dockerfile变得复杂和困难，多个服务的依赖会让构建速度变慢，不利于调试和维护。
	e.根据实际情况合理使用ADD和COPY,如果单纯的复制文件目录建议使用COPY
	f.可以将多个命令使用"&&"串联成一行形成融合命令，在构建镜像时缩小体积。
