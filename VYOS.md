# VYOS Setup

## Configure Host Name
```
configure
set system host-name fw1-sam
commit
save
exit
```

## Interface Assignment

```Show interfaces``` to show interfaces.

```
delete interfaces ethernet ethx address dhcp
commit
save
```

Set Interface Descriptions
```
configure
set interfaces ethernet eth0 description "SEC350-WAN"
commit
save
exit
```
Set Interface IP
```
set interfaces ethernet ethX address IPADDRESS/MASK
```
Set Gateway and DNS

```
set protocols static route 0.0.0.0./0 next-hop 10.0.17.2
set system name-server 10.0.17.2
commit
save
```


