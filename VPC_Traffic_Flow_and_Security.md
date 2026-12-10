<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# VPC Traffic Flow and Security

**Project Link:** [View Project](https://nextwork.ai/projects/fe5ed473-5874-57e1-a58f-d9b3d652330c)

**Author:** Raghav Mathur

---

## Introducing Today's Project!

### ✍️ What are we here to do today?

Diving into the core essentials of building an Amazon Virtual Private Cloud (VPC) using route tables, security groups and network ACLs.

### ✍️ What are we doing in this step?

Setting up VPC, subnets and IGW.

### ✍️ What are we doing in this step?

Creating route table

### What is Amazon VPC?

Amazon VPC is an isolated private section of AWS cloud. It is useful for running resources allowing the control of our own virtual network and separates our resources from outside traffic.

### How I used Amazon VPC in this project

In today's project, I used Amazon VPC to to setup route tables, security groups and netwrok ACLs,

### One thing I didn't expect in this project was...

One thing I didn't expect in this project was perhaps the extent of setup required in a VPC to actually host a service.

### This project took me...

Time: 1 hr (approx.)

## Route tables

Route tables are a list of rules that decide where network traffic is directed.

Routes tables are needed to make a subnet public because they guide the traffic to/from the subnet and the internet.

## Route destination and target

Routes are defined by their destination and target, which mean target IP address range and the specific gateway/resource that passes the traffic along respectively.

The route in my route table that directed internet-bound traffic to my internet gateway had a destination of 0.0.0.0/0 and a target of the NetWork Internet Gateway.

### ✍️ What are we doing in this step?

Setting up a Security Group

![Route destination and target](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/fe5ed473-5874-57e1-a58f-d9b3d652330c_0a07b191)

## Security groups

Security groups are virtual firewall that control the traffic allowed to enter/leave the cloud resource.

### Inbound vs Outbound rules

Inbound rules control the data that can enter the resources in a security group.\
In our case, our inbound rule allows incoming HTTP traffic from any IP address.

Outbound rules control that data that resources can send out.\
In our case, our outbound rule, by default, allows all outbound traffic.

### ✍️ What are we doing in this step?

Setting up network ACL.

![Security groups](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/fe5ed473-5874-57e1-a58f-d9b3d652330c_92b0b0b4)

## Network ACLs

Network ACLs are virtual firewalls that control traffic for an entire subnet in a VPC.

### Security groups vs. network ACLs

The difference between a security group and a network ACL is that a security group acts as a firewall for a particular resource in a subnet while an ACL acts as a firewall for the subnet itself

## Default vs Custom Network ACLs

### Similar to security groups, network ACLs use inbound and outbound rules

By default, a network ACL's inbound and outbound rules will allow all traffic inbound/outbound unless specified.

In contrast, a custom ACL’s inbound and outbound rules are automatically set to deny all traffic unless specific traffic is allowed.

![Default vs Custom Network ACLs](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/fe5ed473-5874-57e1-a58f-d9b3d652330c_4faeb056)
