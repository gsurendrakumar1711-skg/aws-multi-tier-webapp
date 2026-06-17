# AWS Multi-Tier Web Application Architecture

## Project Overview

This project demonstrates the design and deployment flow of a scalable, secure, and highly available multi-tier web application architecture on AWS.

The architecture follows industry-standard cloud practices by separating infrastructure into web, application, and database layers inside a custom VPC.

---

# Architecture Diagram

![Architecture](architecture-diagram.png)

---

# AWS Services Used

## Networking
- Amazon VPC
- Public and Private Subnets
- Route Tables
- Internet Gateway
- NAT Gateway

## Compute
- Amazon EC2
- Bastion Host
- Auto Scaling Group

## Load Balancing
- Application Load Balancer (ALB)

## Database
- Amazon RDS (MySQL)

## Security
- IAM
- Security Groups

---

# Architecture Flow

User Request  
↓  
Application Load Balancer  
↓  
EC2 Web/Application Servers  
↓  
Amazon RDS Database

---

# Key Features

- High Availability Architecture
- Multi-AZ Deployment
- Auto Scaling
- Secure Private Networking
- Application Load Balancing
- Database Isolation
- Fault Tolerance
- Secure Bastion Access

---

# Deployment Steps

## Step 1: VPC Setup
- Created custom VPC
- Configured public/private subnets
- Attached Internet Gateway
- Configured route tables

## Step 2: EC2 Deployment
- Created Bastion Host
- Launched EC2 instances
- Installed Apache Web Server

## Step 3: Application Load Balancer
- Created ALB
- Attached target groups
- Configured health checks

## Step 4: Database Setup
- Created Amazon RDS
- Enabled Multi-AZ deployment
- Configured DB security groups

## Step 5: Security Configuration
- Configured Security Groups
- Restricted database access
- Allowed traffic only through ALB

## Step 6: Auto Scaling
- Configured launch template
- Enabled dynamic scaling policies

---

# Future Improvements

- CI/CD using Jenkins
- Docker Containerization
- Terraform Infrastructure as Code
- Kubernetes using EKS

---

# Outcome

Successfully designed a production-style AWS multi-tier architecture with scalability, security, and high availability principles.
## Architecture Diagram

![AWS Multi Tier Architecture](architecture-diagram.png)