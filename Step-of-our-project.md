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

On the Nextcloud computer, we installed the Nextcloud service. First, we installed snap via apt with these commands: `apt update` and `apt install snapd`. Then, we installed Nextcloud with this command: `snap install nextcloud`. When we type `http://<our_IP>` into our web browser, we are connected to the Nextcloud service, where we created the admin account "root" with a password.

#### 2.1.2 Security configuration

Then, we fixed the following problems:

We repaired the mimetypes with this command:\
`snap run nextcloud.occ maintenance:repair --include-expensive`

We replaced the HTTP protocol with the HTTPS protocol. This command allows us to create a TLS certificate and its private key:

cd /var/snap/nextcloud/common/ certgen -common-name \<ncloud_ip\> -host \<ncloud_ip\>

This command allows us to activate the HTTPS protocol:\
`snap run nextcloud.enable-https custom -s public.crt private.key public.crt`

We then activated multi-factor authentication in the settings. Now, when we log in, we have a double authentication process.

\[image\]

#### 2.1.3 General Configuration

We changed the settings to:

* Share files with other people via a link with a password.
* Reinforce user passwords using a password policy.
* Create a group named "User IUT".
* Create the users Alice and Bob.
* Personalize Alice's and Bob's profiles.

### 2.2 OnlyOffice Service

On the OnlyOffice computer, we installed OnlyOffice in the exact same way as Nextcloud. We generated the secret key with this command: `snap get onlyoffice-ds onlyoffice.jwt-secret`. We activated remote editing with this command: `snap set onlyoffice-ds onlyoffice.use-unauthorized-storage=true` and we replaced the HTTP protocol with the HTTPS protocol. We can now open OnlyOffice in our browser.

\[image\]

### 2.3 Nextcloud Plugins

Thanks to the OnlyOffice service configuration, we can use the OnlyOffice plugin on the Nextcloud computer. To do this, we installed the OnlyOffice plugin and configured the settings with the OnlyOffice address, as shown in the picture:

\[image\]

Now, we can modify our files directly in the browser.\
We also installed other plugins:

* **Splash:** To configure the connection background.
* **Passwords:** To manage and share passwords.
* **Secrets:** To share secrets.
* **Draw.io:** To edit diagrams.
* **Calendar:** To share events in a calendar.
* **FormVox:** To share surveys.
* **Nextcloud Talk:** To be able to chat with the team.
* **Tasks:** To organize a project with tasks.