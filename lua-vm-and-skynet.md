首先声明: skynet 里面没有独立的真实线程, 这样也会干扰skynet 最大限度使用cpu 的能力, 
skynet.call 要消耗一个内存copy, 而且skynet.call 是阻塞的, skynet.send 是异步的要比skynet.call 高效,
让agent lua vm 和各个lua vm 之间任务平摊, 并且减少skynet.call 的使用, 才是skynet 高效之路, 不需要读源码...



1.lua vm 是单线且独立的进程(脚本都是单进程的), 由于效率问题, 不可能将lua vm 做得跟系统进程间通讯一样, 
在进程中附加一个任务队列, 然后不间断检索队列消息, 中断, 执行任务等等, 这样也是没有意义的...

2.skynet 完全屏蔽底层, 各个lua vm 之间公平共享example/config 里面配置的默认8 条线程, 
skynet 里面所有的lua vm 实质是没有真实线程的, 只是一个内存块而已, 具体通过获取CPU 时间片来执行任务...
这就会有问题, 数不清的agent 服务和部分关键服务如: simpledb, 消息派发,redisdb,mysql 等在抢时间片, 
虽然我没有真实感受过这种公平抢夺带来的优势, 但感觉此时关键线程会陷入一点延迟中,
所以使用skynet 必须要以agent 为业务对象主体, 将所有agent 相同的部分, 都让agent 自己承担,
尽最大限度将任务留给agent 操作, 做到任务平摊, 防止某个关键lua vm 产生任务积压..
ps:skynet 没有操作真实线程的自由, 要提高CPU 利用率只能给每个lua vm 都施压, 均衡平摊任务量, 
而且霸王lua vm 内存回收也会很有问题, 容易造成溢出...
最后就是各个lua vm 之间尽量不要通讯, 以不通信为荣, 毕竟通讯要消耗两个以上的内存copy(write or read )
另外设计模式不要以将业务数据寄放在redis 为中心, 这样的系统效率很低, redis 可以保存快照数据,
但是绝对不是一个好的公共cache db, cache != 所有临时数据都往cache db 中扔

3.skynet 底层监听, 也是epoll, 基于linux inode 的文件系统, 这意味着skynet 里面所有的socket 操作都只是对linux socket 库的重包装,
然后调用skynet 核心模块的功能如: skynet.call, skynet.newservice 等, skynet 的本质只是一个消息分发, 线程调度, 植入lua vm 的程序 
实质这些功能都是skynet 封装好的核心代码接口...linux inode 的fd 事件可以延迟, 但不会被丢弃, 其实就和C 一样的

4.skynet 面对冲击的颓境: 由于skynet 是基于lua vm 进行功能操作的, 也就是所有C so 都是经过lua vm 来调配调用, 
这就会有问题: skynet 里面的lua vm 有248kb, 虽然已经被精简过, 但是一个8G 的机器最大容纳量也就1.5W-3W 个lua vm 左右,
skynet每次accept client 都要用agent lua vm, 消耗实在是太大...agent pool 虽然有上限防止服务器内存崩溃, 
但是当恶性用户长期霸占agent 不放,agent poor 就会快速被抢占用光, 再无agent 可分配...解决方法如下：
*1.寻求物理层或者低层C 的支持, 对网关进行改造, 验证通过之后(该验证模块还得提供数据转发功能)才分配agent, 
不可以将skynet 暴露出外网or 变相暴露(验证通过后转到其它端口, 别人会直接攻击skynet 所在的端口的, 换汤不换药)...
要将skynet 收入内网, 然后做个C 程序负责验证和转发数据, 这样的解决办法是彻底的
*2.利用一小部分agent 做小验证机, 验证通过就令该agent 变成数据转发机(但是仅仅是调用skynet.call or skynet.send 这样的内存copy 转发), 
这样做的目的是利用一半的skynet 机器做验证机,转发机, 再内部转发消息到业务机上面, 这样就会损失一半的lua vm, 但是可以不用自己写网关,
适合单节点型的服务器, 或者你不想编写网关, 只想拿来就用skynet, 这种模式比较适合, 而且由于转发机是通过skynet.send or skynet.call 
来转发数据的, 效率要比socket 高, 安全型网关转发一般只能是内网转发, 速度不快但是胜在容量大, skynet 这样做容量小但是高速,
但是最终的问题就是抢占了skynet.call or skynet.send 等核心功能, 势必会令skynet 的性能总体下降, 
所以你在业务层应该尽量少用skynet.call or skynet.send 发送内部消息, 以切实提高其效率


