<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Creating a Private Subnet

**Project Link:** [View Project](https://nextwork.ai/projects/4e96e29d-98b8-551e-ae93-da39c36e30fd)

**Author:** Raghav Mathur

---

## Introducing Today's Project!

### ✍️ What are we here to do today?

Initializing a private subnet.

### ✍️ What are we doing in this step?

Initialize necessary VPC commodities.

### ✍️ What are we doing in this step?

Setting up a private subnet.

### What is Amazon VPC?

Amazon VPC is a private portion of AWS cloud where we can host and manage our resources/services. It is useful because it allows us to host and manage our resources under one custom network umbrella and separates our resources from outside world.

### How I used Amazon VPC in this project

In today's project, I used Amazon VPC to setup a private subnet, private NACL and route table.

### One thing I didn't expect in this project was...

One thing I didn't expect in this project is

### This project took me...

Time: 15 mins (approx.)

## Private vs Public Subnets

The difference between public and private subnets is that a public subnet can communicate and exchange data with the internet via a gateway, however a private subnet can only communicate with resources within the VPC.

Having private subnets is useful because it allows us to host services/resources that cannot be publically available such as customer logs etc.

Private and public subnets cannot have the same CIDR IPv4 range

### ✍️ What are we doing in this step?

Creating private route table for private subnet.

![Private vs Public Subnets](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/4e96e29d-98b8-551e-ae93-da39c36e30fd_afe1fdbd)

## A dedicated route table

By default, my private subnet is associated with the default VPC route table

I had to set up a new route table because existing public route table routes to internet gateway which is not optimal for private subnet

My private subnet's dedicated route table only has one inbound and one outbound rule that allows internal VPC traffic to communicate with the subnet.

### ✍️ What are we doing in this step?

Setting up private NACL.

![A dedicated route table](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/4e96e29d-98b8-551e-ae93-da39c36e30fd_b4b904b5)

## A new network ACL

By default, my private subnet is associated with the default ACL that aws creates for a VPC.

I set up a dedicated network ACL for my private subnet because new NACL restricts all network traffic by default protecting the private subnet,

My new network ACL by default, restricts all inbound and outbound traffic.

![A new network ACL](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/4e96e29d-98b8-551e-ae93-da39c36e30fd_1ed2cb07)
