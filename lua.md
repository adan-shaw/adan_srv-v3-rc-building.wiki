lua 语言简述:
1.lua 语言是一个嵌入式脚本, 做业务逻辑适合; lua 奉行拿来主义, 开箱即用, 无序画蛇添足自建编程库;
lua api 的源于C 二进制代码的构建; 
lua 有虚拟机自动回收变量, 所以编码尽量要符合重用标准, 提高变量复用率;
lua 报错能精确到行号, 变量值需要自己逐个打印;
lua 是一个自上而下, 单线语言, 建议用多进程模型去做并发...

2.lua table 的使用:
table 有两种形态: array or hash
当key 全部为number 时, table 默认为array, 当key 有一个不为number 时, table 默认为hash
lua 提供number string 自动转换, table.insert(table,key,value) 与 table["key"] = value 实质是一样的
PS:
lua 可以辨识number or string 使用时倾向于那种类型, 可能因为脚本翻译本身就需要将string 翻译成number,
因此number 转变成string 消耗应该比较小, 但是很多情况下还是需要tonumber() or tostring() 去明确用number 还是string

for key,value in ipairs(array) end -- 由于lua table 实质是哈希结构, 所以Lua 也自建了迭代器

type() 函数是一个安全函数, 一定会返回变量type 的字符串
当table 不为数组形态时, 不能用#table 来获取table 的长度, 此时求长度应当遍历table...

3.lua 面向对象的实现:
lua 可以用file + return <local table> 的模式, 返回一个满足指针的内存块, 你可以在table 中加入变量or 函数,
require 的实质就是直接装载file 到内存, 直至遇到第一个return 后, 返回一个内存块...
lua 装载内存块后并不能检测内存块是否正确, 你不能用长度检测, 非空检测等手段, 检测返回table 是否正确...
因为如果table 出错的话, 很多情况是内存错位了, 肯定是file 里面某个变量创建错误, 这样你的检测手段应该是:
在return 之前内建一个小函数, 并在装载过程中自行调用, 你也可以根据这样的思路来做"构建函数"类似的东西
lua 自上而下的本质在require 装载内存块时同样有效...

require 搜索路径有两种存在方式:
package.path()  搜索lua 文件  :  package.path = package.path ..';..\\?.lua';
package.cpath() 搜索so 文件   :  package.cpath = package.cpath ..';..\\?.lua';
ps: 两点链接字符串, 被重载的两点还是挺好用的

lua 程序还是需要面向对象的存在的, 构建一个全局变量池, 然后抛指针实现减少内存开销, 并使设计思路更加清晰...

lua 面向对象支持local only_one = s_val.function_point_one  这样的单指针继承, 当然也支持整个table 继承

4.lua 数据库连接需要借助一些开源项目, 详情你可以去社区里面看看...
http://www.runoob.com/lua/lua-database-access.html

5.lua 全局变量的实质: 
1.全局变量的原形: 其实本质上也是一个table, 它把我们创建的全局变量都保存到一个table里了...
这个table 默认的名字是: _G, 你可以通过setfenv(1, new_table_name) 更改全局变量table;
setfenv 参数解析:
1).第一个参数, 可以是即将要改变环境的函数, 也可以是一个数字. 数字1代表当前函数, 数字2代表调用当前函数的函数,后面以此类推...
2).第二个参数, 新的全局环境table...
PS: 全局函数的作用域是--当前lua file !!所以每加载多一个lua file 都会多一个_G
local g = {}
取出全局变量: setfenv(1, {g = _G}); 那么g table 就可以取出当前全局变量了, 然后你可以替换全局变量了

你要清楚一个概念: lua 就是一个单线程, 多内存块(伪造线程栈-协程-伪多线程)的一个虚拟机, 这样做方便业务开发, 
而且根据lua 小巧快速的特点, 其实单线程也很适合, lua 沙盒因为其快速小巧的特点完全符合并存多进程的设计,
只是线程间通信效率的确需要解决, 但是skynet 就帮你解决了这个问题... 

http://www.jb51.net/article/55161.htm

6.lua 语言的web 项目
lua web open project http://openresty.org/en/

7.在lua 语言下编程, 同一个lua 虚拟机下是不需要考虑重用的, lua 虚拟机本身就有重用, 无须多此一举, 你自己构建重用池的话,
还要压制重用池的大小, 如果你用一个table 去拉住被回收的对象, 如agent, 这样做是失败的, 因为即使agent 是一个lua 虚拟机,
也是watchdog lua 里面的变量, 这种lua 虚拟机包含lua 虚拟机的实现, 实际上所有的agent 都已经在watchdog lua 虚拟机的重用范围内了
这样的话你如果还自建回收机制, 必然一定程度上阻碍了lua 虚拟机原本已经设计好的回收策略...不太适合, 
要不你就关掉watchdog 的回收机制, 这个可以实现的, 如果你一定要自己掌控整个回收流程的话...
如何验证这个理论是正确的?? 新建2个agent in skynet, print(agent), 关掉1个client(留下一个做重用对象), 
sleep(1s), 再次connect skynet, 查看两个agent 内存地址是否是一样的...如果是一样的话, 根本就不需要自己做重用

