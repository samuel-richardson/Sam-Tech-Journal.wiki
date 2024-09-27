# Tunneling
* port forward local port to remote host via ssh `ssh -o StrictHostKeyChecking -T -R 8800:localhost:8899 trash@10.0.17.164 -i trash` this command is run on in between machine.
* tunnel a local port on attacker machine to remote port via ssh `ssh -N -L 0.0.0.0:8800:10.0.17.200:8899 samuel.richardson@cyber.local@10.0.17.200`