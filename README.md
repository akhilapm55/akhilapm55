# Hi, I'm Akhila 👋

### Cloud & DevOps | Web Developer transitioning into Cloud Engineering

I'm a web developer with **3+ years of experience building and deploying web applications**, now transitioning into **Cloud & DevOps engineering**.

My background in PHP, React.js, JavaScript, MySQL, Git, and server-side deployment has given me a strong application-development foundation. I'm now building on that foundation with **AWS, Linux, Docker, Jenkins, Terraform, Kubernetes, and CI/CD**.

I learn by building — breaking things, troubleshooting them, and documenting what I learn along the way.

---

## ☁️ Cloud & DevOps Focus

<p align="left">

<img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white" alt="AWS"/>

<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/>

<img src="https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white" alt="Jenkins"/>

<img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux"/>

<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"/>

<img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>

<img src="https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white" alt="Terraform"/>

<img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes"/>

</p>

### Currently working with

* ☁️ **AWS** — EC2, S3, IAM, VPC, RDS, DynamoDB, Redshift, CloudWatch, SNS, EFS, Lambda, Elastic Beanstalk
* 🐳 **Docker** — Images, containers, Dockerfiles, Docker Compose, Docker Hub
* 🔄 **CI/CD** — Jenkins, GitHub, webhooks, automated builds and deployments
* 🐧 **Linux** — Command line, services, networking and server administration
* 🌱 **Terraform** — Infrastructure as Code *(in progress)*
* ☸️ **Kubernetes** — Container orchestration *(in progress)*
* 🔧 **Git & GitHub** — Branching, merging, pull requests and repository workflows

---

# 🚀 Featured Projects

## 🔄 1. End-to-End CI/CD Pipeline

**Status: ✅ Completed**

My first end-to-end DevOps portfolio project connecting source control, CI/CD, containers, and cloud deployment.

### Architecture

```text
Developer
    │
    ▼
GitHub
    │
    │ Webhook
    ▼
Jenkins
    │
    ├── Build
    ├── Test
    ├── Docker Build
    └── Docker Push
            │
            ▼
       Docker Hub
            │
            ▼
        AWS EC2
            │
            ▼
      Docker Container
            │
            ▼
       Web Application
```

### Technologies

`GitHub` · `Jenkins` · `Docker` · `Docker Hub` · `AWS EC2` · `Linux` · `SSH` · `Webhook`

### What I implemented

- Created a Flask web application with `/` and `/health` endpoints.
- Created a Dockerfile and containerized the application.
- Built and tested the application locally.
- Configured Jenkins for CI/CD automation.
- Connected GitHub to Jenkins using a webhook.
- Built Docker images through Jenkins.
- Pushed Docker images to Docker Hub.
- Deployed the containerized application to AWS EC2.
- Used SSH-based deployment.
- Troubleshot Docker authentication, ports, deployment configuration and webhook connectivity.

### Repository

