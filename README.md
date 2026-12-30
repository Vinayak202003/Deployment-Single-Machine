# Single-Machine CI/CD Deployment on Amazon EKS

A Maven web application deployed to Amazon EKS using Jenkins, Docker, Docker Hub, and Kubernetes.

## Repository structure

```text
.
├── Dockerfile
├── Jenkinsfile
├── k8s-deploy.yml
├── pom.xml
├── .gitignore
└── src/
    └── main/
        └── webapp/
            ├── index.jsp
            ├── demo.jsp
            └── WEB-INF/
                └── web.xml
```

The project configuration and CI/CD files are at the repository root. Only the application source is inside `src/`.

## Pipeline stages

1. Clone this repository.
2. Build the WAR with Maven.
3. Build the Docker image `vhvinayak/project3:latest`.
4. Push the image to Docker Hub using Jenkins credential ID `dockerhub`.
5. Apply the Kubernetes manifests and restart the Deployment so the new `latest` image is pulled.

## Prerequisites

- Jenkins with a Maven tool configured as `maven`.
- Docker installed and available to the Jenkins user.
- Jenkins Secret Text credential with ID `dockerhub`, containing the Docker Hub access token.
- `kubectl` configured for the target EKS cluster and available to Jenkins.
- EKS worker nodes able to pull `vhvinayak/project3:latest` from Docker Hub.

## Run

Create a Jenkins Pipeline job pointing to this repository and its `Jenkinsfile`. Ensure the Jenkins host has the required AWS/EKS permissions and kubeconfig. The Kubernetes Service is type `LoadBalancer`; retrieve its external address with:

```bash
kubectl get service mavenwebappsvc
```

## Notes

The Dockerfile packages the Maven WAR into Tomcat and serves it as the root application. The Kubernetes manifest exposes port 80 through an AWS load balancer and forwards traffic to Tomcat on port 8080.
