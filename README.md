# 📘 DevOps Command History Documentation – WSL + Docker + Kubernetes
## 1️⃣ System Information & Basic Setup
| Command | Description |
|--------|-------------|
| `uname -a` | Display system kernel information |
| `free -h` | Show memory usage in human-readable format |
| `df -h` | Show disk space usage |
| `nproc` | Show number of processing units |
| `htop` | Interactive process viewer (requires install) |
| `ps aux \| grep nginx` | Find processes related to Nginx |
| `sudo ss -ltnp \| grep :80` | Check what’s listening on port 80 |
| `sudo lsof -i :80` | Alternative to check port 80 usage |
| `which node` / `which npm` | Locate executable path |
| `cat /etc/os-release` | Show Linux distribution details |
| `ps -p 1 -o comm=` | Show init system (systemd or not) |

**Missed but useful:**
- `lscpu` – CPU details  
- `lsblk` – Block device info  
- `ip a` – Network interfaces  
- `systemctl list-units --type=service` – List all services  

---

## 2️⃣ WSL Specific Commands
| Command | Description |
|--------|-------------|
| `sudo nano /etc/wsl.conf` | Configure WSL settings (e.g., automount, interop) |
| `sudo nano /mnt/c/Users/MY-PC/.wslconfig` | Global WSL 2 settings (memory, processors) |

**Missed but useful:**
- `wsl --set-version <distro> 2` – Convert WSL distro to version 2  
- `wsl --shutdown` – Shut down all WSL instances  

---

## 3️⃣ Docker Basics
| Command | Description |
|--------|-------------|
| `docker --version` | Show Docker version |
| `docker run hello-world` | Test Docker installation |
| `docker run -d -p 8080:80 nginx` | Run Nginx container detached, map host port 8080 to container port 80 |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers (including stopped) |
| `docker stop <container>` | Stop a running container |
| `docker start <container>` | Start a stopped container |
| `docker rm -f <container>` | Force remove a container |
| `docker rmi -f <image>` | Force remove an image |
| `docker system prune -a --volumes` | Remove all unused containers, networks, images, and volumes |
| `docker logs <container>` | Fetch logs of a container (not in history, but vital) |
| `docker exec -it <container> bash` | Open interactive shell inside container |
| `docker build -t <tag> .` | Build an image from Dockerfile |
| `docker compose up -d` | Start services in detached mode |
| `docker compose up -d --build` | Rebuild images before starting |
| `docker compose down` | Stop and remove containers (not in history) |

**Note:** You used `docker compose` (v2) – the modern plugin version.

---

## 4️⃣ Working with Nginx on Host (Direct Installation)
| Command | Description |
|--------|-------------|
| `sudo apt update && sudo apt install nginx -y` | Install Nginx on WSL/Ubuntu |
| `sudo systemctl start nginx` | Start Nginx service |
| `sudo systemctl stop nginx` | Stop Nginx service |
| `sudo systemctl restart nginx` | Restart Nginx |
| `sudo systemctl status nginx` | Check Nginx service status |
| `sudo nginx -t` | Test Nginx configuration syntax |
| `sudo nginx -T` | Test and print full configuration |
| `sudo cp -r /mnt/c/.../* /usr/share/nginx/html/` | Copy static website files to Nginx web root |
| `sudo chown -R www-data:www-data /usr/share/nginx/html` | Change ownership for web files |
| `sudo chmod -R 755 /usr/share/nginx/html` | Set correct permissions |
| `sudo nano /etc/nginx/sites-available/default` | Edit default site config |
| `sudo ln -s /etc/nginx/sites-available/wemurz /etc/nginx/sites-enabled/` | Enable a custom site |
| `sudo rm /etc/nginx/sites-enabled/default` | Disable default site |

---

