<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Connect a Web App with Aurora

**Project Link:** [View Project](https://nextwork.ai/projects/921d7b78-ffa4-5e41-a5b5-aed76c78efad)

**Author:** Raghav Mathur

---

![](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/921d7b78-ffa4-5e41-a5b5-aed76c78efad_1709b26b)

## Introducing Today's Project!

### ✍️ What are we here to do today?

Connecting a Web APP with Aurora DB.

### ✍️ What are we doing in this step?

Setting up IAM user.

### ✍️ What are we doing in this step?

Launching EC2 instance.

### ✍️ What are we doing in this step?

Creating Aurora DataBase.

### ✍️ What are you doing in this step?

Creating the web app to host on EC2 and connect with Aurora DB

### What is Amazon Aurora?

Amazon Aurora is a fast, fully managed relational database built specifically for the cloud by AWS.

### How I used Amazon Aurora in this project

In today's project, I used Amazon Aurora to connect a web app hosted on an EC2 instance

### One thing I didn't expect in this project was...

One thing I didn't expect in this project was...

### This project took me...

Time: 1 hr (approx.)

### ❤️ Thanks for doing this project!

I chose to do this project today because I want to learn AWS DataBases.

## Creating a Web App

![Creating a Web App](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/921d7b78-ffa4-5e41-a5b5-aed76c78efad_b7999168)

To connect to my EC2 instance, I had to create an IAM role with Aurora Instance Connect enabled for EC2 instances. Then I attached that role to the EC2 instance. Then I conencted the DB using the instance connect service.

To help me create my web app, I first connected aurora DB, then installed python, flask, pycopgy2\_binary and boto3 to create and run the web app.

### ✍️ What are we doing in this step?

Accessing Web App via terminal

## Connecting my Web App to Aurora

I set up my EC2 instance's connection details to my database using IAM DB authentication

![Connecting my Web App to Aurora](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/921d7b78-ffa4-5e41-a5b5-aed76c78efad_1709b25b)

## My Web App Upgrade

Instead of serving a static HTML page or hardcoding static database credentials into a config file, I upgraded the web app to a dynamic Python Flask application (app.py) connected to Amazon Aurora PostgreSQL. On each request, the app dynamically generates a temporary 15-minute IAM authentication token via boto3, establishes an encrypted TLS (sslmode=require) connection using psycopg2, automatically initializes the Employees table if needed, and handles both POST form submissions (INSERT) and live GET queries (SELECT) to persist and render records in real time.

### ✍️ What are we doing in this step?

Checking services

![My Web App Upgrade](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/921d7b78-ffa4-5e41-a5b5-aed76c78efad_2709b25b)

## Testing my Web App

I verified the database updates at two levels: first through the application UI by submitting employee names and addresses in the browser form and confirming they rendered back from Aurora in the HTML table, and second by connecting directly to the sample database on the Aurora cluster from the EC2 terminal via psql using an IAM authentication token and running SELECT \* FROM Employees; to confirm the records persisted directly in the table.

![Testing my Web App](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/921d7b78-ffa4-5e41-a5b5-aed76c78efad_1409z22b)
