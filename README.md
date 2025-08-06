# PrimeStream DevSecOps Deployment 🚀

A full-stack, monolithic video streaming platform (PrimeStream) deployed using modern DevOps and DevSecOps practices — powered by Kubernetes, Jenkins, Docker, and AWS EKS. The project mimics enterprise-scale CI/CD, infrastructure automation, container security, and monitoring pipelines.

---

## 📽️ Project Overview

This project demonstrates a production-grade deployment pipeline for a media streaming app using:

- ✅ **CI/CD** via Jenkins and GitHub Actions
- 🚀 **Kubernetes** cluster orchestration (EKS-compatible)
- 🐳 **Docker** containerization
- 🔐 **Security** via Trivy, SonarQube
- 📊 **Monitoring** with Prometheus & Grafana
- ⚙️ **Infrastructure as Code** with Terraform

---

## 🏗️ Folder Structure

```plaintext
PrimeStream-devops/
│
├── src/                  # Source code for app (monolith)
├── docker/               # Dockerfile and container setup
├── kubernetes/           # K8s manifests (Deployments, Services, Ingress, etc.)
├── terraform/            # EKS infra provisioning via Terraform
├── scripts/              # Shell scripts for automation
├── monitoring/           # Prometheus + Grafana stack
├── Jenkinsfile           # Jenkins CI pipeline
├── Jenkinsfile2-eks      # Jenkinsfile for AWS EKS deployment
├── Dockerfile            # App Dockerfile
├── README.md             # Project overview and instructions
└── progress-notes/       # Work logs, progress notes, and planning
```

---

## ⚙️ CI/CD Pipeline (Jenkins)

1. **Clone & Build**
2. **Static Code Analysis** (SonarQube)
3. **Docker Build + Push** (to DockerHub)
4. **Image Scanning** (Trivy)
5. **K8s Deploy to EKS** (via kubectl)

---

## 🧠 Tech Stack

| Area           | Tools Used                                       |
|----------------|--------------------------------------------------|
| CI/CD          | Jenkins, GitHub Actions                          |
| Orchestration  | Kubernetes (EKS-compatible)                      |
| Containerization | Docker, DockerHub                              |
| Monitoring     | Prometheus, Grafana                              |
| Security       | SonarQube, Trivy                                 |
| Infra-as-Code  | Terraform                                        |
| Scripting      | Bash                                             |

---

## 🌐 Live Demo / Portfolio

👤 **Developer**: [Pranay Dodiya](https://www.linkedin.com/in/pranay-dodiya/)  
🌍 **Portfolio**: [pranay-dodiya-portfolio.vercel.app](https://pranay-dodiya-portfolio.vercel.app/)

---

## 🛠️ Deployment Instructions (for local testing)

```bash
# Clone the repo
git clone https://github.com/pranaydodiya/PrimeStream-devops.git
cd PrimeStream-devops

# Build Docker image
docker build -t primestream-app .

# Run locally
docker run -p 3000:3000 primestream-app
```

---

## 🔐 Security Pipeline

- ✅ **SonarQube**: Code quality & vulnerabilities
- ✅ **Trivy**: Container vulnerability scanning
- ✅ **Secret detection**, unused package scan, and dependency checks

---

## 📡 Monitoring Dashboard

![Grafana dashboard](https://raw.githubusercontent.com/Aseemakram19/amazon-prime-video-kubernetes/main/screenshots/grafana.png)

> *Includes CPU, Memory, Pod Health, and Application-level metrics.*

---

## 🏁 Future Enhancements

- [ ] Multi-environment deployment (Dev, QA, Prod)
- [ ] Helm chart packaging
- [ ] GitOps integration (ArgoCD or FluxCD)
- [ ] Logging with EFK stack

---

## 🤝 Contributing

This project is open for collaboration and improvement. Feel free to fork and contribute via PRs!

---