## 5️⃣ Node.js & npm Environment
| Command | Description |
|--------|-------------|
| `sudo apt install -y nodejs npm` | Install Node.js and npm from Ubuntu repo |
| `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh \| bash` | Install NVM |
| `source ~/.bashrc` | Reload bash config |
| `nvm install 22` | Install Node.js version 22 |
| `nvm use 22` | Switch to Node 22 |
| `npm init -y` | Create default `package.json` |
| `npm install express mongoose dotenv cors` | Install backend dependencies |
| `npm install -g serve` | Install `serve` globally for static file serving |
| `npm start` | Run start script |
| `npm install -g npm@11.8.0` | Upgrade npm globally |

**Missed but useful:**
- `npm run <script>` – Run custom scripts  
- `npm install --save-dev <pkg>` – Install dev dependency  
- `npx create-react-app my-app` – Create React app  

---

## 6️⃣ Git & GitHub Workflow
| Command | Description |
|--------|-------------|
| `git init` | Initialize a new Git repository |
| `git config --global user.name "Aditya Vishwakarma"` | Set global username |
| `git config --global user.email "adityasraazvishwakarma@gmail.com"` | Set global email |
| `git add .` | Stage all changes |
| `git commit -m "message"` | Commit staged changes |
| `git branch -M main` | Rename branch to `main` |
| `git remote add origin <url>` | Add remote repository |
| `git push -u origin main` | Push and set upstream |
| `git status` | Show working tree status |
| `git log --oneline` | Show commit history (not in history, but useful) |
| `git config --global --unset credential.helper` | Remove saved credentials |
| `git config --system --unset credential.helper` | Remove system-level credentials |

**Missed but useful:**
- `git pull origin main` – Pull latest changes  
- `git checkout -b <branch>` – Create and switch to new branch  
- `git merge <branch>` – Merge branch  
- `git clone <url>` – Clone remote repository  

---

## 7️⃣ Docker Compose Projects
### 🔹 Nginx Reverse Proxy (`nginx-reverse-proxy/`)
| Command | Description |
|--------|-------------|
| `mkdir nginx app` | Create directories for Nginx config and app |
| `touch docker-compose.yml nginx/nginx.conf app/server.js` | Create necessary files |
| `code .` | Open VS Code in current directory |
| `docker compose up -d` | Start containers in background |
| `docker compose up -d --build` | Rebuild and start |

**Missed but useful:**
- `docker compose logs` – View service logs  
- `docker compose down -v` – Stop and remove volumes  

### 🔹 Full‑Stack Project (`docker-production-mastery/`)
| Command | Description |
|--------|-------------|
| `mkdir frontend backend nginx` | Create multi-service structure |
| `touch docker-compose.yml docker-compose.dev.yml` | Production & dev compose files |
| `npm init -y` (in backend) | Initialize Node backend |
| `npm install express mongoose dotenv cors` | Install backend deps |
| `npm create vite@latest .` (in frontend) | Create Vite React frontend |
| `touch .env Dockerfile` | Create env and Dockerfile |
| `docker compose up --build` | Build and run all services |

**Missed but useful:**
- Use environment files with `env_file` in compose  
- Add health checks in Dockerfiles  
- Use `depends_on` with condition in compose  

---

## 8️⃣ Kubernetes with Kind (Local Cluster)
| Command | Description |
|--------|-------------|
| `kind version` | Check Kind version |
| `kind create cluster --name dev-cluster` | Create single-node cluster |
| `kind create cluster --config kind-config.yml --name my-kind-cluster` | Create cluster with custom config |
| `kind get clusters` | List Kind clusters |
| `kind delete cluster --name my-kind-cluster` | Delete a cluster |
| `kubectl cluster-info --context kind-my-kind-cluster` | Show cluster info for specific context |
| `kubectl get nodes` | List nodes in cluster |
| `kubectl get namespaces` / `kubectl get ns` | List all namespaces |
| `kubectl create ns nginx` | Create namespace |
| `kubectl delete ns nginx` | Delete namespace |
| `kubectl apply -f <file>.yml` | Apply resource from file |
| `kubectl get pods -n nginx` | List pods in namespace |
| `kubectl describe pod <pod> -n nginx` | Detailed info about a pod |
| `kubectl exec -it pod/<pod> -n nginx -- bash` | Open shell inside pod container |
| `kubectl port-forward pod/<pod> 8080:80 -n nginx` | Forward local port to pod port |
| `kubectl get deployment -n nginx` | List deployments |
| `kubectl scale deployment/nginx-deployment --replicas=5 -n nginx` | Scale deployment |
| `kubectl set image deployment/nginx-deployment nginx=nginx:1.16.1 -n nginx` | Update image |
| `kubectl delete -f <file>.yml` | Delete resources defined in file |
| `kubectl delete pod <pod> -n nginx` | Delete specific pod |

