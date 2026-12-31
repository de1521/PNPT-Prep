# 🔴 PNPT-Prep — my offensive security study hub

My hands-on prep for the TCM Security **PNPT** and **PJPT** — built *as* I learn, not after. Interactive attack maps, exam-day cheat sheets, and writeups from real lab work.

### 🔗 Open the live hub → **https://de1521.github.io/PNPT-Prep/**
*Best viewed there — the maps and cheat sheets are interactive (search, click-to-copy commands, light/dark).*

---

## 🗺️ Attack Maps
Searchable, phase-by-phase maps of each attack.

| Map | Covers |
|---|---|
| [PNPT Attack Map](https://de1521.github.io/PNPT-Prep/pnpt-attack-map.html) | The full kill chain, OSINT → report |
| [Exam Checklist](https://de1521.github.io/PNPT-Prep/pnpt-checklist-map.html) | Every phase as tickable steps |
| [Linux PrivEsc](https://de1521.github.io/PNPT-Prep/linux-privesc-map.html) | sudo · SUID · cron · caps · cred leaks · kernel |
| [Windows PrivEsc](https://de1521.github.io/PNPT-Prep/windows-privesc-map.html) | Services · tokens · the road to SYSTEM |
| [Windows Credentials](https://de1521.github.io/PNPT-Prep/windows-credentials-map.html) | SAM · LSASS · secretsdump |
| [SAM Dump & Crack](https://de1521.github.io/PNPT-Prep/sam-map.html) | Hives → secretsdump → crack |
| [PrintSpoofer](https://de1521.github.io/PNPT-Prep/printspoofer-map.html) · [Rogue Potato](https://de1521.github.io/PNPT-Prep/rogue-potato-map.html) | SeImpersonate → SYSTEM |
| [Wreath — Web Server](https://de1521.github.io/PNPT-Prep/wreath-webserver-map.html) · [Wreath — Pivot](https://de1521.github.io/PNPT-Prep/wreath-pivot-map.html) | Foothold + internal pivot |
| [Pivoting](https://de1521.github.io/PNPT-Prep/pivoting-map.html) · [File Transfer](https://de1521.github.io/PNPT-Prep/file-transfer-map.html) | Tunnels · moving files |

## 📋 Cheat Sheets
| Sheet | For |
|---|---|
| [PJPT Attack Chain](https://de1521.github.io/PNPT-Prep/pjpt-attack-chain.html) | Full internal-AD kill chain → Domain Controller |
| [Exam Methodology](https://de1521.github.io/PNPT-Prep/pnpt-exam-methodology.html) | 5-phase method + golden rules |
| [Pivot Playbook](https://de1521.github.io/PNPT-Prep/pnpt-pivot-playbook.html) | Full pivot command reference |
| [Pivoting Cheat Sheet](https://de1521.github.io/PNPT-Prep/pivoting-cheatsheet.html) | plink · socat · chisel · sshuttle |
| [Exploit → Shell](https://de1521.github.io/PNPT-Prep/exploit-to-shell-cheatsheet.html) | Public exploit → RCE → shell through a pivot |

## 📝 Writeups
- [Wreath pivot](wreath-pivot-writeup.md) — chisel reverse-SOCKS tunnel → GitStack RCE
- [SAM → Pass-the-Hash](sam-to-pass-the-hash-writeup.md)
- [Windows PrivEsc — SAM](windows-privesc-sam-task11.md) · [Pass-the-Hash](windows-privesc-pass-the-hash-task12.md)
- [Methodology notes](pnpt-methodology.md) · [Pivoting notes](pivoting.md)

---

<sub>Built by Red as part of my PNPT prep · Built with AI assistance for formatting · Licensed CC BY-NC 4.0 — free to use and share with credit, not for sale.</sub>
