1. 虚拟机 https://www.virtualbox.org/
2. Vagrant https://www.vagrantup.com/  
   
- 下载地址 https://developer.hashicorp.com/vagrant/downloads
- 镜像地址 https://app.vagrantup.com/boxes/search
- 初始化系统 vagrant init centos/7
- 启动系统 vagrant up
- 连接需要系统 vagrant ssh

3. 修改虚拟机固定ip
![image](https://github.com/user-attachments/assets/73087c57-956a-4a72-b14d-0132c3cd0998)

- ![查看虚拟机的IP]
- ![设置Vagrant的固定Ip,需要和虚拟机的IP在同一网段]
-  然后输入vagrant reload，重启虚拟机

4. 解决ssh连接之xshell软件远程连接主机无法通过password登录问题

- 修改远程控制系统的sudo vi /etc/ssh/sshd_config，
- 找到PasswordAuthentication项（一般在文件底部89行），按“i”按键进行文件编辑，将“no”修改为“yes”，
- 按“esc”按键，键入“:wq”，按下“Enter”键，保存成功。
- 重启ssh服务，终端输入命令：service sshd restart。
- 重新使用XShell进行连接即可使用密码。

5. 关机重启命令汇总

![image](https://github.com/user-attachments/assets/51347c0e-cc0f-4eb2-9570-975c6cb869e1)


6. mkdir 文件夹名 创建文件夹
   touch 文件名 创建文件
   vi 文件名 编辑文件
   编辑文件之后，不保存的命令 按下Esc，再输入【:q!】，需要保存的命令，Esc，再输入【:wq】或 强制保持【:wq!】
   cat 文件名 编辑之后查看文件

7. 指令
   df -h 查看磁盘空间使用情况
   free -h 查看系统内存和虚拟内存使用情况