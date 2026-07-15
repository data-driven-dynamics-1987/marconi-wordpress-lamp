<div align="center">

# 🌐 WordPress LAMP Stack + Ghost on Docker + NGINX Reverse Proxy

### Hardened multi-VM web hosting proof of concept — Apache/MySQL/PHP WordPress build, containerized Ghost blog, and an NGINX reverse proxy tying it all together

![Ubuntu](https://img.shields.io/badge/Ubuntu-20.04%20LAMP-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Rocky Linux](https://img.shields.io/badge/Rocky%20Linux-8%20%C3%97%202-10B981?style=for-the-badge&logo=rockylinux&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Ghost%20Container-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![NGINX](https://img.shields.io/badge/NGINX-Reverse%20Proxy-009639?style=for-the-badge&logo=nginx&logoColor=white)
![WordPress](https://img.shields.io/badge/WordPress-Hardened-21759B?style=for-the-badge&logo=wordpress&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

![VMs](https://img.shields.io/badge/Virtual%20Machines-4-blueviolet?style=flat-square)
![Apache](https://img.shields.io/badge/Apache-2-D22128?style=flat-square&logo=apache)
![PHP](https://img.shields.io/badge/PHP-7.4-777BB4?style=flat-square&logo=php)
![Security](https://img.shields.io/badge/Security-3%20Controls%20Hardened%20%E2%9C%94-success?style=flat-square)

</div>

---

## 📖 What You're Looking At

This repository documents a **proof-of-concept web hosting build for Marconi Law Firm, LLC** — completed as lab coursework at Full Sail University (under the fictional consultancy *DataDriven Dynamics*). Across **four virtual machines**, the project delivers:

- 🌐 A full **WordPress site on a classic LAMP stack** (Linux, Apache, MySQL, PHP) — installed from source, not a one-click installer
- 🐳 A **Ghost blog running in a Docker container** on Rocky Linux 8
- 🔀 An **NGINX reverse proxy** routing `/blog` traffic to the containerized Ghost instance
- 🔒 A **security hardening phase** applying three controls using a *Vulnerability → Configuration → Validation* methodology

The report doubles as **audit documentation** — every command, config, and validation step is recorded, the way a real compliance-minded build should be.

> ⚠️ **Note:** Built in an isolated lab environment. All credentials in the report are redacted; IPs are lab-network values.

---

## 🏗️ Architecture

```mermaid
flowchart TB
    U["👤 Browser"] --> FW["🔥 Firewall VM<br/>10.10.229.1"]

    FW --> NG
    FW --> WP

    subgraph PROXY["Rocky 8 — Reverse Proxy"]
        NG["🔀 NGINX 1.14<br/>10.10.229.10<br/><i>/blog → Ghost</i>"]
    end

    subgraph DOCKER["Rocky 8 — Docker Host"]
        GH["🐳 Docker CE<br/>👻 Ghost Container<br/>10.10.229.11<br/>Port 3001 → 2368"]
    end

    subgraph LAMP["Ubuntu 20.04 — LAMP Stack"]
        WP["🌐 WordPress<br/>Apache 2 · PHP 7.4 · MySQL 8<br/>10.10.229.12"]
    end

    NG -->|proxy_pass :3001| GH
```

**Traffic flow:** Browser → Firewall → NGINX Reverse Proxy → *(Ghost via Docker | WordPress on Ubuntu)*

**Network:** `10.10.229.0/24` custom lab subnet · firewall VM as gateway/DNS

---

## 🎯 Build Milestones

### 🐳 Milestone 1 — Ghost on Docker + NGINX Reverse Proxy
- Installed **Docker CE** on Rocky 8 from the official repo, verified with `hello-world`
- Deployed the **Ghost container** with port mapping `3001 → 2368` and environment-based URL config
- Stood up a second Rocky 8 host with **NGINX**, wrote a custom `location /blog` block with `proxy_pass` and forwarded headers (`X-Real-IP`, `X-Forwarded-For`)
- Redeployed the container pointed at the proxy-facing URL and validated the full path end-to-end
- Captured `nginx.conf`, access logs, and error logs as audit deliverables

### 🌐 Milestone 2 — WordPress on Ubuntu (LAMP)
- Built the stack **layer by layer**: Apache 2 → MySQL 8 → PHP 7.4 + extensions
- Hardened MySQL root auth, then created a **dedicated `WordPressDB` database and least-privilege `WordPressUser`** (utf8mb4)
- Cloned WordPress from GitHub, fixed `www-data` ownership, enabled `.htaccess` overrides, and **blocked web access to the `.git` directory**
- Completed the installer and verified the live site

### 🔒 Milestone 3 — WordPress Security Hardening

Each control follows **Vulnerability → Configuration → Validation**:

| # | Control | What Was Done | Validation |
|---|---|---|---|
| 1 | 📁 **File Permissions** | Recursive `chmod 700` on WordPress dirs/files — owner-only access | `cd wp-admin` from a standard shell → *Permission denied* |
| 2 | 🔑 **wp-config.php Relocation** | Moved config **above the web root** to `/var/www/` — out of Apache's reach | Direct browse to `/wp-config.php` → 404; site still functions |
| 3 | 🛡️ **Layer 7 Firewall** | Installed **Shield Security** plugin — login guardian, bot detection, IP blocking | Dashboard shows live login blocks + throttled brute-force attempts |

---

## 📂 Repository Contents

| File | Description |
|---|---|
| `marconi-wordpress-lamp.html` | Full 20-page build report — inventory, topology, every command with expected output, security methodology, and NGINX config/log appendices |
| `README.md` | You are here 👋 |

---

## 🎓 What I Learned

- How the pieces of a **reverse proxy architecture** actually connect — headers, ports, and why the container's `url` env var has to match the proxy path
- **LAMP from the ground up** — installing and wiring Apache, MySQL, and PHP manually beats any one-click installer for understanding what's underneath
- Security as a **methodology, not a checklist** — proving each vulnerability exists, closing it, then validating the fix
- Why **audit documentation** matters: a build you can't reproduce or verify is a build you can't trust

---

<div align="center">

## 👤 About Me

**Charles Tull** — B.S. Information Technology, Full Sail University *(Oct 2026)*

Focused on systems administration, cloud infrastructure, and identity management.

[![GitHub](https://img.shields.io/badge/GitHub-TullCharles--FS-181717?style=for-the-badge&logo=github)](https://github.com/TullCharles-FS)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Charles%20Tull-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/charles-tull-b03b48269)

⭐ *More infrastructure labs on my profile — including a load-balanced SeedDMS AWS deployment and a small-business network design.*

</div>
