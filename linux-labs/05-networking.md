# Lab 05: Networking Checks

## Goal
Check listening ports, IPs, and reachability between two VMs.

## Prerequisites
- master 192.168.56.10 running Docker nginx on 8080
- worker 192.168.56.11

## Step 1: Listening ports (master)
```bash
ss -tlnp | grep 8080
ip -br a
ping -c2 192.168.56.11
```

## Step 2: Reachability (worker)
```bash
curl -I http://192.168.56.10:8080
curl -I http://192.168.56.11:8080 || echo "worker no web"
```

## Expected result
- master:8080 answers 200
- worker:8080 connection refused (no web server there)

## Troubleshooting
- localhost works, remote fails: firewall or bind address 127.0.0.1
- ping works, curl fails: service/port problem, not network

## What I learned
- ss -tlnp shows who listens where
- Docker runs on master, worker only calls it
