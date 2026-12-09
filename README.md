# AWS 3-Tier PHP Web Application

## Project Overview

This project demonstrates the deployment of a PHP-based employee management web application using a highly available, secure, and scalable three-tier architecture on Amazon Web Services (AWS).

The infrastructure separates the application into public, private application, and private database layers using Amazon VPC.

## Architecture Diagram

![AWS 3-Tier Architecture](architecture/architecture-diagram.png)

## AWS Services Used

- **Amazon VPC:** Custom network with CIDR `10.0.0.0/16`.
- **Amazon EC2:** Hosts the PHP application.
- **Application Load Balancer:** Distributes incoming application traffic.
- **Auto Scaling Group:** Automatically adjusts EC2 capacity based on CPU utilization.
- **Amazon RDS for MySQL:** Managed relational database hosted in a private subnet.
- **Amazon Route 53:** DNS management for the custom domain.
- **AWS Certificate Manager:** SSL/TLS certificate for HTTPS.
- **Amazon CloudWatch:** Infrastructure monitoring and CPU metrics.
- **Amazon SNS:** Auto Scaling notifications.
- **NAT Gateways:** Allow outbound internet access from private subnets.
- **Internet Gateway:** Provides internet connectivity to public subnets.

## Network Architecture

The custom VPC contains six subnets across two Availability Zones:

| Tier | Subnet A | Subnet B |
|---|---|---|
| Public | 10.0.1.0/24 | 10.0.2.0/24 |
| Private Application | 10.0.3.0/24 | 10.0.4.0/24 |
| Private Database | 10.0.5.0/24 | 10.0.6.0/24 |

## Application Flow

1. Users access the application through the custom domain.
2. Route 53 resolves the domain to the Application Load Balancer.
3. The load balancer redirects HTTP traffic to HTTPS.
4. HTTPS traffic is forwarded to PHP application instances in private application subnets.
5. The application communicates with the private Amazon RDS MySQL database.
6. Auto Scaling adjusts application capacity based on CPU utilization.

## Security and Availability

- Application and database resources are placed in private subnets.
- Security groups restrict traffic between infrastructure tiers.
- HTTPS is configured using AWS Certificate Manager.
- Application instances are distributed across two Availability Zones.
- Auto Scaling maintains application capacity.
- RDS is configured as a private Single-AZ database.

## Auto Scaling Configuration

- Minimum capacity: 1 instance
- Desired capacity: 2 instances
- Maximum capacity: 4 instances
- Scaling policy: Target tracking
- CPU utilization target: 50%

## Application

The application is a PHP-based employee management system supporting CRUD operations:

- Create employee records
- Read employee records
- Update employee records
- Delete employee records

The application uses MySQL as its database.

## Key Learning Outcomes

- AWS VPC and subnet design
- Public and private network architecture
- Application Load Balancer configuration
- EC2 Launch Templates and Auto Scaling
- Amazon RDS MySQL integration
- Route 53 and HTTPS configuration
- Security groups and network access control
- CloudWatch monitoring and SNS notifications

## Repository Structure

```text
aws-3-tier-php-webapp/
│
├── architecture/
│   └── architecture-diagram.png
│
├── architecture.md
├── config.php
├── create.php
├── delete.php
├── employees.sql
├── error.php
├── index.php
├── read.php
├── update.php
└── README.md
```

## Important Security Note

This repository contains application source code and project documentation. AWS credentials, database passwords, private keys, and other sensitive configuration values should never be committed to GitHub.

## Author

**Vinay Kumar**

GitHub: https://github.com/neovinay

---

*This project was developed as a hands-on AWS and DevOps learning project.*


## Deployment Status

**Status: AWS Infrastructure Decommissioned**

This project was successfully deployed and tested on AWS using a three-tier architecture. The live website was accessible through the custom domain:

https://vinaydevops.xyz

After completing the project and capturing screenshots for documentation, the AWS infrastructure is being deleted to avoid ongoing cloud costs.

Therefore, the live website will no longer be accessible. The application source code, architecture documentation, and screenshots are preserved in this GitHub repository for demonstration and learning purposes.