**# ActiveMQ特性列表**

1.多种语言和协议编写客户端。语言: Java, C, C++, C#, Ruby, Perl, Python, PHP。应用协议: OpenWire,Stomp REST,WS Notification,XMPP,AMQP

2.完全支持JMS1.1和J2EE 1.4规范 (持久化,XA消息,事务)

3.对Spring的支持,ActiveMQ可以很容易内嵌到使用Spring的系统里面去,而且也支持Spring2.0的特性

4.通过了常见J2EE服务器(如 Geronimo,JBoss 4, GlassFish,WebLogic)的测试,其中通过JCA 1.5 resource adaptors的配置,可以让ActiveMQ可以自动的部署到任何兼容J2EE 1.4 商业服务器上

5.支持多种传送协议:in-VM,TCP,SSL,NIO,UDP,JGroups,JXTA

6.支持通过JDBC和journal提供高速的消息持久化

7.从设计上保证了高性能的集群,客户端-服务器,点对点

8.支持Ajax

9.支持与Axis的整合

10.可以很容易得调用内嵌JMS provider,进行测试

11.支持失效转移(failover)

**# 什么情况下使用ActiveMQ?**

多个项目之间集成 

(1) 跨平台 

(2) 多语言 

(3) 多项目

降低系统间模块的耦合度，解耦 

(1) 软件扩展性

系统前后端隔离 

(1) 前后端隔离，屏蔽高安全区
# REF
[MQ对比](https://mp.weixin.qq.com/s?__biz=MzAxNjk4ODE4OQ==&mid=2247485609&idx=1&sn=171e9e633f65f225eee2421ea5ba36fe&chksm=9bed29dbac9aa0cd919c9410ea43645c670d8d843fa765c77150691a7dc94d277986c74695b4&mpshare=1&scene=1&srcid=#rd)