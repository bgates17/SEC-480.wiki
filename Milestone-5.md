# Cloner Script
* [Code](https://github.com/bgates17/SEC-480/blob/master/cloner.ps1)

## How to use the script
* Download the code and run it using PowerShell
* Type in your vcenter hostname or IP
* Choose Full clone or Linked clone
* Choose folder, host, name, base VM, datastore, and snapshot
* Check vcenter for the new Linked/Full VM

## AD as SSO Provider
* In vCenter go to Menu -> Administration -> Single Sign On -> Configuration
* Edit maximum lifetime to 0 so password won't be changed
* Go to active directory domain and join the domain (ben.local) and use domain admin user/password
* Restart vCenter by going to port 5480 on vCenter and click reboot through actions
* Next go to Identity sources and add an identity source using the correct domain
* Go to users and groups, pick administrators in the group section, and add members
* Switch to ben.local and search for domain admins
* Now domain admin accounts will work on vCenter for logging in