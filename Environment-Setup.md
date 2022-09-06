# Cabling in Vcenter
* Right-click on the VM and hit enter settings.
* To change the wiring using the drop-down on the network adapter.
* To add a new network adapter, select Add New Device and then select the wiring. 

# Assign Interfaces in PFsense
* Enter 1 in the Pfsense console.
* Now, the valid interfaces should be shown on screen. Confirm these are the same as the mac address and interfaces assigned in Vcenter.
* Set the Wan and Lan interface to the matching connection.

# Set interface IPs
* Select 2
### Set wan IP
* Select 1
* skip DHCP
* enter wan IP 
* enter subnet mask size
* Enter the upstream gateway
### Set LAN IP
* Select 2
* skip DHCP
* Enter lan IP
* Enter subnet mask size

# Set network information on windows computer.
* Go to IPV4 Properties
* Configure gateway, subnet, and IP address.

# Configuring Pfsense in GUI
* go to the IP of the PfsenseFW and login
* set host and domain names.
* Enter a DNS such as 8.8.8.8

# Topics to investigate
* Deep dive into pfsense OS and capabilities [PFsense Documentation](https://docs.netgate.com/pfsense/en/latest/)

