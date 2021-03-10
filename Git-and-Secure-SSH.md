## Git

Git is a version control software that will track changes in files. Github is a web-based platform that incorporates Git's version control features so they can be used collaboratively. 

### Useful Git commands:

`git config --global user.name "<username>" This tells Git who you are

`git config --global user.email <email>` This tells Git who you are

`git clone <repo>` This clones a repo to your local machine. Ex: `git clone https://github.com/drewwbikk/SYS265`

`git add` This adds a file or directory to staging to be committed. You can add directories with `.`, files with the filename, or the whole repo with `*`.

`git commit` This commits changes, but doesn't push them to a remote repo. Ex: `git commit -m "commit message"`

`git push` This pushes changes to the remote repo

`git status` This will list the files changed and the files that need to still be committed.

`git pull` This will fetch and merge changes on the remote repo to your working directory

### Installing Git on Linux

CentOS/RHEL: `yum install git`

Ubuntu: `apt install git`

### Installing Git on Windows

Visit [this page](git-scm.com/download/win) and download the Git for Windows Setup.

Run the setup. Git will be installed and can then be run on Windows.

## Secure SSH and Keys

To create an RSA keypair:

`ssh-keygen -t rsa -C "<name>"` Ex: `ssh-keygen -t rsa -C "sys265"`

It will prompt for which file to save the key, leave this blank.

You can choose to enter a password, but it is optional. 

A useful thing to do is add the public key to your Git repo, and push it to Github. This will allow you to use one private key and pull down the public key onto machines that you want to be able to SSH into securely. 

I have created a [script](https://github.com/drewwbikk/SYS265/blob/main/linux/centos7/secure-ssh.sh) that, when run, will create an SSH user on a Linux machine and pull the keypair from the cloned GitHub. After that, it will then disable root SSH to increase security. Then, you can use the private key to SSH into any Linux machine that this script is ran on.

In this script, I am creating the user and home directory, pulling from `$1` parameter. After that, I am copying the public key from my cloned repo location. It is important to clone your own repo and change the name of the user and repo first, to customize for your own git repo keys. 

Then, after fixing file permissions and owners, the `sed` commands change `PermitRootLogin` in `/etc/ssh/sshd_config`.

The first `sed` command will remove the `#` in front of `PermitRootLogin` if there is one.

The second `sed` command will change `PermitRootLogin yes` to `PermitRootLogin no`. If it is already no, nothing will be changed. 

The `sed` commands will also create a temporary backup file just in case there is an issue with changing the config file, so the config file can be easily recovered. 