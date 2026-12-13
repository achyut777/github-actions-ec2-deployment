# GitHub Actions + Self-Hosted Runner Deployment on AWS EC2 (Ubuntu)

## Project Overview

This project demonstrates how to implement a CI/CD pipeline using **GitHub Actions and a Self-Hosted Runner hosted on an AWS EC2 Ubuntu instance**.

Whenever a developer pushes or commits changes to the GitHub repository, GitHub Actions automatically triggers the workflow. The self-hosted runner executes the deployment commands directly on the EC2 instance and deploys the website using Nginx.

The entire practical was completed using the GitHub web interface and AWS EC2 terminal without requiring a local development environment.

## Architecture

```text
Developer
    |
    | Commit / Push Changes
    v
GitHub Repository
    |
    | Trigger Workflow
    v
GitHub Actions
    |
    | Execute Job
    v
Self-Hosted Runner
(AWS EC2 - Ubuntu)
    |
    | Deploy index.html
    v
Nginx Web Server
    |
    v
Live Website
(EC2 Public IP)
```

## Technologies Used

- AWS EC2
- Ubuntu Linux
- GitHub Actions
- GitHub Self-Hosted Runner
- Nginx
- YAML
- HTML
- Git

## AWS EC2 Configuration

| Configuration | Details |
|---|---|
| Cloud Provider | AWS |
| Service | Amazon EC2 |
| Operating System | Ubuntu Server 24.04 LTS |
| Instance Type | t2.micro / t3.micro |
| Web Server | Nginx |
| Runner Type | Self-Hosted Runner |
| Deployment Method | GitHub Actions CI/CD |

## Project Structure

```text
github-actions-ec2-deployment/
│
├── index.html
│
├── README.md
│
└── .github/
    └── workflows/
        └── deploy.yml
```

## Practical Implementation Steps

### 1. Launch AWS EC2 Instance

- Created an Ubuntu EC2 instance.
- Configured the security group.
- Allowed SSH (Port 22) for administration.
- Allowed HTTP (Port 80) for website access.
- Connected to EC2 using SSH.

### 2. Update Ubuntu and Install Dependencies

Updated system packages and installed the required dependencies.

```bash
sudo apt update
sudo apt upgrade -y

sudo apt install -y curl wget git unzip tar
```

### 3. Configure GitHub Self-Hosted Runner

Navigated to:

**GitHub Repository → Settings → Actions → Runners → New self-hosted runner**

Selected Linux x64 and executed the runner installation and configuration commands provided by GitHub on the EC2 instance.

Configured the runner name:

```text
aws-ubuntu-runner
```

Started the runner:

```bash
./run.sh
```

### 4. Configure Runner as a Linux Service

Installed and started the runner as a background service.

```bash
sudo ./svc.sh install
sudo ./svc.sh start
sudo ./svc.sh status
```

This allows the runner to operate in the background without keeping an SSH terminal session open.

### 5. Install and Configure Nginx

Installed Nginx on the EC2 instance.

```bash
sudo apt install nginx -y

sudo systemctl start nginx
sudo systemctl enable nginx
sudo systemctl status nginx
```

Configured website directory permissions:

```bash
sudo chown -R ubuntu:ubuntu /var/www/html
```

Verified Nginx locally:

```bash
curl http://localhost
```

### 6. Create Website

Created `index.html` directly in the GitHub repository.

The website contains a simple HTML page displaying a successful deployment message.

### 7. Create GitHub Actions Workflow

Created the following workflow file:

`.github/workflows/deploy.yml`

Workflow configuration:

```yaml
name: Deploy Website to AWS EC2

on:
  push:
    branches:
      - main

permissions:
  contents: read

jobs:
  deploy:
    name: Deploy to EC2
    runs-on: [self-hosted, linux, x64]

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Check Runner
        run: |
          echo "Running on self-hosted EC2 runner"
          hostname
          whoami

      - name: Deploy Website
        run: |
          sudo mkdir -p /var/www/html
          cp index.html /var/www/html/index.html

      - name: Restart Nginx
        run: |
          sudo systemctl restart nginx

      - name: Deployment Successful
        run: |
          echo "Website deployed successfully!"
```

### 8. Automatic Deployment

Whenever changes are committed to the `main` branch:

1. GitHub Actions detects the push event.
2. The deployment workflow starts automatically.
3. GitHub assigns the job to the EC2 self-hosted runner.
4. The runner checks out the repository.
5. The `index.html` file is copied to `/var/www/html`.
6. Nginx is restarted.
7. The updated website becomes available through the EC2 public IP.

### 9. Verify Deployment

Opened the following URL in a browser:

```text
http://YOUR_EC2_PUBLIC_IP
```

Verified that the website was successfully deployed.

Also modified the HTML content directly through GitHub and committed the changes to verify automatic redeployment.

## Key Learning Outcomes

- Understanding CI/CD pipeline architecture.
- Creating and configuring GitHub Self-Hosted Runners.
- Integrating GitHub Actions with AWS EC2.
- Managing Linux services using systemctl.
- Installing and configuring Nginx.
- Automating website deployment.
- Understanding GitHub Actions YAML workflows.
- Performing automatic deployments without manual SSH-based file transfers.

## Project Outcome

Successfully implemented an automated CI/CD deployment pipeline using GitHub Actions and a self-hosted runner on AWS EC2 Ubuntu.

Website updates are automatically deployed whenever changes are committed to the GitHub repository.

## Future Improvements

- Containerize the application using Docker.
- Deploy applications using Docker Compose.
- Add automated testing before deployment.
- Implement a production-ready deployment strategy.
- Integrate monitoring using Prometheus and Grafana.

## Author

**Achyut Hadavani**

GitHub: [achyut777](https://github.com/achyut777)

---

*Hands-on DevOps Project | AWS | Linux | GitHub Actions | CI/CD*
