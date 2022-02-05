# ARP
### Dumping ARP cache
ON windows use the arp -d command or netsh interface ip delete arpcache. On linux use ip -s -s neigh flush all to clear all ARP entries or arp -d "ip" to clear one entry. These need root or administrator permissions.

