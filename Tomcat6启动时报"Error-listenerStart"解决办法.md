Tomcat报的错太含糊了，什么错都没报出来，只提示了Error listenerStart。为了了解详细的错误原因，我们要获得更详细的日志。可以在**WEB-INF/classes**目录下新建一个文件叫**logging.properties**，内容如下:<br>
****
```java
handlers = org.apache.juli.FileHandler, java.util.logging.ConsoleHandler

############################################################
# Handler specific properties.
# Describes specific configuration info for Handlers.
############################################################

org.apache.juli.FileHandler.level = FINE
org.apache.juli.FileHandler.directory = ${catalina.base}/logs
org.apache.juli.FileHandler.prefix = error-debug.
  
java.util.logging.ConsoleHandler.level = FINE
java.util.logging.ConsoleHandler.formatter = java.util.logging.SimpleFormatter
```
****
这样，我们再启动tomcat时，就会在/var/log/tomcat6/目录下生成一个更详细的日志error-debug.xxxx-xx-xx(日期).log。其中就包含详细的错误报文。
<br>
**注意：问题解决以后一定要关闭这个功能，切忌不能在服务器上使用error-debug模式输出日志。否则会导致tomcat6日志尺寸暴增很快就会消耗完服务器磁盘空间。**
<br>
tomcat的logging文档具体可参考http://tomcat.apache.org/tomcat-7.0-doc/logging.html 