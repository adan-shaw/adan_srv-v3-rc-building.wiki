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