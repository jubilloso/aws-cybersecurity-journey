# 🔐 Cryptographic Key Management & Air-Gapped Two-Device Architecture Lab

Hands-on security architecture case study exploring **asymmetric cryptography**, **physical network isolation (air-gapping)**, and **offline transaction signing** across two dedicated environments.

## 🎯 Security Objectives
- **Two-Device Physical Separation:** Separate cryptographic key custody from network connectivity using two distinct devices:
  1. **Offline Signer (Air-Gapped Device):** Permanently disconnected from Wi-Fi, Ethernet, Bluetooth, and cellular networks.
  2. **Online Workstation (Linux Mint):** Connected to the network for blockchain synchronization, address generation, and transaction broadcasting.
- **Offline Provisioning via USB (Sneakernet):** Verified the official Electrum binary on the online workstation and transferred the installation package to the offline device via physical USB media, ensuring the offline environment never touches the internet.
- **Least Privilege & Watch-Only Monitoring:** Imported only the Master Public Key (`zpub` / `BIP-84` Native SegWit) into the online Linux Mint workstation (`watch-only` mode), eliminating private key exposure on a networked machine.

## 🏗️ Two-Device Architecture & Data Flow

```text
[ Device 1: Online Workstation (Linux Mint) ]      [ Device 2: Offline Signer (Air-Gapped) ]
  ├── Watch-Only Client (Electrum AppImage)          ├── Provisioned offline via USB media
  ├── Master Public Key (zpub - Read Only)           ├── Holds Private Keys / Seed (BIP-39)
  └── Builds Unsigned PSBT ──( QR / USB )──────────► └── Verifies & Signs PSBT Offline
                                                               │
  Broadcasts Signed Tx ◄─────( QR / USB )──────────────────────┘
```

## 🐧 Linux Environment & Hardening Practices
- **Official Binary Execution & Offline Transfer:** Downloaded the official portable release from the upstream source, transferred it via USB to provision the offline signer without network exposure, and deployed the `.AppImage` on Linux Mint.
- **File Permissions & User-Space Isolation:** Configured execution permissions (`chmod +x`) and stored the binary in `~/.local/bin/` to keep user-space utilities cleanly separated from system-wide root directories (`/usr/bin`).
- **Operational Security (OpSec) Controls:**
  - Zero network interfaces enabled on the signing device before, during, or after key generation.
  - Visual privacy controls (screen blanking / scene isolation) during live streams or screen sharing.
  - Strict exclusion of extended public keys (`zpub`), addresses, balances, and transaction metadata from public repositories.

## 🧠 Key Cybersecurity Takeaways
1. **Defense in Depth:** Even if the online Linux Mint workstation is fully compromised, an attacker cannot spend funds or extract private keys without physical access to the air-gapped signing device.
2. **Trusted Path Verification:** Reviewing transaction outputs directly on the offline device protects against clipboard hijacking, address-swapping malware, and UI spoofing on the online machine.
