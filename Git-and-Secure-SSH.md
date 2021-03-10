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

## SSH

To create an RSA keypair:

`ssh-keygen -t rsa -C "<name>"` Ex: `ssh-keygen -t rsa -C "sys265"

It will prompt for which file to save the key, leave this blank.

You can choose to enter a password, but it is optional. 

## Keys

Stuff