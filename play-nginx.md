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


依赖库:
apt-get install build-essential
apt-get install gcc make
apt-get install libpcre+*
apt-get install zlib1g*
apt-get install libssl-dev

wget:
wget http://nginx.org/download/nginx-1.12.0.tar.gz