Lua内存是自动收集的, 这点跟Java类似, 不被任何对象或全局变量引用的数据，将被首先标记为回收,不需要开发者做任何事情.
但是，正如Java也会有内存泄露一样, Lua也会有, 只不过,跟C++的不同，它是由于代码执行所装载的资源，
并没有被彻底销毁而导致,其中，最臭名昭著的就是不小心把局部变量声明成了全局变量(忘了加local修饰符)。 
类似这样造成的内存泄露, 跟任何其他语言的内存泄露一样，容易产生，却难以察觉, 给开发的应用带来潜在的很大隐患.

但是只要变量是全局变量就不会被回收, 直至lua 虚拟机被毁灭才会回收全局变量

这样就会有问题:
1.agent pool max 不应该大于物理机器的内存的一半, 大于一般就应该手动执行Lua 虚拟机重用, 让它自己销毁不用的内存.
collectgarbage("collect") 这个命令是销毁废弃内存, 它的语意是: 如果10个相同的agent 里面, 有3个是活的, 7个已经被闲置,
那么调用一次collectgarbage("collect") 就会清除掉那7 个agent, 即使它们是相同数据类型...
这样其实不需要自建重用池, 只需要在agent 数量超出一定值的时候, 不停的调用collectgarbage("collect"),
这时候视作服务器内存满载, 只要一有空缺马上回收...所以不停调用collectgarbage("collect") 是正确的选择,
当然你还需要用到collectgarbage("count") 检查当前lua 虚拟机的内存重用区大小, 自个设定max 值检测...
如果你想关掉lua 虚拟机重用机制, 可以调用collectgarbage("stop"), 调用collectgarbage("stop") 关闭自动重用之后,
lua 虚拟机只接受collectgarbage("collect") 显示回收内存, 但是一般情况下, lua 虚拟机接受双向操作,
那就是lua 虚拟机既会自动回收, 也接收collectgarbage("collect") 手动回收...
回头看skynet watchdog ,一个watchdog lua 虚拟机下面有n 个agent, 这种lua 虚拟机管理lua 虚拟机的抉择,
有点难搞, 因为每个agent 内部也都是一个lua 虚拟机, 所以当agent 退出的时候, 必须调用一次collectgarbage("collect")
手动回收该退出agent 的所有内存--你要保证agent 里面所有变量都已经废弃了, 回收才有意义...
agent 里面最好不要有任何的全局变量, 如果你执意要自建内存重用池, 
必须限定内存重用池agent 的数量 = lua 虚拟机大小248kb * count = 40% RAM 左右,
因为考虑到agent lua 虚拟机里面还有自动重用机制, 考虑到服务器还有DB, 还有其它的东西, 所以40% 是最大值了...

2.建议: 不建重用池, 修改lua 虚拟机内存重用间歇率, 并提供max 值if 检测, 大于max 值, 每一次都检查回收,
少于max 值自动回收... 在测试中，其实还发现, Lua中被分配的内存，其实并不会自动回收(个人估计要么就是Lua虚拟机没有做这个事情，要么就是回收的时机是在C层), 所以, 为了避免内存过大, 应用的运行时，可能需要定期的（调用collectgarbage("collect")，又或者collectgarbage("step")）进行显式回收。

3.定次数回收一次内存是一个好手法: 服务50次就显示回收一次内存, 这样理论上server 上面只会有活动agent + 50 个备用的空闲agent,
并不需要自建重用池, 然后当然还需要保证每个agent 退出的时候, 都要在agent lua 虚拟机内部显式调用一次collectgarbage("collect"),
强行回收所有的agent lua 虚拟机内存, 再将其加入重用池...
PS: lua 虚拟机只是简单的agent.disconnect(业务数据清除) + gate.kick(关闭socket)--并没有clean agent lua 虚拟机的内存...
言外之意agent lua 虚拟机会带着内存被重用, watchdog 也会不断积累小变量, 但是应该都不多...
+ 干预重用(自建重用池) 
+ 50次定期回收 
+ 关掉watchdog 自动重用机制(防止冲突, 反正只会是50次互交后就会被周期回收, 只是watchdog 里面的一些小变量)
  还是不应该关掉watchdog 自动重用机制的, 毕竟显式重用和自动重用切合度不错...
+ 每个agent lua 虚拟机退出都强制回收(关闭所有资源再collectgarbage("collect"))
+ lua 虚拟机重用api:  http://www.runoob.com/lua/lua-garbage-collection.html
 