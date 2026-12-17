<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Query Data with DynamoDB

**Project Link:** [View Project](https://nextwork.ai/projects/0001cf4c-8256-52ae-b09c-6e99ed36462f)

**Author:** Raghav Mathur

---

## Introducing Today's Project!

### ✍️ What are we here to do today?

Querying Data in DynamoDB

### ✍️ What are we doing in this step?

Setting up DynamoDB tables.

### ✍️ What are we doing in this step?

Loding Data in tables.

### ✍️ What are we doing in this step?

Running query using console.

### ✍️ What do you think this table is displaying?

This table is storing comments left on posts in the NextWork community.

### What is Amazon DynamoDB?

Amazon DynamoDB is a fast, fully managed NoSQL database from AWS designed to store and get data quickly.

### How I used Amazon DynamoDB in this project

In today's project, I used Amazon DynamoDB to query data in tables

### One thing I didn't expect in this project was...

One thing I didn't expect in this project is...

### This project took me...

Time: 30 mins (approx.)

## Querying DynamoDB Tables

A partition key is a particular attribute in a table that has a value for every item in the table. This allows us to fetch items using their partition key.

A sort key is secondary partition key (though not required by default) that can form a unique query constraint on the table with the partition key, in case partition key can have same value for multiple items.

![Querying DynamoDB Tables](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/0001cf4c-8256-52ae-b09c-6e99ed36462f_d105b0b0)

## Limits of Using DynamoDB

I ran into an error when I queried for custom filter because ID (partition key) is required for a query.

Insights we could extract from our Comment table includes... Insights we can't easily extract from the Comment table includes...

### ✍️ What are we doing in this step?

Running DynamoDB queries via AWS CLIv2

### ✍️ Before read the explanation for this query, what do you think it'll return?

This command is just like the get-item command we ran before, We're adding extra query options that tells DynamoDB exactly how we want it to get the item

![Limits of Using DynamoDB](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/0001cf4c-8256-52ae-b09c-6e99ed36462f_cb3e260c)

## Running Queries with CLI

A query I ran in CloudShell was querying data with query options.

Query options I could add to my query are \
\--consistent-read : you want a strongly consistent read.\
\--projection-expression: you only want to know some of the item's attributes.\
\--return-consumed-capacity : you want to know how much capacity was consumed by the request.

### ✍️ What are we doing in this step?

Setting up transactions

![Running Queries with CLI](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/0001cf4c-8256-52ae-b09c-6e99ed36462f_18379f04)

### ✍️ How are your DynamoDB tables related?

My DynamoDB tables are related to each other.

![Running Queries with CLI](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/0001cf4c-8256-52ae-b09c-6e99ed36462f_733d9399)

## Transactions

A transaction is a group of operations to be performed on table(s) that all either succed or none of the efffects take place if even one of the operation fails.

I ran a transaction using AWS CLIv2.

![Transactions](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/0001cf4c-8256-52ae-b09c-6e99ed36462f_2f65f83e)
