# E-Commerce CI/CD Platform

A complete CI/CD pipeline project with microservices backend and frontend application using Jenkins, Docker, and Kubernetes.

## 📁 Project Structure

```
.
├── apps/
│   ├── backend/          # Java Spring Boot microservice
│   └── frontend/         # React frontend application
├── deploy/
│   ├── docker/           # Docker Compose setup
│   ├── jenkins/          # CI/CD pipeline configs
│   └── kubernetes/       # K8s deployment configs
├── Jenkinsfile           # Main CI/CD pipeline
└── README.md            # This file
```

## 🚀 Quick Start

### Prerequisites
- **Java 17+** - For backend development
- **Node.js 16+** - For frontend development  
- **Maven 3.8+** - For building Java services
- **Docker & Docker Compose** - For containerization
- **Jenkins** - For CI/CD automation (optional for local development)

### Run Backend Service

```bash
# Build
cd apps/backend
mvn clean package

# Run
mvn spring-boot:run
```

The backend service will start on `http://localhost:8080`

### Run Frontend Application

```bash
# Install dependencies
cd apps/frontend
npm install

# Start development server
npm start
```

The frontend will be available at `http://localhost:3000`

### Local Development with Docker

```bash
cd deploy/docker
docker-compose up -d
```

This starts all services locally with Docker containers.

## 📋 What's Inside

| Folder | Purpose |
|--------|---------|
| `apps/backend/` | Spring Boot microservice (Java) |
| `apps/frontend/` | React web application |
| `deploy/docker/` | Docker Compose for local development |
| `deploy/jenkins/` | Jenkins pipeline configuration |
| `deploy/kubernetes/` | Kubernetes deployment manifests |

## 🔄 CI/CD Pipeline

The project includes automated CI/CD using Jenkins:

- **Build** - Compile code and run tests
- **Package** - Create Docker images
- **Deploy** - Push to Kubernetes

See `Jenkinsfile` for the main pipeline configuration.

## 💻 Development

### Backend
- Location: `apps/backend/`
- Framework: Spring Boot 3.x
- Language: Java 17
- Build: Maven

### Frontend
- Location: `apps/frontend/`
- Framework: React 18
- Language: JavaScript
- Build: npm

# 📌 Author

Developed by Rushikesh Panchal – Cloud/DevOps Engineer 🚀


