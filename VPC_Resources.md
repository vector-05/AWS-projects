<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Launching VPC Resources

**Project Link:** [View Project](https://nextwork.ai/projects/8f49d756-9e51-58c0-856a-e71e54f064ab)

**Author:** Raghav Mathur

---

## Introducing Today's Project!

### ✍️ What are we here to do today?

Creating EC2 instances in VPC subnets.

### ✍️ What are we doing in this step?

Setting up prerequisites.

### ✍️ What are we doing in this step?

Setting up an EC2 instance in public subnet.

### What is Amazon VPC?

Amazon VPC lets you launch cloud resources inside a logically isolated virtual network where you control IP ranges, subnets, routing, and traffic security.

### How I used Amazon VPC in this project

I used Amazon VPC to launch two EC2 instances in each private and public subnets. And also setup a VPC using VPC wizard.

### One thing I didn't expect in this project was...

One thing I didn't expect in this project was how easy it would be to setup VPC using wizard.

### This project took me...

Time: 30 min (approx.)

## Setting Up Direct VM Access

Directly accessing a virtual machine means logging into and managing the operating system or software of the machine as if you were using it in front of you, but over the internet.

### SSH is a key method for directly accessing a VM

SSH traffic means encrypted secure shell communications traffic between virtual machines and host machines,

### To enable direct access, I set up key pairs

Key pairs are SSH key pairs created to securely access virtual instances.

A private key's file format means the format in which the private key info is stored. My private key's file format is .pem

## Launching a public server

I had to change my EC2 instance's networking settings by accessing the network panel in the EC2 instance creation page.

### ✍️ What are we doing in this step?

Launching private EC2 instance.

![Launching a public server](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/8f49d756-9e51-58c0-856a-e71e54f064ab_88727bef)

## Launching a private server

My private server has its own dedicated security group because it only communicates with resources within the VPC, in particular, the public server only

My private server's security group's source is the public server security group which means my private server can only receive traffic from the public server.

### ✍️ What are we doing in this step?

Setting up VPC using VPC wizard.

![Launching a private server](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/8f49d756-9e51-58c0-856a-e71e54f064ab_4a9e8014)

## Speeding up VPC creation

An alternative way to set up an Amazon VPC using VPC and more resource map to setup the VPC and corresponding subnets, route tables and IGWs.

A VPC resource map is a visual interactive topology diagram to visualize the VPC

My new VPC has a CIDR block of 10.0.0.0/24. It is possible for my new VPC to have the same IPv4 CIDR block as my existing VPC because VPCs are separate network entities in AWS cloud and do not communicate with each other unless specifically setup using VPC peering.

![Speeding up VPC creation](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/8f49d756-9e51-58c0-856a-e71e54f064ab_1cbb1b88)

## Speeding up VPC creation

### Tips for using the VPC resource map

When determining the number of public subnets in my VPC, I only had two options:1 or 2. This was because by default AWS creates one subnet in each AZ.

The set up page also offered to create NAT gateways, which are separate gateways configured to allow private subnets to communicate with the internet without allocating a public IP to the private subnet.

![Speeding up VPC creation](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/8f49d756-9e51-58c0-856a-e71e54f064ab_8ee57662)
