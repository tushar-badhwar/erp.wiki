Hello, in this section we will cover how to install erpnext using frappe bench on an Amazon EC2 instance!

Step 1: 
Create an EC2 instance t3.medium, 30gb, security groups with https, http rules, ssh on my IP.

Step 2:
* ssh to instance using WSL. Bring common directory to wherever key-pair is stored. 
* Use this line of code to connect: `sudo ssh -i <name_of_key>.pem ubuntu@<ec2_instance_publicIP>`
* Change private key security settings if the ssh connection throws a security error of private key being too open.
* If everything works fine, it should ask you to enter root user password
* Connection is established if you see the directory as `ubuntu<ip>$`

Step 3:
* Install python on EC2 instance using the following lines of code:
   * `sudo apt-get install python3`
   * `sudo apt-get install python3-setuptools`
   * `sudo apt-get install python3-pip`

Step 4:
* Install Maria DB
   * `sudo apt-get update` : this will update the OS on EC2, usually returning no updates needed.
   * `sudo apt-get install mariadb-server`
   * Check the status of the database server with the following command `sudo systemctl status mariadb`
   * Should the status return disabled, run this command: `sudo systemctl enable mariadb` . You do not need to run it if the status says enabled with a green dot
   * Check version of Maria DB with this command `mysql –V`
   * Securely install server with this command: `sudo mysql_secure_installation`
   * Set password and other settings according to your requirement
   * Maria DB is installed successfully! Run it using this command `sudo service mysql restart`

Step 4:
* Install redis using this command `sudo apt-get install redis-server`

Step 5: 
* Install Node.js
   * Install Node.js verion 14 by this command: `curl -sL https://deb.nodesource.com/setup_14.x | bash -`
   * Install npm using this command: `sudo apt-get install npm`
   * Run these set of commands to update to latest version of Node.js
       * `sudo npm cache clean -f`
       * `sudo npm install -g n`
       * `sudo n stable`
       * `sudo n latest`
   * Run this command to install yarn `sudo npm install -g yarn`
   * Shutdown connection to server using `sudo shutdown -r 0` and then reconnect using step 1

Step 6:
From this point on you can reference the following steps to install frappe bench: https://frappeframework.com/docs/v14/user/en/installation







