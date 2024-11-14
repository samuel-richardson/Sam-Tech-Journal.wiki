# Target overview

|Hostname|IP|Ports|
|--------|--|-----|
|wks-rohan|10.0.6.205|TCP:22,135,139,445,3389,5040|

## Improper Password Policy

### Description

Improper password policy occurs when passwords are reused between accounts and machines. Furthermore, the risk is increased if password complexity is low, allowing them to be brute-forced or cracked from hashes.

### Severity: Critical

### Remediation

To improve the password policy, passwords should not be shared between accounts at different access levels. The user account on one machine should not share the admin password of another. Furthermore, passwords should have a length and individual character complexity requirement such that passwords are not easily guessed with standard wordlists or password guessers.

# Proof of Concept

Port scan of 10.0.6.205.

![{BE43A08D-35F7-4DBC-A473-DF04A4261C44}](https://github.com/user-attachments/assets/0817e0c0-43bc-42bd-a205-7181a3ee0d4b)

The Theoden user password was cracked from Shadowfax, which was previously exploited.

![image](https://github.com/user-attachments/assets/5b74a739-d961-48b5-a578-5062aacc2a4c)

Create a tunnel for rdp traffic on port 3389.

![image](https://github.com/user-attachments/assets/14386964-5cb4-48da-8b3d-1da8e62d655d)

Use the theoden password to login to the theoden-adm account via rdp.

![image](https://github.com/user-attachments/assets/375171e9-9ef1-4274-8b31-a69dc1dfc537)

wks-rohan root-flag.txt

![image](https://github.com/user-attachments/assets/b5f38fe4-a169-4a09-a7b0-08e9e1fbbdee)

wks-rohan user-flag.txt

![image](https://github.com/user-attachments/assets/f5ec84db-8505-4138-aefc-e1e46461d5c8)




