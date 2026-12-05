<div align="center">

# Hi, I'm Omar Tamer 👋
### DevOps Engineer · Cairo, Egypt 🇪🇬

DevOps Engineer with 1 year of hands-on experience in containerized deployments, CI/CD automation, and Linux-based infrastructure across cloud and on-premises environments. Skilled in Docker, Kubernetes, and Nginx, with a focus on deployment reliability and reducing operational complexity through practical automation.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-omar--tamer03-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/omar-tamer03/)
[![Email](https://img.shields.io/badge/Email-omartamerdev-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:omartamerdev@gmail.com)
[![Blog](https://img.shields.io/badge/Blog-omar--blogs-2962FF?style=for-the-badge&logo=hashnode&logoColor=white)](https://omar-blogs.hashnode.dev/)
[![Portfolio](https://img.shields.io/badge/Portfolio-Live_Site-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://omartamerportfolio.lovable.app/)

</div>

<br/>

## About Me

-  DevOps Engineer at **Prime Academy**, running production infrastructure for 8 services
-  Hands-on with **Docker Swarm, Kubernetes, Terraform, and CI/CD**
-  Built a **production-grade AI healthcare platform on AWS EKS** (graduation project)
-  Cut CI compute usage ~89% and NAT data-transfer cost ~40% on that platform
-  BSc Computer Science, Egyptian E-Learning University (2022–2026)
-  Currently completing the **Professional DevSecOps Engineer** program at NTI
-  Writing about DevOps at **[omar-blogs.hashnode.dev](https://omar-blogs.hashnode.dev/)**

<br/>

## Tech Stack

<div align="center">

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=FF9900)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=for-the-badge&logo=google-cloud&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Traefik](https://img.shields.io/badge/Traefik-24A1C1?style=for-the-badge&logo=traefikproxy&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Loki](https://img.shields.io/badge/Loki-F5A800?style=for-the-badge&logo=grafana&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

</div>

<br/>

##  Experience

### DevOps Engineer · Prime Academy
*Jun 2026 – Present · Remote*

- Migrated 8 production services to a new server in ~15 minutes using declarative Docker Swarm configuration, cutting manual deployment steps and environment drift.
- Containerized all 8 services on non-root Alpine images with 3-replica rolling updates, shrinking image size by ~55% via multi-stage builds.
- Built multi-environment GitHub Actions CI/CD pipelines (Beta/Production) with service-level change detection, dynamic build matrices, BuildKit caching, SHA-tagged images, and Docker Swarm deployments over SSH.
- Hardened production by moving secrets to Docker secrets, enforcing non-root containers, and restricting hidden-file access through Nginx.
- Configured Nginx as a reverse proxy for SPA fallback, static asset caching, SSE streaming, Cloudflare R2 proxying, and maintenance mode.
- Centralized container logs with Dozzle behind Basic Auth and set up per-service log rotation.

### DevOps Engineer · EDP 50Hetz
*Oct 2025 – Jan 2026 · Remote*

- Built a Python data-collection pipeline running in on-prem Kubernetes Pods, securing metric retrieval to NetApp storage via an Nginx reverse proxy.
- Engineered service-to-service communication across container networking and on-prem cluster management.

### DevOps Engineer · Freelance
*Aug 2025 – Oct 2025 · Remote*

- Implemented a containerized architecture with Docker and Dokploy, isolating Frontend, Backend, Nginx, and Database into separate services.
- Chose Dokploy over Kubernetes for a small-scale workload to cut operational overhead, with webhook-triggered deployments and GitHub Actions CI/CD including integration testing before production releases.

<br/>

##  Education

| | |
|---|---|
| **Egyptian E-Learning University** · BSc Computer Science | 2022 – 2026 |
| **National Telecommunication Institute (NTI)** · Professional DevSecOps Engineer (Digital Egypt Youth – HireReady), a 294-hour program covering Linux, Bash, Python, Git, Docker, Kubernetes, AWS, OpenStack, Terraform, and Ansible | Oct 2026 – Jan 2027 |

<br/>

##  Featured Projects

| Project | Highlights | Stack |
|---|---|---|
| **Production-Grade AI Healthcare Platform on AWS EKS** | 6+ microservices via Helm; CloudFront + S3 offloading cut ALB load; AI inference moved to Bedrock (3–5 min → 1–3 sec latency); Prometheus + Loki + Grafana observability; ~89% less CI compute, ~40% lower NAT cost | `AWS` `EKS` `Terraform` `GitHub Actions` |
| **Automated Django CI/CD & ECS Fargate Deployment** | Multi-AZ ALB, VPC networking, NAT gateways, IAM controls; GitHub Actions pipeline for build/test/deploy; RDS PostgreSQL with replication | `AWS` `Terraform` `Docker` |
| **Highly Available Multi-VPC AWS Infrastructure** | VPC peering + bastion host access; Auto Scaling Groups for app and proxy tiers with load-balanced routing | `AWS` `Terraform` `Networking` |
| **Scalable Serverless Web Application** | Lambda + DynamoDB + API Gateway; Route 53 + ACM for DNS/SSL; S3 + CloudFront frontend hosting | `Lambda` `DynamoDB` `CloudFront` |
| **Highly Available Multi-Server Platform with Jenkins CI/CD** | NFS shared storage, MySQL backend, Apache web servers, load balancer across EC2; Jenkins-driven deployments | `Jenkins` `AWS` `SQL` |

<br/>

##  Certifications

-  [Google Associate Cloud Engineer](https://www.credly.com/badges/c2391562-0946-4838-a078-a4779b9ae929/public_url) *(Feb 2026)* 🔗
-  [AWS Solutions Architect – Associate](https://www.credly.com/badges/3ba2a77f-8892-4c80-9b3e-e43d3667c312/public_url) *(Sep 2025)* 🔗
-  Microsoft Security Fundamentals *(Sep 2025)*
-  [Microsoft Azure Fundamentals](https://www.credly.com/badges/d4d4bd6c-bcc4-486f-8242-f9364d8d8414/public_url) *(Jun 2025)* 🔗
-  [AWS Certified Cloud Practitioner](https://www.credly.com/badges/dc61ec71-6597-45c0-bd8d-c58d8a5c4627/public_url) *(Mar 2024)* 🔗

<br/>

##  Languages

**Arabic** (Native) · **English** (Intermediate)

<br/>

---

<div align="center">

**Open to remote & on-site opportunities** · Cairo, Egypt
📧 omartamerdev@gmail.com

</div>
