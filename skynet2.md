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