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
```

Here are the screenshot of the most important step of the project:

Question 14)![Dessin sans titre.png](uploads/19f0912cbe59f3082f0b0aef57964b6f/Dessin_sans_titre.png){width="800" height="600"}

Question 19)

![Dessin sans titre\(1\).png](uploads/ab846be971e681d12a5cc7d9c996645c/Dessin_sans_titre_1_.png){width=670 height=501}<span dir="">![Dessin sans titre\(1\).png](https://gitlab-ce.iut.u-bordeaux.fr/hmarieditdal/saereseau/-/wikis/uploads/ab846be971e681d12a5cc7d9c996645c/Dessin_sans_titre_1_.png){width="735" height="550"}</span>

Question 26)

![Dessin sans titre\(3\).png](uploads/5ed6b00cbea3aacbfbbc83ff307e20e8/Dessin_sans_titre_3_.png){width="800" height="600"}

Question 27)

![Dessin sans titre\(1\).png](uploads/f61a260b8f0f7bf015c936a6cab85f63/Dessin_sans_titre_1_.png){width="800" height="600"}

Question 62)

![Dessin sans titre\(1\).png](uploads/227da7f902fdbab73ca11f561daebd9b/Dessin_sans_titre_1_.png){width="800" height="600"}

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

APT is the tool used for Debian and its derivatives to install, update, and remove software from online repositories, it manages dependencies, simplifying the system administration.

### 3.9 question 29

Other Linux distributions use different package managers: Fedora and Red Hat use DNF, openSUSE uses Zypper and Arch Linux uses Pacman.

### 3.10 question 30

The DNF and Zypper package managers use the rpm package format, while Pacman uses the PKG.TAR.ZST format.

### 3.11 question 31

Yes, there are package managers for Windows. The best known are Winget, Chocolatey, and Scoop, which allow you to install, update, and remove software from the command line.

### 3.12 question 32

Yes, macOS also has package managers. The most used are Homebrew, which is the most popular, as well as MacPorts and Fink, which allow you to easily install and manage software from the terminal.

### 3.13 question 43

HTTPS secures communication between a website and a browser using the TLS protocol. X.509 certificates are used to identify the website and are generally issued by recognized certificate authorities. A self-signed certificate is created by the server itself and is not considered trustworthy.

### 3.14 question 46

The alert might be because the Nextcloud server's security certificate was created by itself, and not by a trusted device. And because of this, the browser can't confirm the website's identity and thinks the connection is not safe.

### 3.15 question 48

Two-factor authentication and multi-factor authentication improve security by asking more than just a password. TOTP is a 2FA method where an app generates a code that changes every 30 seconds, like Google Authenticator.

### 3.16 question 49

Google Authenticator, Microsoft Authenticator, Authy and FreeOTP.

### 3.17 question 56

Have I Been Pwned is a website that allows you to check if an email address has been compromised and if there has been a data breach by searching hacking databases.

### 3.18 question 72

To install a plug-in on Nextcloud, log in with administrator, go to the app you want in the catalog, and click on Activate.

## 4. Conclusion and portfolio

In conclusion, we both enjoyed working on this project; we learned a lot about networks and virtual machines, such as IP addresses, HTTPS, 2FA, etc. We worked well together, helping each other throughout the project. We stayed on schedule, progressing by about ten questions per session on average. We tried to write the English wiki ourselves, using translation websites when we were unsure about vocabulary or phrasing.

The portfolio includes screenshots, essential commands, participant profiles, a summary, answers to questions, and a conclusion. The work was completed on time within two weeks.