# AWS CloudFormation VPC + EC2 Lab

## Overview
This project demonstrates how to deploy AWS infrastructure using AWS CloudFormation. The template automatically provisions a Virtual Private Cloud (VPC), networking components, a security group, and an EC2 instance.

This lab demonstrates Infrastructure as Code (IaC) using AWS CloudFormation.

---

## AWS Services Used

- Amazon VPC
- Amazon EC2
- AWS CloudFormation
- Security Groups
- Internet Gateway
- Route Tables

---

## Architecture

The CloudFormation template deploys:

- VPC (10.0.0.0/16)
- Public Subnet
- Internet Gateway
- Route Table with internet route
- Security Group allowing SSH (22) and HTTP (80)
- EC2 instance (t2.micro)

---

## Deployment Steps

1. Write a CloudFormation template in YAML.
2. Upload the template in AWS CloudFormation.
3. Create a stack named `cloudformation-vpc-ec2-lab`.
4. AWS automatically provisions the infrastructure.
5. Verify resources in the AWS Console.

---

## Screenshots

### CloudFormation Stack Created
![Stack Created](images/05-cloudformation-stack-created.png)

### CloudFormation Resources
![Resources](images/06-cloudformation-resources-tab.png)

### VPC Created
![VPC](images/07-vpc-created.png)

### Security Group Rules
![Security Group](images/08-security-group-inbound-rules.png)

### EC2 Instance Running
![EC2 Instance](images/09-ec2-instance-running.png)

---

## Cleanup

After completing the lab, the CloudFormation stack was deleted to prevent unnecessary AWS charges.