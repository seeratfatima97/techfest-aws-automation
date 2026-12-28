# Tech Fest Automated Website Deployment on AWS

This repository automates the deployment of the university Tech Fest website using **Terraform** (Infrastructure as Code) and **Ansible** (Configuration Management).

## Repository Structure
- `terraform/` — VPC, subnets, security groups, EC2 instances, Load Balancer, and S3 remote backend configuration.
- `ansible/` — Inventory, Jinja2 HTML template, and playbook to install and configure Nginx.

## Design Decisions

### 1. Network Design
- **VPC CIDR:** `10.0.0.0/16` (provides 65,536 IPs for future expansion).
- **Subnets:** Two public subnets (`10.0.1.0/24` in `us-east-1a` and `10.0.2.0/24` in `us-east-1b`) across two different Availability Zones for high availability and AWS Application Load Balancer compatibility.

### 2. Web Server & File Delivery
- **Web Server:** **Nginx**, chosen for its lightweight footprint, high performance, and simple setup on Ubuntu.
- **File Delivery:** Deployed via Ansible's `template` module using a Jinja2 template (`index.html.j2`) so each server automatically displays its unique hostname.

### 3. Security & Cost Optimization
- **Secrets & Access:** SSH (port 22) is restricted solely to the admin's public IP (`/32`). Private keys (`.pem`) and Terraform state files (`*.tfstate`) are ignored in `.gitignore`.
- **Remote State:** Stored in an AWS S3 bucket instead of locally or on GitHub.
- **Cost Control:** Uses free-tier eligible instances (`t2.micro` or `t3.micro`), consistent resource tags (`Project = TechFest`), and full teardown using `terraform destroy` after the event.

### 4. Extra Feature
- **GitHub Actions CI Workflow:** Automatically runs `terraform fmt -check` and `terraform validate` on every push to catch syntax or formatting issues early.