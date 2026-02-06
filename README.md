# Project 13: Deploying AWS NAT Gateway & NAT Instance

## Overview
This project demonstrates the deployment and configuration of outbound internet access for private subnets in AWS using both a **managed NAT Gateway** and a **self-managed NAT Instance**. The implementation validates secure traffic flow while ensuring that resources in private subnets remain isolated from public exposure. A **Bastion (Jump) Host** is used to securely access private instances without exposing them to the public internet.

## Objectives
- Configure a **managed NAT Gateway** to provide scalable, highly available internet access.
- Set up a **self-managed NAT Instance** for fine-grained control and custom routing.
- Route outbound traffic from private subnets securely without exposing instances to the public internet.
- Implement a **Bastion Host** in a public subnet to allow secure SSH access to private instances.
- Compare the operational differences between NAT Gateway and NAT Instance in terms of cost, performance, and management.

## Architecture
       Internet
          |
     [Internet Gateway]
          |
   +---------------+
   |   Public Subnet|
   +---------------+
    |           |

[Bastion Host] [NAT Gateway / NAT Instance]
| |

| |
- **Public Subnet**: Hosts NAT Gateway/NAT Instance and Bastion Host.
- **Private Subnets**: Route outbound traffic through NAT; accessed via Bastion Host only.
- **Security**: Private instances are never directly exposed to the internet.

## Key Learnings
- AWS NAT Gateway is **fully managed**, highly available, and simpler to scale.
- NAT Instances offer **custom control** but require maintenance and scaling management.
- **Bastion Host** allows secure SSH access to private instances while minimizing attack surface.
- Proper **route table and security group configuration** is critical to secure and functional outbound internet access.
- Understanding the trade-offs between NAT Gateway and NAT Instance helps optimize cost, performance, and security.

## Tools & Services Used
- AWS VPC
- AWS Subnets (Public & Private)
- AWS NAT Gateway
- AWS EC2 (NAT Instance)
- AWS EC2 (Bastion Host)
- AWS Route Tables
- AWS Security Groups

## Outcome
- Successfully provisioned NAT Gateway and NAT Instance for private subnet outbound access.
- Private instances remain isolated from direct internet exposure.
- Bastion Host allows secure administration of private instances.
- Validated secure and functional internet access for private subnets.
