### OpenStack 構築手順  


####1. CentOS NIC 命名規則修正
vi /etc/default/grub  
before
```
GRUB_CMDLINE_LINUX="rd.lvm.lv=centos/swap vconsole.font=latarcyrheb-sun16 rd.lvm.lv=centos/root crashkernel=auto  vconsole.keymap=us rhgb quiet"
```
after
```
GRUB_CMDLINE_LINUX="rd.lvm.lv=centos/swap vconsole.font=latarcyrheb-sun16 rd.lvm.lv=centos/root crashkernel=auto  vconsole.keymap=us rhgb quiet net.ifnames=0 biosdevname=0"
```

####2. grub2-mkconfig -o /boot/grub2/grub.cfg  

####3. /etc/sysconfig/network-scripts/ifcfg-ens～」のリネーム  
      * NICファイルの中身の命名も一緒に変更（eth0などに）