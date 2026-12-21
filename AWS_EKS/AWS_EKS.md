<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Launch a Kubernetes Cluster

**Project Link:** [View Project](https://nextwork.ai/projects/aa8525df-82a0-5697-8721-a03b2db2c635)

**Author:** vector

---

## Introducing Today's Project!

Launching a Kubernets Cluster using AWS EKS

### ✍️ Don't forget to delete your resources!

Amazon EKS is not AWS Free Tier eligible. AWS charges $0.10 for every hour my EKS cluster is running. To minimise costs, I will delete all my resources today.

### ✍️ What are we doing in this step and why?

Launching and connecting to an EC2 instance

### ✍️ How would you improve your security group settings?

I kept the default security group for my development instance for easier navigation. But next time I would improve its settings by allocating a key pair SSH login.

### ✍️ What are we doing in this step and why?

Launching EKS K8 cluster.

## What is Kubernetes?

Kubernetes is a container orchestration platform, which is a fancy way to say that it coordinates containers so they're running smoothly across all your servers. It makes sure all your containers are running where they should, scales containers automatically to meet demand levels, and even restarts containers if something crashes.

I used eksctl to create the EKS cluster using EC2 instance connect. The create cluster command I ran defined the different specs of the K8 cluster including version, instance type etc.

I initially ran into two errors while using eksctl. The first one was because ekstcl was not installed on the Ec2 instance. The second one was because EC2 instance didnt have access to my AWS account to form a cluster.

### ✍️ What are we doing in this step and why?

Tracking cluster formation.

![What is Kubernetes?](https://nextwork.ai/vector/uploads/aa8525df-82a0-5697-8721-a03b2db2c635_ff9bfc221)

### ✍️ What are we doing in this step and why?

Launching EKS cluster after successfully installing eksctl.

### ✍️ What error do you think you'll see next?

The next error would be access denied from EC2 instance because we havent connected our AWS account yet.

## eksctl and CloudFormation

CloudFormation helped create my EKS cluster by creating and managing all underlying resources on AWS. It created VPC resources to ensure secure communication between cluster nodes.

There was also a second CloudFormation stack for the node groups of the cluster.

### ✍️ What are we doing in this step and why?

Accessing EKS from management console.

![eksctl and CloudFormation](https://nextwork.ai/vector/uploads/aa8525df-82a0-5697-8721-a03b2db2c635_w3e4r5t6)

## The EKS console

I had to create an IAM access entry in order to access the nodes within the K8 cluster.

It took 15 mins to create my cluster.

![The EKS console](https://nextwork.ai/vector/uploads/aa8525df-82a0-5697-8721-a03b2db2c635_e5f6g7h8)

## EXTRA: Deleting nodes

Did you know you can find your EKS cluster's nodes in Amazon EC2? This is because under the hood, AWS EKS uses EC2 instances as nodes.

The desired size is the number of nodes you want running in your node group.

The minimum size is the minimum number of nodes  your group needs to have to keep your app available at all times (even in low-demand periods).

The maximum size is the maximum number of nodes that you'll allow inside this group. This also lets EKS scale up your node group from the desired size in high-demand periods.

When I deleted my EC2 instances, EKS directly spins new instances to keep up the desired count.

![EXTRA: Deleting nodes](https://nextwork.ai/vector/uploads/aa8525df-82a0-5697-8721-a03b2db2c635_q7r8s9t0)
