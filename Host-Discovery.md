# Host Discovery
## Host Discovery options
### ping
* This method uses the ping command to to search for IPs
* The following one liner with output the results to the sweep file.
` for i in {2..50} ;do (ping -W 1 -c 10.0.5.$i | grep "bytes from" | cut -d ' ' -f 4 | tr -d :&) ; done > sweep.txt `

### fping
