# AWS 3-Tier Architecture - Capstone Project

## Project Overview
Deployment of a three-tier web application
using AWS cloud services.

## Technologies Used
- AWS EC2
- Amazon S3
- Amazon RDS
- AWS IAM
- React.js
- Node.js
- Express.js
- MySQL
- Nginx
- PM2
- Git and GitHub

## Application Architecture

Frontend Tier:
React application hosted using Amazon S3
and Nginx.

Application Tier:
Node.js and Express backend deployed on
AWS EC2 and managed using PM2.

Database Tier:
AWS database connected to the backend
for transaction management.

## Features
- Transaction management interface
- REST API integration
- Database connectivity
- Nginx reverse proxy
- Static website hosting using Amazon S3
- IAM role-based S3 access

## Deployment Status
- EC2 deployment completed
- Backend service running
- Database API verified
- S3 frontend hosting completed
- CloudFront skipped due to AWS account
  verification requirements

## Configuration
Copy DbConfig.example.js to DbConfig.js
and configure your database credentials.

Actual credentials are excluded from Git
for security purposes.

## Project Credits
Based on the StarAgile AWS 3-Tier
Architecture training repository.

## Author
Meghanasai2003
