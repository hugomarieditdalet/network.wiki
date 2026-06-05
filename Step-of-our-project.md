# Steps of our project

## 1. System and network configuration

### 1.1 User management

First, we need to create two users: Alice and Bob, on their own computers. We give them administrator rights with this command: `usermod -aG sudo`.

### 1.2 Local network administration

#### 1.2.1 **network addressing plan**

Then, we created the local network. To do this, first, we assigned an interface to each computer: eth0. We also gave the router two interfaces: eth0 and eth1 for the two subnets. The network configuration is detailed [in Question 11](/hmarieditdal/saereseau/-/wikis/Questions#question-11).

#### 1.2.2 dynamic configuration

At the beginning, we configured the computers using a dynamic configuration with the command `ifconfig <@IP> netmask` to configure the interface, and `ifconfig up` to activate the interface. For example, we have this interface for the router:

![image1.png](uploads/65f3dd2a004b57aeb8a08857d6f23cb5/image1.png){width="512" height="500"}

Now, two computers can communicate within the same subnet, but they cannot communicate across two different subnets. For the two subnets to communicate together, we first need to add the router gateway to each computer using this command: `route add default gw <@IP passerelle>`. Secondly, we need to configure the router so that it forwards packets not intended for it, using this command: `echo 1 > /proc/sys/net/ipv4/ip_forward`. The network is now functional. Each computer can ping any machine in the network. We can use traceroute to see the packet path.

![image2.png](uploads/156eafb9d422e11bc49aa5777e0cef42/image2.png){width="512" height="81"}

And we can use route to see the theoretical path:

![image4.png](uploads/a36327bbb3bac4b63ce4166d7817dad7/image4.png){width="512" height="81"}

#### 1.2.3 static configuration

The problem is that when we reboot each computer, the interfaces vanish and the network breaks. To fix this problem, we need to use a static configuration. The process is similar to the first configuration, except we do not use commands. We write all the information into the file `/etc/network/interfaces` on each machine, as shown in this picture:

![image3.png](uploads/8ca62133182ea653f50a771a1e003327/image3.png){width="512" height="365"}

This example is for the router, but it is the same process for all computers. The only differences are that a computer has just one interface and does not include the line: `up echo 1 > /proc/sys/net/ipv4/ip_forward`. When we are finished, we use the command `systemctl restart networking` to restart the network configuration. Now our network is functional and we can reboot all the machines. The network configuration is saved in a file.

## 2. Server installation and configuration

### 2.1 Nextcloud Service

#### 2.1.1 Installation

In the nextCloud computer, we installed the service nextCloud. First we install snap with apt with this command : apt update and apt install snapd. And then we installed nextCloud with this commande : snap install nextcloud.

And when in our web browser and we tap "[http://+ourip](http://+ourip)" we are connected in the service nextCloud, we create the admin compte "root" with a password.

#### 2.1.2 Security configuration

Then we fix this problems :

* The mimetypes with this command : snap run nextcloud.occ maintenance:repair --include-expensive
* We replace the protocole http with the protocole https .

  This command permit to create a TLS Certificat and his private key :
  * cd /var/snap/nextcloud/common/
  * certgen -common-name \<ncloud_ip\> -host \<ncloud_ip\>

  This command permit to activate the protocola http :
  * snap run nextcloud.enable-https custom -s public.crt private.key public.crt
* We we activate multi-fact authentication in the settings. Now when we connect we have a double authentification

\[image\]

#### 2.1.3 general Configuration.

We changed the settings to :

* Share files with other people with a link with password.
* Reinforce the user password with password policy
* Create a group User IUT
* Creta the user ALice and Bob
* Personalize the Alice and Bob profile

### 2.2 OnlyOffice Service

In the computer Onlyoffice, we install Onlyoffice in the exact same way for NextCloud. We create the secret key with this command :  snap get onlyoffice-ds onlyoffice.jwt-secret , we activate the distance edition with this command : snap set onlyoffice-ds onlyoffice.use-unautorized-storage=true and we replace the protocole http with the protocole https. We can now open OpenOffice in our browser.

\[image\]

### 2.3 Nextcloud Plugins

Thanks to the OnlyOffice Service configuration. We can use the plugin OnlyOffice in the NextCloud computer. For that we install the plugin OnlyOffice and we configure the settings with the OnlyOffice address. Like the picture :  

\[image\]

And now we can modify our files in the browser :  

We install others plugins :  Splash to configure the connexion background 

Passwords to manahe and share passwords.

Secrets to share secrets

Draw.io to edit a diagram

Calendar to share event in a calendar 

FormVox to share surveys

Nextcloud talk to be able to talk with team

Tasks to organise a project with task