# Setting Up DHCP on Windows
### From AD no need to access FS
* On FS01 install dhcp server feature
* On AD install remote DHCP management tools in features. 
* Open DHCP Manger by right clicking FS01
* Go to ipv4 and create a new scope 
* Follow wizard setting the desired values
* Test dhcp server /release/renew if needed