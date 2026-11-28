<h1 align="center">YunSoo Jin</h1>

<p align="center">
  <b>Cybersecurity · IT infrastructure · Threat intelligence · AI security</b><br>
  Melbourne, Australia · English / 한국어
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/yunsoo-jin/">LinkedIn</a> ·
  <a href="mailto:ysjin6251@gmail.com">Email</a> ·
  <a href="https://profile.hackthebox.com/profile/019e4aa5-2792-7145-9f03-a9bf448414be">Hack The Box</a> ·
  <a href="https://github.com/Ysjin33/homelab-docs">Homelab docs</a>
</p>

---

## About

I'm studying a Bachelor of Computer Science (2026) and a Master of Cybersecurity (2028) at **Monash University**, and I work in **AI Enablement Specialist at Monash eSolutions**.

I learn security by building it, then writing up what I did, how I checked it worked, and what broke. My public work is a Proxmox homelab with Active Directory, an isolated honeypot network I attack and detect on, and a DPRK threat-intelligence project that uses Korean-language sources.

**Looking for:** graduate and entry-level roles in security analysis (SOC), threat intelligence, security engineering and IT infrastructure.

## Featured projects

| Project | What it shows | Skills | Status |
|---|---|---|---|
| [**Homelab: Proxmox + Active Directory**](https://github.com/Ysjin33/homelab-docs) | A documented lab environment: Proxmox hypervisor, Windows Server domain controller (AD DS + DNS), an account-lockout policy set through Group Policy and verified by the Event 4740 it produces, and helpdesk [runbooks](https://github.com/Ysjin33/homelab-docs/tree/main/runbooks) (password reset, unlock, group membership) | Windows Server, AD, GPO, PowerShell, Proxmox, snapshots | Ongoing |
| [**Honeypot lab**](https://github.com/Ysjin33/homelab-docs/blob/main/03-honeypot.md) | An isolated network (no route to the home LAN) running a Cowrie SSH honeypot in Docker, a Kali attacker VM, and analysis of the JSON logs it records. Next: my own Python honeypot and a detection rule | Linux hardening, Docker, ufw, SSH, networking, `jq`, Python | In progress |
| [**dprk-cti**](https://github.com/Ysjin33/dprk-cti) | North Korean threat intelligence through a Korean-language lens: a written methodology (sourcing, confidence language, defanged indicators) and an alias map reconciling MITRE, Microsoft, CrowdStrike, Mandiant and AhnLab naming | Threat intel, MITRE ATT&CK, source evaluation, Markdown, Git | In progress |

Every write-up has a goal, the steps, a verification, and a table of problems I hit. The lab repo is public, so it contains no admin addresses or credentials.

## Skills (things I've actually done)

| Area | Hands-on |
|---|---|
| **Detection & monitoring** | Triggered and investigated Windows Security Event 4740 (account lockout); parsed Cowrie JSON logs with `jq`; designed a honeypot so every connection is suspicious by default |
| **Windows & identity** | Active Directory Domain Services, DNS, Group Policy, user and group administration, PowerShell, account-lockout policy |
| **Linux, networking & virtualisation** | Proxmox VE, Ubuntu Server 24.04 hardening (SSH on a non-default port, `ufw`, systemd socket activation), Docker, isolated bridge networks, VM snapshots and rollback |
| **Threat intelligence** | MITRE ATT&CK mapping, reconciling vendor actor names, source grading, confidence language, IOC defanging, TLP |
| **Programming & tooling** | Python, Bash, Git/GitHub, Markdown, Burp Suite |
| **AI / ML** | Machine learning engineering internship; AI enablement at a university IT team |

**Currently learning:** Sigma/YARA detection rules, STIX 2.1, attack simulation against my own lab (Kali, Hydra), cryptography, LLM and agent security.

## Certifications and goals

| | Status |
|---|---|
| CompTIA Security+ (SY0-701) | In progress, targeting December 2026 |
| Hack The Box CJCA (Certified Junior Cybersecurity Associate) | Planned, March 2027 |

## Experience

- **AI Enablement Specialist**, Monash eSolutions (current)
- **Chief Operating Officer**, [Monash DeepNeuron](https://www.deepneuron.org/) (2025/2026)
- **Machine Learning Engineer Intern**, [Monash AI Institute](https://www.monash.edu/ai-institute)

## Lab rules

All offensive work stays in my own isolated lab (VMs, intentionally vulnerable targets, CTFs). Threat-intel work uses public sources only.

## Contact

[LinkedIn](https://www.linkedin.com/in/yunsoo-jin/) · [Email](mailto:ysjin6251@gmail.com) · [Hack The Box](https://profile.hackthebox.com/profile/019e4aa5-2792-7145-9f03-a9bf448414be)
