# 🔐 Cybersecurity & Homelab Labs Checklist

<details>
<summary>🛡 Cybersecurity & ASM Labs</summary>

1. **Nmap + OpenVAS/Greenbone Scanner Cluster**
   - [ ] Use one Pi as a controller and others as scanning nodes.
   - [ ] Simulate internal/external scans across your homelab.

2. **Mini SIEM with Wazuh or ELK Stack**
   - [ ] Collect logs from other Pi nodes or devices.
   - [ ] Practice log parsing, alerting, and threat detection.

3. **Prowler-like CSPM Simulation**
   - [ ] Run custom scripts to audit mock cloud-like services (e.g., Pi-hosted web apps).
   - [ ] Use Bash/Python to simulate misconfigurations and IAM issues.

4. **Tenable-like Vulnerability Management**
   - [ ] Deploy vulnerable services (e.g., DVWA, Metasploitable) on Pis.
   - [ ] Scan and report using open-source tools.

</details>

---

<details>
<summary>⚙️ Distributed Computing & Automation</summary>

1. **K3s (Lightweight Kubernetes) Cluster**
   - [ ] Deploy containerized apps across Pis.
   - [ ] Practice orchestration, scaling, and security policies.

2. **Ansible Automation Lab**
   - [ ] Use one Pi as a control node to manage others.
   - [ ] Automate patching, user management, and service deployment.

3. **MQTT + Node-RED IoT Security Lab**
   - [ ] Simulate IoT devices and message flows.
   - [ ] Test for insecure protocols, data leaks, and automation triggers.

</details>

---

<details>
<summary>🌐 Networking & Protocol Labs</summary>

1. **Pi-Hole DNS Sinkhole Cluster**
   - [ ] Monitor DNS traffic and block malicious domains.
   - [ ] Practice DNS-based threat detection.

2. **Suricata or Zeek IDS**
   - [ ] Deploy on one or more Pis to monitor traffic.
   - [ ] Analyze packet captures and detect anomalies.

3. **WireGuard VPN Mesh**
   - [ ] Create a secure overlay network between Pis.
   - [ ] Test encryption, routing, and endpoint security.

</details>

---

<details>
<summary>💻 DevSecOps & Scripting</summary>

1. **CI/CD Pipeline with Git + Jenkins or Drone**
   - [ ] Automate code deployment and security checks.
   - [ ] Integrate with static analysis tools.

2. **PowerShell Remoting (via SSH) to Windows endpoints**
   - [ ] Use Pi as a command center to interact with Windows VMs.
   - [ ] Practice remote scripting and endpoint hardening.

3. **Python/Bash Security Tools**
   - [ ] Build custom scripts for scans, parsing, or alerting.
   - [ ] Run them across the cluster for distributed automation.

</details>
