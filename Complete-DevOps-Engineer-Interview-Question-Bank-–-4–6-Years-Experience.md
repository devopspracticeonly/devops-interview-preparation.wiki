### Complete DevOps Engineer Interview Question Bank – 4–6 Years Experience

For an experienced DevOps Engineer, interviewers generally evaluate five major areas:

* DevOps tools: Whether you understand and have implemented the tools.

* Tool architecture: How individual tools communicate and work together.

* DevOps architecture: How you design complete CI/CD and cloud infrastructure.

* System design: Whether you can design scalable, secure and highly available systems.

* Troubleshooting: Whether you can identify root causes and resolve production issues.

I've structured this question bank around AWS, Linux, Docker, Kubernetes, EKS, Terraform, Jenkins, GitHub Actions, ArgoCD, Prometheus, Grafana, SonarQube and security tools.

Preparation coverage

### 14

Technical areas

### 150+

Interview questions

### 5

Architecture categories

### 4–6

Years experience focus

Curated preparation targets, not statistically verified interview-frequency counts.

### Part 1. DevOps tools – Most repeated questions

### 1\. Linux – 12 questions

High priority

* Explain Linux architecture.

* What happens when you execute a Linux command?

* What is the difference between a process and a thread?

* What are zombie and orphan processes?

* How do you troubleshoot 100% CPU utilization?

* How do you troubleshoot 100% disk utilization?

* What is the difference between `df`, `du` and `lsblk`?

* Explain Linux file permissions: `chmod`, `chown` and `umask`.

* What is the difference between `kill`, `kill -9` and `pkill`?

* How do you troubleshoot a service that is not starting?

* Explain cron jobs and how to schedule scripts.

* How do you check network connectivity, listening ports and DNS resolution?

Practical commands to prepare:

```bash
top
ps aux
free -h
df -h
du -sh
lsblk
iostat
vmstat
ss -tulnp
lsof
journalctl
systemctl
```

### 2\. Git and GitHub – 10 questions

* Explain Git architecture.

* What is the difference between Git merge and rebase?

* What is the difference between `git fetch` and `git pull`?

* How do you resolve merge conflicts?

* What is the difference between `git reset`, `git revert` and `git checkout`?

* What is a Git branching strategy?

* How do you sync one branch with another?

* How do you revert a particular commit?

* What are GitHub pull requests and branch protection rules?

* How do you manage GitHub secrets and repository permissions?

Practical commands:

```bash
git clone
git branch
git checkout
git switch
git fetch
git pull
git merge
git rebase
git cherry-pick
git revert
git log
git stash
```

### 3\. Jenkins – 10 questions

High priority

* Explain Jenkins architecture.

* What is the difference between Jenkins controller and agent?

* What is a Jenkins declarative pipeline?

* What is the difference between declarative and scripted pipelines?

* What is a Jenkinsfile?

* What is a multibranch pipeline?

* How do you configure Jenkins agents?

* How do you manage credentials and secrets in Jenkins?

* How do you troubleshoot a failed Jenkins pipeline?

* How do you execute parallel stages in Jenkins?

Important practical questions:

* How do you configure Jenkins with Docker?

* How do you connect Jenkins with GitHub?

* How do you integrate SonarQube?

* How do you build and push images to ECR?

* How do you deploy applications to EKS?

### 4\. Docker – 12 questions

High priority

* Explain Docker architecture.

* What is the difference between Docker image and container?

* What is the difference between Docker and virtual machines?

* Explain Dockerfile instructions.

* What is the difference between `CMD` and `ENTRYPOINT`?

* What is the difference between `COPY` and `ADD`?

* What is a multi-stage Docker build?

* What are Docker volumes and bind mounts?

* What is the difference between bridge, host and overlay networks?

* How do you reduce Docker image size?

* How do you troubleshoot a container that exits immediately?

* How do you build multi-architecture Docker images for AMD64 and ARM64?

Practical commands:

```bash
docker build
docker run
docker ps
docker images
docker logs
docker exec
docker inspect
docker stats
docker network
docker volume
docker system prune
```

### 5\. Kubernetes – 15 questions

Very high priority

* Explain Kubernetes architecture.

