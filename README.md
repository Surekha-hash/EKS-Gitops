# CI/CD and GitOps Deployment of a Java Web Application on Kubernetes

A practice project: a Java (Spring) web application with MySQL, containerized with Docker, built with Jenkins and deployed to Kubernetes with Argo CD.

## Flow

- **Build:** Jenkins checks out the code, builds it with Maven, builds the Docker images and runs them with Docker Compose.
- **Deploy:** Argo CD deploys the application to Kubernetes.

## What is included

- Multi-stage Dockerfile running Tomcat as a non-root user
- Deployment with rolling updates and health probes
- MySQL StatefulSet with persistent storage
- Services, Secret template, HPA, PodDisruptionBudget, ResourceQuota and NetworkPolicies

## Repository layout

- `src/`, `pom.xml`: application code
- `Dockerfile`, `Docker-db/`, `compose.yml`: container builds
- `Jenkinsfile`: pipeline
- `k8s/`: Kubernetes manifests

## Screenshots
![](1a.PNG)
![](2a.PNG)
![](3a.PNG)

### Jenkins pipeline
![Jenkins pipeline](screenshots/jenkins-pipeline.png)

### Argo CD application
![Argo CD resources](screenshots/argocd-1.png)
![Argo CD MySQL and HPA](screenshots/argocd-2.png)

## Planned improvements

The Sonar scan, quality gate, artifact upload, Trivy scan and Docker Hub push stages are placeholders and are not implemented yet.
