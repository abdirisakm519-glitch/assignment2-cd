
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

The Dockerfile uses the lightweight Nginx Alpine image and copies `index.html` into the Nginx web directory.

The Dockerfile contains:

    FROM nginx:alpine
    COPY index.html /usr/share/nginx/html/index.html

## Step 3 – Build and Run the Docker Image Locally

I built my Docker image using:

    docker build -t assignment2-cd .

Then I created and started the Docker container using:

    docker run -d --name assignment2-cd -p 7070:80 assignment2-cd

I accessed my webpage locally at:

http://localhost:7070

This allowed me to test the HTML application running inside the Docker container.

### Local HTML Application Screenshot

The following screenshot shows my HTML application running locally.

![HTML Application Running Locally](screenshots/html-sceenshot.png)

## Step 4 – Create the GitHub Actions CD Workflow

I created a GitHub Actions workflow in `.github/workflows/cd.yml`.

The workflow automatically runs whenever I push changes to my GitHub repository.

The workflow performs the following steps:

1. Checks out the repository code.
2. Builds the Docker image.
3. Tags the Docker image for Docker Hub.
4. Logs in to Docker Hub using GitHub Secrets.
5. Pushes the Docker image to Docker Hub.

This automates the image publishing process without manually uploading the Docker image.

### GitHub Actions Screenshot

The following screenshot shows my GitHub Actions CD workflow.

![GitHub Actions CD Workflow](screenshots/github-action.png)

## Step 5 – Configure Docker Hub Authentication

To allow GitHub Actions to publish Docker images, I configured two GitHub repository secrets.

| GitHub Secret | Purpose |
|---|---|
| `DOCKERHUB_USERNAME` | Stores my Docker Hub username |
| `DOCKERHUB_TOKEN` | Stores my Docker Hub Personal Access Token |

I generated a Docker Hub Personal Access Token with Read & Write permissions.

The credentials are stored securely in GitHub Secrets instead of being written directly in the workflow file.

## Step 6 – Push the Project to GitHub

I initialized Git and connected my local project to my GitHub repository.

I used these Git commands:

    git init
    git remote add origin https://github.com/abdirisakm519-glitch/assignment2-cd.git
    git add .
    git commit -m "first push"
    git push -u origin main

When the project is pushed to GitHub, GitHub Actions automatically starts the CD workflow.

## Step 7 – Publish the Docker Image to Docker Hub

My CD workflow is configured to build, tag, and publish the Docker image to Docker Hub.

Docker image:

    abdimcr96/assignment2-cd:v1

Docker Hub repository:

https://hub.docker.com/r/abdimcr96/assignment2-cd

The published image can be downloaded and used in another environment.

### Docker Hub Screenshot

The following screenshot shows my Docker Hub repository.

![Docker Image on Docker Hub](screenshots/Dockerhub.png)

## How Continuous Delivery Works in This Project

Whenever I push changes to GitHub:

1. GitHub Actions starts the automated CD workflow.
2. Docker builds the application image.
3. The image receives its Docker Hub tag.
4. GitHub Actions authenticates with Docker Hub.
5. The image is pushed to Docker Hub.

This reduces the need to manually build and upload Docker images.

The pipeline publishes an image ready for deployment. It does not automatically start a container on a remote server.

## Challenges and Troubleshooting

During this assignment, I encountered several problems and learned how to resolve them.

### Docker Container Name Conflict

I encountered an error because a container with the same name already existed.

I checked existing containers using:

    docker ps -a

I removed the previous container using:

    docker rm -f assignment2-cd

### Docker Port Conflict

Port 9090 was already being used by my previous assignment.

I used port 7070 instead:

    docker run -d --name assignment2-cd -p 7070:80 assignment2-cd

### Git Commit Error

My first commit failed because I had not staged my files.

I resolved this using:

    git add .
    git commit -m "Add Assignment 2 CD workflow"

### Docker Hub Login Error

My GitHub Actions workflow initially failed during Docker Hub authentication.

I investigated the GitHub repository secrets and corrected the username and access token configuration.

### GitHub Actions Workflow Order

I learned that Docker Hub authentication must happen before pushing an image.

The correct order is:

**Docker build → Docker tag → Docker login → Docker push**

## What I Learned

Through this assignment, I learned how to:

- Create and run Docker containers.
- Understand the difference between Docker images and containers.
- Build and tag Docker images.
- Configure automated GitHub Actions workflows.
- Use GitHub Secrets to protect Docker Hub credentials.
- Publish Docker images automatically.
- Troubleshoot Docker, Git, and GitHub Actions errors.

## Conclusion

In this assignment, I created a basic HTML application and packaged it using Docker and Nginx.

I configured a Continuous Delivery pipeline using GitHub Actions to automatically build, tag, and publish Docker images to Docker Hub when changes are pushed to GitHub.

This project helped me understand how Continuous Delivery automates software delivery and reduces manual work.

## Project Links

**GitHub Repository:**

https://github.com/abdirisakm519-glitch/assignment2-cd

**Docker Hub Repository:**

https://hub.docker.com/r/abdimcr96/assignment2-cd
