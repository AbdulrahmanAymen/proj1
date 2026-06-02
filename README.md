# Terraform AWS Infrastructure with GitHub Actions CI/CD

## Overview
A complete Infrastructure-as-Code (IaC) solution that automates EC2 instance provisioning on AWS using Terraform, containerizes a Node.js application with Docker, and deploys it automatically via GitHub Actions CI/CD pipeline. Demonstrates full integration of infrastructure automation, containerization, and continuous deployment.

##  Architecture
GitHub Repository Push
↓
GitHub Actions CI/CD Pipeline (deploy.yaml)
├── Job 1: Deploy Infrastructure
│   ├── Terraform init
│   ├── Terraform plan
│   └── Terraform apply → EC2 instance created
│
└── Job 2: Deploy Application
├── Build Docker image
├── Push to AWS ECR
└── SSH into EC2 → Run Docker container
↓
Application running on EC2:80

## 📋 Project Structure

### **1. terraform/** - Infrastructure as Code
Provisions AWS infrastructure using Terraform.

**Files:**
- `main.tf` - EC2 instance, security groups, IAM, key pairs
- `variables.tf` - Input variables (region, SSH keys, key name)
- `outputs.tf` - Outputs public IP of EC2 instance
- `terraform.tfstate` - Stored in S3 bucket

**Resources Created:**
- EC2 instance (t2.micro, Ubuntu)
- Security group (allows SSH:22, HTTP:80)
- IAM instance profile (ECR login permissions)
- SSH key pair

### **2. .github/workflows/deploy.yaml** - CI/CD Pipeline

**Two Jobs:**

**Job 1: deploy-infra**
- Triggers on push to `Complete-CI/CD-with-Terraform-AWS` branch
- Initializes Terraform with S3 backend
- Plans and applies Terraform configuration
- Creates EC2 instance on AWS
- Outputs instance public IP

**Job 2: deploy-app**
- Runs after `deploy-infra` completes
- Builds Docker image from Dockerfile
- Authenticates with AWS ECR
- Pushes image to ECR registry
- SSHs into EC2 instance
- Installs Docker and AWS CLI on EC2
- Pulls Docker image from ECR
- Runs container on EC2 (exposes port 80)

### **3. app.js** - Node.js Application
Simple Express.js server:
- Listens on port 8080
- Returns "Service is up and running" on GET /
- Containerized via Dockerfile

### **4. Dockerfile** - Application Containerization
- Packages Node.js application in a container
- Exposes port 8080
- Ready for deployment on EC2

##  Tech Stack
- **IaC:** Terraform
- **CI/CD:** GitHub Actions
- **Cloud Provider:** AWS (EC2, ECR, IAM)
- **Containerization:** Docker
- **Application:** Node.js / Express.js
- **Remote State:** AWS S3
- **Container Registry:** AWS ECR
- **Deployment Method:** SSH

## Prerequisites

### **Local Setup**
- Git repository access
- Terraform installed locally

### **AWS Setup**
- AWS Account
- S3 bucket for Terraform state (name in secrets)
- AWS access key and secret key
- ECR repository created

### **GitHub Secrets** (Required)
Set these in GitHub repo → Settings → Secrets and variables:
- `AWS_ACCESS_KEY_ID` - AWS access key
- `AWS_SECRET_ACCESS_KEY` - AWS secret key
- `AWS_TF_STATE_BUCKET_NAME` - S3 bucket name for Terraform state
- `AWS_SSH_KEY_PRIVATE` - Private SSH key (PEM format)
- `AWS_SSH_KEY_PUBLIC` - Public SSH key

## How to Use

### **Step 1: Prepare AWS**
```bash
# Create S3 bucket for Terraform state
aws s3 mb s3://your-terraform-state-bucket

# Create ECR repository
aws ecr create-repository --repository-name example-node-app --region us-east-1
```

### **Step 2: Set Up SSH Keys**
```bash
# Generate SSH key pair (if you don't have one)
ssh-keygen -t rsa -b 4096 -f deployer-key

# Add to GitHub Secrets:
# - AWS_SSH_KEY_PRIVATE: (contents of deployer-key)
# - AWS_SSH_KEY_PUBLIC: (contents of deployer-key.pub)
```

### **Step 3: Set GitHub Secrets**
Go to GitHub repo → Settings → Secrets and variables
- Add all 5 secrets listed above

### **Step 4: Trigger Deployment**
Push code to `Complete-CI/CD-with-Terraform-AWS` branch:
```bash
git checkout -b Complete-CI/CD-with-Terraform-AWS
git push origin Complete-CI/CD-with-Terraform-AWS
```

