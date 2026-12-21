<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Deploy Backend with Kubernetes

**Project Link:** [View Project](https://nextwork.ai/projects/090a4709-f1f4-5d95-ae4d-b8199bf808ed)

**Author:** vector

---

## Introducing Today's Project!

Deploying Backend with K8s

### ✍️ Don't forget to delete your resources!

Amazon EKS is not AWS Free Tier eligible. AWS charges $0.10 for every hour my EKS cluster is running.

### ✍️ What are we doing in this step?

Setting up EKS cluster

### Tools and concepts

I used Kubernetes, ECR, kubectl. Key concepts include using manifests, kubectl to deploy the K8s backend

### Project reflection

Time: 30 mins (approx.)

I chose to do this project today because I wanted to learn EKS and K8s.

## Project Set Up

### Kubernetes cluster

To set up today's project, I launched a Kubernetes cluster. The cluster's role in this deployment is to manage the containers.

### ✍️ What are we doing in this step?

Pulling backend code from github.

### Backend code

I retrieved backend code by using git.

### ✍️ What are we doing in this step?

Building container image of backend.

### Container image

Once I cloned the backend code, I built a container image because it is what runs within the containers. Without an image, it would be difficult for Kubernetes to compile backend and run the service.

### ✍️ What are we doing in this step?

Pushing containers to ECR.

I also pushed the container image to a container registry, which is essentially, since it is where K8s cluster pulls the image from for each pod.

### ✍️ What are we doing in this step?

Setting up app for deployment.

## Manifest files

Kubernetes manifests are yaml files directing K8s on how to manage cluster and other required specs.

A Deployment manifest tells Kubernetes exactly how to manage these tasks. It includes details like the number of copies of your code that Kubernetes should run across your cluster, and which settings to apply (e.g. CPU limits, container image, or network settings).

Service lets you access your backend using your node's IP and a port number.

### ✍️ What are we doing in this step?

Deploying backend with K8s.

![Manifest files](https://nextwork.ai/vector/uploads/090a4709-f1f4-5d95-ae4d-b8199bf808ed_b01876554)

## Backend Deployment!

To deploy my backend application, I used kubectl to apply the manifests.

### kubectl

kubectl is the command-line tool for interacting with Kubernetes resources (like Deployment or Service resources) once your cluster is up and running. We're using it to apply our manifests and deploy our application.

![Backend Deployment!](https://nextwork.ai/vector/uploads/090a4709-f1f4-5d95-ae4d-b8199bf808ed_6cfb382f2)

## Verifying Deployment

My extension for this project is to use the EKS console to verify deployment. I had to set up IAM access policies because EKS by default does not have access to resources with a K8s cluster.

In Kubernetes, pods bundle containers together so they can work as a unit. Pods are the smallest things you can deploy - you can't deploy containers on their own; they must be inside a pod. In more technical terms, we'd call pods the smallest deployable units in Kubernetes.

The EKS console shows you the events for each pod, where I could see the pods being assigned internal IP addresses, and pulling and running the containers.

![Verifying Deployment](https://nextwork.ai/vector/uploads/090a4709-f1f4-5d95-ae4d-b8199bf808ed_3b391f873)