* Explain API Server, Scheduler, Controller Manager and etcd.

* What happens internally when you execute `kubectl apply`?

* What is the difference between Deployment, StatefulSet and DaemonSet?

* What is the difference between ClusterIP, NodePort and LoadBalancer?

* Explain Kubernetes Service architecture.

* What is Ingress and how does it work?

* What is CrashLoopBackOff and how do you troubleshoot it?

* What is OOMKilled and how do you resolve it?

* Explain readiness, liveness and startup probes.

* What is the difference between ConfigMap and Secret?

* What is HPA and how does autoscaling work?

* What are requests and limits?

* How does Kubernetes networking work?

* How do you perform a rolling update and rollback?

Must-practise commands:

```bash
kubectl get all -A
kubectl describe pod
kubectl logs
kubectl logs --previous
kubectl exec
kubectl get svc
kubectl get ingress
kubectl get endpoints
kubectl get events
kubectl top pods
kubectl top nodes
kubectl rollout history
kubectl rollout undo
```

### 6\. AWS – 15 questions

Very high priority

* Explain AWS global infrastructure: Regions and Availability Zones.

* Explain VPC architecture.

* What is the difference between public and private subnets?

* Explain Internet Gateway and NAT Gateway.

* What is the difference between Security Groups and NACLs?

* What is the difference between ALB, NLB and CLB?

* Explain IAM users, groups, roles and policies.

* How do you troubleshoot an unreachable EC2 instance?

* What is VPC Peering and Transit Gateway?

* Explain Route 53 routing policies.

* How do you configure CloudWatch monitoring and alerts?

* How do you configure ECR with EKS?

* How do you launch 100 EC2 instances using automation?

* How do you troubleshoot ALB 503 and 504 errors?

* How do you secure AWS infrastructure and optimize costs?

Additional AWS services to prepare:

* EC2, EBS, S3

* VPC, NAT, IGW

* ALB, NLB

* IAM, KMS, Secrets Manager

* EKS, ECR

* CloudWatch, CloudTrail

* Auto Scaling, Route 53

* SQS, SNS

### 7\. Terraform – 12 questions

Very high priority

* Explain Terraform architecture.

* Explain Terraform workflow.

* What is Terraform state?

* How do you configure remote state in S3?

* What is state locking?

* What is the difference between `count` and `for_each`?

* What are Terraform modules?

* How do you create a reusable Terraform module?

* What is a dynamic block?

* How do you detect and resolve Terraform drift?

* What is the difference between `terraform plan`, `apply` and `refresh-only`?

* How do you manage different environments such as dev, stage and prod?

Practical questions:

* Create VPC using Terraform.

* Create public and private subnets.

* Create EC2 instances.

* Create an EKS cluster.

* Configure remote backend.

* Write Terraform GitHub Actions pipeline.

* Handle state locking and failed deployments.

### 8\. GitHub Actions – 10 questions

* Explain GitHub Actions architecture.

* What are workflows, jobs, steps and actions?

* What is the difference between GitHub-hosted and self-hosted runners?

* How do you configure self-hosted runners?

* How do you execute multiple jobs in parallel?

* How do you configure workflow dependencies using `needs`?

* How do you manage secrets and environment variables?

* How do you trigger workflows using push, pull request and schedule events?

* How do you troubleshoot failed workflows?

* How do you manage 50 parallel jobs on two self-hosted runners?

Important YAML topics:

* `on`

* `jobs`

* `runs-on`

* `steps`

* `needs`

* `if`

* `env`

* `secrets`

* `strategy.matrix`

* `concurrency`

### 9\. ArgoCD – 8 questions

* Explain ArgoCD architecture.

* What is GitOps?

* What is the difference between CI and CD?

* How does ArgoCD synchronize Git with Kubernetes?

* What is the difference between manual and automatic sync?

* What is the difference between OutOfSync and SyncFailed?

* How do you troubleshoot ArgoCD application synchronization failures?

* How do you perform rollback using ArgoCD?

### 10\. Ansible – 8 questions

* Explain Ansible architecture.

* What is the difference between Ansible and Terraform?

* What are playbooks, inventories and roles?

* What is an Ansible ad-hoc command?

