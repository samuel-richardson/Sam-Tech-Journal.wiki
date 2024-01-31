# Configure Syslog Server and Client

## Server
Install syslog `sudo yum install rsyslog`

Edit `/etc/rsyslog.conf` and uncomment the below lines.
```
$ModLoad imudp
$UDPServerRun 514

$ModLoad imtcp
$InputTCPServerRun 514
```
Start syslog with `sudo systemctl start rsyslog`



## Client