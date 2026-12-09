\# AWS 3-Tier PHP Web Application Architecture



\## 1. Project Overview



This project demonstrates the deployment of a secure, highly available and scalable PHP web application using a 3-tier architecture on Amazon Web Services (AWS).



The application manages employee records and uses Amazon RDS MySQL as its database.



\## 2. Architecture





The infrastructure is divided into three layers:



\### Presentation Layer

\- Amazon Route 53 for DNS management.

\- Application Load Balancer (ALB) for incoming traffic.

\- AWS Certificate Manager (ACM) for HTTPS encryption.

\- Public subnets across two Availability Zones.



\### Application Layer

\- Amazon EC2 instances running the PHP application.

\- Auto Scaling Group to manage EC2 capacity.

\- Launch Template for consistent instance configuration.

\- Private application subnets across two Availability Zones.



\### Database Layer

\- Amazon RDS for MySQL.

\- Private database subnets.

\- Security Group restrictions for database access.

\- Database named `demo`.



\## 3. AWS Services Used



| AWS Service | Purpose |

|---|---|

| Amazon VPC | Network isolation |

| Amazon EC2 | Application hosting |

| Application Load Balancer | Traffic distribution |

| Auto Scaling | Automatic capacity management |

| Amazon RDS | MySQL database |

| Amazon Route 53 | DNS management |

| AWS Certificate Manager | SSL/TLS certificate |

| Amazon SNS | Scaling notifications |

| Amazon CloudWatch | Monitoring |

| NAT Gateway | Outbound internet access |

| Internet Gateway | Public internet connectivity |



\## 4. Network Design



\- One custom VPC with CIDR `10.0.0.0/16`.

\- Two public subnets.

\- Two private application subnets.

\- Two private database subnets.

\- Two Availability Zones.

\- Internet Gateway for public connectivity.

\- NAT Gateways for private subnet outbound connectivity.



\## 5. Security Implementation



\- Application instances are deployed in private subnets.

\- HTTP application traffic is allowed from the ALB security group.

\- Database access is restricted to approved security groups.

\- Database is not publicly accessible.

\- HTTPS is configured using ACM.

\- Security groups follow least-privilege principles.



\## 6. High Availability and Auto Scaling



\- Application instances are distributed across two Availability Zones.

\- Auto Scaling Group maintains application capacity.

\- Minimum capacity: 1 instance.

\- Desired capacity: 2 instances.

\- Maximum capacity: 4 instances.

\- Target tracking policy uses average CPU utilization of 50%.



CPU stress testing demonstrated automatic scaling from 1 to 2 and then 4 instances. Previous scale-in events were also recorded in Auto Scaling activity history.



\## 7. Application Access



The PHP employee management application supports employee record operations:



\- Create employee records.

\- Read employee records.

\- Update employee records.

\- Delete employee records.



The application uses Amazon RDS MySQL for persistent data storage.



\## 8. Project Outcome



Successfully implemented and tested a secure, scalable AWS infrastructure using a 3-tier architecture.



The project demonstrates practical experience with AWS networking, EC2, RDS, load balancing, Auto Scaling, DNS, HTTPS, monitoring and cloud security.





\## AWS 3-Tier Architecture Diagram



!\[AWS 3-Tier Architecture](architecture/architecture-diagram.png)

