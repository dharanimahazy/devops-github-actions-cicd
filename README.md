# Automated Deployment Using GitHub Actions — CI/CD Pipeline

## Overview
A production-grade Continuous Integration and Continuous Deployment (CI/CD) pipeline built with GitHub Actions for a containerized Python Flask web service. Demonstrates automated testing via Pytest, dynamic Docker container builds, and zero-trust repository secret injection.

---

## Architecture & Workflow Stages
- **Trigger Strategy:** Automated on every push and pull_request targeting the main branch.
- **Continuous Integration Runner:** Executed on an isolated cloud runner (ubuntu-latest).
- **Automated Testing Suite:** Executes unit and API endpoint verification using Pytest before proceeding to containerization.
- **Docker Build Validation:** Automatically constructs and tags a Docker image with the triggering Git commit SHA to guarantee immutable artifacts.
- **Encrypted Secret Ingestion:** Dynamically consumes runtime deployment tokens via GitHub Repository Secrets (DEPLOY_AUTH_KEY), safeguarding credentials outside code storage.

---

## Local Verification Commands

### 1. Run Automated Test Suite
pytest app/test_app.py -v

### 2. Manual Docker Container Build
docker build -t devops-cicd-webapp:local .

---

## Verification Proofs

### 1. GitHub Actions Workflow Run (Success)
![GitHub Actions Pipeline Success](https://raw.githubusercontent.com/dharanimahazy/devops-github-actions-cicd/main/screenshots/github-actions-pipeline-success.png)

### 2. CI/CD Execution Logs & Pytest / Docker Steps
![CI/CD Workflow Execution Logs](https://raw.githubusercontent.com/dharanimahazy/devops-github-actions-cicd/main/screenshots/cicd-workflow-execution-logs.png)