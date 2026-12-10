# 🔐 Cryptographic Key Management & Air-Gapped Multi-Device Architecture Lab

Hands-on security architecture case study exploring **asymmetric cryptography**, **physical network isolation (air-gapping)**, and **offline transaction signing** across separated online and offline environments.

## 🎯 Security Objectives
- **Physical Network Isolation (Air-Gapping):** Keep private keys (`BIP-39` mnemonic seed) strictly confined to an offline signer device that never connects to Wi-Fi, Ethernet, Bluetooth, or cellular networks.
- **Analog Offline Seed Backup (Paper Backup):** Maintain a physical, non-digital paper copy of the `BIP-39` recovery phrase completely offline (never photographed or stored in the cloud) for disaster recovery.
- **Analog Offline Seed Backup (Paper Backup):** Maintain a physical, non-digital paper copy of the `BIP-39` recovery phrase completely offline (never photographed or stored in the cloud) for disaster recovery.
- **Multi-Device Watch-Only Monitoring:** Deploy read-only (*watch-only*) clients using only the Master Public Key (`zpub` / `BIP-84` Native SegWit) across two online endpoints (**Linux Mint workstation** and **online mobile device**), enabling cross-platform balance auditing and address generation without signing privileges.
- **Offline Provisioning via USB (Sneakernet):** Verified the official Electrum release on the online Linux Mint workstation and transferred the installation package via physical USB media to provision the air-gapped signer without any internet exposure.

## 🏗️ Multi-Device Architecture & Data Flow

```text
[ Online Endpoints: Linux Mint + Mobile ]          [ Offline Signer: Air-Gapped Device ]
  ├── Watch-Only Clients (Electrum)                  ├── Provisioned offline via USB media
  ├── Master Public Key (zpub - Read Only)           ├── Holds Private Keys / Seed (BIP-39)
  └── Builds Unsigned PSBT ──( QR / USB )──────────► └── Verifies & Signs PSBT Offline
                                                               │
  Broadcasts Signed Tx ◄─────( QR / USB )──────────────────────┘
                                                               │
                                               [ Analog Cold Backup (Paper) ]
                                                 └── Offline BIP-39 Seed Recovery
                                                               │
                                               [ Analog Cold Backup (Paper) ]
                                                 └── Offline BIP-39 Seed Recovery
```

## 🐧 Linux Environment & Hardening Practices
- **Official Binary Execution & Offline Transfer:** Downloaded the official portable release from the upstream source, transferred it via USB to provision the offline signer without network exposure, and deployed the `.AppImage` on Linux Mint.
- **File Permissions & User-Space Isolation:** Configured execution permissions (`chmod +x`) and stored the binary in `~/.local/bin/` to keep user-space utilities cleanly separated from system-wide root directories (`/usr/bin`).
- **Operational Security (OpSec) Controls:**
  - Zero network interfaces enabled on the signing device before, during, or after key generation.
  - Analog paper recovery backup stored offline with zero digital or cloud copies.
  - Analog paper recovery backup stored offline with zero digital or cloud copies.
  - Visual privacy controls (screen blanking / scene isolation) during live streams or screen sharing.
  - Strict exclusion of extended public keys (`zpub`), addresses, balances, and transaction metadata from public repositories.

## 🧠 Key Cybersecurity Takeaways
1. **Defense in Depth:** Even if both online endpoints (Linux Mint workstation and online mobile device) are compromised, an attacker cannot authorize transactions or extract private keys without physical access to the air-gapped signer.
2. **Trusted Path Verification:** Reviewing transaction outputs directly on the offline device protects against clipboard hijacking, address-swapping malware, and UI spoofing on networked devices.
