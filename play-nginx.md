安装nginx 有两种方法: 第一当然是直接apt-get install nginx (后缀都不用加, 直接上)
安装mysql-server or redis-server 都是需要后缀的...

如果你选择nginx-1.12.0.tar 包安装, 那么步骤如下:

1.下载nginx-1.12.0.tar 并解压...转入root 用户, 安装全程需要root 权限配置安装路径
tar -xf nginx-1.12.0.tar

2.安装好gcc g++ gdb make automake autoconf(./configure 需要用)
然后执行./configure 检索nginx 所需的依赖库有那些缺少的, 你都可以安装, 
如果你需要这部分的功能的话...

3.检索完毕make (编译)

4.编译完毕make install (执行安装)

5.启动nginx /usr/sbin/nginx

6.查看nginx 所有进程: ps -ef | grep nginx (-e = 查看所有进程, -f 强制 | 管道 grep 分组)

7.stop nginx: 查看到master process pid 之后, kill 主线程pid 其它工作线程都会自动退出

8.ps -ef | grep nginx

依赖库:
apt-get install build-essential
apt-get install gcc make
apt-get install libpcre+*
apt-get install zlib1g*
apt-get install libssl-dev

wget:
wget http://nginx.org/download/nginx-1.12.0.tar.gz

--***********************************************************************
openresty 实质也是nginx, 其安装方法也是一样的...
1.运行配置文件, 检索环境变量和依赖库, 如果你通过了openresty 之后, 就可以直接make && make install

2.然后你就可以在/usr/local/openresty/bin 中启动openresty, 启动openresty 之后, 你就可以在浏览器中访问:
127.0.0.1 进入openresty index.html 首页... welcome to openresty !!

openresty 本质是什么??实际就是一个lua 应用虚拟机, 替代tomcat,php,python 之类的虚拟机, 用来处理HTML 嵌入式脚本,
连接数据库, 操作返回结果给http 网关nginx, 再由nginx 返回结果给client...

明白这个之后, 你就要理解openresty 实质要做的东西是什么了:

1.承载nginx 应用数据输出接口, 将带脚本的HTML 文件提取到独立的lua vm 中, 由于lua vm 苗条的身材, 
这里还是一个lua vm 一个client 的原则, 然后当然少不了lua vm 重用链...

2.lua vm 解析动态脚本模块, lua vm 连接数据库模块, 日志记录模块等等, 这些都是脚本所需的东西, openresty 的本质所在,
其实就是将一个lua vm 扭转为专门处理html 脚本的专用虚拟机...lua vm 很适合做这样的转变, 因为lua vm 是自由剪裁的..