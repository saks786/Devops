# My First Day Learning

* Today I have to learn AWS local stack
* AWS Lambda using Terraform
* Basics of Terraform

First I updated my docker dekstop to the latest version i.e 4.43.1.

## To set up Aws localstack follow the steps:
First u should have docker,python pre-installed in the system.

AWS Localstack- It is a tool which allows u to emulate AWS api in local machine

Difficulty faced during installation was first low disk space and the error of very long file path

##Solution

(For resolving we should go to regedit in windows registry and then navigate to HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\FileSystem where we should set the value of LongPathsEnabled from 0 to 1) and restart the machine.

Localstack supports various AWS services like S3,Lambda,DynamoDb,SNS,SQS etc

to start localstack write command localstack start
various commands- localstack -v, localstack --help


# 15/07/2025

* Terraform integration with AWS
Making account on AWS adding a admin user using IAM for resolving the issue of tab switching.
Terraform installed, Aws CLI installed
Setting the path of terraform in environment variables.
installing various extensions in VS code like hcl(hashcorp)
Exploring various commands of terraform like terraform-init,plan,fmt,apply,destroy.

############################################################################################


# DevOps plan executon
## Week 1

### Learning basics Linux Commands
#### File & Directory management
* ls - list files & directories
* cd - change directory
* pwd - present working directory
* mkdir - make new directory
* rmdir - remove directory
* cp - copy files
* touch - creating empty files
* mv - move files
* find - search for file/directory
* rm - remove files
#### Viewing & editing files
* cat - reading a file
* vim - file editor
* nano - file editor
* grep - to find text in file
* wc - word count
* head/tail - paginated view of file
* less/more - reaf first and last line
#### System monitoring
* top - live view of runnimng resources
* htop - improved top
* uptime - system uptime & load
* vmstat - memory & CPU stats
* watch - re run a command repeatly
* free -h - RAM usage
* du -sh - folder size
* df -h - disk usage space
#### Process Management
* ps - give list of all process
* kill<pid> - kill process  by id
* killall<name> - kill process by name
#### Network commands
* ifconfig - show  interfaces
* ip a - show network interfaces
* ping - to check the network connectivity
* curl<url> - fetch url content
* wget<url> - download file from url  
* scp - securely copy file
* .pem -  privacy enhanced mail
* ss -tuln - show all listening ports
#### Permission & ownership
* chmod - change file permissions
* chown - change file owner
* ls -l -  show permission/ownership
* unmask - show/set default permission mask
#### Package management
* sudo apt upgrade - upgrade packages
* sudo apt install<pkg> - install a package
* sudo apt remove<pkg> - remove a package
* sudo apt update - refresh package index
#### User management
* whoami - print current user
* id - show UID,GID,groups
* adduser - add a new user
* passwd - change/set password
* deluser - remove a user
* su -<user> - switch user
* sudo<cmd> - run as root
#### Logs & Troubleshooting
* who/w - who is logged in
* last - show  login history
* journalctl -xe - view system logs
#### Power utilities
* Alias - set command shortcut
* History - show command history
* man<cmd> - show manual for command
* tar -czf  - compress to tar
* unzip/gunzip - extract archives 


## Week 2
### Important GIT Commands
* git init - initialize new git repository
* git clone <repo url> - clone existing git repo
* git status - check status of changing
* git add <file> - add a file to staging area
* git add . - add all files to staging
* git commit -m message - commit staged changes with message
* git push - push changes to remote repo
* git pull - fetch the changes from remote repo
* git branch - list branches
* git branch<name> - create a new branch
* git checkout<branch> - switch to another branch
* git merge<branch> - merge branch into current branch
* git log - show commit history
* git remote -v  - show remote urls
* git config global user.name - set global username
* git config global user.email - set global email
* git reset --hard - discard all local changes
* git revert<commit> - revert a specific commit 

## Practice:
using gitbash to puch this readme.md file into devops git repo

### Steps
*







