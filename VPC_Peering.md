<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# VPC Peering

**Project Link:** [View Project](https://nextwork.ai/projects/fd75209e-d2a1-5bdd-90e8-bdb9ee49de16)

**Author:** Raghav Mathur

---

![](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/fd75209e-d2a1-5bdd-90e8-bdb9ee49de16_88727bef)

## Introducing Today's Project!

### ✍️ What are we here to do today?

Demonstrating VPC peering

### What is Amazon VPC?

Amazon VPC is an AWS networking service that lets you launch cloud resources inside a logically isolated virtual network you define yourself

### How I used Amazon VPC in this project

In today's project, I used Amazon VPC to connect two VPCs using connection peering and updating routing table configurations.

### One thing I didn't expect in this project was...

One thing I didn't expect in this project was...

### This project took me...

Time: 1 hr (approx.)

## In the first part of my project...

### Step 1 - Set up my VPC

Initializing two VPCs from VPC wizard.

### Step 2 - Create a Peering Connection

Setting up a peering connection.

### Step 3 - Update Route Tables

Updating route tables

### Step 4 - Launch EC2 Instances

Launching EC2 instances to test peering connections

## Multi-VPC Architecture

Launched 2 VPCs each with 1 public subnet (1 AZ), 0 private subnets.

The CIDR blocks for VPCs 1 and 2 are unique. They have to be unique because otherwise resources may crash due to overlapping IPs.

### I also launched 2 EC2 instances

I didn't set up key pairs for these EC2 instances as AWS Instance Connect automatically manages a key pair for us through the console.

![Multi-VPC Architecture](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/fd75209e-d2a1-5bdd-90e8-bdb9ee49de16_11111111)

## VPC Peering

A VPC peering connection is a private connection between two VPCs allowing their resources to communicate without going over the internet.

VPCs would use peering connections to cross communicate with other VPCs without putting data over the internet.

The difference between a Requester and an Accepter in a peering connection is a requester initiates the peering connection through a request to an acceptor VPC which can either accept or reject the request.

![VPC Peering](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/fd75209e-d2a1-5bdd-90e8-bdb9ee49de16_1cbb1b88)

## Updating route tables

After accepting a peering connection, my VPCs' route tables need to be updated to allow for traffic to flow between the two VPCs

My VPCs' new routes have a destination of 10.1.0.0/16 and 10.2.0.0/16 for VPC 2 and VPC 1 respectively. The routes' target was the peering connection VPC1 \<\> VPC2

![Updating route tables](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/fd75209e-d2a1-5bdd-90e8-bdb9ee49de16_4a9e8014)

## In the second part of my project...

### Step 5 - Use EC2 Instance Connect

Connecting to Instance 1

### Step 6 - Connect to EC2 Instance 1

Reconnecting with EC2 instance.

### Step 7 - Test VPC Peering

Testing VPC peering

## Troubleshooting Instance Connect

Next, I used EC2 Instance Connect to access the EC2 instance.

I was stopped from using EC2 Instance Connect as the instance did not have a public IP address for Instance Connect to connect to.

![Troubleshooting Instance Connect](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/fd75209e-d2a1-5bdd-90e8-bdb9ee49de16_7685490c)

## Elastic IP addresses

To resolve this error, I set up Elastic IP addresses. Elastic IP addresses are IP address taken from a pool of public IPs and allocated to an instance,

Associating an Elastic IP address resolved the error because the set elastic IP now acts as the public IP for the instance.

![Elastic IP addresses](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/fd75209e-d2a1-5bdd-90e8-bdb9ee49de16_45663498)

## Troubleshooting ping issues

To test VPC peering, I ran the command ping nextwork-2-vpc-private-ip

A successful ping test would validate my VPC peering connection by succcessfully confirming connectivity across the two VPCs

I had to update my second EC2 instance's security group because it did not allow for ICMP inbound traffic. I added a new rule that allowed all inbound ICMP traffic.

![Troubleshooting ping issues](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/fd75209e-d2a1-5bdd-90e8-bdb9ee49de16_7a29d352)
