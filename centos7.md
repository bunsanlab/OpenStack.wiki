## OpenStack 構築手順  


###1. CentOS NIC 命名規則修正
####1-1 vi /etc/default/grub  の編集
before
```
GRUB_CMDLINE_LINUX="rd.lvm.lv=centos/swap vconsole.font=latarcyrheb-sun16 rd.lvm.lv=centos/root crashkernel=auto  vconsole.keymap=us rhgb quiet"
```
after
```
GRUB_CMDLINE_LINUX="rd.lvm.lv=centos/swap vconsole.font=latarcyrheb-sun16 rd.lvm.lv=centos/root crashkernel=auto  vconsole.keymap=us rhgb quiet net.ifnames=0 biosdevname=0"
```

####1-2. grub2-mkconfig -o /boot/grub2/grub.cfg  

####1-3. /etc/sysconfig/network-scripts/ifcfg-ens～」のリネーム  
* NICファイルの中身の命名も一緒に変更（eth0などに）

####1-4. eth0 eth1 に適切なIPを設定
* eth0は外部IP eth1 はOpenStackのprivateIP
* 例：eth0:192.168.4.230   eth1: 172.16.0.2/24

###2. IPv6 の無効化
* echo "net.ipv6.conf.all.disable_ipv6 = 1" >> /etc/sysctl.conf
* sysctl -p
  - 出力: net.ipv6.conf.all.disable_ipv6 = 1

###3. ホスト名の変更
* vi /etc/hosts
  - 172.16.0.2 dh170.jpn.linux.com dh170

###4. ネットワークマネージャーの停止
* systemctl stop NetworkManager
* systemctl disable NetworkManager

###5. SELinuxの無効化
* vi /etc/sysconfig/selinux の以下を変更
```
SELINUX=disabled
```
以下のコマンドうちPermissiveが出ていればok
```
setenforce 0
getenforce
```

###6. シェル変数の設定
vi /etc/environmentに以下を追記
```
LANG=en_US.utf-8
LC_ALL=en_US.utf-8
```

###7. NTP Serverの設定
* yum install -y ntp
* vi /etc/ntp.conf
```
#server 0.centos.pool.ntp.org iburst
#server 1.centos.pool.ntp.org iburst
#server 2.centos.pool.ntp.org iburst
#server 3.centos.pool.ntp.org iburst
```
をコメントアウト
```
server 127.127.1.0
```
を追記

```
systemctl restart ntpd
```

###8. 不要なサービスを停止
```
systemctl stop postfix
systemctl disable postfix
```