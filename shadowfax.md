# shadowfax
| IP | Ports|
|----|------|
|10.0.6.52 | 22,7070/tcp + 50001/udp|

## CVE-2020-13160([CVE](https://nvd.nist.gov/vuln/detail/CVE-2020-13160))([ExploitDB](https://www.exploit-db.com/exploits/49613))
### Description
AnyDesk before 5.5.3 has a buffer overflow format vulnerability which allows for remote code execution and allowed for remote access to shadowfax.
### Severity: 9.8 Critical
### Remediation
To fix this vulnerability AnyDesk should be updated to the latest version or removed from the system to prevent further remote access.

## CVE-2023-3262([CVE](https://nvd.nist.gov/vuln/detail/CVE-2023-2640))([Exploit](https://github.com/g1vi/CVE-2023-2640-CVE-2023-32629/blob/main/exploit.sh))
### Description a vulnerability in ubuntu overlayfs which skips security checks allows for a local privilege escalation to root.
### Severity: 7.8 High
### Remediation
To fix this vulnerability the system should be updated to a greater version in which this vulnerability is patched. Furthermore, the distribution release should also be updated since 18.04 is longer supported.


## Proof of Concept
## Recon
* Port scan from elrond
![{038857E0-5601-46EE-B19C-53417BA4FD76}](https://github.com/user-attachments/assets/6d38b27b-c03a-4ff3-b16e-6784df2fc2e9)

* Nmap scan of port 7070 revealing the Anydesk program.
![{A568B32B-8907-4B0B-8902-B41790F06C9B}](https://github.com/user-attachments/assets/39f0c00e-16a5-4721-8e62-0690382b77bc)

## Buffer Overflow
* Generating a payload to use in the AnyDesk exploit referenced above.
![image](https://github.com/user-attachments/assets/40cba81a-4cf6-4ea2-a961-031c3b7b2905)

* Running the exploit(Modifications to the original exploit were made to fix python type errors).
![{52284B7D-9FE2-4325-A5B3-E85E21DDC26A}](https://github.com/user-attachments/assets/4b40a650-9448-41f3-a8c9-c06224246f2e)



![image](https://github.com/user-attachments/assets/46395728-e1af-46bb-ba97-eff802d831da)

https://github.com/g1vi/CVE-2023-2640-CVE-2023-32629/blob/main/exploit.sh

![{657E736C-51AA-4303-ABA1-BE9FF64811F8}](https://github.com/user-attachments/assets/128682b3-fe93-4413-9509-f08457c2dab3)




