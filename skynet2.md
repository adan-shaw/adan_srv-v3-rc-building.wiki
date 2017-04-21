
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