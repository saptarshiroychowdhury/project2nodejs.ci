📌 Project: Node.js App – CI Pipeline (Jenkins)
Overview

This repository contains the source code and Continuous Integration (CI) pipeline for a sample Node.js web application.
The CI pipeline is built using Jenkins, Docker, and GitHub Webhooks.

🚀 Technologies Used

Node.js

Docker

Jenkins (Pipeline as Code)

GitHub Webhook

Docker Hub (image storage)

📁 Repository Structure
├── app.js
├── package.json
├── Dockerfile
└── Jenkinsfile

🛠️ CI Flow (What Jenkins Does)

Pull latest code from GitHub

Install dependencies

Run tests (if present)

Build the Docker image

Tag & push the image to Docker Hub

Notify CD repository (ArgoCD watches it)

🔧 Build Commands
Build image:
docker build -t saptarshi500/nodejsapp:latest .

Push image:
docker push saptarshi500/nodejsapp:latest

🧪 Running the App Locally
npm install
node app.js

📦 Sample Jenkinsfile

Your pipeline handles:

Git checkout

Docker build

Docker push

🌟 Outcome

This CI repo ensures every code commit automatically builds and publishes a new Docker image that ArgoCD will deploy.
