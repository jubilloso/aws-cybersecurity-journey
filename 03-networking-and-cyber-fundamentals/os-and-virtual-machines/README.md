# 💻 Operating Systems & Virtualization Lab

Notes and hands-on lab setup from the **Conceitos e Práticas de Sistemas Operacionais e Máquinas Virtuais** module (DIO AWS Cybersecurity Bootcamp).

---

## 🧠 1. OS Architecture & Vulnerability Tracking
- **Layered Architecture:** `Hardware ↔ Kernel (Drivers, Memory, CPU, Syscalls) ↔ User Space (Shell, GUI, Applications)`.
- **Linux Distributions Family:** Debian-based ecosystem (`Debian`, `Ubuntu`, `Linux Mint`, `Kali Linux`) sharing `APT` package management and Bash tooling.
- **CVE & CVSS:** Identifying public vulnerabilities via unique `CVE-YEAR-ID` identifiers and prioritizing remediation using `CVSS` severity scores (`0.0–10.0`).

## 🖥️ 2. VirtualBox Attack & Defense Lab Setup
- **Isolated Lab Networking:** Configured `Internal Network` (`intnet`) adapters in VirtualBox to isolate legacy target VMs from the host and external networks.
- **Target VMs Provisioned:**
  - **Windows XP Professional SP3 (x86):** Installed and configured with isolated networking (`10 GB` VDI).
  - **Windows 7 Ultimate SP1 (x86):** Installed and configured with isolated networking (`44.75 GB` VDI).
- **Next Lab Steps:** Complete Windows 10 VM setup, deploy pre-built **Kali Linux** VirtualBox image, and finalize the module quiz.
