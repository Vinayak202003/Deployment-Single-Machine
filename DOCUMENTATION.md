# Project Documentation
## CI/CD Automation of a Maven Web Application Using Jenkins, Docker and Amazon EKS

## 1. Project Overview

This project demonstrates an end-to-end CI/CD workflow for building, containerizing, and deploying a Java web application. Jenkins runs the pipeline from a single EC2 administration/automation machine. Maven builds the application into a WAR package, Docker creates a Tomcat-based container image, Docker Hub stores the image, and Amazon Elastic Kubernetes Service (EKS) runs the application as Kubernetes Pods.

The project also includes a simple, responsive application homepage branded as **NOVA**.

### Project goals

- Set up one EC2 instance as the central DevOps administration and CI/CD host.
- Install and configure the tools required for building and deployment.
- Build the Maven web application automatically through Jenkins.
- Package the application as a WAR file.
- Build and publish a Docker image to Docker Hub.
- Deploy the image to an Amazon EKS cluster using Kubernetes manifests.
- Expose the application through a Kubernetes LoadBalancer Service.
- Verify the deployment and application availability.

> **Architecture clarification:** “Single Machine” refers to consolidating the DevOps tools and CI/CD administration on one EC2 instance. The EKS control plane is managed by AWS, and the Kubernetes worker nodes are separate EC2 instances. The application is not deployed as a container on the Jenkins host.

---

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| AWS EC2 | Hosts the Jenkins server and DevOps tools |
| Amazon EKS | Managed Kubernetes service for running the application |
| Jenkins | Automates the CI/CD pipeline |
| Git and GitHub | Source control and project repository |
| Java | Runtime and build environment |
| Apache Maven | Compiles and packages the web application |
| Docker | Builds the application container image |
| Docker Hub | Stores and distributes the container image |
| Kubernetes | Manages application Pods, Deployment and Service |
| Apache Tomcat 9 | Runs the deployed WAR application |
| kubectl | Communicates with the Kubernetes cluster |
| AWS CLI | Configures access to AWS services |
| eksctl | Used for EKS cluster administration |

---

## 3. Architecture

### 3.1 High-level architecture

```text
                 Developer / GitHub
                         |
                         | Push source code
                         v
              GitHub Repository
                         |
                         | Jenkins checks out code
                         v
        +----------------------------------+
        |          AWS EC2 Instance        |
        |                                  |
        |  Jenkins                         |
        |  Java                            |
        |  Maven                           |
        |  Git                             |
        |  Docker                          |
        |  AWS CLI                         |
        |  eksctl                          |
        |  kubectl                         |
        +----------------------------------+
                         |
                         | CI/CD pipeline
                         |
              +----------+----------+
              |                     |
              v                     v
        Maven package          Docker build
              |                     |
              v                     v
        WAR artifact          Docker image
                                    |
                                    v
                              Docker Hub
                                    |
                                    | Pull image
                                    v
                  +--------------------------------+
                  |       Amazon EKS Cluster       |
                  |                                |
                  |  AWS-managed control plane     |
                  |              |                 |
                  |       Worker nodes             |
                  |              |                 |
                  |       Kubernetes Deployment   |
                  |          (2 replicas)          |
                  |              |                 |
                  |          Application Pods     |
                  |       Apache Tomcat :8080      |
                  +--------------+-----------------+
                                 |
                                 v
                      Kubernetes LoadBalancer
                                 |
                                 v
                         Web browser :80
```

### 3.2 Component responsibilities

**EC2 CI/CD host**
- Runs Jenkins and the command-line tools needed by the pipeline.
- Checks out source code from GitHub.
- Executes Maven and Docker commands.
- Uses AWS and Kubernetes tooling to communicate with EKS.

**Amazon EKS**
- Provides the managed Kubernetes control plane.
- Schedules application Pods onto the worker nodes.
- Maintains the desired number of application replicas.

**Docker Hub**
- Stores the published image: `vhvinayak/project3:latest`.
- Makes the image available for the EKS worker nodes to pull.

**Kubernetes**
- Deployment manages two application replicas.
- Service exposes the application through a LoadBalancer.
- The Service forwards external traffic on port 80 to container port 8080.

---

## 4. GitHub Repository Structure

The project repository keeps the deployment and build files directly in its root. Only the application source code is placed inside the standard Maven source directory structure.

```text
Deployment-Single-Machine/
│
├── .gitignore
├── Dockerfile
├── Jenkinsfile
├── k8s-deploy.yml
├── pom.xml
├── README.md
├── DOCUMENTATION.md
│
└── src/
    └── main/
        └── webapp/
            ├── index.jsp
            ├── demo.jsp
            └── WEB-INF/
                └── web.xml
```

### File descriptions

