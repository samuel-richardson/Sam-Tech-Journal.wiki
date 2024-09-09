# Cisco CLI
* `>` readonly, `#` root, `(config)` in configuration mode, `(config-if)` interface config.
* `enable` to enter permissive mode.
* `conf t` to enter configuration mode.
* `copy running-config startup-config` or `copy run start` to save config.

## Configure interfaces
* `ip routing` enable routing on layer 3 switch.

### Configure physical ip.
```
int fa0/0 
no shut 
ip address 192.168.1.1 255.255.255.0 
```
### Configure vlan port
```
interface vlan x
ip address 192.168.1.1 255.255.255.0
```

### Assign vlan to multiple ports.
```
interface range FastEthernet 0/x-y
switchport access vlan vlan_id
```

### Assign trunk port
```
int fa0/x
switchport trunk encapsulation [dot1q | isl]
switchport mode trunk
switchport trunk allowed vlan {add | all | except | remove} x-y
```

## Add vlans
```
vlan 10
name vlan10
```

## DHCP Relay
```
int fa 0/x
ip helper-address 192.168.1.100
```


