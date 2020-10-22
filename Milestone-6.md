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
*