# Cloud Portfolio - AWS Implementation
[**Checkout my Portfolio! - travistma.com**](https://travistma.com/)

This repository documents my end-to-end implementation of the Cloud Resume Challenge, originally created by Forrest Brazeal, designed to help aspiring cloud professionals build real-world, multi-service cloud applications using modern AWS technologies.

This project demonstrates my ability to architect, secure, build, and automate a production-grade, serverless web application using AWS. The challenge also emphasizes DevOps excellence, identity management, CI/CD, IaC, and cloud security best practices.

[**Forrest Brazeal - Cloud Resume Challenge**](https://cloudresumechallenge.dev/)

# Overview

This project consists of a fully deployed personal website built on AWS using:

- **S3 static hosting**
- **CloudFront CDN with HTTPS**
- **Route 53 custom domain**
- **DynamoDB visitor counter**
- **Lambda API backend**
- **API Gateway**
- **AWS SAM (Infrastructure-as-Code)**
- **CI/CD pipeline with GitHub Actions + AWS OIDC**

It reflects hands-on experience in **serverless architecture**, **DevSecOps**, **automation**, and **cloud security**.

---

# Key Skills Areas

### **Full-Stack & Cloud Development**
- HTML, CSS, JavaScript
- Python (boto3)
- S3 static hosting + CloudFront delivery

### **Infrastructure-as-Code**
- AWS CloudFormation
- AWS Serverless Application Model (SAM)

### **Serverless Architecture**
- Lambda  
- DynamoDB  
- API Gateway  
- CloudFront, S3, Route 53  

### **Security**
- IAM Identity Center (SSO)  
- IAM policies and permission boundaries  
- HTTPS via ACM  
- CORS  
- Public access hardening and resource policies

### **Networking**
- DNS (Route 53)  
- CDN distribution and caching  
- Domain validation  

### **DevOps / CI/CD**
- GitHub Actions (multi-stage pipeline)
- AWS OIDC identity federation  
- Automated SAM builds
- Automated tests (pytest)
- Automated frontend sync to S3

---

# 1. AWS Account, Organization & Identity Setup

### **Account & MFA**
- Created AWS account and enabled MFA on root immediately.
- Avoided using root for any operational or deployment tasks.

### **Multi-Account Organization Structure**
- Created AWS Organization with:
  - **Testing OU**
  - **Production OU**
- Separate accounts used for better isolation and billing clarity.

### **IAM Identity Center (SSO)**
- Configured Identity Center for centralized account access.
- Created a **test-user** with appropriate permission sets.
- Temporarily used Admin permissions during development, with intent to scope down to least privilege.

---

# 2. Billing & Cost Controls

- Created a **DailySpendingLimit** AWS Budget.
  - Limit: **$2/day**
  - Alert at 50%
- Purpose:
  - Detect unexpected charges
  - Monitor CloudFront, Route 53, and deployment activity
  - Prevent misconfigurations during experimentation

---

# 3. Deploying S3 & Static Website Hosting Using AWS SAM

### **SAM Setup**
- Initialized environment using `sam init`
- Built and deployed with `sam build` and `sam deploy --guided`
- Adjusted Python runtime in the SAM template to match environment capabilities

### **S3 Bucket Deployment**
- Created an S3 bucket via IaC
- Enabled static website hosting
- Added `IndexDocument: index.html`
- Wrote a Bucket Policy to allow public read access for files
- Managed Block Public Access based on deployment flow

### **Frontend Deployment**
- Created `/website` directory containing:
  - `index.html`
  - `script.js`
  - `style.css`
- Deployed to S3 using:
  - `aws s3 sync ./website s3://<bucket-name>`

**Why `sync`?**  
- Efficient  
- Upload only changed files  
- Remove stale files (with `--delete`)  
- Ideal for CI/CD automation  

---

# 4. Deploying CloudFront CDN

- CloudFront distribution created via SAM/CloudFormation.
- Pulled origin from the S3 website endpoint.
- Set caching TTLs to **0** for development (instant refresh).
- Configured:
  - `DefaultRootObject: index.html`
  - `ViewerProtocolPolicy`
  - Custom origin settings
- CloudFront later used by Route 53 for custom domain routing.

---
# 5. Custom Domain + Route 53 DNS

### **Domain Setup**
- Purchased `travistma.com` via Route 53.
- Hosted Zone automatically created.

### **DNS Routing**
- Created A Record via IaC:
  - Alias → CloudFront Distribution
- Used CloudFront’s global HostedZoneId (`Z2FDTNDATAQYW2`)
- Result:  
  Requests → Route 53 → CloudFront → S3 → Website

---

# 6. HTTPS & AWS Certificate Manager (ACM)

CloudFront only accepts ACM certificates **from us-east-1**.

### **Steps Taken**
1. Created a separate SAM template for ACM in **us-east-1**.
2. Validated domain ownership via DNS automatically.
3. Retrieved the issued ACM Certificate ARN.
4. Added it into `ViewerCertificate` of the CloudFront distribution.
5. Added Alternate Domain Name (CNAME) to CloudFront.

Result:  
**`https://travistma.com` now loads securely without 403 errors.**

---

# 7. Visitor Counter (DynamoDB + Lambda + API Gateway)

### **DynamoDB Table**
Single-item table stores:
`id: "visitorCount"
views: <number>
`

### **Lambda Logic**
Lambda function:
- Fetches current visitor count  
- Converts DynamoDB decimals → integers  
- Increments count  
- Updates DynamoDB  
- Returns JSON with CORS headers enabled  

### **API Gateway**
SAM auto-generated:
- Route: `/count`
- Method: GET
- Lambda integration

### **Frontend Integration**
JavaScript fetches count and updates HTML:

Flow:  
Browser → CloudFront → API Gateway → Lambda → DynamoDB → Lambda → Browser

---

# 8. CI/CD Pipeline (Back-End + Front-End)

### **Identity: OIDC for GitHub Actions**
- IAM role created for GitHub → AWS federation
- No AWS access keys used
- Least privilege: CloudFormation, Lambda, DynamoDB, S3, etc.

### **Backend Pipeline**
Triggered on push:
1. Install dev dependencies
2. Run tests (pytest + mocks)
3. Build SAM (`sam build`)
4. Deploy infra (`sam deploy`)

### **Frontend Pipeline**
Triggered after successful infra build:
- Sync latest `/website` folder to S3
- Uses the same OIDC IAM role

---

