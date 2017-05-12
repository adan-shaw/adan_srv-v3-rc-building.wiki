1.skynet 的本质就是一个消息分发机, skynet 的核心环节或者就是将epoll IO 事件驱动映射进lua vm 里面, 再自建一个高效的消息分发系统,
从而完全屏蔽底层, 让业务飞起来的感觉...所以, 了解skynet proto 的开始, 会是一个转接点...

skynet 的协议注册分为两种: 

1.内部协议注册 skynet.start( function() end)，skynet.start() 只是一个skynet.newservice() 的启动函数, 也可以说是
skynet.newservice() 的入口...而根据lua 的内嵌函数性质, function() end 也只是一个内嵌函数而已, 那么通常在内部服务中,
skynet.newservice() 也是需要解析CMD 协议的(实质是api table), 那么有: 
skynet.dispatch("lua", function(session, address, ...) end)
这又是一个内嵌函数, session = 消息序号-proto_code, address = 发起的agent内存地址, cmd = api 接口  
--内部注册服务时, 前两个都是直接_,_, 空注的...
skynet.dispatch() 实质是一个协议解析载体, 复杂不停接受消息(屏蔽skynet 内部消息的传输原理)

最后在function(session, address, ...) end 内嵌函数里面, local f = assert(command[string.upper(cmd)]) 
负责找出函数api point, 而skynet.ret(skynet.pack(f(...))) 则负责调用它...

在这里面, string.upper(cmd) 是将字符串转化为api point 的过程, 令其在table command 中获取对应的api point,
然后返回给local f...然后再用skynet.ret 去执行这个function, 但是skynet.ret 不负责数据打包, 所以你还需要调用skynet 
自带的数据打包函数skynet.pack() 将函数内存指针和实参都打包在一起, 再推入skynet 的调用api skynet.ret() 中

注意: skynet.dispatch("lua",...) lua 表示其协议解析载体 的编程语言, lua 是最高效的, 但可能python 也可以...
另外重新提及一下skynet.call and skynet.send 这两个同步or 异步消息发送函数, call 是同步阻塞, send 是异步非阻塞,
而且, skynet.call("service_name", "lua", "command_api", value_1, value_2...) 这样的调用模式是固定的...

2.外部协议注册函数: skynet.redister_protocol()... 其原理跟skynet.start() 差不多, 都是一个消息的载体, 
但是skynet.redister_protocol() 面向的是proto.lua, 是更详细的协议设计. 其形参格局再不是函数形参数据, 
而是统一化的格式proto.lua, 再从注册者本身的table REQUEST 中转出(skynet.call 转出)or 直接处理...这样的格局,
中间多了一个proto.lua, 如果是内部调用command api, 不建议使用外部协议来实现...
另外: 只有agent.lua 才会注册外部协议, 因为只有agent.lua 才会与外部通讯, 但是agent.lua 也可能注册内部协议, 
所以agent 也是唯一可能存在双协议的产物, 当然, 有些时候, 部分关键lua vm 因为业务需要可能会被agent.lua 转入...如simpeldb.lua

最后公布调试技巧: 1.在agent.lua 的REQUEST api 中, 第一时间打印出api_name + 所有实参, 全部打印到日志上, 也方便服务器做日志记录,
然后在skynet.dispatch("lua", function(session, address, ...) end) 中, 每解析调用一个command_api, 都将其结果打印出来,
测试完毕之后再还原, 也很方便, 这样就可以准确获取skynet 中每个command_api 的输入和输出参数了...

如:

skynet.register_protocol {
	name = "client",
	id = skynet.PTYPE_CLIENT,
	unpack = function (msg, sz)
		return host:dispatch(msg, sz)
	end,
	dispatch = function (_, _, type, ...)
		if type == "REQUEST" then
			local ok, result  = pcall(request, ...)
                        --
                        --在这里打印结果result 
                        --
			if ok then
				if result then
					send_package(result)
				end
			else
				skynet.error(result)
			end
		else
			assert(type == "RESPONSE")
			error "This example doesn't support request client"
		end
	end
}

--*****--
--
延伸: <关于服务器设计的分层原则>...在C 中我们常用的就是简单堆叠, 但是对于分层, C 或许是鄙视的, 实际上分层的性能可能存在损耗, 
这就是如果C 在驱动领域, 分层可能是次要的, 但是回到服务器上面, 分层在一定程度上是很有必要的, 就比如扛骚扰入侵, 
和用户产生的垃圾数据, 分层都是必须的...将client 操作分为 1 层, 让 1 次元操作独立单开, 用户提交上来的数据, 只会被提取部分处理, 并简单的逻辑排除, 然后得到的数据元, 再进行二次的数据分析处理和存储... 这样的分层能确保client 数据不能直接影响到服务器判别的结果，这样的分层才是一个安全稳定的服务器

