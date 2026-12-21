<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Create Kubernetes Manifests

**Project Link:** [View Project](https://nextwork.ai/projects/ccc2aecf-ba9e-5ebe-98ec-e0c4aec9c4ea)

**Author:** vector

---

## Introducing Today's Project!

Setting up Kubernets Manifests.

### ✍️ Don't forget to delete your resources!

Amazon EKS is not AWS Free Tier eligible. AWS charges $0.10 for every hour my EKS cluster is running. To minimise costs, I will delete all my resources today.

### ✍️ What are we doing in this step?

Setting up EC2 and EKS.

### Tools and concepts

I used Amazon EKS, eksctl. Key concepts include using manifests.

### Project reflection

I chose to do this project today because I wanted to learn EKS and K8s.

Time: 45 mins (approx.)

## Project Set Up

### Kubernetes cluster

Setup Cluster using EC2 instance and eksctl tool

### ✍️ What are we doing in this step?

Pulling Backend code.

### Backend code

I retrieved the backend that I plan to deploy by using git clone.

### ✍️ What are we doing in this step?

Building container image for the backend.

### Container image

Once I cloned the backend code, I built a container image using docker.

### ✍️ What are we doing in this step?

Pulling container image into AWS ECR.

I also pushed the container image to a container registry, to store the image in ECR, from where my K8 cluster can pull the image onto the containers/nodes.

### ✍️ What are we doing in this step?

Setting up app for deployment by using K8 manifests.

## Manifest files

Kubernetes manifest as a set of instructions that tells Kubernetes how to run your app. Kubernetes uses it to know what your app needs, like which containers to run, how many copies to create, and how much memory to allocate.

A Deployment manifest is a small text file that tells Kubernetes how to keep your app running. In it you list the container image to run, how many copies you want, and any limits on CPU or memory. Kubernetes reads the file and makes sure those copies stay healthy across the cluster.

### ✍️ What are we doing in this step?

Creating service manifest.

![Manifest files](https://nextwork.ai/vector/uploads/ccc2aecf-ba9e-5ebe-98ec-e0c4aec9c4ea_b01876554)

## Service Manifest

A Service in Kubernetes is like a traffic controller that keeps traffic flowing to the right pods inside your app.

A Service manifest tells Kubernetes to create or update that traffic controller. In it, you list which pods to target, the kind of traffic to accept, and the ports to listen on.

The Service we defined sends external traffic to port 8080 on any pod labeled app:nextwork-flask-backend. That way, users outside the cluster can reach your app without knowing its internal details.

![Service Manifest](https://nextwork.ai/vector/uploads/ccc2aecf-ba9e-5ebe-98ec-e0c4aec9c4ea_b01876555)

## Deployment Manifest

Annotating the Deployment manifest helped me understand each part of K8s manifest

In Kubernetes, Pods are groups of containers that are bundled together so they can work as a unit.\
Replicas are identical copies (or instances) of the app Kubernetes should run.

Understood it all.

![Deployment Manifest](https://nextwork.ai/vector/uploads/ccc2aecf-ba9e-5ebe-98ec-e0c4aec9c4ea_6aae73e71)
