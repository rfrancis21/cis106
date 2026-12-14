

# Deliverable 2 - Setting Up the Web Server

## 1. Server Hardware Specifications

What are the server hardware specifications (virtual machine settings)?

![Virtual Machine Settings](vmsettings.png)

## 2. Debian Login Screen

What is the Debian Login Screen?

![Debian Login Screen](login.png)

## 3. Server IP Address

What is the IP address of your Debian Server Virtual Machine?

![Server IP](serverip.png)

### UFW (Uncomplicated Firewall)

- **Description**: UFW is a firewall management tool used to control incoming and outgoing network traffic.
- **Formula/Syntax**: `sudo ufw` + `option` + `argument`
- **Examples**:
  - How do you check if the Firewall is running?
    - By using the command `sudo ufw status`
  - How do you disable the Firewall?
    - By using the command `sudo ufw disable`
  - How do you add Apache to the Firewall?
    - By using the command `sudo ufw allow 'Apache'`



## 5. Apache Commands

### A. What is the command you use to check if Apache is running?

**The command is:** `sudo systemctl status apache2`

![Apache Status](apache-status.png)

---

### B. What is the command you use to stop Apache?

**The command is:** `sudo systemctl stop apache2`

![Stop Apache](apache-stop.png)

---

### C. What is the command you use to restart Apache?

**The command is:** `sudo systemctl restart apache2`

![Restart Apache](apache-restart.png)

---

### D. What is the command used to test Apache configuration?

**The command is:** `sudo apache2ctl configtest`

![Apache Config Test](apache-configtest.png)

---

### E. What is the command used to check the installed version of Apache?

**The command is:** `sudo /usr/sbin/apache2 -v`

![Apache Version](apache-version.png)

---

### F. What are some common configuration files for Apache?

**The common configuration files are:** `apache2.conf`, `ports.conf`, `envvars`, and the directories `sites-available`, `mods-available`, and `conf-available`.

![Apache Configuration Files](apache-config-files.png)

---

### G. Where does Apache store logs?

**Apache stores logs in:** `/var/log/apache2/`

**The command is:** `sudo ls -l /var/log/apache2/`

![Apache Log Location](apache-logs-location.png)

---

### H. What are some basic commands we can use to review logs?

**The commands are:**

- `sudo tail -n 20 /var/log/apache2/access.log`
- `sudo tail -n 20 /var/log/apache2/error.log`
- `sudo tail -f /var/log/apache2/access.log`
- `sudo cat /var/log/apache2/access.log`
- `sudo less /var/log/apache2/error.log`
- `sudo grep "error" /var/log/apache2/error.log`

![Review Apache Logs](apache-log-review.png)

