# 🔐 Task 14 - Linux Server Hardening & Secure Configuration

## 📌 Objective
The objective of this task is to secure a Linux server by applying server hardening techniques to reduce vulnerabilities and protect the system from common cyber attacks.

---

## 🛠 Tools Used
- Ubuntu / Kali Linux
- UFW (Firewall)
- SSH
- Systemctl
- Linux Log Files

---

## 🔎 Steps Performed

### 1️⃣ Reviewed Default System Configuration
- Checked system users using:
cat /etc/passwd

- Checked running services:
systemctl list-units --type=service --state=running

- Checked open ports:
ss -tulnp


---

### 2️⃣ Removed Unused Users & Restricted Sudo
- Deleted unused users:
sudo deluser username

- Verified sudo access:
getent group sudo

- Applied Least Privilege principle.

---

### 3️⃣ Disabled Root Login & Secured SSH
- Edited SSH configuration:
sudo nano /etc/ssh/sshd_config

- Changed:
PermitRootLogin no
PasswordAuthentication no

- Restarted SSH:
sudo systemctl restart ssh

- Configured SSH key-based authentication.

---

### 4️⃣ Updated System & Enabled Auto Updates
- Updated packages:
sudo apt update && sudo apt upgrade -y

- Enabled automatic security updates:
sudo apt install unattended-upgrades
sudo dpkg-reconfigure unattended-upgrades


---

### 5️⃣ Configured Firewall (UFW)
- Installed UFW:
sudo apt install ufw

- Allowed SSH:
sudo ufw allow 22

- Enabled firewall:
sudo ufw enable

- Verified status:
sudo ufw status


---

### 6️⃣ Disabled Unnecessary Services
- Listed enabled services:
systemctl list-unit-files --type=service

- Disabled unused services:
sudo systemctl disable servicename
sudo systemctl stop servicename


---

### 7️⃣ Secured File Permissions
- Secured sensitive files:
sudo chmod 600 /etc/shadow
sudo chmod 644 /etc/passwd

- Checked world writable files:
sudo find / -type f -perm -o+w


---

### 8️⃣ Reviewed System Logs
- Checked authentication logs:
sudo cat /var/log/auth.log

- Checked failed login attempts:
sudo grep "Failed password" /var/log/auth.log


---

# ✅ Linux Hardening Checklist

✔ Reviewed users and services  
✔ Removed unused accounts  
✔ Restricted sudo access  
✔ Disabled root login  
✔ Enabled SSH key authentication  
✔ Updated system packages  
✔ Enabled automatic updates  
✔ Configured firewall  
✔ Disabled unnecessary services  
✔ Secured file permissions  
✔ Monitored authentication logs  

---

# 🎯 Interview Questions & Answers

### 🔹 What is server hardening?
Server hardening is the process of securing a server by reducing its attack surface through configuration changes, patching, and removing unnecessary services.

### 🔹 Why disable root login?
Root login provides full system access. Disabling it prevents brute-force attacks and unauthorized administrative access.

### 🔹 What is Least Privilege?
Users should have only the minimum permissions required to perform their tasks.

### 🔹 What is the purpose of a firewall?
A firewall filters incoming and outgoing network traffic and blocks unauthorized access.

### 🔹 What are the risks of unused services?
Unused services increase the attack surface and may contain vulnerabilities that attackers can exploit.

---

# 📈 Final Outcome

After completing this task:
- The server is secured against brute-force attacks.
- Attack surface is reduced.
- Unauthorized access risk is minimized.
- Security monitoring is improved.
