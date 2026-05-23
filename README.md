# DevOps Intern Final Pipeline

![CI Pipeline](https://github.com/IAM-Mavericks/devops-intern-final/actions/workflows/ci.yml/badge.svg)

**Author:** IAM-Mavericks  
**Date:** May 2026  

## Project Description
This repository implements a complete, simulated DevOps pipeline workflow utilizing open-source tools. It covers local scripting, Docker containerization, automated continuous integration via GitHub Actions, service orchestration deployment via HashiCorp Nomad, and log observability tracking using Grafana Loki.

---

## How to Run Each Component

1. Linux Basics & Scripting
The system information script collects and displays the current user execution environment, system date/time stamps, and available disk partition layouts.
*Command to run:*
```Bash
  ./scripts/sysinfo.sh

2. Docker Containerization
The Python script is packaged into an isolated Docker container image.

How to build the container image:
```Bash
docker build -t hello-devops .

How to run the container image locally:
```Bash
docker run hello-devop

3. CI/CD Pipeline
An automated GitHub Actions workflow (ci.yml) runs the Python script automatically on every code push to verify it works.

4. Job Deployment with Nomad
A Nomad job configuration file (hello.nomad) used to deploy and manage our Docker container application.

How to run the deployment job:
```Bash
nomad job run nomad/hello.nomad

5. Monitoring with Grafana Loki
A local container system configured to pull and collect centralized application engine logs.

How to start the Loki logger engine:
```Bash
docker run -d --name=loki -p 3100:3100 grafana/loki:latest
