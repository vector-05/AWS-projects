<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Testing VPC Connectivity

**Project Link:** [View Project](https://nextwork.ai/projects/da091986-ef01-5973-a070-b15e174f59d8)

**Author:** Raghav Mathur

---

## Introducing Today's Project!

### ✍️ What are we here to do today?

Testing VPC connectivity.

### ✍️ What are we doing in this step?

Setting up prerequisites.

### ✍️ What are we doing in this step?

Connecting to nextwork public server.

### What is Amazon VPC?

Amazon VPC is an AWS networking service that lets you launch cloud resources inside a logically isolated virtual network where you control IP address ranges, subnets, routing, and traffic security.

### How I used Amazon VPC in this project

In today's project, I used Amazon VPC to test public server connectivity from the private server and the internet.

### One thing I didn't expect in this project was...

One thing I didn't expect in this project was....

### This project took me...

Time: 30 mins (approx.)

## Connecting to an EC2 Instance

Connectivity is all about how well different parts of your network talk to each other and with external networks.

My first connectivity test was whether I could connect to public server

![Connecting to an EC2 Instance](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/da091986-ef01-5973-a070-b15e174f59d8_88727bef)

## EC2 Instance Connect

I connected to my EC2 instance using EC2 Instance Connect, which utilizes AWS key management to provide direct EC2 instance access.

My first attempt at getting direct access to my public server resulted in an error, because the public server security group was not configured to allow for SSH traffic.

I fixed this error by configuring new inbound rule for SSH traffic from any IPv4 location.

### ✍️ What are we doing in this step?

Testing Connectivity

![EC2 Instance Connect](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/da091986-ef01-5973-a070-b15e174f59d8_1cbb1b88)

## Connectivity Between Servers

Ping is an ICMP command used to test connectibity between two devices on a network.

The ping command I ran was ping private-server-ip

The first ping returned nothing. This meant the connectivity between the two servers was interrupted or not established.

![Connectivity Between Servers](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/da091986-ef01-5973-a070-b15e174f59d8_defghijk)

## Troubleshooting Connectivity

I troubleshooted this by configuring the ACLs and security group for the private server to allow ICMP-IPv4 traffic

### ✍️ What are we doing in this step?

Testing VPC connectivity with the internet.

![Troubleshooting Connectivity](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/da091986-ef01-5973-a070-b15e174f59d8_4a9e8014)

## Connectivity to the Internet

Curl is an ICMP command to tranfer data from server.

I used curl to test the connectivity between internet and the public server.

### Ping vs Curl

Ping and curl are different because ping checks whether two servers can communicate with each other or not while curl is used to fetch information from that server

## Connectivity to the Internet

I ran the curl command curl example.com which returned html data of example.com

![Connectivity to the Internet](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/da091986-ef01-5973-a070-b15e174f59d8_8ee57662)
