# Secure AWS Network Architecture & Hybrid Connectivity

[![Program](https://img.shields.io/badge/Program-DEPI%20Cloud%20Security-blue)](https://github.com/eslam456/Secure-AWS-Network-Architecture-Hybrid-Connectivity)
[![Group](https://img.shields.io/badge/Group-ONL5__ISS11__S4%20%7C%20Team%202-purple)](https://github.com/eslam456/Secure-AWS-Network-Architecture-Hybrid-Connectivity)
[![IaC](https://img.shields.io/badge/IaC-AWS%20CloudFormation-orange)](https://github.com/eslam456/Secure-AWS-Network-Architecture-Hybrid-Connectivity)
[![VPN](https://img.shields.io/badge/VPN-WireGuard%2010.8.0.0%2F24-green)](https://github.com/eslam456/Secure-AWS-Network-Architecture-Hybrid-Connectivity)

A production-grade, zero-trust multi-tier AWS network architecture featuring encrypted hybrid connectivity via **WireGuard VPN** and **AWS VPC Peering**, bastion-less management through **AWS Systems Manager (SSM)**, private service routing via **S3 Gateway Endpoints**, out-of-band packet inspection with **VPC Traffic Mirroring**, and automated threat telemetry using **VPC Flow Logs**, **Amazon Athena**, **CloudWatch**, and **Amazon SNS**.

---

## 👥 Project Team & Metadata

* **Program:** Digital Egypt Pioneers Initiative (DEPI) — Cloud Security Track
* **Group & Team:** `ONL5_ISS11_S4` | Team 2
* **Repository:** [`eslam456/Secure-AWS-Network-Architecture-Hybrid-Connectivity`](https://github.com/eslam456/Secure-AWS-Network-Architecture-Hybrid-Connectivity)
* **Contributors:**
  * **Eslam Rezk**
  * **Eslam Elsayed**
  * **Asser Elalfy**
  * **Ahmed Gamal**
  * **Mohamed Elbestawy**[cite: 1]

---

## 🏗️ System Architecture

```text
                                 [ Internet / Users ]
                                    /            \
                       UDP 51820   /              \  HTTPS (443)
          +-----------------------+                +-----------------------+
          |                                                                |
          v                                                                v
+-------------------+                                       [ Amazon CloudFront + AWS WAF ]
| On-Premises VPC   |                                              /               \
| (192.168.0.0/16)  |                                             v                 v
|                   |                                    [ S3 Frontend ]   [ Application Load Balancer ]
| +---------------+ |   WireGuard Tunnel (10.8.0.0/24)                               |
| | Public Sub 1  | | <---------------------------------+                            |
| | WireGuard     | |                                   |            +---------------+---------------+
| | Client EC2    | |   AWS VPC Peering (pcx-hybrid)    |            |                               |
| +---------------+ | <-------------------------------+ |            v                               v
+-------------------+                                 | |  +-------------------+           +-------------------+
                                                      | |  | Public Subnet 1   |           | Public Subnet 2   |
  [ NAT Gateway ] <---------------------------------+ | |  | (AZ-a)            |           | (AZ-b)            |
         ^                                          | | |  |                   |           |                   |
         | Outbound                                 | | |  | [ Web/App EC2 ]   |           | [ SSM & WireGuard |
         |                                          | | |  |        |          |           |   Server EC2 ]    |
+--------+------------------------------------------+-+-+--+--------|----------+-----------+---------|---------+
| Main VPC (10.0.0.0/16)                            | |             |                                |         |
|                                                   | |             +-----> [ Traffic Mirror ] <-----+         |
|  +-------------------+   +-------------------+    | |             |                                |         |
|  | Private Subnet 1  |   | Private Subnet 2  |    | |             +-----> [ S3 Gateway Endpoint ] <+         |
|  | (AZ-a)            |   | (AZ-b)            |    | |             |                                |         |
|  |                   |   |                   |    | |             +-----> [ Amazon RDS MySQL ] <---+         |
|  | [ Backend EC2 ] --+   | [ RDS MySQL ]     |    | |                     (TCP Port 3306)                    |
|  +-------------------+   +-------------------+    | |                                                        |
+---------------------------------------------------+-+--------------------------------------------------------+
                                                      |
                                                      +---> [ CloudWatch Alarms ] -> [ Amazon SNS ] -> [ Email ]
                                                      +---> [ VPC Flow Logs ] -----> [ Amazon Athena ]
