<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Build a Virtual Private Cloud

**Project Link:** [View Project](https://nextwork.ai/projects/7f907ac7-2473-5c15-a8be-edb36581cdba)

**Author:** Raghav Mathur

---

## Introducing Today's Project!

Diving into the core of AWS networking by creating my very own Virtual Private Cloud (VPC).

## Virtual Private Clouds (VPCs)

### What I did in this step

Creating a VPC using VPC console in AWS

### How VPCs work

VPCs are isloated, private networks inside the cloud.

### Why there is a default VPC in AWS accounts

AWS automatically sets up a default VPC as the defaut VPC for launching services.

![Virtual Private Clouds (VPCs)](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/7f907ac7-2473-5c15-a8be-edb36581cdba_2facf927)

### Defining IPv4 CIDR blocks

IPv4 CIDR block is the range of IP address assigned to the VPC and its subnets.

## Subnets

### What I did in this step

Setting up subnets within VPC

### Creating and configuring subnets

Subnets are public/private internal network 'rooms' within a VPC created to maintain separate services or pool of services under one umbrella.\
AWS, by default, configures public subnets in all AZs of a region.

### Public vs private subnets

A subnet by itself is not public unless connected to an internet gateway which routes traffic between the subnet and internet.

![Subnets](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/7f907ac7-2473-5c15-a8be-edb36581cdba_157c4219)

### Auto-assigning public IPv4 addresses

Auto-assign public IPv4 address is enabled to ensure any instance or service initiated in the subnet is auto assigned a public IP address.

## Internet gateways

### What I did in this step

Connecting VPC with internet using internet gateway.

### Setting up internet gateways

Internet gateways connect VPCs to the internet.

Attaching an internet gatway to a VPC allows traffic to flow between VPC and internet.

![Internet gateways](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/7f907ac7-2473-5c15-a8be-edb36581cdba_4ae90410)

## Using the AWS CLI

### What I'm doing in this extension

Setting up VPC, subnet, gateway using AWS cloudshell
