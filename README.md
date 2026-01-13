# CI/CD Pipeline using Jenkins, Docker, Apache, and Tomcat

## Project Overview
This project demonstrates a complete CI/CD pipeline where Jenkins pulls code from GitHub and deploys applications into Apache and Tomcat servers running inside Docker containers.

## Tools
- GitHub
- Jenkins (Docker container)
- Docker
- Apache HTTP Server
- Apache Tomcat
- WSL (Ubuntu)

##  Architecture
GitHub → Jenkins → Docker → Apache / Tomcat

## What This Pipeline Does
- Jenkins pulls code from GitHub
- Deploys `index.html` into Apache container
- Deploys `sample.war` into Tomcat container
- Applications are accessible via browser

##  Deployment Method
Deployment is done using Docker commands:
- `docker cp` is used to copy files directly into running containers

##  Application URLs
- Apache: http://localhost:8081
- Tomcat: http://localhost:8082/sample

## 📸 Screenshots
Screenshots are available in the `screenshots/` folder showing:
- Jenkins job success
- Apache output
- Tomcat output
