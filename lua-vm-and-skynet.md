--**
首先声明: skynet 里面没有独立的真实线程, 这样也会干扰skynet 最大限度使用cpu 的能力, skynet.call 要消耗一个内存copy, 
而且skynet.call 是阻塞的, skynet.send 是异步的要比skynet.call 高效,
让agent lua vm 和各个lua vm 之间任务平摊, 并且减少skynet.call 的使用, 才是skynet 高效之路, 不需要读源码...
--**


1.lua vm 虚拟私有栈是lua vm 对外通讯的关键, 由于lua vm 是单线且独立的进程(可视作进程), 但是由于效率问题, 我们不可能在lua vm 里面附加一个队列然后不间断检索队列消息, 然后中断等等, 做得跟系统进程通信一样, 这样也是没有意义的...通过lua vm 虚拟私有栈, 切入数据, 做到类似共享内存一样的东西, 虽然速度会比临界区低很多, 但是其实已经算可以了.skynet 框架的最大特点之一就是打穿了各个lua vm 之间的数据通信问题, 通过一句skynet.call() 就可以向其他lua vm 传递数据, 其底层实现就是向对方的lua vm 虚拟私有栈中切入数据...

2.skynet 第二个特点就是: 完全屏蔽底层, 各个lua vm 之间公平共享example/config 里面配置的默认8 条线程, skynet 里面的lua vm 实质是没有真实线程的, 只是一个内存块而已, 具体通过获取CPU 时间片来执行任务...这就会有问题, 数不清的agent 服务和部分关键服务如: callback, dispatch mag, listen, 等也在抢时间片, 虽然我没有真实感受过这种公平抢夺带来的优势, 但是感觉此时关键线程会陷入一点延迟中, 例如: 如果多个业务逻辑都放在了simpledb 中, 就会有业务逻辑处理慢的问题, 虽然socket io 还是在庞大的agent 里面做的, 但是具体业务算法结果, 全部都在simpledb 中的话, simpledb 获取时间片的机会也会很低...当agent 数量很多, 基数很大时, 这就会出现问题...

3.skynet 底层监听, 也是epoll, 基于linux inode 的文件系统, 这意味着socket 监听, socket 关闭, 虽然是封装在gate.lua 文件上面, 但是gate.lua 文件也是包含了skynet.lua file, 然后调用skynet 核心模块的功能如: skynet.call, skynet.newservice 等, 实质这些功能都是skynet 封装好的核心代码接口...gate.lua 上面用的也是这些接口搭建起来的网关, 实质只是简单调用集成C 接口...所以其实网关也变成了lua vm 需要公平等待cpu 时间片...但是由于linux inode 的缘故, socket 网络事件仍然不会被丢弃, 只是获取时间片较慢的话, 读取时间可能会稍有延迟...

4.skynet 面对冲击的颓境: 由于skynet gate,agent 都是基于lua vm 进行工作的, 就连服务器与客户端建立链接或者都需要媒介lua vm 来做这样的事, 这就会有问题： 例如别人发空链接过来, 直接诱导你的agent lua vm 工作, 消耗你的agent lua vm, 要知道skynet 里面的lua vm 也有248kb, 数量一大后果不堪设想, 这样就会导致每次accept client 都要用agent 的话, 消耗实在是太大...如果设置了agent pool 上限防止服务器内存崩溃, 但是当agent pool 被快速抢占用光之后, 真正的用户不能进来这也是问题...解决方法如下：
*1.寻求物理层或者低层C 的支持, 对网管进行改造, 严重通过之后, 该验证模块还得提供数据转发功能, 绝对不可以又将skynet 暴露出外网...
   将skynet 收入内网, 然后做个C 程序负责验证和转发数据, 这样的解决办法是彻底高效的, 当然在skynet 中这样还得给lua vm 切入数据, 这种方法变成了高效的数据通信是一个问题...
*2.利用agent 做小验证, 验证通过就令agent 变成转发机, 将发起新的agent newservice 并用新的table 存储真实的在线用户, 同时也在验证机上面加入黑名单功能, 这样做服务器可能会有一半的内存和性能其实是在转发上面的, 这样影响更多的是CPU 时间片竞争的问题了...由于lua vm 是独立的伪进程, 所以其实lua vm 之间也是难以互相通信的, 除了用skynet.call 将数据切入对方的虚拟栈内, 还能通过外部的力量如redis, 但是实际redis 也会被做行了skynet.newservice(redis) ,这样的模式, 是真实的异步架构, redis service 和skynet.call 实质都差不多, 只是redis service 这个服务还得多一个操作就是读取redis 结果...异步的根据是redis service 也有自己的lua vm 虚拟栈, 提交完skynet.call 之后就可以麻烦离开, 真阻塞模型...

5.DNS 优化实质就是ping ip + 验证端口的程序, 通过验证后说明到达这个ip 没有问题, 才在port 中分配功能模块,用程序的方法减少DNS 解析, 尽量直接链接字符服务器的验证端口, 最好不要用HTTP 域名解析的出的IP, 解析域名速度最优的直接链接上来, 开始跑业务...
DNS ip/port 不一样是 营运状态的ip/port, 只要ip 能ping 到说明网络没有问题, 问题在其他地方...

将skynet 隐藏在幕后需要C 做转发机器,
将skynet 暴露出来可以考虑用一些agent 做小验证

