<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Cloud Security with AWS IAM

**Project Link:** [View Project](https://nextwork.ai/projects/51a5fd24-7458-58a6-8653-9b90119a0e4a)

**Author:** Raghav Mathur

---

## Introducing Today's Project!

### Project overview

In this project I work on Identity and Access Management (IAM) in AWS to control authentication and authorization of multiple roles.

### Tools and concepts

Services Used: AWS EC2, AWS IAM\
Concepts: EC2 Instances, IAM policies, IAM users & user groups.

### Project reflection

Time: 1 hr (approx.)

### ❤️ Thanks for doing this project!

I chose to do this project today because I wanted to learn AWS basics.

## Tags

### What I did in this step

Launching EC2 instances

### Understanding tags

Tags are like labels that can be attached to AWS resources for organization. Tagging helps us with identifying all resources with the same tag at once.

### My tag configuration

Tags used: Env\
Values: prod/dev

![Tags](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/51a5fd24-7458-58a6-8653-9b90119a0e4a_2e0e5a5d)

## IAM Policies

### What I did in this step

Using AWS IAM to manage access to EC2 instances.

### Understanding IAM policies

An IAM policy is a rule for who can do what with AWS resources. It's all about giving permissions to IAM users, groups, or roles, saying what they can or can't do on certain resources, and when those rules kick in.

### The policy I set up

Policy setup using JSON

### Policy effect

This policy allows actions like starting, stopping, and describing EC2 instances for instances tagged with "Env = development" while denying the ability to create or delete tags for all instances.

### Understanding Effect, Action, and Resource

Effect:\
‍This can have two values - either Allow or Deny - to indicate whether the policy allows or denies a certain action. Deny has priority. Looking at the first statement, "Effect": "Allow" means this statement is trying to allow for an action.

‍Action:\
‍A list of the actions that the policy allows or denies. In this case, "Action": "ec2:\*" means all actions that you could possibly take on EC2 instances are allowed. Woohoo!

‍Resource:\
‍Which resources does this policy apply to? Specifying "\*" means all resources within the defined scope

## My JSON Policy

![My JSON Policy](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/51a5fd24-7458-58a6-8653-9b90119a0e4a_1c864649)

## Account Alias

### What I did in this step

Simplifying user login to AWS account using an Account Alias.

### Understanding account aliases

An Account Alias is a friendly name for AWS account that you can be used instead of account ID to sign in to the AWS Management Console.

### Setting up my account alias

Time to create Account Alias: about 1 min

![Account Alias](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/51a5fd24-7458-58a6-8653-9b90119a0e4a_0eb4439b)

## IAM Users and User Groups

### What I did in this step

Setting up IAM groups and users.

### Understanding user groups

An IAM user group is a collection/folder of IAM users. It allows managing permissions for all the users in the group at the same time by attaching policies to the group rather than individual users.

### Attaching policies to user groups

Attaching the newly created policy to the user group subjects all users in the group to that policy rather than having to individually assign that policy to each user separately.

### Understanding IAM users

IAM users are the people that get access to resources/AWS account.

## Logging in as an IAM User

### Sharing sign-in details

Sharing User sign-in details can be done via mail or copying the credentials.

### Observations from the IAM user dashboard

The new user already has certain services/actions denied.

![Logging in as an IAM User](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/51a5fd24-7458-58a6-8653-9b90119a0e4a_6f2ab446)

## Testing IAM Policies

### What I did in this step

Testing new user's IAM access.

### Testing policy actions

Tested JSON policy by stopping EC2 instances from new user account.

### Stopping the production instance

The new user is unable to stop the production instance due to authorization by policy.

![Testing IAM Policies](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/51a5fd24-7458-58a6-8653-9b90119a0e4a_0e7a9d6a)

### Stopping the development instance

Stopping prod instance resulted in error due to policy authorization. Stopping dev instance resulted in success.

![Testing IAM Policies](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/51a5fd24-7458-58a6-8653-9b90119a0e4a_1811801c)

## IAM Policy Simulator

Using IAM Policy Simulator to validate policies without affecting actual AWS resources

### Understanding the IAM Policy Simulator

IAM Policy Simulator allows validating policies without affecting actual AWS resources

### How I used the simulator

The simulation result for StopInstance was initially Denied as the simulation covered all instances.\
Mentioning the development tag specifically leads to allowed.

![IAM Policy Simulator](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/51a5fd24-7458-58a6-8653-9b90119a0e4a_069d8a621)
