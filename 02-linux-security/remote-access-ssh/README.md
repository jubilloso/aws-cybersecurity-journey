# 🔐 Remote Access to Linux Machines (SSH & Cloud Keys)

Hands-on notes and real troubleshooting lessons from the **Remote Access to Linux Machines** module in the **AWS - Cybersecurity Bootcamp (DIO)**.

## 🛠️ Practical Labs Completed

### 1. Local VM SSH Access (Linux Mint → VirtualBox Ubuntu Server)
- Installed and enabled the OpenSSH server inside the Ubuntu Server VM:
  ```bash
  sudo apt update && sudo apt install -y openssh-server
  sudo systemctl enable --now ssh
  ```
- Verified the local bridged IP address (`ip a`) and connected directly from the Linux Mint terminal (`ssh user@local-ip`), operating the headless VM remotely.

### 2. Cloud Instance SSH Access (Linux Mint → AWS EC2)
- Generated an RSA `.pem` private key pair on AWS EC2 and restricted its file permissions to avoid `UNPROTECTED PRIVATE KEY FILE` errors:
  ```bash
  chmod 600 key-pair.pem
  ssh -i key-pair.pem ubuntu@ec2-public-ip
  ```
- **Troubleshooting Lesson (Case Sensitivity):** Learned that Linux usernames are strictly case-sensitive (`ubuntu` works, whereas `Ubuntu` triggers `Permission denied (publickey)`), and that the EC2 instance tag name is separate from the OS default user (`ubuntu`).
- **Cloud Cost & Lifecycle Hygiene:** Practiced terminating (`Terminate`) the EC2 instance after completing the lab rather than only stopping (`Stop`) it, ensuring attached EBS storage volumes are also deleted.
