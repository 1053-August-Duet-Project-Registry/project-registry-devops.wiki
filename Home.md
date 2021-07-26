# About

This repository holds all of the project-wide DevOps files for the [1053-August-Duet-Project-Registry](https://github.com/1053-August-Duet-Project-Registry) application. Each individual microservice has its own repository, which can be accessed below:

- [Account Microservice](https://github.com/1053-August-Duet-Project-Registry/project-registry-account-microservice)
- [Project Microservice](https://github.com/1053-August-Duet-Project-Registry/project-registry-project-microservice)
- [Tracking Microservice](https://github.com/1053-August-Duet-Project-Registry/project-registry-tracking-microservice)
- [Gateway Microservice](https://github.com/1053-August-Duet-Project-Registry/project-registry-gateway)
- [Application Frontend](https://github.com/1053-August-Duet-Project-Registry/project-registry-frontend)

# Getting Started

To get started with the application, follow the instructions to run locally with Docker on the [[Running with Docker]] page.

# Development and staging environments

This application comes with two cloud environments: A development cluster and a staging cluster. To access either environment, you will need to install `kubectl` [here](https://kubernetes.io/docs/tasks/tools/). `kubectl` is a tool for accessing Kubernetes clusters, which is how the cloud deployment is managed. You should have access to two `KUBECONFIG` files (one for each environment). Run the command `kubectl get ingress --namespace team1 --kubeconfig /path/to/kubeconfig` to get the IP address to connect to.
