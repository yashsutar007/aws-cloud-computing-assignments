# ASSIGNMENT 1 - Linux User Management & Automation on AWS EC2

## 📌 Overview
This project demonstrates user management, role-based access control, secure SSH authentication, and automation using shell scripting on an Ubuntu EC2 instance.

It simulates real-world DevOps practices by implementing controlled access for multiple users and automating system maintenance tasks.

---

## 🚀 Features
- Role-based user creation (admin, developer, readonly)
- Controlled sudo permissions using visudo
- Secure SSH key-based authentication
- Bash script for automated system updates
- Logging of update activity
- Cron job scheduling for daily automation

---

## 🛠️ Tech Stack
- AWS EC2
- Ubuntu Linux
- Bash Scripting
- Cron Jobs
- SSH

---

## 📂 Project Structure
.
├── scripts/
├── screenshots/
├── report/
└── README.md


---

## ⚙️ Setup Steps
1. Launch Ubuntu EC2 instance
2. Connect using SSH
3. Create users:
   - admin-user
   - dev-user
   - readonly-user
4. Configure sudo access using visudo
5. Set up SSH key authentication
6. Create `system-update.sh` script
7. Schedule cron job for automation

---

## 🧾 Automation Script
```bash
#!/bin/bash

echo "System update started at $(date)" >> update.log

sudo apt update -y >> update.log 2>&1
sudo apt upgrade -y >> update.log 2>&1

echo "System update completed at $(date)" >> update.log

📚 Key Learnings
Importance of least privilege access
Secure authentication using SSH keys
Automating repetitive system tasks
Real-world Linux system administration
```


# ASSIGNMENT 2 - linux-log-analysis-monitoring

## Overview
This project demonstrates Linux system monitoring, log analysis, log rotation, and automation using Bash scripting and cron jobs on an Ubuntu server.

The assignment simulates real-world Linux administration and DevOps monitoring tasks by analyzing system logs, monitoring disk usage, automating alerts, and managing log files efficiently.

---

## Features

- Log rotation using logrotate
- Weekly log rotation with 4-week retention
- Log analyzer script for detecting system errors
- Disk monitoring and alert generation
- Automated monitoring using cron jobs
- Bash scripting for system administration tasks

---

## Technologies Used

- Ubuntu Linux
- Bash Scripting
- Cron Jobs
- Logrotate
- Linux System Logs
- AWS EC2

---

## Project Structure

```text
linux-log-analysis-monitoring/
│
├── README.md
│
├── report/
│   └── assignment-2-report.pdf
│
├── screenshots/
│   ├── 01-application-log.png
│   ├── 02-logrotate-config.png
│   ├── 03-logrotate-output.png
│   ├── 04-log-analyzer-script.png
│   ├── 05-log-analyzer-output.png
│   ├── 06-disk-monitor-script.png
│   ├── 07-disk-monitor-output.png
│   └── 08-cron-jobs.png
│
├── scripts/
│   ├── log-analyzer.sh
│   └── disk-monitor.sh
│
└── configs/
    └── application-logrotate.conf
```


# ASSIGNMENT 3 - aws-vpc-design-subnetting

## Overview
This project demonstrates AWS VPC design and subnetting by creating a custom Virtual Private Cloud with public and private subnets across multiple Availability Zones.

The project simulates real-world cloud networking architecture used in production environments for secure and scalable infrastructure deployment.

---

## Features

- Custom VPC creation
- Public and private subnet configuration
- Multi-AZ subnet architecture
- Internet Gateway attachment
- Route table configuration
- Subnet association management
- AWS networking architecture design

---

## Technologies Used

- AWS VPC
- AWS Subnets
- Internet Gateway
- Route Tables
- AWS Networking
- Ubuntu EC2

---

## Architecture Design

- VPC CIDR: `10.0.0.0/16`

### Public Subnets
- Public Subnet AZ-1: `10.0.1.0/24`
- Public Subnet AZ-2: `10.0.2.0/24`

### Private Subnets
- Private Subnet AZ-1: `10.0.11.0/24`
- Private Subnet AZ-2: `10.0.12.0/24`

---

## Project Structure

```text
aws-vpc-design-subnetting/
│
├── README.md
│
├── report/
│   └── assignment-3-report.pdf
│
├── screenshots/
│   ├── 01-vpc-created.png
│   ├── 02-public-subnet-az1.png
│   ├── 03-public-subnet-az2.png
│   ├── 04-private-subnet-az1.png
│   ├── 05-private-subnet-az2.png
│   ├── 06-internet-gateway.png
│   ├── 07-route-table-public.png
│   ├── 08-route-table-private.png
│   ├── 09-subnet-associations.png
│   ├── 10-vpc-resource-map.png
│   └── 11-architecture-diagram.png
│
└── architecture/
    └── architecture-diagram.png
```


# Assignment 4 - NAT Gateway Implementation

## Objective

Implement NAT Gateway architecture to provide secure internet access to private subnet EC2 instances.

## Components Used

- AWS VPC
- NAT Gateway
- Elastic IP
- Public EC2 (Bastion Host)
- Private EC2
- Route Tables

## Workflow

Internet
↓
Internet Gateway
↓
Public Subnet
↓
NAT Gateway
↓
Private Route Table
↓
Private EC2

## Verification

### Internet Connectivity Test

```bash
curl https://api.ipify.org
```


# Assignment 5 - Bastion Host Setup

## Objective

Implement a Bastion Host architecture in AWS to securely access a private EC2 instance using SSH Agent Forwarding.

---

## Architecture

Laptop
↓ SSH
Bastion Host (Public Subnet)
↓ SSH Agent Forwarding
Private EC2 (Private Subnet)

---

## Components Used

* AWS VPC
* Public Subnet
* Private Subnet
* Internet Gateway
* EC2 Instances
* Security Groups
* SSH Agent Forwarding

---

## Security Configuration

### Bastion Security Group

Inbound:

* SSH (22) → My Public IP

### Private EC2 Security Group

Inbound:

* SSH (22) → Bastion Security Group

---

## SSH Configuration

Configured SSH ProxyJump and Agent Forwarding using:

~/.ssh/config

This allowed secure access to the private EC2 without copying private keys to AWS instances.

---

## Verification

Successfully connected:

Laptop
→ Bastion Host
→ Private EC2

Verified secure access through SSH Agent Forwarding.

---

## Learning Outcomes

* Bastion Host Architecture
* Public and Private Networking
* Security Group Referencing
* SSH Agent Forwarding
* Secure Remote Administration

---

## Screenshots Included

* Bastion Host Details
* Bastion Security Group
* Private EC2 Details
* Private Security Group
* SSH Config File
* Bastion Login
* Bastion Jump to Private EC2


# AWS Assignment 6 - Hub and Spoke Architecture using AWS Transit Gateway

## Project Overview

This project demonstrates the implementation of a **Hub and Spoke network architecture** in Amazon Web Services (AWS) using **AWS Transit Gateway**. The architecture enables secure and centralized communication between multiple Virtual Private Clouds (VPCs), simplifying network management and improving scalability.

This assignment was completed as part of my Cloud Computing coursework.

---

## Objective

- Create one Hub VPC and two Spoke VPCs.
- Deploy an AWS Transit Gateway.
- Attach all VPCs to the Transit Gateway.
- Configure route tables for inter-VPC communication.
- Launch EC2 instances in each VPC.
- Verify connectivity between all VPCs using private IP addresses.

---

## Architecture Diagram

> Replace the image below with your architecture diagram.

