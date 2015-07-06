This page describes how the server was set up.

Initially, we followed the setup guide provided by the Rackspace representative.  We ran the secure.sh script to secure our server (DESCRIBE WHAT CHANGES WERE MADE FROM THE DEFAULT SETUP), then added each individual's keys to the authorized_keys file.  To add a new key to the file for SSH access, follow these steps:

First, go to your .ssh directory.  Next you want to generate the key pair, which you can do with the ssh-keygen command.  It will create the id_rsa and id_rsa.pub files, which contain your private and public keys, respectively.  The email is not important, nor do I recommend putting a passphrase on the file.  After that you need to read the id_rsa.pub file and pass the contents to someone who is logged into your virtual machine.  They will paste your key into the next blank line of ~/.ssh/authorized_keys .  Finally you can log in using ssh to your IP server's IP address.

All the commands used are below, in order.

    cd .ssh
    ssh-keygen
    cat id_rsa.pub

Then on the virtual machine, someone with ssh access must navigate to the ./.ssh/authorized_keys file and paste the key in at the next blank line.  After this you may log in from your computer as follows:
    ssh thecodas@166.78.136.48

It may be helpful to add an alias to your linux machine to make this easier:  
    alias sshh="ssh thecodas@166.78.136.48"

 

----------------------------------------------------------------------------------------------

 

Adding to this: a user's ~/.ssh/authorized_keys file allows anyone with that key to log in AS THAT USER. Lets assume you ran toews' ./secure script to create a NON_ROOT_USER user 'webdev'. Thus, if you type the following you will get:

<strong>$ ssh -i ~/.ssh/id_rsa <a href="mailto:root@my.server.ipv4.address">root@my.server.ipv4.address
</a></strong>Welcome to Ubuntu 14.04.2 LTS (GNU/Linux 3.13.0-55-generic x86_64)

 * Documentation:  https://help.ubuntu.com/
Last login: ...
<strong># dir ~/.ssh/authorized_keys</strong>
/root/.ssh/authorized_keys

What this means is that anyone in the /root/.ssh/authorized_keys file will be able to connect via the bash command:

<strong>$ ssh -i ~/.ssh/id_rsa <a href="mailto:root@my.server.ipv4.address">root@my.server.ipv4.address
</a>$ whoami
</strong>root

However, they WILL NOT be able to login via the bash command:

<strong>$ ssh -i ~/.ssh/id_rsa <a href="mailto:webdev@my.server.ipv4.address">webdev@my.server.ipv4.address
</a></strong>Permission denied (publickey).<strong>
</strong>

To do that you must ALSO edit the file under /home/webdev/.ssh/authorized_keys:

<strong># vi /home/webdev/.ssh/authorized_keys
</strong>

 

----------------------------------------------------------------------------------------------

 

One last thing to note is that if you edit /root/.ssh/authorized_keys BEFORE running the ./secure script, then part of the code in there copies the same authorized_keys from root to the new user. Thus if you edit /root/.ssh/authorized_keys BEFORE you run ./secure NON_ROOT_USER then anyone in the original /root/.ssh/authorized_keys will be able to login to the server via either:

<strong>$ ssh -i ~/.ssh/id_rsa <a href="mailto:root@my.server.ipv4.address">root@my.server.ipv4.address
</a></strong>Welcome to Ubuntu 14.04.2 LTS (GNU/Linux 3.13.0-55-generic x86_64)

 * Documentation:  https://help.ubuntu.com/<strong>
# whoami</strong>
root

OR

<strong>$ ssh -i ~/.ssh/id_rsa <a href="mailto:webdev@my.server.ipv4.address">webdev@my.server.ipv4.address
</a></strong>Welcome to Ubuntu 14.04.2 LTS (GNU/Linux 3.13.0-55-generic x86_64)

 * Documentation:  https://help.ubuntu.com/<strong>
$ whoami</strong>
webdev