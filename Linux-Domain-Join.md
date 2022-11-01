# Join a domain with linux
* Install realmd `sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd`
* Join the domain `realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local realm list`
* Test if join worked via ssh username@domain@linuxmachine
* Check if the new machine is in ad users and computers.