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