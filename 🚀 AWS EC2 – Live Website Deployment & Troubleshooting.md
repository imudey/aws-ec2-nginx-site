

# 🚀 AWS EC2 – Live Website Deployment & Troubleshooting

### Building • Configuring • Troubleshooting • Deploying

\<p align="center">   \<img src="[https://img.shields.io/badge/AWS-EC2-orange?logo=amazonaws&logoColor=white](https://img.shields.io/badge/AWS-EC2-orange?logo=amazonaws\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/NGINX-Web_Server-009639?logo=nginx&logoColor=white](https://img.shields.io/badge/NGINX-Web_Server-009639?logo=nginx\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Cloudflare-DNS\_%26_CDN-F38020?logo=cloudflare&logoColor=white](https://img.shields.io/badge/Cloudflare-DNS_%26_CDN-F38020?logo=cloudflare\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Linux-Server_Administration-FCC624?logo=linux&logoColor=black](https://img.shields.io/badge/Linux-Server_Administration-FCC624?logo=linux\&logoColor=black)" />   \<img src="[https://img.shields.io/badge/Status-Deployed-success](https://img.shields.io/badge/Status-Deployed-success)" /> \</p>

---

## 📌 Project Overview

In this project, I successfully deployed my first live website using Amazon Web Services (AWS), NGINX and Cloudflare.

The objective was to gain hands-on experience deploying a website to a cloud-based server, connecting a custom domain and understanding how web traffic is routed from a domain name to an EC2 instance.

During the deployment, I encountered real-world networking and connectivity issues, including Cloudflare connection errors and SSL configuration challenges.

Working through these issues helped me develop a stronger practical understanding of cloud infrastructure, DNS, web servers and troubleshooting.

---

## 🏗️ Architecture

```text
              Internet User
                    │
                    ▼
              Custom Domain
                    │
                    ▼
           Cloudflare DNS
           Proxy & SSL/TLS
                    │
                    ▼
              AWS EC2
                    │
                    ▼
             NGINX Server
                    │
                    ▼
              Live Website
```

---

## 🛠️ Technologies Used

| Technology | Purpose                             |
| ---------- | ----------------------------------- |
| AWS EC2    | Cloud-based virtual server          |
| NGINX      | Serving website content             |
| Cloudflare | DNS management and traffic proxying |
| Linux      | Server administration               |
| DNS        | Domain name routing                 |
| SSL/TLS    | Secure website connections          |
| HTTP/HTTPS | Web traffic and connectivity        |

---

## 🎯 Project Objectives

- Launch and configure an AWS EC2 instance.
- Install and configure the NGINX web server.
- Deploy website files to a cloud server.
- Connect a custom domain.
- Configure DNS records using Cloudflare.
- Enable Cloudflare proxy mode.
- Understand HTTP and HTTPS traffic.
- Configure SSL/TLS.
- Troubleshoot website connectivity issues.
- Successfully access the website using a custom domain.

---

## ⚙️ Deployment Process

### 1. AWS EC2 Instance

- Launched a cloud-based virtual server using AWS EC2.
- Connected to the instance using SSH.
- Configured the server to host website content.
- Worked with network access and inbound security rules.

### 2. NGINX Configuration

- Installed NGINX on the EC2 instance.
- Configured the web server to serve website files.
- Started and managed the NGINX service.
- Tested website accessibility through the server.

### 3. Custom Domain and DNS

- Connected a custom domain to Cloudflare.
- Configured DNS records to point towards the EC2 instance.
- Enabled Cloudflare proxy mode.
- Learned how domain names are translated into server addresses.

### 4. SSL/TLS Configuration

- Explored secure HTTPS connections.
- Worked through SSL configuration challenges.
- Developed an understanding of secure communication between users, Cloudflare and the origin server.

---

## 🔍 Troubleshooting

### Issue 1 – Cloudflare 521 Error

**Problem**

Encountered a Cloudflare 521 error while accessing the website.

**Understanding the issue**

A 521 error indicates that the origin server refused Cloudflare's connection.

**Key areas investigated**

