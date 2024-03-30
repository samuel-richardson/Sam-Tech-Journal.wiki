## FW
```
Save backup_1
Load /config/backup_1

set interfaces ethernet eth0 address 10.0.17.132/24
set protocols static route 0.0.0.0./0 next-hop 10.0.17.2
set system name-server 10.0.17.2
commit
save

curl "https://raw.githubusercontent.com/samuel-richardson/Sam-Tech-Journal/main/SEC350/fw-confs/edge01-sam-config.boot" -o edge01-sam-config.boot

configure
load edge01-sam-config.boot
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

#sudo vim /etc/dhcp/dhcpd.conf

curl https://github.com/samuel-richardson/Sam-Tech-Journal/blob/main/SEC350/dhcpd.conf -o dhcpd.conf

sudo cp dhcpd.conf /etc/dhcp/dhcpd.conf
```
![image](https://github.com/samuel-richardson/Sam-Tech-Journal/assets/89803620/222f63b9-6264-48bb-aa2e-a5870b2a464f)

## Traveler SSH
[Go to](https://github.com/samuel-richardson/Sam-Tech-Journal/wiki/Git-and-SSH#ssh-keys)




