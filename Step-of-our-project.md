# Step of our project

## 1 System and network configuration

### 1.1 User management

In a first time we need to create two user : ALice and Bob, in her own computer. We give her the administrator rights with this command : usermod -aG sudo.

### 1.2 Local network administration

Then, we created the local netwotk.

For that, in a first time, we give to each computer an interface : eth0 and we give to the rooter two inerfaces : eth0 and eht1  for the two subnet.

The network configuration is in [the Question 11](Questions#question-11)

At the beguinning we configure the computer with the dynamic configuration with the command : ifconfig \<@IP\> netmask to configure the interface and ifconfig up to active the interface.

For example we have this interface for the rooter

**<span dir=""></span>**

# ifconfig up