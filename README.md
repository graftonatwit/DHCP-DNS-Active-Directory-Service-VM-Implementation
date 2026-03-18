# DHCP-DNS-Active-Directory-Service-VM-Implementation
Network Administration Virtual Machine Lab
📌 Overview

This project consists of multiple virtual machines configured to simulate a real-world network environment for learning and practicing network administration. The lab includes server and client systems, network services, and security configurations.

The goal of this setup is to gain hands-on experience with:

Network configuration and troubleshooting

Server deployment and management

Authentication and access control

Web and database services

Virtualization and system integration

🧱 Virtual Machine Setup
🔹 Host Machine

OS: Windows 10/11

Virtualization Software: VMware Workstation / VirtualBox

🔹 Virtual Machines
1. 🖧 Domain Controller (DC)

OS: Windows Server 2019/2022

Roles:

Active Directory Domain Services (AD DS)

DNS Server

DHCP Server

Key Functions:

Manages domain users and computers

Assigns IP addresses dynamically

Resolves domain names

2. 🌐 Web Server

OS: Ubuntu Server / Windows Server

Services:

Apache / IIS

Hosts a website (e.g., local business site)

Key Features:

Serves HTTP/HTTPS traffic

Connected to internal network

Can be accessed via browser

3. 🗄️ Database Server

OS: Ubuntu Server / Windows Server

Software:

MySQL / MariaDB

Key Features:

Stores application data

Connected to web server

Supports CRUD operations

4. 💻 Client Machine

OS: Windows 10/11

Purpose:

Simulates an end user

Joined to domain

Used for testing services and policies

🌐 Network Configuration

Network Type: NAT / Host-Only / Bridged

IP Addressing:

Static IPs for servers

DHCP for clients

Example:

DC: 192.168.1.10

Web Server: 192.168.1.20

DB Server: 192.168.1.30

Client: Assigned via DHCP

🔐 Security Features

User authentication via Active Directory

Firewall configurations (Windows Firewall / UFW)

Role-based access control

Secure database connections

Optional: SSH and HTTPS configuration

⚙️ Key Tasks Performed

Installed and configured Active Directory

Created and managed domain users/groups

Set up DHCP scopes and DNS records

Deployed a web server and hosted a site

Connected web server to database

Configured client machine to join domain

Tested connectivity and services

🧪 Testing & Validation

Verified IP assignment via DHCP

Tested DNS resolution (ping, nslookup)

Accessed hosted website from client

Confirmed database connectivity

Validated user login via domain

🚀 How to Run

Start the Domain Controller first

Start Database Server

Start Web Server

Start Client Machine

Log into client using domain credentials

Access services (web app, shared resources, etc.)

🛠️ Tools & Technologies

VMware Workstation / VirtualBox

Windows Server

Ubuntu Server

MySQL / MariaDB

Apache / IIS

Active Directory

📚 Learning Outcomes

Through this lab, I developed skills in:

Network infrastructure setup

Server configuration and management

Troubleshooting network issues

Implementing security best practices

Integrating multiple systems in a network

📌 Future Improvements

Add firewall appliance (e.g., pfSense)

Implement VLAN segmentation

Set up VPN access

Add monitoring tools (Nagios, Wireshark)

Automate deployment using scripts

👤 Author

Trevor Grafton
