# 👥 Linux Users, Groups, Shell Scripting & File Permissions (`chmod` / `chown`)

Comprehensive study reference, command cheat sheet, and hands-on lab documentation from the **Working with Users in Linux** module in the **AWS - Cybersecurity Bootcamp (DIO)**, practiced via SSH on a headless Ubuntu Server VM (`servidor1`).

---

## 🛠️ 1. User Lifecycle Management (`useradd`, `usermod`, `userdel`)

| Command | Purpose | Key Flags & Practical Example |
| :--- | :--- | :--- |
| `useradd` | Creates a new user account | `sudo useradd -m -s /bin/bash -c "Daniel Silva" Daniel` |
| `adduser` | Interactive user creation wizard (Ubuntu/Debian) | `sudo adduser username` |
| `usermod` | Modifies an existing user's attributes or groups | `sudo usermod -c "Updated Info" -e 2026-12-31 guest` |
| `userdel` | Deletes a user account (`-r` home, `-f` force) | `sudo userdel -r -f roberto` |
| `chsh` | Changes a user's default login shell | `sudo chsh -s /bin/bash username` |
| `passwd` | Sets or expires a user's password (`-e` forces reset) | `sudo passwd guest10 -e` |
| `chage -l` | Displays account and password expiration dates | `sudo chage -l prestador_temp` |

### Essential `useradd` / `usermod` Flags
- **`-m` (`--create-home`):** Automatically creates `/home/<username>`.
- **`-s /bin/bash`:** Sets Bash as the default interactive shell instead of minimal `/bin/sh`.
- **`-c "Comment"`:** Populates the GECOS description field in `/etc/passwd`.
- **`-e YYYY-MM-DD`:** Sets an automatic account expiration date (ideal for temporary contractors/auditors).
- **`-g <group>`:** Sets the user's primary group.
- **`-G <grp1,grp2>`:** Sets supplementary groups (comma-separated, no spaces). **Always pair with `-a` (`usermod -aG`)** when adding a new group to an existing user, otherwise previous supplementary groups are overwritten.
- **`passwd -e`:** Forces immediate password expiration so the user must set a new personal password on first SSH login.

---

## 🔐 2. System Account Files & Cryptographic Password Hashing

### Anatomy of `/etc/passwd` (7 Colon-Separated Fields)
Example: `guest:x:1003:1003:TESTE DE -C USANDO O USERMOD:/home/guest:/bin/bash`
1. **Username** (`guest`)
2. **Password Placeholder** (`x` — actual cryptographic hash is isolated in `/etc/shadow`, readable only by `root`)
3. **UID** (`0` = `root`, `1–999` = system/service accounts like `syslog`, `1000+` = standard human users)
4. **GID** (Primary Group ID)
5. **Comment / GECOS** (`TESTE DE -C...`)
6. **Home Directory** (`/home/guest` — defaults to `750` `drwxr-x---` on modern Ubuntu for user isolation)
7. **Default Shell** (`/bin/bash` for humans, or `/usr/sbin/nologin` / `/bin/false` for service accounts)

### Why One-Way Hashing Matters in `useradd -p`
- Linux never stores plaintext passwords. During login, the entered password is hashed and compared against `/etc/shadow`; passing plaintext to `useradd -p` breaks authentication completely.
- On modern Ubuntu (`26.04 LTS` / OpenSSL 3.x), legacy `-crypt` (DES) is removed in favor of **SHA-512 (`-6`)** wrapped in double quotes so Bash does not expand `$` characters:
  ```bash
  useradd convidado1 -c "Convidado especial" -s /bin/bash -m -p "\$(openssl passwd -6 Senha123)"
  ```

---

## ⚙️ 3. Batch User Provisioning Shell Script (`/scripts/criar_user.sh`)

Created and executed an automated Bash script (`chmod +x /scripts/criar_user.sh` → `./criar_user.sh`) to provision multiple accounts with SHA-512 password hashes and mandatory first-login password rotation:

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

---

## 👨‍👩‍👧‍👦 4. Group Management & User Private Groups (`/etc/group`)

- **User Private Groups (UPG):** Every new user in Ubuntu/Debian receives an isolated primary group with the same name and ID (`UID = GID`, e.g., `Daniel:x:1014:`), while directories created via `mkdir` inherit the creator's primary group until changed with `chown`.
- **Service Accounts & System Groups:** Non-human service accounts like `syslog` run system daemons under least privilege; adding an admin to `adm` (`adm:x:4:syslog,jubilloso,maria`) grants read access to `/var/log/` without requiring full `root`.

| Action | Command | Example (`Daniel` & `GRP_VEN`) |
| :--- | :--- | :--- |
| Create a new group | `groupadd <group>` | `sudo groupadd GRP_VEN` |
| Add user to group (append) | `usermod -aG <group> <user>` | `sudo usermod -aG GRP_VEN Daniel` |
| Add user via `gpasswd` | `gpasswd -a <user> <group>` | `sudo gpasswd -a Daniel GRP_VEN` |
| Remove user from group | `gpasswd -d <user> <group>` | `sudo gpasswd -d Daniel GRP_VEN` |
| Check user's groups | `id <user>` / `groups <user>` | `id Daniel` |
| Delete an empty group | `groupdel <group>` | `sudo groupdel GRP_VEN` |

