dns-53,
dhcp-67-68,
http-80,
ftp-21,
ssh-22,
svn-3690,
mysql-3306,
redis-6379,
tomcat-8080...
用端口扫描器扫描这些端口大概可以知道一些弱鸡服务器开启了什么服务...
详情你也可以看看: http://baike.baidu.com/link?url=kC7LoJQGSdV0mOLiCA7-5fMsix75_4cXKeEmotx9pU9EXHkESQTFRn8MOxz-N4mB8dO-1X_hD3C4ZB6EI3KfTa
'端口'--百度百科, 然后就能查看一些端口的含义, 默认含义, 这样对于一些弱鸡服务器, 你就有可以走后面的路线了, 如果人家实力强悍, 还是算了吧, 浪费时间不值钱...

服务器常用的软件配置...其实很多时候都是用默认配置的, 只是在安全性权限上做修改, 具体以后理出一个快捷的访问方式, 然后就直接upload 配置到github 上面吧

netstat -anp|grep 80 or netstat -anp|grep nginx 查看端口使用情况 by port or service-name
netstat -ano|grep vsftpd

*****************************************************************************
1.
svn 配置
http://www.linuxidc.com/Linux/2016-05/130900.htm
svn 上传的代码会被压缩进一个文件里面, 服务端也不能随意读取svn 代码, 代码存放在db 文件夹下面, copy 出来需要破译

2.
vsftpd 在debian 上面配置是快速的, 直接默认配置然后开启write 就直接可以用本地用户访问了...

3.
skynet 安装问题: http://www.linuxidc.com/Linux/2015-09/123610.htm  
然后debian 上面就会出现编译jemalloc 问题, 解决办法:

4.
apt-cache search vsftpd ... 可以从软件库中搜索相关描述字符or 软件名关键字, 自己衡量对错

5.
cd - 返回上一次操作的目录

6.路由器ap 模式的ip 是由上级路由指定的...启用dns 就是在路由器下面形成二级网络...不同网段之间不能通讯?? 其实是配置路由器网关的问题吧??