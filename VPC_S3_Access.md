<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Access S3 from a VPC

**Project Link:** [View Project](https://nextwork.ai/projects/36d7dc8f-3a9f-51ff-91ae-662077ea9920)

**Author:** Raghav Mathur

---

## Introducing Today's Project!

### ✍️ What are we here to do today?

Accessing S3 from VPC.

### What is Amazon VPC?

Amazon VPC is an networking service on AWS that lets you launch cloud resources inside a logically isolated virtual network you define

### How I used Amazon VPC in this project

In today's project, I used Amazon VPC to connect an S3 bucket with an EC2 instance on a public server.

### One thing I didn't expect in this project was...

One thing I didn't expect in this project was...

### This project took me...

Time: 30 mins (approx.)

## In the first part of my project...

### Step 1 - Architecture set up

Setting up VPC

### Step 2 - Connect to my EC2 instance

Connecting EC2 instance

### Step 3 - Set up access keys

Creating access keys.

## Architecture set up

I started my project by launching VPC with an EC2 instance.

I also set up an S3 bucket with 2 objects in it.

![Architecture set up](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/36d7dc8f-3a9f-51ff-91ae-662077ea9920_4334d777)

## Running CLI commands

AWS CLI is command line tool is a special software that you install and run on your computer to control AWS services directly from the command line

The second command I ran was aws configure. This command is used to store your authentication credentials on the instance machine so all future commands can get access directly.

![Running CLI commands](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/36d7dc8f-3a9f-51ff-91ae-662077ea9920_e7fa8776)

## Access keys

### Credentials

To set up my EC2 instance to interact with my AWS environment, I configured aws configure command to enter my access key to connect the instance with my AWS environment.

An access key ID is a part of a credential.

The secret access key is like the password that pairs with your access key ID (your username). You need both to access AWS services.

### Best practice

Although I'm using access keys in this project, a best practice alternative is to use AWS CLIv2 and the aws login command to use your existing console credentials in the CLI

## In the second part of my project...

### Step 4 - Set up an S3 bucket

Creating S3 bucket

### Step 5 - Connecting to my S3 bucket

Connecting EC2 instance with S3 bucket

## Connecting to my S3 bucket

The first command I ran was aws s3 ls. This command is used to list all the buckets in S3 for the account.

When I ran the command aws s3 ls again, the terminal responded with the names of all S3 buckets in my account, indicating that S3 was connected to my EC2 instance.

![Connecting to my S3 bucket](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/36d7dc8f-3a9f-51ff-91ae-662077ea9920_4334d778)

## Connecting to my S3 bucket

Another CLI command I ran was aws s3 ls s3://nextwork-vpc-project-vector which returned the names of all the objects in my S3 bucket.

![Connecting to my S3 bucket](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/36d7dc8f-3a9f-51ff-91ae-662077ea9920_4334d779)

## Uploading objects to S3

To upload a new file to my bucket, I first ran the command sudo touch /tmp/test.txt. This command creates a blank .txt file in your EC2 instance.

The second command I ran was aws s3 cp /tmp/test.txt s3://\<bucket-name\>. This command copies the new empty file into the aws S3 bucket.

The third command I ran was aws s3 ls s3://\<bucket-name\> which validated that the new file has been copied into S3 bucket.

![Uploading objects to S3](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/36d7dc8f-3a9f-51ff-91ae-662077ea9920_3e1e79a2)
