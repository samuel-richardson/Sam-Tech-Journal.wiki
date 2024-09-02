# Cisco CLI
* `enable` to enter permissive mode.
* 'conf t' to enter configuration mode.
* 'copy running-config startup-config' to save config.

## Configure interfaces

### Turn on assign ip.
```
int fa0/0 
no shut 
ip address 192.168.1.1 255.255.255.0 
```
### Assign vlan to multiple ports.
```
interface range FastEthernet 0/x-y
switchport access vlan
```

## Add vlans
```
vlan 10
name vlan10
```
