## Network Configuration

A different way to configure CentOS's network is using the `nmcli` command. 

To set the IP address for an interface, use the following syntax:

`nmcli con mod <INTERFACE> ipv4.addresses <IP WITH CIDR>`

Ex:

`nmcli con mod ens192 ipv4.addresses 10.0.5.234/24`

For other network settings, the syntax is similar. 

Gateway: `ipv4.gateway`

DNS: `ipv4.dns` -Note: Make sure to put the DNS server in "quotes."

DHCP: `ipv4.method manual/auto`

To save changes, use `nmcli con up <INTERFACE>`.

To restart networking, use `systemctl restart NetworkManager`.

You can also use `nmcli networking on/off`. However, do not turn networking off when connected to a system remotely. It will terminate the connection and the network will not automatically restart.


