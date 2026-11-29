# Assignment 2 – Continuous Delivery (CD) with GitHub Actions and Docker Hub

## Project Overview

This project demonstrates a simple Continuous Delivery (CD) pipeline using GitHub Actions, Docker, and Docker Hub.

I created a basic HTML webpage and containerized it using Docker and Nginx.

The purpose of this assignment is to automate building, tagging, and publishing a Docker image to Docker Hub whenever changes are pushed to GitHub.

## Project Objectives

- Create a simple HTML webpage.
- Build a Docker image using Nginx.
- Run and test the application locally.
- Create an automated CD workflow using GitHub Actions.
- Tag the Docker image for Docker Hub.
- Authenticate securely using GitHub Secrets.
- Automatically push the Docker image to Docker Hub.
- Document the project with screenshots.

## Technologies Used

- HTML5
- Docker
- Nginx
- Git and GitHub
- GitHub Actions
- Docker Hub
- Visual Studio Code

## Project Structure

    assignment2-cd/
    ├── .github/
    │   └── workflows/
    │       └── cd.yml
    ├── screenshots/
    │   ├── html-sceenshot.png
    │   ├── github-action.png
    │   └── Dockerhub.png
    ├── Dockerfile
    ├── index.html
    └── README.md

## Step 1 – Create the HTML Application

I created a simple HTML webpage in a file named `index.html`.

The webpage displays the message:

**Hello, this is a test for CD GitHub Actions!**

The application is served through an Nginx Docker container.

## Step 2 – Create the Dockerfile

I created a `Dockerfile` to package my HTML application into a Docker image.

The Dockerfile uses the lightweight Nginx Alpine image and copies my HTML file into the Nginx web directory.

## Step 3 – Build and Run the Docker Image Locally

First, I built my Docker image using:

    docker build -t assignment2-cd .

Then I created and started a Docker container using:

    docker run -d --name assignment2-cd -p 7070:80 assignment2-cd

I accessed my webpage in a browser at:

http://localhost:7070

This confirmed that my HTML application could run inside a Docker container.

### Local HTML Application Screenshot

![HTML Application](screenshots/html-sceenshot.png)

## Step 4 – Create the GitHub Actions CD Workflow

I created a GitHub Actions workflow in `.github/workflows/cd.yml` to automate publishing my Docker image to Docker Hub.

The workflow runs automatically whenever changes are pushed to my GitHub repository.

The workflow performs the following steps:

1. Checks out the repository code.
2. Builds the Docker image.
3. Tags the image for Docker Hub.
4. Logs in to Docker Hub using GitHub Secrets.
5. Pushes the Docker image to Docker Hub.

This automates the Docker image publishing process without requiring me to manually upload the image.

### GitHub Actions Screenshot

![GitHub Actions Workflow](screenshots/github-action.png)

## Step 5 – Configure Docker Hub Authentication

To allow GitHub Actions to publish images to Docker Hub, I configured two repository secrets.

| GitHub Secret | Purpose |
|---|---|
| `DOCKERHUB_USERNAME` | Stores my Docker Hub username |
| `DOCKERHUB_TOKEN` | Stores my Docker Hub Personal Access Token |

I created a Docker Hub Personal Access Token with Read & Write permissions.

The token is stored securely in GitHub Secrets instead of being written directly into the workflow file.

## Step 6 – Push the Project to GitHub

I initialized Git, connected my local project to my GitHub repository, and uploaded the project files.

The Git commands I used were:

    git init
    git remote add origin https://github.com/abdirisakm519-glitch/assignment2-cd.git
    git add .
    git commit -m "first push"
    git push -u origin main

Pushing the code triggers the GitHub Actions workflow automatically.

## Step 7 – Publish the Docker Image to Docker Hub

The GitHub Actions workflow is configured to build and publish the Docker image using the following name and tag:

    abdimcr96/assignment2-cd:v1

The image is published to Docker Hub, where it can be downloaded and used in another environment.

Docker Hub repository:

https://hub.docker.com/r/abdimcr96/assignment2-cd

### Docker Hub Screenshot

![Docker Hub Image](screenshots/Dockerhub.png)

## How Continuous Delivery Works in This Project

Whenever I push changes to GitHub:

1. GitHub Actions starts the CD workflow.
2. The Docker image is built automatically.
3. The image is tagged for Docker Hub.
4. GitHub Actions authenticates with Docker Hub.
5. The image is uploaded automatically.

This reduces the need to manually build and push Docker images from my computer.

The pipeline publishes an image that is ready for deployment. It does not automatically start a running container on a remote server.

## Challenges and Troubleshooting

During this assignment, I encountered several problems and learned how to resolve them.

### Docker Container Name Conflict

I encountered an error because a container with the same name already existed.

I checked existing containers using:

    docker ps -a

I removed the old container using:

    docker rm -f assignment2-cd

### Docker Port Conflict

Port 9090 was already being used by my previous assignment.

I selected port 7070 instead:

    docker run -d --name assignment2-cd -p 7070:80 assignment2-cd

### Git Commit Error

My first Git commit failed because I had not staged the files.

I resolved this using:

    git add .
    git commit -m "Add Assignment 2 CD workflow"

### Docker Hub Login Error

The GitHub Actions workflow initially failed during Docker Hub authentication.

I investigated the GitHub repository secrets and corrected the Docker Hub username and access token configuration.

### GitHub Actions Workflow Order

I learned that Docker Hub authentication must happen before pushing an image.

The correct order is:

**Docker build → Docker tag → Docker login → Docker push**

## What I Learned

Through this assignment, I learned how to:

- Create and run Docker containers.
- Understand the difference between Docker images and containers.
- Build and tag Docker images.
- Configure GitHub Actions workflows.
- Store Docker Hub credentials securely using GitHub Secrets.
- Automate Docker image publishing.
- Troubleshoot Docker and GitHub Actions errors.

## Conclusion

In this assignment, I created a basic HTML application, packaged it using Docker and Nginx, and configured an automated Continuous Delivery pipeline with GitHub Actions.

The workflow is designed to build, tag, and publish a Docker image to Docker Hub whenever changes are pushed to GitHub.

This project helped me understand how Continuous Delivery automates software delivery and reduces manual work.

## Project Links

**GitHub Repository:**

https://github.com/abdirisakm519-glitch/assignment2-cd

**Docker Hub Repository:**

https://hub.docker.com/r/abdimcr96/assignment2-cd