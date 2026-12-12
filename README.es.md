<p align="center">
  <a href="README.md"><img src="assets/lang-en-off.svg" width="84" height="28" alt="English"></a>
  <img src="assets/lang-es-on.svg" width="84" height="28" alt="Spanish">
</p>

# Mario Diaz

Técnico en ciberseguridad y telecomunicaciones, en Madrid. Monto laboratorios de Active Directory y herramientas en Python para practicar técnicas ofensivas y la detección que va con ellas.

<p align="center">
  <img src="https://img.shields.io/badge/Madrid-111111?style=flat-square&logo=googlemaps&logoColor=3492B2" alt="Madrid">
  <a href="https://www.linkedin.com/in/mariodiazd"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
</p>

## Trabajo seleccionado
<details>
<summary><b>egress</b>: asesor black-box de salidas de DMZ</summary>

<br>

- Convierte una sola URL en el borde en hipótesis falsables sobre lo que hay detrás de la DMZ, y separa el informe en hallazgos defendidos y conjeturas abiertas.
- Máquina de estados en Python con modelo de veracidad graduado, presupuesto de paquetes y límites opsec por perfil. Asesora; nunca explota.
- Nada llega a la lista principal sin una observación directa y cero alternativas sin resolver.
- 676 tests automatizados y 217 comprobaciones de invariantes.

**Stack:** `Python` `pytest` `Docker` `PowerShell`

