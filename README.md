DevOps Assignment:

Project Overview:

This project demonstrates containerization of a full-stack application using Docker and Docker Compose. 
Terraform configuration files are included for AWS infrastructure provisioning. 
Due to billing constraints, AWS resources were not deployed, but the Terraform code structure is complete and ready for execution.

Deployment Status:
Application succesfully containerized using Docker
Frontend and backend running locally via Docker 
Terraform configuration prepared for AWS  infrastructure

The application consists of:
- Frontend: Next.js
- Backend: FastAPI
- Infrastructure as Code: Terraform (AWS EC2 configuratin template)

Architecture:

Frontend (Port 3000)
        ↓
Backend (Port 8000)
        ↓
Docker Containers
        ↓
Terraform (Infrastructure Provisioning)

Docker Setup:
Backend Dockerfile:
- Uses Python 3.11
- Installs FastAPI & dependencies
- Runs on port 8000

Frontend Dockerfile:
- Uses Node 20
- Builds Next.js production build
- Runs on port 3000

Running the Application:
Build Images:
docker build -t backend-app ./backend
docker build -t frontend-app ./frontend

Run Containers:
docker run -d -p 8000:8000 --name backend-container backend-app

docker run -d -p 3000:3000 --name frontend-container \
-e BACKEND_URL=http://host.docker.internal:8000 \
frontend-app

Visit:
http://localhost:3000

Docker Compose:
docker compose up --build

Terraform Infrastructure:
Terraform configuration is provided for AWS EC2 provisioning
Due to billing constraints,infrastructure was not applied
Commands to deploy(if AWS credentials was configured):
terraform init
terraform plan
terraform apply

Security Considerations:
Security group restricts access to required ports only.
Infrastructure defined using Infrastructure-as-Code for reproducibility.
Instance tagged for environment identification.

Tech Stack:
Docker
Docker Compose
FastAPI
Next.js
Terraform

Future Improvements:
CI/CD pipeline integration
Deployment to AWS ECS
Load balancer setup
HTTPS configuration
Environment-based variable management
