# AWS Disaster Recovery & Backup Automation

## 📌 Project Overview
This project sets up an automated disaster recovery (DR) and backup strategy using AWS Lambda, S3 replication, RDS snapshots, and CloudWatch monitoring.

## ❗ Problem Statement
The company risked data loss due to a lack of backup automation and multi-region recovery strategy.

## 🏗️ Architecture
- Multi-region S3 replication for backup redundancy
- Automated RDS and EBS backups using Lambda + CloudWatch Events
- Secrets stored securely in AWS KMS and Secrets Manager
- IAM policies with least privilege for backup admins
- CloudWatch dashboard for monitoring backup health

## ✨ Features
- Automated daily backups
- Cross-region redundancy
- Encrypted data storage
- Backup health visualization

## 🚀 Setup Instructions
1. Clone this repo  
2. Deploy Terraform templates for S3, IAM, and Lambda  
3. Set CloudWatch Events for scheduled backups  
4. Test restore scenario with failover region  

## 🛠 AWS Services Used
S3, Lambda, RDS, EBS, KMS, Secrets Manager, CloudWatch, IAM

## ✅ Outcomes
- Achieved RPO < 1 hour for databases
- Reduced manual backup errors
- Enabled compliance with disaster recovery standards
