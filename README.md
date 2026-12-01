# AWS Cloud Registration Portal

A cloud-hosted registration portal project demonstrating how AWS networking, compute, load balancing, DNS, SSL/TLS, and a relational database can work together to support a web application.

## Project overview

The project evidence includes an AWS VPC and subnet configuration, two EC2 instances, an Elastic Load Balancer, a Route 53 hosted zone and DNS records, an AWS Certificate Manager certificate, and an Amazon RDS database configuration. The application screenshots show a CloudConnect registration page and a successful registration message.

> **Note:** This repository currently contains project documentation and screenshots. Add your actual PHP source code and a sanitized configuration example before claiming the application can be deployed directly from this repository. Never commit database passwords, access keys, private keys, or other secrets.

## Architecture (high-level)

1. **Amazon VPC** – provides the isolated network for the project.
2. **Subnets and route tables** – organize network resources and routing.
3. **Amazon EC2** – hosts the application compute instances.
4. **Elastic Load Balancing** – distributes incoming application traffic across registered targets.
5. **Amazon Route 53** – provides DNS hosting and records for the portal domain.
6. **AWS Certificate Manager (ACM)** – manages the SSL/TLS certificate shown in the project evidence.
7. **Amazon RDS** – provides the relational database layer for application data.

The screenshots document the AWS console configuration and the registration page. Exact subnet CIDRs, instance sizes, database engine/version, DNS values, and deployment commands are intentionally not stated here because they are not reliably readable or fully specified in the supplied screenshots.

## Repository structure

```text
AWS-Cloud-Registration-Portal/
├── README.md
└── screenshots/
    ├── 01-vpc-overview.png
    ├── 02-vpc-details.png
    ├── 03-subnets-route-tables.png
    ├── 04-ec2-instance-1.png
    ├── 05-ec2-instance-2.png
    ├── 06-ec2-monitoring.png
    ├── 07-load-balancer-details.png
    ├── 08-load-balancer-listeners.png
    ├── 09-load-balancer-target-instances.png
    ├── 10-route53-hosted-zone.png
    ├── 11-route53-dns-records.png
    ├── 12-route53-record-details.png
    ├── 13-acm-certificate-list.png
    ├── 14-acm-certificate-details.png
    ├── 15-rds-database-overview.png
    ├── 16-rds-connectivity-security.png
    ├── 17-rds-security-groups-replication.png
    ├── 18-registration-portal-homepage.png
    └── 19-registration-success.png
```

## Screenshots

### 1. VPC and networking

| VPC overview | VPC details | Subnets and route tables |
|---|---|---|
| ![VPC overview](screenshots/01-vpc-overview.png) | ![VPC details](screenshots/02-vpc-details.png) | ![Subnets and route tables](screenshots/03-subnets-route-tables.png) |

### 2. EC2 compute

![EC2 instance 1](screenshots/04-ec2-instance-1.png)

![EC2 instance 2](screenshots/05-ec2-instance-2.png)

![EC2 monitoring](screenshots/06-ec2-monitoring.png)

### 3. Load balancing

![Load balancer details](screenshots/07-load-balancer-details.png)

![Load balancer listeners](screenshots/08-load-balancer-listeners.png)

![Load balancer target instances](screenshots/09-load-balancer-target-instances.png)

### 4. DNS and SSL/TLS

![Route 53 hosted zone](screenshots/10-route53-hosted-zone.png)

![Route 53 DNS records](screenshots/11-route53-dns-records.png)

![Route 53 record details](screenshots/12-route53-record-details.png)

![ACM certificate list](screenshots/13-acm-certificate-list.png)

![ACM certificate details](screenshots/14-acm-certificate-details.png)

### 5. Database

![RDS database overview](screenshots/15-rds-database-overview.png)

![RDS connectivity and security](screenshots/16-rds-connectivity-security.png)

![RDS security groups and replication](screenshots/17-rds-security-groups-replication.png)

### 6. Application

![Registration portal homepage](screenshots/18-registration-portal-homepage.png)

![Registration success](screenshots/19-registration-success.png)

## Technologies and AWS services shown

- Amazon VPC
- Subnets and route tables
- Amazon EC2
- Elastic Load Balancing
- Amazon Route 53
- AWS Certificate Manager (ACM)
- Amazon RDS
- PHP (indicated by the planned application file structure)

## What to add before publishing the complete code project

- `application/index.php` – the actual PHP application source.
- `application/config.example.php` – configuration keys with placeholder values only.
- `docs/architecture.png` – an architecture diagram, if available.
- Deployment instructions and tested prerequisites.

## Security reminder

Do not upload real credentials, database passwords, private keys, `.pem` files, access tokens, or personal registration data. Use environment variables or a secrets manager for sensitive configuration, and keep local secret files out of Git with `.gitignore`.