<p align="center">
  <img src="architecture/hub-spoke-architecture.png" width="900">
</p>

---

## Network Topology

| Component | CIDR Block |
|------------|------------|
| Hub VPC | 10.1.0.0/16 |
| Spoke VPC 1 | 10.2.0.0/16 |
| Spoke VPC 2 | 10.3.0.0/16 |

---

## AWS Services Used

- Amazon VPC
- AWS Transit Gateway
- Amazon EC2
- Internet Gateway
- Route Tables
- Security Groups

---

## Project Structure

```
aws-assignment-6-hub-spoke-architecture/
│
├── README.md
├── Assignment_6_Hub_and_Spoke_Architecture_Report.pdf
│
├── architecture/
│   └── hub-spoke-architecture.png
│
└── screenshots/
    ├── 01-created-hub-vpc.png
    ├── 02-created-spoke-vpc-1.png
    ├── 03-created-spoke-vpc-2.png
    ├── ...
    └── 27-ping-output.png
```

---

## Implementation Steps

### 1. Created Hub VPC

- Hub VPC CIDR: **10.1.0.0/16**

---

### 2. Created Spoke VPCs

- Spoke VPC 1: **10.2.0.0/16**
- Spoke VPC 2: **10.3.0.0/16**

---

### 3. Created Subnets

Each VPC contains one subnet:

| VPC | Subnet |
|------|--------|
| Hub | 10.1.1.0/24 |
| Spoke 1 | 10.2.1.0/24 |
| Spoke 2 | 10.3.1.0/24 |

---

### 4. Configured Internet Gateway

An Internet Gateway was attached to the Hub VPC to provide internet connectivity.

---

### 5. Created AWS Transit Gateway

A Transit Gateway was deployed to act as the central router connecting all VPCs.

---

### 6. Attached VPCs to Transit Gateway

Created three Transit Gateway attachments:

- Hub Attachment
- Spoke 1 Attachment
- Spoke 2 Attachment

---

### 7. Configured Route Tables

Each VPC route table was updated with routes pointing to the Transit Gateway.

---

### 8. Launched EC2 Instances

One EC2 instance was launched in each VPC.

| Instance | Private IP |
|-----------|------------|
| Hub EC2 | 10.1.1.236 |
| Spoke 1 EC2 | 10.2.1.4 |
| Spoke 2 EC2 | 10.3.1.89 |

---

### 9. Verified Connectivity

Connectivity was successfully verified using the **ping** command.

- Hub → Spoke 1 ✅
- Hub → Spoke 2 ✅

This confirms successful inter-VPC communication through AWS Transit Gateway.

---

## Sample Screenshots

### Transit Gateway

<p align="center">
<img src="screenshots/09-transit-gateway-created.png" width="900">
</p>

---

### Transit Gateway Attachments

<p align="center">
<img src="screenshots/19-tgw-all-attachments.png" width="900">
</p>

---

### Route Table Configuration

<p align="center">
<img src="screenshots/23-hub-route-table.png" width="900">
</p>

---

### Connectivity Test

<p align="center">
<img src="screenshots/27-ping-output.png" width="900">
</p>

---

## Challenges Faced

- Understanding Transit Gateway routing.
- Configuring inter-VPC route tables correctly.
- Troubleshooting SSH connectivity.
- Verifying communication using private IP addresses.

---

## Learning Outcomes

Through this project, I learned how to:

- Design Hub and Spoke network architecture.
- Configure AWS Transit Gateway.
- Connect multiple VPCs.
- Configure VPC route tables.
- Launch EC2 instances.
- Verify inter-VPC communication.
- Understand centralized cloud networking.

---

## Conclusion

This project successfully demonstrates the implementation of a Hub and Spoke Architecture using AWS Transit Gateway. Multiple VPCs were connected through a centralized Transit Gateway, route tables were configured correctly, and communication between all VPCs was successfully verified. This architecture provides a scalable, secure, and efficient networking solution for cloud environments.


# Assignment 7 - VPC Peering and Network ACLs

## Overview

This project demonstrates how to establish private communication between two Amazon Virtual Private Clouds (VPCs) using **AWS VPC Peering**. Two VPCs with different CIDR blocks were created, connected through a VPC Peering Connection, and configured with custom route tables and Network ACLs. Connectivity between the VPCs was successfully verified using Amazon EC2 instances.

---

## Objective

- Create two VPCs with different CIDR blocks.
- Establish a VPC Peering Connection.
- Configure route tables for inter-VPC communication.
- Verify Network ACL configuration.
- Launch EC2 instances in both VPCs.
- Test connectivity using private IP addresses.

---

## AWS Services Used

- Amazon VPC
- Amazon EC2
- VPC Peering Connection
- Internet Gateway
- Route Tables
- Public Subnets
- Security Groups
- Network ACLs

---

## Network Design

### VPC-A

| Property | Value |
|----------|-------|
| CIDR Block | 10.10.0.0/16 |
| Public Subnet | 10.10.1.0/24 |
| EC2 Private IP | 10.10.1.26 |

### VPC-B

| Property | Value |
|----------|-------|
| CIDR Block | 10.20.0.0/16 |
| Public Subnet | 10.20.1.0/24 |
| EC2 Private IP | 10.20.1.89 |

---

## Project Architecture

```text
                         Internet
                             |
                 +-----------+-----------+
                 |                       |
             Internet Gateway      Internet Gateway
                 |                       |
          +------+-------+       +-------+------+
          |    VPC-A     |       |    VPC-B     |
          |10.10.0.0/16  |       |10.20.0.0/16  |
          |              |       |              |
          | PublicSubnet |       | PublicSubnet |
          |10.10.1.0/24  |       |10.20.1.0/24  |
          |              |       |              |
          | EC2-VPC-A    |       | EC2-VPC-B    |
          |10.10.1.26    |       |10.20.1.89    |
          +------+-------+       +-------+------+
                 \                     /
                  \                   /
                   \                 /
                  VPC Peering Connection
```

---

## Implementation Steps

1. Created **VPC-A** (10.10.0.0/16).
2. Created **VPC-B** (10.20.0.0/16).
3. Created one public subnet in each VPC.
4. Attached an Internet Gateway to both VPCs.
5. Created custom Route Tables.
6. Associated Route Tables with public subnets.
7. Launched Ubuntu EC2 instances.
8. Created and accepted a VPC Peering Connection.
9. Updated Route Tables with peering routes.
10. Verified Network ACL configuration.
11. Connected to EC2 using SSH.
12. Successfully tested connectivity using the `ping` command.

---

## Connectivity Test

The connectivity between EC2 instances was verified using private IP addresses.

Command used:

```bash
ping 10.20.1.89
```

Result:

- 11 packets transmitted
- 11 packets received
- 0% packet loss

This confirms that the VPC Peering Connection and routing configuration were successfully implemented.

---

## Project Structure

```
Assignment-7-VPC-Peering-Network-ACLs/
│
├── README.md
├── Report/
│   └── Assignment_7_Report.pdf
│
├── Screenshots/
│   ├── 01-created-vpc-a.png
│   ├── 02-created-vpc-b.png
│   ├── 03-subnet-vpc-a.png
│   ├── 04-subnet-vpc-b.png
│   ├── 05-igw-vpc-a.png
│   ├── 06-igw-vpc-b.png
│   ├── 07-route-table-vpc-a.png
│   ├── 08-route-table-vpc-b.png
│   ├── 09-ec2-vpc-a.png
│   ├── 10-ec2-vpc-b.png
│   ├── 11-vpc-peering.png
│   ├── 12-updated-route-table-vpc-a.png
│   ├── 13-updated-route-table-vpc-b.png
│   ├── 14-network-acl-vpc-a.png
│   ├── 15-network-acl-vpc-b.png
│   ├── 16-ssh-login.png
│   └── 17-connectivity-test.png
```