6.关于skynet 能否使用原生的coroutine 库?? 不能, 但是skynet.fork 本身就是coroutine 库, 被skynet 修改过的coroutine 库, 调用原生的coroutine 库会令当前skynet 中的lua vm 崩溃, 所有coroutine 库的实现skynet 都已经集成了对应的版本, 你可以拿来就用, 但是你要记住skynet 的lua vm 是一个被改造过的lua vm, 跟原生的lua vm 有一定差别...
skynet 本质上只是一个消息分发器, 以服务为单位, 给每个服务一个独立的id, 可以从任意服务向另一个服务发送消息...

这样就是skynet 里面根本就没有自有调度的真实线程， 只有伪造线程-协程, 而且lua vm 本身就已经被伪造取代了, 协程已经被伪造取代了两次...但是skynet 里面是允许使用collectgarbage 的, 你可以显示调用collectgarbage 清除一些缓存...skynet 保留lua vm collectgarbage 的全部功能

http://blog.codingnow.com/2015/12/skynet_coroutine.html -- 你可以参考一下这篇文章

另外一片分析skynet 服务的本质与缺陷的好文: http://blog.csdn.net/mycwq/article/details/47379277

关于skynet lua vm 之间数据共享实现的好文: http://blog.codingnow.com/2012/07/dev_note_24.html

http://blog.codingnow.com/2017/03/skynet_cluster.html#more



7.skynet 里面支持skynet.uniqueservice("protoloader") 创建唯一服务...
skynet.uniqueservice("protoloader")  唯一服务貌似没有什么特点， 也并没有全局性, 只是有些时候watchdog 有些时候也需要几个, 没有什么必要一定要skynet.uniqueservice("protoloader")

8.skynet 的正确用法是: 必须在agent 里面插入一定量的操作, 因为每个client 都是agent ,你不在agent 里面插入足够多的操作, 就会制造出全局挤压的lua vm 出来, 而且问题是这个单一的lua vm 可能需要等上很旧才会占用一次时间片, skynet 里面讲究操作均衡, 而且skynet 没有操作真实线程的自由, 要提高CPU 利用率只能给每个lua vm 都施压, 一起均衡工作总比挤压出来的霸王lua vm 要强, 而且霸王lua vm 内存回收也会很有问题, 容易造成溢出...各种慢操作, 如慢回调, 房间创建和销毁, 这些可以整理在一个lua vm 里面, 作为一个全局的lua vm 来使用...还有就是全局快操作尽量单开, 单独一个全局快lua vm, 这样可以令每个lua vm 均匀使用时间片, 均匀获取时间片...最后就是各个lua vm 之间尽量不要通讯, 以不通信为荣, 毕竟通讯要消耗两个以上的内存copy(write or read ) 还有一点点的逻辑消耗...所以通信的消耗也是要考虑的...但是像redis, mysql 这样的lua vm 就必须得通信了, 因为db connect 只有一个, 尽量将db lua vm 单开, 就不要做其它的操作了...

全局装载协议的唯一lua vm, 如果你不需要skynet 默认的通讯协议, 你可以不装载这个协议, 自定义一个新的...唯一服务建议不要怎样用, 其实唯一服务貌似并没有什么特别的权限...


9.强大的skynet 重设计, 增加宕机通知, 服务的安全性检测, 自检...例子http://blog.csdn.net/yangxuan0261/article/details/52079150

10.lua vm collectgarbage() 这样的无参数collectgarbage() 操作, 实际是默认执行collect...
实验: local aa=100;print(collectgarbage("count"));collectgarbage();print(collectgarbage("count"));
实际可以看到lua vm 使用的内存下跌了...表明collectgarbage() = collectgarbage(collect)...还有collectgarbage 调用基本是不消耗lua vm 内存的, 只消耗一点点...很少

11.lua vm 也有重用功能, 不过要将废弃变量显式的 value = nil 才会加速重用, 否则, 就算你强硬调用collectgarbage() 回收一下垃圾, 你也捞不到多少垃圾...

测试:
local aa={1,1,1,1,1,1};print(collectgarbage("count"));aa=nil;local bb = {1,1,1,1,1,1};print(collectgarbage("count")); 
对比:
local aa={1,1,1,1,1,1};print(collectgarbage("count"));local bb = {1,1,1,1,1,1};print(collectgarbage("count")); 

12.skynet.call--带参数传递的调用函数方式...skynet.send--不带参数直接调用函数指针..都是跨lua vm 操作的...
skynet 内部传递数据的速度还行, 应该是内存植入的方式来做的, skynet socket 互交的性能还可以, 网关也行, 具体问题就在装载lua vm 的时候, max 值只有2~4K/s 左右...skynet 的本质就是一个消息派发机?? 所以其消息派发功能应该是比较强大的, 我指的是lua vm 中的消息派发, 所以现在问题就是: 防止消息频繁派发和lua vm 性能使用不均匀...

13.skynet 网关在lua 部分有3 部分:gateserver.lua..gate.lua..watchdog.lua...watchdog.lua 之前都是socket 操作, gate.lua 是一个转中者, gateserver.lua 是实际操作socketdrive 的网关把手...watchdog.lua 是分配agent 的manager, 做ip black list 可以在gate.lua or gateserver.lua 部分下手...