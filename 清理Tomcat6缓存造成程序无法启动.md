`  `实施人员在进行部署工作中经常需要清理tomcat6缓存。正确的操作方法是将`/var/cache/tomcat6/temp`和`/var/cache/tomcat6/work`这两个目录下的**所有文件**删除。<br>
`  `但是有时候会出现误操作将这两个目录都一并删除了，如果出现这样的操作tomcat6是无法正常启动的。出现这种情况时有些实施人员会查看`/var/log/tomcat6-initd.log`，发现`/var/cache/tomcat6/temp`和`/var/cache/tomcat6/work`这两个目录没有写入权限。<br>
`  `此时的解决方案应该是将这两个文件夹的所有者修改为“**tomcat**”，拥有组修改为“**tomcat**”，然后再次重启就可以解决问题了。<br>
* 修改命令如下<br>
```bash
[root@localhost ~]# chown -R tomcat:tomcat /var/cache/tomcat6/*
```
