# Task-4
# Terraform Strapi Deployment – What I Did and How to Run It

This document explains, in simple language, what infrastructure I created using Terraform, why each part exists, and how to run the project from start to finish. This can be used as a **record of work**, **learning notes**, or **interview/project documentation**.

---

## 1. Goal of This Project

The goal was to deploy a **Strapi application** on AWS using **Terraform**, following real-world cloud practices:

* EC2 instance runs in a **private subnet**
* Internet access for updates and Docker images via **NAT Gateway**
* Application access via **Application Load Balancer (ALB)** in a public subnet
* **Security Groups** control traffic
* **user_data** automatically installs Docker and runs Strapi
* Environment-specific values are managed using **terraform.tfvars**

---

## 2. High-Level Architecture

Internet users access the application through a **Load Balancer**. The load balancer forwards traffic to a **private EC2 instance** where Strapi runs inside Docker. The EC2 instance accesses the internet (for Docker image pull, updates, etc.) using a **NAT Gateway**.

Flow:

Internet → ALB (public subnet) → EC2 (private subnet) → NAT Gateway → Internet

---

## 3. Project Folder Structure

The project is organized using **Terraform modules**, which keeps the code clean and reusable.

* Root folder controls how everything connects
* Each module handles one responsibility (network, security, EC2, ALB)

---

## 4. Provider Configuration (provider.tf)

This file tells Terraform:

* Which cloud provider to use (AWS)
* Which region to deploy resources in

Terraform uses this configuration to communicate with AWS APIs.

---

## 5. Variables and Environment Management

### variables.tf

All configurable values are declared here, such as:

* AWS region
* VPC CIDR
* Subnet CIDRs
* Instance type
* AMI ID
* SSH key name
* Strapi port

This makes the code reusable across environments.

### terraform.tfvars

This file provides **actual values** for the variables, for example:

* ap-south-1 region
* t3.micro instance (free tier)
* CIDR blocks for public and private subnets

Changing environments (dev/stage/prod) only requires changing this file.

---

## 6. Network Module (VPC, Subnets, NAT)

The network module creates the base infrastructure:

### VPC

* Provides an isolated network for resources
* Enables DNS so services can communicate properly

### Public Subnets

* Used by the Load Balancer
* Have direct access to the Internet Gateway

### Private Subnets

* Used by the EC2 instance
* No direct internet access

### Internet Gateway

* Allows public resources to reach the internet

### NAT Gateway

* Allows **private EC2** to access the internet securely
* Required for Docker image pulls and system updates

---

## 7. Security Groups Module

Security Groups act like **firewalls**.

### ALB Security Group

* Allows HTTP (port 80) from anywhere
* Allows outbound traffic to EC2

### EC2 Security Group

* Allows Strapi traffic only from the ALB
* Allows SSH access only from my IP
* Allows outbound traffic to the internet

This ensures the EC2 instance is **not publicly exposed**.

---

## 8. EC2 Module (Private Instance)

The EC2 module launches a **free-tier eligible instance**:

* Runs inside a private subnet
* Has no public IP
* Uses an SSH key for login
* Uses a security group for controlled access

### user_data

When the EC2 instance starts:

1. Docker is installed
2. Docker service is started
3. Strapi Docker image is pulled
4. Strapi container runs on port 1337

This removes the need for manual setup.

---

## 9. Load Balancer Module

The ALB is deployed in public subnets:

* Receives HTTP traffic on port 80
* Forwards traffic to the EC2 instance
* Uses a target group for health checks

The ALB DNS name is used to access the Strapi application.

---

## 10. Outputs

Terraform outputs provide useful information after deployment:

* Load Balancer DNS name

This allows easy access to the application without logging into AWS console.

---

## 11. How to Run the Project

### Step 1: Configure AWS Credentials

Ensure AWS CLI is configured:

* aws configure

### Step 2: Initialize Terraform

* terraform init

Downloads required providers and initializes modules.

### Step 3: Review Plan

* terraform plan -var-file="terraform.tfvars"

Shows what Terraform will create.

### Step 4: Apply Infrastructure

* terraform apply -var-file="terraform.tfvars"

Confirm with `yes` when prompted.

---

## 12. How to Access Strapi

After apply completes:

* Copy the ALB DNS name from output
* Open it in the browser

Example:

http://<alb-dns-name>

---

## 13. Cost Awareness (Important)

Although the EC2 instance is free-tier eligible:

* NAT Gateway is **not free**
* Application Load Balancer is **not free**

This setup is **production-style**, not zero-cost.

---

## 14. What This Project Demonstrates

* Terraform modular design
* AWS networking fundamentals
* Secure private EC2 deployment
* Real-world application hosting
* Infrastructure as Code best practices

---

## 15. Summary

This project shows how to:

* Design secure AWS infrastructure
* Automate application deployment
* Separate configuration from code
* Use Terraform professionally

This documentation can be shared as proof of understanding or included in a portfolio.
