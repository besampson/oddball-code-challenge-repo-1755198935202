# oddball-code-challenge-repo-1755198935202

# Coding Challenge

## Problem Description
As a DevOps Engineer at Oddball, you will be tasked with automating the deployment of a simple web application using a CI/CD pipeline. The application consists of a frontend written in React and a backend built with Node.js. You will be responsible for creating a CI/CD pipeline using GitHub Actions, deploying the application to AWS using Terraform, and ensuring the application is containerized using Docker.

Your challenge is to set up an automated deployment pipeline that runs tests, builds the application, and deploys it to AWS. You will also need to create the necessary infrastructure for the application using Terraform.

## Requirements
1. **CI/CD Pipeline**: 
   - Create a GitHub Actions workflow that triggers on pushes to the main branch.
   - The pipeline should run unit tests, build the Docker image, and deploy the application to AWS.

2. **Infrastructure as Code**:
   - Use Terraform to define and create the necessary AWS infrastructure, including:
     - An S3 bucket for static assets.
     - An ECS Cluster for running the Docker containers.
     - An RDS instance for the application's database.

3. **Containerization**:
   - Create a Dockerfile for both the frontend and backend applications.
   - Ensure that the applications can be built and run without errors.

4. **Documentation**:
   - Document the steps taken to set up the CI/CD pipeline and infrastructure.

## Technical Specifications
- **Languages**: JavaScript (Node.js), React, HCL (for Terraform)
- **Tools**: GitHub Actions, Docker, Terraform
- **AWS Services**: ECS, S3, RDS
- **Version Control**: Git

## Evaluation Criteria
- Successful execution of the CI/CD pipeline with no errors.
- Correct setup of AWS infrastructure using Terraform.
- Well-structured and documented code and infrastructure.
- Adherence to best practices in CI/CD, Docker, and Terraform.
- Ability to troubleshoot and resolve any issues that arise during the setup.

## Submission Instructions
1. Fork this repository and create a new branch for your solution.
2. Implement the required functionality and ensure that it works as expected.
3. Document your setup process in a README.md file within your repository.
4. Push your changes and create a pull request to the main branch of this repository.
5. Include any additional notes or explanations in your pull request that may help with the evaluation.

---

## Starter Code Files

### 1. `Dockerfile.backend`
```Dockerfile
# Dockerfile for the backend application
FROM node:14

WORKDIR /app

COPY ./backend/package*.json ./

RUN npm install

COPY ./backend .

EXPOSE 5000

CMD ["node", "server.js"]
```

### 2. `Dockerfile.frontend`
```Dockerfile
# Dockerfile for the frontend application
FROM node:14

WORKDIR /app

COPY ./frontend/package*.json ./

RUN npm install

COPY ./frontend .

RUN npm run build

EXPOSE 3000

CMD ["npm", "start"]
```

### 3. `main.tf`
```hcl
# Terraform configuration for AWS infrastructure
provider "aws" {
  region = "us-east-1"
}

resource "aws_s3_bucket" "static_assets" {
  bucket = "my-static-assets-bucket"
  acl    = "public-read"
}

resource "aws_ecs_cluster" "app_cluster" {
  name = "my-app-cluster"
}

resource "aws_rds_instance" "app_db" {
  allocated_storage    = 20
  engine             = "postgres"
  engine_version     = "12.3"
  instance_class     = "db.t2.micro"
  name               = "myappdb"
  username           = "dbuser"
  password           = "mypassword"
  skip_final_snapshot = true
}
```

### 4. `.github/workflows/deploy.yml`
```yaml
name: CI/CD Pipeline

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v2

      - name: Set up Node.js
        uses: actions/setup-node@v2
        with:
          node-version: '14'

      - name: Install dependencies
        run: |
          cd backend
          npm install
          cd ../frontend
          npm install

      - name: Run tests
        run: |
          cd backend
          npm test
          cd ../frontend
          npm test

      - name: Build Docker images
        run: |
          docker build -t my-backend ./backend
          docker build -t my-frontend ./frontend

      - name: Deploy to AWS
        run: |
          # Add your deployment commands here
          echo "Deploying to AWS"
```

### Notes
- The provided code files may contain some bugs or misconfigurations. It is your task to identify and fix them as part of the challenge.
- Make sure to test your implementation thoroughly before submission.