# ☁️ AWS VPC & Secured Apache Web Server Architecture

## 📌 Project Overview
This project demonstrates the design and deployment of a multi-tier custom Virtual Private Cloud (VPC) on AWS. It features a public web server running an automated Apache (`httpd`) installation inside a custom public subnet with strict inbound firewall rules.

---

## 🏗️ Infrastructure Architecture & Specifications

| Component | Resource Name / Configuration | Details / CIDR Block |
| :--- | :--- | :--- |
| **Cloud Provider** | AWS (Amazon Web Services) | Region: `us-east-1` |
| **VPC** | `FinTech-VPC` | `10.0.0.0/16` |
| **Public Subnet** | `Public-Subnet-Web` | `10.0.2.0/24` (Auto-assign Public IP: Enabled) |
| **Private Subnet** | `Private-Subnet-DB` | `10.0.1.0/24` |
| **Security Group** | `Web-SG` | Inbound: SSH (22), HTTP (80) |
| **Compute Instance**| `Web-Server-01` | Amazon Linux 2023 (`t3.micro`) |
| **Web Server** | Apache HTTP Server (`httpd`) | Automated via User Data script |

---

## 🚀 Automation Script (User Data)

```bash
#!/bin/bash
sudo yum update -y
sudo yum install -y httpd
sudo systemctl start httpd
sudo systemctl enable httpd
echo "<h1>Welcome to FinTech Solutions Secured Infrastructure</h1>" > /var/www/html/index.html
