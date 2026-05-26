---
title: WikiSae
---
# SAE Project: Installation of network services

[[_TOC_]]

## Table of Contents

* [1. Team Presentation](#1-team-presentation)
* [2. Context & Software Overview](#2-context--software-overview)
  * [2.1 Main Softwares](#21-main-softwares)
  * [2.2 Essential Commands Reference](#22-essential-commands-reference)
* [3. Network Architecture & Configuration](#3-network-architecture--configuration)
* [4. Virtual Machines & Services Deployment](#4-virtual-machines--services-deployment)
  * [4.1 Nextcloud & OnlyOffice Integration](#41-nextcloud--onlyoffice-integration)
  * [4.2 Plugins and Additional Tools](#42-plugins-and-additional-tools)
* [5. Portfolio & Conclusion](#5-portfolio--conclusion)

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

### 2.2 Essential Commands Reference

Here are the most important commands used for this project:

```bash
# To start the virtual network
/mnt/netta/apps/vnet/nemu-vnet ncloud



# Checking any ip
ip a

# To save the changes

save()
```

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

eth0 sur office : 192.168.0.2

eth1 sur router : 192.168.1.254

eth0 sur alice : 192.168.1.1

eth0 sur bob : 192.168.1.2

### 3.3 question 13

This address always refers to our own machine.

### 3.4 question 17

Pourquoi ne peut-on toujours pas faire communiquer ncloud et alice ?

### 3.5 question

### 3.6 question

### 3.7 question

### 3.8 question

## 4. Conclusion and portfolio