## Kubernetes Deployment Pipeline

**Design and Implementation of a DevSecOps Pipeline with GitOps-Based Deployment on Kubernetes**

This project demonstrates the deployment of a full-stack application on a Kubernetes cluster using an automated DevSecOps pipeline and GitOps workflow.

The infrastructure is provisioned using Ansible across three Ubuntu virtual machines running in VirtualBox. GitHub Actions automates the application build, security checks, and image publishing, while Argo CD manages application deployment and synchronization with the GitOps repository.

## Architecture

![Kubernetes Deployment Pipeline Architecture](docs/Architecture.png)

## Project Structure

The project is organized into three separate repositories, each responsible for a specific part of the deployment process.

| Repository                                                            | Description                                                                        |
| --------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| [linklite-app](https://github.com/firas1438/linklite-app)             | Full-stack application, Dockerfiles, and GitHub Actions CI pipeline.               |
| [linklite-gitops](https://github.com/firas1438/linklite-gitops)       | Kubernetes manifests defining the desired application state, monitored by Argo CD. |
| [linklite-playbooks](https://github.com/firas1438/linklite-playbooks) | Ansible inventory, roles, and playbooks for provisioning the Kubernetes cluster.   |

## Infrastructure Provisioning

The Kubernetes environment consists of three Ubuntu Server 24.04 LTS virtual machines managed through VirtualBox:

- **Control plane:** `k8s-control`
- **Worker node:** `k8s-worker1`
- **Worker node:** `k8s-worker2`

Ansible playbooks, executed from WSL2, configure the virtual machines over SSH and install K3s to form the Kubernetes cluster.

## DevSecOps Pipeline

The CI pipeline is triggered when changes are pushed to the `main` branch of `linklite-app`.

GitHub Actions performs the following steps:

1. **Secret scanning:** Gitleaks checks the repository for exposed secrets.
2. **Image building:** Docker Buildx builds the frontend and backend container images.
3. **Vulnerability scanning:** Trivy scans the images and fails the pipeline when fixable HIGH or CRITICAL vulnerabilities are found.
4. **Image publishing:** The resulting images are published to Docker Hub.
5. **GitOps update:** The pipeline updates the image tags in the `linklite-gitops` repository using the commit SHA.

This keeps application changes, container images, and Kubernetes deployment manifests connected through the CI workflow.

## GitOps Deployment

Argo CD runs inside the Kubernetes cluster and monitors the `linklite-gitops` repository.

When GitHub Actions updates the Kubernetes manifests, Argo CD detects the changes and synchronizes the cluster with the desired state stored in Git. Kubernetes then pulls the updated images from Docker Hub and rolls out the new application version.

## Application Architecture

The deployed application consists of four main services:

| Component | Technology         | Role                          |
| --------- | ------------------ | ----------------------------- |
| Frontend  | React, Vite, Nginx | User interface and web server |
| Backend   | FastAPI, Uvicorn   | Application API               |
| Database  | PostgreSQL 15      | Persistent data storage       |
| Cache     | Redis 7            | In-memory data storage        |

Traefik acts as the Kubernetes Ingress controller and routes incoming application traffic. PostgreSQL and Redis remain internal to the cluster and are not exposed externally.

## Technology Stack

- **Infrastructure:** VirtualBox, Ubuntu Server 24.04, Ansible
- **Containerization:** Docker, Docker Buildx, Docker Hub
- **Orchestration:** K3s, Kubernetes, Traefik
- **CI/CD:** GitHub Actions
- **Security:** Gitleaks, Trivy
- **GitOps:** Argo CD
- **Application:** React, Vite, FastAPI, Uvicorn, Nginx
- **Data services:** PostgreSQL, Redis

## Documentation

For a detailed explanation of the project, implementation steps, configuration, and deployment process, see the [Full Report](docs/Report.pdf).
