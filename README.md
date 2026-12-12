<p align="center">
  <img src="assets/lang-en-on.svg" width="84" height="28" alt="English">
  <a href="README.es.md"><img src="assets/lang-es-off.svg" width="84" height="28" alt="Spanish"></a>
</p>

# Mario Diaz

Cybersecurity and telecommunications technician based in Madrid. I build Active Directory labs and Python tooling to practise offensive techniques and the detection that goes with them.

<p align="center">
  <img src="https://img.shields.io/badge/Madrid-111111?style=flat-square&logo=googlemaps&logoColor=3492B2" alt="Madrid">
  <a href="https://www.linkedin.com/in/mariodiazd"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
</p>

## Selected work
<details>
<summary><b>egress</b>: black-box DMZ egress advisor</summary>

<br>

- Turns a single edge URL into falsifiable hypotheses about what is reachable behind the DMZ, and splits the report into defended findings and open guesses.
- Python state machine with a graded veracity model, packet budget and per-profile opsec limits. Advises; never exploits.
- Nothing reaches the main list without a direct observation and zero unresolved alternatives.
- 676 automated tests and 217 structural invariant checks.

**Stack:** `Python` `pytest` `Docker` `PowerShell`

[View repository](https://github.com/n0hupsec/egress)

</details>

<details>
<summary><b>ssh-shield</b>: SSH brute-force detection and response for Linux</summary>

<br>

- Detects brute-force attempts and sends alerts by webhook.
- Blocks offending addresses automatically with nftables (IPv4 and IPv6).
- Runs a honeypot that records the credentials attackers try.
- Live dashboard to review alerts and activity.
- 53 automated tests, CodeQL analysis and a hardened systemd service.

```mermaid
flowchart LR
    A[SSH authentication events] --> B[ssh-shield detector]
    B --> C[nftables block]
    B --> D[Webhook alert]
    D --> E[Live dashboard]
    F[Honeypot] --> G[Credentials attempted]
```

**Stack:** `Python` `nftables` `systemd` `GitHub Actions`

[View repository](https://github.com/n0hupsec/ssh-shield)

</details>

<details>
<summary><b>Marketplace-web</b>: full-stack commercial management app</summary>

<br>

- Manages articles, suppliers and offers.
- Angular front end, Spring Boot REST API and a Node/Express authentication service, with MySQL as the database.
- Security review: JWT authentication, SQL injection protection and rate limiting.
- 92 automated tests.

**Stack:** `Angular` `Spring Boot` `Node.js` `MySQL` `Docker`

[View repository](https://github.com/n0hupsec/Marketplace-web)

</details>

## Currently working on

- A multi-forest Active Directory lab to practise enumeration, Kerberos, delegation, lateral movement and forest trusts.
- Security task automation.
- Red team tooling.
- Exploring machine learning to train an AI model focused on Active Directory.

## Tools & Knowledge

<table>
<tr><td width="190"><b>Security testing</b></td><td>
<img src="https://img.shields.io/badge/Kali_Linux-111111?style=flat-square&logo=kalilinux&logoColor=3492B2" alt="Kali Linux">
<img src="https://img.shields.io/badge/Metasploit-111111?style=flat-square&logo=metasploit&logoColor=3492B2" alt="Metasploit">
<img src="https://img.shields.io/badge/Burp_Suite-111111?style=flat-square&logo=burpsuite&logoColor=3492B2" alt="Burp Suite">
<img src="https://img.shields.io/badge/Nmap-111111?style=flat-square" alt="Nmap">
<img src="https://img.shields.io/badge/Wireshark-111111?style=flat-square&logo=wireshark&logoColor=3492B2" alt="Wireshark">
<img src="https://img.shields.io/badge/BloodHound-111111?style=flat-square" alt="BloodHound">
<img src="https://img.shields.io/badge/Impacket-111111?style=flat-square" alt="Impacket">
<img src="https://img.shields.io/badge/OWASP-111111?style=flat-square&logo=owasp&logoColor=3492B2" alt="OWASP">
</td></tr>
<tr><td><b>Network security</b></td><td>
<img src="https://img.shields.io/badge/OPNsense-111111?style=flat-square&logo=opnsense&logoColor=3492B2" alt="OPNsense">
<img src="https://img.shields.io/badge/MikroTik-111111?style=flat-square&logo=mikrotik&logoColor=3492B2" alt="MikroTik">
<img src="https://img.shields.io/badge/GNS3-111111?style=flat-square" alt="GNS3">
</td></tr>
<tr><td><b>Monitoring and detection</b></td><td>
<img src="https://img.shields.io/badge/SIEM-111111?style=flat-square" alt="SIEM">
<img src="https://img.shields.io/badge/IDS-111111?style=flat-square" alt="IDS">
</td></tr>
<tr><td><b>Digital forensics</b></td><td>
<img src="https://img.shields.io/badge/Autopsy-111111?style=flat-square" alt="Autopsy">
<img src="https://img.shields.io/badge/FTK_Imager-111111?style=flat-square" alt="FTK Imager">
<img src="https://img.shields.io/badge/Volatility_2%2F3-111111?style=flat-square" alt="Volatility 2/3">
</td></tr>
<tr><td><b>Virtualization and cloud</b></td><td>
<img src="https://img.shields.io/badge/AWS-111111?style=flat-square&logo=amazonaws&logoColor=3492B2" alt="AWS">
<img src="https://img.shields.io/badge/Hyper--V-111111?style=flat-square" alt="Hyper-V">
<img src="https://img.shields.io/badge/VMware-111111?style=flat-square&logo=vmware&logoColor=3492B2" alt="VMware">
<img src="https://img.shields.io/badge/VirtualBox-111111?style=flat-square&logo=virtualbox&logoColor=3492B2" alt="VirtualBox">
</td></tr>
<tr><td><b>Operating systems</b></td><td>
<img src="https://img.shields.io/badge/Windows_10-111111?style=flat-square&logo=windows&logoColor=3492B2" alt="Windows 10">
<img src="https://img.shields.io/badge/Windows_11-111111?style=flat-square&logo=windows&logoColor=3492B2" alt="Windows 11">
<img src="https://img.shields.io/badge/Windows_Server_2022-111111?style=flat-square" alt="Windows Server 2022">
<img src="https://img.shields.io/badge/Linux-111111?style=flat-square&logo=linux&logoColor=3492B2" alt="Linux">
<img src="https://img.shields.io/badge/Android-111111?style=flat-square&logo=android&logoColor=3492B2" alt="Android">
</td></tr>
<tr><td><b>Development</b></td><td>
<img src="https://img.shields.io/badge/Python-111111?style=flat-square&logo=python&logoColor=3492B2" alt="Python">
<img src="https://img.shields.io/badge/PowerShell-111111?style=flat-square&logo=powershell&logoColor=3492B2" alt="PowerShell">
<img src="https://img.shields.io/badge/Bash-111111?style=flat-square&logo=gnubash&logoColor=3492B2" alt="Bash">
<img src="https://img.shields.io/badge/Git-111111?style=flat-square&logo=git&logoColor=3492B2" alt="Git">
<img src="https://img.shields.io/badge/Docker-111111?style=flat-square&logo=docker&logoColor=3492B2" alt="Docker">
</td></tr>
<tr><td><b>Web development</b></td><td>
<img src="https://img.shields.io/badge/Angular-111111?style=flat-square&logo=angular&logoColor=3492B2" alt="Angular">
<img src="https://img.shields.io/badge/Spring_Boot-111111?style=flat-square&logo=springboot&logoColor=3492B2" alt="Spring Boot">
<img src="https://img.shields.io/badge/Node.js-111111?style=flat-square&logo=nodedotjs&logoColor=3492B2" alt="Node.js">
<img src="https://img.shields.io/badge/MySQL-111111?style=flat-square&logo=mysql&logoColor=3492B2" alt="MySQL">
</td></tr>
<tr><td><b>Standards and regulation</b></td><td>
<img src="https://img.shields.io/badge/ISO_27000-111111?style=flat-square" alt="ISO 27000">
<img src="https://img.shields.io/badge/ENS-111111?style=flat-square" alt="ENS">
<img src="https://img.shields.io/badge/LOPD_%2F_GDPR-111111?style=flat-square" alt="LOPD / GDPR">
<img src="https://img.shields.io/badge/CSIRT-111111?style=flat-square" alt="CSIRT">
<img src="https://img.shields.io/badge/NIS2_Directive-111111?style=flat-square" alt="NIS2 Directive">
</td></tr>
</table>

## Education

- Master's degree in Red Team and AI applied to cybersecurity (in progress)
- CRTP, Certified Red Team Professional (in preparation)
- Full-stack web development bootcamp
- Higher Technician in Telecommunications and Computer Systems

## Languages

<p align="center">
  <a href="https://github.com/n0hupsec?tab=repositories">
    <img src="https://github-stats-extended.vercel.app/api/top-langs/?username=n0hupsec&layout=donut&langs_count=10&hide_border=true&bg_color=0d1117&title_color=3492B2&text_color=FFFFFF&disable_animations=true" width="450" alt="Most used languages"/>
  </a>
</p>