| File | Description |
|---|---|
| `.gitignore` | Excludes generated build output and local development files |
| `pom.xml` | Defines Maven project details, packaging and build plugins |
| `Dockerfile` | Defines the Tomcat container image and copies the WAR file |
| `Jenkinsfile` | Defines the automated CI/CD pipeline |
| `k8s-deploy.yml` | Defines the Kubernetes Deployment and LoadBalancer Service |
| `index.jsp` | Main NOVA homepage |
| `demo.jsp` | Additional JSP demonstration page |
| `WEB-INF/web.xml` | Web application deployment descriptor |
| `DOCUMENTATION.md` | Detailed project implementation and operational documentation |

---

## 5. Application Development

The application is a Java web application built using Maven and packaged as a WAR file.

### Homepage

The main page is `src/main/webapp/index.jsp`. It presents a simple professional interface branded **NOVA**, with:
- A dark background and blue accent styling.
- A header with the NOVA brand.
- A centered hero section.
- The headline “Ideas into Reality. Technology into Tomorrow.”
- A responsive layout for smaller screens.
- A footer.

The application is deployed as the root web application in Tomcat, so the homepage is available at the service's root URL.

### Maven configuration

The `pom.xml` defines:
- Group ID: `org.scopeindia`
- Artifact ID: `01-maven-web-app`
- Version: `3.0-RELEASE`
- Packaging: `war`
- Final WAR name: `maven-web-app.war`
- Maven WAR Plugin: `3.3.1`

The build output is:

```text
target/maven-web-app.war
```

The final WAR name is important because the Dockerfile copies this exact file into the Tomcat image.

---

## 6. AWS Infrastructure Setup

### 6.1 EC2 CI/CD machine

An Ubuntu EC2 instance was used as the central automation and administration host. The required tools were installed/configured on this machine:

- Jenkins
- Java
- Maven
- Git
- Docker
- AWS CLI
- eksctl
- kubectl

Jenkins provides the web interface and executes the pipeline. The same host also has the AWS and Kubernetes command-line tools required to administer the EKS deployment.

The Jenkins web interface was accessed through the EC2 instance's public endpoint on port 8080. In a production environment, access should be restricted to trusted IP addresses and protected with HTTPS.

### 6.2 Amazon EKS cluster

An EKS cluster was created in the AWS region:

```text
ap-south-1
```

The cluster provides the Kubernetes environment where the application runs. Its control plane is managed by AWS. Separate EC2 worker nodes provide the compute capacity for Kubernetes workloads.

The Jenkins host was configured with Kubernetes access using an AWS CLI kubeconfig update command:

```bash
aws eks update-kubeconfig --region ap-south-1 --name <EKS_CLUSTER_NAME>
```

Replace `<EKS_CLUSTER_NAME>` with the actual cluster name.

### 6.3 Cluster access verification

The following commands are useful for checking cluster connectivity and status:

```bash
kubectl cluster-info
kubectl get nodes
kubectl get namespaces
kubectl get pods -A
```

The Jenkins operating-system user must also be able to access the configured Kubernetes context. For example:

```bash
sudo -u jenkins kubectl get nodes
```

This is important because a pipeline runs under the Jenkins service account, not necessarily under the Ubuntu administrator account.

---

## 7. Docker Image Configuration

The root-level `Dockerfile` uses Apache Tomcat 9 with JDK 21 as the base image.

```dockerfile
FROM tomcat:9.0-jdk21

RUN rm -rf /usr/local/tomcat/webapps/*

COPY target/maven-web-app.war /usr/local/tomcat/webapps/ROOT.war

EXPOSE 8080

CMD ["catalina.sh", "run"]
```

### Dockerfile explanation

1. `FROM tomcat:9.0-jdk21` selects a Tomcat image with JDK 21.
2. `RUN rm -rf /usr/local/tomcat/webapps/*` removes the default deployed web applications.
3. `COPY target/maven-web-app.war .../ROOT.war` copies the Maven-generated WAR into Tomcat and names it `ROOT.war`.
4. `EXPOSE 8080` documents the port used by Tomcat.
5. `CMD ["catalina.sh", "run"]` starts Tomcat in the foreground.

Because the WAR is named `ROOT.war`, Tomcat serves the application from the root context rather than requiring an application-specific path.

### Image name

The image is built and pushed using:

```text
vhvinayak/project3:latest
```

Build command:

```bash
docker build -t vhvinayak/project3:latest .
```

---

## 8. Jenkins CI/CD Pipeline

The pipeline definition is stored in the root-level `Jenkinsfile`.

### 8.1 Jenkins prerequisites

Before running the pipeline, Jenkins needs:

