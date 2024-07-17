https://docs.spring.io/spring-cloud-gateway/docs/current/reference/html/#gateway-starter

微服务API 网关
一、学习了微服务API 网关的基本知识，在微服务架构中，API Gateway 作为整体架构的重要组件，它抽象了微服务中都需要的公共功能。
二、学习了微服务API 网关常用功能，包括客户端负载均衡，服务自动熔断，灰度发布，统一认证，限流流控，日志统计等丰富的功能，帮助我们解决很多 API 管理难题。
三、学习了Spring Cloud Gateway 核心概念:
 1、路由。路由是网关最基础的部分，路由信息有一个 ID、一个目的 URL、一组断言和一组Filter 组成。如果断言路由为真，则说明请求的 URL 和配置匹配
 2、断言。Java8 中的断言函数。Spring Cloud Gateway 中的断言函数输入类型是 Spring5.0 框架中的 ServerWebExchange。Spring Cloud Gateway 中的断言函数允许开发者去定义匹配来自于 http request 中的任何信息，比如请求头和参数等。
 3、过滤器。一个标准的 Spring webFilter。Spring cloud gateway 中的 filter 分为两种类型的Filter，分别是 Gateway Filter 和 Global Filter。过滤器 Filter 将会对请求和响应进行修改处理
四、具体使用
1、创建网关项目，引入网关

```
<dependency>
<groupId>org.springframework.cloud</groupId>
<artifactId>spring-cloud-starter-gateway</artifactId>
</dependency>
```

2、编写网关配置文件

```
spring:
cloud:
gateway:
routes: - id: add_request_parameter_route
uri: https://example.org
predicates: - Query=baz
filters: - AddRequestParameter=foo, ba
```
