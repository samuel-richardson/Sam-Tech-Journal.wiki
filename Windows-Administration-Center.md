## Install WAC
* Run `Invoke-WebRequest -Uri https://go.microsoft.com/fwlink/p/?linkid=2194936 -UserBasicParsing -outfile windowsAdminCenter.msi` to downlod the installer.
* Run the MSI file to install Windows Admin Center.
* Run through the setup wizard, and it should be installed.

* Install extensions such as Active Directory and DNS.
![image](https://github.com/user-attachments/assets/204301dc-964d-45ec-b5fc-ad99d1adc129)

## GPO 
* Allow Remote Management
![image](https://github.com/user-attachments/assets/09b21e59-a275-4c99-bfae-8981bea7e014)

* Configure WINRM service to start
![image](https://github.com/user-attachments/assets/db28cc7f-0833-4ba4-97de-744f5d788044)

### Configure the firewall to allow Winrm in the GPO.
![image](https://github.com/user-attachments/assets/a09f2f59-194b-4b6b-ae95-39b79111528f)

![image](https://github.com/user-attachments/assets/251b8cf7-2734-44f0-990e-355126054b76)

![image](https://github.com/user-attachments/assets/9e69699f-e3dd-4723-b39c-58f775453a90)

![image](https://github.com/user-attachments/assets/f93c6037-8e1c-4e04-a2e7-b6ff5c77cef9)

![image](https://github.com/user-attachments/assets/520c7f93-74e0-497f-8703-ef8f2725afa9)





