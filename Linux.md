# Linux Configuration
### Networking(configure the static IP address.)
* Detailed info found [here](https://sites.google.com/a/champlain.edu/cncs-wiki/home/operating-systems/linux/network-configuration?pli=1)
* Navigate to /etc/sysonfig/network-scripts.
* Edit ifcfg-interfacename(this is ens192 in the centos VM). Change or add the following fields as specified.

`BOOTPROTO=none`

`ONBOOT=yes`

`IPADDR=10.0.5.3(New address for linux box)`

`PREFIX=24(Subnet)`

`GATEWAY=10.0.5.2(ip of gateway FW)`

`DNS1=10.0.5.5(ip of DNS server)`

`DOMAIN=samuel.local(The domain name sent up earlier.)`


* Restart network(systemctl restart network)