* What is idempotency in Ansible?

* How do you manage variables and secrets using Ansible Vault?

* How do you configure SSH connectivity to multiple servers?

* How do you troubleshoot failed Ansible playbooks?

### 11\. Prometheus and Grafana – 10 questions

* Explain Prometheus architecture.

* How does Prometheus collect metrics?

* What is a Prometheus exporter?

* What is Node Exporter?

* What is the difference between Prometheus and Grafana?

* What is PromQL?

* What is Alertmanager?

* How do you monitor Kubernetes applications?

* How do you troubleshoot missing data in Grafana?

* How do you configure CPU, memory and application alerts?

### 12\. SonarQube and Security Scanning – 8 questions

* Explain SonarQube architecture.

* What is the difference between static code analysis and dynamic testing?

* What are bugs, vulnerabilities and code smells?

* What is a Quality Gate?

* How do you integrate SonarQube with Jenkins or GitHub Actions?

* What is SAST, DAST and SCA?

* How do you scan Docker images using Trivy?

* How do you manage vulnerabilities discovered in production images?

### Part 2. DevOps Tool Architecture Questions

These questions test whether you understand how tools communicate with each other, not just how to use individual commands.

### 13\. Important tool-to-tool integration architecture – 12 questions

Very important for experienced roles

* How do you integrate GitHub with Jenkins?

* How do you integrate Jenkins with SonarQube?

* How do you integrate Jenkins with Docker?

* How do you push Docker images from Jenkins to AWS ECR?

* How do you deploy an ECR image to EKS?

* How do you integrate GitHub Actions with AWS using OIDC?

* How do you integrate Terraform with GitHub Actions?

* How do you integrate ArgoCD with GitHub repositories?

* How do you integrate Prometheus with Grafana?

* How do you integrate Alertmanager with Slack or email?

* How do you integrate Trivy into a CI/CD pipeline?

* How do you manage secrets across Jenkins, GitHub Actions, AWS and Kubernetes?

### 14\. Complete DevOps tool architecture – 5 important questions

Q1. Explain the complete architecture of a DevOps pipeline using GitHub, Jenkins, Docker, ECR, EKS and ArgoCD.

