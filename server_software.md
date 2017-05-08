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
然后debian 上面就会出现编译jemalloc 问题, 解决办法: 其实可能是原项目被改造过, 所以编译不出这样的代码, 需要配置

4.
apt-cache search vsftpd ... 可以从软件库中搜索相关描述字符or 软件名关键字, 自己衡量对错

5.
cd - 返回上一次操作的目录

6.
路由器ap 模式的ip 是由上级路由指定的, 启用dns 就是在路由器下面形成二级网络...不同网段之间不能通讯?? 其实是上级路由器网关的配置问题吧??

7.
centos 里面自动安装了selinux 和iptables, iptables 是一个防火墙服务, 但是这远远不能满足日益增长的网络安全需求, 
因此selinux 就是一个增强型的访问控制机制, 而且是嵌入内核的, 配置需要重启, 暂时性配置重启失效...

停用iptables: service iptables stop

停用selinux: /etc/selinux/config文件中设置SELINUX=disabled, 然后重启服务器...or 临时方法 – 设置系统参数使用命令: setenforce 0-失效...setenforce 1-启用
具体安全控制当然是每个软件都要经过selinux and iptables, 来加强软件访问控制力度, centos 默认安装以上的安全类软件, 你甚至可以发现centos 安装gcc 等常用软件, 所需的包也比较少, 而debian 会比较多, 可能因为centos 本身就定位服务器, 所以内核并不会做太多精简, 而是尽量的方便快速布置服务器, centos 内核并不是精简的, 相反debian 内核是比较简洁的, 貌似什么都要自己安装, 但是相比freebsd, debian 又不那么快, 尴尬...

8.
sftp 是ssh 协议中的一种附带, 由于ftp 使用internel 协议所以安全性不怎么样, 但是sftp 安全性可以跟ssh 相同并论, 而且ssh 和sftp 是一体的-绑定在以前的, 这样命令传输, 数据传递就完成了, 然后再控制安全机制, 服务器基本安全和控制管理就ok 了, 接下来就看数据备份和容灾安全等手段了...sftp 的弱点当然是性能, 跟ftp 性能没得比...ftp 适合性能需求高的传输操作...最后只要学会配置ssh 就可以上路管理服务器了, 但是ssh 貌似也是采用密码验证的方式, 很古老, 虽然密码可能会被拦截, 然后被破译, 但是其实不用担心这么多, 这种机会比较难, 除非别人有心入侵你的服务器, 还有足够的资源监听你的网络...还有就是也可以做做ip 段控制, 这两个基本就足够了...

9.
FileZilla 同样可以作为一个sftp client 来使用, 只是修改传输协议即可, FileZilla 同时支持FTP and sftp 协议...
可以在-->打开[文件] -> [站点管理器] 中修改传输协议, 登录类型选择正常, 通过密码验证登录...服务器的主机密钥是未知的,
在第一次登录sftp server 的时候就会提示你更新存放认证密钥, 如果你存放了认证密钥之后, 又弹出了这个异常信息, 你就要注意了,
这可能是一个伪造服务器, 套取你上传的资料, 这样实际上你将更新的资料上传到别人的服务器里面, 更新资料就泄漏了, FTP 的安全性
低下就是这个原因, 这是一种欺诈型的服务器, 所以使用sftp 的时候, 你应该第一时间更新缓存, 以确保你正确登录到自己的服务器上面...
你可以上传一个无关文件做测试, 然后用ssh 登录上去, 再查看一下服务器的关键信息, 看看是否是自己的服务器, 确认之后, 立刻更新缓存,
此时再上传就稳妥多了...

10.
ssh 使用也是很简单的, 直接ssh -l <user_name> 192.168.1.100 ... 然后输入密码就可以登录了, 而且嘛, 其实用黑屏控制黑屏感觉真是一流...亲切感, linux 下复制是那么的方便, 剩下只要学会配置ssh 即可

11.
更新debian system apt-get source: vi /etc/apt/source.list ... 添加国内163 服务器地址(网易): deb http://mirrors.163.com/debian/ stable main
然后执行apt-get update 下载更新后的源list...