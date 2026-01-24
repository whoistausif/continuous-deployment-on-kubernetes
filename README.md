# Continuous Deployment on Kubernetes 🚀

This project demonstrates a complete **Continuous Deployment (CD) pipeline on Kubernetes**, where application changes are automatically built, tested, containerized, and deployed to a Kubernetes cluster.

---

## 📌 Overview

Continuous Deployment ensures that every code change passing automated tests is deployed to production automatically.  
This project showcases a practical CD workflow using **Docker, Kubernetes, and CI/CD tools**.

---

## 🧱 Tech Stack

- **Docker** – Containerization
- **Kubernetes** – Container orchestration
- **GitHub** – Source code management
- **CI/CD Tool** (GitHub Actions / Jenkins / Argo CD)
- **Container Registry** (Docker Hub / GitHub Container Registry)
- **kubectl** – Kubernetes CLI

---

## 🔁 Deployment Workflow

1. Developer pushes code to GitHub
2. CI pipeline is triggered
3. Application is built and tested
4. Docker image is created
5. Image is pushed to container registry
6. Kubernetes manifests are applied
7. Application is deployed/updated in the cluster

---


