# AWS Infrastructure Automation Project Summary

This project automated the setup and teardown of two different types of Application Load Balancer (ALB) infrastructure on AWS using the AWS Command Line Interface (CLI).

---

##  Part A: Public Load Balancing Setup

This part focused on a basic, publicly accessible web tier.

### Architecture

* **Network:** Single VPC with two **Public Subnets**.
* **Compute:** Two **EC2 instances** hosted directly in the Public Subnets.
* **Load Balancing:** An **Internet-facing ALB** distributing traffic to the two public EC2 servers.

### Key Success

We successfully verified that the ALB was reachable from the internet and correctly rotated traffic between "Server 1" and "Server 2," proving core public load balancing functionality.

---

##  Part B: Secure Multi-Tier Setup

This part focused on creating a more secure, modern architecture with private compute resources.

### Architecture

* **Network:** VPC with two **Public Subnets** (for the ALB) and two **Private Subnets** (for App Servers).
* **Outbound Access:** A **NAT Gateway** was used to provide internet access only for updates from the Private Subnets.
* **Compute:** Two **EC2 App Servers** were launched into the **Private Subnets**.
* **Security:** Security Group rules were strictly enforced: the private App Servers only accepted traffic from the ALB's Security Group, demonstrating the **Principle of Least Privilege**.

### Key Success

We verified that the public-facing ALB successfully routed requests down into the secure private network, proving the functionality of the multi-tier design, with traffic rotating between "App Server 1" and "App Server 2."

---

##  Deliverable Status

All infrastructure setup, verification (via cURL testing), and complete resource teardown were successfully automated and documented for both Part A and Part B.