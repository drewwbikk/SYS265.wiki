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

To join a machine to a domain using Cockpit, install `realmd` on the system. Then, in Cockpit, click "Join Domain" on the System page and enter the domain's information and administrator's credentials.

![image](https://user-images.githubusercontent.com/70914096/112387404-1a72a180-8cc8-11eb-9a8c-117e5988c499.png)

Click [here](https://github.com/drewwbikk/SYS255/wiki/Linux-Domain-Join) to join a Linux machine to a Windows Domain without Cockpit. 

To add domain admins to the sudoers group in linux: add the following line to the sudoers file: 

```
%DOMAIN.NAME\\domain\ admins ALL=(ALL) ALL
```

### Adding remote hosts to Cockpit

To install the Dashboard feature, use the following commands: 

```
sudo yum install cockpit-dashboard
sudo systemctl restart cockpit-socket
```

In the Dashboard, under servers, click the "Add Server" button and enter the hostname or IP address. Cockpit uses SSH to connect, and will first attempt to use the same credentials for the current server. If those fail, it will prompt for credentials for the remote server. 

## Interesting Terms/Topics

### Cockpit

Cockpit is an easy-to-use tool that allows you to manage multiple servers from a single dashboard. It is not intrusive, so it works alongside other management tools without causing issues. Cockpit uses a systemd socket, and it doesn't use any memory when it is not in use. Cockpit's feature to manage multiple servers from one dashboard makes server management intuitive. All thatis required is that cockpit is installed on all remote hosts, and then they can all be managed from that Dashboard, including access to usage stats, network configuration, terminal access, and easy windows domain join. This tool centralizes server management in a unique, non-intrusive way. 

* Source: [Red Hat](https://www.redhat.com/sysadmin/intro-cockpit)

### realmd

realmd is an on demand system DBus (Desktop-Bus) service, which allows callers to configure network authentication and domain membership in a standard way. realmd discovers information about the domain or realm automatically and therefore does not require any complicated configuration in order to join a domain or realm.

realmd configures sssd (or winbind) to do the actual network authentication and user account lookups.

realmd can be integrated with multiple other services to make domain join on Linux easy, like Cockpit and other management services. 

* Source: [FreeDesktop](https://www.freedesktop.org/software/realmd/)

A DBus, or Desktop-Bus service, is a service that allows communication between multiple processes running concurrently on the same machine.

* Source: [FreeDesktop](https://dbus.freedesktop.org/)

### nmcli and nmtui

nmcli is a command-line interface used for managing the NetworkManager service and reporting network status (hence the name: network manager command line interface). nmtui is a Test-based User Interface that can be used instead of nmcli for managing NetworkManager (hence the name: network manager text-based user interface), however it is limited to just configuration rather than also reporting network status. nmcli is useful for more advanced network configuration along with status reporting, and nmtui is useful for intuitive, simple network configuration using a user interface. 

* Source: [Gnome Developer](https://developer.gnome.org/NetworkManager/stable/nmcli.html)

* Source: [UnixArena](https://www.unixarena.com/2015/04/rhel-7-network-management-nmcli-or-nmtui.html)