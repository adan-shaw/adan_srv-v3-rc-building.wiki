关于web 服务器的一些理论(纯个人见解):
web server 是一个文件服务器, 即使是动态的web 也同样是一个file server...因为其实所有动态web 都是利用嵌入式脚本, 

嵌入到html 文件中, 令web 网关在提取html 文件的时候, 如果发现其html 文件有脚本可读, 则再进一步对脚本进行解析...

但是实际上, web 服务器的网关主要就是apache, nginx...他们复杂的工作就是根据http 请求找到对应的html 文件, 

然后下发给用户... 当启动动态模式时, 其实是根据后缀来工作的, first 根据文件名找到file, 无论它是动态or 静态文件,

先找到该文件, 然后根据后缀判别其用途, html 后缀就直接下发给用户, jsp,php 等后缀就将file 转发给jvm or php vm...

最终动态html 结果由应用虚拟机(jvm or php) 返回到apache or nginx, 再由apache or nginx 回发给用户...

记住: socket 握手之后是不能转发fd 的, 否则不只是内存越界的问题...