---

## Learning Outcomes

After completing this assignment, I learned how to:

- Design multiple VPCs with different CIDR blocks.
- Configure Internet Gateways and Route Tables.
- Launch EC2 instances inside custom VPCs.
- Establish secure communication using VPC Peering.
- Configure and verify Network ACLs.
- Test private communication between EC2 instances.
- Troubleshoot AWS networking issues related to routing and security.

---

## Challenges Faced

- SSH connectivity initially failed because the public IP address changed, requiring an update to the Security Group rule.
- Route tables had to be configured correctly in both VPCs to enable communication.
- Connectivity was verified only after confirming Security Groups, Route Tables, Internet Gateways, and VPC Peering configuration.

---

## Conclusion

This project successfully demonstrated the implementation of **AWS VPC Peering** for secure communication between two isolated VPCs. Custom networking components, including subnets, Internet Gateways, Route Tables, Security Groups, and Network ACLs, were configured correctly. Connectivity between EC2 instances was successfully verified using private IP addresses, demonstrating a working inter-VPC networking solution.


# ASSIGNMENT 8 - AWS Auto Scaling Web Servers

## 📌 Project Overview

This project demonstrates the implementation of a scalable and highly available web server infrastructure on AWS using:

- Amazon EC2
- EC2 Auto Scaling
- Application Load Balancer (ALB)
- Target Groups
- Launch Templates
- CloudWatch
- AWS Systems Manager (SSM)
- IAM
- Security Groups

The infrastructure automatically increases or decreases the number of EC2 instances based on CPU utilization.

---

## 🎯 Objective

The objective of this project is to:

- Deploy web server instances using Amazon EC2.
- Create a Launch Template for consistent EC2 instance configuration.
- Configure an Application Load Balancer to distribute HTTP traffic.
- Create a Target Group for EC2 instances.
- Configure an Auto Scaling Group with minimum, desired, and maximum capacity.
- Implement a target tracking scaling policy based on CPU utilization.
- Use AWS Systems Manager to remotely manage EC2 instances.
- Generate CPU load and verify automatic scaling.
- Monitor scaling activities using CloudWatch and Auto Scaling metrics.

---

## 🏗️ Architecture

```text
                        Internet
                           |
                           |
                      HTTP Port 80
                           |
                           v
              +-------------------------+
              | Application Load        |
              | Balancer                |
              | ALB-ASG-WebServer       |
              +------------+------------+
                           |
                           v
                 +-------------------+
                 | Target Group      |
                 | TG-ASG-WebServer  |
                 +---------+---------+
                           |
              +------------+------------+
              |                         |
              v                         v
       +-------------+           +-------------+
       | EC2 Instance|           | EC2 Instance|
       | Web Server  |           | Web Server  |
       +-------------+           +-------------+
              \                         /
               \                       /
                +---------------------+
                | Auto Scaling Group  |
                | ASG-ASG-WebServer   |
                | Min: 2              |
                | Desired: 2          |
                | Max: 5              |
                +----------+----------+
                           |
                           v
                 Average CPU Utilization
                           |
                           v
                  Target Tracking Policy
                           |
                           v
                 Launch / Remove EC2
```

---

# ASSIGNMENT 9 - S3 Lifecycle Management and Versioning

## 📌 Project Overview

This assignment demonstrates Amazon S3 object lifecycle management, object versioning, controlled public-read access using a bucket policy, and server access logging. The configuration was tested in the AWS Asia Pacific (Mumbai) Region (`ap-south-1`).

The AWS resources were deleted after testing to avoid ongoing charges. The report and policy JSON files are retained in this repository as implementation documentation.

## 🎯 Objective

- Create an S3 general-purpose bucket.
- Enable bucket versioning and verify that multiple versions of the same object are retained.
- Configure lifecycle transitions to S3 Standard-IA after 30 days and S3 Glacier Flexible Retrieval after 90 days.
- Configure object expiration after 365 days and cleanup of noncurrent versions.
- Grant public read access only to objects under the `public/` prefix.
- Enable S3 server access logging, verify log delivery, and clean up AWS resources after evidence collection.

## 🛠️ AWS Services and Concepts Used

- Amazon S3 general-purpose buckets
- S3 Versioning
- S3 Lifecycle rules
- S3 Standard-IA
- S3 Glacier Flexible Retrieval
- S3 bucket policies and Block Public Access settings
- S3 Server Access Logging
- Chrome Incognito for anonymous public-access verification

## 🏗️ Logical Architecture

```text
                         Test user / browser
                           |             |
               Public URL  |             | Private object URL
                           v             v
                 +--------------------------------+
                 | Source S3 bucket               |
                 | assignment-09-amzn-s3-bucket  |
                 |                                |
                 | public/                        |
                 |   public-demo.txt              |
                 |   Public read only             |
                 |                                |
                 | version-demo.txt               |
                 |   Private; two object versions |
                 +----------------+---------------+
                                  |
                                  | Server access logs
                                  | prefix: access-logs/
                                  v
                 +--------------------------------+
                 | Logging destination bucket     |
                 | assignment-09-amzn-s3-logs-... |
                 +--------------------------------+

                 Lifecycle policy (configured):
                 Day 30  -> S3 Standard-IA
                 Day 90  -> S3 Glacier Flexible Retrieval
                 Day 365 -> Expire current object version
```

## ⚙️ Implementation Summary

### 1. Created the Source Bucket

- **Bucket name:** `assignment-09-amzn-s3-bucket`
- **AWS Region:** Asia Pacific (Mumbai), `ap-south-1`
- **Bucket type:** General purpose
- Kept default encryption enabled.
- Kept ACLs disabled / Bucket owner enforced.
- Kept Block Public Access enabled initially; later adjusted only the bucket-policy-related blocking settings needed for the specific public-read policy.

### 2. Enabled and Tested Versioning

Enabled S3 Bucket Versioning from **Properties → Bucket Versioning**.

Uploaded `version-demo.txt`, changed its contents, and uploaded the modified file with the same key. In the S3 console, **Show versions** displayed two entries with different Version IDs, verifying that S3 retained multiple versions rather than overwriting the previous version permanently.

### 3. Configured Lifecycle Management

Created the enabled lifecycle rule `a9-lifecycle-30-90-365`, scoped to the entire bucket.

| Action | Configured timing |
|---|---|
| Transition current objects to S3 Standard-IA | 30 days after object creation |
| Transition current objects to S3 Glacier Flexible Retrieval | 90 days after object creation |
| Expire current object versions | 365 days after object creation |
| Permanently delete noncurrent versions | 365 days after they become noncurrent |

The rule was saved and verified in the S3 Lifecycle configuration page.

**Lifecycle note:** The console displayed a default minimum object size of 128 KB for transitions. The small demonstration files were used to demonstrate versioning and access controls, not to observe real storage-class transitions. The lifecycle rule was configured, but actual transitions were not observed during this short test because the files were small and had not aged to the configured thresholds.

With versioning enabled, expiration of a current version generally creates a delete marker; older noncurrent versions are handled separately by the configured noncurrent-version expiration action.

### 4. Configured Public Read Access for One Prefix

Created the `public/` folder and uploaded `public-demo.txt`.

