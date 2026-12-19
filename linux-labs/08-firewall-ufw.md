# Lab 08: Firewall with UFW

## Goal
Enable UFW without locking out SSH, allow web ports.

## Step 1: Allow SSH first
```bash
sudo ufw status verbose
sudo ufw allow 22/tcp
sudo ufw allow 8080/tcp
sudo ufw allow 8081/tcp
```

## Step 2: Enable
```bash
sudo ufw --force enable
sudo ufw status numbered
```

## Troubleshooting
- Bad port: typo like 8080/tc, use 8080/tcp
- Docker bypasses UFW via iptables FORWARD, test from worker

## What I learned
- Allow 22 before enable, or lock out
- UFW numbered rules easy to delete
