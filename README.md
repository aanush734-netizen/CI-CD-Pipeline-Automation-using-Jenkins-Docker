# CI/CD Pipeline Automation using Jenkins and Docker

## Project Overview

This project demonstrates a basic Continuous Integration and Continuous Deployment (CI/CD) pipeline using Jenkins and Docker.

Jenkins automates the process of retrieving application source code from GitHub, building a Docker image, and running a Docker container.

The application is a simple Python program that displays status messages when executed inside a Docker container.

## Technologies Used

- **Jenkins** – CI/CD pipeline automation
- **GitHub** – Source code management
- **Docker** – Application containerization
- **Python 3.12** – Application runtime
- **Linux** – Environment for running the pipeline

## Project Architecture

```text
Developer
    |
    v
GitHub Repository
    |
    v
Jenkins Pipeline
    |
    v
Clone Source Code
    |
    v
Build Docker Image
    |
    v
Run Docker Container
    |
    v
Python Application
```

## Project Structure

```text
CI-CD-Pipeline-Automation-using-Jenkins-Docker/
│
├── Dockerfile
├── Jenkinsfile
├── app.py
└── README.md
```

## Implementation Steps

### 1. Source Code Management

- Created a GitHub repository to store the application source code.
- Added the Python application, Dockerfile, and Jenkinsfile.
- Used GitHub as the source code repository for Jenkins.

### 2. Dockerfile Creation

Created a Dockerfile using the official Python 3.12 slim image.

The Dockerfile:
- Uses Python 3.12 as the base image.
- Sets `/app` as the working directory.
- Copies `app.py` into the container.
- Defines the container's exposed port as 5000.
- Executes the Python application.

### 3. Jenkins Pipeline Configuration

Created a Jenkins declarative pipeline using a `Jenkinsfile`.

The pipeline contains the following stages:

**Stage 1 – Clone Code**
- Retrieves source code from the GitHub repository.

**Stage 2 – Build Docker Image**
- Builds a Docker image using the Dockerfile.
- Creates an image named `myapp`.

**Stage 3 – Run Container**
- Runs the Docker container using the generated image.

### 4. GitHub Webhook Integration

Configured GitHub webhook integration with Jenkins to trigger pipeline execution when repository changes are pushed.

*Note: The webhook is configured through the Jenkins and GitHub settings, not directly inside the current Jenkinsfile.*

## How to Run the Project

### Prerequisites

- Git
- Jenkins
- Docker
- Python 3.12 (for running the application outside Docker)

### Clone the Repository

```bash
git clone https://github.com/aanush734-netizen/CI-CD-Pipeline-Automation-using-Jenkins-Docker.git

cd CI-CD-Pipeline-Automation-using-Jenkins-Docker
```

### Build Docker Image

```bash
docker build -t myapp .
```

### Run Docker Container

```bash
docker run --name myapp-container myapp
```

The Python application prints its execution messages in the terminal.

### Configure Jenkins

1. Open the Jenkins dashboard.
2. Create a new Pipeline job.
3. Configure the GitHub repository as the source.
4. Select Pipeline script from SCM.
5. Choose Git as the SCM option.
6. Provide the repository URL and branch (`main`).
7. Set the script path to `Jenkinsfile`.
8. Configure the GitHub webhook trigger if required.
9. Save the job and execute the pipeline.

## Key Learnings

- Understanding Jenkins declarative pipelines.
- Integrating GitHub with Jenkins.
- Automating Docker image creation.
- Running Python applications inside Docker containers.
- Understanding the basic CI/CD workflow.
- Working with Dockerfiles and Jenkinsfiles.

## Author

**Anush A**

- GitHub: https://github.com/aanush734-netizen
- LinkedIn: https://linkedin.com/in/anush-a-4a7551257

---

This project was developed as part of my hands-on learning in DevOps and CI/CD automation.
