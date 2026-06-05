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

![image5.png](uploads/88a514f59ce68b7d6ed568eccad15799/image5.png){width=512 height=262}

#### 2.1.3 General Configuration

We changed the settings to:

* Share files with other people via a link with a password.
* Reinforce user passwords using a password policy.
* Create a group named "User IUT".
* Create the users Alice and Bob.
* Personalize Alice's and Bob's profiles.

### 2.2 OnlyOffice Service

On the OnlyOffice computer, we installed OnlyOffice in the exact same way as Nextcloud. We generated the secret key with this command: `snap get onlyoffice-ds onlyoffice.jwt-secret`. We activated remote editing with this command: `snap set onlyoffice-ds onlyoffice.use-unauthorized-storage=true` and we replaced the HTTP protocol with the HTTPS protocol. We can now open OnlyOffice in our browser.

![image6.png](uploads/b94dc7210dc9d7d6b14846f40a210dc2/image6.png){width=328 height=190}

### 2.3 Nextcloud Plugins

Thanks to the OnlyOffice service configuration, we can use the OnlyOffice plugin on the Nextcloud computer. To do this, we installed the OnlyOffice plugin and configured the settings with the OnlyOffice address, as shown in the picture:

![image7.png](uploads/b1f85d2618b604be32c16c3c413b805f/image7.png){width=512 height=308}

Now, we can modify our files directly in the browser.

![image8.png](uploads/8f19cd1b7e1f9c0dbf2d37be9ce45196/image8.png){width=342 height=216}

\
We also installed other plugins:

* **Splash:** To configure the connection background.

  ![image9.png](uploads/8137de40ad325e43bf1a3c967ae06971/image9.png){width=236 height=149}
* **Passwords:** To manage and share passwords.

  ![image10.png](uploads/d57638977579deaa5eb0d156aa737b7c/image10.png){width=243 height=135}
* **Secrets:** To share secrets.

  ![image11.png](uploads/f2612afe9c919b5b23d2c58b71b7322a/image11.png){width=293 height=147}
* **Draw.io:** To edit diagrams.

  ![image12.png](uploads/9439845a9d9ce1cb464ddd1802e825d6/image12.png){width=294 height=149}
* **Calendar:** To share events in a calendar.

  ![image13.png](uploads/efde608bbf9aff7867b7e02cf26b6318/image13.png){width=298 height=152}
* **FormVox:** To share surveys.

  ![image14.png](uploads/9b124896c3a9b79e82862cb07b698ab3/image14.png){width=371 height=190}
* **Nextcloud Talk:** To be able to chat with the team.

  ![image15.png](uploads/a8736e03a8f8cc0a3be05c86cd649648/image15.png){width=371 height=190}
* **Tasks:** To organize a project with tasks.

  ![image16.png](uploads/746acee2136ecddf8d129bfdd4b9a879/image16.png){width=373 height=190}

## 3. Client installation and configuration

Now, we installed nextcloud-desktop via apt on Alice's and Bob's computers. After configuration, we have a folder that is connected to Nextcloud. We can now transfer files to Nextcloud.

![image18.png](uploads/610696933fbb4300d5e2b191594ee1f0/image18.png){width=512 height=246}

![image19.png](uploads/3de79437530dec6be4d4403f73fb8256/image19.png){width=236 height=293}

![image17.png](uploads/8089f6fc742a3fc95bb08357f8342284/image17.png){width=462 height=356}<span dir="">![image17.png](https://gitlab-ce.iut.u-bordeaux.fr/hmarieditdal/saereseau/-/wikis/uploads/8089f6fc742a3fc95bb08357f8342284/image17.png){width="319" height="246"}</span>