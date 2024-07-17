整合SpringCache简化缓存开发

- 1、引入依赖 spring-boot-starter-cache、 spring-boot-starter-data-redis
- 2、写配置

 (1)、自动配置了哪些 CacheAuroConfiguration会导入 RedisCacheConfiguration 自动配好了缓存管理器RedisCacheManager
 (2)、配置使用redis作为缓存   spring.cache.type=redis

在主类上面加 @EnableCaching 开启缓存功能 

@Cacheable: Triggers cache population. 触发将数据保存到缓存的操作
@CacheEvict: Triggers cache eviction. 触发将数据从缓存删除的操作 
@CachePut: Updates the cache without interfering with the method execution. 不影响方法执行更新缓存
@Caching: Regroups multiple cache operations to be applied on a method. 合以上多个操作
@CacheConfig: Shares some common cache-related settings at class-level. 在类级别共享缓存的相同配置


1. 每一个需要缓存的数据我们都来指定要放到那个名字的缓存。[缓存的分区(按照业务类型分)]
2. @Cacheable{("fcategory")}代表当前方法的结果需要缓存，如果缓存中有，方法不用调用。如果缓存中没有，会调用方法，最后将方法的结果放入缓存。
3. 默认行为
    1)、如果缓存中有，方法不用调用。
    2)、key默认自动生成，缓存的名字::SimpLeKey [](自主生成的key值)
    3)、缓存的value的值。默认使用jdk序列化机制，将序列化后的数据存到redis
    4)、默认ttl时间 -1

自定义
1、指定生成的缓存使用的kay:value 属性指定，接受一个spEL. SpEL的详细https://docs,spring.io/spring/docs/5.1,12.RELEASE/spring-framework-referenc.
2、指定缓存的数据的存活时间: 配置文件中修改ttl
3、将教据保存为json格式


 **缓存数据一致性-解决方案** 

无论是双写模式还是失效模式，都会导致缓存的不一致问题。即多个实例同时更新会出事。怎么办?。

- 1、如果是用户维度数据(订单数据、用户数据)，这种并发几率非常小，不用考虑这个问题，缓存数据加上过期时间，每隔一段时间触发读的主动更新即可。
- 2、如果是菜单，商品介绍等基础数据，也可以去使用canal订阅binlog的方式。(Canal，阿里的开源框架，将自己伪装成数据集副本，数据库有变动就会更新自己)
- 3、缓存数据+过期时间也足够解决大部分业务对于缓存的要求。
- 4、通过加锁保证并发读写，写写的时候按顺序排好队。读读无所谓。所以适合使用读写锁。 (业务不关心脏数据，允许临时脏数据可忽略)。
![image](https://github.com/user-attachments/assets/c372f1f7-fc5f-4ac7-b126-b16c8342fbd1)


总结:

- 我们能放入缓存的数据本就不应该是实时性、一致性要求超高的。所以缓存数据的时候加上过期时问保证每天拿到当前最新数据即可。
- 我们不应该过度设计，增加系统的复杂性。
- 遇到实时性、一致性要求高的数据，就应该查数据库，即使慢点。
![image](https://github.com/user-attachments/assets/5aa6532d-ccaf-4835-99eb-a0316fe248da)