5.DNS 优化实质就是ping ip + 验证端口的程序, 通过验证后说明到达这个ip + 端口没有问题, 可以直接连接...
用程序的方法减少DNS 解析, 尽量直接链接到服务器的验证端口, 如果用DNS(HTTP 域名解析服务器-全球统一的or 国内统一)解析出的IP, 
那么就要先连接DNS 服务器解析出IP 地址和端口, 再根据获取的数据重新连接对方的IP 和端口上
DNS 优化实质是先测试哪个网络ping 顺畅, 再直接连接, 减少DNS 的使用, 最后不行再两种方法都试试, 谁连上了用谁


6.关于skynet 能否使用原生的coroutine 库?? 不能, 但是skynet.fork 本身就是coroutine 库, 被skynet 修改过的coroutine 库, 
调用原生的coroutine 库会令当前skynet 中的lua vm 崩溃, 所有coroutine 库的实现skynet 都已经集成了对应的版本, 你可以拿来就用, 
但是你要记住skynet 的lua vm 是一个被改造过的lua vm, 跟原生的lua vm 有一定差别...
skynet 本质上只是一个消息分发器, 以服务为单位, 给每个服务一个独立的id, 可以从任意服务向另一个服务发送消息...

这样就是skynet 里面根本就没有自有调度的真实线程, 只有伪造线程-协程, 而且lua vm 本身就已经被伪造取代了, 
协程已经被伪造取代了两次...但是skynet 里面是允许使用collectgarbage 的, 你可以显示调用collectgarbage 清除一些缓存...
skynet 保留lua vm collectgarbage 的全部功能

http://blog.codingnow.com/2015/12/skynet_coroutine.html -- 你可以参考一下这篇文章

另外一片分析skynet 服务的本质与缺陷的好文: http://blog.csdn.net/mycwq/article/details/47379277

关于skynet lua vm 之间数据共享实现的好文: http://blog.codingnow.com/2012/07/dev_note_24.html

http://blog.codingnow.com/2017/03/skynet_cluster.html#more



7.skynet 里面支持skynet.uniqueservice("protoloader") 创建唯一服务...
skynet.uniqueservice("protoloader")  唯一服务貌似没有什么特点， 也并没有全局性, 
只是有些时候watchdog 有些时候也需要几个, 没有什么必要一定要skynet.uniqueservice("protoloader")

8.skynet 的正确用法是: 全局装载协议的唯一lua vm, 如果你不需要skynet 默认的通讯协议, 你可以不装载这个协议, 
自定义一个新的...唯一服务建议不要怎样用, 其实唯一服务貌似并没有什么特别的权限...

9.强大的skynet 重设计, 增加宕机通知, 服务的安全性检测, 自检...例子http://blog.csdn.net/yangxuan0261/article/details/52079150

10.lua vm collectgarbage() 这样的无参数collectgarbage() 操作, 实际是默认执行collect...
实验: local aa=100;print(collectgarbage("count"));collectgarbage();print(collectgarbage("count"));
实际可以看到lua vm 使用的内存下跌了...表明collectgarbage() = collectgarbage(collect)...还有collectgarbage 调用基本是不消耗lua vm 内存的, 只消耗一点点...很少

11.lua vm 也有重用功能, 不过要将废弃变量显式的 value = nil 才会加速重用, 否则, 就算你强硬调用collectgarbage() 回收一下垃圾, 你也捞不到多少垃圾...
lua vm 垃圾回收机制只会回收块内存, 不会回收number, 但是如table,char 等都是以块内存的形式存在, lua vm 中所有字符串都是块内存的方式存放

测试:
local aa={1,1,1,1,1,1};print(collectgarbage("count"));aa=nil;local bb = {1,1,1,1,1,1};print(collectgarbage("count")); 
对比:
local aa={1,1,1,1,1,1};print(collectgarbage("count"));local bb = {1,1,1,1,1,1};print(collectgarbage("count")); 


12.skynet 网关在lua 部分有3 部分:gateserver.lua..gate.lua..watchdog.lua...watchdog.lua 之前都是socket 操作, 
gate.lua 是一个转中者, gateserver.lua 是实际操作socketdrive 的网关把手...watchdog.lua 是分配agent 的manager, 
做ip black list 可以在gate.lua or gateserver.lua 部分下手...