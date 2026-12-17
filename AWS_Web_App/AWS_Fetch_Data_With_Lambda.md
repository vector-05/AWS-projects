<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Fetch Data with AWS Lambda

**Project Link:** [View Project](https://nextwork.ai/projects/465096ce-f136-53fb-8a99-ebab7c406cd9)

**Author:** vector

---

## Introducing Today's Project!

Setting up DynamoDB table for the three tier web app.

### ✍️ What are we doing in this step?

Setting up DynamoDB.

### Tools and concepts

Services I used were AWS DynamoDB, AWS Lambda. Key concepts I learnt include Lambda functions, dynamodb tables, associated roles and access and security policies and lambda testing.

### Project reflection

Time: 45 mins (approx.)

I chose to do this project today because I wanted to learn how to build web apps in AWS.

## Project Setup

Setup the Users Table in DynamoDB.

### ✍️ What are we doing in this step?

Adding sample data to Users table in DynamoDB

This item represents a user with...\
A userId of 1\
A name of Test User, and\
An email of test@example.com

### ✍️ What are we doing in this step?

Creating the Lambda Function

![Project Setup](https://nextwork.ai/vector/uploads/465096ce-f136-53fb-8a99-ebab7c406cd9_a112c3d5)

### AWS Lambda

AWS Lambda is a service that lets you run code without needing to manage any computers/servers - Lambda will manage them for you.

## AWS Lambda Function

The execution role makes sure the function only has the permissions it needs to do its job, minimizing the potential for security vulnerabilities.

### ✍️ What are we doing in this step?

Implementing Lambda function logic

The first half of the code uses the AWS SDK for JavaScript to interact with DynamoDB.

It takes a userId as input, grabs the corresponding data from the UserData table, and returns it to you.

The second half of the code (i.e. beginning with try {) handles potential errors during the database operation, so you get a tailored error message that tells you what went wrong.

The AWS Software Development Kit (SDK) is a set of tools that let developers build apps that interact with AWS.

![AWS Lambda Function](https://nextwork.ai/vector/uploads/465096ce-f136-53fb-8a99-ebab7c406cd9_a1b2c3d5)

### ✍️ What are we doing in this step?

Testing Lambda function.

## Function Testing

The Test tab is your playground for running your Lambda function.

In a function test, you can send fake events to your function to see how it would react.

Even though we created an execution role for our Lambda function, we haven't given it explicit permission to access our DynamoDB table. This means DynamoDB is currently blocking off our Lambda function from reading the table's items!

### ✍️ What are we doing in this step?

Granting DynamoDB access to AWS Lambda role.

### 🤔 Which policy should you pick?

Policy: AWSDynamoDBReadOnlyAccess\
Because Lambda function only reads from the table.

![Function Testing](https://nextwork.ai/vector/uploads/465096ce-f136-53fb-8a99-ebab7c406cd9_u1v2w3x4)

## Function Permissions

To resolve the AccessDenied error I reviewed the error message to identify exactly which permissions the Lambda function lacks.

AWSLambdaDynamoDBExecutionRole gives your Lambda function the permissions to see a DynamoDB stream i.e. a live news feed of changes to your tables (like new, updated, or deleted items) in the last 24 hours.

AWSLambdaInvocation-DynamoDB is used to automatically trigger your Lambda functions in response to events captured in DynamoDB stream. You'd use this in apps where you need immediate action based on data changes - for example, if a user should get a notification when they add a new product to their in-app shopping cart.

AmazonDynamoDBReadOnlyAccess was the right choice because our lambda function only reads data from table.

### ✍️ What are we doing in this step?

Retesting Lambda Function.

![Function Permissions](https://nextwork.ai/vector/uploads/465096ce-f136-53fb-8a99-ebab7c406cd9_3ethryj2)

## Final Testing and Reflection

The result was successful because Lambda role had access to DynamoDB

Web apps are a popular use case of using Lambda and DynamoDB. For example, serverless, auto-scaling web backends that eliminate server management and scale automatically with traffic

![Final Testing and Reflection](https://nextwork.ai/vector/uploads/465096ce-f136-53fb-8a99-ebab7c406cd9_p9thryj2)

## Enahancing Security

While AmazonDynamoDBReadOnlyAccess grants read-only access to all your DynamoDB tables, an inline policy allows for more granular control. In this case, we only want our Lambda function to access the UserData table, so an inline policy is more secure.

To create the permission policy, I used inline policy creator method because it allows for more granular control over access policies.

When updating a Lambda funciton's permission policies, I validated that my Lambda function still works by using the test console.

![Enahancing Security](https://nextwork.ai/vector/uploads/465096ce-f136-53fb-8a99-ebab7c406cd9_1qthryj2)
