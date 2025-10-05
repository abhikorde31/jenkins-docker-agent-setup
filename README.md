# Jenkins Docker Agent Setup

This project demonstrates how to configure **Docker as an agent in Jenkins**.

## Overview
- Jenkins master manages build pipelines.
- Docker is used to spin up lightweight, disposable agents.
- Each build runs inside a container.

## Steps

1. Install Docker on your Jenkins server.
2. Install the **Docker plugin** in Jenkins.
3. Configure Jenkins to use Docker as a cloud agent provider.
4. Use the provided Dockerfile to build a Jenkins agent image.

## Usage

### Build the Docker Agent Image
```bash
docker build -t jenkins-agent:latest .
```

### Run a Container
```bash
docker run -d jenkins-agent:latest
```

### Jenkins Pipeline Example
Add a `Jenkinsfile` in your repo:
```groovy
pipeline {
    agent {
        docker {
            image 'jenkins-agent:latest'
        }
    }
    stages {
        stage('Build') {
            steps {
                sh 'echo Building inside Docker agent...'
            }
        }
    }
}
```

---
**Author:** Abhishek Korde  
