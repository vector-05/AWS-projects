<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# APIs with Lambda + API Gateway

**Project Link:** [View Project](https://nextwork.ai/projects/2af91800-3f42-5fc1-b405-c5069180c0df)

**Author:** vector

---

## Introducing Today's Project!

Setting up APIs using AWS Lambda with an API Gateway for the three tier web app.

### ✍️ What are we doing in this step?

Creating a Lambda function

### Tools and concepts

Services I used were AWS Lambda, AWS API Gateway. Key concepts I learnt include Lambda functions, API design and setup, API documentation, methods and integrations.

### Project reflection

Time: 45 mins (approx.)

I chose to do this project today because I wanted to learn building web apps in AWS.

## Lambda functions

AWS Lambda is a service that lets you run code without needing to manage any computers/servers - Lambda will manage them for you.

This code sets up a Lambda function that retrieves data from a DynamoDB table.

It looks for specific user data based on a 'userId' and returns that data. If there's an error e.g. the userId doesn't exist in the database, it returns an error message.

### ✍️ What are we doing in this step?

Setting up API Gateway

![Lambda functions](https://nextwork.ai/vector/uploads/2af91800-3f42-5fc1-b405-c5069180c0df_a1b2c3d5)

## API Gateway

A REST API (Representational State Transfer) is type of API that uses HTTP methods to interact with resources.

Amazon API Gateway is an AWS service that makes it easy for developers to create, publish, maintain, monitor, and secure APIs at any scale.

It manages incoming traffic, directing them to the correct services, and makes sure only authorized requests get through.

API Gateway acts as the "front door" to our Lambda function. It receives requests and then forwards them to Lambda functions for processing.

Lambda processes the request, then sends the response through the API Gateway back to the user.

![API Gateway](https://nextwork.ai/vector/uploads/2af91800-3f42-5fc1-b405-c5069180c0df_m3n4o5p6)

### ✍️ What are we doing in this step?

Setting up API Resource.

## API Resources and Methods

API resources are individual endpoints within your API that handle different parts of its functionality.

![API Resources and Methods](https://nextwork.ai/vector/uploads/2af91800-3f42-5fc1-b405-c5069180c0df_u1v2w3x4)

### ✍️ What are we doing in this step?

Setting up API Method.

API methods define the actions you can perform on a resource. They are based on standard HTTP methods, which are different commands that let you interact with data over the internet.

I created a GET method for this API.

### ✍️ What are we doing in this step?

Deploying the API

![API Resources and Methods](https://nextwork.ai/vector/uploads/2af91800-3f42-5fc1-b405-c5069180c0df_c9d0e1f2)

## API Deployment

In API Gateway, a stage is a snapshot of your API at a specific point in time.

API Gateway lets you deploy different versions of your API to different stages. This way, you can easily control who accesses what version of your API and when.

Usually, developers work on new features or changes in a development stage of the API, test new features in the testing stage, then deploy in in the production stage.

Production is the live environment where your API is fully working, and there is live traffic and real users using the API too.

The invoke URL is the URL where your API can be used.

In real world scenarios, developers use the prod stage's invoke URL into their live application's code, so users are using the live/production version of the API.

![API Deployment](https://nextwork.ai/vector/uploads/2af91800-3f42-5fc1-b405-c5069180c0df_3ethryj2)

## API Documentation

For my project's extension, I am writing API documentation because Good documentation is crucial for developers to understand how to use the API correctly and efficiently. You can do this in APIs Documentation Tab.

My published and downloaded documentation showed me the information related to my API

![API Documentation](https://nextwork.ai/vector/uploads/2af91800-3f42-5fc1-b405-c5069180c0df_z9a0b1c2)
