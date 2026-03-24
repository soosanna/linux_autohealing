# linux_autohealing
# Linux Auto-Healing System using AWS EC2

## 📌 Project Overview

This project demonstrates an auto-healing system on a Linux server hosted on AWS EC2. The system monitors the Nginx service and automatically restarts it if it fails.

## 🚀 Features

* Linux server deployment on AWS EC2
* Nginx web server setup
* Bash script for service monitoring
* Auto-healing (automatic restart on failure)
* Cron job automation (runs every minute)
* Logging system for tracking service status
* CloudWatch alarm for monitoring CPU usage
* SNS email notification for alerts

## 🛠️ Technologies Used

* AWS EC2
* Linux (Ubuntu)
* Bash Scripting
* Cron Jobs
* Nginx
* AWS CloudWatch
* AWS SNS

## 📂 Project Structure

* nginx_monitor.sh  → Monitoring & auto-healing script
* nginx_monitor.log → Log file

## ⚙️ How It Works

1. The script checks if Nginx is running.
2. If Nginx is down, it automatically restarts the service.
3. Cron job executes the script every minute.
4. Logs are generated for monitoring.
5. CloudWatch sends alerts for system-level issues.

## 🔧 Commands Used

### Install Nginx

sudo apt update -y
sudo apt install nginx -y

### Start Service

sudo systemctl start nginx

### Cron Job

* * * * * /bin/bash /home/ubuntu/nginx_monitor.sh

## 📊 Outcome

* Achieved automated service recovery
* Reduced manual intervention
* Implemented real-time monitoring and alerting

## 🎯 Learning Outcome

* Linux system administration
* Automation using Bash scripting
* AWS cloud monitoring
* Troubleshooting real-world issues

---

✅ This project demonstrates real-world DevOps and cloud engineering practices.
