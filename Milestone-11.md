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