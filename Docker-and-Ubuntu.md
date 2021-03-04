## Networking on Ubuntu

First, create a backup of the config file: 

`sudo cp /etc/netplan/00-installer-config.yaml 00-installer-config.yaml.bak`

Then, using vi or nano, edit the file and input your network information, like this: 

```yaml
network:
ethernets:
 ens160:
  dhcp4: no
  addresses:
  - 10.0.5.12/24
  gateway4: 10.0.5.2
  nameservers:
   addresses: [10.0.5.5]
version: 2
```

## Set the Hostname

`hostnamectl set-hostname <new hostname>`