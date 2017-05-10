svn command:
--[directory|file]  是指定特殊路径...如不指定则为当前路径

1.
svn add [directory|file] -m "add comment"
svn add test.lua
svn add test/*.lua
svn add ./*

2.
svn checkout svn://192.168.1.100/adan_lib

3.
svn delete [directory|file] -m "delete comment" 

4.
svn commit [directory|file] -m "commit comment"

5.
--[version_code] 是版本号, 可更新到旧版本实现回滚
svn update -r [version_code] [directory|file]
--默认更新到最新
svn update [directory|file]
--update 异常按(r) resolved 进行覆盖


6.
svn log [directory|file]

7.
--URL 是你想要更新到的服务器地址, example: svn://192.168.1.100

--[directory|file] 默认是当前路径, 你可以直接进入到svn 目录然后默认路径迁移, 这样直接输入URL 即可
svn switch URL [directory|file]

8.
cleanup
--清除缓存, 对于消灭一些垃圾记录很有用...

9.
rename
--改名命令也可以直接用来修改路径, 你可以新建一个文件夹如: new_path, 使用rename 修改文件名为: new_path/xxx.lua or 
new_path/folder  ...  这样就能实现路径修改了...注意: 修改路径只是svn 内部的删除操作, 虽然也是先删除, 再新增, 
但只是svn 内部实现的手法不一样而已, 这种修改路径就不用重新上传文件了, 速度一流... 

注意: 不要作死在svn 目录下编辑, 然后编辑成功后直接提交?? 想都别想的馊主意, svn 很容易就触发回滚, 而且N 多svn log 也是一种病...