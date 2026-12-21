<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Set Up Kubernetes Deployment

**Project Link:** [View Project](https://nextwork.ai/projects/ca1e2f05-dd07-5e77-b83c-1e6a6516944c)

**Author:** vector

---

## Introducing Today's Project!

Deploying an app using AWS EKS cluster.

### ✍️ Don't forget to delete your resources!

Amazon EKS is not AWS Free Tier eligible. AWS charges $0.10 for every hour my EKS cluster is running. To minimise costs, I will delete all my resources today.

### ✍️ What are we doing in this step?

Setting up EC2 and EKS.

### Tools and concepts

I used Amazon EKS, Git, ECR to initialize my EKS cluster, develop my backend image and store it in ECR

### Project reflection

Time: 1 hr (approx.)

Something new that I learnt from this experience was EKS, K8 clusters, node groups, ECR.

### ❤️ Thanks for doing this project!

I chose to do this project today because I wanted to learn about K8 and EKS.

## What I'm deploying

To set up today's project, I launched a Kubernetes cluster. Steps I took to do this included setting up an EC2 instance to initialize EKS using eksctl. Creating IAM role for EC2 access, and IAM policy for EKS cluster nodes access.

### ✍️ What are we doing in this step?

Initializing git and deplying backend

### I'm deploying an app's backend

Next, I retrieved the backend that I plan to deploy.

![What I'm deploying](https://nextwork.ai/vector/uploads/ca1e2f05-dd07-5e77-b83c-1e6a6516944c_1ebb86c71)

### ✍️ What are we doing in this step?

Building container image for backend.

## Building a container image

Once I cloned the backend code, my next step is to build a container image of the backend. This is because every container comes from the same image, the app will behave the same on your laptop, in testing, and in production. When you need more capacity (e.g. when there's a lot of traffic going to your app), Kubernetes can simply launch more containers from the image, keeping behavior consistent and scaling smooth.

When I tried to build a Docker image of the backend, I ran into a permissions error because the commands I ran to install Docker installed it for the root account, so only your root user can talk to the Docker engine. Actually set up this Instance Connect session with another user called ec2-user, so Docker commands are blocked.

To solve the permissions error, I added my  ec2-user to docker group.

![Building a container image](https://nextwork.ai/vector/uploads/ca1e2f05-dd07-5e77-b83c-1e6a6516944c_45e6c3de5)

### ✍️ What are we doing in this step?

Setting up conatiner image in AWS ECR

## Container Registry

Amazon ECR (Elastic Container Registry) is a container registry service by AWS, which means you use it to securely store, share, and deploy container images.

ECR is an excellent choice for storing your container image! It's an AWS service, which lets Elastic Kubernetes Service (EKS) deploy your container image with minimal authentication setup.

Container registries like Amazon ECR are great for Kubernetes deployment because they store container images which can then be pulled by kubernets clusters. In addition they provide versioning and multiple image management.

![Container Registry](https://nextwork.ai/vector/uploads/ca1e2f05-dd07-5e77-b83c-1e6a6516944c_l2m3n4o5)

## EXTRA: Backend Explained

After reviewing the app's backend code, I've learnt that the appliction runs on flask and returns the results of search query on Hacker News Search as JSON.

### Unpacking three key backend files

The requirements.txt file lists all the required dependencies for the application.

The Dockerfile gives Docker instructions on how to compile and construct the container image.

app.py is the main code for your backend. It has three main parts:

Setting up the app and routing: The code starts by importing the Flask framework and tools for creating an API. It defines a route (/contents/\<topic\>) that directs incoming requests to the SearchContents class. This means users visiting your backend will need to visit a URL that ends with /contents/\<topic\> to see any results

Fetching data: In the SearchContents class, the get() method extracts the topic from the URL, sends a request to the Hacker News Search API to find related content, and collects important details like id, title, and url.

Sending the response: The collected data is turned into a formatted JSON response.
