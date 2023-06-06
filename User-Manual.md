Hello, in this section we will cover how to install erpnext using frappe bench on an Amazon EC2 instance!

Step 1: 
Create an EC2 instance t3.micro, 30gb.

Step 2:
ssh to instance using WSL. Bring common directory to wherever key-pair is stored. 
Use this line of code to connect: 
        `sudo ssh -i <name_of_key>.pem ubuntu@<ec2_instance_publicIP>`
Change private key security settings if 



