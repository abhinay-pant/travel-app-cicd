# ✈️ Travel Web Application – CI/CD Automation using Jenkins & Docker

A Flask-based travel web application demonstrating an end-to-end CI/CD pipeline using Jenkins, Docker, and GitHub. The project showcases automated build, testing, Docker image creation, and deployment practices commonly used in DevOps environments.

---

## 🚀 Features

- Flask-based Travel Web Application
- Responsive web interface using HTML templates
- Dockerized application for consistent deployments
- Docker Compose support for local development
- Automated CI/CD pipeline using Jenkins Declarative Pipeline
- GitHub Webhook integration for automatic pipeline triggering
- Automated source code checkout and build
- Automated unit testing using Pytest
- Docker image build and versioning
- Secure credential management using Jenkins Credentials
- Automated Docker image publishing to Docker Hub
- Post-deployment health checks
- Email notifications for pipeline status
- Automated workspace cleanup after builds

---

## 🛠️ Tech Stack

- Python
- Flask
- HTML
- Docker
- Docker Compose
- Jenkins
- Git
- GitHub
- Pytest

---

## 📂 Project Structure

```
travel-app-cicd/
├── templates/
├── app.py
├── test_app.py
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
├── Jenkinsfile
└── README.md
```

---

## ⚙️ CI/CD Workflow

```
Developer
    │
    ▼
GitHub Repository
    │
    ▼
GitHub Webhook
    │
    ▼
Jenkins Pipeline
    │
    ├── Checkout Source Code
    ├── Install Dependencies
    ├── Run Unit Tests
    ├── Build Docker Image
    ├── Tag Docker Image
    ├── Push Image to Docker Hub
    ├── Deploy Application
    ├── Health Check
    ├── Email Notification
    └── Workspace Cleanup
```

---

## 🐳 Running Locally

### Clone Repository

```bash
git clone https://github.com/abhinay-pant/travel-app-cicd.git
cd travel-app-cicd
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run Application

```bash
python app.py
```

---

## Run with Docker

Build Image

```bash
docker build -t travel-app .
```

Run Container

```bash
docker run -d -p 5000:5000 travel-app
```

---

## Run with Docker Compose

```bash
docker-compose up --build
```

---

## Jenkins Pipeline Stages

- Source Code Checkout
- Dependency Installation
- Unit Testing
- Docker Image Build
- Docker Image Versioning
- Docker Hub Push
- Application Deployment
- Health Check
- Email Notification
- Workspace Cleanup

---

## Testing

Run unit tests using:

```bash
pytest
```

---

## Future Enhancements

- Kubernetes Deployment
- Azure DevOps Pipeline
- Terraform Infrastructure Provisioning
- SonarQube Code Quality Analysis
- Trivy Container Image Scanning
- Prometheus Monitoring
- Grafana Dashboard
- AKS Deployment
- HTTPS with NGINX Reverse Proxy

---

## Author

**Abhinay Pant**

GitHub: https://github.com/abhinay-pant