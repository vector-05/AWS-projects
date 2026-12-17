<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# VPC Monitoring with Flow Logs

**Project Link:** [View Project](https://nextwork.ai/projects/6954a600-a89e-56b0-886b-7054da118a3b)

**Author:** Raghav Mathur

---

## Introducing Today's Project!

### ✍️ What are we here to do today?

VPC monitoring with flow logs.

### What is Amazon VPC?

Amazon VPC is an AWS networking service that lets you launch cloud resources inside a logically isolated virtual network you define.

### How I used Amazon VPC in this project

In today's project, I used Amazon VPC to use flow logs in AWS cloudwatch for analytics on resources

### One thing I didn't expect in this project was...

One thing I didn't expect in this project was...

### This project took me...

Time: 1 hr (approx.)

## In the first part of my project...

### Step 1 - Set up VPCs

VPC monitoring with flow logs.

### Step 2 - Launch EC2 instances

Launching EC2 intances in each VPC public subnet.

### Step 3 - Set up Logs

Setting up flow logs

### Step 4 - Set IAM permissions for Logs

Setting up flow log IAM policy and role.

## Multi-VPC Architecture

I started my project by launching 2 VPCs each with 1 AZ, 1 public and 0 private subnet(s).

The CIDR blocks for VPCs 1 and 2 are IPv4 ranges allocated to each specific VPC. They have to be unique otherwise resources may clash due to overlapping IPs.

### I also launched EC2 instances in each subnet

My EC2 instances' security groups allow all incoming ICMP traffic

![Multi-VPC Architecture](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/6954a600-a89e-56b0-886b-7054da118a3b_e7fa8775)

## Logs

Logs are like a diary for your computer systems. They record everything that happens, from users logging in to errors popping up.

Think of a log group as a big folder in AWS where you keep related logs together. Usually, logs from the same source or application will go into the same log group, BUT logs are also region-specific.

![Logs](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/6954a600-a89e-56b0-886b-7054da118a3b_e8398869)

### ✍️ What is a flow log?

Flow logs are records of resource activity used to analyze a resource health/performance.

## IAM Policy and Roles

I created an IAM policy because VPC flow logs dont have permission to record logs and send them to cloudwatch by default.

I also created an IAM role because IAM roles can be assigned to AWS users/resources giving them access to the underlying IAM policies.

A custom trust policy is specific type of policy! They're different from IAM policies. While IAM policies help you define the actions a user/service can or cannot do, custom trust policies are used to very narrowly define who can use a role.

![IAM Policy and Roles](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/6954a600-a89e-56b0-886b-7054da118a3b_4334d777)

## In the second part of my project...

### Step 5 - Ping testing and troubleshooting

Testin VPC peering

### Step 6 - Set up a peering connection

Setting up VPC peering connection

### Step 7 - Analyze flow logs

Analyzing flow logs

## Connectivity troubleshooting

My first ping test between my EC2 instances had no replies, which means the peering connection has not been established between the two resources.

![Connectivity troubleshooting](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/6954a600-a89e-56b0-886b-7054da118a3b_99d4ba42)

I could receive ping replies if I ran the ping test using the other instance's public IP address, which means the instances can reach each other via the internet but not via private IPs.

## Connectivity troubleshooting

Looking at VPC 1's route table, I identified that the ping test with Instance 2's private address failed because peering connection didnt exist.

### To solve this, I set up a peering connection between my VPCs

I also updated both VPCs' route tables so that the two VPCs can connect via the peering connection.

![Connectivity troubleshooting](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/6954a600-a89e-56b0-886b-7054da118a3b_7316a13d)

## Connectivity troubleshooting

I received ping replies from Instance 2's private IP address! This means the two resources can now connect with each other via peering connections

![Connectivity troubleshooting](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/6954a600-a89e-56b0-886b-7054da118a3b_4ec7821f)

## Analyzing flow logs

Flow logs tell us about the version, account-id, interface-id, srcaddr, dstaddr, srcport, dstport, protocol, packets, bytes, start, end, action, and log-status

For example, the flow log I've captured tells us that recent ping messages were rejected while certain earlier ones were accepted. This is in accordance with our actions on Intance connect.

![Analyzing flow logs](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/6954a600-a89e-56b0-886b-7054da118a3b_d116818e)

## Logs Insights

Logs Insights provides actionable insights into flow logs by running queries on them

I ran the query Return the top 10 byte transfers by source and destination IP addresses. This query analyzes the top 10 biggest data transfers between IP addresses in your network

![Logs Insights](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/6954a600-a89e-56b0-886b-7054da118a3b_3e1e79a1)
