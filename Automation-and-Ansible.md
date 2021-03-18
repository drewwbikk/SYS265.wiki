## Installing Ansible

To install Ansible: `sudo apt install ansible sshpass python3-paramiko`

Use `ansible --version` to check that Ansible is installed.

## Preparing Hosts for Automation

To make life easier, create a password-protected RSA keypair that will allow passwordless ssh. 

`ssh-keygen -t rsa -C "<name>"` Ex: `ssh-keygen -t rsa -C "sys265"`

Then, use `ssh-copy-id` to copy the public key to the other hosts to allow SSH.

`ssh-copy-id -i ~/.ssh/id_rsa.pub <user>@<host>`

`ssh-agent` will allow you to decrypt your private key for a certain amount of time so that you only have to type the password every so often. In this example, it is 14400 seconds (4 hours). 

`eval $(ssh-agent)` This checks if ssh-agent is running, and runs it if not.

`ssh-add -t 14400`

Now, you can ssh into your remote machines temporarily without entering a password. 

``

### Linux

### Windows

## Ansible Playbooks

### Webmin

### Apache

### Chocolatey