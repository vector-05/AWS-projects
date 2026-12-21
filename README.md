# AWS Projects — Hands-On Cloud & System Design

A collection of hands-on AWS architecture labs, implementation write-ups, and documentation built through the [NextWork](https://nextwork.ai) curriculum. All labs are provisioned and tested in `ap-south-1` (Mumbai) and torn down after completion.

---

## Repository Structure

```text
AWS-projects/
├── AWS_Begineer/
│   ├── AWS_IAM.md
│   └── AWS_S3_website.md
├── AWS_DB/
│   ├── AWS_DB_Aurora.md
│   ├── AWS_DB_Aurora_WebApp.md
│   ├── AWS_DynamoDB.md
│   └── AWS_DynamoDB_Query.md
├── AWS_EKS/
│   ├── AWS_EKS.md
│   ├── AWS_EKS_DEPLOYMENT.md
│   ├── AWS_EKS_DEPLOYED_BACKEND.md
│   └── AWS_K8s_MANIFESTS.md
├── AWS_VPC/
│   ├── AWS_VPC.md
│   ├── VPC_Connectivity_Test.md
│   ├── VPC_Endpoints.md
│   ├── VPC_FlowLogs.md
│   ├── VPC_Peering.md
│   ├── VPC_Private_Subnet.md
│   ├── VPC_Resources.md
│   ├── VPC_S3_Access.md
│   └── VPC_Traffic_Flow_and_Security.md
├── AWS_Web_App/
│   ├── AWS_Fetch_Data_With_Lambda.md
│   ├── AWS_Lambda_APIGateway.md
│   └── AWS_Web_App.md
└── README.md
```

---

## Series Overview & Repo Guide

### 1. AWS Foundations (`AWS_Begineer/`)
Core AWS identity, permissions, and static storage fundamentals.

| File | Project | Summary |
| :--- | :--- | :--- |
| [`AWS_IAM.md`](AWS_Begineer/AWS_IAM.md) | AWS IAM Cloud Security | Configuring IAM users, groups, roles, and least-privilege access policies. |
| [`AWS_S3_website.md`](AWS_Begineer/AWS_S3_website.md) | S3 Static Website Hosting | Hosting static web assets on Amazon S3 with public read access and website endpoint configuration. |

### 2. AWS Database Architectures (`AWS_DB/`)
Hands-on comparison of relational (Aurora PostgreSQL) and NoSQL (DynamoDB) databases, covering provisioning, authentication, data modeling, and transactions.

| File | Project | Summary |
| :--- | :--- | :--- |
| [`AWS_DB_Aurora.md`](AWS_DB/AWS_DB_Aurora.md) | Amazon Aurora (PostgreSQL) & EC2 | Provisioned an Aurora Serverless v2 cluster, configured VPC security groups, and connected an EC2 instance using passwordless IAM database authentication. |
| [`AWS_DB_Aurora_WebApp.md`](AWS_DB/AWS_DB_Aurora_WebApp.md) | Full-Stack Web App on Aurora | Deployed a Python Flask app on EC2 using `boto3` and `psycopg2` to generate temporary 15-minute IAM auth tokens, enforce TLS, and persist records in Aurora. |
| [`AWS_DynamoDB.md`](AWS_DB/AWS_DynamoDB.md) | Data Modeling & Batch Ingestion | Designed provisioned-capacity NoSQL tables (1 RCU / 1 WCU), worked with schema-flexible items, and batch-loaded JSON datasets via AWS CLIv2. |
| [`AWS_DynamoDB_Query.md`](AWS_DB/AWS_DynamoDB_Query.md) | Querying & ACID Transactions | Explored partition/sort key access patterns, projection expressions, queries vs. scans, and multi-table atomic updates with `transact-write-items`. |

### 3. AWS VPC Networking (`AWS_VPC/`)
A 9-part deep dive into virtual private cloud networking, isolation, routing, private connectivity, and traffic inspection.

| File | Project | Summary |
| :--- | :--- | :--- |
| [`AWS_VPC.md`](AWS_VPC/AWS_VPC.md) | Build a Virtual Private Cloud | Core VPC setup with custom CIDR blocks, public subnets, and Internet Gateway routing. |
| [`VPC_Traffic_Flow_and_Security.md`](AWS_VPC/VPC_Traffic_Flow_and_Security.md) | Traffic Flow & Security | Configuring route tables, security groups, and network ACLs (NACLs) to control inbound/outbound traffic. |
| [`VPC_Private_Subnet.md`](AWS_VPC/VPC_Private_Subnet.md) | Creating a Private Subnet | Isolating backend resources in a private subnet with separated routing. |
| [`VPC_Resources.md`](AWS_VPC/VPC_Resources.md) | Launching VPC Resources | Deploying EC2 instances across public and private subnets and verifying placement. |
| [`VPC_Connectivity_Test.md`](AWS_VPC/VPC_Connectivity_Test.md) | Testing VPC Connectivity | Validating reachability between instances and verifying internet/subnet isolation. |
| [`VPC_FlowLogs.md`](AWS_VPC/VPC_FlowLogs.md) | VPC Flow Logs | Capturing and analyzing IP traffic metadata for monitoring and troubleshooting. |
| [`VPC_Peering.md`](AWS_VPC/VPC_Peering.md) | VPC Peering | Connecting two separate VPCs privately with updated route tables for cross-VPC communication. |
| [`VPC_S3_Access.md`](AWS_VPC/VPC_S3_Access.md) | Accessing S3 from a VPC | Setting up private, controlled access to Amazon S3 from inside a VPC. |
| [`VPC_Endpoints.md`](AWS_VPC/VPC_Endpoints.md) | VPC Endpoints | Routing traffic privately to AWS services over the AWS backbone without traversing the public internet. |

### 4. Serverless Three-Tier Web App (`AWS_Web_App/`)
End-to-end serverless three-tier architecture (`CloudMesh-3`) connecting a static frontend, REST API + compute logic, and a NoSQL database.

| File | Project | Summary |
| :--- | :--- | :--- |
| [`AWS_Lambda_APIGateway.md`](AWS_Web_App/AWS_Lambda_APIGateway.md) | APIs with Lambda + API Gateway | Built a REST API deployed to a `prod` stage with a `/users` `GET` resource, API documentation, and Lambda proxy integration. |
| [`AWS_Fetch_Data_With_Lambda.md`](AWS_Web_App/AWS_Fetch_Data_With_Lambda.md) | Fetch Data with AWS Lambda | Provisioned the `UserData` DynamoDB table (`userId` partition key), queried items via AWS SDK v3, and scoped IAM down to a least-privilege `dynamodb:GetItem` inline policy. |
| [`AWS_Web_App.md`](AWS_Web_App/AWS_Web_App.md) | Build a Three-Tier Web App | Wired the S3 static frontend (`index.html`, `style.css`, `script.js`), API Gateway, Lambda, and DynamoDB together, resolving caching and CORS across both API Gateway and Lambda. |

*(Note: CloudFront setup from the presentation tier was intentionally bypassed due to account verification, so S3 static website hosting serves the frontend directly.)*

### 5. Kubernetes with AWS EKS (`AWS_EKS/`)
A 4-part containerization and orchestration series covering EKS cluster provisioning, Docker/ECR packaging, Kubernetes YAML manifests, and backend deployment.

| File | Project | Summary |
| :--- | :--- | :--- |
| [`AWS_EKS.md`](AWS_EKS/AWS_EKS.md) | Launch a Kubernetes Cluster | Provisioned an EKS cluster (`nextwork-eks-cluster`, v1.33) and 3-node `t3.micro` managed node group via `eksctl` and CloudFormation, configured IAM access entries, and verified node self-healing. |
| [`AWS_EKS_DEPLOYMENT.md`](AWS_EKS/AWS_EKS_DEPLOYMENT.md) | Set Up Kubernetes Deployment | Cloned and containerized the Flask backend (`nextwork-flask-backend`) using Docker, resolved `ec2-user` Docker permissions, and pushed the image to Amazon ECR. |
| [`AWS_K8s_MANIFESTS.md`](AWS_EKS/AWS_K8s_MANIFESTS.md) | Create Kubernetes Manifests | Authored and annotated declarative `Deployment` (3 replicas) and `NodePort` `Service` YAML manifests defining container images, labels, and port 8080 routing. |
| [`AWS_EKS_DEPLOYED_BACKEND.md`](AWS_EKS/AWS_EKS_DEPLOYED_BACKEND.md) | Deploy Backend with Kubernetes | Applied manifests with `kubectl`, configured IAM access policies for EKS console visibility, and verified Pod lifecycle events (`Scheduled`, `Pulling`, `Pulled`, `Created`, `Started`). |