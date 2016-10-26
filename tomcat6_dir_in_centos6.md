`  `在centos6系统中一般使用rpm方式安装的tomcat6。这种tomcat6不像解压版那样，所有的运行文件都在同一个目录中。这种tomcat6的运行文件分散在不同的系统路径下。我针对一些重要的路径做了一些说明。如下表：

|	目标							|	类型		|	用途							|
|	---------------------------	|	-----	|	---------------------------	|
|	/etc/tomcat6				|	文件夹	|	 用于存放tomcat6的配置文件		|
|	/usr/share/tomcat6/conf		|	软链接	|	指向/etc/tomcat6				|
|	/usr/share/tomcat6/lib		|	软链接	|	指向/usr/share/java/tomcat6	|
|	/usr/share/tomcat6/logs		|	软链接	|	指向/var/log/tomcat6			|
|	/usr/share/tomcat6/temp		|	软链接	|	指向/var/cache/tomcat6/temp	|
|	/usr/share/tomcat6/webapps	|	软链接	|	指向/var/lib/tomcat6/webapps	|
|	/usr/share/tomcat6/work		|	软链接	|	指向/var/cache/tomcat6/work	|
|	/var/cache/tomcat6/temp		|	文件夹	|	用于存放tomcat6的运行缓存		|
|	/var/cache/tomcat6/work		|	文件夹	|	用于存放tomcat6的运行缓存		|
|	/var/lib/tomcat6/webapps	|	文件夹	|	用于存放在tomcat6中运行的应用	|
|	/var/log/tomcat6			|	文件夹	|	用于存放tomcat6的运行日志		|