![End-to-End CI/CD Pipeline with Jenkins, Docker, SonarQube, Trivy, Argo CD, EKS & Monitoring (Prometheus + Grafana) | by Subhash V P | Medium](https://images.openai.com/static-rsc-4/96S4Mqqjj1NDf03XTnjTCg1cQr_9jy1ykQOaozyNoYCAYoT_ZjkBfdiQB0xMAtcX8n8gubPhGMXWV2jUfgu-dBYvWYfootf-CaQsrlxdoFxwkJyLUKRyOt1um4RxOdkeucoY2Sm2RJ4pJT3LDnahlBzDcjpVSYTE5MhMQ5AB_BIdgYyGYy6Ie2QeKggeNkaG?purpose=fullsize)

Prepare the following flow:

* Developer pushes code to GitHub.

* Webhook triggers Jenkins or GitHub Actions.

* Pipeline checks out the source code.

* SonarQube performs code quality analysis.

* Trivy scans dependencies and container images.

* Docker builds the application image.

* Image is pushed to Amazon ECR.

* Kubernetes deployment configuration is updated in Git.

* ArgoCD detects the Git change.

* ArgoCD synchronizes the desired configuration with EKS.

* Prometheus collects metrics.

* Grafana displays monitoring dashboards.

Q2. Explain the architecture of a self-hosted GitHub Actions runner.

Prepare:

* Runner registration.

* Runner service.

* GitHub job assignment.

* Job execution.

* AWS authentication.

* Docker build.

* Runner cleanup.

* Concurrency and resource management.

Q3. Explain Terraform architecture with GitHub Actions and AWS S3 backend.

Prepare:

* Git repository.

* GitHub workflow.

* OIDC authentication.

* Terraform initialization.

* S3 remote state.

* State locking.

* Terraform plan.

* Approval.

* Terraform apply.

Q4. Explain Kubernetes monitoring architecture using Prometheus and Grafana.

Prepare:

* Kubernetes API Server.

* Kube-state-metrics.

* Node Exporter.

* Application metrics endpoint.

* Prometheus scraping.

* PromQL.

* Grafana dashboards.

* Alertmanager notifications.

Q5. Explain centralized logging architecture.

Prepare:

* Application logs.

* Container stdout/stderr.

* Fluent Bit or another log collector.

* Log aggregation platform.

* Log storage and indexing.

* Dashboard and alerting.

* Log retention.

### Part 3. DevOps Architecture and Design Questions

These are important because experienced candidates are often asked to design a complete working solution.

### 15\. CI/CD architecture – 10 questions

* Design a complete CI/CD pipeline for a Java Spring Boot application.

* Design a CI/CD pipeline for a Node.js application deployed on EKS.

* How do you design separate pipelines for development, staging and production?

* How do you implement automated rollback?

* How do you implement zero-downtime deployment?

* How do you implement blue-green deployment?

* How do you implement canary deployment?

* How do you manage environment-specific secrets?

* How do you prevent unauthorized production deployments?

* How do you design a pipeline with code quality, security scanning, testing and deployment stages?

### 16\. AWS infrastructure architecture – 10 questions

![Recommandations AWS](https://images.openai.com/static-rsc-4/iAaR-Vbtlr_F83BVEdCxyQr2CEk71iNTV9S0e0NfRTZE6Y7nqFh76HFHdaBIKXZ7KskJuPTK5MOgx-R7C1GINZ8wyfKSobogUEpX5QHChZevAFsPjaWXbiV3bRjFnqw_V0WSLbomRuaVqRwiJV3_y8yjJDBK45brApC5D071Q_lcGnWNChCD6CEZk_Eh_J-f?purpose=fullsize)

* Design a highly available AWS architecture across two Availability Zones.

* How do you design a three-tier architecture using AWS?

* How do you design a secure VPC with public and private subnets?

* How do you design an architecture for hosting a production application on AWS?

* How do you implement disaster recovery in AWS?

* How do you design an architecture that supports automatic scaling?

* How do you secure an application hosted on EC2 and EKS?

* How do you connect on-premises infrastructure with AWS?

* How do you design cross-account AWS access?

* How do you optimize AWS infrastructure costs without affecting availability?

### 17\. Kubernetes and EKS architecture – 10 questions

![Guidance for Monitoring Amazon EKS Workloads Using Amazon Managed Services for Prometheus & Grafana](https://images.openai.com/static-rsc-4/j9AZsl2pi2Zz4eUoEOa3f2om6Ez1qENfj3tVNCghZ2UUWnuCTuVNfRfmP6TpCjxXnqX2guPWtAXup4mtdRNnyzlRGgUXW6Hbay4WZAzpZZlgHJRAmnyCOqSpbtnaYLX3y8iPrO5VjfUZXZQaIidj3dFCFQNrE7s6ePWekTUWxg2Zem9drFvt72MFqUeg2u2l?purpose=fullsize)

* Design a production-ready EKS cluster architecture.

* How do you configure EKS worker nodes across multiple Availability Zones?

* How do you expose EKS applications to the internet?

* Explain AWS Load Balancer Controller architecture.

* How do you implement autoscaling using HPA and Cluster Autoscaler or Karpenter?

* How do you configure private EKS clusters?

* How do you manage secrets in Kubernetes?

* How do you implement network policies and pod security?

* How do you deploy applications without downtime?

* How do you design Kubernetes monitoring and logging architecture?

### 18\. System design – 10 questions

Important for senior DevOps/SRE interviews

* Design a scalable CI/CD platform that supports 100 developers.

* Design a deployment platform supporting multiple microservices.

* Design a highly available application infrastructure with 99.9% availability.

* Design a centralized monitoring system for 100 Kubernetes clusters.

* Design a centralized logging system for multiple AWS accounts.

* Design a secure secrets management solution for multiple applications.

* Design an automated infrastructure provisioning platform using Terraform.

* Design a disaster recovery solution for a production application.

* Design a self-service deployment platform for developers.

* Design a cost-optimized Kubernetes infrastructure that supports variable traffic.

### Part 4. Real-Time Troubleshooting Questions

This is one of the most important sections for experienced DevOps Engineers.

### 19\. Linux troubleshooting – 8 scenarios

* CPU utilization suddenly reaches 100%. How do you identify the process responsible?

* Disk utilization reaches 100%, but `du -sh` does not show enough files to explain it. What will you check?

* Memory utilization is high, but no individual process appears to consume much memory. How will you investigate?

* SSH connection to an EC2 Linux instance is failing. How will you troubleshoot?

* A Linux service keeps restarting. How will you identify the root cause?

* An application is running but port 8080 is not accessible. How will you troubleshoot?

* A cron job is not executing even though the script works manually. What will you check?

* Linux server load average is high, but CPU utilization is low. What could be the reason?

### 20\. AWS troubleshooting – 10 scenarios

* EC2 instance is running, but you cannot connect using SSH. What will you check?

* EC2 instance is reachable, but the application is not accessible through the ALB. How will you troubleshoot?

* ALB is returning 503 errors. How will you identify the root cause?

* ALB is returning 504 errors. How will you troubleshoot?

* An EC2 instance in a private subnet cannot access the internet. What will you check?

* Two VPCs cannot communicate even after configuring VPC Peering. How will you troubleshoot?

* An application cannot access an S3 bucket. What will you check?

* CloudWatch is not receiving EC2 metrics. How will you investigate?

* An application suddenly starts receiving DNS resolution failures. How will you troubleshoot?

* AWS costs suddenly increase by 40%. How will you identify the resources responsible?

### 21\. Docker troubleshooting – 8 scenarios

* Docker container exits immediately after starting. How will you troubleshoot?

* Docker image builds successfully but the container cannot start.

* Docker container is running, but the application is not accessible.

* Docker image size is unexpectedly large. How will you optimize it?

* Docker container keeps restarting. How will you identify the reason?

* Docker container cannot communicate with another container.

* Docker build fails because of insufficient disk space.

* Docker image works on your local machine but fails in production.

### 22\. Kubernetes troubleshooting – 12 scenarios

Very high priority

* Pod is stuck in Pending state. How will you troubleshoot?

* Pod is stuck in CrashLoopBackOff. What steps will you follow?

* Pod is getting OOMKilled repeatedly. How will you resolve it?

* Pod is running, but readiness probe is failing.

* Service is created, but the application is not accessible.

* Ingress is created, but the ALB is not getting provisioned.

* Application is returning intermittent 503 errors even though pods are healthy.

* Application is returning 504 Gateway Timeout errors.

* Kubernetes node becomes NotReady. How will you troubleshoot?

* HPA is not scaling pods even when CPU utilization is high.

* Pods are unable to communicate with each other.

* Deployment is stuck during a rolling update.

### 23\. Terraform troubleshooting – 8 scenarios

* Terraform apply fails halfway through resource creation. What will you do?

* Terraform state file is corrupted or missing. How will you recover it?

* Terraform state is locked. How will you resolve it safely?

* Terraform plan shows unexpected resource destruction.

* Someone manually changes AWS resources. How do you detect drift?

* Terraform is unable to create an AWS resource because of AccessDenied.

* Terraform pipeline works locally but fails in GitHub Actions.

* Two developers execute Terraform apply simultaneously. How do you prevent conflicts?

### 24\. CI/CD troubleshooting – 10 scenarios

* Jenkins pipeline suddenly starts failing after a successful build.

* Jenkins agent is offline. How do you troubleshoot?

* GitHub Actions runner is not picking up jobs.

* GitHub Actions jobs are waiting in a queue for a long time.

* Docker build fails inside the CI/CD pipeline.

* SonarQube Quality Gate fails even though the application builds successfully.

* Trivy identifies critical vulnerabilities in the Docker image. What will you do?

* Pipeline succeeds, but the application is not deployed in Kubernetes.

* Pipeline deploys an older Docker image instead of the latest image.

* Fifty parallel jobs overload two self-hosted runners. How do you resolve this without increasing the infrastructure budget?

### 25\. Monitoring and SRE troubleshooting – 8 scenarios

* Grafana dashboard shows No Data. How do you troubleshoot?

* Prometheus targets are showing DOWN. What will you check?

* Alertmanager is not sending notifications.

* Application latency suddenly increases.

* CPU utilization is normal, but application response time is very high.

* Monitoring alerts are generating too many false positives. How will you optimize them?

* Application availability drops below the SLO target.

* A production incident occurs at midnight. Explain your incident response and RCA process.

### Part 5. Most Important End-to-End Architecture Diagrams to Practise

Interviewers may ask you to draw an architecture on a whiteboard and explain every component.

These are the 8 diagrams I recommend preparing.

![Real-Time DevOps Project | Deploy to Kubernetes Using Jenkins | End-to-End DevOps Project | CICD](https://images.openai.com/static-rsc-4/jvH0E1kmQG4-IfqUpGYq8GkpjJjQ7xknK5yKbHT_WfGkr0dFKrq-gphkplRYTzE7tUewSw8kB3hEVaKW56VA0c8mjNRuVacJvuLZOndK-So3zufw9SBFdNS_W7hmeJAjQ-DIzQbEA8gZVCIq6JfafljKcr5cIEOe2AO0hzffmlaNBbmUskqepMIYSWFJ7-Y7?purpose=fullsize)

1\. Complete DevOps CI/CD architecture

GitHub → Jenkins → SonarQube → Docker → ECR → EKS → ArgoCD.

![🚀 How to Deploy a Scalable Web App on AWS Using EC2, ALB, and RDS (3-Tier Architecture) | by KAWIN RAJ S | Medium](https://images.openai.com/static-rsc-4/UsWb5VioGIvoAzWcwysWBWqNW_rRsVtfaVRBzhc_KEs1dXkRbK-5rKYj5ShHR48cWg68xSdkEW1dJJEZuViX_geoDEWklnI7N3knqXG2JqiYKYKFzszpnHOG-SigN0Tk8UjOFUFjkeXHsaLHcNJ0QqHcfyCPfZebVhloNG-ASlDStbeLe3ZhNNUs7ONM1gxe?purpose=fullsize)

2\. AWS three-tier architecture

Route 53 → ALB → Application → Database across multiple AZs.

![SESエンジニアのためのAWS EKS・Kubernetes入門｜コンテナオーケストレーション完全ガイド | SES BASE](https://images.openai.com/static-rsc-4/lkAPUWAcNKQa5Et3INF2Agv9DPZHiK1CxJgKmcvXsygoqmQHWq-ClXuWo6ve0bWtmvFzpv6HiM283BUROtkFUAAU7z_1fs6yFmcFodoK1ORpypL0mBJAhUAcFDPNtn36L9c3X7hjdPR3BgI0i37nKyetJNQBQH4vaY8hkqtFd7sK_8Zj-R3uEJB0CXIJgdnP?purpose=fullsize)

3\. Production EKS architecture

EKS control plane, worker nodes, pods, Services, Ingress and autoscaling.

![Terraform Remote States in S3 with GitHub Actions | Jobsity Blog](https://images.openai.com/static-rsc-4/Fq-dNsDf_wnZQF_v-2pc1kX5Uk_l2jsRsSZRe54uG-dMMkSMtStHleEcwixsfPcUqwukk8SE6ft5MITpy7Ss7RR7Lw9iSVLtDCQTvSuzTlgwJ68NucW-e55oXc7v8xpfdLJOVfEsVVOG6uLPmdmCMKTDGaGvIUMC9Gui5jxru3fiUio89fzG1yE_6tvp0cHv?purpose=fullsize)

4\. Terraform automation architecture

GitHub → GitHub Actions → Terraform → AWS → S3 state.

![Monitoring Stack in Kubernetes, with Prometheus](https://images.openai.com/static-rsc-4/KdR_fKUJ-Hmitjlxxah6ToKUvfl9bKhxRIlvVRNxT9Ew1pHmpHKSkPQIxKK9lLEIVljJajFr4vKWnYKYIWhlLPKWkWy0PLdYuO_P2_TpN7ANt2KJYXmMSW0yxhuWpeIEA-cuO6u71xUX_hYX5d9sf03lTn8BZ9ytncRh7FrmjTf1tOzSAlNaUz5s1TEidxJm?purpose=fullsize)

5\. Monitoring architecture

Prometheus → Grafana → Alertmanager → Notifications.

![How to Setup EFK Stack on Kubernetes: Step by Step Guides](https://images.openai.com/static-rsc-4/VctbUFTDNLB8y33g_OtGrl3Nsc76cSzCk4gQiVvTxBQvg3zaRPO6AWLqIzr9jU8yOuPYqr4WKwflvW7LXdqiDtPpOXOXTxCUqmQghXy3MNx19zWEgRH-OQna1RvEwgrxwJCaS-s6tKf_uLQ8dyegqOugX05Ru_5ymJKshJTCljk_daMMWgk5wIbginb7O859?purpose=fullsize)

6\. Centralized logging architecture

Application → Fluent Bit → Log storage and indexing → Dashboard.

![A Guide to Blue-Green Deployments with Kubernetes | Cloud Native Daily](https://images.openai.com/static-rsc-4/IukHfcI0r8C0OrxI4wDL5e5_N2PNhhxIRcC5OmSXrQvnG9-2jZKAGY8hUbmyEflH_unxXTHsAUsmJjl40yF1QlMxx8cOCwpNU4XjSXjtjm9ka5-xCbP_QihkqgMYSXv6feBDM2umsb7-NcuvUZ-C6koMS78JPa6cJrM9WHJzSPvQJzi21G7fs3KmdszV0tse?purpose=fullsize)

7\. Blue-green deployment architecture

Load Balancer → Blue environment / Green environment → Traffic switching.

![AWS のディザスタリカバリ (DR) アーキテクチャ、パート III: パイロットライトとウォームスタンバイ | Amazon Web Services ブログ](https://images.openai.com/static-rsc-4/OyTkTKGVC183ZxQfJjK4CYett-tG8sxrZSrwK8zL1xVFlaNyxAqQMWAp2NdklvoMrhNGROhRYLs12zwLxfTgKS616xBf-cUlkXiffXvTp3XZIXPW05wnE45twemLHi-5nRUczOXt0IInrVEw0sgsW06qaD2qrwQZ9PDdYXuxs7oeYXCohYhR8aTpQLN2r4OQ?purpose=fullsize)

8\. Disaster recovery architecture

Primary AWS Region → Replication → Secondary Region → Failover.

### Part 6. What should you prepare first?

For your experience level and AWS DevOps/SRE target roles, this is my recommended order:

| Priority | Area                     | Focus                             |
| -------- | ------------------------ | --------------------------------- |
| 1        | Kubernetes + EKS         | Architecture and troubleshooting  |
| 2        | AWS                      | Networking, ALB, IAM, EC2         |
| 3        | Terraform                | Modules, state, automation        |
| 4        | Jenkins + GitHub Actions | Pipeline architecture             |
| 5        | Docker                   | Images, networking, optimization  |
| 6        | Linux                    | Production troubleshooting        |
| 7        | ArgoCD                   | GitOps and deployment             |
| 8        | Prometheus + Grafana     | Monitoring and alerting           |
| 9        | Git                      | Branching and conflict resolution |
| 10       | SonarQube + Trivy        | DevSecOps                         |
| 11       | Ansible                  | Configuration management          |

### Part 7. Your interview preparation mode

I recommend preparing each question in four levels:

* Level 1 – Basic: What is the tool and why do we use it?

* Level 2 – Architecture: How does it work internally?

* Level 3 – Practical: How have you implemented it?

* Level 4 – Troubleshooting: What happens when it fails?

This is more useful than memorising definitions.

### Choose how you want to prepare next

1\. Answer format

Detailed step-by-step answers with commands

Short answers that I can speak in interviews

Both detailed explanations and interview answers

2\. Which topics?

All DevOps tools and architecture

AWS + Kubernetes + EKS

Jenkins + GitHub Actions + Docker + ArgoCD

Terraform + Ansible

Linux + Monitoring + SRE + Troubleshooting

DevOps architecture + System Design

3\. Preparation style

Question and answer bank

Live mock interview – one question at a time

Day-wise preparation roadmap

Start my preparation

My recommendation: Master AWS, Kubernetes, Terraform, CI/CD architecture and real production troubleshooting first. These will give you a strong foundation for 4–6 years experienced DevOps Engineer and SRE interviews.
