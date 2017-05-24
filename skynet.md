skynet 使用的经验:

1.skynet 里面是一个client 一个agent;
加上lua require 的性质, 其实就是直接装载file 数据, 以内存块的方式直接加入内存中, 且固定返回一个table 指针的性质,
同一个lua 虚拟机下, 装载同一个file, 装载N 次, 内存地址还是不会变...会自动重用的, 
1、require会搜索目录加载文件
2、require会判断是否文件已经加载避免重复加载同一文件
ps: 但是搜索和判断是否已经加载, 也需要消耗一点CPU 时间吧...

但是应用到skynet 里面, 你直接打印每个agent require skynet 的内存指针地址, 它却不是同一个文件!! 
因为很简单, 每一个agent 都是一个新的lua 虚拟机,这么想的话, 
每个agent 都必须装载一个skynet 核心是必须的, lua 虚拟机本来就是空白一片, 什么skynet 接口都没有,
不require skynet 怎么能行? 

但是正因为agent 里面都是一个新的lua 虚拟机, 所以才会有: 加载同一个文件不会是共享的, 不会是同一片内存, 同一个指针,
言外之意就是: skynet 的agent 里面, 装载require 多少file 自个去衡量, 能砍就砍！！

实验数据很简单: 在skynet 框架里面, 找到agent.lua->agent.start() 函数, 直接加入打印内存指针的语句即可
--agent 启动函数
skynet.start(function()
	skynet.dispatch("lua", function(_,_, command, ...)
		local f = CMD[command]
		skynet.ret(skynet.pack(f(...)))
	end)
	print("test point address")
	print(skynet)
end)

lua 虚拟机require 装载性能测试:
test_file:
local t = {1,2,3,4,5,6,7,8,9,10}
return t

test:
local t1 = require "test_file"
local t2 = require "test_file"
local t3 = require "test_file"
print(t1)--直接打印出table 的内存指针-->即内存地址
print(t2)
print(t3)--查看table 指针地址是否相同, 验证同一lua 虚拟机里面装载同一个file 的内存地址是否正确

2.杂项

--1.skynet.sleep(1) = 0.01ms ,skynet 的消息队列的实现并非普通进程间的消息; 

--2.而是通过线程间临界区访问同一块内存伪造的消息机制, 其实只是方便OOP 程序员开发而设计的.

--3.proto.lua 里面备注用# 号, 由于协议装载的方式问题, 关于proto.lua 的消息序号, 消息名, 消息类型等信息,
client 和server 双方都应该保持一直...

--4.skynet.error() 打印命令, 前缀只是附加时间信息, 还是比一般的print() 要好

--5.skynet.newservice(name,...) 实质是启动一个snlua 虚拟机去跑lua服务的逻辑, 当然agent 也是通过skynet.newservice()启动的,
但是像simpledb.lua 这样的skynet.newservice(), 服务器内部其实只有一个lua 虚拟机, 然后所有agent 共享这个simpledb,
通过skynet.call() 发送伪进程间消息进行通信...当然你必须先skynet.register "SIMPLEDB" 注册消息, 
才能调用skunet.call() 给这个服务发送消息

skynet.newservice() 服务snlua启动后执行的第一个lua文件里面的主逻辑必定是skynet.start(start_func)，由此开始运行lua服务的逻辑
start_func() 是当前lua 服务的初始化函数,也是当前服务的第一个协程的函数...
之后在收到非response 消息时, dispatch_message 会创建更多的协程来做逻辑...
而调用skynet.start(start_func) 的主线程会调度上述这些协程(yield),,,
但是一般情况下, 服务snlua 虚拟机还是不会创建协程来跑消息的...

--6.dispatch_message每处理完mq中的一个消息都要遍历并执行消息处理过程中fork而没运行的新协程(遍历fork_queue并coroutine.resume())
对于收到的每个非response(prototype!=skynet.PTYPE_RESPONSE)消息启动一个新协程X，
用该协程来运行协议类型对应的dispatch函数来处理消息

对于收到的每个response消息，根据session从session_id_coroutine取出协程并恢复执行...
协程X运行业务逻辑时可能会“对其他服务做请求并等待结果”或者“睡眠几秒”,
这时协程X用yield抛出“CALL”/“SLEEP”等返回值并挂起, 主线程根据yield抛出的值对协程做不同处理

--7.lua 虚拟机协程--lua 虚拟机都是单线程序, 言外之意就是lua 永远只有一条线程...真实的多线程必须创建多个lua 虚拟机,
而且只能是进程间通讯(PS: 但是skynet 内部实现了一些快捷的手段, 当然lua 虚拟机也被改造成snlua 虚拟机, 
估计就是提高了消息传递的效率...提高多进程通信的能力, 但是又保留了消息机制的便捷性, 方便业务开发)

