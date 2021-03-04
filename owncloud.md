## Installation Guide

Network Configuration: 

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

First, create a directory to store the necessary files. 

`mkdir my_owncloud`

Create a [docker-compose.yml](https://github.com/drewwbikk/SYS265/blob/main/docker-compose.yml) file, like the one linked. 

The key things in this docker-compose file to note are:

* ports: `8080:80` is the configuration that redirects port 8080 when browsing to the server to 80 when connected to the host. 

* database username and password: create a database username and password and use them at `<DATABASE USERNAME>` and `<DATABASE PASSWORD>`

To start the application, use the following command: 

`docker-compose up -d`

This command will start the application and `-d` will run the containers in the background.

Then, nagivate to `http://hostname:8080` and log into ownCloud with `admin/admin`.