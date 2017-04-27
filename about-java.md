java 的异步事件驱动容器 selector 本身不是一个epoll, 而是创建一个线程遍历轮检的模型, 但是java 可以获取epoll 硬件支持, 只要打开:
-Djava.nio.channels.spi.SelectorProvider=sun.nio.ch.EPollSelectorProvider
http://www.tuicool.com/articles/UNrAJ3

就可以在物理层上面获取epoll 的活力支持, lua vm 都可以奖epoll fd 塞入通信栈, jvm 如果没有类似的设计, 貌似说不过去...
详情还可以参考这几篇文章:
http://ifeve.com/selectors/
https://yq.aliyun.com/articles/58917

java 也可以有强大的性能输出, 还有便捷的字符串操作, 还有强大的社区...