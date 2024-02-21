# VYOS Setup

## Change Password
```
configure
set system login user <name> authentication plaintext-password <password>
commit
save
```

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
## Set Gateway and DNS

```
set protocols static route 0.0.0.0./0 next-hop 10.0.17.2
set system name-server 10.0.17.2
commit
save
```
## Configure NAT and DNS forwarding

NAT Forwarding

```
configure
set nat source rule 10 description "NAT FROM DMZ to WAN"
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
commit
save
```

DNS Forwarding

```
configure
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding allow-from 172.16.50.0/29
set service dns forwarding system
commit
save
```

## Forwarding Auth Messages to Syslog

```
configure
set system host 172.16.50.5 facility authpriv level info
commit
save
```

## Configure RIP
```
set protocols rip interface eth2
set protocols rip network '172.16.50.0/29'
```

