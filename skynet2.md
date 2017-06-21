
skynet 裸跑性能测试:
测试平台: h61 + 8G + g860
1.网关接受客户端测试: >3W/s 以上, 由于一台8G 的电脑只能装载3W lua vm (248KB) 左右, 而且需要两个skynet 来测试,
一个不停装载lua vm 做client, 一个不停装载luavm-srv 接待client, 实质3W/2=1.5W 左右的测试速度, 但是可以看得出,
即使是用lua 脚本写的网关, 性能瓶颈也不在这里...

2.luavm 装载速度: 在1333MHZ 的H61 内存中表现极烂, 2500/s 左右, 估计现式最快的内存也就只有4K/S 的装载速度,
当然是只装载, 不销毁的情况下, 如果加入lua vm 重用, 对网关的速度有一定影响, 但是重点问题应该是DDOS 攻击者或者CC 攻击者,
他们如果夹持这lua vm 就会导致重用池爆棚, 没有lua vm 可用, 然后直接拖跨服务器...重用池一定要有上线才行!!

3.lua vm 之间的消息传递:
+ 1.skynet.call()  阻塞  --即使阻塞也只是等待内存copy 的少量时间, 很快...
+ 2.skynet.send()  非阻塞

  两种lua vm 间消息传递的方式, 性能差别不大, skynet.send()稍微要高效一点...消耗其实差不多等于一个内存copy 多一点...
  具体也要看: 传递的消息大小+每条消息的基准消耗...速度大约也在>3/s 以上(短消息的情况下)

4.lua vm 在skynet 中销毁的速度很快, 跟lua vm 之间的消息传递的速度有得一拼...

5.socket.send() 的速度: 跟普通c socket->send 的速度相差不大, 性能随发送数据的缓冲区大小而变化...
  在skynet 里面有两个主要的库: skynet 和 socket 库...
  skynet 的本质是一个lua vm 进程消息分发机, socket 库是skynet 对lua vm socket 的重封装改造...适应skynet 服务器

6.skynet 监听socket lua vm 最终会将所有accept 事件映射到watchdog 上面, 但是此时还没有分配新的lua vm,
由于两个lua vm 之间是不可能传递已经连接client 的fd 的, 所以skynet 选择传递仅仅只是fd 和ip addr info,
然后watchdog 再将这些信息传入新的agent 中, 这样就可以在新的agent 发起accept 操作...
你要明白fd 都是系统下同一个inode 文件系统事件的话, 传递fd 并非没有不可能的, 因为其实fd 只是一个int,
只要inode 允许不同程序读取这个fd 的话, 这就成了...anyway, 一旦某个agent 启动了链接client 的操作, 
这个agent 就不能更换了, 因为已经握手的socket 是不能抛离这个进程的...

skynet 内部传递速度是每秒2w+, 那么算上转发的数据, 长度可能会很长, 所以其实每秒5K-1W 之间还是可以的,
在实际系统中还是可以应付的, 就怕内存不够...两倍的lua vm 导致的内存消耗是巨大的, 还没算临时数据消耗...
所以实际lua vm 开发时更应该注重性能优化, 但是这也是单点服务器所需要的了,,,单点在5以下或者优势都还是有的,
但是5个子服务器以上, 还是做个安全网关比较实际...

但是实际只是脱了裤子撒尿, 你完全可以将验证机制放在agent 里面就不用消耗转发和两倍的agent 内存了...
倒是一个agent 其实可以存活多个client fd, 只是一定程度上, 需要在watchdog 中提供支持,
做个索引, 使得每个fd 都与一个agent 绑定在一起, 然后通过fd 可以索引到agent, 同时agent resued pool
还需要做低上限配置, 最多占用system 一半的内存就是极限了, 当重用池满了就开始复用agent...
这个思路可以, 传递时agent fd + socket fd 就可以定位

同时业务处理的simpledb 也需要并行



skynet 目录下:

3rd/jemalloc -->内存管理器,jemalloc 是bsd 系统下的内存管理器,
				可能云风觉得这个内存管理器性能很好所以...
				但是skynet 是在ubuntu 系统环境下开发出来的, 你要明白...
				它对debian 的支持也很好

3rd/lua 	 -->skynet 里面的lua vm c 源代码, 这个lua vm 是被剪裁过的,
				skynet 已经帮我们剪裁到248kb 左右, 还是lua 5.3呢

3rd/lua-md5  -->

cservice	 -->lua file 目录service 所需的c so库--注意lua 所有api 都是靠
				装载so 库来获取c 接口实现的

example		 -->skynet 自带的一些lua 编程使用例子, 还带有一个proto.lua 模版
				虽然你还可以重新自定义通讯协议, 但是建议在proto.lua 的基础上再修改
				还有各种配置文件例子, client 例子等等
				同时example/config 同样表明了全局package.path 和package.cpath

log			 -->日志文件输出地, 方便我们存放日志文件, 但是你必须自建文件,
				并在example/config 里面配置好日志路径
				
luaclib		 -->目录lualib 所需的c so库--两大c so 库之一

lualib		 -->目录lualib 是skynet lua 编程的重点

lualib-src	 -->lualib so库的源代码

service		 -->所有被skynet.newservice() 的service 都应该放在这里,
				注意每个服务器都是一个lua vm 单进程服务

service-src	 -->service so库的源代码

skynet-src	 -->skynet 核心源代码--此处生成的so 库同样存放在luaclib 中

test		 -->

在skynet 中, 有一个叫monitor 的内部模块, 它会监测是否有服务可能陷入了死循环...工作原理是这样的:
每次处理一个服务的一个消息时, 都会在一个和服务相关的全局变量处自增1 ...而monitor 是一个独立线程, 
它每隔一小段时间(5 秒左右)都检测一下所有的工作线程, 看有没有长期没有自增的, 若有就认为其正在处理的消息可能陷入死循环了..
而发现这种异常情况后, skynet 能做的也仅仅是输出一行log...它无法从外部中断消息处理过程, 而死循环的服务, 将永久占据一个核心,
让系统整体性能下降, 采用skynet 的kill 指令是无法杀掉死循环的服务的...