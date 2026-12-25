\# AWS High Availability Web Application Deployment



A cloud deployment project demonstrating a scalable and highly available web application architecture using Amazon Web Services (AWS).



\## Project Overview



This project demonstrates how to deploy a web application using AWS cloud infrastructure.



The frontend is hosted on Amazon S3 and delivered globally through Amazon CloudFront. The backend runs on Amazon EC2 instances behind an Application Load Balancer (ALB), with an Auto Scaling Group (ASG) configured for scalability. MongoDB Atlas is used as the cloud database.



\## Architecture Diagram



!\[AWS Architecture Diagram](aws-architecture.png.png)



\## AWS Services Used



| AWS Service | Purpose |

|---|---|

| Amazon S3 | Stores frontend static files |

| Amazon CloudFront | Global content delivery and HTTPS |

| Amazon EC2 | Hosts the backend application |

| Application Load Balancer | Distributes incoming API traffic |

| Auto Scaling Group | Supports backend scalability and instance recovery |

| IAM | Manages AWS access and permissions |

| MongoDB Atlas | Cloud database |



\## Architecture Flow



1\. Users access the frontend application through CloudFront.

2\. CloudFront retrieves frontend files from a private S3 bucket using Origin Access Control (OAC).

3\. The frontend communicates with the backend API through the Application Load Balancer.

4\. The ALB forwards API requests to backend EC2 instances.

5\. The backend communicates with MongoDB Atlas to manage application data.



\## Key Features



\- Static frontend hosting using Amazon S3.

\- Secure S3 origin access through CloudFront OAC.

\- Global content delivery using CloudFront.

\- HTTPS-enabled application access.

\- Backend deployment on Amazon EC2.

\- Load balancing through an Application Load Balancer.

\- Auto Scaling Group configuration.

\- Cloud-hosted MongoDB database.



\## Deployment Screenshots



\### 1. CloudFront Distribution

!\[CloudFront](ScreenShoot/01-cloudfront.png.png)



\### 2. S3 Bucket

!\[S3 Bucket](ScreenShoot/02-s3-bucket.png.png)



\### 3. S3 Frontend Objects

!\[S3 Objects](ScreenShoot/03-s3-objects.png.png)



\### 4. EC2 Instance

!\[EC2 Instance](ScreenShoot/04-ec2-instance.png.png)



\### 5. Application Load Balancer

!\[Application Load Balancer](ScreenShoot/05-alb.png.png)



\### 6. Target Group Health

!\[Target Group](ScreenShoot/06-target-group.png.png)



\### 7. Auto Scaling Group

!\[Auto Scaling Group](ScreenShoot/07-auto-scaling.png.png)



\### 8. Security Group

!\[Security Group](ScreenShoot/08-security-group.png.png)



\### 9. API Working

!\[API Working](ScreenShoot/09-api-working.png.png)



\### 10. Backend Server

!\[Backend Server](ScreenShoot/10-backend-server.png.png)



\## Project Objective



The objective of this project is to gain practical experience with AWS cloud infrastructure, application deployment, load balancing, scalability, secure content delivery, and cloud database integration.



\## Author



AWS Cloud Deployment Portfolio Project