---

## 🔒 5. File & Directory Permissions (`chmod` & `chown`)

### Anatomy of the 10 Permission Characters (`ls -l`)
Example: **`d rwx r-x ---`** *(followed by the hard-link count, owner, and group)*

| Position | Example | Target | Meaning |
| :---: | :---: | :--- | :--- |
| **1st** | **`d`** | **Item Type** | **`d`** = Directory \| **`-`** = Regular file \| **`l`** = Symbolic link |
| **2nd–4th** | **`rwx`** | **1st Digit: Owner (`u`)** | Permissions for the file/directory owner (*User*) |
| **5th–7th** | **`r-x`** | **2nd Digit: Group (`g`)** | Permissions for members of the owning group (*Group*) |
| **8th–10th** | **`---`** | **3rd Digit: Others (`o`)** | Permissions for all other standard system users (*Others*) |

> **Note on `root`:** The `root` superuser (`UID 0`) bypasses standard permission restrictions (acting conceptually like a permanent **`7`** across the filesystem).

### Octal Weight System (`4-2-1` Binary Logic)
Each 3-character block (`r w x`) represents 3 binary switches (`1` = enabled, `0` = disabled) with decimal weights `4`, `2`, and `1`:

| Letter | Value | Effect on Files | Effect on Directories |
| :---: | :---: | :--- | :--- |
| **`r`** (*Read*) | **4** | Read or copy file contents (`cat`, `nano`) | List directory contents (`ls`) |
| **`w`** (*Write*) | **2** | Modify, save, or truncate file contents | Create, rename, or delete files inside the directory |
| **`x`** (*Execute*) | **1** | Run file as a program or shell script (`./script.sh`) | Enter / traverse into the directory (`cd`) |
| **`-`** | **0** | Permission denied | Permission denied |

### Quick Octal Conversion Table (`0` to `7`)

| Digit | Letters | Sum (`r + w + x`) | Effective Access |
| :---: | :---: | :---: | :--- |
| **0** | **`---`** | `0 + 0 + 0` | **No access** |
| **1** | **`--x`** | `0 + 0 + 1` | **Execute only** (or enter directory with `cd` only) |
| **2** | **`-w-`** | `0 + 2 + 0` | **Write only** |
| **3** | **`-wx`** | `0 + 2 + 1` | **Write and execute** |
| **4** | **`r--`** | `4 + 0 + 0` | **Read-only** |
| **5** | **`r-x`** | `4 + 0 + 1` | **Read and execute/enter** (cannot modify or delete) |
| **6** | **`rw-`** | `4 + 2 + 0` | **Read and write** (standard for data/text files) |
| **7** | **`rwx`** | `4 + 2 + 1` | **Full access** (read, write, and execute/enter) |

### Common Real-World Permission Codes

| Command | `ls -l` Output | Owner (`u`) | Group (`g`) | Others (`o`) | Typical Use Case |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `chmod 777` | `rwxrwxrwx` | Full (`7`) | Full (`7`) | Full (`7`) | Temporary public directories (avoid in production) |
| `chmod 770` | `rwxrwx---` | Full (`7`) | Full (`7`) | None (`0`) | Shared departmental folders (e.g., `/adm`, `/ven`) |
| `chmod 755` | `rwxr-xr-x` | Full (`7`) | Read/Exec (`5`) | Read/Exec (`5`) | Executable scripts and public web/system folders |
| `chmod 750` | `rwxr-x---` | Full (`7`) | Read/Exec (`5`) | None (`0`) | Modern Ubuntu default for `/home/<username>` |
| `chmod 700` | `rwx------` | Full (`7`) | None (`0`) | None (`0`) | Strictly private user folders (e.g., `~/.ssh`) |
| `chmod 644` | `rw-r--r--` | Read/Write (`6`) | Read (`4`) | Read (`4`) | Regular text files, web assets, public configs |
| `chmod 640` | `rw-r-----` | Read/Write (`6`) | Read (`4`) | None (`0`) | System logs and internal configuration files |
| `chmod 600` | `rw-------` | Read/Write (`6`) | None (`0`) | None (`0`) | SSH private keys (`id_rsa`) and credential files |

### Symbolic `chmod` & Ownership (`chown` / `chgrp`)
- **Symbolic Mode (`u`, `g`, `o`, `a` with `+`, `-`, `=`):**
  - `chmod +x script.sh` → Grants execute (`x`) permission so `./script.sh` can run.
  - `chmod o-rwx /adm` → Removes all permissions from *Others*.
  - `chmod g+w file.txt` → Adds write permission for the *Group*.
- **Changing Owner & Group (`chown`):**
  - `sudo chown Daniel:GRP_VEN /ven` → Sets both owner (`Daniel`) and group (`GRP_VEN`) simultaneously (add `-R` to apply recursively to subdirectories).
