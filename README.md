# Elevate Labs DevOps Internship - Task 2: Jenkins CI/CD Pipeline

Automated CI/CD pipeline built with **Jenkins**, **Docker**, and **AWS EC2 (Ubuntu)** that builds, tests, and deploys a containerized Node.js application whenever changes are pushed to `main`.

## Project Structure
- `index.js` — Express web application serving on port `3000`
- `test.js` & `package.json` — Unit test script (`npm test`) and dependencies
- `Dockerfile` — Container definition using `node:20-alpine`
- `Jenkinsfile` — Declarative Jenkins pipeline (`Build → Test → Deploy`)
- `.gitignore` — Excludes `node_modules/`, environment files, logs, and swap files
- `screenshots/` — Verification screenshots of the Jenkins pipeline and live EC2 deployment

## Pipeline Stages
1. **Build:** Builds and tags the Docker image (`task2-jenkins-app:${BUILD_NUMBER}` and `latest`).
2. **Test:** Runs `npm test` inside an ephemeral container built from the new image.
3. **Deploy:** Replaces any existing container and launches `task2-jenkins-container` mapped to port `3000`.
4. **Trigger:** Configured with GitHub SCM polling (`Poll SCM`) to trigger builds automatically on new commits.
