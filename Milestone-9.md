# Milestone 9 User Provisioning:

## Create Files and Inventories
* Create/download test-users.csv (provided to us) with 100 users
* Create a file called csv_parser.yml to parse a csv file and add users to groups
* Create pw.sh to generate passwords for users
* Edit ansible_production_8.txt to only affect dc-blue5

### Generate Password File
* chmod +x pw.sh
* ./pw.sh ansible/files/test-users.csv > ~/test-users-with-PASSWORDS.csv
* cat ~/test-users-wth-PASSWORDS.csv

