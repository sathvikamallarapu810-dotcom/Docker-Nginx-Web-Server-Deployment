# 🐳 Docker Nginx Web Server Deployment

> A hands-on Docker project demonstrating containerization by deploying an Nginx web server locally.

---

## 📖 Overview

This project focuses on understanding Docker fundamentals through practical implementation. Instead of installing software manually, I used Docker to pull an official Nginx image, create a container, expose it on port 80, and access the application through a web browser.

This project helped me understand how containerization simplifies application deployment and ensures consistency across different environments.

---

## 🎯 Objectives

- Learn Docker fundamentals
- Understand Docker Images and Containers
- Deploy an Nginx web server using Docker
- Manage Docker containers using CLI commands
- Gain hands-on experience with containerized applications

---

## 🧰 Technologies Used

- Docker Desktop
- Docker CLI
- Nginx
- Windows Command Prompt

---

## 📋 Implementation Steps

### Step 1: Verify Docker Installation

```bash
docker --version
docker info
```

---

### Step 2: Download the Official Nginx Image

```bash
docker pull nginx
```

---

### Step 3: Verify Available Images

```bash
docker images
```

---

### Step 4: Create and Run a Container

```bash
docker run -d -p 80:80 --name my-nginx nginx
```

---

### Step 5: Verify Running Containers

```bash
docker ps
```

---

### Step 6: Access the Application

Open:

```
http://localhost
```

The browser displays the **Welcome to nginx!** page, confirming the container is running successfully.

---

### Step 7: Stop the Container

```bash
docker stop my-nginx
```

---

### Step 8: Restart the Container

```bash
docker start my-nginx
```

---

### Step 9: Remove the Container

```bash
docker stop my-nginx
docker rm my-nginx
```

---

## 📊 Docker Workflow

```
Docker Hub
      │
      ▼
docker pull nginx
      │
      ▼
Docker Image
      │
docker run
      ▼
Docker Container
      │
      ▼
Nginx Web Server
      │
      ▼
http://localhost
```

---

## 💡 Key Concepts Learned

- Docker Architecture
- Docker Images
- Docker Containers
- Container Lifecycle
- Port Mapping
- Docker CLI Commands
- Container Isolation
- Lightweight Deployment

---

## 🌍 Real-World Applications

Docker is widely used for:

- Cloud-native applications
- Microservices
- DevOps pipelines
- CI/CD automation
- Kubernetes deployments
- Application portability

---

## 🚀 Skills Demonstrated

✔ Docker Installation

✔ Image Management

✔ Container Deployment

✔ Port Mapping

✔ Docker CLI

✔ Container Lifecycle Management

---
##screenshots

<img width="959" height="566" alt="Screenshot 2026-07-31 002616" src="https://github.com/user-attachments/assets/da31b344-8cf1-4aee-a3bf-d2e867003e44" />

<img width="959" height="566" alt="Screenshot 2026-07-31 002638" src="https://github.com/user-attachments/assets/f4d48d3d-e21c-4dac-a6a9-a809f694adfb" />

<img width="959" height="559" alt="Screenshot 2026-07-31 002655" src="https://github.com/user-attachments/assets/f39ce3d9-a1b1-4ce8-8e17-00b5a632a7da" />

<img width="959" height="566" alt="Screenshot 2026-07-31 002708" src="https://github.com/user-attachments/assets/fea19231-51f4-4899-97a7-60273158b425" />

<img width="957" height="545" alt="Screenshot 2026-07-31 002731" src="https://github.com/user-attachments/assets/8e42c58a-0f3b-4a82-940c-9ad78b64e964" />


## 📌 Outcome

Successfully deployed a containerized Nginx web server and gained practical experience with Docker's core workflow, strengthening my Cloud Engineering and DevOps fundamentals.

---

## 👩‍💻 Author

**Sathvika Mallarapu**

Aspiring Cloud Engineer | AWS | Linux | Docker | Networking | Git & GitHub
