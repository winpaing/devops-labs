# DevOps Labs

Hands-on labs by Win Paing Soe — Linux, Docker, Kubernetes, Terraform.
Background: core banking support + cloud infrastructure, now building toward Cloud/DevOps/SRE in Japan.

Each lab is written so someone else can follow it: goal, prerequisites,
step-by-step commands, expected result, troubleshooting, and what I learned.

## Lab Environment
- MacBook Pro 2018 (32GB)
- Vagrant + VirtualBox
- master: Ubuntu 24.04, 192.168.56.10
- worker: Ubuntu 24.04, 192.168.56.11

## Roadmap
- [x] Phase 0: Vagrant lab + Git
- [ ] Phase 1: Linux System Administration (in progress)
- [ ] Phase 2: Docker
- [ ] Phase 3: CI/CD (GitHub Actions)
- [ ] Phase 4: Kubernetes (kubeadm)
- [ ] Phase 5: AWS
- [ ] Phase 6: Terraform + Ansible
- [ ] Phase 7: Prometheus/Grafana + Capstone

## Labs

### Linux
- [Lab 01: System Check](linux-labs/01-system-check.md) — OS, kernel, memory, disk & inodes
- [Lab 02: Users & Permissions](linux-labs/02-users-permissions.md) — useradd, 600/644/755
- [Lab 03: SSH Key for GitHub](linux-labs/03-ssh-github.md) — multiple accounts, Host aliases, fixing a broken config

## Structure
- linux-labs/
- docker-labs/
- kubernetes-labs/
- terraform-labs/
