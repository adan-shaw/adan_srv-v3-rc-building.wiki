redis 主从同步机制...(群集必须解决redis 同步机制, 将数据同步维护系统数据库的一致性...这是skynet 群集必须解决的问题)
http://blog.csdn.net/houjixin/article/details/27680183

redis 并发访问控制, 冲突问题...在单机访问下, 同一个skynet 下可能有多个lua vm 访问redis, 具体体现在redis lua vm 会产生并发访问redis, 这样就会触发redis 并发访问机制, 其实一个skynet 旗下的redis 并发访问是不宜太多的, 1-3 个为宜 

原子 – Redis的所有操作都是原子性的，同时Redis还支持对几个操作全并后的原子性执行
