# Web Application Firewall Deployment and Security Assessment Using DVWA
![Security Project](https://img.shields.io/badge/Project-Cybersecurity-blue)
![WAF](https://img.shields.io/badge/Focus-Web%20Application%20Firewall-red)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![Environment](https://img.shields.io/badge/Environment-Lab%20Simulation-orange)
![License](https://img.shields.io/badge/Purpose-Educational-lightgrey)

---

## Overview

This project evaluates the effectiveness of a Web Application Firewall (WAF) in protecting a vulnerable web application from common web-based attacks. The goal is to demonstrate how security controls reduce risk, block malicious traffic, and improve application resilience.

A vulnerable test environment was intentionally created and tested in a controlled lab setting for cybersecurity learning and analysis.

---

## Objective

* Assess real-world web application vulnerabilities
* Simulate structured attack scenarios
* Measure security improvement after WAF deployment
* Analyze logs and blocked requests
* Demonstrate practical risk mitigation techniques

---

## Lab Environment

* **Target System:** Ubuntu (DVWA deployed)
* **Attacker Machine:** Kali Linux
* **Testing Tool:** Burp Suite
* **Security Control:** SafeLine Web Application Firewall
* **Environment:** Isolated lab setup

---

## Attack Scenarios Tested

* SQL Injection
* Command Injection
* Broken Access Control
* Cross-Site Scripting (XSS)

Each attack was executed **before and after WAF deployment** to compare results.

---

## Key Findings

* Initial testing confirmed multiple exploitable vulnerabilities
* SafeLine WAF successfully detected and blocked malicious requests
* Attack success rate dropped significantly after deployment
* Logs provided visibility into suspicious traffic patterns

This demonstrates how layered security controls strengthen web application protection.

---

## Skills Demonstrated

* Web security testing
* Vulnerability assessment
* Risk analysis
* Log interpretation
* Security control validation
* Lab environment configuration

---

## Disclaimer

All experiments were conducted in a controlled environment strictly for educational and research purposes.
---
