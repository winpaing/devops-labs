# Docker Lab 01: Install Docker + nginx + Custom Image

## Goal
Install Docker, run nginx, reach it from another VM, then build a custom image.

## Prerequisites
- Ubuntu 24.04 master (192.168.56.10) + worker (192.168.56.11)

## Step 1: Install
```bash
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER
exit
vagrant ssh master
docker --version
docker run hello-world
```

## Step 2: nginx container
```bash
docker run -d --name web -p 8080:80 nginx:alpine
docker ps
curl localhost:8080
```
From worker:
```bash
curl 192.168.56.10:8080
```

## Step 3: Custom image
```bash
mkdir -p ~/myweb && cd ~/myweb
echo '<h1>Hello from Win Paing DevOps Lab</h1>' > index.html
printf 'FROM nginx:alpine\nCOPY index.html /usr/share/nginx/html/index.html\n' > Dockerfile
docker build -t myweb:v1 .
docker run -d --name myweb -p 8081:80 myweb:v1
curl localhost:8081
docker logs myweb
```

## Expected result
- hello-world Exited (0)
- Welcome to nginx from worker
- Custom page on 8081, logs show GET / 200

## Troubleshooting
- Permission denied docker.sock: re-login after usermod
- Container crash: docker logs <name> first, then docker ps -a

## What I learned
- -p host:container port mapping
- Dockerfile FROM + COPY, build then run
- docker logs is first debug step
