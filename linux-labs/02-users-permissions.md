# Lab 02: Users & Permissions

Create a user, then set the three permission patterns you will use constantly:
`600` for secrets, `755` for folders, `644` for normal files.

## Goal

- Create a user with a home directory and a shell
- Lock its password (key-only style account)
- Apply and verify `600` / `755` / `644` permissions

## Prerequisites

- Ubuntu VM with sudo access (Lab 01 environment)
- Run these **inside the VM** (`vagrant ssh master`), not on your host

## Steps

### 1. Create the user

```bash
sudo useradd -m -s /bin/bash win
id win
sudo passwd -l win
ls -ld /home/win
```

- `-m` creates the home directory, `-s` sets the login shell
- `id win` shows uid/gid and groups — verify before moving on
- `passwd -l` locks the password so the account cannot log in by password
- `ls -ld` shows the directory itself, not its contents

### 2. Secret file: `600`

```bash
echo secret > ~/key.txt
chmod 600 ~/key.txt
ls -l ~/key.txt
```

Expected: `-rw-------` — only the owner can read/write. This is the pattern
for private keys and credential files; SSH refuses keys that are readable
by others.

### 3. Folder `755`, normal file `644`

```bash
mkdir -p ~/site
echo hi > ~/site/index.html
chmod 755 ~/site
chmod 644 ~/site/index.html
ls -ld ~/site
ls -l ~/site/index.html
```

Expected:

```text
drwxr-xr-x  ~/site
-rw-r--r--  ~/site/index.html
```

## How to read the numbers

Each digit is owner / group / others, built from `r=4`, `w=2`, `x=1`:

| Number | Letters | Typical use |
|---|---|---|
| `600` | `rw-------` | Private keys, secrets |
| `644` | `rw-r--r--` | Normal files, web content |
| `755` | `rwxr-xr-x` | Folders, executables |
| `750` | `rwxr-x---` | Home directory in this lab |

A folder needs `x` to enter it — `r` alone lets you list names but not
open anything inside.

## Expected result (this lab)

- `win` created with uid 1001, `/home/win` is `drwxr-x---` (750)
- `key.txt` 600, `site/` 755, `index.html` 644, verified with `ls -l`

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| Permissions look right but on the wrong machine | You ran them on the host, not in the VM — check `hostname` first (Lab 01) |
| `Permission denied` entering a folder you can list | Folder is missing `x` for you |
| SSH says `UNPROTECTED PRIVATE KEY FILE` | Key is not `600` — `chmod 600` it |

## Cleanup (optional)

```bash
rm ~/key.txt
rm -r ~/site
# sudo userdel -r win   # removes the user and home directory
```

## What I learned

- Verify with `id` and `ls -l` after every change; do not trust the command.
- `600` / `644` / `755` cover most daily cases, and folder `x` is the bit
  people forget.
