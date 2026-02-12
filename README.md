# 📦 WSL + Docker + Kubernetes DevOps Practice Guide

> A complete hands-on DevOps learning documentation based on real command usage inside WSL2.
> Covers Linux, Docker, Git, Nginx, Node.js, KIND, and Kubernetes.

---

# 🖥️ 1. WSL & Linux Basics

## 🔹 System Information

```bash
uname -a          # Full system information
uname -m          # CPU architecture
free -h           # Memory usage
df -h             # Disk usage
nproc             # Number of CPU cores
```

---

## 🔹 Navigation

```bash
pwd               # Print working directory
ls                # List files
ls -la            # List including hidden files
cd folder         # Change directory
cd ..             # Go back one level
cd ~              # Go to home directory
```

---

## 🔹 File & Directory Management

```bash
mkdir foldername          # Create directory
touch filename            # Create file
cp -r source dest         # Copy recursively
mv source dest            # Move or rename
rm file                   # Remove file
rm -r folder              # Remove directory
```

### 🔥 Important (Advanced Bash)

```bash
history                   # Show command history
clear                     # Clear terminal
which command             # Locate command binary
```

---

# 🐳 2. Docker Commands

## 🔹 Check Installation

```bash
docker --version
docker info
```

---

## 🔹 Container Management

```bash
docker ps                 # Running containers
docker ps -a              # All containers
docker run hello-world
docker run -d -p 8080:80 nginx
docker stop <container_id>
docker start <container_id>
docker restart <container_id>
docker rm <container_id>
docker rm -f <container_id>
```

---

## 🔹 Image Management

```bash
docker images
docker rmi image_name
docker rmi -f image_name
```

---

## 🔹 Build Image

```bash
docker build -t demo-app .
```

* `-t` → Tag name
* `.` → Current directory

---

## 🔹 Docker Compose

```bash
docker compose up
docker compose up -d
docker compose up --build
docker compose down
```

---

## 🔹 Cleanup (Very Important)

```bash
docker system prune -a --volumes
```

Removes:

* Stopped containers
* Unused images
* Networks
* Volumes

---

## 🔹 Logs & Debugging (Important Commands You Missed)

```bash
docker logs <container_id>
docker logs -f <container_id>
docker exec -it <container_id> bash
docker inspect <container_id>
docker stats
```

---

# 🌿 3. Git & GitHub

## 🔹 Initial Setup

```bash
git init
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

---

## 🔹 Basic Workflow

```bash
git status
git add .
git commit -m "message"
git branch -M main
git remote add origin <repo_url>
git push -u origin main
```

---

## 🔹 Important Extra Commands

```bash
git pull origin main
git log
git diff
git clone <repo_url>
git reset --hard HEAD
```

---

# 🟢 4. Node.js & NVM

## 🔹 Install NVM

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.bashrc
```

---

## 🔹 Install & Use Node

```bash
nvm install 22
nvm use 22
node -v
npm -v
```

---

## 🔹 Run Node App

```bash
npm init -y
npm install express
npm start
```

---

# 🌐 5. Nginx (System-Level Setup in WSL)

## 🔹 Install

```bash
sudo apt update
sudo apt install nginx -y
```

---

## 🔹 Manage Service

```bash
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl status nginx
sudo nginx -t
```

---

## 🔹 Nginx Config Location

```bash
/etc/nginx/sites-available/
/etc/nginx/sites-enabled/
```

---

## 🔹 Permissions Fix

```bash
sudo chown -R www-data:www-data /usr/share/nginx/html
sudo chmod -R 755 /usr/share/nginx/html
```

---

## 🔹 Debug Port Issues

```bash
sudo lsof -i :80
sudo ss -ltnp | grep :80
ps aux | grep nginx
```

---

# ☸️ 6. KIND (Kubernetes in Docker)

## 🔹 Check Version

```bash
kind version
kubectl version --client
```

---

## 🔹 Create Cluster

```bash
kind create cluster --name my-kind-cluster
kind create cluster --config kind-config.yml --name my-kind-cluster
```

---

## 🔹 Delete Cluster

```bash
kind delete cluster --name my-kind-cluster
kind get clusters
```

---

# ☸️ 7. Kubernetes (kubectl Commands)

---

## 🔹 Cluster & Nodes

```bash
kubectl cluster-info
kubectl get nodes
kubectl config get-contexts
```

---

## 🔹 Namespaces

```bash
kubectl get ns
kubectl create ns nginx
kubectl delete ns nginx
```

---

## 🔹 Pods

```bash
kubectl get pods
kubectl get pods -n nginx
kubectl describe pod <pod_name> -n nginx
kubectl delete pod <pod_name> -n nginx
```

---

## 🔹 Exec Into Pod

```bash
kubectl exec -it pod/nginx-pod -n nginx -- bash
```

---

## 🔹 Port Forward

```bash
kubectl port-forward pod/nginx-pod 8080:80 -n nginx
```

Access via:

```
http://localhost:8080
```

---

# 🚀 8. Deployments

## 🔹 Apply YAML

```bash
kubectl apply -f deployment.yml
```

---

## 🔹 Get Deployment

```bash
kubectl get deployment -n nginx
```

---

## 🔹 Scale

```bash
kubectl scale deployment/nginx-deployment -n nginx --replicas=5
```

---

## 🔹 Rolling Update

```bash
kubectl set image deployment/nginx-deployment nginx=nginx:1.16.1 -n nginx
```

---

## 🔹 Rollback (Important Missed Command)

```bash
kubectl rollout undo deployment/nginx-deployment -n nginx
```

---

## 🔹 Delete Deployment

```bash
kubectl delete -f deployment.yml
```

---

# 🔍 9. Resource Monitoring (Important)

```bash
kubectl get pods -o wide
kubectl top pods
kubectl top nodes
```

*(Requires metrics-server)*

---

# 🧹 10. System Debugging & Maintenance

```bash
htop
history
docker stats
free -h
df -h
```

---

# 📁 Suggested Project Structure

```
DevOps/
│
├── docker-production-mastery/
├── nginx-reverse-proxy/
├── kubernetes/
│   ├── namespace.yml
│   ├── pods.yml
│   └── deployment.yml
└── README.md
```

---

# 🎯 What This Repository Covers

✔ Linux & WSL
✔ Docker Containers
✔ Docker Compose
✔ Git & GitHub
✔ Node.js
✔ Nginx
✔ KIND Cluster
✔ Kubernetes Pods
✔ Namespaces
✔ Deployments
✔ Scaling
✔ Rolling Updates
✔ Debugging

---

# 🏆 Learning Outcome

This repository demonstrates:

* Real hands-on DevOps practice
* Local Kubernetes setup using KIND
* Containerization using Docker
* Service management with Nginx
* Full CI/CD workflow understanding

---

