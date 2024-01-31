# Standardizing Timezone
## Configure on Centos 7 and Ubuntu
Edit the `/etc/rsyslog.conf` and uncomment and also remove $ if there the below line.

![image](https://github.com/samuel-richardson/Sam-Tech-Journal/assets/89803620/7e5b30ac-255c-4e8f-bcc4-1a20f55ddd65)

## Configure on Rocky Linux
Edit the `/etc/rsyslog.conf` and comment the below line.

![image](https://github.com/samuel-richardson/Sam-Tech-Journal/assets/89803620/05bad7f7-e504-4b93-a3f7-d0f89a1c0d4c)

## Test
send a test with `logger -t test timeonhost` the output should be accurate and detailed as shown below when checking the log file. Use this method to check each machine.

![image](https://github.com/samuel-richardson/Sam-Tech-Journal/assets/89803620/e9e3fa33-2516-47f1-b246-dad9bfb397ba)




