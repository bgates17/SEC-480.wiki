# Milestone 7.1:
* All of my code and files can be found [here!](https://github.com/bgates17/SEC-480)
## Deploying Servers and Checking Them
* Using cloner2, deploy 3 centos boxes on blue5-lan and put them into the BLUE5 folder
* GET-VM -Name centos-* | Start-VM
* Using GetIP function get the IP's of the 3 boxes and put them into ansible_provision_7.txt
* On fw-blue5 type "show dhcp server statistics" and "show dhcp server leases"
* Configure ansible_provisions_7.txt with centos servers
* Run the playbook using "ansible centos_server -m ping -i ansible_provision_7.txt -u deployer --ask-pass
## Creating an SSH configuration playbook and .yml file
* Do an "eval $(ssh-agent)" and a "ssh-add" command to get your public key
* Create a push-public-key.yml file with public key being pushed into authorized keys
* ansible-playbook -i ./ansible_provision_7.txt -u deployer -K --ask-pass push-public-key.yml
* ssh deployer@10.0.5.75 (should be passwordless)
## Setting up networking
* Create a centos-networking.yml file and a ifcfg-script.j2 file
* Run them using "ansible-playbook -i ansible_provision_7_networking.txt centos-networking.yml"
### SSH not working(Fixed)
* SSH from Xubuntu-WAN to anything on the BLUE-LAN was not working
* To fix it go onto 480-fw5 and type the following
* set protocols static route 10.0.5.0/24 next-hop 10.0.17.6 (or 200 if set to 200)
* This will send anything going to the LAN network to the firewall's WAN interface in BLUE5

# Milestone 7.2:
## Deploying Ubuntu and Checking
* Use cloner2.ps1 to deployer two linked clones of ubuntu
* GET-VM ("ubuntu-*") | Start-VM
* Use GetIP function from utility and put IP's into provision_7 text file under [ubuntu_server]
* Do a test ping using "ansible ubuntu_server -m ping -i ansible_provision_7.txt -u deployer --ask-pass"
## Pushing Public Key
* Change public key .yml file to ubuntu_server instead of centos
* Make sure the public key is right by doing an "eval $(ssh-agent)" and an "ssh-add"
* ansible-playbook -i ./ansible_provision_7.txt -u deployer -K --ask-pass push-public-key.yml
* ssh deployer@10.0.5.79 should be passwordless and same with sudo -i
## Setting up networking
* Changed the ansible_provision_7_networking.txt to include ubuntu servers
* Created an ubuntu config script
* Created an ubuntu .yml file
* ansible-playbook -i ansible_provision_7_networking.txt ubuntu-networking.yml