Web Application Firewall (WAF) – Rule Development and Evasion Testing Lab

Overview
This project demonstrates the design, implementation, and testing of a Web Application Firewall (WAF) using ModSecurity on Kali Linux.
The WAF protects a deliberately vulnerable web application (DVWA) from SQL Injection (SQLi) and Cross-Site Scripting (XSS) attacks using custom rules, evasion testing, and iterative tuning.

Team Members
- Abhishek M S
- Akanksha K J
- Mridul Chamoli
- Suraj Balanagouda Nadagoudra

Submitted To:
Mr. Vasudev Jha
Cyber Security Engineer
Infotact Solutions

Project Objectives
- Develop and deploy a ModSecurity-based WAF.
- Detect and block SQLi and XSS payloads.
- Conduct evasion testing using sqlmap and manual payloads.
- Analyze audit logs to fine-tune rule performance.
- Minimize false positives and false negatives through rule optimization.

Components Used
- Apache2 – Web server
- PHP – Application runtime
- MariaDB – DVWA database
- ModSecurity – WAF engine
- OWASP CRS – Core security rule set
- DVWA – Target vulnerable app
- Tools – curl, sqlmap, grep, awk, sed

Setup and Installation
1. Install Required Packages:
   sudo apt install -y apache2 mariadb-server php php-mysqli libapache2-mod-php libapache2-mod-security2 git curl wget unzip sqlmap

2. Install DVWA:
   wget https://raw.githubusercontent.com/IamCarron/DVWA-Script/main/Install-DVWA.sh
   chmod +x Install-DVWA.sh
   sudo ./Install-DVWA.sh
   Access via: http://localhost/DVWA/index.php
   Credentials: Username: admin | Password: password

3. Configure ModSecurity:
   sudo apt install libapache2-mod-security2 -y
   sudo a2enmod headers
   sudo systemctl restart apache2
   sudo nano /etc/modsecurity/modsecurity.conf
   Change SecRuleEngine On
   sudo systemctl restart apache2

4. Install and Configure OWASP CRS:
   sudo rm -rf /usr/share/modsecurity-crs
   sudo git clone https://github.com/coreruleset/coreruleset /usr/share/modsecurity-crs
   sudo mv /usr/share/modsecurity-crs/crs-setup.conf.example /usr/share/modsecurity-crs/crs-setup.conf
   sudo mv /usr/share/modsecurity-crs/rules/REQUEST-900-EXCLUSION-RULES-BEFORE-CRS.conf.example /usr/share/modsecurity-crs/rules/REQUEST-900-EXCLUSION-RULES-BEFORE-CRS.conf

5. Create and Enable Custom Rules:
   sudo nano /etc/apache2/conf-available/modsecurity-custom.conf
   Example Rule:
   SecRule ARGS "(select|union|insert|delete|update)" \
   "id:1001,phase:2,deny,log,status:403,msg:'SQLi attempt detected'"
   sudo a2enconf modsecurity-custom.conf
   sudo systemctl restart apache2

6. Log Monitoring:
   sudo tail -F /var/log/apache2/error.log /var/log/apache2/modsec_audit.log

Evasion and Testing
- Tested manual and automated attacks using sqlmap tamper scripts.
- Evaluated WAF resilience against encoding and whitespace evasion.
- Tuned custom rules iteratively to balance detection accuracy and usability.

Challenges Faced
- Directive placement issues in Apache configurations.
- Rule syntax errors due to missing quotes or escapes.
- High false positives during early testing.
- Complex SQLi obfuscation through tamper scripts.
- Verbose audit logs requiring filtering with awk and sed.

Future Improvements
- Integrate ELK Stack / Splunk for centralized log visualization.
- Adopt CRS anomaly scoring for adaptive detection.
- Automate regression testing using curl/sqlmap scripts.
- Periodic tuning against new payloads and bypass techniques.

Conclusion
The project achieved a functional and hardened WAF capable of detecting and blocking common SQLi and XSS payloads.
It demonstrated the importance of rule precision, the balance between security and usability, and the necessity of continuous evasion testing in modern web defense.

Repository Structure
README.txt
install_dvwa.sh
modsecurity-custom.conf
screenshots/
logs/
waf_report.pdf

License
This repository is intended for educational and research purposes only.
Unauthorized use in production systems is discouraged.

Keywords
Web Application Firewall, ModSecurity, OWASP CRS, DVWA, SQL Injection, Cross Site Scripting, Cybersecurity, Forensics
