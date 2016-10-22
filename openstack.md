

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
