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

## Cockpit

To use Cockpit (built into CentOS 8), use the following commands: 

```
sudo yum install cockpit
sudo systemctl enable --now cockpit.socket
sudo firewall-cmd --add-service=cockpit --permanent
sudo firewall-cmd --reload
```

Click [here](https://github.com/drewwbikk/SYS255/wiki/Linux-Domain-Join) to join a Linux machine to a Windows Domain.

To add domain admins to the sudoers group in linux: add the following line to the sudoers file: 

```
%DOMAIN.NAME\\domain\ admins ALL=(ALL) ALL
```

### Adding remote hosts to Cockpit. 

To install the Dashboard feature, use the following commands: 

```
sudo yum install cockpit-dashboard
sudo systemctl restart cockpit-socket
```

In the Dashboard, under servers, click the "Add Server" button and enter the hostname or IP address. Cockpit uses SSH to connect, and will first attempt to use the same credentials for the current server. If those fail, it will prompt for credentials for the remote server. 

## Interesting Terms/Topics

### sudoers

pass

### realm

pass

### pass

pass