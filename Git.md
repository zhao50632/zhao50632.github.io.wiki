配置SSH免密登录
1. ssh-keygen -t rsa -C "xxx@xxx.com" ,之后连续回车3次
2. 将生成的密钥SSH KEY配置到Git，将.pub文件文件内容粘贴到SSH公钥
3. 使用 ssh-T git@gitee.com 测试是否成功



