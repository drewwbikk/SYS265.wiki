# Ubuntu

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

Then, use this command to validate the configuration:

`sudo netplan try`

If the configuration is accepted, it is ready to be applied. To apply the settings, use the following command:

`sudo netplan apply`

## Set the Hostname

`hostnamectl set-hostname <new hostname>`

## Disable Root SSH

`sudo vi /etc/ssh/sshd_config`

```
# Authentication: 

PermitRootLogin no
```

`sudo systemctl restart sshd`

## Adding a sudo User

Adding a sudo user in Ubuntu is similar to RHEL. However, the admin groups are different.

To add a sudo user, use the following commands: 

```
sudo adduser <username>
usermod -aG sudo <username>
```

Some guides may suggest adding the user to the "admin" group instead. They are functionally the same, but the admin group is only supported still for backwards compatibility.

# Docker

## Installing Docker

Follow steps 1-3 on [this guide](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04).

## Installing Docker Compose

Follow step 1 on [this guide](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-20-04).

## Helpful Docker Commands

`sudo usermod -aG docker <username>` This adds the user to the docker group, which allows them to use docker commands. 

`docker version` This command is helpful to verify that docker is installed and checking which version is installed.

`docker-compose --version` This command is helpful to verify that docker-compose is installed and checking which version is installed.

`docker run` Run a command in a new container

Helpful Options for `docker run`

* `--detach, -d` This runs the container in the background and prints the container ID.

* `--publish, -p` This publishes the container's port(s) to the host.

* `--interactive, -i` This keeps STDIN (standard input) running even if it's not attached.

* `--tty , -t` This attaches a TTY (pseudo terminal); it connects a user's "terminal" with the stin and stdout stream commonly through a shell.

     * Note: `-i` ad `-t` are commonly used together when running interactive mode, since in the case of the shell, you'd want to be able to issue commands and read the output. 

* `--publish, -P` This publishes all exposed ports to random ports. 

`docker images` This shows the top level docker images, their repository and tags, and their size.

`docker ps` This lists the containers.

`docker stop` This stops a container.

# Reflection

This lab was really interesting to go through. Before Champlain, I have had almost no exposure to Linux, and SYS255 and SEC260 opened me up to the world of Linux and RHEL distros, like CentOS. This lab was the first time I was using the Ubuntu kernel, and Ubuntu Server. It was interesting to go through the setup process, like configuring networking and the hostname, because it showed me how generally, Linux distros are related but not the same. I've used a couple of other Linux distros in SEC350, and I've found the same thing. While command syntax and specific configuration files are different, they are similar in where they are housed, the structure of commands, and what the commands accomplish. 

The best thing to do when you have to learn a new Linux distro is to just play around with it. Google is your friend. Find what other users like and don't like, and don't be surprised if you think the way distro B does something (like network config) is terrible compared to distro A, if you're accustomed to distro A. However, you will find that each distro has its own purpose, and some things will work better on one distro than another.

On top of this, I found containerization to just be generally interesting. I knew that it existed, and have used portable executables before but never really understood what purpose containers serve until the lecture and lab. There are definitely many benefits to using containerization and encapsulation and I am excited to see more real life applications. 