# boromir

| IP Address | Network | Ports |
| -----------|---------| ------ |
| 10.0.6.51 | 10.0.6.0/24| tcp: 80, 22|

## Target Overview

## Websvn 2.6.0 - Remote Code Execution (Unauthenticated)([CVE](https://nvd.nist.gov/vuln/detail/CVE-2021-32305))([ExploitDB](https://www.exploit-db.com/exploits/50042))
### Explanation
websvn < 2.6.0 allows for the execution of shell code using shell metacharacters. This allows for a unauthenticated remote execution of code.
### Severity
Critical: 9.8
### Remediation
The suggested remediation is to update websvn to a stable and patched version greater than 2.6.0 but ideally the latest release.

## Privilege escalation via poor password practices.
### Explanation
The apache authentication password hash was found and easily cracked due to the MD5 format. This password was shared not only by the boromir user but also the root user.
### Severity
High
### Remediation
The suggested fix is to encrypt any hashed passwords with strong encryption furthermore, Apache users, local users, and root users should not share the same password. Changing these to independent passwords is best practice.

## Gaining access through fw-rivendell

* The password to elrond was found in the exploitation of fw-rivendell.
![{8A83DC0D-8ADE-4D54-B44C-6644255C36D2}](https://github.com/user-attachments/assets/c5780b5a-9ebd-4b40-9174-95ef5afb5e3e)

* An simple cronjob elevation allows root on fw-rivendell.

![{F77AC30F-F836-431E-AC43-F2332757DA58}](https://github.com/user-attachments/assets/d295de54-d13d-4cb0-8a9f-c015724f3f4a)

![{BB28C2F0-24AE-48F4-AFF5-A6BE7617461D}](https://github.com/user-attachments/assets/847c4e95-9407-441e-9a09-21e6c16bd123)



## Recon

* Looking for IPs on the network. 

![{EDDD287A-8E9D-4FFA-BCE0-DD76949477DC}](https://github.com/user-attachments/assets/253a300e-af82-4884-8314-d5422d04cd6e)

* Port scan of boromir reveals tcp: 80, 20.

![{46E55993-962D-49D4-8BA5-390C0572F107}](https://github.com/user-attachments/assets/6d5e1eab-197c-4263-a561-59500e4b2efe)

## Exploitation

### Gaining a foothold
* Forwarding port 80 in boromir to 8888.

![{B3CA64D0-C958-432C-A725-651C48F0AF47}](https://github.com/user-attachments/assets/4c178935-f02a-43f0-883d-751b4ca6cc3b)

* websvn 2.6.0 on boromir.

![{975166B5-17D3-470C-ACD3-2EE813728074}](https://github.com/user-attachments/assets/f56fa1e9-246e-4c8f-a8f7-4eb00a624ec8)

* Exploit used to gain a reverse shell to boromir.

![{72E1B4A8-A84E-4D57-9084-2200B3545051}](https://github.com/user-attachments/assets/b60801d2-b221-466f-b1ac-9d3b45224e95)

* Running of script.

![{F05807DC-D91C-4748-A621-1A89431D7EAB}](https://github.com/user-attachments/assets/09af6324-5e24-4380-96d1-0099ceeeba80)

* Invocation of nc listener on elrond and receiving the reverse shell.

![{1371A7F5-550A-46DE-A989-4C793C923265}](https://github.com/user-attachments/assets/63ab2f6d-7e74-49ac-b766-85a62fcc42de)

### Privilege Escalation
* File containing hashed password.

![{4E5FC5BB-D920-431F-8FBB-0420249DB09C}](https://github.com/user-attachments/assets/55e45ffd-011a-412a-b18a-31b19d6f16f8)

```
boromir:$apr1$/dPEVRIP$33jd0o1KAzXVVJaSPDwCV/
```
* Cracked with found password hashcat. This password was used by both root and boromir.

![image](https://github.com/user-attachments/assets/ecc77a15-34fa-465f-b0c6-1391e50fe4f1)

* User flag

![image](https://github.com/user-attachments/assets/00478a45-8f35-4fab-b5ab-3887851143d1)

* root flag

![image](https://github.com/user-attachments/assets/e8bb1527-3505-4939-bf65-6b8774938b23)







