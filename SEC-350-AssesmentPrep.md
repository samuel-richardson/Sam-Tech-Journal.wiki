## FW
```
Save backup_1
Load /config/backup_1

curl "https://raw.githubusercontent.com/samuel-richardson/Sam-Tech-Journal/main/SEC350/fw-confs/config.boot"

configure
load /opt/vyatta/etc/config.boot
commit
save
```

## VM Networking
Example netplan config.

![image](https://github.com/samuel-richardson/Sam-Tech-Journal/assets/89803620/c267ae30-7f52-4d55-ae67-f8aed2086823)

## Ubuntu DHCP
```
sudo apt install isc-dhcp-server

sudo mv /etc/dhcp/dhcpd.conf{,.backup}

sudo vim /etc/dhcp/dhcpd.conf
```
![image](https://github.com/samuel-richardson/Sam-Tech-Journal/assets/89803620/222f63b9-6264-48bb-aa2e-a5870b2a464f)



