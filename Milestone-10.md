# Milestone 10 - AWS and Ansible:

## Setup of xUbuntu
* Create a named admin user
* Sudo apt install python3-pip
* Sudo pip3 install boto boto3 awscli
* Confirm install with aws --version

## Using AWS CLI
* Go to AWS educate and log in - Go to our classroom
* Click on account detail and click show next to AWS CLI
* Copy and paste the information from here into this file (~/.aws/credentials)
* Type "aws configure" into console
* Default Region = us-east-1
* Output = json
* Type "aws sts get-caller-identity"

## Key Pair
* ssh-keygen -C aws-deployer
* Save to: /home/ben-adm/Desktop/aws-480-keys/aws-deployer
* Create a passphrase
* aws ec2 import-key-pair --key-name aws-deployer-480 --public-key-material fileb://~/Desktop/aws-480-keys/aws-deployer.pub --dry-run
* aws ec2 import-key-pair --key-name aws-deployer-480 --public-key-material fileb://~/Desktop/aws-480-keys/aws-deployer.pub
* Check to see if the keys were imported

## Creating Security Group
* aws ec2 create-security-group --group-name 480SecurityGroup --description "Courtesy of AWS-CLI" --dry-run
* Then actual run
* Check to see if the group was created on the console

## Creating Security Group inbound rules
* aws ec2 authorize-security-group-ingress --group-id sg-08b06687a94154ce0 --protocol tcp --port 443 --cidr 0.0.0.0/0
* aws ec2 authorize-security-group-ingress --group-id sg-08b06687a94154ce0 --protocol tcp --port 22 --cidr 0.0.0.0/0

## Grab the Subnet Info
* aws ec2 describe-subnets
* Grab the SubnetId and VpcId from the first subnet

## On AWS GUI
* Launch Instance and find Ubuntu 20.04
* Copy the ami instance number/name

## Starting the Instance
* aws ec2 run-instance \
* --image-id (ami number/name) \
* --instance-type t2.micro \
* --count 1 \
* --subnet-id (subnet-id from earlier) \
* --key-name aws-deployer-480 \
* --security-group-ids (security group id)
* Check the instances in aws gui

## SSHing into instance
* aws ec2 describe-instances
* Grab the public dns name
* ssh -i Desktop/aws-480-keys/aws-deployer ubuntu@(dns name)

## Freenom DNS
* Go to freenom and register a dns name with the correct IP
* I'm using (bgates17.gq)
* Do an ssh ubuntu@bgates17.gq

## Ansible Ping
* Create a inventory file called ansible-aws.txt
* Install ansible if not done already
* Run ansible aws -m ping -i ansible-aws.txt

## Nginx
* aws ec2 authorize-security-group-ingress --group-id sg-08b06687a94154ce0 --protocol tcp --port 80 --cidr 0.0.0.0/0
* Create nginx.yml
* ansible-playbook -i ansible-aws.txt nginx.yml
* curl www.bgates17.gq | grep Welcome