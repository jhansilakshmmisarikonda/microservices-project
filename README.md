# Microservices Deployment with Jenkins and Kubernetes

## Project Overview

This is a hands-on DevOps learning project focused on working with a microservices application deployment workflow. The repository includes a Jenkins pipeline definition and a Kubernetes Deployment/Service manifest.

The application source and initial project structure were taken from a trainer-provided repository and forked for practical learning. I used the project to understand the deployment workflow, work with the available configuration, and practise deployment and validation.

## Tools and Technologies

- Jenkins — CI/CD pipeline automation
- Docker — container image workflow, where configured in the pipeline
- Kubernetes — application deployment and service configuration
- Git and GitHub — source control and project versioning

> Keep only the tools and steps that you personally used in your actual run. Update this list if your Jenkinsfile uses additional tools.

## Repository Contents

| File | Purpose |
|---|---|
| `Jenkinsfile` | Defines the Jenkins pipeline stages and automation |
| `deployment-service.yml` | Kubernetes deployment and service configuration |
| `screenshots/` | Screenshots captured during the practical deployment |

## Workflow

The intended workflow for this project is:

1. Store the application and deployment configuration in GitHub.
2. Configure Jenkins to use the repository and its `Jenkinsfile`.
3. Run the pipeline and review the stage results.
4. Apply the Kubernetes manifest to the target cluster.
5. Verify the deployment and service resources with `kubectl`.
6. Check application accessibility, if an ingress/load balancer or other access route is configured.

The exact stages and commands depend on the contents of the Jenkinsfile and the Kubernetes environment used for the practice.

## Screenshots

Added screenshots to the `screenshots/` folder, then update the filenames below to match the images you upload.

| Screenshot | What it demonstrates |
|---|---|
| `jenkins-pipeline.png` | Jenkins pipeline execution |
| `kubernetes-pods.png` | Pod status after deployment |
| `kubernetes-services.png` | Kubernetes Service details |
| `application.png` | Application running in a browser, if captured |

### Jenkins Pipeline
microservices_jenkins

### Kubernetes Pods
microservices_pods

### Kubernetes Services
microservices_cluster_resources

### Application
microservices_output

## What I Practised

- Understanding a Jenkins pipeline from a `Jenkinsfile`.
- Working with Kubernetes Deployment and Service YAML.
- Running and validating deployment steps.
- Checking Kubernetes resources and troubleshooting deployment issues.
- Documenting the deployment process with screenshots.

Edit this section to reflect the exact configuration changes, commands, and troubleshooting you personally performed.

## Learning Reference and Attribution

This repository was forked from a trainer-provided learning repository and used for hands-on DevOps practice. The original source is:

- Original repository: https://github.com/devops0014/microservices-project

My work in this learning exercise focused on understanding the deployment configuration, making the required environment-specific changes, executing the deployment steps, and documenting the results. The original application/source structure is retained where applicable.

## Notes

- This is a learning/practice project, not a claim of production ownership.
- Do not commit AWS credentials, kubeconfig files, passwords, tokens, or other secrets.
- Replace the sample screenshot filenames with your actual screenshot filenames.
