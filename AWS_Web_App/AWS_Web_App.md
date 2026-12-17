<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Build a Three-Tier Web App

**Project Link:** [View Project](https://nextwork.ai/projects/f10f5983-0a15-5628-94b2-1cc37b19cb8c)

**Author:** vector

---

![](https://nextwork.ai/vector/uploads/f10f5983-0a15-5628-94b2-1cc37b19cb8c_2b3c4d5e)

## Designing a Three-Tier Web Application

### Project goals and learning objectives

Building a 3 tier web app

## Delivering the Website Through CloudFront

### Presentation tier architecture

For the presentation tier, Setting up a S3 bucket along with a CloudFront Distribution.

![Delivering the Website Through CloudFront](https://nextwork.ai/vector/uploads/f10f5983-0a15-5628-94b2-1cc37b19cb8c_3a4b5c6d)

### Accessing the delivered website

I accessed my delivered website by the access link given by S3 static hosting.

## Building Serverless Application Logic

### Logic tier architecture

For the logic tier, I will set up AWS Lambda function along with API Gateway.

![Building Serverless Application Logic](https://nextwork.ai/vector/uploads/f10f5983-0a15-5628-94b2-1cc37b19cb8c_6a7b8c9d)

### Retrieving data with Lambda

The Lambda function retrieves data from AWS DynamoDB using AWS SDK.

## Creating the DynamoDB Data Layer

### Data tier architecture

For the data tier, I will set up DynamoDB Table

### DynamoDB table design

The partition key for my DynamoDB table is userId.

![Creating the DynamoDB Data Layer](https://nextwork.ai/vector/uploads/f10f5983-0a15-5628-94b2-1cc37b19cb8c_u1v2w3x4)

## Connecting the Application Tiers

### Integration strategy

Wiring all three tier of the Web App together into one Application.

![Connecting the Application Tiers](https://nextwork.ai/vector/uploads/f10f5983-0a15-5628-94b2-1cc37b19cb8c_a112c3d5)

### Testing API responses

To test my API, I checked the API Gateway access link manually. It returned the requested data.

### Investigating missing user data

The API Gateway link is not yet updated in the script.js logic file.

### Diagnosing the CloudFront error

The error in my distributed site was because script.js didnt have access to the prod API yet.

### Updating the website script

To resolve the error, I updated script.js by adding my API link.

## Troubleshooting and Validating the Full Web App

### End-to-end validation plan

Validating Web App.

![Troubleshooting and Validating the Full Web App](https://nextwork.ai/vector/uploads/f10f5983-0a15-5628-94b2-1cc37b19cb8c_a1b2c3d5)

### Diagnosing the browser error

I ran into a second error after updating script.js your API Gateway is not configured to allow requests from your S3 URL.

### Resolving CORS in the API

To resolve the CORS error, I enabled CORS in the API Gateway, with my S3 bucket link as endpoint, allowing the Gateway to receive requests from the presentation layer.

![Troubleshooting and Validating the Full Web App](https://nextwork.ai/vector/uploads/f10f5983-0a15-5628-94b2-1cc37b19cb8c_1qthryj2)

### Updating Lambda for CORS

I also updated my Lambda function because. API Gateway is configured to send the API requests via proxy method, this would now include the CORS header.

### Verifying the completed connection

I verified the fixed connection between API Gateway and CloudFront by using the web app to fetch data.

## Reflecting on the Serverless Build

### Services and concepts learned

Services I used were AWS DynamoDB, AWS Lambda, API Gateway, S3.

### Project experience and challenges

Time: 45 mins (approx.)

### Learning reflection

I chose to do this project today because I wanted to learn how to build web apps.
