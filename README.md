# NEON MEDUSA
![neon medusa preview](medusa.jpg)

<p align="center">
  <strong>70+ Real Brute Force Modules – Cyberpunk Neon Theme</strong><br>
  <em>"Unleash the serpent. Strike with precision." – Mr.X</em>
</p>

## Introduction
NEON MEDUSA v2.2.1 is a comprehensive multi-protocol brute force attack tool designed for security professionals, penetration testers, and security researchers. With **70+ real brute force modules**, it covers network protocols, databases, web applications, CMS platforms, cloud services, and social media. The tool features intelligent auto-detection of target type, a built-in wordlist generator, hash cracking, session resume, and a sleek cyberpunk neon interface. NEON MEDUSA is optimized for **Termux (Android)**, Linux, Windows, and Kali Linux—**no root required**.

## Installation
```bash
$ pkg update -y && pkg upgrade -y
$ pkg install git python -y
$ pip install paramiko requests mysql-connector-python psycopg2 pymssql pymongo redis ldap3 pysnmp
$ git clone https://github.com/Whomrx666/Neon-medusa.git
$ cd Neon-medusa
$ python3 install.py
```

## Run manually
```bash
$ python3 neon-medusa.py
```

## Features
- **70+ Brute Force Modules** – SSH, FTP, Telnet, MySQL, PostgreSQL, MSSQL, MongoDB, Redis, SMTP, RDP, VNC, SMB, LDAP, SNMP, and many more.
- **Web Application Attacks** – WordPress, Joomla, Drupal, Magento, PrestaShop, OpenCart, phpBB, MyBB, vBulletin, XenForo, Roundcube, OwnCloud, NextCloud, Webmin, cPanel, GitLab, Jenkins, etc.
- **Intelligent Auto-Detection** – Smart URL analysis and port scanning to automatically suggest target type and module.
- **Built-in Wordlist Generator** – Create custom wordlists based on name, birthdate, and extra keywords.
- **Hash Cracker** – Crack MD5, SHA1, and SHA256 hashes.
- **Session Resume** – Save and resume interrupted attacks automatically.
- **Default Wordlists** – 500 users × 500 passwords (250,000 combinations) embedded.
- **Multi-Threading** – Configurable thread count for speed and efficiency.
- **Proxy Support** – Use proxy lists for distributed testing.
- **Command-Line Interface** – Run attacks directly from the terminal.
- **Cyberpunk Neon UI** – Minimalist borderless interface with neon colors.
- **Termux Optimized** – Works flawlessly on Android without root.

## Menu Options
| #  | Option | Description |
|----|--------|-------------|
| 1  | Brute Force Attack (Standard Protocols) | Attack SSH, FTP, MySQL, etc. |
| 2  | Auto-Scan & Attack | Scan target, auto-detect service, then attack |
| 3  | Smart Wordlist Generator | Generate custom wordlists |
| 4  | Hash Cracker | Crack MD5, SHA1, SHA256 hashes |
| 5  | Resume Session | Continue interrupted attacks |
| 6  | Web App & Social Media Brute Force | Attack WordPress, Joomla, etc. |
| 7  | Help & Documentation | Detailed help guide |
| 8  | About | Information about the tool |
| 9  | Exit | Quit the program |

## Command-Line Usage
```bash
# Basic syntax
python3 neon-medusa.py -t <target> -M <module> -U <userlist> -P <passlist>

# SSH brute force
python3 neon-medusa.py -t 192.168.1.1 -M ssh -U users.txt -P pass.txt

# WordPress brute force
python3 neon-medusa.py -t example.com -M wordpress -U users.txt -P pass.txt

# MySQL on custom port with 20 threads
python3 neon-medusa.py -t 10.0.0.1 -M mysql -p 3307 -T 20 -U users.txt -P pass.txt

# Resume interrupted attack
python3 neon-medusa.py --resume
```

## Instructions
1. **Install** the tool using the commands above.
2. **Run** `python3 neon-medusa.py` to start the interactive menu.
3. **For standard brute force** – choose option 1, select a module, provide target, port, threads, and wordlist.
4. **For auto-detection** – choose option 2, enter a URL or IP, and let the tool scan and suggest a module.
5. **For web apps** – choose option 6, pick a web app module, and attack.
6. **Wordlist generation** – use option 3 to create custom wordlists.
7. **Hash cracking** – use option 4 to crack MD5/SHA1/SHA256 hashes.
8. **Resume** – use option 5 to continue a previous attack.
9. **Review results** – successful cracks are saved in `medusa_cracked.log`.

## Observation
This tool is intended for **educational and authorized security testing purposes only**. Unauthorized use against systems you do not own or have explicit permission to test is illegal. The author assumes no responsibility for misuse or damage caused by this tool. Always obtain written permission before conducting any security assessment.

### Original Author
<a href="https://github.com/Whomrx666"><img src="https://img.shields.io/badge/Original-Author-brightgreen.svg" alt=""/></a>

### <<< If you copy, then give me the credits >>>

## CONNECT WITH ME :

[![Website](https://img.shields.io/badge/WEBSITE-VISIT-red?style=for-the-badge&logo=google-chrome)](https://whomrx.pages.dev)<br>
[![Blog](https://img.shields.io/badge/BLOG-VISIT-red?style=for-the-badge&logo=blogger)](https://whomrxhackers.blogspot.com)<br>
[![Twitter](https://img.shields.io/badge/TWITTER-FOLLOW-red?style=for-the-badge&logo=x)](https://twitter.com/whomrx666)<br>
[![WhatsApp](https://img.shields.io/badge/WHATSAPP-CHATME-red?style=for-the-badge&logo=whatsapp)](https://wa.me/6285926601133?text=Halo%2C%20Mr.X)<br>
[![Facebook](https://img.shields.io/badge/FACEBOOK-LIKE-red?style=for-the-badge&logo=facebook)](https://www.facebook.com/whomrx.666)<br>
[![Telegram](https://img.shields.io/badge/TELEGRAM-CONNECT-red?style=for-the-badge&logo=telegram)](https://t.me/Whomr_X)<br>
[![Gmail](https://img.shields.io/badge/GMAIL-CONTACT-red?style=for-the-badge&logo=gmail)](mailto:whomrx666@gmail.com)<br>
[![TikTok](https://img.shields.io/badge/TIKTOK-FOLLOW-red?style=for-the-badge&logo=tiktok)](https://www.tiktok.com/@whomr.x)

**If you want to donate, click on the button**<br>
<a href="https://saweria.co/whomrx"><img title="Donate" src="https://img.shields.io/badge/Donate-Neon%20Medusa-yellow?style=for-the-badge&logo=github"></a>

---

<p align="left">
  <img src="https://img.shields.io/badge/Thank_you_for_visiting!-808080?style=for-the-badge&logo=github" alt="Thanks badge"/>
</p>