Applied a bucket policy granting only `s3:GetObject` to:

```text
arn:aws:s3:::assignment-09-amzn-s3-bucket/public/*
```

The policy does not grant public upload, delete, or bucket-list permissions. ACL-based public access was not used.

**Verification performed:**
- Opened `public/public-demo.txt` using the clean S3 object URL in an Incognito window; the file contents displayed without signing in.
- Tested the root-level `version-demo.txt` URL; the user reported that the private-object test returned access denied.

### 5. Enabled Server Access Logging

Created a separate destination bucket in the same account and Region.

- **Source bucket:** `assignment-09-amzn-s3-bucket`
- **Destination bucket:** `assignment-09-amzn-s3-logs-181026-5842`
- **Destination prefix:** `access-logs/`
- **Log object key format:** Default format

Server access logging was enabled and the configuration was verified in the source bucket's Properties page. Four log objects were subsequently observed under the `access-logs/` prefix, confirming successful log delivery during the test.

## 📄 Deliverables

The report and policy JSON documents are stored in the [Assignment 9 folder](https://github.com/yashsutar007/aws-cloud-computing-assignments/tree/main/Assignment%209).

- `Assignment_09_S3_Lifecycle_Management_and_Versioning_Report.pdf` — implementation report with screenshots and verification results.
- `Assignment_09_S3_Lifecycle_Management_and_Versioning_Report.docx` — editable report, if included in the folder.
- `lifecycle-policy.json` — lifecycle rule configuration JSON.
- `bucket-policy-public-folder.json` — bucket policy JSON restricted to the `public/*` prefix.

Screenshots used as evidence cover bucket creation, versioning, lifecycle configuration, bucket policy, the public object and access test, the logging destination, enabled logging, and delivered access logs.

## 🧹 Cleanup

After collecting the screenshots and JSON deliverables:

1. Disabled server access logging on the source bucket.
2. Emptied the versioned source bucket, including object versions and delete markers.
3. Deleted `assignment-09-amzn-s3-bucket`.
4. Emptied the logging destination bucket after saving evidence of the delivered logs.
5. Deleted `assignment-09-amzn-s3-logs-181026-5842`.

Both buckets were deleted after the test. The configuration is therefore documented by the saved report and screenshots; the live resources are no longer present in AWS.

## 📚 Key Learnings

- S3 Versioning preserves previous object versions and supports recovery from overwrites.
- Lifecycle rules automate storage-class transitions and expiration based on object age.
- Versioned bucket expiration and noncurrent-version deletion are different lifecycle operations.
- Bucket policies can restrict public object reads to a specific prefix instead of exposing the entire bucket.
- Public access should be granted narrowly and only to intentionally public content.
- S3 server access logs should use a separate destination bucket; log delivery can be delayed.
- Versioned buckets require care during cleanup because previous versions and delete markers must also be removed.

## 📖 References

- [Amazon S3 Lifecycle Management](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html)
- [Using Versioning in S3 Buckets](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html)
- [S3 Lifecycle Rule Elements](https://docs.aws.amazon.com/AmazonS3/latest/userguide/intro-lifecycle-rules.html)
- [Amazon S3 Server Access Logging](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ServerLogs.html)


# AWS Assignment 10 - RDS Database Setup and Management

## Overview

This assignment demonstrates how to provision and manage a MySQL database using **Amazon Relational Database Service (Amazon RDS)** and connect to it securely from an **Amazon EC2** instance. The practical covers network access control, database creation, SQL operations, automated backups, and database monitoring.

The database was deployed in the AWS Asia Pacific (Mumbai) Region (`ap-south-1`) inside the Default VPC. It was configured as a private database and was accessed from an Ubuntu EC2 instance through the VPC network.

## Objectives

- Launch an EC2 instance to act as the database client.
- Configure separate Security Groups for EC2 access and RDS MySQL access.
- Create a private Amazon RDS for MySQL DB instance.
- Configure automated backups and review backup status.
- Connect to RDS from EC2 using the MySQL command-line client.
- Create a database, relational tables, and sample records.
- Execute SQL queries for retrieval, filtering, sorting, joining, updating, deleting, and aggregation.
- Review RDS monitoring metrics in the AWS console.

## AWS Services and Technologies Used

- Amazon RDS for MySQL
- Amazon EC2
- Amazon VPC and default subnets
- EC2 Security Groups
- AWS-managed EC2 Instance Connect prefix list
- MySQL 8.4.11 command-line client and server
- Amazon CloudWatch / RDS Monitoring
- Ubuntu Linux
- SQL

## Architecture

```text
                         AWS Region: ap-south-1 (Mumbai)

                 Default VPC: vpc-055efadc90488fe4

  Laptop / AWS Console
          |
          | Browser-based EC2 Instance Connect
          v
  +---------------------------------------+
  | EC2 Ubuntu instance                   |
  | Name: a10-rds-client-ec2              |
  | Type: t3.micro                        |
  | Security Group: A10-EC2-SSH-SG        |
  | MySQL command-line client             |
  +-------------------+-------------------+
                      |
                      | MySQL over TCP 3306
                      | Private VPC networking
                      | RDS SG allows EC2 SG as source
                      v
  +---------------------------------------+
  | Amazon RDS for MySQL                  |
  | Identifier: a10-mysql-db              |
  | Engine: MySQL 8.4.11                  |
  | Deployment: Single-AZ                 |
  | Publicly accessible: No               |
  | Security Group: A10-RDS-MySQL-SG      |
  | Automated backup retention: 1 day     |
  +-------------------+-------------------+
                      |
                      v
              company_db database
               /             \
              v               v
       departments         employees
```

## Network and Security Configuration

### VPC

| Property | Value |
|---|---|
| Region | Asia Pacific (Mumbai), `ap-south-1` |
| VPC | Default VPC, `vpc-055efadc90488fe4` |
| EC2 Availability Zone | `ap-south-1b` |
| RDS Availability Zone | `ap-south-1b` |
| RDS public accessibility | No |
| MySQL port | TCP `3306` |

### EC2 Security Group

| Property | Value |
|---|---|
| Name | `A10-EC2-SSH-SG` |
| Security Group ID | `sg-069608583e72852f7` |
| Inbound | SSH, TCP port `22` |
| Inbound source | AWS-managed prefix list `com.amazonaws.ap-south-1.ec2-instance-connect` (`pl-0fa83cebf909345ca`) |
| Outbound | Default outbound rule retained |

The SSH inbound rule allows the regional EC2 Instance Connect service to reach the instance. SSH was not opened to `0.0.0.0/0`.

### RDS Security Group

| Property | Value |
|---|---|
| Name | `A10-RDS-MySQL-SG` |
| Security Group ID | `sg-0ad4a499ef47de50d` |
| Inbound | MySQL/Aurora, TCP port `3306` |
| Inbound source | EC2 Security Group `sg-069608583e72852f7` |
| Outbound | Default outbound rule retained |

The RDS Security Group references the EC2 Security Group as its source. This allows MySQL traffic from instances associated with the approved EC2 Security Group rather than exposing the database to the public internet.

## EC2 Configuration

| Property | Value |
|---|---|
| Instance name | `a10-rds-client-ec2` |
| Instance ID | `i-003b761e72acc262e` |
| Instance type | `t3.micro` |
| Operating system | Ubuntu Linux |
| Availability Zone | `ap-south-1b` |
| Private IPv4 address | `172.31.8.184` |
| Public IPv4 address at the time of the practical | `16.4.41.47` |
| Access method | Browser-based EC2 Instance Connect |

The MySQL command-line client was installed on the EC2 instance and its version was verified:

```bash
sudo apt update
sudo apt install mysql-client -y
mysql --version
```

The installed client reported version `8.4.11`.

## RDS Configuration

| Property | Value |
|---|---|
| DB instance identifier | `a10-mysql-db` |
| Engine | MySQL Community Edition |
| Engine version | `8.4.11` |
| DB instance class | `db.t3.micro` |
| Deployment | Single-AZ |
| Availability Zone | `ap-south-1b` |
| Allocated storage | `20 GiB` |
| Storage type | General Purpose SSD (`gp3`) |
| Encryption | Enabled |
| Public accessibility | No |
| Initial database | `a10db` |
| Master username | `dbadmin` |
| Port | `3306` |
| Automated backups | Enabled |
| Backup retention configured | **1 day** |
| Enhanced Monitoring | Disabled |

The RDS endpoint used during the practical was:

```text
a10-mysql-db.cpgmaqa8a2d6.ap-south-1.rds.amazonaws.com
```

The endpoint is included here as implementation evidence. The RDS instance should be deleted after the practical if it is no longer needed.

### Configuration deviations

The assignment specification requested **Multi-AZ for production** and **seven-day automated backup retention**. The completed lab used **Single-AZ** and **one-day backup retention**:

- **Single-AZ:** Selected for this temporary practical to limit resource cost. Multi-AZ is the recommended deployment approach when production high availability and automatic failover are required.
- **One-day backup retention:** The AWS account's current plan/console configuration prevented selection of seven days during this exercise. Automated backups were enabled and verified with one-day retention. Therefore, the seven-day requirement was not met.

These deviations are recorded explicitly and are not represented as completed requirements.

## Connecting EC2 to RDS

The MySQL client was used from the EC2 terminal to connect to the private RDS endpoint:

```bash
mysql --ssl-mode=REQUIRED \
  -h a10-mysql-db.cpgmaqa8a2d6.ap-south-1.rds.amazonaws.com \
  -P 3306 \
  -u dbadmin \
  -p
```

The password was entered interactively and was not stored in this repository.

The connection was verified with:

```sql
SELECT VERSION();
SHOW DATABASES;
USE a10db;
SELECT DATABASE();
```

The server returned MySQL version `8.4.11`, listed the initial `a10db` database and system databases, and confirmed `a10db` as the selected database.

> Do not commit database passwords, private keys, access keys, or other credentials to GitHub.

## Database Design

A separate database named `company_db` was created for the SQL exercises. It contains two related tables:

- `departments`: stores department identifiers and unique department names.
- `employees`: stores employee details and references `departments.department_id` through a foreign key.

### Create database and tables

```sql
CREATE DATABASE IF NOT EXISTS company_db;
USE company_db;

CREATE TABLE departments (
    department_id INT PRIMARY KEY,
    department_name VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE,
    salary DECIMAL(10,2),
    hire_date DATE,
    department_id INT,
    FOREIGN KEY (department_id)
        REFERENCES departments(department_id)
);
```

### Insert sample data

```sql
INSERT INTO departments (department_id, department_name)
VALUES
    (1, 'Engineering'),
    (2, 'Human Resources'),
    (3, 'Finance');

INSERT INTO employees
    (employee_id, first_name, last_name, email,
     salary, hire_date, department_id)
VALUES
    (101, 'Aarav', 'Shah', 'aarav@example.com',
     65000.00, '2024-01-15', 1),
    (102, 'Diya', 'Patel', 'diya@example.com',
     58000.00, '2023-11-20', 1),
    (103, 'Kabir', 'Mehta', 'kabir@example.com',
     52000.00, '2024-03-10', 2),
    (104, 'Anaya', 'Desai', 'anaya@example.com',
     61000.00, '2022-08-01', 3),
    (105, 'Ishaan', 'Kulkarni', 'ishaan@example.com',
     47000.00, '2025-02-12', 2);
```

### SQL queries performed

**1. Retrieve all employees**

```sql
SELECT * FROM employees;
```

**2. Filter employees with salary greater than 55,000**

```sql
SELECT first_name, last_name, salary
FROM employees
WHERE salary > 55000;
```

This returned three employees before the later update and delete operations: Aarav, Diya, and Anaya.

**3. Sort employees by salary in descending order**

```sql
SELECT first_name, last_name, salary
FROM employees
ORDER BY salary DESC;
```

**4. Join employees with departments**

```sql
SELECT
    e.employee_id,
    e.first_name,
    e.last_name,
    d.department_name,
    e.salary
FROM employees e
JOIN departments d
    ON e.department_id = d.department_id;
```

The inner join returned the five inserted employees with their department names.

**5. Update an employee salary**

```sql
UPDATE employees
SET salary = 68000
WHERE employee_id = 101;

SELECT *
FROM employees
WHERE employee_id = 101;
```

The salary for employee `101` (Aarav Shah) changed from `65000.00` to `68000.00`.

**6. Delete an employee record**

```sql
DELETE FROM employees
WHERE employee_id = 105;

SELECT * FROM employees;
```

One record, employee `105` (Ishaan Kulkarni), was deleted. Four employee records remained.

**7. Count employees in each department**

```sql
SELECT
    d.department_name,
    COUNT(e.employee_id) AS total_employees
FROM departments d
LEFT JOIN employees e
    ON d.department_id = e.department_id
GROUP BY d.department_id, d.department_name;
```

Final result:

| Department | Employee count |
|---|---:|
| Engineering | 2 |
| Finance | 1 |
| Human Resources | 1 |
| **Total** | **4** |

## Automated Backups

Automated backups were enabled for `a10-mysql-db`. The RDS Automated backups page showed an active backup record, and the backup details showed an available restorable time range.

| Property | Observed configuration |
|---|---|
| Source database | `a10-mysql-db` |
| Engine version | `8.4.11` |
| Backup status | Active |
| Backup retention period | 1 day |
| Encryption | Enabled |
| Availability Zone | `ap-south-1b` |

The configured retention period was one day, not the seven days specified in the assignment. The backup and restore information was inspected in the RDS console. A restore operation was not performed as part of this practical.

## RDS Monitoring

The RDS Monitoring tab was inspected after the SQL workload was executed. The captured console metrics included:

- `CPUUtilization`
- `DatabaseConnections`
- `DiskQueueDepth`
- `EBSByteBalance%`
- `EBSIOBalance%`
- `FreeableMemory`
- `FreeStorageSpace`
- `DataVolumeIOPSExceededCheck`
- `DataVolumeThroughputExceededCheck`

The monitoring screenshot showed database connection activity and available storage/memory metrics. These are CloudWatch/RDS monitoring metrics; the graph values reflect the activity and time range visible in the screenshot and should not be treated as permanent performance benchmarks.

## Screenshots and Evidence

The repository contains 18 screenshots documenting the implementation:

| Screenshot | Evidence |
|---|---|
| `A10-01-EC2-SSH-Security-Group.png` | EC2 SSH Security Group and EC2 Instance Connect source |
| `A10-02-RDS-MySQL-Security-Group.png` | RDS MySQL Security Group |
| `A10-03-EC2-Instance-Ready.png` | EC2 instance running and ready |
| `A10-04-EC2-Instance-Connect.png` | Successful browser-based EC2 connection |
| `A10-05-RDS-Database-Configuration.png` | RDS database configuration |
| `A10-06-RDS-Automated-Backup-1-Day.png` | Automated backup setting at creation |
| `A10-07-RDS-Connectivity-Details.png` | RDS endpoint, port, VPC, and security group |
| `A10-08-MySQL-Client-Installed.png` | MySQL client installation and version |
| `A10-09-EC2-to-RDS-Connection.png` | Successful EC2-to-RDS connection and verification |
| `A10-10-Database-Creation.png` | `company_db` creation and selection |
| `A10-11-Table-Creation.png` | Table creation and table descriptions |
| `A10-12-Sample-Data-Insertion.png` | Department and employee sample records |
| `A10-13-Select-Filter-Sort.png` | SELECT, WHERE, and ORDER BY results |
| `A10-14-SQL-Join-Query.png` | Employee and department JOIN result |
| `A10-15-SQL-Update-Delete.png` | UPDATE and DELETE results |
| `A10-16-Department-Statistics.png` | Department-wise employee counts |
| `A10-17-RDS-Automated-Backups.png` | Automated backup details and restorable time range |
| `A10-18-RDS-Monitoring-Metrics.png` | RDS monitoring metrics |

## Suggested Repository Structure

```text
Assignment-10-RDS-Database-Setup-and-Management/
│
├── README.md
├── Assignment_10_RDS_Database_Setup_and_Management_Report.docx
├── Assignment_10_Screenshots.zip
│
└── screenshots/
    ├── A10-01-EC2-SSH-Security-Group.png
    ├── A10-02-RDS-MySQL-Security-Group.png
    ├── A10-03-EC2-Instance-Ready.png
    ├── A10-04-EC2-Instance-Connect.png
    ├── A10-05-RDS-Database-Configuration.png
    ├── A10-06-RDS-Automated-Backup-1-Day.png
    ├── A10-07-RDS-Connectivity-Details.png
    ├── A10-08-MySQL-Client-Installed.png
    ├── A10-09-EC2-to-RDS-Connection.png
    ├── A10-10-Database-Creation.png
    ├── A10-11-Table-Creation.png
    ├── A10-12-Sample-Data-Insertion.png
    ├── A10-13-Select-Filter-Sort.png
    ├── A10-14-SQL-Join-Query.png
    ├── A10-15-SQL-Update-Delete.png
    ├── A10-16-Department-Statistics.png
    ├── A10-17-RDS-Automated-Backups.png
    └── A10-18-RDS-Monitoring-Metrics.png
```

Adjust the folder paths above to match the actual repository layout when adding the files.

## Cleanup

After collecting the report and screenshot evidence, the following resources should be removed if they are no longer needed:

1. Delete the RDS DB instance without creating a final snapshot or retaining automated backups, if no recovery copy is required.
2. Check the RDS Automated backups page and delete any retained automated backups associated with this practical.
3. Delete any assignment-related manual RDS snapshots.
4. Terminate the EC2 instance.
5. Verify whether its EBS root volume was deleted automatically; delete only leftover Assignment 10 volumes that are no longer required.
6. Delete Assignment 10 EBS snapshots, if any.
7. Release any unused Elastic IP allocated specifically for this practical, if one exists.
8. Delete `A10-RDS-MySQL-SG` and then `A10-EC2-SSH-SG` after their dependencies have been removed.

Do not delete the Default VPC, default subnets, Default Security Group, Internet Gateway, or AWS-managed EC2 Instance Connect prefix list. These are not Assignment 10 resources and may be used by other coursework.

**Cleanup verification:** Confirm the current AWS Mumbai region no longer contains the Assignment 10 RDS instance, EC2 instance, retained backups, snapshots, leftover EBS volumes, or custom Security Groups before marking cleanup as complete. This README describes the cleanup procedure; the cleanup completion status should only be marked after checking the AWS console.

## Key Learnings

- Amazon RDS provides a managed relational database service without requiring manual database-server administration.
- EC2 and RDS can communicate privately within the same VPC.
- Security Group references help restrict database access to approved application instances.
- MySQL databases use tables, primary keys, foreign keys, and SQL queries to manage related data.
- `SELECT`, `WHERE`, `ORDER BY`, `JOIN`, `UPDATE`, `DELETE`, `COUNT`, and `GROUP BY` are useful database operations.
- RDS automated backups support recovery and point-in-time restore within the configured retention window.
- RDS/CloudWatch metrics help monitor CPU, connections, storage, memory, and I/O activity.
- Temporary cloud resources should be cleaned up after testing to reduce avoidable charges.

## Conclusion

This assignment demonstrated the setup and management of a private Amazon RDS for MySQL database accessed from an EC2 instance. Separate Security Groups were configured for SSH access and MySQL access, the MySQL client was installed on EC2, and connectivity to RDS was verified. A relational `company_db` database was created with `departments` and `employees` tables, and sample SQL operations were executed successfully. Automated backups were enabled and inspected, and RDS monitoring metrics were reviewed.

The practical used Single-AZ deployment and one-day backup retention. These differ from the production Multi-AZ recommendation and seven-day retention requirement, respectively, and are documented as limitations.

## References

- [Amazon RDS Getting Started](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_GettingStarted.html)
- [Working with Amazon RDS Automated Backups](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.html)
- [Creating an Amazon RDS DB Instance](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_CreateDBInstance.html)
- [Connecting to a MySQL DB Instance from a MySQL Client](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ConnectToInstance.html)
- [Monitoring Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/MonitoringOverview.html)
- [EC2 Instance Connect](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-linux-inst-eic.html)


# Assignment 11 - Docker Containerization on AWS EC2

## Overview
This assignment demonstrates containerizing a Node.js and Express web application on an Ubuntu Amazon EC2 instance, publishing the image to Docker Hub, and deploying a multi-container Node.js + MySQL 8.4 stack with Docker Compose, a custom bridge network, health checks, and persistent storage.

The lab was deployed in the AWS Asia Pacific (Mumbai) Region (`ap-south-1`). Because the home network repeatedly blocked direct SSH and browser-based EC2 Instance Connect access, the instance was configured with an IAM role (`EC2-SSM-Role`) and accessed through **AWS Systems Manager Session Manager**.

## Objectives
- Launch an Ubuntu EC2 instance and configure browser-based remote access using IAM and Systems Manager.
- Install and verify Docker Engine and Docker Compose, then test with the official `hello-world` image.
- Build a Node.js/Express application with a non-root `Dockerfile` based on `node:26-alpine`.
- Run the container, expose port `3000`, and verify the `/health` endpoint, logs, and browser output.
- Push versioned image tags (`v1` and `latest`) to Docker Hub.
- Deploy a multi-container Node.js + MySQL 8.4 stack using Docker Compose with health checks, a bridge network, and a named volume.
- Verify service health, database connectivity, logs, and data persistence across container recreation.

## Tech Stack
- **AWS:** Amazon EC2 (`t3.micro`), Default VPC (`ap-south-1`), IAM, Systems Manager Session Manager (SSM Agent `3.3.4793.0`)
- **OS:** Ubuntu `26.04.1 LTS` (`resolute`)
- **Containers:** Docker Engine `29.10.2` (build `57d3ebd`), Docker Compose `v5.8.1`, Docker Hub
- **Application & Database:** Node.js `26` (`v26.15.1` runtime), Express, MySQL `8.4.13`

## Architecture
```text
Operator / Browser
   |                             |
   | SSM over HTTPS              | HTTP :3000
   v                             v
+-------------------------------------------------------------+
| AWS Region: ap-south-1 (Mumbai)                             |
| Default VPC: vpc-055efadc90488fe4                           |
|                                                             |
|  Amazon EC2: a11-dockers-ec2 (t3.micro, ap-south-1b)        |
|  Ubuntu 26.04.1 LTS | IAM Role: EC2-SSM-Role                |
|                                                             |
|  +-----------------------+       +-----------------------+  |
|  | Docker App Container  |       | MySQL Container       |  |
|  | a11-compose-web       | ----> | a11-mysql             |  |
|  | Node.js 26 + Express  |bridge | MySQL 8.4.13          |  |
|  | Port 3000 -> 3000     |network| Internal port 3306    |  |
|  | a11-compose-app:v1    |       | Volume: mysql_data    |  |
|  +-----------------------+       +-----------------------+  |
+-------------------------------------------------------------+
                               |
                               v
         Docker Hub: yashsutar005/a11-node-app (v1, latest)
```

## AWS & Environment Setup
| Component | Value |
|---|---|
| Region / VPC | Asia Pacific (Mumbai), `ap-south-1` / `vpc-055efadc90488fe4` |
| EC2 Instance | `a11-dockers-ec2` (`i-0a5ac2effa181f523`), `t3.micro`, `ap-south-1b` |
| IP Addresses | Private: `172.31.1.9` / Public (at capture): `3.108.58.199` |
| Status Checks | `3/3` checks passed |
| IAM Role | `EC2-SSM-Role` (trusted service: `ec2.amazonaws.com`, action: `sts:AssumeRole`) |
| IAM Policy | `AmazonSSMManagedInstanceCore` (AWS managed) |
| Remote Access | SSM Fleet Manager `Online` (Agent `3.3.4793.0`) + Session Manager terminal |
| App Endpoint | `http://3.108.58.199:3000` (at capture time) |

## Part 1: Docker Installation & Verification
Installed Docker from Ubuntu packages, enabled the service, validated daemon connectivity with `hello-world`, and checked installed versions:

```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
docker run hello-world
docker --version && docker compose version && docker ps -a
```

- `hello-world` pulled from Docker Hub, printed `"Hello from Docker!"`, and exited with status `0`.
- Reported versions: Docker `29.10.2` (build `57d3ebd`) and Docker Compose `v5.8.1`.

## Part 2: Single-Container Node.js App & Dockerfile
Created `single-app/` containing `.dockerignore`, `Dockerfile`, `package.json`, and `server.js`.

### Dockerfile Summary
```dockerfile
FROM node:26-alpine
WORKDIR /usr/src/app
COPY package.json ./
RUN npm install --omit=dev
COPY server.js ./
RUN chown -R node:node /usr/src/app
USER node
EXPOSE 3000
CMD ["npm", "start"]
```
Key practices: lightweight `node:26-alpine` base image, copying `package.json` before source code for layer caching, installing production dependencies only (`--omit=dev`), and running as the built-in non-root `node` user.

### Build, Run & Verify
```bash
docker build -t a11-node-app:v1 .
docker images
docker run -d --name a11-web -p 3000:3000 a11-node-app:v1
docker ps
curl -i http://localhost:3000/health
docker logs a11-web
```

- BuildKit finished `11/11` steps (`a11-node-app:v1`, ID `cdb32af53664`, `66.9 MB` content size / `276 MB` disk usage).
- `GET /health` returned `HTTP/1.1 200 OK` with JSON containing `status: "ok"`, container ID (`27c493a119e6`), `nodeVersion: "v26.15.1"`, and a UTC timestamp.
- Browser check at `http://3.108.58.199:3000` displayed **"AWS Assignment 11: Dockerized Node.js App"** and confirmed execution inside a container.

## Part 3: Docker Hub Publication
| Property | Value |
|---|---|
| Username / Repository | `yashsutar005` / `a11-node-app` |
| Repository URL | `https://hub.docker.com/r/yashsutar005/a11-node-app` |
| Tags Pushed | `v1`, `latest` |
| Platform / Size | `linux/amd64` / `63.81 MB` (compressed) |
| Digest | `sha256:cdb32af5366468e2a2b2fe34ec97a1a33d5021cfcbe418a5bc9d8f6c71e176d7` |

```bash
# Authenticate using a Personal Access Token (PAT) at the password prompt
docker login --username yashsutar005
docker tag a11-node-app:v1 yashsutar005/a11-node-app:v1
docker tag a11-node-app:v1 yashsutar005/a11-node-app:latest
docker push yashsutar005/a11-node-app:v1
docker push yashsutar005/a11-node-app:latest
```

Both tags appeared on the Docker Hub Tags page with matching digest prefix `9731aabd1a0a` and compressed size `63.81 MB`.

## Part 4: Multi-Container Deployment (Docker Compose)
Created `compose-app/` with `docker-compose.yml`, `.env` (excluded from Git), `.env.example`, and an `app/` subdirectory.

### Service Design
| Component | Configuration |
|---|---|
| `app` (`a11-compose-web`) | Built from `./app/Dockerfile` (`a11-compose-app:v1`), port `3000:3000`, `restart: unless-stopped`, waits on `db` (`condition: service_healthy`) |
| `db` (`a11-mysql`) | Image `mysql:8.4` (`8.4.13` in logs), DB `a11_app_db`, user `a11user`, `restart: unless-stopped`, internal port `3306` only (not host-published) |
| Memory Tuning | `--performance-schema=OFF` and `--innodb-buffer-pool-size=128M` for `t3.micro` (1 GiB RAM) |
| Health Check | MySQL `SELECT 1` test (`interval: 10s`, `timeout: 5s`, `retries: 10`, `start_period: 30s`) |
| Network | Custom bridge network `a11-network` (`compose-app_a11-network`) |
| Persistent Volume | Named volume `mysql_data` (`compose-app_mysql_data`) mounted at `/var/lib/mysql` |

### Deploy, Verify & Test Persistence
```bash
# Start stack and inspect services, volume, and network
docker compose up -d
docker compose ps
docker volume ls && docker network ls

# Check health endpoint and container logs
curl -i http://localhost:3000/health
docker compose logs --tail=25

# Recreate containers and network to verify persistence
docker compose down && docker compose up -d
curl -s http://localhost:3000/api/items
```

- `docker compose ps` confirmed `a11-compose-web` was `Up` on port `3000` and `a11-mysql` was `Up (healthy)`.
- Initial `/health` check returned `HTTP/1.1 200 OK` with `database: connected`, `itemCount: 2`, and `nodeVersion: v26.15.1`.
- Logs confirmed Express initialized the database and listened on `0.0.0.0:3000`, and MySQL `8.4.13` became ready on port `3306`.
- After adding a note in the browser (`"Persistence test from browser"`) and running `docker compose down && docker compose up -d`, both `/api/items` and a direct `SELECT * FROM items;` query in `a11-mysql` still returned all 3 records.

## Security Notes, Limitations & Cleanup
- **Secrets:** Keep `.env`, credentials, and tokens out of Git; commit only `.env.example`. `docker login` warned that credentials were stored unencrypted in `/home/ubuntu/.docker/config.json`—configure a credential helper for production use.
- **Transport & Access:** Apps were tested over HTTP (no TLS/domain/reverse proxy). The screenshot set does not capture a complete Security Group inbound-rule view for TCP port `3000`, so the source CIDR is not independently evidenced in the report.
- **Scope & Sizing:** Built as a learning environment on a `t3.micro` (limited RAM shown in `free -h`). Only `yashsutar005/a11-node-app` was pushed to Docker Hub; `a11-compose-app:v1` was built locally only. Data persistence across `down`/`up` was verified, not database backup/restore or load testing.
- **Cleanup:** Uploaded screenshots do not prove post-lab deletion. After archiving deliverables, terminate `a11-dockers-ec2`, verify deletion of its EBS root volume, release any unused Elastic IP, remove only assignment-specific Security Groups and `EC2-SSM-Role`, and remove unused Docker resources if keeping the host.

## Project Structure & Evidence Screenshots
```text
Assignment-11-Docker-Containerization/
├── README.md
├── Yash Sutar AWS Assignment 11.pdf
├── single-app/
│   ├── .dockerignore
│   ├── Dockerfile
│   ├── package.json
│   └── server.js
├── compose-app/
│   ├── .env.example
│   ├── docker-compose.yml
│   └── app/
└── screenshots/
    ├── A11-01-IAM-Role-Permissions.png
    └── ... (18 screenshots through A11-18)
```

| Screenshot | Evidence |
|---|---|
| `A11-01-IAM-Role-Permissions.png` | `EC2-SSM-Role` created with `AmazonSSMManagedInstanceCore` attached |
| `A11-02-IAM-Role-Trust-Policy.png` | IAM trust policy allowing `ec2.amazonaws.com` to assume the role |
| `A11-03-EC2-Instance-Ready.png` | `a11-dockers-ec2` running with `3/3` status checks passed |
| `A11-04-SSM-Fleet-Manager-Online.png` | Managed node `Online` in Fleet Manager (Agent `3.3.4793.0`) |
| `A11-05-SSM-Session-Connected.png` | Session Manager terminal connected (`Ubuntu 26.04.1 LTS`) |
| `A11-06-Docker-Installation-HelloWorld.png` | `hello-world` container output confirming Docker installation |
| `A11-07-Docker-Version-And-Service.png` | Docker `29.10.2`, Compose `v5.8.1`, and `docker ps -a` output |
| `A11-08-App-And-Dockerfile.png` | `single-app/` directory listing and commented `Dockerfile` |
| `A11-09-Docker-Build-Image.png` | BuildKit build (`11/11`) and `docker images` output for `a11-node-app:v1` |
| `A11-10-Container-Running-And-Logs.png` | `a11-web` running, HTTP `200` `/health` check, and logs |
| `A11-11-Browser-Web-App-Output.png` | Standalone Node.js app accessed via browser on port `3000` |
| `A11-12-DockerHub-Login-Tag-Push.png` | Docker Hub login, tagging, and push of `v1` and `latest` |
| `A11-13-DockerHub-Repository-Tags.png` | Docker Hub Tags page showing `v1` and `latest` (`63.81 MB`) |
| `A11-14-Compose-Files-And-Yaml.png` | `compose-app/` files and `docker-compose.yml` definition |
| `A11-15-Compose-Up-And-Status.png` | `docker compose ps` (`healthy`), volume, network, and `free -h` |
| `A11-16-Compose-Logs-And-Health.png` | Compose `/health` response (`database: connected`) and startup logs |
| `A11-17-Compose-Browser-App.png` | Multi-container browser UI showing MySQL `8.4` connected and 3 items |
| `A11-18-Compose-Data-Persistence.png` | Data retained after `docker compose down && docker compose up -d` |

## Key Learnings
- Systems Manager Session Manager enables browser-based EC2 administration without opening inbound SSH when local networks block port `22`.
- Using lightweight base images (`node:26-alpine`), dependency-layer caching, and a non-root user (`USER node`) improves build efficiency and container security.
- Docker Hub image tags (`v1`, `latest`) share layer digests for reproducible distribution across hosts.
- Docker Compose coordinates multi-service startup with health checks (`service_healthy`), isolates database traffic on a private bridge network, and preserves state across container recreation via named volumes.
- Running MySQL alongside Node.js on a `t3.micro` requires tuning memory settings and cleaning up temporary cloud resources afterward.

## References
- [Docker Hub Repository (`yashsutar005/a11-node-app`)](https://hub.docker.com/r/yashsutar005/a11-node-app)
- [Docker Get Started](https://docs.docker.com/get-started/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [Dockerfile Reference](https://docs.docker.com/engine/reference/builder/)
- [AWS Systems Manager Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
- [AWS EC2 IAM Roles](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html)



# ASSIGNMENT 12 - Amazon ECS Deployment

## Overview

This assignment demonstrates deploying a Dockerized Node.js web application using Amazon ECS with AWS Fargate. The application image from Assignment 11 was reused and integrated with an Application Load Balancer (ALB) for public access.

ECS Service Auto Scaling was configured using CPU utilization, and application logs were monitored through Amazon CloudWatch.

## Objectives

- Create an ECS cluster using AWS Fargate.
- Configure IAM Task Execution Role.
- Create an ECS Task Definition using Docker Hub image.
- Deploy an ECS Service.
- Integrate Application Load Balancer and Target Group.
- Configure ECS Service Auto Scaling.
- Verify application access and CloudWatch logs.

## AWS Services Used

- Amazon ECS and AWS Fargate
- AWS IAM
- Application Load Balancer
- Target Groups and Security Groups
- Amazon CloudWatch
- Application Auto Scaling
- Docker Hub

## Architecture

```text
          Internet
             |
             v
      Application Load
         Balancer
             |
             v
        Target Group
        Port 3000
             |
             v
       Amazon ECS
        Fargate
             |
             v
      Node.js Container
             |
             v
      CloudWatch Logs

   Auto Scaling: CPU 60%
   Minimum Tasks: 1
   Maximum Tasks: 2
```

## Configuration Summary

| Component | Configuration |
|---|---|
| Region | ap-south-1 (Mumbai) |
| ECS Cluster | a12-docker-ecs-cluster |
| Task Definition | a12-node-task:1 |
| ECS Service | a12-node-service |
| Compute | AWS Fargate |
| Container | a12-node-container |
| CPU / Memory | 256 units / 512 MiB |
| Container Port | 3000 |
| Load Balancer | a12-node-alb |
| Target Group | a12-node-tg |
| Docker Image | yashsutar005/a11-node-app:latest |
| Auto Scaling Target | 60% CPU |
| Task Range | 1–2 |

## Verification

- ECS cluster successfully created.
- Task Definition registered and active.
- ECS Service successfully deployed.
- Fargate task reached RUNNING status.
- Target Group reported Healthy.
- Application successfully accessed through ALB DNS.
- Container HTTP requests recorded in CloudWatch Logs.
- CPU-based target-tracking Auto Scaling policy became Active.

Auto Scaling configuration was verified; an actual scaling event was not demonstrated.

## Project Structure

```text
Assignment-12-Amazon-ECS-Deployment/
│
├── Assignment_12_Amazon_ECS_Deployment_Report.pdf
├── Assignment_12_Amazon_ECS_Deployment_Report.docx
├── a12-task-definition.json
└── screenshots/
```

## Key Learnings

- Container orchestration using Amazon ECS.
- Serverless container deployment using Fargate.
- ECS Task Definitions and Services.
- Application Load Balancer integration.
- IAM permissions and Security Group referencing.
- CPU-based Auto Scaling.
- CloudWatch container log monitoring.

## References

- [Amazon ECS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/getting-started.html)
- [ECS Task Definitions](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/create-task-definition.html)
- [AWS Fargate](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html)
- [ECS Service Auto Scaling](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-auto-scaling.html)

## Conclusion

Successfully deployed a Dockerized Node.js application using Amazon ECS and AWS Fargate. Integrated an Application Load Balancer, configured target-tracking Auto Scaling, and verified application accessibility and CloudWatch logging.