[Ver repositorio](https://github.com/n0hupsec/egress)

</details>

<details>
<summary><b>ssh-shield</b>: detección y respuesta ante fuerza bruta SSH en Linux</summary>

<br>

- Detecta intentos de fuerza bruta y avisa por webhook.
- Bloquea automáticamente las direcciones atacantes con nftables (IPv4 e IPv6).
- Ejecuta un honeypot que registra las credenciales que prueban los atacantes.
- Panel en vivo para revisar alertas y actividad.
- 53 tests automatizados, análisis CodeQL y un servicio systemd endurecido.

```mermaid
flowchart LR
    A[Eventos de autenticación SSH] --> B[detector ssh-shield]
    B --> C[bloqueo nftables]
    B --> D[alerta por webhook]
    D --> E[panel en vivo]
    F[Honeypot] --> G[Credenciales probadas]
```

**Stack:** `Python` `nftables` `systemd` `GitHub Actions`

[Ver repositorio](https://github.com/n0hupsec/ssh-shield)

</details>

<details>
<summary><b>Marketplace-web</b>: aplicación full-stack de gestión comercial</summary>

<br>

- Gestiona artículos, proveedores y ofertas.
- Front end en Angular, API REST en Spring Boot y servicio de autenticación en Node/Express, con MySQL como base de datos.
- Revisión de seguridad: autenticación JWT, protección frente a inyección SQL y limitación de tasa.
- 92 tests automatizados.

**Stack:** `Angular` `Spring Boot` `Node.js` `MySQL` `Docker`

[Ver repositorio](https://github.com/n0hupsec/Marketplace-web)

</details>

## Trabajando actualmente

- Un laboratorio multibosque de Active Directory para practicar enumeración, Kerberos, delegación, movimiento lateral y relaciones de confianza entre bosques.
- Automatización de tareas de seguridad.
- Herramientas de red team.
- Explorar aprendizaje automático para entrenar un modelo de IA centrado en Active Directory.

## Herramientas y conocimientos

<table>
<tr><td width="190"><b>Pruebas de seguridad</b></td><td>
<img src="https://img.shields.io/badge/Kali_Linux-111111?style=flat-square&logo=kalilinux&logoColor=3492B2" alt="Kali Linux">
<img src="https://img.shields.io/badge/Metasploit-111111?style=flat-square&logo=metasploit&logoColor=3492B2" alt="Metasploit">
<img src="https://img.shields.io/badge/Burp_Suite-111111?style=flat-square&logo=burpsuite&logoColor=3492B2" alt="Burp Suite">
<img src="https://img.shields.io/badge/Nmap-111111?style=flat-square" alt="Nmap">
<img src="https://img.shields.io/badge/Wireshark-111111?style=flat-square&logo=wireshark&logoColor=3492B2" alt="Wireshark">
<img src="https://img.shields.io/badge/BloodHound-111111?style=flat-square" alt="BloodHound">
<img src="https://img.shields.io/badge/Impacket-111111?style=flat-square" alt="Impacket">
<img src="https://img.shields.io/badge/OWASP-111111?style=flat-square&logo=owasp&logoColor=3492B2" alt="OWASP">
</td></tr>
<tr><td><b>Seguridad de red</b></td><td>
<img src="https://img.shields.io/badge/OPNsense-111111?style=flat-square&logo=opnsense&logoColor=3492B2" alt="OPNsense">
<img src="https://img.shields.io/badge/MikroTik-111111?style=flat-square&logo=mikrotik&logoColor=3492B2" alt="MikroTik">
<img src="https://img.shields.io/badge/GNS3-111111?style=flat-square" alt="GNS3">
</td></tr>
<tr><td><b>Monitorización y detección</b></td><td>
<img src="https://img.shields.io/badge/SIEM-111111?style=flat-square" alt="SIEM">
<img src="https://img.shields.io/badge/IDS-111111?style=flat-square" alt="IDS">
</td></tr>
<tr><td><b>Forense digital</b></td><td>
<img src="https://img.shields.io/badge/Autopsy-111111?style=flat-square" alt="Autopsy">
<img src="https://img.shields.io/badge/FTK_Imager-111111?style=flat-square" alt="FTK Imager">
<img src="https://img.shields.io/badge/Volatility_2%2F3-111111?style=flat-square" alt="Volatility 2/3">
</td></tr>
<tr><td><b>Virtualización y nube</b></td><td>
<img src="https://img.shields.io/badge/AWS-111111?style=flat-square&logo=amazonaws&logoColor=3492B2" alt="AWS">
<img src="https://img.shields.io/badge/Hyper--V-111111?style=flat-square" alt="Hyper-V">
<img src="https://img.shields.io/badge/VMware-111111?style=flat-square&logo=vmware&logoColor=3492B2" alt="VMware">
<img src="https://img.shields.io/badge/VirtualBox-111111?style=flat-square&logo=virtualbox&logoColor=3492B2" alt="VirtualBox">
</td></tr>
<tr><td><b>Sistemas operativos</b></td><td>
<img src="https://img.shields.io/badge/Windows_10-111111?style=flat-square&logo=windows&logoColor=3492B2" alt="Windows 10">
<img src="https://img.shields.io/badge/Windows_11-111111?style=flat-square&logo=windows&logoColor=3492B2" alt="Windows 11">
<img src="https://img.shields.io/badge/Windows_Server_2022-111111?style=flat-square" alt="Windows Server 2022">
<img src="https://img.shields.io/badge/Linux-111111?style=flat-square&logo=linux&logoColor=3492B2" alt="Linux">
<img src="https://img.shields.io/badge/Android-111111?style=flat-square&logo=android&logoColor=3492B2" alt="Android">
</td></tr>
<tr><td><b>Desarrollo</b></td><td>
<img src="https://img.shields.io/badge/Python-111111?style=flat-square&logo=python&logoColor=3492B2" alt="Python">
<img src="https://img.shields.io/badge/PowerShell-111111?style=flat-square&logo=powershell&logoColor=3492B2" alt="PowerShell">
<img src="https://img.shields.io/badge/Bash-111111?style=flat-square&logo=gnubash&logoColor=3492B2" alt="Bash">
<img src="https://img.shields.io/badge/Git-111111?style=flat-square&logo=git&logoColor=3492B2" alt="Git">
<img src="https://img.shields.io/badge/Docker-111111?style=flat-square&logo=docker&logoColor=3492B2" alt="Docker">
</td></tr>
<tr><td><b>Desarrollo web</b></td><td>
<img src="https://img.shields.io/badge/Angular-111111?style=flat-square&logo=angular&logoColor=3492B2" alt="Angular">
<img src="https://img.shields.io/badge/Spring_Boot-111111?style=flat-square&logo=springboot&logoColor=3492B2" alt="Spring Boot">
<img src="https://img.shields.io/badge/Node.js-111111?style=flat-square&logo=nodedotjs&logoColor=3492B2" alt="Node.js">
<img src="https://img.shields.io/badge/MySQL-111111?style=flat-square&logo=mysql&logoColor=3492B2" alt="MySQL">
</td></tr>
<tr><td><b>Estándares y normativa</b></td><td>
<img src="https://img.shields.io/badge/ISO_27000-111111?style=flat-square" alt="ISO 27000">
<img src="https://img.shields.io/badge/ENS-111111?style=flat-square" alt="ENS">
<img src="https://img.shields.io/badge/LOPD_%2F_GDPR-111111?style=flat-square" alt="LOPD / RGPD">
<img src="https://img.shields.io/badge/CSIRT-111111?style=flat-square" alt="CSIRT">
<img src="https://img.shields.io/badge/NIS2_Directive-111111?style=flat-square" alt="Directiva NIS2">
</td></tr>
</table>

## Educación

- Máster en Red Team e IA aplicada a la ciberseguridad (en curso)
- CRTP, Certified Red Team Professional (en preparación)
- Bootcamp de desarrollo web full-stack
- Técnico Superior en Sistemas de Telecomunicaciones e Informáticos

## Idiomas

<p align="center">
  <a href="https://github.com/n0hupsec?tab=repositories">
    <img src="https://github-stats-extended.vercel.app/api/top-langs/?username=n0hupsec&layout=donut&langs_count=10&hide_border=true&bg_color=0d1117&title_color=3492B2&text_color=FFFFFF&disable_animations=true" width="450" alt="Lenguajes más usados"/>
  </a>
</p>
