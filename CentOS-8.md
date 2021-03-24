## Network Configuration

A different way to configure CentOS's network is using the `nmcli` command. 

To set the IP address for an interface, use the following syntax:

`nmcli con mod <INTERFACE> ipv4.addresses <IP WITH CIDR>`

Ex:

`nmcli con mod ens192 ipv4.addresses 10.0.5.234/24`

Make sure to `systemctl restart NetworkManager` to commit changes!

