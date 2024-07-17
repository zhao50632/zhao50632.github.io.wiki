Redis 界面工具 

-       免费平替 https://gitee.com/qishibo/AnotherRedisDesktopManager/releases
-       Redis Desktop Manager官网下载：https://redisdesktop.com/download https://pan.baidu.com/s/15xVRpCT8mkP2uT8PoBHT3g 提取码：v727

Docker-Redis:

- `docker pull redis`  安装Redis
- `docker run -p 6379:6379 --name redis -d redis` 运行Redis
- `docker exec -it 1b153 redis-cli` 运行Redis 客户端

1. 空结果缓存:解决缓存穿透
2. 设置过期时间(加随机值):解决缓存雪崩
3. 加锁:解决缓存击穿

