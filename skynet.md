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