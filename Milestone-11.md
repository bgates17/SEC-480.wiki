# Milestone 11 - Super Ubuntu:
## Blow Away ESXi
* Go to http://super-ipmi5.cyber.local
* Login with cncs-sysadmin credentials
* Mount the new ISO file
* I was unable to mount the ISO so Devin did this for me
## Set up Ubuntu
* Do initial set up for Ubuntu: (Micron drive, Install OpenSSH, don't install any snaps) and then reboot
* Change the network settings to (IP = 192.168.3.15, Subnet = 255.255.255.0, Gateway = 192.168.3.250, DNS = 192.168.4.4, 192.168.4.5) in /etc/netplan/00*
* Do a "sudo netplan apply" and check to see if Ip changed
## Passwordless SSH from xUbuntu to Ubuntu
* Make ssh into our ubuntu box passwordless by following these commands from previous keys made
* ssh-agent
* ssh-add ~/Desktop/aws-480-keys/aws-deployer
* ssh-copy-id -i ~/Desktop/aws-480-keys/aws-deployer deployer@super5.cyber.local
* ssh deployer@super5.cyber.local
## Docker
* Follow this guide to install docker: https://docs.docker.com/engine/install/ubuntu/
* Change lsb_release line to "focal \"
* Finish install and test with a hello world
## Create Named User
* sudo adduser ben-adm
* sudo usermod -aG docker ben-adm
* Repeat above for adm and sudo
## Docker Compose
* sudo curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
* chmod +x /usr/local/bin/docker-compose
* docker-compose -v
## SSHFS
### On xUbuntu
* sudo apt install sshfs
* mkdir super5-mount
* sshfs ben-adm@super5:SEC-480/docker super5-mount
* Make a file with VSC in the mount
### On Super5
* git clone (my repo)
* mkdir docker (inside SEC-480)
