# Configure Syslog Server and Client

## Server
Install syslog `sudo yum install rsyslog`

Edit `/etc/rsyslog.conf` and uncomment the below lines. This is a basic config but will be commented out for a better config.
```
$ModLoad imudp
$UDPServerRun 514

$ModLoad imtcp
$InputTCPServerRun 514
```
Start syslog with `sudo systemctl start rsyslog`



## Client

Install syslog `sudo yum install rsyslog`

Create .conf file in `/etc/rsyslog.d/` with the content `user.notice @{server ip}` @=UDP, @@ means TCP.

Restart syslog `sudo systemctl restart rsyslog`

Test logging with `logger -t test message`

