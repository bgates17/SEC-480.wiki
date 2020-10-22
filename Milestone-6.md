# Blue Network and vyos Provisioning with Ansible:
## Milestone 6.1
* Create a new script called utility.ps1
* Run the script with ". ./utility.ps1"
* Type "connect" to use the connect function and to log into VIServer
* Type "createSwitch -switchName "BLUE5-LAN" -esxi_host "super5.cyber.local"" to connect and use the function
* [utility.ps1](https://github.com/bgates17/SEC-480/blob/master/utility.ps1)
* I also created a cloner2.ps1 script that takes information from my cloner.json file
* To run this you just do a ./cloner2.ps1 and follow the script
* [cloner2.ps1](https://github.com/bgates17/SEC-480/blob/master/cloner2.ps1)

## Milestone 6.2
* Create a function in the utility.ps1 script that can change a network adapter
* Create another function that gets the IP of a VM and prints it in ansible format
* Install ansible and other packages with "sudo apt install ansible sshpass python3-paramiko"
* Create a file called ansible_provision_6.txt with the vyos host in it
* On fw-blue5 do a "set service ssh listen-address 0.0.0.0 to allow ssh from ansible
* In powershell do "ansible vyos -m ping -i ./ansible_provision_6.txt -u vyos --ask-pass" to ping fw-blue5
* I created "config.sh.j2" and "vyos-config.yml" in order to execute the playbook
* The command I used to execute was "ansible-playbook -i ansible_provision_6.txt -u vyos --ask-pass vyos-config.yml
* I then created another playbook for DHCP and a separate config file
* I ran the DHCP script with "ansible-playbook -i ansible_production_6.txt -u vyos --ask-pass vyos-dhcp-config.yml
* All my files can be found [here!](https://github.com/bgates17/SEC-480)