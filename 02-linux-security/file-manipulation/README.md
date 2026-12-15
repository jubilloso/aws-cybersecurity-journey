# 📂 Manipulating Files, Text Editors & Root Hardening in Linux

Complete hands-on command reference, SSH security hardening steps, and practical lab reflections from the **Manipulating Files in Linux** module in the **AWS - Cybersecurity Bootcamp (DIO)**, practiced via SSH on a headless Ubuntu Server VM (`servidor1`).

## 🧭 1. Navigation & File Manipulation Commands

| Command | Original Meaning | Purpose | Example |
| :--- | :--- | :--- | :--- |
| `pwd` | **P**rint **W**orking **D**irectory | Displays the full path of the current directory | `pwd` |
| `ls` | **L**i**s**t | Lists files and directories (`-la` shows hidden files and permissions) | `ls -la` |
| `cd` | **C**hange **D**irectory | Navigates between directories (`..` parent, `-` previous, `~` home) | `cd /var/lib` |
| `touch` | Touch (update timestamp) | Creates an empty file or updates an existing file's timestamp | `touch notes.txt` |
| `mkdir` | **M**a**k**e **Dir**ectory | Creates a new directory (`-p` creates parent folders; quotes handle spaces) | `mkdir "my folder"` |
| `cp` | **C**o**p**y | Copies files or directories (`-r` for recursive directory copy) | `cp file.txt backup.txt` |
| `mv` | **M**o**v**e | Moves or renames files and directories | `mv old.txt new.txt` |
| `rm` | **R**e**m**ove | Deletes files or non-empty directories (`-rf` recursive force removal) | `rm -rf temp_dir/` |
| `rmdir` | **R**e**m**ove **Dir**ectory | Removes empty directories only | `rmdir empty_folder/` |
| `cat` | **Cat**enate | Displays, creates, or concatenates text file contents in the terminal | `cat /etc/group` |
| `find` | Find | Searches for files and directories matching names, types, or criteria | `find . -name "*.txt"` |

## 🔍 2. Listing Filters & Wildcards (`ls` Globbing)

| Pattern | Meaning | Purpose | Example |
| :--- | :--- | :--- | :--- |
| `*` | Zero or more characters | Matches any sequence of characters (prefix, suffix, or extension) | `ls *.txt` / `ls m?g*` |
| `?` | Exactly one single character | Matches any single character at a specific position | `ls ??C*` / `ls ?sh*` |
| `[...]` | Character range or set | Matches any one character inside the brackets | `ls file[1-3]*` / `ls file[2,4]*` |
| `[^...]` | Negated character range or set | Excludes characters or ranges inside the brackets | `ls file[^3-4]*` |

## 📝 3. Terminal Text Editors & Command History

### Text Editors (`nano` & `vi`)
- **`nano <file>`:** Beginner-friendly terminal text editor (`Ctrl + O` to save, `Ctrl + X` to exit, `Ctrl + W` to search).
- **`vi <file>`:** Modal text editor available on virtually every Unix/Linux server:
  - `i` → Enter **Insert Mode** to type text (`Esc` returns to **Command Mode**).
  - `:w` → Save (*write*) | `:q` → Quit | `:wq` → Save and quit | `:q!` → Force quit without saving.

### Command History (`history`)
- **`history`:** Lists previously executed commands stored in `~/.bash_history` (each user has an isolated history file).
- **`!<number>`:** Re-executes a specific command directly by its history line number (e.g., `!14`).
- **`!!`:** Re-executes the immediately preceding command (useful with `sudo !!`).
- **`export HISTTIMEFORMAT="%c"`:** Enables timestamps when displaying command history entries.

## 🛡️ 4. Root Privileges & SSH Hardening (Cybersecurity in Practice)

### Administrative Privilege Commands
- **`sudo` (*Superuser Do*):** Executes a single command with administrative (`root`) privileges while auditing the action.
- **`su` / `sudo su`:** Switches the active shell session to the `root` superuser (`#` prompt).
- **`sudo passwd root`:** Configures a password for the `root` account (locked without password by default on Ubuntu).
- **`cat /etc/group`:** Inspects system groups and checks which users belong to privileged groups like `sudo`.

### Step-by-Step: Configuring & Hardening Remote `root` Access (`sshd_config`)
1. **Client vs. Daemon Config Paths:**
   - `/etc/ssh/ssh_config` → Outgoing SSH client settings.
   - `/etc/ssh/sshd_config` and `/etc/ssh/sshd_config.d/*.conf` → Incoming SSH server daemon configuration files.
2. **Temporarily Enabled `root` SSH Login (Lab Validation):**
   - Edited `/etc/ssh/sshd_config` using `nano` (`Ctrl + O` to save, `Ctrl + X` to exit) and configured:
     ```text
     PermitRootLogin yes
     ```
   - Checked service health and restarted the SSH daemon:
     ```bash
     systemctl status sshd
     sudo systemctl restart ssh
     ```
   - Opened a second terminal tab (`Ctrl + Shift + T`) and validated direct remote root authentication (`ssh root@192.168.0.53` → `root@servidor1:~#`).
3. **Production Hardening Best Practice:** Reverted `PermitRootLogin no` and restarted `ssh` so external connections must authenticate via a standard user first before elevating privileges.

## 🧠 5. Practical Experience & Reflections

- **File Search Reflection (`find`):**  
  Initially, having contact with finding files via the terminal, I am realizing how much more practical, faster, and easier it is to manage files than using a graphical interface.
- **Deleting Files & Directories Reflection:**  
  Right now, I learned how to delete files and directories using `rmdir` for empty directories, `rm` for files, and for non-empty directories I have to use `rm -rf <directory-name>`.
- **Directory Permissions & Argument Parsing:**  
  Confirmed that unquoted spaces in `mkdir` split arguments into multiple directories, standard users receive `Permission denied` when writing directly inside `/etc` or `/` without `sudo`, and paginators like `systemctl status` exit with `q` rather than `Ctrl + C`.
