# Project 3: GitHub Actions + Docker CI/CD Pipeline

## Project Overview

This project demonstrates an automated CI/CD pipeline
using GitHub Actions, Docker, Nginx, and GitHub Container
Registry (GHCR).

The pipeline builds a Docker image, tests the application,
and publishes the image to GHCR after successful testing.

## Technologies Used

- Git and GitHub
- GitHub Actions
- Docker
- Nginx
- GitHub Container Registry (GHCR)
- YAML
- Ubuntu Linux

## Project Architecture

1. Developer pushes code to GitHub.
2. GitHub Actions starts the workflow.
3. GitHub-hosted Ubuntu runner checks out the repository.
4. Docker builds the application image.
5. A test container starts on the runner.
6. curl verifies the HTTP response.
7. GitHub Actions authenticates to GHCR.
8. The tested Docker image is published to GHCR.

## Project Files

- Dockerfile: Builds the Nginx website image.
- index.html: Custom website.
- .github/workflows/docker-ci-cd.yml: CI/CD workflow.
- .gitignore: Excludes unnecessary local files.
- README.md: Project documentation.

## Workflow Triggers

The workflow runs when code is pushed to the main branch.

It can also be started manually using workflow_dispatch.

## CI/CD Pipeline Stages

### Stage 1: Checkout Repository

GitHub Actions downloads the repository code using:

actions/checkout@v4

### Stage 2: Build Docker Image

The workflow executes:

```bash
docker build -t cicd-web:test .
```

### Stage 3: Test Application

The workflow starts a container:

```bash
docker run -d --name cicd-test -p 8080:80 cicd-web:test
```

It checks the HTTP response:

```bash
curl --fail http://localhost:8080
```

After testing, the container is stopped and removed.

### Stage 4: Authenticate to GHCR

The workflow uses docker/login-action@v3.

Authentication uses GitHub's automatically provided
GITHUB_TOKEN with packages: write permission.

No personal access token is stored in the workflow.

### Stage 5: Publish Docker Image

The workflow tags the tested image using the
GitHub repository name and publishes it to GHCR.

Example image format:

ghcr.io/USERNAME/github-actions-docker-cicd:latest

Replace USERNAME with the actual GitHub account name.

## Security

The workflow uses:

- contents: read
- packages: write

The personal GitHub access token is not stored
inside the repository.

## How to Run

### 1. Push Code to GitHub

```bash
git add .
git commit -m "Update CI/CD application"
git push
```

### 2. Monitor GitHub Actions

1. Open the GitHub repository.
2. Select the Actions tab.
3. Open the Docker CI/CD Pipeline workflow.
4. Inspect the job and step results.

### 3. Verify the Published Image

After successful publishing, locate the container
package in GitHub Packages.

The image can be downloaded using:

```bash
docker pull ghcr.io/USERNAME/github-actions-docker-cicd:latest
```

Public images can be pulled without authentication.
Private images require appropriate access.

## Troubleshooting

If the workflow fails:

1. Open the failed workflow run.
2. Identify the failed job and step.
3. Examine the error logs.
4. Check YAML indentation and command syntax.
5. Verify repository permissions.
6. Correct the issue and rerun the workflow.

## Project Status

**Status: Completed and Tested**

The GitHub Actions CI/CD pipeline successfully:

- Built the Docker image automatically.
- Started and tested the Nginx container.
- Authenticated to GitHub Container Registry.
- Published the Docker image to GHCR.
- Downloaded the published image to Ubuntu WSL2.
- Ran the published image successfully.
- Verified the website using curl.

## Published Docker Image

ghcr.io/aniruddhasalvi/github-actions-docker-cicd:latest

## Troubleshooting Experience

The initial workflow failed during GHCR authentication
because the password input was misspelled.

The issue was resolved by correcting the YAML field
and pushing the updated workflow to GitHub.

The second workflow execution completed successfully.

## Key Learnings

- GitHub Actions workflow development
- YAML configuration
- Automated Docker image builds
- Container testing
- GitHub Actions authentication
- GitHub Container Registry
- CI/CD troubleshooting

## Author

Aniruddha Salvi