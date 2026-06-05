# Step of our project

## 1 System and network configuration

### 1.1 User management

In a first time we need to create two user : ALice and Bob, in her own computer. We give her the administrator rights with this command : usermod -aG sudo.

### 1.2 Local network administration

Then, we created the local netwotk.

For that, in a first time, we give to each computer an interface : eth0 and we give to the rooter two inerfaces : eth0 and eht1 for the two subnet.

The network configuration is in [the Question 11](Questions#question-11)

At the beguinning we configure the computer with the dynamic configuration with the command : ifconfig \<@IP\> netmask to configure the interface and ifconfig up to active the interface.

For example we have this interface for the rooter

![image1.png](uploads/66d4334bb1483a7d1aac5d73d508f97d/image1.png){width=512 height=500}

**Now two computer can communicate in the same subnet but he can't communicate with two different subnet.**

**So that two subnet communicate together we need to in the first time add the rooter gatway to each computer with this command : "route add default gw \<@IP passerelle\>". In the seconde time we need to configure the rooter for he gives the packages not intended for him with this command : "echo 1 \> /proc/sys/net/ipv4/ip_forward."**