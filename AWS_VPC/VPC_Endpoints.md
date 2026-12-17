<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# VPC Endpoints

**Project Link:** [View Project](https://nextwork.ai/projects/749fab76-0a0b-5822-9b31-c7863050c9bd)

**Author:** Raghav Mathur

---

## Introducing Today's Project!

### ✍️ What are we here to do today?

Creating VPC endpoints to access AWS resources through private connections.

### What is Amazon VPC?

Amazon VPC is a networking service that lets you launch AWS resources inside a logically isolated virtual network you define.

### How I used Amazon VPC in this project

In today's project, I used Amazon VPC to create VPC endpoints.

### One thing I didn't expect in this project was...

One thing I didn't expect in this project was...

### This project took me...

Time: 45 mins (approx.)

## In the first part of my project...

### Step 1 - Architecture set up

Setting up architecture.

### Step 2 - Connect to EC2 instance

Connecting EC2 instance to S3 via internet.

### Step 3 - Set up access keys

Creating Access Keys

### Step 4 - Interact with S3 bucket

Connecting EC2 with S3 via internet.

## Architecture set up

I started my project by launching VPC with an EC2 instance.

I also set up and S3 bucket with 2 objects.

![Architecture set up](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/749fab76-0a0b-5822-9b31-c7863050c9bd_4334d777)

## Access keys

### Credentials

To set up my EC2 instance to interact with my AWS environment, I configured access key ID, the secret access key, the default region and the default output format.

An access key ID is a part of a credential!

The secret access key is like the password that pairs with your access key ID (your username). You need both to access AWS services.

### Best practice

Although I'm using access keys in this project, a best practice alternative is to use IAM roles to assign access to a role, and then assign that role to the EC2 instance.

## Connecting to my S3 bucket

The command I ran was aws s3 ls. This command is used to list all the buckets in S3.

The terminal responded with the list of all buckets in S3.

![Connecting to my S3 bucket](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/749fab76-0a0b-5822-9b31-c7863050c9bd_4334d778)

## Connecting to my S3 bucket

I also tested the command aws s3 ls s3://nextwork-vpc-project-enter your name here,  which returned the list of object in the S3 bucket.

![Connecting to my S3 bucket](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/749fab76-0a0b-5822-9b31-c7863050c9bd_4334d779)

## Uploading objects to S3

To upload a new file to my bucket, I first ran the command sudo touch /tmp/test.txt. This command creates a blank .txt file in your EC2 instance.

The second command I ran was aws s3 cp /tmp/test.txt s3://\<bucket-name\>. This command copies the new empty file into the aws S3 bucket.

The third command I ran was aws s3 ls s3://\<bucket-name\> which validated that the new file has been copied into S3 bucket.

![Uploading objects to S3](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/749fab76-0a0b-5822-9b31-c7863050c9bd_3e1e79a2)

## In the second part of my project...

### Step 5 - Set up a Gateway

Setting up VPC endpoints.

### Step 6 - Bucket policies

Limit S3 bucket access's to only traffic from your endpoint.

### Step 7 - Update route tables

Accessing S3 bucket from EC2 instance with bucket policy enabled.

![In the second part of my project...](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/749fab76-0a0b-5822-9b31-c7863050c9bd_67081648)

### Step 8 - Validate endpoint conection

Testing S3 connection from EC2 instance.

## Setting up a Gateway

I set up an S3 Gateway, which is a type of endpoint used specifically for Amazon S3 and DynamoDB.

### What are endpoints?

An endpoint in AWS is a service that allows private connections between your VPC and other AWS services without needing the traffic to go over the internet.

![Setting up a Gateway](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/749fab76-0a0b-5822-9b31-c7863050c9bd_09bcaa8a)

## Bucket policies

A bucket policy is a type of IAM policy designed for setting access permissions to an S3 bucket. Using bucket policies, you get to decide who can access the bucket and what actions they can perform with it.

This policy denies all actions (s3:\*) on your S3 bucket and its objects to everyone (Principal: "\*")... unless the access is from the VPC endpoint with the ID defined in aws:sourceVpce.

![Bucket policies](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/749fab76-0a0b-5822-9b31-c7863050c9bd_7316a13d)

## Bucket policies

Right after saving my bucket policy, my S3 bucket page showed 'denied access' warnings. This was because policy denies all actions unless they come from your VPC endpoint.

I also had to update my route table because route table doesn't have a route that directs traffic bound for S3 to your VPC endpoint, traffic from your EC2 instance is actually trying to get to your S3 bucket through the public internet instead.

![Bucket policies](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/749fab76-0a0b-5822-9b31-c7863050c9bd_4ec7821f)

## Route table updates

To update my route table, I modified the route table using endpoints.

After updating my public subnet's route table, my terminal could return the list of objects in the bucket, as intended.

![Route table updates](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/749fab76-0a0b-5822-9b31-c7863050c9bd_d116818e)

## Endpoint policies

An endpoint policy allows us to be even more granular with the way you give away access to your AWS services.

I updated my endpoint's policy to deny acces to all services. I could see the effect of this right away, because EC2 could no longer access S3 service via the private endpoint.

![Endpoint policies](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/749fab76-0a0b-5822-9b31-c7863050c9bd_3e1e79a3)
