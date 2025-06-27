## Welcome to the SSL Renewal Automation Wiki!

This project provides Bash scripts to monitor and automatically renew Let's Encrypt SSL certificates before they expire. It supports single and multiple domains, and restarts Nginx after renewal to apply the new certificates.


## 📦 Setup Guide

### ✅ Prerequisites

Make sure the following are installed:
* [Certbot](https://certbot.eff.org/)
* Nginx (installed and running)
* Bash, OpenSSL, and cron are available on your system

### 🛠️ Clone and Install

```bash
git clone https://github.com/yourusername/ssl-renewal-automation.git
cd ssl-renewal-automation
chmod +x check_ssl_renew_single.sh check_ssl_renew_multi.sh
```

(Optional) Move scripts to system path:
```bash
sudo mv check_ssl_renew_single.sh /usr/local/bin/
sudo mv check_ssl_renew_multi.sh /usr/local/bin/
```

## 🔧 Configuration
### For Single Domain
Edit the following line in ```check_ssl_renew_single.sh```:
```bash
domain="yourdomain.com"
```

## For Multiple Domains
In ```check_ssl_renew_multi.sh```, modify the domain array:

```bash
domains=("example.com" "another.com" "site.org")
```
Ensure each domain has its certificate installed via Certbot.

## 🕒 Cron Job Setup
Use [crontab.guru](https://crontab.guru/#0_3_*_*_0) to verify timing.

Open your crontab:
```bash
crontab -e
```
### Single Domain Entry
```c
0 3 * * 0 /usr/local/bin/check_ssl_renew_single.sh >> /var/log/ssl_renew_single.log 2>&1
```
### Multiple Domain Entry
```c
0 3 * * 0 /usr/local/bin/check_ssl_renew_multi.sh >> /var/log/ssl_renew_multi.log 2>&1
```

✅ This runs weekly every Sunday at 3:00 AM.


## 📜 Logging
Script logs go to:

```bash
/tmp/cert_renew_single.log      # or /var/log/ssl_renew_single.log
/tmp/cert_renew_multi.log       # or /var/log/ssl_renew_multi.log
```
You can just modify the log path in the script if you need to.

## 🧯 Troubleshooting
### 🔍 Common Issues
Missing Certificate File
Make sure ```/etc/letsencrypt/live/yourdomain.com/fullchain.pem``` exists.

Nginx Restart Fails
Run ```sudo nginx -t``` to test the config. Fix errors before running the script.

Certbot Dry Run Fails
Try:

```bash
sudo certbot renew --dry-run
```

Permission Errors
Ensure scripts are executable and cron has permission to run and restart services.

## ⚙️ Customization
### 🕑 Change Renewal Threshold
Inside the script:

if ```[ "$days_left" -lt 10 ];``` then
Change 10 to your desired threshold in days.

## ✉️ Add Notifications
You can extend the script to:

- Send email alerts using mail or sendmail
- Trigger Slack or Discord webhooks

## 📘 License
Licensed under the MIT License – free to use, modify, and distribute.