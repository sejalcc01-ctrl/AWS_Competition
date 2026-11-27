# Task 1 – Web Application Deployment with Amazon RDS

## Overview
A web application is hosted on an Amazon EC2 instance in a public subnet and stores customer information in an Amazon RDS MySQL database in private subnets. The web server is publicly accessible, while the database is private and accepts connections only from the application server's security group.

## Architecture

![Task 1 architecture](architecture.svg)

## Resources

| Resource | Name | Configuration |
|---|---|---|
| VPC | `task1-vpc` | CIDR `10.0.0.0/16` (us-east-1) |
| Public subnet | `public-subnet` | `10.0.1.0/24`, us-east-1a, auto-assign public IPv4 enabled |
| Private subnet 1 | `private_subnet2` | `10.0.2.0/24`, us-east-1a |
| Private subnet 2 | `private_subnet3` | `10.0.3.0/24`, us-east-1b |
| Internet Gateway | `task1-igw` | Attached to `task1-vpc` |
| Public route table | `public-rt` | `0.0.0.0/0` → `task1-igw`, associated with `public-subnet` |
| DB subnet group | `task1-db-subnet-group` | `private_subnet2` and `private_subnet3` |
| EC2 instance | `web-server` | Ubuntu, `t3.micro`, public subnet, Apache web server |
| RDS instance | `task1-mysql` | MySQL, private DB subnet group, Public access disabled |

## Security Groups

| Security group | Direction | Protocol / Port | Source |
|---|---|---|---|
| `web-sg` | Inbound | HTTP 80 | `0.0.0.0/0` |
| `web-sg` | Inbound | SSH 22 | Administrator IP |
| `rds-sg` | Inbound | MySQL/Aurora 3306 | `web-sg` |

## Implementation Steps

1. **VPC and subnets** – Created `task1-vpc` (`10.0.0.0/16`), one public subnet (`10.0.1.0/24`) and two private subnets (`10.0.2.0/24`, `10.0.3.0/24`) in different Availability Zones.
2. **Internet access** – Created and attached the Internet Gateway, then created the public route table with a default route to it and associated it with the public subnet.
3. **Security groups** – Created `web-sg` (HTTP and SSH) and `rds-sg` (MySQL 3306 from `web-sg` only).
4. **EC2 web server** – Launched an Ubuntu instance in the public subnet with `web-sg` and a key pair.
5. **Apache and web page** – Installed Apache and published a customized HTML page.

   ```bash
   sudo apt update && sudo apt install -y apache2 mysql-client
   sudo systemctl enable --now apache2
   echo "<h1>Name: Sejal Singh<br>Competition ID: 001</h1>" | sudo tee /var/www/html/index.html
   ```
6. **RDS** – Created the DB subnet group from the two private subnets, then launched an RDS MySQL instance in it with Public access set to **No** and `rds-sg` attached.
7. **Database work** – Connected from the EC2 instance and created the database, table and records.

   ```bash
   mysql -h <RDS-endpoint> -u admin -p
   ```
   ```sql
   CREATE DATABASE company_db;
   USE company_db;
   CREATE TABLE customers (
     id INT AUTO_INCREMENT PRIMARY KEY,
     name VARCHAR(50),
     email VARCHAR(50)
   );
   INSERT INTO customers (name, email) VALUES
     ('Amit', 'amit@test.com'),
     ('Riya', 'riya@test.com');
   SELECT * FROM customers;
   ```

## Verification

| Check | Result |
|---|---|
| Web page opens at `http://<EC2-public-IP>` | Passed |
| EC2 connects to the private RDS database | Passed |
| Customer records inserted and retrieved | Passed (2 records) |
| RDS Public access | Disabled |
| RDS accepts port 3306 only from `web-sg` | Configured |

## Screenshots

### VPC, subnets and route tables
![VPC resource map](screenshots/01-vpc-subnets.png)

### Web page served from the EC2 public endpoint
![Web page](screenshots/04-web-page.png)

### Database, table and customer records
![Customers table](screenshots/06-customers-table.png)

## Outcome
The web page is reachable on the EC2 public endpoint, the EC2 instance connects to the private RDS database, customer records are inserted and retrieved, and the database is not publicly accessible.
