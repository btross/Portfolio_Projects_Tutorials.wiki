https://github.com/btross/Portfolio_Projects_Tutorials/wiki

https://docs.github.com/en/get-started/start-your-journey/hello-world


# Cybersecurity Learning & Certification Roadmap  

📑 Table of Contents
- #-certification-training-workflow
- #-certifications--suggested-path
- #-topics-to-learn
  - [Core IT/Cber-skills
  - [DevSecOps & Automation](#devsecops--automation[Attack Simulation & Red Team](#attack-simulation--red-teamnks--resources
- #-lab-goals
- [🗒 Misc Notes](#-misc-notesup-prerequisites
- #-attack-surface-management-exercises

---

 ✅ Certification Training Workflow
For each certification:
1. **Watch a course**
2. **Take a practice test**
3. **Review wrong/difficult answers**  
   - Deep dive with flashcards  
   - Additional review
4. **Repeat practice tests until exam-ready**
5. **Schedule exam after finishing course**

---

## 📚 Certifications & Suggested Path
**Foundational**
- Security+
- CCNA (Networking fundamentals)

**Intermediate**
- CySA+ / SC-200 (Security operations / cloud SOC)
- AWS/Azure Fundamentals → Networking → Security Specialty

**Advanced**
- CISSP / CCSP (Security architecture)
- OSCP (Offensive security)
- GIAC certs
- CISM / CISA

**Optional**
- PMP (Project management)
- MSCS Georgia Tech (Master’s)

**Training Platforms**
- Udemy  
- INE  
- Tenable University  
- SentinelOne University  
- S1 IDP YouTube  
- Fortinet Veterans Program  

---

## 🛠 Topics to Learn

### Core IT/Cyber Skills
- Bash / PowerShell scripting
- Python (Boot.dev, Automate the Boring Stuff)
- Networking & network monitoring
- AWS / Azure security & networking
- Elastic / ELK stack
- Burp Suite
- Shodan & Censys
- Nessus & Nmap scanning
- Grafana dashboards
- Flowchart tools (Lucidchart)

### DevSecOps & Automation
- Git & GitHub (workflows, branching, repo management)
- GitHub Actions (security scans: Trivy, Prowler, Snyk)
- GitLab (self-hosted, security scanning)
- Version control for homelab configs
- XML / YAML / TOML
- Scripting: Ansible, Chef, Puppet
- Containers: Docker, Kubernetes
- API basics: POST / PUT / GET

### Cloud Security
- Prowler (AWS/Azure/GCP)
- IAM roles
- Terraform basics
- CIS Benchmarks

### Attack Simulation & Red Team
- Atomic Red Team repo
- Mordor repo
- Openwall Project
- Valgrind

### Database
- PostgreSQL

### AI/ML
- Explore AI/ML integration in homelab

---

## 🔗 Links & Resources
- **GitHub Profiles & Repos**
  - SAM Cavada GitHub (Nessus scan repo)
  - SentinelOne AI-SIEM GitHub repo
  - [CyberSecurity Collection](https://github.com/Berkanktk/CyberSecurity)

ble ASM User Guide
  - ASM Program - ISMS Confluence

- **Open Source Tools**
  - Bohzo’s Tech Blog (list of free tools)

- **Books**
  - ASM book (O’Reilly)

- **Labs**
  - Purple Knight
  - CIS Benchmarks
  - Wazuh / ELK stack
  - pfSense firewall simulation

---

## 🧪 Lab Goals
- Hybrid lab: scanning → asset tracking → reporting (SIEM/SOAR)
- Implement tools from Bohzo’s list
- Run CIS Benchmarks
- Simulate attacks for alerting & automation
- Reporting with Markdown, Excel, Grafana

---

## 🗒 Misc Notes
- Organize desk: large monitor setup, remove laptop clutter
- Bluetooth dongle for AirPods
- Create new email for sign-ups
- Use password manager (local + sync)
- Use Trello / Notion for learning visualization
- Download Udemy courses to iPad for mobile training
- Check Windows 11 version & updates
- Pumpkin patch / car sat (personal reminder)

---

### ✅ Homelab Setup Prerequisites
- Virtualization platform (VirtualBox, VMware, Proxmox)
- VMs simulating internal/external assets (web server, database, AD server)
- Kali Linux or Parrot OS VM for offensive testing
- SIEM/logging solution (Wazuh, ELK stack)
- DNS and firewall simulation (pfSense)

---

### 🔍 Attack Surface Management Exercises
1. **Asset Discovery**
   - Tools: Nmap, Masscan, Shodan API, Amass
   - Exercise: Scan lab network, enumerate IPs/ports, compare tools

2. **Service Enumeration**
   - Tools: Nmap (service/version), WhatWeb, Nikto
   - Exercise: Enumerate services, identify outdated versions

3. **Vulnerability Identification**
   - Tools: OpenVAS, Nessus, Nuclei, Vulners
   - Exercise: Run scans, validate CVEs manually

4. **External Exposure Simulation**
   - Tools: Shodan, Censys
   - Exercise: Simulate public IP exposure, harden system

5. **Attack Surface Reduction**
   - Tools: Firewall rules, segmentation
   - Exercise: Disable unused services, document before/after

6. **Monitoring & Alerting**
   - Tools: Wazuh, ELK, Zeek
   - Exercise: Set alerts for new services, simulate unauthorized service

7. **Reporting & Metrics**
   - Tools: Markdown, Excel, Grafana
   - Exercise: Create report with visualizations of attack surface changes
---

### ✅ Future Updates
- [ ] Add GitHub Actions workflow for automated security scans
- [ ] Include homelab architecture diagram
- [ ] Add badge for “Cert Progress”