# Lab 01: System Check

First commands to run on any new Linux server. In a real job this is how you
answer "what machine is this, and is it healthy?" before changing anything.

## Goal

Identify the OS, kernel, uptime, memory, disk space, inodes, and block devices
on a fresh Ubuntu VM.

## Prerequisites

- A running Linux VM (this lab used Ubuntu 24.04 via Vagrant + VirtualBox)
- Shell access to it, e.g. `vagrant ssh master`

## Steps

### 1. Who and where am I?

```bash
hostname
cat /etc/os-release
uname -r
```

- `hostname` — the machine's name
- `/etc/os-release` — distro name and version (works on almost every distro)
- `uname -r` — running kernel version

### 2. How long has it been up, and how busy is it?

```bash
uptime
```

Shows uptime, logged-in users, and load average (1 / 5 / 15 minutes).
Load roughly equal to the CPU count means fully busy; much higher means
processes are queueing.

### 3. Memory

```bash
free -h
```

`-h` = human-readable (Gi/Mi). Look at the `available` column, not `free` —
Linux uses spare RAM for cache, so low `free` is normal and healthy.

### 4. Disk space — and inodes

```bash
df -h
df -i
lsblk
```

- `df -h` — space used per filesystem
- `df -i` — inode usage per filesystem
- `lsblk` — block devices and partitions

> **Real-world lesson:** `No space left on device` can happen while `df -h`
> still shows free space. If millions of tiny files exhaust the inodes,
> no new file can be created. Always check `df -i` too.

## Expected result (this lab)

- Ubuntu 24.04 LTS, kernel `6.8.0-31-generic`
- RAM about 3.8 GiB, root filesystem about 12% used

Your numbers will differ — what matters is that every command returns and
you can explain each line of output.

## Troubleshooting

| Symptom | Check |
|---|---|
| `No space left` but `df -h` looks fine | `df -i` — inodes exhausted |
| Memory looks "full" | Read `available` in `free -h`, not `free` |
| Don't know the distro | `cat /etc/os-release` before guessing package commands |

## What I learned

- Check identity first (`hostname`, os-release, kernel), health second
  (uptime, memory, disk).
- Disk problems have two kinds: bytes (`df -h`) and inodes (`df -i`).
