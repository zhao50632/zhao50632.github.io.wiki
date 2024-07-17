1. Docker 安装 `docker pull rabbitmq:management`

运行
`docker run -d --name rabbitmg -p 5671:5671 -p 5672:5672 -p 4369:4369 -p 25672:25672 -p 15671:15671 -p 15672:15672 rabbitmq:management`

- 4369,25672(Erlang发现&集群端口)
- 5672,5671(AMQP端口)
- 15672(web管理后台端口)
- 61613,61614(STOMP协议端口)
- 1883,8883(MQTT协议端口)

设置随docker自动而自动启动 `docker update rabbitmq --restart=always`

2. 官方网站：https://www.rabbitmq.com/networking.html

3. 后台管理IP+15672,默认登录信息为guest

4. SpringBoot整合RabbitMQ：

-      使用注解@EnableRabbit来声明开启RabbitMQ
-      使用注解@RabbitListener来声明监听消费消息
-      使用RabbitTemplate来进行消息的发送
5.  消息队列可靠投递

     **发送端** -定制RabbitTemplate

    1、服务收到消息就回调
        1、`spring.rabbitmq.publisher-confirms=true`
        2、设置确认回调ConfirmCalLback

    2、消息正确抵达队列进行回调
        1、
```
           spring.rabbitmq.publisher-returns=true
           spring.rabbitmq.template.mandatory=true
```

        2、设置确认回调ReturnCalLback

      **消费端确认**  (保证每个消息被正确消费，ACK机制。此时才可以broker删除这个消息)。

    1、默认是自动确认的，只要消息接收到，客户端会自动确认，服务端就会移除这个消息
      问题，我们收到很多消息，自动回复给服务器ack，只有一个消息处理成功，宕机了。发生消息丢
      消费者手动确认模式:`spring.rabbitmq.listener.simple.acknowledge-mode=manual`
      只要我们没有明确告诉MQ，货物被签收。没有Ack，消息就一直是unacked状态。即使Consumer宕机。消息不会丢失，会重新变为Ready,
    
    2、如何签收:

        channel.basicAck(deliveryTag,false);签收;业务成功完成就应该签收

        channel.basicNack(deliveryTag,false,true);拒签;业务失败，就拒签

 **RabbitMQ核心概念** 

 **Message** 

消息，消息是不具名的，它由消息头和消息体组成
消息头，包括routing-key（路由键）、priority（相对于其他消息的优先权）、delivery-mode（指出该消息可能需要持久性存储）等

 **Publisher** 

消息的生产者，也是一个向交换器发布消息的客户端应用程序

 **Exchange** 

交换器，将生产者消息路由给服务器中的队列
类型有direct(默认)，fanout，topic，和headers。具有不同转发策略

 **Queue** 

消息队列，保存消息直到发送给消费者

 **Binding** 

绑定，用于消息队列和交换器之间的关联

 **Connection** 

网络连接，比如一个 TCP 连接

 **Consumer** 

消息的消费者，表示一个从消息队列中取得消息的客户端应用程序

 **Virtual Host** 

虚拟主机，表示一批交换器、消息队列和相关对象。
vhost 是 AMQP 概念的基础，必须在连接时指定
RabbitMQ 默认的 vhost 是 /

 **Broker** 

消息队列服务器实体

 **RabbitMQ运行机制** 
消息路由：AMQP 中增加了 Exchange 和 Binding 的角色， Binding 决定交换器的消息应该发送到那个队列

Exchange 类型：

direct
对点模式，消息中的路由键（routing key）如果和 Binding 中的 binding 的 key 完全一致， 交换器就将消息发到对应的队列中。

fanout
广播模式，每个发到 fanout 类型交换器的消息都会分到所有绑定的队列上去

topic
将路由键和某个模式进行匹配，此时队列需要绑定到一个模式上。它将路由键和绑定键的字符串切分成单词，这些单词之间用点隔开。
识别通配符： #匹配 0 个或多个单词， *匹配一个单词

 **RabbitMQ消息确认机制**  - 可靠到达

![输入图片说明](../imgs/ack.png)

- ConfirmCallback

消息只要被 broker 接收到就会执行 confirmCallback，如果 cluster 模式，需要所有 broker 接收到才会调用 confirmCallback

被 broker 接收到只能表示 message 已经到达服务器，并不能保证消息一定会被投递到目标 queue 里，所以需要用到接下来的 returnCallback

- ReturnCallback

confirm 模式只能保证消息到达 broker，不能保证消息准确投递到目标 queue 里。在有些模式业务场景下，我们需要保证消息一定要投递到目标 queue 里，此时就需要用到 return 退回模式

- Ack消息确认机制

消费者获取到消息，成功处理，可以回复 Ack 给 Broker
basic.ack用于肯定确认：broker 将移除此消息
basic.nack用于否定确认：可以指定 beoker 是否丢弃此消息，可以批量
basic.reject用于否定确认，同上，但不能批量
默认消息被消费者收到后是自动确认的，即消息会从 queue 中移除
消费者收到消息，默认自动ack，但是如果无法确定此消息是否被成功处理，我们可以开启手动ack模式
消息处理成功，ack()，接受下一条消息，此消息broker就会移除
消息处理失败，nack()/reject() 重新发送给其他人进行处理，或者容错处理后ack
消息一直没有调用ack/nack方法，brocker认为此消息正在被处理，不会投递给别人，此时客户端断开，消息不会被broker移除，会投递给别人

![输入图片说明](../imgs/abbitMQ%E6%B6%88%E6%81%AF%E7%A1%AE%E8%AE%A4%E6%9C%BA%E5%88%B6.png)

 **RabbitMQ实现延迟队列** 

定义：延迟队列存储的对象肯定是对应的延时消息；所谓"延时消息"是指当消息被发送以后，并不想让消费者立即拿到消息，而是等待指定时间后，消费者才拿到这个消息进行消费。

实现：RabbitMQ可以通过设置队列的TTL和 死信路由 实现延迟队列

- TTL：

RabbitMQ 可以针对 Queue 设置x-expires或者针对 Message 设置x-message-ttl，来控制消息的生存时间；如果超时(两者同时设置以最先到期的时间为准)，则消息变为 Dead Letter(死信)

- 死信路由 DLX：

RabbitMQ 的 Queue 可以配置x-dead-letter-exchange和x-dead-letter-routing-key（可选）两个参数，如果队列内出现了 Dead Letter，则按照这两个参数重新路由转发到指定的队列。

x-dead-letter-exchange：出现dead letter之后将 Dead Letter 重新发送到指定 exchange

x-dead-letter-routing-key：出现dead letter之后将 Dead Letter 重新按照指定的 routing-key 发送
