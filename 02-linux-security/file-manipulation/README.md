# 📂 Manipulating Files in Linux (In Progress)

Hands-on command reference and notes from the **Manipulating Files in Linux** module in the **AWS - Cybersecurity Bootcamp (DIO)**, practiced via SSH on a headless Ubuntu Server VM.

## 🧭 Navigation & File Manipulation Commands

| Command | Original Meaning | Purpose | Example |
| :--- | :--- | :--- | :--- |
| `pwd` | **P**rint **W**orking **D**irectory | Displays the full path of the current directory | `pwd` |
| `ls` | **L**i**s**t | Lists files and directories (`-la` shows hidden files and permissions) | `ls -la` |
| `cd` | **C**hange **D**irectory | Navigates between directories (`..` parent, `-` previous, `~` home) | `cd /var/lib` |
| `touch` | Touch (update timestamp) | Creates an empty file or updates an existing file's timestamp | `touch notes.txt` |
| `mkdir` | **M**a**k**e **Dir**ectory | Creates a new directory (`-p` creates parent folders as needed) | `mkdir -p labs/test` |
| `cp` | **C**o**p**y | Copies files or directories (`-r` for recursive directory copy) | `cp file.txt backup.txt` |
| `mv` | **M**o**v**e | Moves or renames files and directories | `mv old.txt new.txt` |
| `rm` | **R**e**m**ove | Deletes files or directories (`-rf` recursive force removal) | `rm -rf temp_dir/` |

## 🔍 Listing Filters & Wildcards (`ls` Globbing)

| Pattern | Meaning | Purpose | Example |
| :--- | :--- | :--- | :--- |
| `*` | Zero or more characters | Matches any sequence of characters (prefix, suffix, or extension) | `ls *.txt` / `ls doc*` |
| `?` | Exactly one single character | Matches any single character at a specific position | `ls ??x` / `ls file?.log` |
| `[...]` | Character range or set | Matches any one character inside the brackets | `ls file[1-3].txt` |

## 📌 Next Lesson
- **Locating Files in Linux** (`find`, `locate`, `whereis`, `which`)

## 🧪 Hands-On SSH Lab Log (`jubilloso@servidor1`)

- **Directory Permissions Discovery:** Confirmed that standard users receive `Permission denied` when running `touch` inside system directories (`/etc`, `/`), whereas `/home/jubilloso` (`~`) allows full file creation.
- **Advanced Bracket Wildcards Tested:**
  - `ls m?g*` / `ls ?sh*` — single-character positional matching combined with suffix wildcards.
  - `ls primeiroarquviaquinaVM[1-3]*` — numeric range matching.
  - `ls primeiroarquviaquinaVM[2,4]*` — specific character set matching.
  - `ls primeiroarquviaquinaVM[^2,4]*` / `[^3-4]*` — negated character set/range matching.