回到主题上, 协程其实只是一个伪线程, 就一内存块, lua 虚拟机内部实现了全局调控模块, 在单线程内虚拟出了多线程(这种技术
的实现在单核CPU 时代经常用到的, 以前没有多核CPU 的时候, 多线程都是通过类似的手段虚拟出来的, 但是并不代表这是Inter
的超线程技术, 虽然同为一个线程虚拟出多个线程的技术, 但是Inter 那是物理层虚拟出伪线程, 而lua 虚拟机的伪线程是建立在
系统之上的, 并不是机械上面伪造出来的多线程, 机械物理层伪造出来的多线程, 能欺骗系统, lua 虚拟机的伪线程在系统里面pid 
还是一样的, 只是业务开发者觉得它是多线程了而已)
另外: skynet.fork() 是实际只是一个协程, 由于skynet 改造了lua vm, 你不能用lua vm 原生的协程库, 需要用协程请skynet.fork()

--8.lua 虚拟机剪裁问题: 其实一般不必担心这种情况, 你可以会想到用luajit 虚拟机来加快虚拟机载入速度, 但是事实上skynet 
已经帮你剪过了, luajit-2.0.4 原生编译出来有436kb, 而skyent 里面编译出来的lua 只有248kb, 所以其实这种问题还是不需要担心的...
当然你还可以在skynet 的基础上再剪裁···因为lua 虚拟机的大小就是载入大小... 

--9.skynet 里面的服务都是用snlua 来跑的, 包括main.lua, watchdog.lua ... 一切一切都是用snlua 来跑的, 
LAUNCH snlua <service_name>...
这样就会有: 所有服务器都是单机snlua 虚拟机的情况出现, 他们是怎样通信的? skynet 里面的消息机制??

**1.如果好像操作系统一样, 给每个线程提供一个mission queue, 然后定期去检查mission queue 的情况, 当有消息到来时,
触发消息时间中断, 消息任务函数结束后才返回, 这样方式相信操作系统层面本身就有, 不需要特别设计, 
但是skynet 说过它的消息机制不是直接引用操作系统进程间消息通讯机制的..

**2.不过我实在不了解skynet 详细的多服务snlua 机之间是如何实现消息通信的...有时间或许去了解一下进程消息通讯也不错,
虽然速度和消耗会比临界区慢, 但是胜在异步...不过实际应用中, 由于内存速度快的原因, 一般情况下临界区使用率要高,
除非这个任务耗时很长, 这样占用锁比较长的话, 实在只能用进程消息了...

--10.将数据报模块直接嵌入agent.lua, 将房间管理嵌入simpledb, 将online_table 独立出一个全局变量file 中, 
然后每个agent 和simple 共享这个file 的指针-->不要用重包含, 请直接飞指针...这样就可以在agent.lua 和simpledb.lua
中共享online_table, 然后每个agent 均衡分配任务, 房间任务统一有simpledb 管理, 虽然同样是繁忙但是合理...这样就可以
充分利用skynet 架构均衡分配时间片的优点了...
这样想是错误的！！跨lua vm 你觉得可以飞指针？？ 同一个lua vm 中才能飞指针！！come on man, 进程间不能传递指针, 内存越界

--11.skynet 里面的proto.lua 装载的时候实质是以协议编号-code为key,协议主题又是另外一个table 的一个hash 映射结构组成的,
基于lua table 性质的模块, 所以其协议索引性能实质就是hash 索引性能... proto.lua 协议写法: 应该是分立的.struct # proto.code,
这样分开一层一层比较快, 然后首个协议结构体.package 不能省...

--12.proto.c2s or proto.s2c 实质只是一个字符串, 你可以随意拆分, 然后好像字符串操作一样拼接起来, 但是最终只需要调用一次: proto.c2s = sprotoparser.parse(ptextc2s, nil) ... 注册一次即可, ptextc2s 为你最终合成的字符串...sprotoparser.parse
是将字符串压入注册机...

--13.为什么要用这么多skynet.call ??? 如果失败了直接死锁,,,其实skynet.send 很不错, 失败就丢失一次操作而已, 核心操作应该要做一个操作定时器才是, 不行, 高性能是不可能做定时器的, 但是问题其实send 是纯异步的话, 简直不知道什么时候才能获取到返回... ​​​​所以其实这个问题还是很根本的: 你需要同步操作还是异步操作的问题, 这只是一个业务机, 不会那么复杂 

--14.skynet 编译make linux 出错很多程度上是因为 3rd/jemalloc 模块出错, 建议用skynet 官网github 下载一个全新的skynet, 然后取出3rd 模块整个复制粘贴到你的项目里面, 这样就能make linux 了... 

--15.如果skynet 在interface 接口上面没有收到消息, 并且直接socket close 的话, 多半是因为协议定义错误, 序号对不上or 协议根本没有加载, 或者是interface 根本没有导进agent 里面(这个可以用自调用table.function) 里面测试...每次分配agent 的时候就会知道interface 是否已经加载了...