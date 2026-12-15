# AWS Multi-Tier Web Architecture on a Custom VPC

A hands-on project building a multi-tier web environment on AWS from scratch: a custom VPC,
public and private subnets, a load-balanced web tier and a MySQL database isolated from the internet.

**Status**
- **v1:** built, tested and torn down (Free Tier, af-south-1). Screenshots below.
- **v2:** redesign after an architecture review by my AWS re/Start instructor. Rebuild in progress.

---

## v2: Target architecture (rebuild in progress)

![v2 architecture](docs/architecture-v2.png)

> This diagram shows the **planned** v2 design. It becomes "deployed" once the checklist below is complete,
> with evidence screenshots added to this repo. Editable source: [`docs/architecture-v2.drawio`](docs/architecture-v2.drawio)

**Design**
- **2 Availability Zones**, each holding one public and one private subnet:

  | AZ | Public subnet | Private subnet |
  |---|---|---|
  | af-south-1a | Public-Subnet-A `10.0.1.0/24` | Private-Subnet-A `10.0.11.0/24` |
  | af-south-1b | Public-Subnet-B `10.0.2.0/24` | Private-Subnet-B `10.0.12.0/24` |

- **Application Load Balancer** across both public subnets
- **Auto Scaling group** (min 2, max 4) with one instance per AZ, built from a launch template
- **RDS MySQL Multi-AZ**: primary in Private-Subnet-A, synchronous standby in Private-Subnet-B
- The app connects through the **RDS endpoint DNS name**, never a private IP. On failover the standby
  takes over with its own IP and the endpoint follows it.
- **Security groups chained by reference:**
  - `alb-sg`: HTTP 80 from the internet
  - `web-sg`: HTTP 80 from `alb-sg` only
  - `db-sg`: MySQL 3306 from `web-sg` only
- **Route tables:** public subnets route `0.0.0.0/0` to the internet gateway. Private subnets have
  `10.0.0.0/16 → local` only, with no route to the internet.
- **Built with the AWS CLI** (`build.sh` / `teardown.sh`) and verified in the console

**Rebuild checklist**
- [ ] Network: VPC, 4 subnets across 2 AZs, IGW, route tables
- [ ] Security groups chained by reference
- [ ] ALB + target group + Auto Scaling group, both targets healthy
- [ ] RDS MySQL Multi-AZ, app connected through the endpoint
- [ ] Failover test: `nslookup` on the endpoint, *Reboot with failover*, `nslookup` again, app still serving
- [ ] ASG self-healing test: terminate an instance and watch it get replaced
- [ ] Build and teardown scripts committed

---

## Architecture review: what changed from v1 to v2

| v1 issue | Why it matters | v2 fix |
|---|---|---|
| 4 subnets spread over 3 AZs. AZ 1a held only a public subnet, AZ 1b only a private one | Each AZ should hold a full slice of the stack (web + DB) so losing one AZ leaves a complete working tier in the other | 2 AZs, each with Public-X + Private-X |
| A third AZ in the design | Multi-AZ RDS runs in exactly 2 AZs (primary + standby), so a third AZ can never hold a DB and only adds complexity | Third AZ removed |
| Subnet naming/ordering was inconsistent (Private-Subnet-B listed before A, A and B in mismatched AZs) | Confusing to read and to operate | A always pairs with AZ 1, B with AZ 2 |
| Single RDS instance | One AZ failure takes the database down | RDS Multi-AZ with a standby in the second AZ |
| Docs described the DB as reachable "via private IP" | The IP can change on failover. Clients must use the endpoint DNS name | Docs and app use the endpoint only |
| Two standalone EC2 instances | No automatic replacement if an instance fails | Auto Scaling group across both AZs |

---

## v1: As built (terminated)

### Networking
- **Custom VPC** `my-first-custom-vpc`, CIDR `10.0.0.0/16`
- **4 subnets across 3 AZs** (the layout corrected in v2):

  | Subnet | AZ |
  |---|---|
  | Public-Subnet-A | af-south-1a |
  | Public-Subnet-B | af-south-1c |
  | Private-Subnet-A | af-south-1c |
  | Private-Subnet-B | af-south-1b |

- **Internet gateway** `My-IGW` attached to the VPC
- **2 route tables:** a public one sending `0.0.0.0/0` to the IGW, and a private one with no internet route
- **Security groups:** web instances allowed HTTP and SSH inbound. The database allowed MySQL 3306 only
  from the web servers' security group, so there was no public access to the database layer.

### Compute
- **2 EC2 instances** (`t3.micro`, Amazon Linux) in the two public subnets (af-south-1a and af-south-1c),
  each serving a static web app
- **Application Load Balancer** distributing traffic across both instances

### Database
- **RDS MySQL 8.4.7**, single instance in a private subnet, no public access
- Connected from EC2 through the **RDS endpoint** (it resolved to `10.0.10.151` at test time)
- Created a `brain_portfolio` database and tested it with a sample `users` table

### Monitoring
- Amazon CloudWatch metrics on the EC2 instances

### Screenshots
| VPC resource map | EC2 instances | RDS connectivity test |
|---|---|---|
| ![VPC resource map](screenshots/VPC%20Resource%20Map.jpg) | ![EC2 instances](screenshots/EC2%20Instance.jpg) | ![RDS test](screenshots/RDS%20DB.jpg) |

---

## Connectivity testing approach

Before logging in to MySQL, I checked the port from the web instance with netcat:

```bash
nc -zv <rds-endpoint> 3306
mysql -h <rds-endpoint> -P 3306 -u admin -p
```

If `nc` fails, the problem is networking (security groups, routes, subnets). If `nc` succeeds but
`mysql` fails, the problem is authentication. Splitting the two makes troubleshooting methodical.

---

## Lessons learned

**Network design comes before resources.** Building the VPC, subnets and route tables first, before any
compute or database, kept the architecture clean and avoided relying on AWS defaults.

**Check the private route table, not just the subnet name.** During v1 the database subnet briefly had a
route to the internet gateway. Calling a subnet "private" does nothing on its own. I deleted the route so
the DB subnet only had local VPC routing.

**More AZs is not the same as high availability.** Spreading subnets over three AZs looked resilient, but
availability comes from each AZ holding a complete, working slice of the stack, plus a database that can
fail over. A review of v1 made that clear, and v2 is built around it.

**Clients should use endpoints, not IPs.** Managed services move. The RDS endpoint DNS name is the stable
contract. A private IP is just where it happens to live right now.

---

## Technologies

- **Amazon VPC:** custom VPC, subnets, route tables, internet gateway
- **Amazon EC2:** t3.micro, Amazon Linux (Auto Scaling group in v2)
- **Elastic Load Balancing:** Application Load Balancer
- **Amazon RDS:** MySQL 8.4.7 (Multi-AZ in v2)
- **Amazon CloudWatch:** instance monitoring
- **AWS CLI, Bash, netcat, MySQL client**

## Repository structure

```
.
├── README.md
├── docs/
│   ├── architecture-v2.png
│   └── architecture-v2.drawio
└── screenshots/          # v1 evidence
```

---

*Built by Spencer Mukui, cloud infrastructure, based in Nairobi, Kenya.*
*AWS Certified Cloud Practitioner · KCNA*
