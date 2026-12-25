\# AWS High Availability Deployment



\## Project Overview

This project demonstrates the deployment of a highly available web application infrastructure on Amazon Web Services (AWS).



The infrastructure uses multiple AWS services to provide scalability, reliability, and secure content delivery.



\## AWS Services Used



\- \*\*Amazon S3:\*\* Frontend static file storage.

\- \*\*Amazon CloudFront:\*\* Global content delivery and HTTPS access.

\- \*\*Amazon EC2:\*\* Backend application hosting.

\- \*\*Application Load Balancer (ALB):\*\* Distributes incoming backend traffic.

\- \*\*Auto Scaling Group (ASG):\*\* Supports backend scalability and instance recovery.

\- \*\*MongoDB Atlas:\*\* Cloud database.

\- \*\*IAM:\*\* AWS access and permissions management.



\## Architecture Flow



1\. Users access the application through CloudFront.

2\. CloudFront retrieves frontend files from a private S3 bucket using Origin Access Control (OAC).

3\. Frontend communicates with the backend API through the Application Load Balancer.

4\. ALB forwards requests to backend EC2 instances.

5\. Backend communicates with MongoDB Atlas.


   !\[AWS Architecture Diagram](aws-architecture.png)



\## Key Features



\- Static frontend hosting on Amazon S3.

\- Secure S3 access through CloudFront OAC.

\- Global content delivery using CloudFront.

\- Backend deployment on EC2.

\- Load balancing using ALB.

\- Auto Scaling Group configuration.

\- Cloud-hosted MongoDB database.



\## Project Goal



To demonstrate practical AWS cloud deployment skills, high availability concepts, scalability, and infrastructure integration.



\## Author



AWS Cloud Deployment Portfolio Project

