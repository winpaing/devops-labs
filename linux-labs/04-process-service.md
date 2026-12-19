# Lab 04: Process & Service Troubleshooting

## Goal
Find a CPU-hogging process, stop it safely, and check a systemd service with its logs.

## Prerequisites
- Ubuntu 24.04 VM (master, 192.168.56.10)
- Docker installed and running

## Step 1: Create a CPU hog
```bash
yes > /dev/null &
ps aux --sort=-%cpu | head
top -bn1 | head -15
```

## Step 2: Stop it safely
Always try SIGTERM first. SIGKILL is last resort.
```bash
kill -15 $(pgrep yes)
ps aux | grep yes
```
- kill -15 = SIGTERM, process can clean up
- kill -9 = SIGKILL, immediate, no cleanup

## Step 3: Check service
```bash
systemctl status docker --no-pager
journalctl -u docker -n 5 --no-pager
```

## Expected result
- yes process gone after kill -15
- docker.service active (running), enabled
- journal shows recent dockerd logs

## Troubleshooting
- Process will not die: check parent PID, then kill -9 as last resort
- Service failed: journalctl -u <service> -n 50 --no-pager

## What I learned
- ps aux --sort=-%cpu finds CPU hogs fast
- SIGTERM before SIGKILL
- systemctl status + journalctl is the service debug pair
