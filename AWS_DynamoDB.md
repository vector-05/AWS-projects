<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Load Data into DynamoDB

**Project Link:** [View Project](https://nextwork.ai/projects/8bd82466-f5ee-569e-9125-2c4c6ce7a07f)

**Author:** Raghav Mathur

---

## Introducing Today's Project!

### ✍️ What are we here to do today?

Loading data into dynamo DB.

### ✍️ What are we doing in this step?

Creating DynamoDB table from scratch.

### What is Amazon DynamoDB?

Amazon DynamoDB is a fast, serverless database service that stores data as key-value pairs.

### How I used Amazon DynamoDB in this project

In today's project, I used Amazon DynamoDB to create tables and load data in them.

### One thing I didn't expect in this project was...

One thing I didn't expect in this project is...

### This project took me...

Time: 30 mins (approx.)

## Create a DynamoDB table

DynamoDB tables organises data using tables, items and attributes.

### ✍️ What are we doing in this step?

Creating DynamoDB tables using AWS CLIv2

In DynamoDB, an attribute is like a piece of data about an item.

![Create a DynamoDB table](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/8bd82466-f5ee-569e-9125-2c4c6ce7a07f_a3cefee0)

## Read and Write Capacity

Read capacity units (RCUs) and write capacity units (WCUs) are a way to measure how many read/write engines are required by dynamoDB to maintain read/write throughtput.

Amazon DynamoDB's Free Tier covers 25 RCUs and WCU. I turned off auto scaling because it can lead to over charging on the free tier credits if any table heavily auto-scales.

![Read and Write Capacity](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/8bd82466-f5ee-569e-9125-2c4c6ce7a07f_ef47dd8f)

## Using CLI and CloudShell

AWS CloudShell is shell in your AWS Management Console, which means it's a space for you to run code! The awesome thing about AWS CloudShell is that it already has AWS CLI pre-installed.

AWS CloudShell CLI (Command Line Interface) is a software that lets you create, delete and update AWS resources with commands instead of clicking through your console.

I ran a CLI command in AWS CloudShell that created DynamoDB tables.

### ✍️ What are we doing in this step?

Loading data into DynamoDB tables

![Using CLI and CloudShell](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/8bd82466-f5ee-569e-9125-2c4c6ce7a07f_81e0258b)

## Loading Data with CLI

I ran a CLI command in AWS CloudShell that unloaded the data onto dynamoDB tables.

![Loading Data with CLI](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/8bd82466-f5ee-569e-9125-2c4c6ce7a07f_791c600b)

## Observing Item Attributes

![Observing Item Attributes](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/8bd82466-f5ee-569e-9125-2c4c6ce7a07f_b481c731)

I checked a ContentCatalog item, which had the following attributes: Id, ContentType, Project, Difficulty, Price, ProjectCategory, Published, Title, URL

I checked another ContentCatalog item, which had a different set of attributes.

![Observing Item Attributes](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/8bd82466-f5ee-569e-9125-2c4c6ce7a07f_9078b333)

## Benefits of DynamoDB

A benefit of DynamoDB over relational databases is flexibility, because every item having their own unique set of attributes is a huge advantage when items in a table could look different from each other. For example, e-commerce sites and shopping carts need to store different types of products with different attributes in the same place.

DynamoDB tables can use partition keys to split up a table and quickly find the items they're looking for. Relational databases have to scan through the entire table to find data, which can slow down performance.

![Benefits of DynamoDB](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/8bd82466-f5ee-569e-9125-2c4c6ce7a07f_b481c730)

### ✍️ What do you think this table is displaying?

I think this table displays the contents available on the nextwork website as a catalog
