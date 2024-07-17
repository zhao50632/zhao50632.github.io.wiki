使用Spring Session+Radis来解决分布式Session一致性问题的具体操作：
1. pom.xml里面增加

```
<!--Spring session data redis-->
<dependency>
	<groupId>org.springframework.session</groupId>
	<artifactId>spring-session-data-redis</artifactId>
	<!--<version>2.1.4.RELEASE</version>-->
</dependency>
```

2. application.yml里面增加 Redis连接信息

3. 在主类上面增加 `@EnableRedisHttpSession`注解 来开启Spring Session
设置session失效时间，`@EnableRedisHttpSession(maxInactiveIntervalInSeconds=1000)`,这里的时间单位是秒

4. 
```
HttpSession session;
   sesssion.setAttribute("key","value");  //设置

   String keyValue = (String)sesssion.getAttribute("key");  //获取
```

5. 注意点：因为涉及对象类型数据传输到redis,故需要实现序列化接口，否则会报错。