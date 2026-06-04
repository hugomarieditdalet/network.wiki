---
title: WikiSae
---
# SAE Project: Installation of network services

[[_TOC_]]

---

## 1. Team Presentation

* **Member 1: Swam Bouin** - Role: Network Administrator, enjoys mathematics and AI. Manages the wiki, server-side administration, and screenshots.
* **Member 2: Hugo Marie Dit Dalet** - Role: Project administrator, loves programming, he takes care of the computer network part on this SAE.

---

## 2. Context & Software Overview

### 2.1 Main Softwares

* **Nextcloud:** An open-source platform for storing and sharing files.
* **OnlyOffice:** An online office site integrated with Nextcloud to enable real-time collaborative editing.
* **GitLab:** A platform for hosting and managing web projects from start to finish

### 2.2 Essential Commands Reference and screenshot

Here are the most important commands used for this project:

```bash
# To start the virtual network
/mnt/netta/apps/vnet/nemu-vnet ncloud

# To save the changes
save()

# To restore the last saved of the virtual network
/mnt/netta/apps/vnet/nemu-restore $HOME/vnet/ncloud.tgz

# To configure the ip and the mask of the interface
ifconfig <iface> <@IP> netmask <netmask> 

#
```

Here are the screenshot of the most important step of the project:

Question 14)![Dessin sans titre.png](uploads/19f0912cbe59f3082f0b0aef57964b6f/Dessin_sans_titre.png){width="800" height="600"}

Question 19)

![Dessin sans titre\(1\).png](uploads/ab846be971e681d12a5cc7d9c996645c/Dessin_sans_titre_1_.png){width=737 height=552}

Question 26)

![Dessin sans titre\(3\).png](uploads/5ed6b00cbea3aacbfbbc83ff307e20e8/Dessin_sans_titre_3_.png){width=800 height=600}

Question 27)

![Dessin sans titre\(1\).png](uploads/f61a260b8f0f7bf015c936a6cab85f63/Dessin_sans_titre_1_.png){width=800 height=600}

Question 62)

![Dessin sans titre\(1\).png](uploads/227da7f902fdbab73ca11f561daebd9b/Dessin_sans_titre_1_.png){width=800 height=600}

## 3. Answers to questions

### 3.1 question 8

The sudo command allows you to execute a command with administrator rights; you must type sudo followed by the command to execute.

### 3.2 question 9

A /24 network is a network with a 24-bit network mask, meaning that the first 24 of the 32 bits designate the network portion.

### 3.3 question 10

We can choose 192.168.1.0 for the switch between ncloud and office, and 192.168.2.0 for alice and bob.

### 3.4 question 11

eth0 rooter : 192.168.0.254

eth0 ncloud : 192.168.0.1

eth0 on office : 192.168.0.2

eth1 on router : 192.168.1.254

eth0 on alice : 192.168.1.1

eth0 on bob : 192.168.1.2

### 3.5 question 13

This address always refers to our own machine.

### 3.6 question 17

It didn't work because we didn't use gateway.

### 3.7 question 21

All gateways have disappeared, which means we can no longer ping other networks; all interface configuration has been removed.

### 3.8 question 28

### 3.9 question 29

### 3.10 question 30

### 3.11 question 31

### 3.12 question 32

### 3.13 question 43

### 3.14 question 30

### 3.15 question 30

### 3.16 question 30

### 3.17 question 30

## 4. Conclusion and portfolio