- NGINX service availability.
- EC2 network configuration.
- Inbound security rules.
- HTTP and HTTPS port accessibility.
- Cloudflare proxy configuration.

**What I learned**

A website can be correctly configured at the DNS level but still fail if the origin server is unable to accept incoming connections.

---

### Issue 2 – Cloudflare 522 Connection Timed Out

**Problem**

After enabling Cloudflare proxy mode, the website returned a 522 connection timeout error.

**Understanding the issue**

A 522 error indicates that Cloudflare could not establish a connection with the origin server within the required time.

**Key areas investigated**

- Network connectivity between Cloudflare and EC2.
- AWS Security Group rules.
- Accessibility of ports 80 and 443.
- Origin server availability.
- Cloudflare proxy behaviour.

**What I learned**

This issue helped me understand the importance of correctly configured network access and how traffic travels between Cloudflare and an AWS-hosted server.

---

### Issue 3 – SSL/TLS Configuration

**Problem**

Encountered challenges configuring secure HTTPS access to the website.

**Key concepts explored**

- HTTP vs HTTPS.
- SSL/TLS encryption.
- Cloudflare SSL modes.
- Communication between Cloudflare and the origin server.
- Secure web traffic.

**What I learned**

SSL configuration is an important part of deploying a production-ready website and requires consideration of both the domain proxy and the origin server.

---

## 📊 Troubleshooting Summary

| Issue              | Area                 | Learning Outcome                   |
| ------------------ | -------------------- | ---------------------------------- |
| Cloudflare 521     | Origin server        | Understanding refused connections  |
| Cloudflare 522     | Network connectivity | Understanding connection timeouts  |
| SSL/TLS            | Web security         | Understanding secure communication |
| DNS configuration  | Domain routing       | Understanding DNS records          |
| Proxy mode         | Traffic routing      | Understanding Cloudflare behaviour |
| EC2 security rules | Cloud networking     | Understanding inbound access       |

---

## 📚 Key Skills Developed

Through this project, I developed practical experience in:

- AWS EC2 deployment.
- Linux server administration.
- NGINX configuration.
- Cloud networking.
- DNS management.
- Custom domain configuration.
- Cloudflare proxying.
- SSL/TLS fundamentals.
- Network troubleshooting.
- Root cause investigation.
- End-to-end website deployment.

---

## 💡 Key Takeaways

This project demonstrated that deploying a website involves much more than uploading website files.

A successful deployment requires multiple components to work together, including:

- Cloud infrastructure.
- Web server configuration.
- Network security.
- DNS routing.
- Domain management.
- SSL/TLS encryption.
- External traffic proxying.

Troubleshooting these issues helped bridge the gap between theoretical cloud knowledge and practical, real-world infrastructure experience.

---

## 🚀 Final Outcome

- Successfully deployed my first live website on AWS.
- Connected a custom domain.
- Configured Cloudflare DNS.
- Gained hands-on experience with SSL/TLS.
- Developed practical troubleshooting skills.
- Improved my understanding of end-to-end cloud infrastructure.

---

## 📈 Future Improvements

- Automate infrastructure deployment using Terraform.
- Implement configuration management using Ansible.
- Introduce CI/CD using GitHub Actions.
- Automate SSL certificate management.
- Implement infrastructure monitoring.
- Explore AWS Application Load Balancers.
- Deploy highly available web infrastructure.
- Containerise the website using Docker.

---

## 🏆 Conclusion

This project was a major milestone in my cloud engineering journey.

Successfully deploying a website from scratch and troubleshooting real-world connectivity issues gave me a much clearer understanding of how cloud infrastructure, networking, DNS and web servers work together.

It was particularly rewarding to see the website go live using my own custom domain after working through the technical challenges.

**This project demonstrates my ability to build, configure, troubleshoot and deploy cloud-based infrastructure while continuously developing practical cloud engineering skills.**

---

## 👨‍💻 Author

Aspiring Cloud / DevOps Engineer

Building practical hands-on experience in:

- AWS
- Terraform
- Linux
- Docker
- Networking
- Cloud Infrastructure
- DevOps

**Learning by building. Growing by troubleshooting.**

