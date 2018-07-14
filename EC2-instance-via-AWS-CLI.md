# The following steps describe the steps to start and run an EC2 instance via AWS CLI



## Install the AWS CLI tools

## Enable the auto-completion - 
`` which `` aws_completer 
`` complete -C '/path/to/aws_completer' aws`` 
`` complete -C '/home/neels/.local/bin/aws_completer' aws`` 

``aws ec2 describe-instances`` 
 
`` aws configure``  

`` aws ec2 describe-regions --output table`` 

## Creating security groups
`` aws ec2 create-security-group --group-name devenv-sg --description "security group for dev env"`` 

## Configuring the security group with ingress port and CIDR
`` aws ec2 authorize-security-group-ingress --group-name devenv-sg --protocol tcp --port 22 --cidr 0.0.0.0/0`` 

## Creating Keypair (If already have generated, skip this process)
`` aws ec2 create-key-pair --key-name devenv.key --query 'KeyMaterial' --output text > devenv-key.pem`` 

## Changing the file permissions for security
`` chmod 400 devenv-key.pem``  

## Running the instance (remember the name of the key pair  correctly)

### Need to provide the AMI image name (commands below to find them, resorted to GUI to find it)
`` aws ec2 describe-images --owners self amazon`` 


`` aws ec2 run-instances --image-id ami-cfe4b2b0 --security-group-ids sg-0c1e687b69cbcd3ce --count 1 --instance-type t2.micro --key-name devenv.key --query 'Instances[0].InstanceId'`` 

`` i-0f6da5de5b1c91eb7`` 
(Returns instance name)

## Finding the public IP address for ssh
`` aws ec2 describe-instances --instance-ids i-0f6da5de5b1c91eb7 --query 'Reservations[0].Instances[0].PublicIpAddress'``
 
`` 18.205.152.37`` 

## ssh into the machine. 
`` ssh -i devenv-key.pem ec2-user@18.205.152.37`` 

## Terminating the instance
`` aws ec2 terminate-instances --instance-ids i-0f6da5de5b1c91eb7 `` 