🔗 [View CI/CD Project](https://github.com/akhilapm55/devops-cicd-pipeline)

### Key Lesson

> A CI/CD pipeline isn't just about connecting tools. The real work is understanding what happens when one connection, credential, port, service, or deployment step fails.

---

## 🏗️ 2. Terraform Docker – Infrastructure as Code

**Status: Hands-on Project**

A practical project exploring Infrastructure as Code using Terraform and Docker.

### What I worked on

- Terraform configuration and initialization.
- Infrastructure provisioning using Terraform.
- Docker resource management through Terraform.
- Understanding Terraform providers and resources.
- Managing infrastructure through configuration files.
- Learning the Terraform plan and apply workflow.

### Technologies

`Terraform` · `Docker` · `Infrastructure as Code`

### Repository

🔗 [View Terraform Docker IaC Project](https://github.com/akhilapm55/terraform-docker-iac)

### Key Lesson

> Terraform helps manage infrastructure through declarative configuration, making infrastructure provisioning more consistent and repeatable.  
---
### 🌐 AWS VPC & Networking

**Status: Completed – Hands-on AWS Coursework**

Implemented AWS networking configurations using the AWS Management Console as part of Cloud & DevOps training.

**Topics covered:**
- VPC creation and CIDR configuration
- Public and private subnet configuration
- Internet Gateway (IGW)
- NAT Gateway
- Route tables and route associations
- Security Groups
- Network ACLs (NACLs)
- VPC peering
- Multi-subnet network architecture
- Network connectivity and routing concepts

**Implementation:** AWS Management Console

**Note:** This was completed as hands-on AWS coursework. It was not an independently developed Terraform automation project.
---

# 🔨 Current Learning & Development

## 🌱 Terraform – Infrastructure as Code

**Status: Hands-on Experience | Improving**

Worked with Terraform to provision AWS infrastructure and understand Infrastructure as Code.

**Hands-on experience:**

- Terraform configuration and providers
- AWS VPC creation
- Subnet configuration
- Internet Gateway
- Route tables and associations
- Security Groups
- EC2 provisioning
- Terraform initialization, planning and applying configurations

**Currently focusing on:**

- Reusable Terraform configurations
- Variables and outputs
- Terraform state management
- Infrastructure automation
- Building more complete AWS infrastructure

🔗 [Terraform & DevOps Projects](https://github.com/akhilapm55/terraform-docker-iac)

---

## ☸️ Kubernetes – Container Orchestration

**Status: Basic Hands-on Coursework | Learning**

Learning Kubernetes fundamentals and understanding how containerized applications are deployed and managed.

**Topics covered:**

- Pods
- Deployments
- Replica management
- Services (ClusterIP, NodePort, LoadBalancer)
- Basic Kubernetes networking
- Application deployment
- Ingress fundamentals
- Scaling and self-healing concepts

**Currently focusing on:**

- ConfigMaps and Secrets
- Namespaces
- Health checks and probes
- Kubernetes networking
- Practical application deployment

---

# 🗺️ Learning Roadmap

My learning path focuses on building practical Cloud & DevOps skills by combining my previous web development experience with cloud infrastructure, automation and deployment practices.

```text
Web Development Experience
          │
          ▼
Linux & Networking
          │
          ▼
AWS Cloud Fundamentals
          │
          ▼
Docker & Containerization
          │
          ▼
CI/CD & Jenkins
          │
          ▼
Terraform & Infrastructure as Code
          │
          ▼
Kubernetes & Orchestration
          │
          ▼
Advanced Cloud & DevOps Practices
```

### ✅ Completed / Hands-on Experience

- 3+ years of Web Development
- PHP / CodeIgniter
- React.js
- JavaScript
- MySQL
- Git & GitHub
- Linux fundamentals
- AWS fundamentals
- EC2, IAM and S3
- AWS networking coursework
- Amazon RDS / MariaDB
- DynamoDB
- Redshift Serverless
- CloudFormation
- CloudWatch and SNS
- Docker and Docker Compose
- Jenkins fundamentals
- CI/CD pipeline implementation
- GitHub webhook integration
- Docker Hub image publishing
- Application deployment to AWS EC2
- Basic Kubernetes coursework
- Terraform-based AWS infrastructure provisioning

### 🚧 Currently Improving

- Advanced Terraform and Infrastructure as Code
- Kubernetes and container orchestration
- Advanced AWS architecture
- Linux administration and troubleshooting
- Python and Bash scripting
- Monitoring and automation

### 🎯 Next Learning Goals

- Build reusable Terraform infrastructure
- Improve Kubernetes deployment and management skills
- Strengthen CI/CD automation
- Combine Terraform, Docker, Jenkins and cloud infrastructure
- Implement monitoring and logging solutions
- Build and document complete cloud deployment workflows

---

# 💻 Previous Web Development Experience

Before focusing on Cloud & DevOps, I worked as a Web Developer with over 3 years of experience building and maintaining websites and web applications.

### Technologies

`PHP` · `CodeIgniter` · `React.js` · `JavaScript` · `MySQL` · `Git` · `GitHub` · `Cloudflare`

### Experience

- Developed business websites and web applications.
- Built frontend interfaces using React.js and JavaScript.
- Worked with PHP and CodeIgniter.
- Managed MySQL databases.
- Used Git and GitHub for version control.
- Deployed applications to server environments.
- Configured SSL certificates and Cloudflare CDN.
- Performed website troubleshooting and maintenance.
- Worked with real-world application deployment and server configurations.

This experience provides a foundation for understanding both sides of software delivery: **building applications and deploying, managing and maintaining them.**

---

# 🧪 My Hands-on Learning Approach

I believe in understanding concepts through practical implementation rather than memorizing commands.

My learning approach:

```text
Understand the Concept
         ↓
Implement It
         ↓
Test the Configuration
         ↓
Troubleshoot Issues
         ↓
Understand the Root Cause
         ↓
Document the Learning
         ↓
Improve the Implementation
```

My repositories reflect my practical learning, including configurations, deployment workflows, troubleshooting experiences and project documentation.

---

# 📂 Portfolio Projects

### ☁️ Cloud & DevOps

- 🔄 [DevOps CI/CD Pipeline](https://github.com/akhilapm55/devops-cicd-pipeline) — **Hands-on Portfolio Project**
- 🏗️ [Terraform Docker IaC](https://github.com/akhilapm55/terraform-docker-iac) — **Infrastructure as Code**
- ☁️ AWS Cloud Projects — **Completed Coursework** 

### 🌐 Web Development

- 💍 [Asha & Romeo Wedding Website](https://github.com/akhilapm55/asha-romeo-wedding)
- 🥬 [FreshlyDrop](https://github.com/akhilapm55/freshly_drop)
- 🌐 [More Web Development Projects](https://github.com/akhilapm55?tab=repositories)

---

# 🛠️ Tools & Technologies

| Category               | Technologies                           |
| ---------------------- | -------------------------------------- |
| Cloud                  | AWS, Azure                             |
| Infrastructure as Code | Terraform                              |
| Containers             | Docker, Docker Compose                 |
| Orchestration          | Kubernetes                             |
| CI/CD                  | Jenkins, GitHub Actions                |
| Version Control        | Git, GitHub                            |
| Operating Systems      | Linux                                  |
| Web Servers            | Nginx                                  |
| Scripting              | Python (Basics), Bash                  |
| Development            | PHP, CodeIgniter, JavaScript, React.js |
| Databases              | MySQL, MariaDB, DynamoDB               |
| Monitoring             | AWS CloudWatch                         |
| Notifications          | AWS SNS                                |
| CDN / Edge             | Cloudflare                             |

---

# 📌 Portfolio Principles

- **Build before claiming:** Focus on actual implementation.
- **Understand the architecture:** Know why each component is used.
- **Troubleshoot and learn:** Understand failures instead of just following instructions.
- **Document practical work:** Keep projects understandable and reproducible.
- **Keep improving:** Build on existing projects rather than collecting unfinished repositories.

---

# 📫 Connect With Me

\<p align="left"> \<a href="[https://github.com/akhilapm55](https://github.com/akhilapm55)"> \<img src="[https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white](https://img.shields.io/badge/GitHub-181717?style=for-the-badge\&logo=github\&logoColor=white)" alt="GitHub"/> \</a> \<a href="[https://www.linkedin.com/in/akhila-pm-73a65b211/](https://www.linkedin.com/in/akhila-pm-73a65b211/)"> \<img src="[https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge\&logo=linkedin\&logoColor=white)" alt="LinkedIn"/> \</a> \</p>

---

### 🚀 Cloud & DevOps Engineering

**Web Development Experience | Cloud & DevOps Engineering**

Building on my 3+ years of web development experience, I'm expanding my practical skills in cloud infrastructure, containerization, CI/CD automation and Infrastructure as Code.

Currently focusing on becoming a well-rounded Cloud & DevOps Engineer through hands-on projects and continuous learning.

⭐ Explore my repositories to follow my projects and practical learning journey.
