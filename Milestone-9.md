# Milestone 9 User Provisioning:

All code can be found [here!](https://github.com/bgates17/SEC-480)

## Create Files and Inventories
* Create/download test-users.csv (provided to us) with 100 users
* Create a file called csv_parser.yml to parse a csv file and add users to groups
* Create a file called group.csv with group names
* Create a file called provision-groups-accounts.yml
* Create pw.sh to generate passwords for users
* Create ansible_production_9.txt (same as 8 but only affect dc-blue5)

## Generate Password File
* chmod +x pw.sh
* ./pw.sh ansible/files/test-users.csv > ~/test-users-with-PASSWORDS.csv
* cat ~/test-users-wth-PASSWORDS.csv

## On Vanhalen
* Open Server Manager and add dc-blue5 as a computer
* It should show AD DS now and I can go into users and groups
* Add ADDS server remote admin tools to vanhalen
* In Users on ADDS, promote deployer to domain admin

## Run the Playbook
* ansible-playbook -i ansible_production_9.txt -u deployer@blue5.local --ask-pass provision-groups-accounts.yml