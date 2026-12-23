# Nginx Virtual Host Hosting — 5 Static + 5 Dynamic Applications (LEMP)

A comprehensive, reusable reference for hosting **10 applications on one AWS EC2 instance** using Nginx, PHP-FPM and MySQL.

### What this project covers

- 5 static applications: HTML, CSS and JavaScript
- 5 dynamic applications: PHP, PHP-FPM and MySQL-compatible database
- Domain-based virtual hosting
- Port-based virtual hosting
- AWS CLI-based EC2 creation
- Public access and AWS Systems Manager (SSM) access
- Nginx `sites-available` and `sites-enabled` configuration
- Symbolic link-based website activation
- PHP-FPM and FastCGI integration
- Separate PHP-FPM pools for application isolation
- Application directory structure and permissions
- DNS and HTTPS configuration
- Validation, logging and troubleshooting
- Security and production best practices

> **Important:** This guide uses example domain names. Replace them with domains you own or control. Commands assume Ubuntu Linux. Package versions and service names may differ depending on your Ubuntu release.

---

# 1. Target Architecture

## 1.1 Applications

| Application | Type | Domain | Port-based URL | Document Root |
|---|---|---|---|---|
| static1 | Static | `static1.example.com` | 8081 | `/var/www/apps/static1/public` |
| static2 | Static | `static2.example.com` | 8082 | `/var/www/apps/static2/public` |
| static3 | Static | `static3.example.com` | 8083 | `/var/www/apps/static3/public` |
| static4 | Static | `static4.example.com` | 8084 | `/var/www/apps/static4/public` |
| static5 | Static | `static5.example.com` | 8085 | `/var/www/apps/static5/public` |
| dynamic1 | PHP | `dynamic1.example.com` | 8091 | `/var/www/apps/dynamic1/public` |
| dynamic2 | PHP | `dynamic2.example.com` | 8092 | `/var/www/apps/dynamic2/public` |
| dynamic3 | PHP | `dynamic3.example.com` | 8093 | `/var/www/apps/dynamic3/public` |
| dynamic4 | PHP | `dynamic4.example.com` | 8094 | `/var/www/apps/dynamic4/public` |
| dynamic5 | PHP | `dynamic5.example.com` | 8095 | `/var/www/apps/dynamic5/public` |

Domain-based hosting uses HTTP port **80** and HTTPS port **443**.

Port-based hosting uses dedicated application ports for testing or specific network requirements.

## 1.2 Architecture overview

```text
                         Internet
                            |
                            v
                       DNS / Route 53
                            |
                            v
                       AWS EC2
                            |
                  Security Group :80/:443
                            |
                            v
                          Nginx
                            |
             +--------------+--------------+
             |                             |
         Static Sites                  PHP Sites
             |                             |
       HTML/CSS/JS                    PHP-FPM
                                           |
                                           v
                                         MySQL
```

## 1.3 How LEMP works

| Component | Purpose |
|---|---|
| Linux | Operating system |
| Nginx | Web server and reverse proxy |
| MySQL | Database management system |
| PHP | Application programming language |
| PHP-FPM | Processes PHP requests received from Nginx |

Nginx serves static files directly.

When a PHP request arrives, Nginx forwards it to PHP-FPM using FastCGI. PHP processes the request and can communicate with MySQL when the application requires database access.

**Important distinction:**

- Static website: Browser → Nginx → HTML/CSS/JavaScript.
- Dynamic PHP website: Browser → Nginx → PHP-FPM → PHP application.
- Database-backed PHP website: Browser → Nginx → PHP-FPM → PHP application → MySQL.

A static website does not require PHP-FPM or MySQL.

---

# 2. AWS Prerequisites

You need:

- AWS CLI configured
- An AWS Region
- A VPC and subnet
- A security group
- An Ubuntu AMI
- An IAM instance profile containing `AmazonSSMManagedInstanceCore`
- DNS records for your domains, if using real domains

Recommended network design:

```text
Internet
   |
   +---- DNS ----> EC2 Public IP / Elastic IP
   |
   +---- HTTP/HTTPS :80/:443
   |
AWS EC2
   |
   +---- Nginx
   |      |
   |      +---- Static Applications
   |      |
   |      +---- PHP Applications
   |                 |
   |                 v
   |              PHP-FPM
   |                 |
   |                 v
   |               MySQL
   |
   +---- SSM Agent
```

**Best practice:** Prefer AWS Systems Manager Session Manager instead of exposing SSH port 22 publicly.

For production, use an Elastic IP, load balancer or another stable public entry point as appropriate.

---

# 3. AWS CLI — Create EC2 for Public and SSM Access

## 3.1 Set variables

Run these commands from a workstation where AWS CLI is configured.

```bash
export AWS_REGION="ap-south-1"
export VPC_ID="vpc-xxxxxxxx"
export SUBNET_ID="subnet-xxxxxxxx"
export INSTANCE_PROFILE="EC2-SSM-Role"
export INSTANCE_NAME="nginx-vhost-server"
```

Check the AWS identity:

```bash
aws sts get-caller-identity
```

Check the configured region:

```bash
aws configure get region
```

## 3.2 Find an Ubuntu AMI

Example using Ubuntu 24.04:

