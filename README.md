# AWS Lift & Shift Migration Project

## Overview
This project demonstrates a **Lift & Shift (Rehosting)** migration of an on-premise web application to cloud infrastructure using **Amazon Web Services (AWS)**.  
The application is migrated with minimal changes to the existing architecture.

## Migration Strategy
- Strategy: Lift & Shift (Rehosting)
- No application code changes
- Focus on fast and low-risk migration

## Architecture
- EC2 – Application Server
- RDS (MySQL) – Database
- S3 – Backup & storage
- Application Load Balancer – Traffic distribution
- VPC – Network isolation
- IAM – Access control
- CloudWatch – Monitoring

## Tools & Technologies
- AWS EC2, RDS, S3, IAM, VPC
- Linux (Amazon Linux)
- Bash scripting
- MySQL
- GitHub

## Deployment Flow
1. Create VPC with public and private subnets
2. Launch EC2 instance and configure web server
3. Migrate database to AWS RDS
4. Deploy application
5. Configure Load Balancer
6. Enable monitoring and security

## Outcome
- Successfully migrated on-premise application to AWS
- Improved availability and scalability
- Reduced infrastructure maintenance overhead

## Author
**Arpit Mishra**
