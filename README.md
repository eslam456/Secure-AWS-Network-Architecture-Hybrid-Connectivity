# Secure AWS Network Architecture & Hybrid Connectivity

[![Program](https://img.shields.io/badge/Program-DEPI%20Cloud%20Security-blue)](https://github.com/eslam456/Secure-AWS-Network-Architecture-Hybrid-Connectivity)
[![Group](https://img.shields.io/badge/Group-ONL5__ISS11__S4%20%7C%20Team%202-purple)](https://github.com/eslam456/Secure-AWS-Network-Architecture-Hybrid-Connectivity)
[![Deployment](https://img.shields.io/badge/Deployment-AWS%20Console%20Step--by--Step-orange)](https://github.com/eslam456/Secure-AWS-Network-Architecture-Hybrid-Connectivity)
[![VPN](https://img.shields.io/badge/VPN-WireGuard%2010.8.0.0%2F24-green)](https://github.com/eslam456/Secure-AWS-Network-Architecture-Hybrid-Connectivity)

A beginner-friendly, step-by-step guide to building a zero-trust, multi-tier AWS network architecture manually through the AWS Management Console—featuring encrypted hybrid connectivity (**WireGuard VPN** + **VPC Peering**), passwordless/keyless server access (**AWS Systems Manager**), private S3 routing (**S3 Gateway Endpoint**), live packet inspection (**VPC Traffic Mirroring**), and automated email alerts (**CloudWatch + SNS**).

---

## Project Team & Metadata

* **Program:** Digital Egypt Pioneers Initiative (DEPI) — Cloud Security Track
* **Group & Team:** `ONL5_ISS11_S4` | Team 2
* **Team Members:** Eslam Rezk, Eslam Elsayed, Asser Elalfy, Ahmed Gamal, Mohamed Elbestawy

---

## Plain-English Architecture Overview

<p align="center">
  <img src="Untitled%20Diagram.2.0.png" alt="System Architecture" style="background-color: #ffffff; padding: 16px; border-radius: 8px;" />
</p>

If you are brand new to AWS, here is what each piece in the diagram does in simple terms:
* **VPC (Virtual Private Cloud):** Your own private, isolated data center inside AWS. We create two: **Main VPC (`10.0.0.0/16`)** for our cloud app, and **On-Premises VPC (`192.168.0.0/16`)** to simulate a company office network.
* **Subnets (Public vs. Private):** Smaller rooms inside a VPC. **Public Subnets** can talk directly to the internet; **Private Subnets** are locked away from the internet to protect databases and internal servers.
* **Internet Gateway (IGW):** The front door that lets a Public Subnet reach the internet.
* **NAT Gateway:** A one-way exit door that lets servers in a Private Subnet download updates from the internet without letting hackers on the internet reach them.
* **S3 Gateway Endpoint:** A private shortcut inside AWS so your servers can access S3 storage without going through the public internet.
* **Application Load Balancer (ALB):** A traffic cop that splits incoming website visitors evenly across two web servers.
* **CloudFront + AWS WAF:** A global speed booster (CDN) and firewall (WAF) that blocks hackers before they even touch your servers.
* **SSM (Systems Manager):** Lets you open a terminal inside your AWS server right from your browser—no SSH keys or open port `22` needed.
* **WireGuard VPN (`10.8.0.0/24`) + VPC Peering:** A private, encrypted tunnel connecting the simulated office (`192.168.0.0/16`) to the AWS cloud (`10.0.0.0/16`).
* **VPC Traffic Mirroring:** Copies network packets from your web servers to a security monitoring server so you can inspect traffic for threats.
* **CloudWatch, SNS, Flow Logs & Athena:** Security cameras and alarms that log all network traffic and send you an email if anything goes wrong.

---

## IP Address Cheat Sheet

Keep this table open while following the steps below:

| Name | IP Range (CIDR) | Availability Zone | What Goes Inside |
| :--- | :--- | :--- | :--- |
| **Main VPC** | `10.0.0.0/16` | Multi-AZ | Main AWS cloud network |
| **Public Subnet 1** | `10.0.1.0/24` | `us-east-1a` | Web Server EC2 #1, NAT Gateway |
| **Public Subnet 2** | `10.0.2.0/24` | `us-east-1b` | WireGuard/SSM Server EC2, Traffic Mirror EC2 |
| **Private Subnet 1** | `10.0.3.0/24` | `us-east-1a` | Backend Private EC2 |
| **Private Subnet 2** | `10.0.4.0/24` | `us-east-1b` | Amazon RDS MySQL Database |
| **On-Premises VPC** | `192.168.0.0/16` | `us-east-1a` | Simulated office network |
| **On-Prem Public Subnet** | `192.168.1.0/24` | `us-east-1a` | On-Premises WireGuard Client EC2 |
| **WireGuard Tunnel** | `10.8.0.0/24` | Virtual Tunnel | AWS Server (`10.8.0.1`) <-> Office Client (`10.8.0.2`) |

---

## Step-by-Step Build Guide (Zero AWS Experience Required)

> **Before You Start:** Log in to the [AWS Management Console](https://console.aws.amazon.com/) and select **N. Virginia (`us-east-1`)** in the top-right region dropdown.

---

### Step 1: Create the Two VPCs (`Main-VPC` & `OnPrem-VPC`)
1. In the top search bar, type **VPC** and click **VPC**.
2. In the left menu, click **Your VPCs** $\rightarrow$ **Create VPC**.
3. Create the **Main VPC**:
   * **Resources to create:** Select **VPC only**.
   * **Name tag:** `Main-VPC`
   * **IPv4 CIDR:** `10.0.0.0/16`
   * Click **Create VPC**.
4. Repeat the exact same process to create the **On-Premises VPC**:
   * **Name tag:** `OnPrem-VPC`
   * **IPv4 CIDR:** `192.168.0.0/16`
   * Click **Create VPC**.

---

### Step 2: Create the 5 Subnets
1. In the left VPC menu, click **Subnets** $\rightarrow$ **Create subnet**.
2. Create these **4 subnets** inside **`Main-VPC`** (click **Add new subnet** to create them together):
   * **Subnet 1:** Name: `Public-Subnet-1` | AZ: `us-east-1a` | CIDR: `10.0.1.0/24`
   * **Subnet 2:** Name: `Public-Subnet-2` | AZ: `us-east-1b` | CIDR: `10.0.2.0/24`
   * **Subnet 3:** Name: `Private-Subnet-1` | AZ: `us-east-1a` | CIDR: `10.0.3.0/24`
   * **Subnet 4:** Name: `Private-Subnet-2` | AZ: `us-east-1b` | CIDR: `10.0.4.0/24`
   * Click **Create subnet**.
3. Create **1 subnet** inside **`OnPrem-VPC`**:
   * Click **Create subnet** $\rightarrow$ Select **`OnPrem-VPC`**.
   * Name: `OnPrem-Public-Subnet-1` | AZ: `us-east-1a` | CIDR: `192.168.1.0/24`
   * Click **Create subnet**.
4. **Enable Auto-Assign Public IP** on the 3 Public Subnets (`Public-Subnet-1`, `Public-Subnet-2`, and `OnPrem-Public-Subnet-1`):
   * Select each public subnet $\rightarrow$ Click **Actions** (top right) $\rightarrow$ **Edit subnet settings** $\rightarrow$ Check **Enable auto-assign public IPv4 address** $\rightarrow$ Click **Save**.

---

### Step 3: Create Internet Gateways & NAT Gateway
1. **Create & Attach Internet Gateways:**
   * Left menu $\rightarrow$ **Internet gateways** $\rightarrow$ **Create internet gateway**.
   * Name: `Main-IGW` $\rightarrow$ Click **Create internet gateway** $\rightarrow$ Click **Actions** $\rightarrow$ **Attach to VPC** $\rightarrow$ Select **`Main-VPC`** $\rightarrow$ **Attach**.
   * Repeat to create `OnPrem-IGW` and attach it to **`OnPrem-VPC`**.
2. **Create the NAT Gateway (for Private Subnets):**
   * Left menu $\rightarrow$ **NAT gateways** $\rightarrow$ **Create NAT gateway**.
   * **Name:** `Main-NAT-GW`
   * **Subnet:** Select `Public-Subnet-1` (`10.0.1.0/24`).
   * **Connectivity type:** `Public`
   * **Elastic IP allocation ID:** Click **Allocate Elastic IP**.
   * Click **Create NAT gateway** (wait 1–2 minutes until State turns **Available**).

---

### Step 4: Connect Both VPCs with VPC Peering
1. Left menu $\rightarrow$ **Peering connections** $\rightarrow$ **Create peering connection**.
2. **Name:** `Hybrid-VPC-Peering`
3. **VPC ID (Requester):** Select **`Main-VPC`** (`10.0.0.0/16`).
4. **VPC ID (Accepter):** Select **`OnPrem-VPC`** (`192.168.0.0/16`).
5. Click **Create peering connection**.
6. On the next screen, click **Actions** (top right) $\rightarrow$ **Accept request** $\rightarrow$ **Accept request**.

---

### Step 5: Configure Route Tables & S3 Gateway Endpoint
1. **Create the S3 Gateway Endpoint (Private S3 Shortcut):**
   * Left menu $\rightarrow$ **Endpoints** $\rightarrow$ **Create endpoint**.
   * **Name:** `S3-Gateway-Endpoint`
   * **Service category:** `AWS services`
   * **Services:** Search `s3` and select `com.amazonaws.us-east-1.s3` with **Type = Gateway**.
   * **VPC:** Select **`Main-VPC`**.
   * **Route tables:** Check all route tables listed under `Main-VPC` $\rightarrow$ Click **Create endpoint**.
2. **Set Up the Public Route Table (`Main-Public-RT`):**
   * Left menu $\rightarrow$ **Route tables** $\rightarrow$ **Create route table** $\rightarrow$ Name: `Main-Public-RT` | VPC: **`Main-VPC`** $\rightarrow$ **Create**.
   * Open **Subnet associations** tab $\rightarrow$ **Edit subnet associations** $\rightarrow$ Check `Public-Subnet-1` and `Public-Subnet-2` $\rightarrow$ **Save**.
   * Open **Routes** tab $\rightarrow$ **Edit routes** $\rightarrow$ Add these two routes:
     * Destination: `0.0.0.0/0` $\rightarrow$ Target: **Internet Gateway** (`Main-IGW`)
     * Destination: `192.168.0.0/16` $\rightarrow$ Target: **Peering Connection** (`Hybrid-VPC-Peering`)
   * Click **Save changes**.
3. **Set Up the Private Route Table (`Main-Private-RT`):**
   * Create route table $\rightarrow$ Name: `Main-Private-RT` | VPC: **`Main-VPC`** $\rightarrow$ **Create**.
   * **Subnet associations** $\rightarrow$ Check `Private-Subnet-1` and `Private-Subnet-2` $\rightarrow$ **Save**.
   * **Routes** $\rightarrow$ **Edit routes** $\rightarrow$ Add:
     * Destination: `0.0.0.0/0` $\rightarrow$ Target: **NAT Gateway** (`Main-NAT-GW`)
   * Click **Save changes**.
4. **Set Up the On-Premises Route Table (`OnPrem-Public-RT`):**
   * Create route table $\rightarrow$ Name: `OnPrem-Public-RT` | VPC: **`OnPrem-VPC`** $\rightarrow$ **Create**.
   * **Subnet associations** $\rightarrow$ Check `OnPrem-Public-Subnet-1` $\rightarrow$ **Save**.
   * **Routes** $\rightarrow$ **Edit routes** $\rightarrow$ Add:
     * Destination: `0.0.0.0/0` $\rightarrow$ Target: **Internet Gateway** (`OnPrem-IGW`)
     * Destination: `10.0.0.0/16` $\rightarrow$ Target: **Peering Connection** (`Hybrid-VPC-Peering`)
   * Click **Save changes**.

---

### Step 6: Create Security Groups (Virtual Firewalls)
In the VPC left menu, click **Security groups** $\rightarrow$ **Create security group** and create these groups:

1. **`ALB-SG`** (in **`Main-VPC`** — Load Balancer Firewall):
   * **Inbound rules:** Allow `HTTP` (Port `80`) and `HTTPS` (Port `443`) from `0.0.0.0/0`.
2. **`App-EC2-SG`** (in **`Main-VPC`** — Web & WireGuard Server Firewall):
   * **Inbound rules:**
     * `HTTP` (Port `80`) $\rightarrow$ Source: `ALB-SG`
     * `Custom UDP` (Port `51820`) $\rightarrow$ Source: `0.0.0.0/0` (for WireGuard VPN)
     * `All traffic` $\rightarrow$ Source: `192.168.0.0/16` (for On-Premises hybrid traffic)
     * `All traffic` $\rightarrow$ Source: `10.8.0.0/24` (for WireGuard tunnel traffic)
3. **`Traffic-Mirror-SG`** (in **`Main-VPC`** — Packet Inspection Firewall):
   * **Inbound rules:** `Custom UDP` (Port `4789`) $\rightarrow$ Source: `App-EC2-SG`
4. **`RDS-MySQL-SG`** (in **`Main-VPC`** — Database Firewall):
   * **Inbound rules:** `MYSQL/Aurora` (Port `3306`) $\rightarrow$ Source: `App-EC2-SG`
5. **`OnPrem-EC2-SG`** (in **`OnPrem-VPC`** — Office Client Firewall):
   * **Inbound rules:** `All traffic` $\rightarrow$ Source: `10.0.0.0/16` and `10.8.0.0/24`.

---

### Step 7: Create an IAM Role for Bastion-Less Access (SSM)
1. Search **IAM** in the top search bar $\rightarrow$ Click **Roles** $\rightarrow$ **Create role**.
2. **Trusted entity type:** `AWS service` | **Use case:** `EC2` $\rightarrow$ Click **Next**.
3. Search and check **`AmazonSSMManagedInstanceCore`** $\rightarrow$ Click **Next**.
4. **Role name:** `EC2-SSM-Role` $\rightarrow$ Click **Create role**.

---

### Step 8: Launch the EC2 Instances
Search **EC2** in the top search bar $\rightarrow$ Click **Instances** $\rightarrow$ **Launch instances**. Use **Ubuntu Server 24.04 LTS (`t2.micro` or `t3.micro`)** and select **Proceed without a key pair** (we use SSM instead of SSH keys!):

1. **Web Server #1 (`Web-EC2-AZa`):**
   * **Network settings:** VPC: `Main-VPC` | Subnet: `Public-Subnet-1` | Security group: `App-EC2-SG`
   * **Advanced details $\rightarrow$ IAM instance profile:** Select `EC2-SSM-Role`
   * **Advanced details $\rightarrow$ User data** (paste this to auto-install a web page):
     ```bash
     #!/bin/bash
     apt update -y && apt install -y nginx
     echo "<h1>Web Server 1 - Public Subnet 1 (AZ-a)</h1>" > /var/www/html/index.html
     systemctl enable --now nginx
     ```
2. **WireGuard & SSM Server (`WireGuard-Server-AZb`):**
   * **Network settings:** VPC: `Main-VPC` | Subnet: `Public-Subnet-2` | Security group: `App-EC2-SG`
   * **Advanced details $\rightarrow$ IAM instance profile:** Select `EC2-SSM-Role`
   * *(Important)* After launching, select this instance $\rightarrow$ **Actions** $\rightarrow$ **Networking** $\rightarrow$ **Change source/destination check** $\rightarrow$ Check **Stop** $\rightarrow$ **Save** (required for VPN routing).
3. **Private Backend Server (`Backend-EC2-Private`):**
   * **Network settings:** VPC: `Main-VPC` | Subnet: `Private-Subnet-1` | Security group: `App-EC2-SG` | IAM profile: `EC2-SSM-Role`
4. **Traffic Mirror Analyzer (`Traffic-Mirror-EC2`):**
   * **Network settings:** VPC: `Main-VPC` | Subnet: `Public-Subnet-2` | Security group: `Traffic-Mirror-SG` | IAM profile: `EC2-SSM-Role`
5. **On-Premises WireGuard Client (`OnPrem-WireGuard-Client`):**
   * **Network settings:** VPC: `OnPrem-VPC` | Subnet: `OnPrem-Public-Subnet-1` | Security group: `OnPrem-EC2-SG` | IAM profile: `EC2-SSM-Role`

---

### Step 9: Create the Private Amazon RDS MySQL Database
1. Search **RDS** in the top search bar $\rightarrow$ Click **Subnet groups** $\rightarrow$ **Create DB subnet group**.
   * **Name:** `rds-private-subnet-group` | **VPC:** `Main-VPC`
   * **Availability Zones:** `us-east-1a` and `us-east-1b`
   * **Subnets:** Select `Private-Subnet-1` (`10.0.3.0/24`) and `Private-Subnet-2` (`10.0.4.0/24`) $\rightarrow$ **Create**.
2. Click **Databases** $\rightarrow$ **Create database**:
   * **Engine:** `MySQL` | **Templates:** `Free tier`
   * **DB instance identifier:** `hybrid-mysql-db`
   * **Master username:** `admin` | **Master password:** Set a strong password (save it!)
   * **Connectivity $\rightarrow$ VPC:** `Main-VPC` | **DB subnet group:** `rds-private-subnet-group`
   * **Public access:** `No`
   * **VPC security group:** Choose existing $\rightarrow$ Select `RDS-MySQL-SG`
   * Click **Create database**.

---

### Step 10: Set Up Application Load Balancer, S3 Frontend, CloudFront & WAF
1. **Create Target Group & ALB:**
   * In **EC2** left menu $\rightarrow$ **Target Groups** $\rightarrow$ **Create target group** $\rightarrow$ Name: `Web-TG` | VPC: `Main-VPC` $\rightarrow$ **Next** $\rightarrow$ Select `Web-EC2-AZa` and `WireGuard-Server-AZb` $\rightarrow$ **Include as pending below** $\rightarrow$ **Create target group**.
   * Left menu $\rightarrow$ **Load Balancers** $\rightarrow$ **Create load balancer** $\rightarrow$ **Application Load Balancer**.
   * Name: `Main-ALB` | Scheme: `Internet-facing` | VPC: `Main-VPC` | Mappings: `Public-Subnet-1` and `Public-Subnet-2` | Security group: `ALB-SG` | Listener HTTP:80 forward to `Web-TG` $\rightarrow$ **Create load balancer**.
2. **Create S3 Frontend Bucket:**
   * Search **S3** $\rightarrow$ **Create bucket** $\rightarrow$ Give a unique name (e.g., `depi-team2-frontend-2026`) $\rightarrow$ Keep **Block all public access** checked $\rightarrow$ **Create bucket**. Upload an `index.html` file inside it.
3. **Create CloudFront Distribution with AWS WAF:**
   * Search **CloudFront** $\rightarrow$ **Create distribution**.
   * **Origin domain:** Select your S3 bucket $\rightarrow$ Select **Origin access control settings (recommended)** $\rightarrow$ **Create control setting**.
   * **Web Application Firewall (WAF):** Select **Enable security protections** (automatically attaches AWS WAF managed rules).
   * Click **Create distribution**, then click **Copy policy** on the blue banner and paste it into your S3 bucket's **Permissions $\rightarrow$ Bucket policy**.

---

### Step 11: Configure the Encrypted WireGuard VPN Tunnel (`10.8.0.0/24`)
1. Go to **EC2 $\rightarrow$ Instances**, select **`WireGuard-Server-AZb`**, and click **Connect** (top right) $\rightarrow$ **Session Manager** $\rightarrow$ **Connect** (a browser terminal opens immediately!).
2. Run these commands on **`WireGuard-Server-AZb`**:
   ```bash
   sudo apt update && sudo apt install -y wireguard
   wg genkey | tee server_private.key | wg pubkey > server_public.key
   cat server_private.key && cat server_public.key
   ```
3. Repeat step 1–2 on **`OnPrem-WireGuard-Client`** to generate `client_private.key` and `client_public.key`.
4. Create `/etc/wireguard/wg0.conf` on **`WireGuard-Server-AZb`** (`sudo nano /etc/wireguard/wg0.conf`):
   ```ini
   [Interface]
   Address = 10.8.0.1/24
   ListenPort = 51820
   PrivateKey = <PASTE_SERVER_PRIVATE_KEY>
   PostUp = sysctl -w net.ipv4.ip_forward=1; iptables -A FORWARD -i wg0 -j ACCEPT; iptables -t nat -A POSTROUTING -o ens5 -j MASQUERADE
   PostDown = iptables -D FORWARD -i wg0 -j ACCEPT; iptables -t nat -D POSTROUTING -o ens5 -j MASQUERADE

   [Peer]
   PublicKey = <PASTE_CLIENT_PUBLIC_KEY>
   AllowedIPs = 10.8.0.2/32, 192.168.0.0/16
   ```
5. Create `/etc/wireguard/wg0.conf` on **`OnPrem-WireGuard-Client`** (`sudo nano /etc/wireguard/wg0.conf`):
   ```ini
   [Interface]
   Address = 10.8.0.2/24
   PrivateKey = <PASTE_CLIENT_PRIVATE_KEY>

   [Peer]
   PublicKey = <PASTE_SERVER_PUBLIC_KEY>
   Endpoint = <PASTE_WIREGUARD_SERVER_PUBLIC_IP>:51820
   AllowedIPs = 10.8.0.0/24, 10.0.0.0/16
   PersistentKeepalive = 25
   ```
6. Start WireGuard on **both** servers:
   ```bash
   sudo chmod 600 /etc/wireguard/wg0.conf
   sudo systemctl enable --now wg-quick@wg0
   ```

---

### Step 12: Enable Traffic Mirroring, Flow Logs, Athena & SNS Email Alerts
1. **VPC Traffic Mirroring:**
   * Go to **VPC $\rightarrow$ Traffic Mirroring $\rightarrow$ Mirror targets** $\rightarrow$ Create target pointing to **`Traffic-Mirror-EC2`**'s network interface.
   * Create a **Mirror filter** allowing all inbound/outbound TCP/UDP traffic.
   * Create a **Mirror session** linking **`Web-EC2-AZa`**'s network interface (Source) to the Mirror Target with Session Number `1` and VNI `123`.
2. **VPC Flow Logs & Athena:**
   * Open **`Main-VPC`** $\rightarrow$ **Flow logs** tab $\rightarrow$ **Create flow log** $\rightarrow$ Filter: `All` $\rightarrow$ Destination: **Send to an Amazon S3 bucket** $\rightarrow$ Create.
   * Open **Amazon Athena** in the console to query your S3 flow logs using SQL.
3. **CloudWatch Alarms + SNS Email Alerting:**
   * Search **SNS** $\rightarrow$ **Topics** $\rightarrow$ **Create topic** (`Standard`) $\rightarrow$ Name: `Security-Alerts-Topic` $\rightarrow$ **Create subscription** $\rightarrow$ Protocol: `Email` $\rightarrow$ Enter your email and confirm the link sent to your inbox.
   * Search **CloudWatch** $\rightarrow$ **Alarms** $\rightarrow$ **Create alarm** $\rightarrow$ Select EC2 `CPUUtilization` > `80%` $\rightarrow$ Notification: Select `Security-Alerts-Topic` $\rightarrow$ **Create alarm**.

---

## How to Test & Verify Everything Works

Run these 4 quick checks from your browser terminal (via **EC2 $\rightarrow$ Connect $\rightarrow$ Session Manager**):

1. **Test Hybrid VPN Tunnel:**
   On `OnPrem-WireGuard-Client`, run:
   ```bash
   sudo wg show
   ping -c 4 10.8.0.1
   ```
   *Expected result:* `0% packet loss` and a `latest handshake` timestamp.
2. **Test Private Database Connection:**
   On `WireGuard-Server-AZb`, install the MySQL client and connect to RDS:
   ```bash
   sudo apt install -y mysql-client
   mysql -h <YOUR_RDS_ENDPOINT> -P 3306 -u admin -p
   ```
   *Expected result:* Logs into the MySQL prompt (`mysql>`) over private port `3306`.
3. **Test Traffic Mirroring:**
   On `Traffic-Mirror-EC2`, run:
   ```bash
   sudo tcpdump -i any udp port 4789
   ```
   *Expected result:* Live mirrored packets appear whenever you refresh your ALB website URL.
4. **Test Email Alerts:**
   Run this command in AWS CloudShell (top bar icon `>_`) to simulate an alert:
   ```bash
   aws cloudwatch set-alarm-state --alarm-name <YOUR_ALARM_NAME> --state-value ALARM --state-reason "Testing SNS alert"
   ```
   *Expected result:* You receive an alert email from AWS SNS within seconds.
