<h1 align="center">YunSoo Jin</h1>

<p align="center">
  <b>Cybersecurity · IT infrastructure · Threat intelligence</b><br>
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

I work as an **AI Enablement Specialist** at Monash eSolutions, and I start a Master of Cybersecurity at Monash in February 2027.

I learn security by building it, then writing up what I did, how I checked it worked, and what broke.

**Looking for:** graduate and entry-level roles in security analysis (SOC), threat intelligence, security engineering and IT infrastructure.

## Education

**Monash University**

- **Master of Cybersecurity** · Feb 2027 – Nov 2028 (expected)
- **Bachelor of Computer Science** · Completed Nov 2026

## Featured projects

| Project | What it shows | Skills | Status |
|---|---|---|---|
| [**Honeypot lab**](https://github.com/Ysjin33/homelab-docs/blob/main/03-honeypot.md) · [code](https://github.com/Ysjin33/honeypot-lab) | An isolated trap network where a Kali VM attacks Cowrie and my own Python SSH and HTTP honeypots, with a brute-force detection rule and a packet capture of the final attack run | Python, detection, Wireshark, Docker, `ufw`, networking | Done (Dec 2026) |
| [**Homelab: Proxmox + Active Directory**](https://github.com/Ysjin33/homelab-docs) | A Proxmox hypervisor and Windows Server domain controller (AD DS + DNS), an account-lockout policy verified by the Event 4740 it produces, and helpdesk [runbooks](https://github.com/Ysjin33/homelab-docs/tree/main/runbooks) | Windows Server, AD, Group Policy, PowerShell, Proxmox | Ongoing |
| [**dprk-cti**](https://github.com/Ysjin33/dprk-cti) | North Korean threat intelligence with a Korean-language angle: a written methodology and an alias map across vendor naming (Lazarus and Kimsuky so far) | Threat intel, MITRE ATT&CK, source evaluation, Git | Early |

Each lab write-up has a goal, the steps, a verification and the problems I hit. The repos are public, so they contain no real passwords or keys.

## Skills (things I've actually done)

| Area | Hands-on |
|---|---|
| **Detection & monitoring** | Investigated Windows Security Event 4740 (account lockout); parsed honeypot logs with `jq` and Python; wrote and tested a brute-force detection rule; mapped lab activity to MITRE ATT&CK |
| **Network analysis** | Captured traffic with `tcpdump` and read it in Wireshark; used `nmap` and `hydra` against my own lab |
| **Windows & identity** | Active Directory Domain Services, DNS, Group Policy, user and group administration, PowerShell, account-lockout policy |
| **Linux & virtualisation** | Proxmox VE, Ubuntu Server 24.04 hardening (SSH on a non-default port, `ufw`, systemd socket activation), Docker, isolated bridge networks, VM snapshots and rollback |
| **Threat intelligence** | MITRE ATT&CK mapping, reconciling vendor actor names, source grading, confidence language, IOC defanging, TLP |
| **Programming & tooling** | Python, Bash, Git/GitHub, Markdown|
| **AI / ML** | Machine learning engineering internship; AI enablement at a university IT team |

**Currently strengthening:** Linux, networking and Python fundamentals.

## Certifications

| Certification | Status |
|---|---|
| CompTIA Security+ (SY0-701) | Studying, targeting January 2027 |
| Hack The Box CJCA (Certified Junior Cybersecurity Associate) | Planned, March 2027 |

## Experience

- **AI Enablement Specialist**, Monash eSolutions (current)
- **Chief Operating Officer**, [Monash DeepNeuron](https://www.deepneuron.org/) (2025/2026)
- **Machine Learning Engineer Intern**, [Monash AI Institute](https://www.monash.edu/ai-institute)

## Lab rules

All offensive work stays in my own isolated lab (VMs, intentionally vulnerable targets, CTFs). Threat-intel work uses public sources only.
