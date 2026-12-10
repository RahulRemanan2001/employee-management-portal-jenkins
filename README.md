# Employee Management Portal – Automated CI/CD Deployment

An end-to-end DevOps project demonstrating automated application building, Docker containerization, Amazon ECR image management, and Kubernetes deployment using Jenkins CI/CD pipelines.

## Project Overview

The Employee Management Portal is a simple web application deployed through an automated CI/CD pipeline.

Whenever code is pushed to the GitHub repository, a GitHub webhook triggers Jenkins. Jenkins retrieves the source code, builds and tests the Docker image, pushes it to Amazon ECR, and deploys the application to a Kubernetes cluster running on Minikube.

The project demonstrates the integration of cloud infrastructure, continuous integration, containerization, container registry management, and container orchestration.

## Architecture

**CI/CD Workflow:**

```text
          Developer
              |
              v
         GitHub Repository
              |
              | GitHub Webhook
              v
          Jenkins CI/CD
              |
              v
       Build Application
              |
              v
        Docker Image
              |
              v
        Smoke Testing
              |
              v
          Amazon ECR
              |
              v
       Kubernetes (Minikube)
              |
        +-----+-----+
        |           |
        v           v
     Pod 1       Pod 2
        |           |
        +-----+-----+
              |
              v
     Employee Management
            Portal
```

## Technology Stack

| Category | Technologies |
|---|---|
| Cloud Platform | AWS |
| Compute | Amazon EC2 |
| Operating System | Ubuntu |
| CI/CD | Jenkins |
| Version Control | Git, GitHub |
| Containerization | Docker |
| Container Registry | Amazon ECR |
| Container Orchestration | Kubernetes |
| Local Kubernetes Cluster | Minikube |
| Web Server | Nginx Alpine |
| Application | HTML |

## AWS Infrastructure

The project uses the following AWS resources:

- **EC2:** Hosts Jenkins, Docker, and Minikube.
- **IAM Role:** Provides AWS permissions to the EC2 instance.
- **Amazon ECR:** Stores Docker container images.
- **Region:** Asia Pacific (Hyderabad) – `ap-south-2`.

### Amazon ECR Repository

```text
Account ID: 651821641416

Repository: employee-portal

Region: ap-south-2
```

## CI/CD Pipeline Stages

The Jenkins pipeline consists of seven stages:

1. **Clone Repository:** Retrieves the application source code from GitHub.
2. **Build Application:** Verifies the required application and deployment files.
3. **Build Docker Image:** Creates a Docker image using the Nginx Alpine base image.
4. **Smoke Test:** Runs a temporary container and verifies the application response.
5. **Push to Amazon ECR:** Authenticates with AWS and uploads the Docker image.
6. **Deploy to Kubernetes:** Updates the ECR image reference and applies Kubernetes manifests.
7. **Verify Deployment:** Checks the rollout, application pods, deployment, and service.

## Kubernetes Deployment

The application is deployed using a Kubernetes Deployment and Service.

**Deployment Configuration:**

- Deployment name: `employee-portal`
- Replicas: 2
- Container port: 80
- Container image: Amazon ECR
- Image pull authentication: Kubernetes image pull secret

**Kubernetes Service:**

- Service name: `employee-portal-service`
- Service type: NodePort
- Service port: 80
- NodePort: 30080

## Project Repository Structure

```text
employee-management-portal-jenkins/
│
├── index.html
├── Dockerfile
├── Jenkinsfile
│
├── k8s/
│   ├── deployment.yaml
│   └── service.yaml
│
└── documentation/
    └── Phase 1.docx
```

## Project Documentation

The official project documentation is available in the **`documentation/`** folder of this repository.

It contains the detailed implementation guide, including:

