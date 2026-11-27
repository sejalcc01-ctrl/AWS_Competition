# Task 2 – Secure Three-Tier AWS Architecture

## Overview
The Task 1 VPC is extended into a three-tier design that separates the web, application and database layers. Public users can reach only the web tier. The application tier and the database tier have no public access: the application tier accepts traffic only from the web tier, and the database accepts traffic only from the application tier.

## Architecture

![Task 2 architecture](architecture.svg)

## Tiers

| Tier | Subnet | CIDR | Availability Zone | Resource |
|---|---|---|---|---|
| Web (public) | `public-subnet` | `10.0.1.0/24` | us-east-1a | EC2 `web-server` (Apache), NAT Gateway `task1-nat` |
| Application (private) | `app-subnet` | `10.0.4.0/24` | us-east-1a | EC2 `app-server` (`10.0.4.141`, no public IP) |
| Database (private) | `private_subnet2`, `private_subnet3` | `10.0.2.0/24`, `10.0.3.0/24` | us-east-1a, us-east-1b | RDS MySQL `task1-mysql` |

## Security Groups

| Security group | Tier | Inbound rule | Source |
|---|---|---|---|
| `web-sg` | Web | HTTP 80 | `0.0.0.0/0` |
| `web-sg` | Web | SSH 22 | Administrator IP |
| `app-sg` | Application | TCP 8080 | `web-sg` |
| `app-sg` | Application | SSH 22 | `web-sg` (bastion access) |
| `rds-sg` | Database | MySQL/Aurora 3306 | `app-sg` only |

The earlier rule allowing the web-tier security group to reach RDS was removed, so the database is reachable only from the application tier.

## Routing

| Route table | Associated subnet(s) | Routes |
|---|---|---|
| `public-rt` | `public-subnet` | `10.0.0.0/16` → local, `0.0.0.0/0` → Internet Gateway |
| `app-rt` | `app-subnet` | `10.0.0.0/16` → local, `0.0.0.0/0` → NAT Gateway |
| Main route table | `private_subnet2`, `private_subnet3` | `10.0.0.0/16` → local only |

The NAT Gateway provides outbound-only internet access for the application tier (software installation). The database subnets have no internet route.

## Implementation Steps

1. **Application subnet** – Created `app-subnet` (`10.0.4.0/24`, us-east-1a) with no Internet Gateway route.
2. **Security groups** – Created `app-sg` (TCP 8080 and SSH from `web-sg`) and updated `rds-sg` to allow 3306 only from `app-sg`, removing the web-tier rule.
3. **Application server** – Launched Ubuntu EC2 `app-server` in `app-subnet` with auto-assign public IP disabled and `app-sg` attached.
4. **Outbound access** – Created NAT Gateway `task1-nat` in the public subnet, created `app-rt` with `0.0.0.0/0` → NAT, and associated it with `app-subnet` only.
5. **Management access** – Connected to the application server through the web server as a controlled bastion host.

   ```bash
   ssh -i key2.pem -o ProxyCommand="ssh -i key2.pem -W %h:%p ubuntu@<web-public-IP>" ubuntu@10.0.4.141
   ```
6. **Application tier service** – Installed the MySQL client and started a simple service on port 8080.

   ```bash
   sudo apt update && sudo apt install -y mysql-client
   mkdir -p ~/app && cd ~/app
   echo "App tier OK" > index.html
   nohup python3 -m http.server 8080 > server.log 2>&1 &
   ```
7. **Verification** – Tested permitted and blocked paths between the tiers (see below).

## Traffic Verification

| # | Test | Run from | Result |
|---|---|---|---|
| 1 | Web tier → Application tier on port 8080 (`curl http://10.0.4.141:8080`) | `web-server` | **Allowed** – returns `App tier OK` |
| 2 | Application tier → RDS on port 3306 (`SELECT * FROM company_db.customers;`) | `app-server` | **Allowed** – returns 2 records |
| 3 | Web tier → RDS on port 3306 | `web-server` | **Blocked** |
| 4 | Internet → Application tier | Local machine | **Blocked** (private IP only) |
| 5 | Web tier → Application tier on port 80 | `web-server` | **Blocked** |

## Screenshots

### Application tier service running on `app-server` (10.0.4.141)
![Application tier setup](screenshots/00-app-server-setup.png)

## Outcome
Internet users can reach only the web tier. The web tier can reach the application tier on the approved port (8080). Only the application tier can connect to the private RDS database, and direct or unauthorized access to the application and database tiers is blocked.
