# Simple DevOps API Demo

This project demonstrates a complete DevOps workflow using Node.js, Docker, and GitLab CI/CD. It features a lightweight Express API containerized with Docker and automated deployment through GitLab's pipeline system. Perfect for learning DevOps practices or as a starting template for larger projects.

## System Requirements

- Docker Desktop
- Node.js 18+
- GitLab Runner (for CI/CD)

## Project Components

- [index.js](index.js): Simple Express server
- [Dockerfile](Dockerfile): Node.js application containerization
- [docker-compose.yml](docker-compose.yml): GitLab server setup
- [gitlab-ci.yml](gitlab-ci.yml): CI/CD pipeline configuration
- [package.json](package.json): Node.js project configuration

## Quick Start

1. Start the application locally:
```bash
npm install
npm start
```

2. Start GitLab server:
```bash
`docker-compose up -d`
```

3. Access the application:

 - API: http://localhost:3000
 - GitLab: http://localhost

### Docker Instructions 

Build and run the application container 

```bash
docker build -t devops-api .
docker run -p 3000:3000 devops-api
```

### GitLab Setup

    1. Wait for GitLab to initialize (may take a few minutes)
    2. Set root password on first access
    3. Configure GitLab Runner with docker tag
    4. Add your project to GitLab

GitLab services are available at:

- Web UI: http://localhost

### Directory Structure
```
apiDocker/
├── config/        # GitLab configuration
├── logs/         # GitLab logs
├── data/         # GitLab data
├── index.js      # API endpoint
└── gitlab-ci.yml # CI/CD configuration