- AWS EC2 infrastructure setup.
- IAM role configuration.
- Ubuntu environment preparation.
- Installation and configuration of DevOps tools.
- Jenkins installation and configuration.
- Docker containerization.
- Amazon ECR repository configuration.
- Kubernetes cluster setup using Minikube.
- Kubernetes Deployment and Service configuration.
- Jenkinsfile creation and pipeline configuration.
- GitHub webhook integration.
- Application deployment and verification.
- Configuration screenshots and implementation steps.

Refer to the official documentation for the complete step-by-step implementation procedure.

## Implementation Steps

### 1. Infrastructure Setup

- Launched an Ubuntu EC2 instance.
- Configured the EC2 security group.
- Attached an IAM role with Amazon ECR permissions.

### 2. Tool Installation

Installed and configured:

- Git
- Docker
- Java 21
- Jenkins
- AWS CLI v2
- kubectl
- Minikube

### 3. Application Containerization

Created an HTML-based Employee Management Portal and a Dockerfile using Nginx Alpine.

The application was packaged into a Docker image for consistent deployment.

### 4. Jenkins Pipeline Configuration

Created a declarative Jenkinsfile to automate application verification, Docker image creation, smoke testing, ECR image publishing, and Kubernetes deployment.

### 5. Kubernetes Deployment

Configured Kubernetes Deployment and Service manifests to run two application replicas.

The application is exposed through a NodePort service.

### 6. GitHub Webhook Integration

Configured a GitHub webhook to automatically trigger the Jenkins pipeline whenever code is pushed to the main branch.

This enables automated application updates without manually triggering Jenkins builds.

## Verification Results

The project was tested successfully.

| Verification | Result |
|---|---|
| GitHub webhook trigger | Successful |
| Jenkins pipeline execution | Successful |
| Docker image build | Successful |
| Application smoke test | Successful |
| Amazon ECR image push | Successful |
| Kubernetes node status | Ready |
| Application replicas | 2/2 Running |
| Kubernetes rollout | Successful |
| Application HTTP response | Successful |

The updated Version 2 application was verified through the Kubernetes Service using an HTTP request.

## How to Run the Project

### Clone the Repository

```bash
git clone https://github.com/RahulRemanan2001/employee-management-portal-jenkins.git

cd employee-management-portal-jenkins
```

### Build the Docker Image

```bash
docker build -t employee-portal .
```

### Run the Application Locally

```bash
docker run -d -p 8080:80 employee-portal
```

Open the following URL in your browser:

```text
http://localhost:8080
```

### Deploy to Kubernetes

After configuring the ECR image and registry authentication:

```bash
kubectl apply -f k8s/deployment.yaml

kubectl apply -f k8s/service.yaml
```

### Verify the Deployment

```bash
kubectl get pods

kubectl get deployment

kubectl get services
```

> The Jenkins pipeline automates the ECR authentication and Kubernetes deployment steps. The standalone Kubernetes commands require a valid image reference and registry authentication configuration.

## Key Learnings

- Configuring Jenkins CI/CD pipelines.
- Integrating GitHub webhooks with Jenkins.
- Building and managing Docker images.
- Pushing container images to Amazon ECR.
- Managing AWS permissions using IAM roles.
- Deploying containerized applications using Kubernetes.
- Managing Kubernetes Deployments, Pods, and Services.
- Automating application deployments through CI/CD.
- Integrating multiple DevOps tools into an automated deployment workflow.

## Future Improvements

- Configure HTTPS for secure application access.
- Implement improved secret handling in Jenkins.
- Add automated application health checks.
- Introduce monitoring and logging.
- Deploy the application on Amazon EKS.
- Improve application functionality with a backend and database.
- Integrate automated security and vulnerability scanning.

## Repository

**GitHub Repository:**  
https://github.com/RahulRemanan2001/employee-management-portal-jenkins

**Official Documentation:**  
Available in the `documentation/` folder of this repository.

---

**Project:** Employee Management Portal – Automated Application Build, Containerization and Kubernetes Deployment Using Jenkins CI/CD Pipeline.

**Author:** Rahul T Remanan