1. A configured Maven installation named `maven`.
2. A Jenkins Secret Text credential with ID `dockerhub`, containing a Docker Hub access token.
3. Docker installed and available to the Jenkins user.
4. kubectl installed and available to the Jenkins user.
5. AWS/EKS access configured for the Jenkins user.
6. Network access to GitHub, Docker Hub and the EKS API endpoint.

Do not store Docker Hub tokens, AWS access keys, passwords, or Kubernetes secrets in the Git repository or directly in the Jenkinsfile.

### 8.2 Pipeline stages

The pipeline contains the following stages:

**Stage 1 — Clone Repo**

Jenkins checks out the project source from:

```text
https://github.com/Vinayak202003/Deployment-Single-Machine.git
```

**Stage 2 — Maven Build**

```bash
mvn clean package
```

Maven cleans previous generated output, compiles/builds the application and creates the WAR package under `target/`.

**Stage 3 — Docker Image**

```bash
docker build -t vhvinayak/project3 .
```

Docker reads the Dockerfile, copies the WAR package into the Tomcat image and creates the application image.

**Stage 4 — Docker Image Push**

Jenkins reads the Docker Hub token from the Jenkins credential store, logs in securely using standard input, and pushes the image:

```bash
docker push vhvinayak/project3:latest
```

The token is not written directly into the pipeline source.

**Stage 5 — Kubernetes Deployment**

Jenkins applies the Kubernetes manifest:

```bash
kubectl apply -f k8s-deploy.yml
```

The pipeline then restarts the Deployment so that Kubernetes replaces the running Pods and pulls the image again:

```bash
kubectl rollout restart deployment/mavenwebappdeployment
kubectl rollout status deployment/mavenwebappdeployment
```

The rollout status command waits for the Deployment update to complete. If the rollout does not complete successfully, the pipeline reports a failure.

### 8.3 Pipeline flow

```text
Start
  |
  v
Clone GitHub repository
  |
  v
Maven clean package
  |
  v
Create WAR file
  |
  v
Build Docker image
  |
  v
Authenticate to Docker Hub
  |
  v
Push image to Docker Hub
  |
  v
Apply Kubernetes YAML
  |
  v
Restart Kubernetes Deployment
  |
  v
Wait for rollout status
  |
  v
Complete
```

---

## 9. Kubernetes Deployment

The Kubernetes configuration is stored in `k8s-deploy.yml`. It defines two resources: a Deployment and a Service.

### 9.1 Deployment

The Deployment is named:

```text
mavenwebappdeployment
```

Important settings:

| Setting | Value |
|---|---|
| Replicas | 2 |
| Label | `app: mavenwebapp` |
| Container name | `mavenwebappcontainer` |
| Image | `vhvinayak/project3:latest` |
| Image pull policy | `Always` |
| Container port | 8080 |
| Strategy | Recreate |

The Deployment maintains two application Pod replicas. The container uses the Docker Hub image produced by the Jenkins pipeline.

The `Always` image pull policy instructs Kubernetes to check the image registry when starting the container. This is useful when the pipeline publishes updates using the `latest` tag.

### 9.2 Service

The Service is named:

```text
mavenwebappsvc
```

It uses:

| Setting | Value |
|---|---|
| Type | LoadBalancer |
| Service port | 80 |
| Target port | 8080 |
| Selector | `app: mavenwebapp` |

The Service selects Pods with the label `app: mavenwebapp` and forwards incoming traffic from port 80 to port 8080 inside the application Pods.

On AWS, a Kubernetes LoadBalancer Service provisions an external load balancer through the relevant cloud integration. Provisioning can take several minutes.

### 9.3 Deployment and Service manifest

The manifest can be applied manually with:

```bash
kubectl apply -f k8s-deploy.yml
```

The same command is executed by Jenkins during the pipeline.

---

## 10. Running and Verifying the Project

### 10.1 Check the Jenkins pipeline

Open the Jenkins dashboard and run the `project3` job. Review the Console Output and confirm that the stages complete:

- Clone Repo
- Maven Build
- Docker Image
- Docker Image Push
- Kubernetes Deployment

The pipeline should reach completion only after the Kubernetes rollout status command succeeds.

### 10.2 Verify the Kubernetes Deployment

Check the Deployment:

```bash
kubectl get deployments
kubectl describe deployment mavenwebappdeployment
```

Check the Pods:

```bash
kubectl get pods -o wide
```

Check the Service:

```bash
kubectl get svc mavenwebappsvc
```

The Service's external address may initially show a pending state while AWS provisions the load balancer. Run the command again after a short wait.

### 10.3 Verify rollout

```bash
kubectl rollout status deployment/mavenwebappdeployment
kubectl rollout history deployment/mavenwebappdeployment
```

### 10.4 View application logs

To inspect logs from the Deployment:

