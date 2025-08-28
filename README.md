# oddball-code-challenge-repo-1756382545847-undefined-

# Coding Challenge

## Problem Description
You are tasked with developing a simple CI/CD pipeline for a sample web application using GitHub Actions. The pipeline should automate the build, test, and deployment of the application to an AWS environment. The application should be containerized using Docker, and the infrastructure should be defined using Terraform.

## Requirements
1. **CI/CD Pipeline**: Implement a GitHub Actions workflow that:
   - Triggers on pushes to the main branch.
   - Builds a Docker image from the provided Dockerfile.
   - Runs unit tests using a testing framework of your choice.
   - Pushes the Docker image to AWS Elastic Container Registry (ECR).
   - Deploys the container to AWS Elastic Container Service (ECS).

2. **Infrastructure as Code**: Use Terraform to:
   - Create an ECR repository for storing the Docker images.
   - Create a task definition for ECS to run the Docker container.
   - Set up an ECS cluster and service to run the application.

3. **Documentation**: Provide clear documentation on how to set up and run your pipeline, including:
   - Prerequisites (AWS account, GitHub account, etc.).
   - Steps to configure GitHub Actions and Terraform.

## Technical Specifications
- **Programming Language**: Any (Node.js, Python, Java, etc. for the application).
- **Testing Framework**: Any (e.g., Jest, PyTest, JUnit, etc.).
- **Containerization**: Docker.
- **Infrastructure Tools**: Terraform.
- **AWS Services**: ECS, ECR.

## Evaluation Criteria
- **Pipeline Functionality**: Does the CI/CD pipeline work as expected? Does it automate the build, test, and deployment processes effectively?
- **Infrastructure Setup**: Is the Terraform code correctly setting up the required AWS resources?
- **Code Quality**: Is the code clean, well-organized, and follows best practices?
- **Documentation**: Is the documentation clear and comprehensive? Can someone unfamiliar with the project easily understand how to set it up?

## Submission Instructions
1. Fork the provided repository [here](https://github.com/your-repo-url) (this is a placeholder, create a sample repo for the candidate).
2. Complete the challenge by implementing the CI/CD pipeline and Terraform scripts in your forked repository.
3. Create a README.md file in your repository that includes:
   - Overview of your implementation.
   - Instructions for setting up the GitHub Actions workflow and Terraform configuration.
4. Once complete, submit a pull request to the original repository with your changes.
5. Include a brief description of your implementation in the pull request comments.

---

### Starter Code Files

**1. Dockerfile**
```dockerfile
# Use node as the base image
FROM node:14

# Set the working directory
WORKDIR /app

# Copy package.json and install dependencies
COPY package*.json ./
RUN npm install

# Copy application source
COPY . .

# Expose the application port
EXPOSE 3000

# Start the application
CMD ["node", "server.js"]
```

**2. Terraform Configuration (main.tf)**
```hcl
provider "aws" {
  region = "us-west-2"
}

# Create ECR repository
resource "aws_ecr_repository" "my_app" {
  name = "my-app-repo"
}

# Create ECS cluster
resource "aws_ecs_cluster" "my_cluster" {
  name = "my-ecs-cluster"
}

# Create task definition for ECS
resource "aws_ecs_task_definition" "my_task" {
  family                = "my-app"
  container_definitions = jsonencode([{
    name      = "my-app-container"
    image     = "${aws_ecr_repository.my_app.repository_url}:latest"
    memory    = 512
    cpu       = 256
    essential = true
    portMappings = [{
      containerPort = 3000
      hostPort      = 3000
      protocol      = "tcp"
    }]
  }])
}
```

**3. GitHub Actions Workflow (.github/workflows/ci-cd.yml)**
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

      - name: Build Docker image
        run: |
          docker build -t my-app .

      - name: Run tests
        run: |
          npm test

      - name: Log in to ECR
        run: |
          aws ecr get-login-password --region us-west-2 | docker login --username AWS --password-stdin YOUR_AWS_ACCOUNT_ID.dkr.ecr.us-west-2.amazonaws.com

      - name: Tag and push Docker image
        run: |
          docker tag my-app:latest YOUR_AWS_ACCOUNT_ID.dkr.ecr.us-west-2.amazonaws.com/my-app-repo:latest
          docker push YOUR_AWS_ACCOUNT_ID.dkr.ecr.us-west-2.amazonaws.com/my-app-repo:latest

      - name: Deploy to ECS
        run: |
          # Deploy command here
```

**Note**: Make sure to replace `YOUR_AWS_ACCOUNT_ID` with your actual AWS account ID.

---

### Bugs in Starter Files
1. **Dockerfile**: The application might not start properly due to missing environment variables or incorrect entry point.
2. **Terraform Configuration**: Missing the creation of the ECS service or the permissions for the task execution role.
3. **GitHub Actions Workflow**: The deployment step is incomplete and may fail without proper commands or configurations.

Good luck with the coding challenge!