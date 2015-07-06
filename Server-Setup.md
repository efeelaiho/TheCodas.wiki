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

### # Settings
Initially, we followed the setup guide provided by the Rackspace representative.  We ran the secure.sh script to secure our server (DESCRIBE WHAT CHANGES WERE MADE FROM THE DEFAULT SETUP). 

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