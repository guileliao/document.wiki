从CentOS/RHEL7起，可预见的命名规则变成了默认。这一规则，接口名称被自动基于固件，拓扑结构和位置信息来确定。现在，即使添加或移除网络设备，接口名称仍然保持固定，而无需重新枚举，和坏掉的硬件可以无缝替换。但是这样一来，虽然有好处，但也影响了不少用户的操作，因为新的命名方案接口名称比传统的eth0相比有点难以阅读。出于习惯等一些原因，你想修改网卡名称，下面为大家介绍如何在CentOS7或RHEL7命名网络接口。

* 第一步：确定当前系统中活动网卡的名称
```bash
[root@localhost ~]# ip addr
```

* 第二步：重命名网卡定义文件
```bash
[root@localhost ~]# mv /etc/sysconfig/network-scripts/ifcfg-当前网卡名称 /etc/sysconfig/network-scripts/ifcfg-eth0
```

* 第三部：编辑ifcfg-eth0文件
```bash
[root@localhost ~]# sed -i s/"^NAME"/"NAME=eth0"/g /etc/sysconfig/network-scripts/ifcfg-eth0
[root@localhost ~]# sed -i s/"^DEVICE"/"DEVICE=eth0"/g /etc/sysconfig/network-scripts/ifcfg-eth0
```

* 第四步：修改引导配置文件
```bash
[root@localhost ~]# sed -i s/'rhgb quiet"$'/'net.ifnames=0 biosdevname=0 rhgb quiet"'/g /etc/default/grub
```

* 第五步：更新引导信息
```bash
[root@localhost ~]# grub2-mkconfig -o /boot/grub2/grub.cfg
```

* 第六步：重启操作系统
```bash
[root@localhost ~]# reboot
```
**注意：这一步不能省略**