```bash
kubectl logs deployment/mavenwebappdeployment
```

If more than one Pod is running, list the Pods first and inspect a specific Pod:

```bash
kubectl get pods
kubectl logs <POD_NAME>
```

### 10.5 Access the application

Get the Service details:

```bash
kubectl get svc mavenwebappsvc
```

Once an external address is assigned, open that address in a browser using HTTP. The Service listens on port 80 and forwards traffic to Tomcat on port 8080.

Expected result: the NOVA homepage is displayed.

---

## 11. Troubleshooting and Operational Notes

### Jenkins cannot access Docker

Check that Docker is installed and that the Jenkins service user has permission to execute Docker commands.

```bash
sudo -u jenkins docker version
```

If the Jenkins user cannot access Docker, review the Docker group membership and service configuration. Apply permission changes carefully and restart Jenkins if required.

### Jenkins cannot access Kubernetes

Check the Kubernetes context and permissions as the Jenkins user:

```bash
sudo -u jenkins kubectl config current-context
sudo -u jenkins kubectl get nodes
```

A successful command under the Ubuntu administrator account does not guarantee that Jenkins can access the same kubeconfig or AWS identity.

### Maven build fails

Inspect the Jenkins Maven Build stage. Confirm that:
- The correct repository was checked out.
- The Maven tool configured in Jenkins is named `maven`.
- The `pom.xml` is in the repository root.
- The build generates `target/maven-web-app.war`.

### Docker build cannot find the WAR file

The Docker build depends on the WAR generated by Maven. Run the Maven build before `docker build` and confirm:

```bash
ls -l target/maven-web-app.war
```

### Kubernetes Pods do not become Ready

Inspect the Pod status and events:

```bash
kubectl get pods
kubectl describe pod <POD_NAME>
kubectl logs <POD_NAME>
```

Common causes include an image pull failure, an application startup failure, an incorrect container port, or an application packaging problem.

### LoadBalancer external address is pending

Check the Service:

```bash
kubectl describe svc mavenwebappsvc
kubectl get svc mavenwebappsvc
```

Allow time for AWS to provision the load balancer. Also verify the cluster's AWS networking and load-balancer integration.

### Latest image is not reflected

The pipeline uses the `latest` tag. It pushes the image and then restarts the Deployment. Confirm the image push succeeded and the rollout completed:

```bash
kubectl rollout status deployment/mavenwebappdeployment
kubectl describe deployment mavenwebappdeployment
```

For a production pipeline, immutable version tags based on a build number or commit SHA are preferable to relying only on `latest`.

---

## 12. Security and Cost Considerations

### Security

- Keep Docker Hub tokens in Jenkins Credentials.
- Do not commit secrets or access keys to GitHub.
- Restrict inbound access to the Jenkins web interface.
- Use least-privilege IAM permissions for the EC2 instance role and EKS access.
- Restrict Kubernetes API access to trusted networks where practical.
- Review security group rules for the Jenkins host, EKS cluster and worker nodes.
- Use HTTPS and appropriate authentication for production-facing services.

### AWS cost

The following resources may incur charges:
- EC2 instances used for Jenkins and EKS worker nodes.
- Amazon EKS cluster/control-plane usage.
- Load balancer provisioned for the Kubernetes Service.
- EBS volumes, public IPv4 addresses and data transfer.

When the project is not in use, review the AWS resources and remove resources that are no longer needed. Deleting only the Jenkins job or stopping the Jenkins service does not delete the EKS cluster, worker nodes, or load balancer. Confirm what should be retained before deleting infrastructure.

---

## 13. Project Outcome

The project brings together source control, automated build, containerization and Kubernetes deployment in one CI/CD workflow.

The completed workflow is:

1. Source code is maintained in GitHub.
2. Jenkins checks out the repository.
3. Maven packages the web application into a WAR file.
4. Docker builds a Tomcat-based image.
5. Jenkins pushes the image to Docker Hub.
6. Jenkins applies the Kubernetes Deployment and Service manifests.
7. Kubernetes runs two application replicas on the EKS worker nodes.
8. The LoadBalancer Service exposes the application externally.
9. Jenkins waits for the rollout to complete.

This project provides practical experience with Linux-based DevOps tooling, Jenkins pipelines, Maven packaging, Docker images, AWS infrastructure, Amazon EKS, Kubernetes Deployments and Services, and application delivery.

---

## 14. Repository

GitHub repository:

https://github.com/Vinayak202003/Deployment-Single-Machine

Docker Hub image:

https://hub.docker.com/r/vhvinayak/project3

**Note:** Environment-specific values such as the EKS cluster name, AWS account identifiers, resource IDs, external load balancer address, and live endpoint are intentionally not hard-coded in this document. Add them only if they are safe to publish and are still current.
