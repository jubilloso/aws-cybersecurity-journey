# 🧅 Isolated Tor & OPSEC Lab (VirtualBox + Ubuntu Desktop)

Hands-on cybersecurity lab focused on virtualization isolation, Operational Security (OPSEC), browser hardening, and Open Source Intelligence (OSINT) research on the Tor network.

---

## 🛡️ 1. VM Isolation & VirtualBox Hardening (`Ubuntu-Tor-Lab`)
- **Hypervisor Configuration:** Dedicated Ubuntu 26.04.1 LTS Desktop VM (`4 GB RAM`, `2 vCPUs`, `20 GB VDI`) isolated from the host OS (Linux Mint).
- **Network Isolation:** Configured adapter in **NAT** mode (instead of Bridged) to prevent local LAN exposure (`192.168.0.x`).
- **Host-Guest Boundary Lockdown:** Disabled *Shared Clipboard*, *Drag-and-Drop*, and *Shared Folders* to eliminate cross-VM attack vectors.
- **State Recovery (Snapshots):** Created a clean baseline snapshot (`Base-Limpa-Tor`) to wipe session artifacts, cookies, and temporary files after every lab session.

## 🔒 2. Tor Browser Hardening & Anti-Fingerprinting
- Installed and verified the official Tor Browser via `torbrowser-launcher` (GPG signature verification).
- **Anti-Fingerprinting:** Kept default window dimensions (avoiding full-screen window maximization) and verified WebGL/hardware spoofing and Tor Exit Node routing via `check.torproject.org`.
- **Security Slider (`Safer` / `Safest`):** Tested security levels and verified how disabling JavaScript (`Safest` / `javascript.enabled = false`) eliminates active browser exploitation surfaces on `.onion` v3 services.

## 🔍 3. OSINT, Threat Intelligence & File Hygiene Concepts
- **Onion Routing Inspection:** Analyzed multi-hop Tor circuits (*Guard*, *Middle*, *Exit*, and *Rendezvous Points*) across official `.onion` v3 (56-character) services (`Tor Project`, `Startpage`, `BBC News`).
- **Search & Phishing Awareness:** Practiced filtering keyword-stuffing spam/clones on Tor search engines (`Ahmia`) and observed service ephemerality.
- **File Quarantine Workflow:** Reviewed safe static inspection practices (`file`, `strings` for `/JavaScript` or `/OpenAction` tags, `sha256sum` hash verification, and network disconnection) before opening untrusted documents.
