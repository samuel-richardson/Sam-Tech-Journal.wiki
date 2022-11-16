* Navigate to /etc/sysonfig/network-scripts.
* Edit ifcfg-interfacename(this is ens192 in the centos VM). Change or add the following fields as specified.

`BOOTPROTO=none`

`ONBOOT=yes`

`IPADDR=10.0.4.10(New address for linux box)`

`PREFIX=24(Subnet)`

`GATEWAY=10.0.4.2(ip of gateway FW)`

`DNS1=10.0.4.6(ip of DNS server)`

`DOMAIN=samuel.local(The domain name sent up earlier.)`

* Restart network `systemctl restart network`

# Change Host Name
* ` hostnamectl set-hostname my.new-hostname`

# Join a domain with linux
* Install realmd `sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd`
* Join the domain `realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local`
* `realm list`
* Test if join worked via ssh username@domain@linuxmachine
* Check if the new machine is in ad users and computers.