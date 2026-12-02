# Blood Donor Management App: 3-Tier Architecture on AWS

A PHP + MySQL blood donor web application deployed on AWS using a secure, highly available 3-tier architecture: a custom VPC with public and private subnets, a bastion host, an app server in a private subnet, an Amazon Aurora (MySQL-compatible) database, AWS WAF, and an Application Load Balancer with Auto Scaling.

Application source: <https://github.com/Firoj0077/aws_cloud_project.git>

## Tech Stack

| Core technology | Role in the project |
|---|---|
| **Amazon EC2** | Ubuntu bastion host and Apache/PHP application servers (AMI, Launch Template, Auto Scaling) |
| **AWS WAF** | Web ACL on the Application Load Balancer blocking SQL injection, XSS and brute-force traffic |
| **Amazon RDS Aurora (MySQL-compatible)** | Managed, highly available database in private subnets |
| Supporting | VPC, subnets, Internet/NAT Gateway, Application Load Balancer, Apache, PHP |

**Security layer:** AWS WAF is attached to the Application Load Balancer to protect the application from SQL injection, XSS, bad bots and brute-force attacks.

---

## Table of Contents

1. [Architecture](#architecture)
2. [AWS Services Used](#aws-services-used)
3. [Network Design](#network-design)
4. [Step-by-Step Setup](#step-by-step-setup)
5. [Database Setup](#database-setup)
6. [Scaling and High Availability](#scaling-and-high-availability)
7. [AWS WAF](#aws-waf)
8. [Cleanup](#cleanup)

---

## Architecture

```
                          Internet
                             │
                     AWS WAF (Web ACL)
                             │
                 ┌───────────▼───────────┐
                 │ Application Load      │   Public subnets
                 │ Balancer (ALB)        │
                 └───────────┬───────────┘
                             │
   ┌─────────────────────────▼─────────────────────────┐
   │  VPC 10.0.0.0/22                                  │
   │                                                   │
   │  Public subnets (IGW route)                       │
   │   ├─ 10.0.0.0/25    Bastion Host / NAT Gateway    │
   │   └─ 10.0.0.128/25  ALB (2nd AZ)                  │
   │                                                   │
   │  Private subnets (NAT route)                      │
   │   ├─ 10.0.1.0/25    App server (Apache + PHP)     │
   │   ├─ 10.0.1.128/25  App server / ASG (2nd AZ)     │
   │   └─ 10.0.2.0/24    RDS Aurora (MySQL)            │
   └───────────────────────────────────────────────────┘
```

**Traffic flow**

- Users → (WAF) → ALB in public subnets → app servers in private subnets → RDS MySQL in private subnet.
- Admin access → SSH to Bastion Host (public subnet) → SSH to app server (private subnet).
- Private instances reach the internet (package updates) through the NAT Gateway.

---

## AWS Services Used

| Service | Purpose |
|---|---|
| VPC, Subnets, Route Tables | Isolated network with public/private separation |
| Internet Gateway | Internet access for public subnets |
| NAT Gateway | Outbound-only internet for private subnets |
| EC2 (Ubuntu) | Bastion host and application server |
| RDS Aurora (MySQL-compatible) | Managed relational database with auto-scaling storage and replicas |
| AMI + Launch Template | Reproducible app server image |
| Application Load Balancer + Target Group | Distribute traffic across app servers |
| Auto Scaling Group | Self-healing, automatic scaling |
| AWS WAF | Web application firewall attached to the ALB |

---

## Network Design

**VPC CIDR:** `10.0.0.0/22` (1,024 IP addresses)

| Subnet | Type | CIDR | IPs |
|---|---|---|---|
| Public Subnet 1 | Public | `10.0.0.0/25` | 128 |
| Public Subnet 2 | Public | `10.0.0.128/25` | 128 |
| Private Subnet 1 | Private | `10.0.1.0/25` | 128 |
| Private Subnet 2 | Private | `10.0.1.128/25` | 128 |
| Private Subnet 3 | Private | `10.0.2.0/24` | 256 |

> AWS reserves 5 IPs in every subnet, so the usable count is 5 fewer than shown.

---

## Step-by-Step Setup

### 1. Networking

1. Create the VPC (`10.0.0.0/22`) and enable **DNS hostnames** in VPC settings.
2. Create the 5 subnets listed above (2 public, 3 private), spread across at least 2 Availability Zones.
3. Enable **auto-assign public IPv4** on both public subnets.
4. Create an **Internet Gateway** and attach it to the VPC.
5. Create a **NAT Gateway** in a public subnet (with an Elastic IP).
6. Create two route tables: **Public** and **Private**.
   - Public route table: add `0.0.0.0/0` → **Internet Gateway**.
   - Private route table: add `0.0.0.0/0` → **NAT Gateway**.
7. Subnet associations:
   - Public subnets → Public route table.
   - Private subnets → Private route table.

### 2. Database (RDS Aurora)

- Create an **Amazon Aurora** database with the **MySQL-compatible** edition.
- Aurora storage grows automatically (10 GB up to 128 TiB), so no fixed storage size is allocated.
- Place it in the project VPC, in the **private** subnets across at least 2 AZs (create a DB subnet group).
- Set **Public access = No**.
- Security group: allow port `3306` only from the app server's security group.
- Use the cluster **writer endpoint** in the application config files.

### 3. EC2 Instances

Create two Ubuntu instances in the project VPC:

| Instance | Subnet | Purpose |
|---|---|---|
| Bastion Host | Public | SSH jump box |
| App Server | Private | Runs Apache + PHP application |

### 4. Connect through the Bastion Host

1. Connect to the Bastion Host from your local command prompt.
2. On the bastion, create a file named after your key pair and paste your private key into it:
   ```bash
   vim imp.pem
   ```
3. Restrict permissions on the key:
   ```bash
   chmod 400 imp.pem
   ```
4. SSH to the private app server:
   ```bash
   ssh -i imp.pem ubuntu@<APP_SERVER_PRIVATE_IP>

   ### 5. Install Packages on the App Server

```bash
sudo apt-get update -y
sudo apt-get install apache2 -y
sudo apt-get install php libapache2-mod-php php-mysql php-curl php-gd php-json php-zip php-mbstring -y
sudo systemctl restart apache2
sudo systemctl enable apache2
sudo apt-get install mysql-client -y     # client only; the database is RDS
```

> The original notes installed `mysql-server`. Since the database runs on RDS, only the MySQL **client** is needed to connect to it.

### 6. Deploy the Application

```bash
git clone https://github.com/Firoj0077/aws_cloud_project.git
cd aws_cloud_project
ls
```

Update the database **host (Aurora writer endpoint)**, **user** and **password** in these files:

```
deletedata.php
signup.php
config.php
find-donor.php
donate-blood.php
search.php
```

```bash
vim config.php        # repeat for each file above
```

Copy the application to the web root:

```bash
sudo cp -r * /var/www/html/
```

---

## Database Setup

Connect from the app server to RDS:

```bash
mysql -h <AURORA_WRITER_ENDPOINT> -u admin -p
```

Then run:

```sql
-- Create and select the database
CREATE DATABASE customers;
USE customers;

-- Donors table
CREATE TABLE donors (
  id INT AUTO_INCREMENT PRIMARY KEY,
  fname VARCHAR(255) NOT NULL,
  lname VARCHAR(255) NOT NULL,
  mobileno BIGINT UNIQUE,
  city VARCHAR(255) NOT NULL,
  bfrom DATE,
  bto DATE,
  dob DATE,
  bloodgroup VARCHAR(255) NOT NULL
);

-- Sample donors
INSERT INTO donors (fname, lname, mobileno, city, bfrom, bto, dob, bloodgroup) VALUES
('Srikanth', 'Koraveni', '9000736060', 'Pune', '2022-09-28', '2022-12-28', '1998-05-22', 'O_Positive'),
('Prashanth', 'Katkam', '7989919097', 'Mumbai', '2022-09-17', '2022-11-18', '1998-09-30', 'O_Positive'),
('Kranthi', 'Khaitha', '9876789871', 'Bangalore', '2022-09-16', '2022-11-08', '1996-07-02', 'B_Positive'),
('Zaheer', 'Khan', '7788678987', 'Chennai', '2022-09-11', '2022-12-19', '1998-11-11', 'A_Positive');

-- Users table (sign-in / login)
CREATE TABLE users (
  username VARCHAR(80) NOT NULL,
  name VARCHAR(80) NOT NULL,
  password VARCHAR(80) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

INSERT INTO users (username, name, password) VALUES
('demo_user', 'Demo User', '<CHANGE_ME>');

-- Admin table
CREATE TABLE admin (
  username VARCHAR(80) NOT NULL,
  name VARCHAR(80) NOT NULL,
  password VARCHAR(80) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

INSERT INTO admin (username, name, password) VALUES ('admin', 'admin', '<CHANGE_ME>');
```

> ⚠️ The full sample dataset is in the original project notes. Never commit real passwords to the repo. Use placeholders as above, and see [Security Best Practices](#security-best-practices).

---

## Scaling and High Availability

1. **Create an AMI** from the configured app server.
2. **Create a Launch Template** using that AMI.
3. **Create an Auto Scaling Group** from the launch template, using the private subnets in multiple AZs.
4. **Create an Application Load Balancer** (internet-facing) in the **public subnets**, with an automatically created target group tied to the Auto Scaling Group.
5. **Access the application** using the ALB's DNS name:
   ```
   http://<ALB_DNS_NAME>
   ```
6. **Protect the ALB with AWS WAF:** create a Regional Web ACL and associate it with the ALB (details below).

---

## AWS WAF

AWS WAF protects the public entry point of the application. It is a strong fit here because the app is a public PHP + MySQL site with login and search forms, which are common targets for SQL injection, XSS and brute-force attacks.

### Where it fits

**Attach a Regional Web ACL to the Application Load Balancer.** All user traffic passes through the ALB, so WAF inspects every request before it reaches the app servers.

```
Internet → AWS WAF (Web ACL) → ALB → App servers (private) → RDS
```

### How to add it

1. Open **AWS WAF & Shield → Web ACLs → Create web ACL**.
2. Set **Resource type** to *Regional resources* and choose the same region as the ALB.
3. **Associate** the web ACL with the project's Application Load Balancer.
4. Add the rules below.
5. Set the default action to **Allow** and use **Count** mode first to check for false positives. Switch rules to **Block** once verified.
6. Enable **logging** (to CloudWatch Logs, S3 or Kinesis Firehose).

## Cleanup

To avoid charges, delete resources in this order:

1. Auto Scaling Group → Load Balancer → Target Group
2. WAF Web ACL (disassociate from the ALB first, then delete)
3. EC2 instances, AMI and snapshots, Launch Template
4. Aurora cluster (reader and writer instances, then the cluster and snapshots)
5. NAT Gateway and release the Elastic IP
6. Internet Gateway, route tables, subnets, VPC

---

## Author

**Firoj**: Junior DevOps Engineer
