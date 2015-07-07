### # Server Information
* Domain: volumemax.me
* IP: 166.78.136.48
* NS: dns1.registrar-servers.com
*     dns2.registrar-servers.com
* Architecture:          x86_64
* CPU op-mode(s):        32-bit, 64-bit
* Byte Order:            Little Endian
* CPU(s):                8
* Thread(s) per core:    2
* Core(s) per socket:    4
* Vendor ID:             GenuineIntel
* CPU MHz:               2500.000

### # Launching Site
From the /home/thecodas/TheCodas/vmax_src directory, run this command (aliased runserv):   
`     sudo python3 manage.py runserver 166.78.136.48:8000  `  
The site can be loaded from 166.78.136.48:8000 or volumemax.me:8000 after this.

### # Settings
Initially, we followed the setup guide provided by the Rackspace representative.  We ran the following script to secure it:

`#!/bin/bash`

`set -o errexit`

`# Disclaimer: This is not the most secure configuration possible. This script`
`# is only intended to be more secure than the default configuration. No`
`# promises are made about this script preventing your server from getting`
`# owned or your bike getting stolen. The bad guys are still out to get you.`
`# And running this script does not excuse you from writing secure application`
`# code!`
`#`
`# This script assumes you're running it initially as root and logged in using`
`# a key pair. If you didn't, you'll be locked out of your VM.`

`if [ -z "" ]; then`
  `echo "Usage:  NON_ROOT_USER"`
  `echo "Example:  foo"`
  `exit 1`
`fi`

`NON_ROOT_USER=`

`# Upgrade`
`apt-get update`
`apt-get -y upgrade`

`# Disable password login`
`sed -i 's/PermitRootLogin yes/PermitRootLogin no/g' /etc/ssh/sshd_config`
`sed -i 's/#PasswordAuthentication yes/PasswordAuthentication no/g' /etc/ssh/sshd_config`
`service ssh restart`

`# Block all ports except ssh and http/s`
`ufw default deny`
`ufw allow ssh`
`ufw allow http`
`ufw allow https`
`ufw --force enable`

`# Defend against brute force login attempts`
`apt-get -y install fail2ban`

`# Set unattended security upgrades`
`apt-get -y install unattended-upgrades`

`echo 'APT::Periodic::Update-Package-Lists "1";' >> /etc/apt/apt.conf.d/20auto-upgrades`
`echo 'APT::Periodic::Unattended-Upgrade "1";' >> /etc/apt/apt.conf.d/20auto-upgrades`

`# Create a non-root user`
`adduser --shell /bin/bash --gecos "User" --home /home/$NON_ROOT_USER $NON_ROOT_USER`
`adduser $NON_ROOT_USER sudo`

`# Copy the public key to the non-root user`
`mkdir /home/$NON_ROOT_USER/.ssh`
`cp .ssh/authorized_keys /home/$NON_ROOT_USER/.ssh/`
`chown -R $NON_ROOT_USER:$NON_ROOT_USER /home/$NON_ROOT_USER/.ssh`

`echo "Bye bye. Please logout and login again as the non-root user."`

### # Pointing DNS
Currently, the Namecheap DNS servers are being used to point the domain name volumemax.me to the Rackspace IP 166.78.136.48.  The point of contact for changing this setting is Mark Laver (mark.laver@utexas.edu).

### # SSH Access
SSH access is only possible using RSA public/private key encryption.  To add a new key to the file for SSH access, follow these steps:

First, go to your .ssh directory.  Next you want to generate the key pair, which you can do with the ssh-keygen command.  It will create the id_rsa and id_rsa.pub files, which contain your private and public keys, respectively.  The email is not important, nor do I recommend putting a passphrase on the file.  After that you need to read the id_rsa.pub file and pass the contents to someone who is logged into your virtual machine.  They will paste your key into the next blank line of ~/.ssh/authorized_keys .  Finally you can log in using ssh to your IP server's IP address.

All the commands used are below, in order.

    cd .ssh
    ssh-keygen
    cat id_rsa.pub

Then on the virtual machine, someone with ssh access must navigate to the ./.ssh/authorized_keys file and paste the key in at the next blank line.  After this you may log in from your computer as follows:

    ssh thecodas@166.78.136.48

It may be helpful to add an alias to your linux machine in ~/.bashrc to make this easier:  

    alias sshh="ssh thecodas@166.78.136.48"