**Missed but crucial:**
- `kubectl rollout status deployment/nginx-deployment -n nginx` – Check rollout status  
- `kubectl rollout history deployment/nginx-deployment -n nginx` – View revision history  
- `kubectl rollout undo deployment/nginx-deployment -n nginx` – Rollback  
- `kubectl logs <pod> -n nginx` – View pod logs  
- `kubectl get svc -n nginx` – List services  
- `kubectl expose deployment/nginx-deployment --port=80 --target-port=80 --type=NodePort -n nginx` – Create service  
- `kubectl delete deployment/nginx-deployment -n nginx` – Delete deployment  

---

## 9️⃣ Sample Kubernetes Manifests You Created
- **`namespace.yml`** – Defines `nginx` namespace  
- **`pods.yml`** – Simple pod definition  
- **`deployment.yml`** – Deployment with replicas, update strategy  

---

## 🔟 GitHub Actions (CI/CD)
| Command | Description |
|--------|-------------|
| `mkdir -p .github/workflows` | Create directory for workflows |
| `nano .github/workflows/ci.yml` | Create a CI pipeline file |
| `git add . && git commit -m "Added CI pipeline"` | Commit workflow |
| `git push` | Push to trigger action |

**Missed but useful:**
- Use `actions/checkout@v4` – Checkout code  
- Use `docker/login-action@v3` – Login to container registry  
- Use `docker/build-push-action@v5` – Build and push Docker image  

---

## 1️⃣1️⃣ File & Directory Management
| Command | Description |
|--------|-------------|
| `ls`, `ll`, `la` | List files |
| `cd <dir>` | Change directory |
| `mkdir <dir>` | Create directory |
| `touch <file>` | Create empty file |
| `cp -r <src> <dest>` | Copy recursively |
| `mv <src> <dest>` | Move/rename |
| `rm <file>` | Remove file |
| `rm -r <dir>` | Remove directory recursively |
| `rm -rf <dir>` | Force remove (careful!) |
| `find . -name "*.yml"` | Find files by pattern (not in history) |
| `grep -r "pattern" .` | Search inside files (not in history) |

---

## 1️⃣2️⃣ Useful Commands You Missed – Quick Reference

### Docker
- `docker image prune -a` – Remove dangling images  
- `docker volume prune` – Remove unused volumes  
- `docker network ls` – List networks  
- `docker inspect <container>` – Detailed metadata  

### Kubernetes
- `kubectl api-resources` – List all resource types  
- `kubectl explain pod` – Documentation of a resource  
- `kubectl top pod` – Show resource usage (needs metrics server)  
- `kubectl config view` – Show current kubeconfig  
- `kubectl config use-context <name>` – Switch context  

### Git
- `git diff` – Show changes not staged  
- `git stash` – Temporarily save changes  
- `git remote -v` – Show remote URLs  

### System
- `sudo systemctl enable docker` – Enable Docker on boot  
- `sudo systemctl daemon-reload` – Reload systemd configs  
- `crontab -e` – Schedule cron jobs  

---

## 🧠 Summary of Your Workflow Journey

1. **System setup** – WSL, Docker Desktop, Nginx on host  
2. **Container basics** – Run, stop, remove containers  
3. **Project scaffolding** – Node.js apps, Dockerfiles, docker-compose  
4. **Version control** – Git init, commit, push to GitHub  
5. **CI/CD** – GitHub Actions basics  
6. **Local Kubernetes** – Kind cluster, namespace, pods, deployments  
7. **Scaling & updates** – `scale`, `set image`, port-forward  
8. **Cleanup** – Docker prune, kind delete cluster  

---
