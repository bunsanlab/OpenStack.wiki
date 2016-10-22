###1. Cinder用のLVMボリューム作成
```
dd if=/dev/zero of=/root/cinder.img bs=1024M count=32
losetup -a
```
* もし何も応答がなければ
```
losetup /dev/loop0 /root/cinder.img
```

```
parted -s /dev/loop0 'mklabel gpt'
parted -s /dev/loop0 'mkpart primary 0 -1'
#(- Warning 無視)
parted -s /dev/loop0 'set 1 lvm on'
parted -s /dev/loop0 'print'
partprobe /dev/loop0
pvcreate -y -ff /dev/loop0p1
#(- successfully create)
vgcreate -y -f cinder-volumes /dev/loop0p1
#(- successfully create)
```

###4. OpenStackインストール用 リポジトリインストール
```
yum install -y https://repos.fedorapeople.org/repos/openstack/openstack-mitaka/rdo-release-mitaka-5.noarch.rpm
```

###5. リポの適用
```
yum update -y
```

###6. Packstack インストール
```
yum install -y openstack-packstack
```

###7. アンサーファイルの作成
```
cd /root
packstack --gen-answer=param.txt
```

~/param.txt の以下の設定を変更
```
CONFIG_KEYSTONE_ADMIN_PW=password
CONFIG_CINDER_VOLUMES_CREATE=n
CONFIG_NEUTRON_ML2_TYPE_DRIVERS=vxlan,flat,vlan
CONFIG_NEUTRON_ML2_TENANT_NETWORK_TYPES=vxlan,vlan
CONFIG_NEUTRON_OVS_BRIDGE_MAPPINGS=physnet1:br-ex,physnet2:br-priv
CONFIG_NEUTRON_OVS_BRIDGE_IFACES=br-ex:eth0,br-priv:eth1
CONFIG_NEUTRON_OVS_TUNNEL_IF=eth1
CONFIG_PROVISION_DEMO=n
```


###8. 不要なサービスを停止
```
systemctl stop postfix
systemctl disable postfix
```

###9. OpenStackの自動構築
```
cd /root
packstack --answer-file=param.txt
#(- Installation completed successfully が表示されるまで待機  

ip a
#(- NIC周りが変更されていることを確認する  

reboot
```

###10. 各種サービスの起動
```
systemctl is-enabled rabbitmq-server
systemctl is-enabled httpd
systemctl is-enabled neutron-server
reboot
```