# Lab 2.1 Port Scanning
## with bash - single host single port
* open vcenter02.cyber.local

* open kali box, using viewportal and chrome remote desktop
* Open wireshark
    * select wg0
        * type ```tcp.port==80``` in search bar
* open terminal, type the following in the command line
    * ```bash -c "echo >/dev/tcp/10.0.5.21/80"```
Deliverable 1: take pic of wireshark results

## Multi host and multi port
