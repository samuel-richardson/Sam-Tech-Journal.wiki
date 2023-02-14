# Ubuntu

## setting static ip
* edit `/etc/netplan/01-netcfg.yaml`
* Un the desired interface


`dhcp4: no`

      `addresses:`

        `- 10.0.5.x`

      `gateway4: 10.0.5.2`

      `nameservers:`

          `addresses: [10.0.5.5]`

* Apply the netplan with `sudo netplan apply`
* Check IP and DNS after configurtation
# Docker