```bash
aws ec2 describe-images \
  --region "$AWS_REGION" \
  --owners 099720109477 \
  --filters \
    "Name=name,Values=ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*" \
    "Name=state,Values=available" \
  --query 'Images | sort_by(@,&CreationDate)[-1].[ImageId,Name]' \
  --output table
```

Store the returned AMI ID:

```bash
export AMI_ID="ami-xxxxxxxx"
```

> AMI IDs are region-specific. Always verify the AMI in your selected AWS Region.

## 3.3 Verify the instance profile

Check that the instance profile exists:

```bash
aws iam get-instance-profile \
  --instance-profile-name "$INSTANCE_PROFILE"
```

The attached IAM role should have the `AmazonSSMManagedInstanceCore` policy or equivalent permissions.

The EC2 instance also needs network connectivity to Systems Manager endpoints.

---

# 4. Security Group

Create a security group:

```bash
export SG_ID=$(aws ec2 create-security-group \
  --region "$AWS_REGION" \
  --group-name nginx-vhost-sg \
  --description "Security group for Nginx virtual host server" \
  --vpc-id "$VPC_ID" \
  --query 'GroupId' \
  --output text)

echo "$SG_ID"
```

## 4.1 Allow HTTP

```bash
aws ec2 authorize-security-group-ingress \
  --region "$AWS_REGION" \
  --group-id "$SG_ID" \
  --protocol tcp \
  --port 80 \
  --cidr 0.0.0.0/0
```

## 4.2 Allow HTTPS

```bash
aws ec2 authorize-security-group-ingress \
  --region "$AWS_REGION" \
  --group-id "$SG_ID" \
  --protocol tcp \
  --port 443 \
  --cidr 0.0.0.0/0
```

## 4.3 Port-based testing

If application ports must be directly accessible during lab testing, restrict access to your own public IP.

Set your IP range:

```bash
export MY_IP_CIDR="YOUR_PUBLIC_IP/32"
```

Allow the required application ports:

```bash
for PORT in 8081 8082 8083 8084 8085 8091 8092 8093 8094 8095
do
  aws ec2 authorize-security-group-ingress \
    --region "$AWS_REGION" \
    --group-id "$SG_ID" \
    --protocol tcp \
    --port "$PORT" \
    --cidr "$MY_IP_CIDR"
done
```

Replace `YOUR_PUBLIC_IP` with your actual public IP address.

**Production recommendation:** Do not expose all application ports publicly. Prefer:

```text
Internet
   |
   v
HTTPS :443
   |
   v
Nginx / Application Load Balancer
   |
   +---- Application 1
   +---- Application 2
   +---- Application 3
```

Restrict direct application ports to trusted networks or use Nginx as the public entry point.

> If a security group rule already exists, AWS may return a duplicate-rule error. Inspect the existing rules before attempting to add them again.

---

# 5. Launch EC2

Launch the instance:

```bash
INSTANCE_ID=$(aws ec2 run-instances \
  --region "$AWS_REGION" \
  --image-id "$AMI_ID" \
  --instance-type t3.micro \
  --subnet-id "$SUBNET_ID" \
  --security-group-ids "$SG_ID" \
  --iam-instance-profile Name="$INSTANCE_PROFILE" \
  --associate-public-ip-address \
  --tag-specifications \
  "ResourceType=instance,Tags=[{Key=Name,Value=$INSTANCE_NAME}]" \
  --query 'Instances[0].InstanceId' \
  --output text)

echo "$INSTANCE_ID"
```

Wait for the instance:

```bash
aws ec2 wait instance-running \
  --region "$AWS_REGION" \
  --instance-ids "$INSTANCE_ID"
```

Get the public IP:

```bash
aws ec2 describe-instances \
  --region "$AWS_REGION" \
  --instance-ids "$INSTANCE_ID" \
  --query 'Reservations[0].Instances[0].PublicIpAddress' \
  --output text
```

> Instance type, storage and network settings should be selected according to the expected workload. A small instance is suitable for a basic learning lab, not necessarily for ten production applications.

---

# 6. Connect Using AWS Systems Manager

Check whether the instance is registered with SSM:

```bash
aws ssm describe-instance-information \
  --region "$AWS_REGION"
```

Start a Session Manager shell:

```bash
aws ssm start-session \
  --region "$AWS_REGION" \
  --target "$INSTANCE_ID"
```

Inside EC2:

```bash
whoami
hostname
uname -a
```

## Why SSM?

SSM avoids the need to expose SSH port 22 publicly.

```text
Administrator
      |
      v
AWS Systems Manager
      |
      v
EC2 Instance
```

The EC2 instance needs:

- A suitable IAM instance profile.
- SSM Agent installed and running.
- Network connectivity to Systems Manager endpoints.
- Appropriate permissions for the administrator starting the session.

---

# 7. Update the Linux Server

Inside EC2:

```bash
sudo apt update
sudo apt upgrade -y
```

Check the OS:

```bash
cat /etc/os-release
```

Check CPU:

```bash
nproc
```

Check memory:

```bash
free -h
```

Check disk:

```bash
df -h
```

---

# 8. Install Nginx

Install Nginx:

```bash
sudo apt install -y nginx
```

Enable Nginx at boot and start it:

```bash
sudo systemctl enable --now nginx
```

Check version:

```bash
nginx -v
```

Check service:

```bash
sudo systemctl status
