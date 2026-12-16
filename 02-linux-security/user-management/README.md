# 👥 Linux User Management, Password Hashing & Shell Scripting

Hands-on command reference, security notes, and batch automation script from the **Working with Users in Linux** module in the **AWS - Cybersecurity Bootcamp (DIO)**, practiced via SSH on a headless Ubuntu Server VM (`servidor1`).

## 🛠️ 1. User Lifecycle Commands (`useradd`, `usermod`, `userdel`)

| Command | Purpose | Key Flags & Example |
| :--- | :--- | :--- |
| `useradd` | Creates a new user account | `sudo useradd -m -s /bin/bash -c "Full Name" username` |
| `adduser` | Interactive user creation wizard (Ubuntu/Debian) | `sudo adduser username` |
| `usermod` | Modifies attributes of an existing user | `sudo usermod -c "Updated Comment" -e 2026-12-31 guest` |
| `userdel` | Deletes a user account (`-r` removes `/home` directory) | `sudo userdel -r user_teste` |
| `chsh` | Changes a user's default login shell | `sudo chsh -s /bin/bash username` |
| `passwd` | Sets or expires a user's password (`-e` forces reset) | `sudo passwd guest10 -e` |
| `chage -l` | Displays account & password expiration details | `sudo chage -l prestador_temp` |

### Essential Flags Reference
- **`-m` (`--create-home`):** Creates `/home/<username>` automatically.
- **`-s /bin/bash`:** Assigns Bash instead of the minimal `/bin/sh` default.
- **`-c "Comment"`:** Sets the GECOS description field in `/etc/passwd`.
- **`-e YYYY-MM-DD`:** Sets an automatic account expiration date (useful for temporary contractors/auditors).
- **`passwd -e`:** Forces immediate password expiration so the user must define a new password upon first SSH login.

## 🔐 2. System Account Files & Password Hashing (`/etc/passwd` & `/etc/shadow`)

### Anatomy of `/etc/passwd` (7 Colon-Separated Fields)
Example: `guest:x:1001:1001:TESTE DE -C USANDO O USERMOD:/home/guest:/bin/bash`
1. **Username** (`guest`)
2. **Password Placeholder** (`x` — actual cryptographic hash is isolated in `/etc/shadow`, readable only by `root`)
3. **UID** (`0` = `root`, `1000+` = standard users)
4. **GID** (Primary Group ID)
5. **Comment / GECOS** (`TESTE DE -C...`)
6. **Home Directory** (`/home/guest` — created with `750` `drwxr-x---` permissions on modern Ubuntu for user isolation)
7. **Default Shell** (`/bin/bash` or `/usr/sbin/nologin` for service accounts)

### Why Hashing Matters in `useradd -p`
- Linux never stores plaintext passwords; during login, the entered password is hashed and compared against `/etc/shadow`.
- Passing plaintext to `useradd -p` breaks authentication completely.
- On modern Ubuntu (`26.04 LTS` / OpenSSL 3.x), legacy `-crypt` (DES) is removed in favor of **SHA-512 (`-6`)** wrapped in double quotes so Bash does not expand `$` symbols:
  ```bash
  useradd convidado1 -c "Convidado especial" -s /bin/bash -m -p "\$(openssl passwd -6 Senha123)"
  ```

## ⚙️ 3. Batch User Provisioning Shell Script (`/scripts/criar_user.sh`)

Created and executed an automated Bash script (`chmod +x /scripts/criar_user.sh` → `./criar_user.sh`) to provision multiple guest accounts with SHA-512 hashed passwords and mandatory first-login password rotation:

```bash
#!/bin/bash

echo "Criando usuários do sistema..."

useradd guest10 -c "Usuário convidado" -s /bin/bash -m -p "\$(openssl passwd -6 senha123)"
passwd guest10 -e

useradd guest11 -c "Usuário convidado" -s /bin/bash -m -p "\$(openssl passwd -6 senha123)"
passwd guest11 -e

useradd guest12 -c "Usuário convidado" -s /bin/bash -m -p "\$(openssl passwd -6 senha123)"
passwd guest12 -e

useradd guest13 -c "Usuário convidado" -s /bin/bash -m -p "\$(openssl passwd -6 senha123)"
passwd guest13 -e

echo "Finalizado!!"
```

### Lab Validation Highlights
- Verified X11 display isolation (`Can't open display :0`) when switching users via `su` inside a graphical session, and process termination (`sudo pkill -9 -u user_teste`) before removing active accounts with `userdel -r`.
- Validated forced password rotation over SSH (`ssh guest10@192.168.0.53` → `WARNING: Your password has expired. You must change your password now and log in again!`).
