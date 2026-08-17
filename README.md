# AWS Multi-Tier Web Architecture on Custom VPC

A hands-on cloud infrastructure project demonstrating the design and deployment of a
production-style multi-tier application environment on AWS, built entirely from scratch
on a custom VPC without relying on default AWS networking.

---

## Architecture Overview

```
Internet
    │
    ▼
Internet Gateway (My-IGW)
    │
    ▼
┌─────────────────────────────────────────────────────┐
│              Custom VPC (10.0.0.0/16)               │
│                                                     │
│  ┌──────────────────────────────────────────────┐   │
│  │           PUBLIC SUBNETS                    │   │
│  │  af-south-1a          af-south-1c           │   │
│  │  Public-Subnet-A      Public-Subnet-B       │   │
│  │       │                    │                │   │
│  │       └────────┬───────────┘                │   │
│  │                │                            │   │
│  │    Application Load Balancer (ALB)          │   │
│  │                │                            │   │
│  │       ┌────────┴───────────┐                │   │
│  │       │                   │                │   │
│  │   EC2 Instance 1     EC2 Instance 2        │   │
│  │   (t3.micro)         (t3.micro)            │   │
│  │   Static Web App     Static Web App        │   │
│  └──────────────────────────────────────────────┘   │
│                                                     │
│  ┌──────────────────────────────────────────────┐   │
│  │           PRIVATE SUBNETS                   │   │
│  │  af-south-1b          af-south-1c           │   │
│  │  Private-Subnet-B     Private-Subnet-A      │   │
│  │                                             │   │
│  │         RDS MySQL Instance                  │   │
│  │      (Private IP: 10.0.10.151)             │   │
│  │      Port 3306 — no public access          │   │
│  └──────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────┘
```

---

## What Was Built

### Networking
- **Custom VPC** (`my-first-custom-vpc`) with CIDR block `10.0.0.0/16`
- **4 subnets** across **3 Availability Zones** (`af-south-1a`, `af-south-1b`, `af-south-1c`):
  - `Public-Subnet-A` - af-south-1a
  - `Public-Subnet-B` - af-south-1c
  - `Private-Subnet-A` - af-south-1c
  - `Private-Subnet-B` - af-south-1b
- **Internet Gateway** (`My-IGW`) attached to the VPC for public internet access
- **2 Route Tables**:
  - Public route table directing `0.0.0.0/0` traffic to the IGW
  - Private route table with no internet route (database isolation)
- **Security Groups** configured to:
  - Allow HTTP/HTTPS on EC2 instances from the ALB only
  - Allow MySQL (port 3306) on RDS from EC2 private IPs only
  - No public access to the database layer

### Compute
- **2 EC2 instances** (`t3.micro`) deployed across two public subnets (af-south-1a and af-south-1c)
- Static web application deployed and served on both instances
- **Application Load Balancer (ALB)** distributing traffic across both EC2 instances
  for high availability and fault tolerance

### Database
- **RDS MySQL instance** (`v8.4.7`) deployed in a private subnet
- Accessible only via private IP (`10.0.10.151:3306`), not exposed to the internet
- Connectivity verified from EC2 using `netcat` before authentication:
  ```
  nc -zv g8-production-db.clyi84gkaug9.af-south-1.rds.amazonaws.com 3306
  ```
- Database `brain_portfolio` created and tested with a sample `users` table

### Monitoring
- **Amazon CloudWatch** configured to monitor EC2 instance health and performance metrics

---

## Key Concepts Demonstrated

| Concept | Implementation |
|---|---|
| Network segmentation | Public subnets for compute, private subnets for database |
| High availability | Multi-AZ subnet design across af-south-1a, 1b, 1c |
| Load balancing | ALB distributing traffic across 2 EC2 instances |
| Database security | RDS isolated in private subnet, no public endpoint |
| Connectivity testing | Used `nc -zv` to verify port reachability before MySQL auth |
| Infrastructure monitoring | CloudWatch metrics on EC2 instances |
| Least privilege networking | Security groups scoped between layers only |

---

## Technologies Used

- **AWS EC2** - t3.micro instances (Amazon Linux)
- **AWS RDS** - MySQL 8.4.7
- **AWS VPC** - Custom VPC, subnets, route tables, internet gateway
- **AWS ALB** - Application Load Balancer
- **AWS CloudWatch** - Instance monitoring
- **MySQL CLI** - Database management and testing
- **Bash / CLI** - `netcat`, `mysql` for connectivity testing and verification

---

## Lessons Learned

**Network design before resources** - Setting up the VPC, subnets, and route tables first
before launching any compute or database resources made the whole architecture cleaner
and avoided the common mistake of relying on AWS defaults.

**Private subnet isolation works** - Placing the RDS in a private subnet and verifying
that it was completely unreachable from the internet (while still accessible from EC2
via private IP) made the security model concrete rather than theoretical.

**Connectivity testing discipline** - Using `netcat` to verify port reachability before
attempting a full MySQL connection saved time and made troubleshooting methodical.
If `nc` fails, the issue is networking. If `nc` succeeds but MySQL fails, the issue is
authentication. This separation of concerns is a core infrastructure debugging principle.

**Multi-AZ design has a real cost** - Deploying subnets across three AZs immediately
showed why redundancy and availability are deliberate design choices, not defaults.

---

## Region

All resources were deployed in the **Africa (Cape Town)** region - `af-south-1`.

---

## Note

This project was built and tested on the AWS Free Tier. All resources have since been
terminated. Screenshots documenting the running infrastructure are available in the
`/screenshots` directory.

---

*Built by Spencer Mukui - Cloud Infrastructure enthusiast based Kenya.*
*AWS Cloud Practitioner | KCNA Certified*
