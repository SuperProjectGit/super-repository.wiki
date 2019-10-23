Netty是一个高性能、异步事件驱动的NIO框架，提供了对TCP、UDP和文件传输的支持，作为一个异步NIO框架，Netty的所有IO操作都是异步非阻塞的，通过Future-Listener机制，用户可以方便的主动获取或者通过通知机制获得IO操作结果。

作为当前最流行的NIO框架，Netty在互联网领域、大数据分布式计算领域、游戏行业、通信行业等获得了广泛的应用，一些业界著名的开源组件也基于Netty构建，比如RPC框架、zookeeper等。
# Reactor模型
Netty中的Reactor模型主要由多路复用器(Acceptor)、事件分发器(Dispatcher)、事件处理器(Handler)组成，可以分为三种。
## 单线程模型
所有I/O操作都由一个线程完成，即多路复用、事件分发和处理都是在一个Reactor线程上完成的。
![](https://upload-images.jianshu.io/upload_images/2184951-67e4d230991bbd84.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/597)

对于一些小容量应用场景，可以使用单线程模型。但是对于高负载、大并发的应用却不合适，主要原因如下：
* 一个线程同时处理成百上千的链路，性能上无法支撑，即便CPU负荷达到100%，也无法满足海量消息的编码、解码、读取和发送；
* 当负载过重后，处理速度将变慢，这会导致大量客户端连接超时，超时之后往往会进行重发，最终会导致大量消息积压和处理超时，成为系统的性能瓶颈；
* 一旦单线程意外跑飞，或者进入死循环，会导致整个系统通信模块不可用，不能接收和处理外部消息，造成节点故障，可靠性不高。
## 多线程模型
为了解决单线程模型存在的一些问题，演化而来的Reactor线程模型。
![](https://upload-images.jianshu.io/upload_images/2184951-069b2818fa205975.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/672)

多线程模型的特点：
* 有专门一个Acceptor线程用于监听服务端，接收客户端的TCP连接请求；
* 网络IO的读写操作由一个NIO线程池负责，线程池可以采用标准的JDK线程池实现，包含一个任务队列和N个可用的线程，由这些NIO线程负责消息的读取、解码、编码和发送；
* 一个NIO线程可以同时处理多条链路，但是一个链路只能对应一个NIO线程，防止发生并发操作问题。

在绝大多数场景下，Reactor多线程模型都可以满足性能需求；但是，在极特殊应用场景中，一个NIO线程负责监听和处理所有的客户端连接可能会存在性能问题。例如百万客户端并发连接，或者服务端需要对客户端的握手消息进行安全认证，认证本身非常损耗性能。在这类场景下，单独一个Acceptor线程可能会存在性能不足问题，为了解决性能问题，产生了第三种Reactor线程模型-主从Reactor多线程模型。
## 主从多线程模型
采用多个reactor，每个reactor都在自己单独的线程里执行。如果是多核，则可以同时响应多个客户端的请求，一旦链路建立成功就将链路注册到负责I/O读写的SubReactor线程池上。
![](https://upload-images.jianshu.io/upload_images/2184951-7af88a4ac1742965.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/556)

事实上，Netty的线程模型并非固定不变，在启动辅助类中创建不同的EventLoopGroup实例并通过适当的参数配置，就可以支持上述三种Reactor线程模型。正是因为Netty对Reactor线程模型的支持提供了灵活的定制能力，所以可以满足不同业务场景的性能需求。

[NIO原理](https://blog.csdn.net/charjay_lin/article/details/81810922)

[IO模型](https://www.cnblogs.com/crazymakercircle/p/10225159.html)

[NIO](https://www.jianshu.com/p/5742c8cebf36)

[彻底搞懂NIO效率高的原理](https://mp.weixin.qq.com/s?__biz=MzUyNzgyNzAwNg==&mid=2247483929&idx=1&sn=ed536aee5ac7f898fc5e640785769fd4&scene=21#wechat_redirect)

[NIO效率高的原理之零拷贝与直接内存映射](https://mp.weixin.qq.com/s?__biz=MzUyNzgyNzAwNg==&mid=2247483933&idx=1&sn=d9776b9efe054b30523adbe60cb7524a&chksm=fa78eb4ccd0f625aaf68b5fadcbc8dffd2f191307b311de2cf3345fb2f6f29238749af7158af&mpshare=1&scene=1&srcid=0922hif4g8rJ2aoPrx3kwkpf&sharer_sharetime=1569121618979&sharer_shareid=ad69fa600a071305b0ce81c8c79fa74e#rd)

[tech leader](https://mp.weixin.qq.com/s?__biz=MjM5NTg2NTU0Ng==&mid=2656605642&idx=2&sn=f6c471ec001c8dbc8dfc69870d541349&chksm=bd5dc36f8a2a4a794f17066884e4a6ee113dc5fb26948b53cf1578b44f35aca7ab0e08845bf5&mpshare=1&scene=1&srcid=&sharer_sharetime=1571791055528&sharer_shareid=ad69fa600a071305b0ce81c8c79fa74e#rd)