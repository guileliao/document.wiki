# 更新GeoAgent
**geoagent在更新过程中一定要首先结束原有geoagent的进程，否则会导致更新失败。**

1. 查询并结束原有geoagent进程<br>
code:
`
[root@localhost ~]# kill -9 $(ps aux|grep "geoagent"|grep -v "grep"|awk '{print $2}')
`
2. 删除原有的geoagent程序<br>
code:

3. 更新程序<br>
code:


2. 删除原有的geoagent程序<br>
sdfsd
```bash
[root@localhost ~]# rm /opt/geoagent -fr
```
3. 更新程序<br>
sdfdsf
将新的程序包解压到系统路径"/opt"下，然后启动geoagent。
```bash
[root@localhost ~]# /opt/geoagent/bin/geoagent
```