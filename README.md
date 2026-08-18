# Enterprise Network Security Lab

## 📌 Project Overview

This project demonstrates the design, configuration, and security of an enterprise-style network built using physical and virtual networking infrastructure.

The goal of this lab is to simulate a real-world business network with network segmentation, firewall security, servers, monitoring, virtualization, and secure remote access.

## 🏗️ Lab Architecture

The environment includes:

- Palo Alto Next-Generation Firewall
- Cisco Layer 3 and Layer 2 switches
- Cisco wireless access point
- VMware ESXi
- Proxmox
- Windows Server
- Active Directory Domain Services (AD DS)
- DNS
- IIS Web Server
- DMZ network
- VPN
- Zabbix monitoring
- Python network automation

## 🌐 Network Segmentation

The network is separated into multiple VLANs to improve security and control traffic between different types of devices.

| VLAN | Purpose |
|------|---------|
| VLAN 10 | Wi-Fi / Access Point |
| VLAN 20 | IP Cameras |
| VLAN 30 | Management |
| DMZ | Public-facing servers |

## 🔥 Firewall & Security

Palo Alto firewall is used as the main security gateway.

Security features implemented in this project include:

- Network segmentation
- Security zones
- Inter-VLAN security policies
- NAT
- DMZ isolation
- VPN
- Controlled Internet access
- Firewall logging and monitoring

## 🖥️ Windows Server Infrastructure

Windows Server is used to provide enterprise services including:

- Active Directory Domain Services
- DNS
- Domain-joined Windows clients
- Group Policy
- IIS Web Server

## 🌍 DMZ & Web Server

A separate DMZ network is used for public-facing services.

The IIS web server is isolated from the internal network using Palo Alto security policies and NAT.

## 📊 Network Monitoring

Zabbix is used to monitor network infrastructure, servers, availability, and system performance.

## 🤖 Network Automation

Python and Netmiko are used to automate network administration tasks such as:

- Connecting to Cisco devices using SSH
- Running show commands
- Collecting device information
- Automating configuration changes
- Backing up configurations

## 📷 Network Topology

A detailed network topology diagram will be added here.

## 📁 Project Documentation

This repository will contain:

- Network topology diagrams
- Cisco configurations
- Palo Alto configuration examples
- VLAN documentation
- Firewall policy examples
- Active Directory documentation
- Windows Server configuration
- Zabbix monitoring examples
- Python automation scripts
- Screenshots and testing results

## 🔐 Security Notice

Passwords, API keys, private keys, VPN secrets, license information, and other sensitive information are removed from all configurations and screenshots before being published.

## 🎯 Project Goal

The goal of this project is to demonstrate practical hands-on skills in enterprise networking, network security, system administration, virtualization, monitoring, and network automation.
