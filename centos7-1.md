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
* vi /etc/sysconfig/selinux
  - ・・・
  - SELINUX=disabled
  - ・・・
* reboot

###6. Cinder用のLVMボリューム作成
* dd if=/dev/zero of=/root/cinder.img bs=1024M count=32

###7. Cinder用のLVMボリューム作成
* losetup -a
* もし何も応答がなければ
* losetup /dev/loop0 /root/cinder.img

###8. Cinder用のLVMボリューム作成
* parted -s /dev/loop0 'mklabel gpt'
* parted -s /dev/loop0 'mkpart primary 0 -1'
  - Warning 無視
* parted -s /dev/loop0 'set 1 lvm on'
* parted -s /dev/loop0 'print'

* partprobe /dev/loop0
* pvcreate -y -ff /dev/loop0p1
  - successfully create
* vgcreate -y -f cinder-volumes /dev/loop0p1
  - successfully create
###9. OpenStackインストール用 リポジトリインストール
```
yum install -y https://repos.fedorapeople.org/repos/openstack/openstack-mitaka/rdo-release-mitaka-5.noarch.rpm
```
###10. シェル変数の設定
* vi /etc/environment
LANG=en_US.utf-8
LC_ALL=en_US.utf-8

###11. リポの適用
* yum update -y

###12. Packstack インストール
* yum install -y openstack-packstack

###13. NTP Serverの設定
* yum install -y ntp
* vi /etc/ntp.conf
  - ・・・
  - server 127.127.1.0
  - ・・・
* systemctl restart ntpd

###14. アンサーファイルの作成
* cd /root
* packstack --gen-answer=param.txt

* vi param.txt
  - ・・・
  - CONFIG_KEYSTONE_ADMIN_PW=password
  - CONFIG_CINDER_VOLUMES_CREATE=n
  - CONFIG_NEUTRON_ML2_TYPE_DRIVERS=vxlan,flat,vlan
  - CONFIG_NEUTRON_ML2_TENANT_NETWORKS_TYPES=vxlan,vlan
  - CONFIG_NEUTRON_OVS_BRIDGE_MAPPINGS=physnet1:br-ex,physnet2:br-priv
  - CONFIG_NEUTRON_OVS_BRIDGE_IFACES=br-ex:eth0,br-priv:eth1
  - CONFIG_NEUTRON_OVS_TUNNEL_IF=eth1
  - CONFIG_PROVISION_DEMO=n
  - ・・・

###15. 不要なサービスを停止
* systemctl stop postfix
* systemctl disable postfix

###16. OpenStackの自動構築
* cd /root
* packstack --answer-file=param.txt
  - Installation completed successfully が表示されるまで待機
* ip a
  - NIC周りが変更されていることを確認する
* reboot

###17. 各種サービスの起動
* systemctl is-enabled rabbitmq-server
* systemctl is-enabled httpd
* systemctl is-enabled neutron-server
* reboot

