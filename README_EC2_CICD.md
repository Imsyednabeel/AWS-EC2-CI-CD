# 🚀 CI/CD Pipeline on AWS EC2 with CodeDeploy & CodePipeline

This project demonstrates how to set up a **CI/CD pipeline** on an **EC2 instance** using:
- **AWS EC2** (t2.micro, Amazon Linux 2023)
- **AWS CodeDeploy**
- **AWS CodePipeline**
- **GitHub Repository** as source

The pipeline automatically deploys a static website hosted on EC2 whenever changes are pushed to GitHub.

---

## 📌 Architecture Workflow

1. Developer pushes code → GitHub repo (`Vegename`).
2. **AWS CodePipeline** detects changes (via GitHub App connection).
3. Pipeline retrieves **SourceArtifact** from GitHub.
4. **AWS CodeDeploy** deploys files to **EC2 instance** (`/var/www/html`).
5. Updated website is served via Nginx/Apache on EC2.

---

## 🔑 Prerequisites

- AWS Account (with IAM admin permissions for CodeDeploy/CodePipeline).
- GitHub repository with your website code.
- SSH key pair to access EC2 instance.
- Installed CodeDeploy agent on EC2.

---

## ⚙️ Steps to Implement

### 1️⃣ Launch EC2 Instance
- Go to **EC2 Console** → Launch Instance.
- Name: `CI/CD Pipeline-demo`
- AMI: **Amazon Linux 2023**
- Instance type: `t2.micro` (Free tier eligible)
- Network: Custom VPC + public subnet.
- Security Group: Allow **SSH (22)**, **HTTP (80)**.

### 2️⃣ Connect & Setup Server
- Connect via SSH or WinSCP.
- Install updates and CodeDeploy agent:
```bash
sudo yum update -y
sudo yum install ruby -y
sudo yum install wget -y
cd /home/ec2-user
wget https://aws-codedeploy-us-east-2.s3.us-east-2.amazonaws.com/latest/install
chmod +x ./install
sudo ./install auto
sudo service codedeploy-agent status
```
- Upload static site files to `/var/www/html/` and verify in browser.

### 3️⃣ Create GitHub Repo
- Example repo: `Vegename`
- Push static site files (`index.html`, `appspec.yml`, etc.)

### 4️⃣ Configure AWS CodeDeploy
- Application name: `Vegeweb`
- Deployment group: `vegesite`
- Service role: `CodeDeployServiceRole` with permissions.
- Deployment type: **In-Place** (updates same instance).

### 5️⃣ Setup CodePipeline
- Create pipeline: `ec2pipeline`
- Source: **GitHub (via GitHub App)** → select `Vegename` repo.
- Build: Skipped (direct static deployment).
- Deploy: **AWS CodeDeploy** → application `Vegeweb`, deployment group `vegesite`.

### 6️⃣ Test Deployment
- Push changes to GitHub `main` branch.
- Pipeline triggers → deploys updates to EC2 automatically.
- Open EC2 public IP in browser to verify updated site.

---

## 📂 Repository Structure

```
Vegename/
│── appspec.yml          # CodeDeploy instructions
│── index.html           # Homepage
│── css/                 # Stylesheets
│── js/                  # JavaScript files
│── images/              # Assets
```

Example `appspec.yml`:
```yaml
version: 0.0
os: linux
files:
  - source: /
    destination: /var/www/html
permissions:
  - object: /var/www/html
    owner: ec2-user
    group: ec2-user
hooks:
  AfterInstall:
    - location: scripts/restart_server.sh
      timeout: 300
      runas: ec2-user
```

---

## 📊 Screenshots (from project)

- EC2 Instance Launch & Network Setup  
- WinSCP File Transfer to `/var/www/html/`  
- Website Running in Browser  
- CodeDeploy Agent Installation  
- GitHub Repo & Commit (`Vegename`)  
- CodeDeploy Application + Deployment Group  
- CodePipeline Setup with GitHub → CodeDeploy  
- Successful Pipeline Deployment  

---

## ✅ Outcome

With this pipeline:
- Every GitHub push automatically triggers a deployment.
- Static website updates are reflected live on EC2.
- AWS CodeDeploy ensures reliable rollouts with rollback support.

---

## 🔮 Next Steps

- Add **Load Balancer + Auto Scaling Group** for high availability.
- Enable **HTTPS (SSL/TLS)** via ACM or Let’s Encrypt.
- Add **CloudWatch monitoring** for pipeline and instance health.

---

💡 *This project was implemented and tested end-to-end on AWS EC2 with CodeDeploy & CodePipeline.*
