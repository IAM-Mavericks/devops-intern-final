# DevOps Intern Final Assessment

**Name:** IAM-Mavericks  
**Date:** May 23, 2026  

## Project Description
This repository contains a complete DevOps pipeline that automates a sample Python application. It demonstrates system scripting, containerization with Docker, CI/CD automation using GitHub Actions, deployment orchestration with Nomad, and log monitoring using Grafana Loki.

---

## How to Run Each Component

1. Linux Basics & Scripting
The system information script collects and displays the current user execution environment, system date/time stamps, and available disk partition layouts.
* **Command to run the script:**
```bash
./scripts/sysinfo.sh


2. Docker Containerization
The Python script is packaged into an isolated Docker container image.
* **How to build the container image:**
```bash
docker build -t hello-devops .

* **How to run the container image locally:**
```bash
docker run hello-devops


3. CI/CD Pipeline
An automated GitHub Actions workflow (\`ci.yml\`) runs the Python script automatically on every code push to verify it works.

4. Job Deployment with Nomad
A Nomad job configuration file (\`hello.nomad\`) used to deploy and manage our Docker container app.
* **How to run the deployment job:**
```bash
nomad job run nomad/hello.nomad


5. Monitoring with Grafana Loki
A local container system configured to pull and collect centralized application engine logs.
* **How to start the Loki logger engine:**
```bash
docker run -d --name=loki -p 3100:3100 grafana/loki:latest

