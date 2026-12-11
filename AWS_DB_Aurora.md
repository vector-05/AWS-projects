<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Aurora Database with EC2

**Project Link:** [View Project](https://nextwork.ai/projects/cee72c3a-f285-55a6-8217-3cee4023a3bf)

**Author:** Raghav Mathur

---

## Introducing Today's Project!

### ✍️ What are we here to do today?

Creating a Aurora DB and cpnnecting it with an EC2 instance.

### ✍️ What are we doing in this step?

Initiating console using IAM user.

### What is Amazon Aurora?

Amazon Aurora is a RDBMS service used for maintaining high throughtput DB services.

### How I used Amazon Aurora in this project

In today's project, I used Amazon Aurora to create a DB and connect it with an EC2 instance.

### One thing I didn't expect in this project was...

One thing I didn't expect in this project was

### This project took me...

Time: 1 hr (approx.)

### ❤️ Thanks for doing this project!

I chose to do this project today because I want to learn about AWS DataBases.

## In the first part of my project...

### Creating an Aurora Cluster

A relational database is a type of database that organizes data into tables, which are collections of rows and columns.

Aurora is a good choice when we need high availability, peak performance and high uptime.

![In the first part of my project...](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/cee72c3a-f285-55a6-8217-3cee4023a3bf_44443546)

## Halfway through I stopped!

I stopped creating my Aurora database because we need an EC2 instance to connect with the DB.

### ✍️ What are we doing in this step?

Launching EC2 instance.

### Features of my EC2 instance

A key pair in EC2 is quite literally the keys to access our EC2 instance..

When I created my EC2 instance, I took particular note of instance public IPv4 address and the key pair value.

### ✍️ What are we doing in this step?

Connecting EC2 instance with the Aurora DB

![Halfway through I stopped!](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/cee72c3a-f285-55a6-8217-3cee4023a3bf_91b9fd1g)

## Then I could finish setting up my database

![Then I could finish setting up my database](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/cee72c3a-f285-55a6-8217-3cee4023a3bf_1fddb0b5)

Aurora Database uses clusters because clusters contain multiple read replicas of one leader node. Thid drastically increases read operations while maintining consistency for write operations. A new leader is elected in case existing one fails.