### **Step 5: Monitor GitHub Actions**
1. Go to GitHub repo → Actions tab
2. Watch `deploy.yaml` workflow run
3. See two jobs execute:
   - `deploy-infra` - Creates EC2
   - `deploy-app` - Deploys container

### **Step 6: Access Application**
Once workflow completes:
```bash
# Get EC2 public IP from Terraform output
# OR check GitHub Actions job output

# Access the application
curl http://<EC2_PUBLIC_IP>
# Returns: "Service is up and running"
```

##  What This Project Demonstrates

 **Infrastructure as Code** - Complete AWS infrastructure defined in Terraform
 **CI/CD Automation** - GitHub Actions fully automates deployment
 **Containerization** - Docker for consistent application deployment
 **Security** - IAM roles, SSH key authentication, security groups
 **State Management** - Remote Terraform state in S3
 **Multi-Stage Deployment** - Infrastructure creation followed by app deployment
 **Container Registry** - Leverages AWS ECR for image storage
**Infrastructure Provisioning** - Automatic EC2 setup with all dependencies

##  Key Features

1. **Fully Automated** - One push triggers complete infrastructure + app deployment
2. **Repeatable** - Run workflow multiple times, same results
3. **Version Controlled** - All infrastructure defined in Git
4. **Scalable** - Easy to modify instance type, region, security rules
5. **Cost Optimized** - Uses t2.micro (free tier eligible)
6. **Production Ready** - Security groups, IAM, remote state

##  Workflow Stages

### **Stage 1: Infrastructure Provisioning**
Terraform init
↓
Terraform plan (shows what will be created)
↓
Terraform apply (creates EC2, security group, IAM, keys)
↓
Output: EC2 Public IP

### **Stage 2: Application Deployment**
Build Docker image (from Dockerfile)
↓
Login to ECR
↓
Push image to ECR
↓
SSH into EC2
↓
Install Docker and AWS CLI on EC2
↓
Login to ECR from EC2
↓
Pull Docker image
↓
Run container on EC2:80
↓
App accessible at http://<EC2_IP>

##  Troubleshooting

**Issue: GitHub Actions workflow fails**
- Check GitHub Secrets are set correctly
- Verify AWS credentials have necessary permissions

**Issue: Terraform plan fails**
- Verify AWS credentials in GitHub Secrets
- Check S3 bucket name is correct
- Ensure IAM user has EC2, IAM, and other permissions

**Issue: SSH into EC2 fails**
- Verify private SSH key in GitHub Secrets is correct
- Check security group allows SSH (port 22) from GitHub Actions IP
- Verify EC2 instance is running

**Issue: Docker container fails to start**
- SSH into EC2 and check Docker logs: `sudo docker logs myappcontainer`
- Verify ECR image was pushed successfully
- Check EC2 IAM role has ECR permissions

**Issue: Application not accessible**
- Verify security group allows HTTP (port 80)
- Check if container is running: `sudo docker ps`
- Verify app is listening on port 8080 inside container

##  What I Learned

- Terraform best practices for AWS provisioning
- GitHub Actions workflow automation
- Docker containerization and deployment
- AWS ECR for container registry
- Infrastructure and application deployment orchestration
- CI/CD pipeline design
- SSH automation with GitHub Actions
- Remote state management with Terraform
- AWS security groups and IAM roles

## Future Improvements

- [ ] Add multiple environments (dev, staging, prod)
- [ ] Implement monitoring (CloudWatch, metrics)
- [ ] Add auto-scaling groups
- [ ] Use load balancer (ALB/NLB)
- [ ] Implement health checks
- [ ] Add RDS database
- [ ] Implement blue-green deployments
- [ ] Add Kubernetes instead of single EC2
- [ ] Implement infrastructure drift detection
- [ ] Add cost optimization measures

##  Environment Variables

**GitHub Actions Environment:**
- `AWS_ACCESS_KEY_ID` - Provided by GitHub Secrets
- `AWS_SECRET_ACCESS_KEY` - Provided by GitHub Secrets
- `TF_STATE_BUCKET_NAME` - Provided by GitHub Secrets
- `PRIVATE_SSH_KEY` - Provided by GitHub Secrets
- `PUBLIC_SSH_KEY` - Provided by GitHub Secrets
- `AWS_REGION` - hardcoded: us-east-1

**Terraform Variables:**
- `region` - default: us-east-1
- `public_key` - SSH public key
- `private_key` - SSH private key
- `key_name` - EC2 key pair name

##  License
Open source - Feel free to use and modify

##  Author
Abdulrahman Ayman - DevOps Engineer

##  Contact
- Email: abdulrahmanaymen150@gmail.com
- GitHub: [@AbdulrahmanAymen](https://github.com/AbdulrahmanAymen)
- LinkedIn: [abdulrahman-aymen](https://linkedin.com/in/abdulrahman-aymen)
