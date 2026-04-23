# docker-website

# 🐳 Dockerized Website Project

## 📌 Project Overview

This project demonstrates how to containerize a simple static website using Docker and deploy it using a web server.

Instead of opening the HTML file directly, the application is run inside a Docker container, simulating a real-world DevOps deployment.

---

## 🎯 Objectives

* Understand Docker basics
* Create a Docker image using a Dockerfile
* Run a containerized web application
* Expose application using port mapping

---

## 🛠️ Tech Stack

* Docker
* Nginx
* HTML

---

## 📂 Project Structure

devops-demo/
│── Dockerfile
│── index.html

---

## ⚙️ Dockerfile

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/
EXPOSE 80
```

---

## 🚀 How to Run the Project

### 1️⃣ Build Docker Image

docker build -t devops-app .

### 2️⃣ Run Container

docker run -d -p 8080:80 devops-app

### 3️⃣ Open in Browser

http://localhost:8080

<img width="949" height="264" alt="Screenshot 2026-04-24 001412" src="https://github.com/user-attachments/assets/8abf0733-fe52-413a-8b78-9c2b297c938d" />


---

## 🧠 Key Concepts

### 🔹 What is Docker?

Docker is a platform used to build, run, and manage applications inside containers.

### 🔹 What is a Dockerfile?

A Dockerfile is a script that contains instructions to build a Docker image.

### 🔹 What is an Image?

An image is a blueprint of an application.

### 🔹 What is a Container?

A container is a running instance of an image.

### 🔹 What is Port Mapping?

Port mapping connects a container port to a host machine port.

Example:
8080 (host) → 80 (container)

---

## ❌ Errors Faced & Solutions

### 🔸 Error 1: Docker not running

Error:
failed to connect to the docker API

Solution:

* Start Docker Desktop
* Wait until Docker is fully running

---

### 🔸 Error 2: Dockerfile not found

Error:
failed to read dockerfile: no such file or directory

Cause:

* Command executed outside project folder

Solution:
cd Desktop
cd devops-demo

---

### 🔸 Error 3: Wrong file extension

Problem:
index.html.txt instead of index.html

Solution:

* Enable file extensions
* Rename correctly

---

### 🔸 Error 4: Container exits immediately

Cause:

* Incorrect Dockerfile or no running server

Solution:

* Use Nginx base image
* Ensure correct configuration

---

### 🔸 Error 5: Git push rejected

Error:
failed to push some refs

Solution:
git pull origin main --allow-unrelated-histories
git push -u origin main

<img width="952" height="1030" alt="Screenshot 2026-04-24 002123" src="https://github.com/user-attachments/assets/76cc60c6-d3cf-43a3-9c8b-32fd83d03a3c" />


---
## 🔗 How I Uploaded This Project to GitHub

I followed these steps to push my local Docker project to GitHub:

### 1️⃣ Created a Repository

* Logged into GitHub
* Created a new public repository named `docker-website`

---

### 2️⃣ Initialized Git in Local Project

```bash
git init
```

---

### 3️⃣ Added Project Files

```bash
git add .
```

---

### 4️⃣ Committed Changes

```bash
git commit -m "Dockerized website project"
```

---

### 5️⃣ Connected Local Repo to GitHub

```bash
git remote add origin https://github.com/YOUR-USERNAME/docker-website.git
```

---

### 6️⃣ Pushed Code to GitHub

```bash
git branch -M main
git push -u origin main
```

---

### 7️⃣ Resolved Push Error

While pushing, I faced an error:

```
failed to push some refs
```

This happened because the remote repository already contained a README file.

✔ Solution:

```bash
git pull origin main --allow-unrelated-histories
git push -u origin main
```

---

### ✅ Final Result

* Successfully uploaded project files:

  * Dockerfile
  * index.html
  * README.md
* Repository is now available on GitHub


---

## 🎤 Interview Questions

### 1. What is Docker?

Docker is a containerization platform used to run applications in isolated environments.

---

### 2. What is the difference between Image and Container?

* Image: Blueprint
* Container: Running instance

---

### 3. What is Dockerfile?

A file containing instructions to build an image.

---

### 4. What is Nginx used for?

Nginx is a web server used to serve static content.

---

### 5. What is port mapping?

It connects host and container ports.

---

### 6. Why use Docker?

* Consistency
* Easy deployment
* Isolation

---

### 7. What happens in `docker build`?

It creates an image from Dockerfile.

---

### 8. What happens in `docker run`?

It creates and starts a container from an image.

---

## 📌 Conclusion

This project helped in understanding the fundamentals of Docker and how applications are deployed in real-world DevOps environments.

---

## 🚀 Future Improvements

* Add CI/CD pipeline
* Deploy on cloud
* Use Docker Compose
