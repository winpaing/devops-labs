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

- Phase 0: Vagrant lab + Git ✅
- Phase 1: Linux System Administration (in progress)
- Phase 2: Docker (in progress)
- Phase 3: CI/CD (GitHub Actions)
- Phase 4: Kubernetes (kubeadm)
- Phase 5: AWS
- Phase 6: Terraform + Ansible
- Phase 7: Prometheus/Grafana + Capstone

## Labs

### Linux

- [Lab 01: System Check](linux-labs/01-system-check.md) — OS, kernel, memory, disk & inodes
- [Lab 02: Users & Permissions](linux-labs/02-users-permissions.md) — useradd, 600/644/755
- [Lab 03: SSH Key for GitHub](linux-labs/03-ssh-github.md) — multiple accounts, Host aliases, fixing a broken config
- [Lab 04: Process & Service](linux-labs/04-process-service.md) — find a CPU-heavy process, `kill -15` before `kill -9`, `systemctl` + `journalctl`
- [Lab 05: Networking](linux-labs/05-networking.md) — `ss -tlnp`, ping and curl between master and worker
- [Lab 06: SSH Hardening](linux-labs/06-ssh-hardening.md) — key login first, then disable password/root login; why `01-hardening.conf` must sort before cloud-init
- [Lab 07: LVM Extend](linux-labs/07-lvm-extend.md) — extend the root LV from 31G to 41G online with `lvextend` + `resize2fs`

- [Lab 08: Firewall UFW](linux-labs/08-firewall-ufw.md) — allow SSH first, then enable

### Docker

- [Lab 01: Docker + Nginx](docker-labs/01-docker-nginx.md) — install Docker on master, run nginx, build a custom `myweb:v1` image, curl it from worker

## Structure

- `linux-labs/` — Linux System Administration labs
- `docker-labs/` — Docker labs
- `kubernetes-labs/` — planned (Phase 4)
- `terraform-labs/` — planned (Phase 6)
