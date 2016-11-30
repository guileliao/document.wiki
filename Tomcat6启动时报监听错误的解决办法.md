`  `tomcat6在lxc容器内启动时有时会报监听错误，错误报文仅有监听严重错误这一条，没有其他的信息。这是由于在宿主机上的iptables策略冲突造成的。
<br>
<br>解决方案：

1. 查询iptables策略表。
<br>`iptables -t nat -S`

2. 删除冲突的策略条目。
<br>`iptables -t nat -D "策略内容"`