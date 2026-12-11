# Mario Diaz

Cybersecurity and telecommunications technician based in Madrid. I build Active Directory labs and Python tooling to practise offensive techniques and the detection that goes with them.

[Selected work](#selected-work) · [Currently working on](#currently-working-on) · [Toolbox](#toolbox) · [Education](#education) · [LinkedIn](https://www.linkedin.com/in/mariodiazd)

## Selected work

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
- Preparing the CRTP certification.

## Toolbox

<p align="center">
  <img src="https://img.shields.io/badge/Nmap-111111?style=for-the-badge&logo=nmap&logoColor=39FF14" alt="Nmap">
  <img src="https://img.shields.io/badge/Burp_Suite-111111?style=for-the-badge&logo=burpsuite&logoColor=39FF14" alt="Burp Suite">
  <img src="https://img.shields.io/badge/Metasploit-111111?style=for-the-badge&logo=metasploit&logoColor=39FF14" alt="Metasploit">
  <img src="https://img.shields.io/badge/BloodHound-111111?style=for-the-badge" alt="BloodHound">
  <img src="https://img.shields.io/badge/Impacket-111111?style=for-the-badge" alt="Impacket">
  <img src="https://img.shields.io/badge/Wireshark-111111?style=for-the-badge&logo=wireshark&logoColor=39FF14" alt="Wireshark">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Kali_Linux-111111?style=for-the-badge&logo=kalilinux&logoColor=39FF14" alt="Kali Linux">
  <img src="https://img.shields.io/badge/Ubuntu-111111?style=for-the-badge&logo=ubuntu&logoColor=39FF14" alt="Ubuntu">
  <img src="https://img.shields.io/badge/Windows_Server-111111?style=for-the-badge" alt="Windows Server">
  <img src="https://img.shields.io/badge/Active_Directory-111111?style=for-the-badge" alt="Active Directory">
  <img src="https://img.shields.io/badge/VirtualBox-111111?style=for-the-badge&logo=virtualbox&logoColor=39FF14" alt="VirtualBox">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-111111?style=for-the-badge&logo=python&logoColor=39FF14" alt="Python">
  <img src="https://img.shields.io/badge/PowerShell-111111?style=for-the-badge" alt="PowerShell">
  <img src="https://img.shields.io/badge/Bash-111111?style=for-the-badge&logo=gnubash&logoColor=39FF14" alt="Bash">
  <img src="https://img.shields.io/badge/Git-111111?style=for-the-badge&logo=git&logoColor=39FF14" alt="Git">
  <img src="https://img.shields.io/badge/Docker-111111?style=for-the-badge&logo=docker&logoColor=39FF14" alt="Docker">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Angular-111111?style=for-the-badge&logo=angular&logoColor=39FF14" alt="Angular">
  <img src="https://img.shields.io/badge/Spring_Boot-111111?style=for-the-badge&logo=springboot&logoColor=39FF14" alt="Spring Boot">
  <img src="https://img.shields.io/badge/Node.js-111111?style=for-the-badge&logo=nodedotjs&logoColor=39FF14" alt="Node.js">
  <img src="https://img.shields.io/badge/MySQL-111111?style=for-the-badge&logo=mysql&logoColor=39FF14" alt="MySQL">
</p>

## Education

- Master's degree in Red Team and AI applied to cybersecurity (in progress)
- CRTP, Certified Red Team Professional (in preparation)
- Full-stack web development bootcamp

## Languages

<p align="center">
  <a href="https://github.com/n0hupsec?tab=repositories">
    <img src="https://github-stats-extended.vercel.app/api/top-langs/?username=n0hupsec&layout=donut&langs_count=10&hide_border=true&bg_color=0d1117&title_color=39FF14&text_color=c9d1d9&disable_animations=true" width="450" alt="Most used languages"/>
  </a>
</p>