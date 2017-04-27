java 的异步事件驱动容器 selector 本身不是一个epoll, 而是创建一个线程遍历轮检的模型, 但是java 可以获取epoll 硬件支持, 只要打开:
-Djava.nio.channels.spi.SelectorProvider=sun.nio.ch.EPollSelectorProvider
http://www.tuicool.com/articles/UNrAJ3

就可以在物理层上面获取epoll 的活力支持, lua vm 都可以奖epoll fd 塞入通信栈, jvm 如果没有类似的设计, 貌似说不过去...
详情还可以参考这几篇文章:
http://ifeve.com/selectors/
https://yq.aliyun.com/articles/58917

java 也可以有强大的性能输出, 还有便捷的字符串操作, 还有强大的社区...

关于虚拟机设计:
虚拟机设计都不会直接提供"操作系统硬件支持"的, 因为支持了这个系统, 其它系统就可以不支持了, 这样违背了虚拟机的通用性设计原理...
但是虚拟机其实只是做二次开发, 你仍然可以向虚拟机中导入特殊的"操作系统硬件支持", 以获取更高效的性能...lua 可以做的, java 同样可以做, 虚拟机的设计基本大同小异常, 或许java 虚拟机是庞大的, 里面可能有很多耦合关系, 使其耦合性增高, 导致无法像lua vm 一样随意拆分, 明显的, lua vm 的耦合度绝对是最低的... 可以任意C 剪裁, 另外就是: 基本所有系统和虚拟机都是C 编写的, 你要理解和明白, 正因为这个原因, 实际上所有虚拟机都可以植入C 代码, 如果你熟悉该虚拟机的设计文档的话...