<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Host a Website on Amazon S3

**Project Link:** [View Project](https://nextwork.ai/projects/70e2d059-31ab-5f67-8c58-f5edbd451140)

**Author:** Raghav Mathur

---

## Introducing Today's Project!

### Project overview

Websites are run by pictures and files. Hosting a website on Amazon S3 by uploading website content into S3 and then making it publicly accessible.

### Tools and concepts

Services used: AWS S3\
Concepts used: AWS S3 buckets, objects, bucket policy, public access, ACLs, object versioning, static hosting in S3

### Time, challenges, and wins

Time to complete: 1 hr. (approx.)

### ❤️ Thanks for doing this project!

I chose to do this project today because I wanted to learn AWS basics.

## How I Set Up an S3 Bucket

### What I did in this step

Setting up Amazon S3

### How long it took to create the bucket

Total time: 2 mins (approx.)

### Region selection

Region: Mumbai (ap-south-1)

### Understanding bucket name uniqueness

An S3 bucket name is globally unique. After creating a bucket, no other AWS account in the entire world can use the bucket's name unless deleted.

![How I Set Up an S3 Bucket](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/70e2d059-31ab-5f67-8c58-f5edbd451140_ba6d42ad)

## Upload Website Files to S3

### What I did in this step

Storing website files in the bucket.

### Files I uploaded

index.html and a project folder containing website files.

### How the files work together

Both files are necessary for this project as index.html  is used as the default starting page and the folder consists of the website assets that browser downloads.

![Upload Website Files to S3](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/70e2d059-31ab-5f67-8c58-f5edbd451140_a265af88)

## Static Website Hosting on S3

### What I did in this step

Configuring S3 bucket for static website hosting

### Understanding website hosting

Website hosting means storing website on a web server so it can be publically accessed.

### How I enabled website hosting

To enable website hosting with my S3 bucket edit the static website hosting settings on the bucket properties tab.

### Access Control Lists (ACLs)

An ACL is a set of rules that decides who can get access to a resource.

![Static Website Hosting on S3](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/70e2d059-31ab-5f67-8c58-f5edbd451140_c22c54c0)

## Bucket Endpoints

### Understanding bucket endpoint URLs

Once static website is enabled, S3 produces a bucket endpoint URL, which works like a general website link allowing access to the website and its contents.

### What I saw when I tested the endpoint

First visit leads to a Forbidden error due to object storage contents being private

![Bucket Endpoints](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/70e2d059-31ab-5f67-8c58-f5edbd451140_22ce4daf)

## Success!

### What I did in this step

Making bucket object's publically accessible.

### How I resolved the 403 error

403 Forbidden error is resolved by making objects publically accessible

### ✅ What were the key services and concepts you learnt in this project?

Services used: AWS S3\
Concepts used: AWS S3 buckets, objects, bucket policy, public access, ACLs, object versioning, static hosting in S3

### ✅ How long did it take you to complete this project?

Time to complete: 1 hr. (approx.)

### ❤️ Thanks for doing this project!

I chose to do this project today because I wanted to learn AWS basics.

![Success!](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/70e2d059-31ab-5f67-8c58-f5edbd451140_5d4474f9)

## Bucket Policies

### What I did in this extension

Setting up and testing bucket policy to stop people from deleting index.html file

### Understanding bucket policies

An alternative to ACLs are bucket policies, written in JSON and provides access to the objects stored in the bucket.

![Bucket Policies](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/70e2d059-31ab-5f67-8c58-f5edbd451140_sm2sm2sm)

### What my bucket policy does

Bucket policy denies anyone from deleting bucket objects (including bucket owner).
