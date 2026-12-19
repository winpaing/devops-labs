# Lab 06: SSH Hardening

## Goal
Disable SSH password and root login without locking yourself out.

## Prerequisites
- Key login already works (test first!)
- sudo access

## Step 1: Check current config
```bash
sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|port'
ls -ld ~/.ssh
```
.ssh must be 700.

## Step 2: Test key login first
From host:
```bash
vagrant ssh master -c "echo key-ok"
```
Never disable password before this works.

## Step 3: Harden
```bash
printf 'PasswordAuthentication no\nPermitRootLogin no\n' | sudo tee /etc/ssh/sshd_config.d/01-hardening.conf
sudo sshd -t && sudo systemctl restart ssh
sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication'
```

## Troubleshooting: still yes?
sshd uses first obtained value. 50-cloud-init.conf is read before
99-hardening.conf, so rename yours to 01-hardening.conf.
```bash
ls /etc/ssh/sshd_config.d/
grep -R PasswordAuthentication /etc/ssh/sshd_config.d/
sudo mv /etc/ssh/sshd_config.d/99-hardening.conf /etc/ssh/sshd_config.d/01-hardening.conf
sudo sshd -t && sudo systemctl restart ssh
```

## Expected result
- permitrootlogin no
- passwordauthentication no

## What I learned
- Test key before disabling password
- sshd first-value-wins, file order matters
- sshd -t validates before restart
