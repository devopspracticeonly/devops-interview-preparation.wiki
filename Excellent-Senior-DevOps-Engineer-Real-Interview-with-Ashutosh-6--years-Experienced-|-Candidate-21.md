Absolutely. I’ve consolidated the interview into a **clean, structured DevOps/AWS/Kubernetes interview Q&A**, removing filler words, repetitions, and unclear speech while keeping the technical intent of the original interview.

I’ve also included a **separate copyable box containing ONLY the questions**, as requested.

# 1. Clean Interview Questions & Answers

## 1. Current Project, Roles & Responsibilities

### Q1. Can you explain your day-to-day activities and the roles and responsibilities you are currently handling in your project?

**Answer:**

In my recent project, I was working with **Expedia as a client**. My day-to-day responsibilities primarily involved:

* Resolving **Jira tickets** raised by customers who faced issues with their deployments on **Amazon EKS**.
* Troubleshooting Kubernetes-related deployment and application issues.
* Participating in regular **Agile sprints**.
* Working on Kubernetes security and governance using **Kyverno**.
* One of my recent sprint tasks involved creating a **cluster-wide policy using Kyverno and validating webhooks** to prevent deployments that use the `latest` image tag.
* Working with technologies such as:

  * AWS EKS
  * Kubernetes
  * Docker
  * Terraform
  * Ansible
  * EFK stack
  * Helm
  * Prometheus
  * Grafana

---

# 2. Kubernetes / EKS

### Q2. Suppose an application deployed on EKS is failing. How would you troubleshoot the issue?

**Answer:**

I would follow a systematic troubleshooting approach:

1. First, check the pod status:

```bash
kubectl get pods -n <namespace>
```

2. Describe the pod to identify events, scheduling problems, probe failures, image issues, etc.:

```bash
kubectl describe pod <pod-name> -n <namespace>
```

3. Check the application logs:

```bash
kubectl logs <pod-name> -n <namespace>
```

If there are multiple containers:

```bash
kubectl logs <pod-name> -c <container-name> -n <namespace>
```

4. If the container has restarted, check previous-container logs:

```bash
kubectl logs <pod-name> -c <container-name> --previous -n <namespace>
```

5. Check events:

```bash
kubectl get events -n <namespace> --sort-by=.lastTimestamp
```

6. Depending on the error, I would investigate:

   * ImagePullBackOff
   * CrashLoopBackOff
   * OOMKilled
   * Readiness/liveness probe failures
   * Resource constraints
   * Configuration or Secret issues
   * Service/endpoints problems
   * Node-level issues

---

### Q3. Suppose the application is running, but users are experiencing high latency. How would you troubleshoot it?

**Answer:**

I would troubleshoot it from both the **application and infrastructure perspective**.

First, I would check:

* Pod CPU and memory utilization.
* Pod restart counts.
* Node resource utilization.
* Application logs.
* Kubernetes events.
* Service and ingress/load-balancer metrics.
* Database latency.
* Network-related metrics.

For example:

```bash
kubectl get pods -n <namespace>
kubectl top pods -n <namespace>
kubectl top nodes
```

If I notice frequent container restarts, I would investigate the reason using:

```bash
kubectl describe pod <pod-name>
kubectl logs <pod-name> --previous
```

In one similar situation, an init container was repeatedly restarting because appropriate resource limits had not been configured. After configuring suitable CPU and memory resources, the restart count significantly reduced and the latency issue was resolved.

For production troubleshooting, I would also correlate the incident timestamp with monitoring/APM tools such as **Datadog** to identify what happened at that exact time.

---

### Q4. What is the difference between resource requests and resource limits in Kubernetes?

**Answer:**

**Requests** define the amount of CPU or memory that Kubernetes guarantees for a container and uses when scheduling the pod.

**Limits** define the maximum amount of CPU or memory that the container is allowed to consume.

For example:

```yaml
resources:
  requests:
    cpu: "500m"
    memory: "512Mi"
  limits:
    cpu: "1"
    memory: "1Gi"
```

Here:

* Kubernetes reserves `500m` CPU and `512Mi` memory for scheduling purposes.
* The container can use up to `1` CPU and `1Gi` memory.

If a container exceeds its memory limit, it can be terminated with an **OOMKilled** status.

---

### Q5. What types of probes are available in Kubernetes, and which ones have you used?

**Answer:**

The main Kubernetes health probes are:

1. **Liveness Probe** – determines whether the container is still healthy. If it repeatedly fails, Kubernetes can restart the container.

2. **Readiness Probe** – determines whether the application is ready to receive traffic. If it fails, Kubernetes removes the pod from the Service's ready endpoints.

3. **Startup Probe** – useful for applications that require a long time to start. It prevents liveness/readiness checks from prematurely restarting or marking the application unhealthy during startup.

I have primarily worked with **liveness and readiness probes**.

---

### Q6. In which scenarios can a readiness probe fail?

**Answer:**

A readiness probe can fail when the pod is running but the application inside the pod is not ready to serve traffic.

For example:

* Application is still initializing.
* Database connection is unavailable.
* Required dependency is unavailable.
* Application health endpoint returns an error.
* Application is overloaded.
* A required configuration is missing.

The pod may show:

```text
1/1 Running
```

or potentially `0/1 Running`, depending on the state, but the important point is that **Running does not necessarily mean Ready**.

I can verify the readiness state using:

```bash
kubectl get pods
kubectl describe pod <pod-name>
kubectl get endpoints <service-name>
```

---

### Q7. Can you give a real-world use case for a readiness probe?

**Answer:**

Consider an e-commerce application where the application container starts successfully but requires some time to establish database connections, load configuration, or initialize caches.

The pod may technically be running, but it should not receive customer traffic until initialization is complete.

A readiness probe can check an endpoint such as:

```text
/health/ready
```

Only after this endpoint returns a successful response will Kubernetes consider the pod ready and send traffic to it.

---

### Q8. Why do we need a readiness probe when we already have a liveness probe?

**Answer:**

They solve two different problems.

**Liveness** answers:

> "Is my application still alive, or should Kubernetes restart it?"

**Readiness** answers:

> "Is my application ready to receive traffic?"

For example, an application may be alive but temporarily unable to connect to its database. In that situation:

* Liveness can remain successful, so Kubernetes does not unnecessarily restart the application.
* Readiness fails, so Kubernetes stops sending new traffic to that pod.

This separation prevents unnecessary restarts and helps maintain application availability.

---

# 3. Highly Available & Scalable Architecture

### Q9. Suppose you have an e-commerce application and need to make it highly available and scalable. What architecture and steps would you implement?

**Answer:**

I would design the architecture across multiple Availability Zones.

### Network Layer

I would create:

* A custom VPC.
* Multiple public and private subnets.
* At least two or three Availability Zones.
* Internet Gateway for public subnets.
* NAT Gateways for private subnet outbound connectivity.
* Appropriate route tables.
* Security Groups and Network ACLs.

For high availability, I would preferably deploy NAT Gateway infrastructure across the required Availability Zones rather than relying on a single NAT Gateway.

### EKS

I would deploy EKS worker nodes in **private subnets** across multiple Availability Zones.

I would use:

* Multiple node groups if required.
* Horizontal Pod Autoscaler.
* Cluster/node autoscaling where appropriate.
* Pod anti-affinity/topology spread constraints for critical workloads.
* Multiple replicas.
* Readiness and liveness probes.
* PodDisruptionBudgets.

### Traffic

The architecture could be:

```text
User
  |
Route 53
  |
CloudFront (if applicable)
  |
Application Load Balancer
  |
Ingress / Kubernetes routing
  |
Kubernetes Service
  |
Pods
```

### Database

For an RDS-based application, I would use:

* Multi-AZ deployment for high availability.
* Read replicas where read scaling is required.
* Automated backups.
* Appropriate monitoring.

### Security

For secrets, I would use **AWS Secrets Manager** rather than storing credentials directly in Git repositories.

For Kubernetes policy enforcement, I could use **Kyverno** to enforce standards such as:

* Mandatory security context.
* Mandatory resource requests/limits.
* Approved image registries.
* Preventing the use of the `latest` image tag.

---

# 4. AWS Secrets Manager / Secret Rotation

### Q10. How would you secure production database credentials stored in AWS Secrets Manager?

**Answer:**

I would use **AWS Secrets Manager** and avoid storing credentials directly in source-control repositories or Kubernetes manifests.

I would also implement:

* IAM-based access control.
* Least-privilege permissions.
* Encryption using KMS.
* Separate secrets for different environments.
* Secret rotation.
* Auditing through CloudTrail.
* Restricted access for developers and applications.

For Kubernetes, I can use **External Secrets Operator (ESO)** to synchronize secrets from AWS Secrets Manager into Kubernetes.

---

### Q11. How would you implement automatic rotation of database passwords stored in AWS Secrets Manager?

**Answer:**

I have not personally implemented automated secret rotation in my previous project, but I understand the approach.

AWS Secrets Manager supports automatic rotation using **AWS Lambda**.

A typical flow is:

```text
Application
    |
External Secrets Operator
    |
AWS Secrets Manager
    |
Rotation Lambda
    |
Database
```

The rotation process generally involves:

1. Creating a new credential.
2. Updating the database with the new credential.
3. Validating the new credential.
4. Promoting the new credential to the active version.
5. Updating the secret in Secrets Manager.

The application should retrieve the secret dynamically rather than hard-coding credentials.

If Kubernetes consumes the secret through a mounted volume managed by ESO, updated secret values can be propagated without embedding the credentials into the deployment manifest. Application behavior still needs to be considered because some applications only read credentials at startup.

---

### Q12. Have you used AWS Lambda for secret rotation?

**Answer:**

No, I have not personally implemented Lambda-based secret rotation. I have worked with AWS Secrets Manager and External Secrets Operator for consuming secrets in Kubernetes.

---

# 5. CI/CD

### Q13. What is the difference between Continuous Delivery and Continuous Deployment?

**Answer:**

**Continuous Delivery** means that code changes are automatically built, tested, and prepared for release. The production deployment may still require a manual approval.

**Continuous Deployment** goes one step further: once the changes pass all required validations, they are automatically deployed to production without manual approval.

In short:

```text
Continuous Delivery:
Build → Test → Package → Ready for Deployment → Manual Approval

Continuous Deployment:
Build → Test → Package → Automatic Deployment
```

---

# 6. Terraform

### Q14. What kind of work have you done with Terraform?

**Answer:**

I have used Terraform to provision AWS infrastructure such as:

* VPCs
* Subnets
* EC2 instances
* Security Groups
* Other AWS resources

I have also created reusable Terraform modules for different environments such as:

* Development
* Staging
* Production

I have integrated Terraform execution with Jenkins pipelines so that infrastructure changes can be planned and applied through CI/CD.

---

### Q15. Suppose you have a VPC module and an RDS module. The RDS module requires the VPC ID and subnet IDs. How would you make sure the VPC is created before RDS?

**Answer:**

I would expose the required VPC and subnet IDs as **outputs** from the VPC module.

For example:

```hcl
output "vpc_id" {
  value = aws_vpc.main.id
}
```

Then pass those outputs into the RDS module:

```hcl
module "rds" {
  source = "./modules/rds"

  vpc_id     = module.vpc.vpc_id
  subnet_ids = module.vpc.private_subnet_ids
}
```

Terraform automatically builds a dependency graph based on these references.

Therefore, the RDS module will depend on the VPC module, and Terraform will create the required networking resources before creating RDS resources that depend on them.

---

### Q16. What is a dynamic block in Terraform? Give an example.

**Answer:**

A Terraform `dynamic` block is useful when I need to generate repeated nested blocks dynamically from a variable or collection.

For example, instead of manually defining multiple security-group ingress rules, I can use a dynamic block:

```hcl
dynamic "ingress" {
  for_each = var.ingress_rules

  content {
    from_port   = ingress.value.from_port
    to_port     = ingress.value.to_port
    protocol    = ingress.value.protocol
    cidr_blocks = ingress.value.cidr_blocks
  }
}
```

This is useful when the number of ingress rules is variable.

---

# 7. Internal Tool / Go

### Q17. You mentioned developing an internal tool using Go. What kind of tool did you develop?

**Answer:**

I worked on an internal tool where data was being consumed through APIs.

There was a change in the backend/internal tool, which resulted in changes to the key-value structure of the data compared with the previous system.

I worked on APIs to fetch and transform the required data so that it could be consumed correctly by the new tool.

---

# 8. Jenkins / CI/CD Troubleshooting

### Q18. Have you worked with Jenkins and GitHub Actions?

**Answer:**

My primary hands-on experience has been with **Jenkins** and AWS CI/CD services such as **CodeBuild**.

I have some awareness of GitHub Actions, but my stronger practical experience is with Jenkins and AWS-based CI/CD tooling.

---

### Q19. Suppose a Jenkins pipeline fails with "No space left on device." How would you troubleshoot it?

**Answer:**

First, I would identify whether the issue is disk-space exhaustion or inode exhaustion.

I would check:

```bash
df -h
df -i
```

Then identify which directories are consuming the most space:

```bash
du -sh /*
du -sh /var/*
```

I would also inspect the Jenkins workspace, build artifacts, Docker images/containers, logs, caches, and temporary files.

If Jenkins is running on an EC2 instance, I would check the instance and attached EBS volume.

I would also check running processes and resource utilization where relevant.

---

### Q20. What cleanup activities would you perform to resolve a "No space left on device" issue?

**Answer:**

Depending on what is consuming the space, I would clean up:

* Old Jenkins workspaces.
* Old build artifacts.
* Temporary files.
* Old Docker images and containers.
* Unnecessary logs.
* Package caches.
* Unused files in `/tmp`.

For Docker-based Jenkins agents, I would also inspect:

```bash
docker system df
```

and clean unused resources carefully.

I would never blindly delete files from production systems without verifying their ownership and purpose.

---

### Q21. How would you prevent the "No space left on device" issue from happening again?

**Answer:**

I would implement multiple preventive measures:

* Configure Jenkins workspace cleanup.
* Retain only the required number of builds.
* Automatically clean temporary files.
* Configure log rotation.
* Remove unused Docker images and containers.
* Monitor disk utilization through CloudWatch or another monitoring platform.
* Configure alerts before disk utilization reaches a critical level.
* Increase the EBS volume when required.
* Use scalable Jenkins agents rather than relying on a single static machine.

If appropriate, I could also use scheduled cleanup scripts with cron, but Jenkins-native cleanup and build retention should be preferred where possible.

---

### Q22. What is the use of the `post` block in Jenkins?

**Answer:**

The `post` block allows us to execute actions after a pipeline or stage completes.

For example:

```groovy
post {
    always {
        cleanWs()
    }

    success {
        echo 'Build completed successfully'
    }

    failure {
        echo 'Build failed'
    }
}
```

It is commonly used for:

* Workspace cleanup.
* Notifications.
* Publishing reports.
* Sending emails.
* Executing actions after success or failure.

---

# 9. Docker

### Q23. What kind of Dockerfiles have you developed?

**Answer:**

I have developed Dockerfiles for applications such as:

* Node.js applications.
* PHP applications.

---

### Q24. What are some Dockerfile best practices?

**Answer:**

Some important Dockerfile best practices are:

1. Use a minimal trusted base image where appropriate.
2. Prefer multi-stage builds for applications that require compilation.
3. Avoid unnecessary packages.
4. Combine related `RUN` operations when appropriate to reduce layers.
5. Use `.dockerignore`.
6. Run the application as a non-root user where possible.
7. Pin or otherwise control dependency/base-image versions appropriately.
8. Keep secrets out of Dockerfiles and images.
9. Use proper image tagging instead of relying on `latest`.
10. Keep the final image as small as reasonably possible.

For example, a multi-stage build can separate the build environment from the lightweight production image.

---

### Q25. Have you used HashiCorp Vault?

**Answer:**

No, I have not worked hands-on with HashiCorp Vault.

---

# 10. AWS Networking

### Q26. Suppose you have 10–20 VPCs containing applications, databases, and services that need to communicate with each other. How would you design the connectivity?

**Answer:**

For a large number of VPCs, I would use **AWS Transit Gateway (TGW)**.

Instead of creating individual VPC peering connections between every VPC, I would attach the VPCs to the Transit Gateway.

A simplified architecture would be:

```text
VPC 1 ─┐
VPC 2 ─┤
VPC 3 ─┤
VPC 4 ─┼── Transit Gateway
VPC 5 ─┤
VPC 6 ─┘
```

This provides centralized routing and is much more scalable than creating many individual VPC peering connections.

I would also configure appropriate TGW route tables and security controls.

---

### Q27. How would you establish connectivity between an on-premises environment and AWS?

**Answer:**

For site-to-site connectivity, I could use an **AWS Site-to-Site VPN**.

For higher bandwidth and more predictable connectivity, I would consider **AWS Direct Connect**, potentially combined with VPN for encryption or backup connectivity depending on the requirements.

A typical architecture could be:

```text
On-Premises
     |
Customer Gateway
     |
VPN / Direct Connect
     |
AWS
     |
VPC / Transit Gateway
```

---

# 11. Zero-Downtime Deployment

### Q28. How would you design a zero-downtime deployment strategy?

**Answer:**

I would select the deployment strategy based on the application requirements.

For a standard Kubernetes Deployment, I could use a **rolling update**:

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 0
    maxSurge: 1
```

This allows a new pod to become available before old capacity is removed.

I would also ensure:

* Multiple replicas.
* Readiness probes.
* Appropriate PodDisruptionBudget.
* Proper resource requests.
* Application backward compatibility.
* Graceful termination.

For safer releases, I could use **Canary deployment**.

For example:

```text
90% → Old Version
10% → New Version
```

I would monitor error rates, latency, and application health. If the new version is healthy, I would gradually increase its traffic. If problems occur, I can route traffic back to the stable version.

---

# 12. Shell Scripting

### Q29. What kind of shell scripting have you done?

**Answer:**

I have primarily used shell scripting for operational tasks such as:

* Checking CPU utilization.
* Checking whether a process is running.
* Restarting services when required.
* Sending notifications/emails.
* Automating operational tasks.

For example, I have worked with services such as **Nginx and Apache** running on EC2 instances.

---

# 13. Kubernetes 503 Troubleshooting

### Q30. Suppose you start getting HTTP 503 errors after a deployment. How would you troubleshoot the issue?

**Answer:**

A 503 generally indicates that the upstream service is unavailable or unable to serve the request. In Kubernetes, I would troubleshoot layer by layer.

### Step 1 — Check Pods

```bash
kubectl get pods -n <namespace>
```

Check whether pods are:

* Running.
* Ready.
* Restarting.
* Failing readiness probes.

### Step 2 — Check Services

```bash
kubectl get svc -n <namespace>
```

### Step 3 — Check Endpoints

```bash
kubectl get endpoints <service-name> -n <namespace>
```

If there are no ready endpoints, the Service cannot route traffic to healthy pods.

### Step 4 — Check Readiness Probe

```bash
kubectl describe pod <pod-name>
```

### Step 5 — Test the Service Internally

I can use port forwarding or an ephemeral/debug pod to verify whether the service is actually responding.

### Step 6 — Check Ingress / ALB

If the Kubernetes Service works internally, I would check:

* Ingress configuration.
* Ingress-controller logs.
* ALB target health.
* Listener rules.
* Target groups.
* Security Groups.
* Network connectivity.

This helps identify exactly where the request is failing.

---

# 14. Cost Optimization

### Q31. Have you performed any AWS cost optimization activities?

**Answer:**

Yes, I have been involved in identifying potential cost-optimization opportunities, although not as a dedicated FinOps engineer.

For example, in EKS I would analyze:

* Number and size of EC2 worker nodes.
* CPU and memory utilization.
* Traffic patterns.
* Underutilized resources.
* Scaling requirements.
* Whether workloads can scale down during low-traffic periods.

Based on utilization, we can evaluate whether the node count or instance types can be optimized.

Other areas I would investigate include:

* EBS volumes.
* NAT Gateway usage.
* Load balancers.
* Unused Elastic IPs.
* S3 storage classes.
* RDS sizing.

Any optimization should be validated against availability and performance requirements.

---

# 15. Production / P1 Incidents

### Q32. Have you handled any P1 incidents? What did you learn from them?

**Answer:**

I have handled production-related incidents, although I would not characterize all of them as major P1 incidents.

One issue involved an **OOM-related problem** where a pod was being terminated because of insufficient memory resources. After analyzing the workload and adjusting the resource configuration, the issue was resolved.

I also worked on a **503-related production issue** where monitoring through Site24x7 generated alerts when the application endpoint stopped returning the expected response.

The main learning from these incidents was the importance of:

* Monitoring.
* Proper resource configuration.
* Readiness checks.
* Log analysis.
* Understanding dependencies.
* Having alerts and observability in place.
* Troubleshooting systematically instead of making random changes.

---

# 16. Request Flow: Browser to Kubernetes Pod

### Q33. Can you explain how a request flows from a browser to the pod where the application is running?

**Answer:**

A typical flow for an internet-facing application could be:

```text
Browser
   |
   ↓
Route 53
   |
   ↓
CloudFront (optional)
   |
   ↓
Application Load Balancer
   |
   ↓
Ingress / AWS Load Balancer Controller
   |
   ↓
Kubernetes Service
   |
   ↓
Pod
   |
   ↓
Application Container
```

For example, if the user requests:

```text
https://abc.com/images
```

Route 53 resolves the domain to the appropriate endpoint.

The request reaches the ALB.

The ALB uses its listener rules and Kubernetes ingress configuration to route the request to the appropriate Kubernetes Service.

The Service selects ready pod endpoints.

The request is then delivered to one of the application pods.

---

### Q34. What type of DNS record would you use to map the domain to the load balancer?

**Answer:**

For an AWS ALB, I would generally use a **Route 53 Alias record** pointing to the ALB.

For example:

```text
abc.com
   ↓
Route 53 Alias
   ↓
ALB
```

An Alias record is preferred for AWS resources such as ALB because it integrates directly with AWS resource endpoints.

---

### Q35. How is the load balancer created in EKS? Do you create it manually?

**Answer:**

With the **AWS Load Balancer Controller**, the load balancer can be provisioned automatically based on Kubernetes resources.

For example, an Ingress configured with the appropriate ingress class can cause the controller to provision an ALB.

The controller watches Kubernetes resources and creates/configures AWS resources such as:

* ALB.
* Listeners.
* Target groups.
* Listener rules.

The exact target type and networking configuration depend on the controller and ingress configuration.

---

# 17. Target Group Troubleshooting

### Q36. What can cause an ALB target group to become unhealthy?

**Answer:**

Common causes include:

* Incorrect health-check path.
* Incorrect health-check port.
* Application not listening on the expected port.
* Application returning an unsuccessful health-check response.
* Readiness/application configuration issues.
* Security Group blocking traffic.
* Network ACL issues.
* Incorrect target registration.
* Incorrect target type.
* Pod or node not being reachable.
* Incorrect listener/target-group configuration.

I would check the ALB target health reason first and then trace the connectivity toward the application.

---

# 18. EKS Cluster Upgrade

### Q37. How would you upgrade an EKS cluster while maintaining high availability?

**Answer:**

I would first prepare and validate the upgrade.

### Pre-upgrade checks

I would verify:

* Current Kubernetes version.
* Supported upgrade path.
* Application compatibility.
* API deprecations.
* EKS add-on compatibility.
* PodDisruptionBudgets.
* Replica counts.
* Cluster health.

I would ensure critical workloads have multiple replicas and appropriate disruption budgets.

### Upgrade process

I would upgrade:

1. EKS control plane.
2. EKS add-ons such as VPC CNI, CoreDNS, and kube-proxy.
3. Worker node groups.

For worker nodes, I prefer a controlled **blue/green node-group approach** when appropriate:

```text
Old Node Group
       |
       | Drain gradually
       ↓
New Node Group
```

I would create the new node group, validate it, and then:

```bash
kubectl cordon <old-node>
kubectl drain <old-node> ...
```

The PDB helps control how many replicas can be disrupted at a time.

After validating that workloads are healthy on the new nodes, I would remove the old node group.

If Terraform manages the infrastructure, I would make the version changes through Terraform and follow the organization's approval/change-management process.

---

# 19. Logging & Monitoring

### Q38. What technologies have you used to send container logs to a Grafana dashboard?

**Answer:**

I have worked with two observability approaches.

### Metrics

I have used:

```text
Prometheus → Grafana
```

Prometheus collects metrics and Grafana is used for visualization and dashboards.

### Logs

I have worked with the EFK stack:

```text
Fluentd → Elasticsearch → Kibana
```

Fluentd can run as a DaemonSet on Kubernetes nodes, collect container logs, and forward them to Elasticsearch, where they can be searched and visualized through Kibana.

---

# 20. Keeping Up to Date

### Q39. How do you keep yourself updated with the latest tools and technologies?

**Answer:**

I keep myself updated through a combination of:

* Official cloud documentation.
* Technology blogs.
* YouTube technical channels.
* Hands-on experimentation.
* Community resources.
* Following changes in AWS and Kubernetes ecosystems.

I try to understand new features through practical examples rather than only reading about them.

---

# 21. Additional Interview Questions Identified

The transcript also contains several short or partially repeated questions. Cleaned up, they are:

### Q40. What different types of roles or responsibilities have you handled while deploying applications?

**Answer:**

My responsibilities have included:

* Kubernetes deployment and troubleshooting.
* EKS support.
* CI/CD.
* Terraform infrastructure provisioning.
* Docker image creation.
* Kubernetes security policies.
* Monitoring and logging.
* Customer Jira-ticket resolution.
* Production issue troubleshooting.
* Automation through shell scripting.

---

### Q41. What are the different types of Kubernetes probes?

**Answer:**

The three primary Kubernetes probes are:

* **Liveness probe**
* **Readiness probe**
* **Startup probe**

---

### Q42. What is the purpose of Kyverno in Kubernetes?

**Answer:**

Kyverno is a Kubernetes-native policy engine used to validate, mutate, and generate Kubernetes resources.

For example, it can enforce policies such as:

* Do not use the `latest` image tag.
* Require CPU/memory requests and limits.
* Require security contexts.
* Restrict images to approved registries.
* Enforce organizational deployment standards.

Policies can be enforced using Kubernetes admission controls/webhooks.

---

# 22. Copyable Box — QUESTIONS ONLY

```text
1. Can you explain your day-to-day activities and the roles and responsibilities you are currently handling in your project?

2. Suppose an application deployed on EKS is failing. How would you troubleshoot the issue?

3. Suppose the application is running, but users are experiencing high latency. How would you troubleshoot it?

4. What is the difference between resource requests and resource limits in Kubernetes?

5. What types of probes are available in Kubernetes, and which ones have you used?

6. In which scenarios can a readiness probe fail?

7. Can you give a real-world use case for a readiness probe?

8. Why do we need a readiness probe when we already have a liveness probe?

9. Suppose you have an e-commerce application and need to make it highly available and scalable. What architecture and steps would you implement?

10. How would you secure production database credentials stored in AWS Secrets Manager?

11. How would you implement automatic rotation of database passwords stored in AWS Secrets Manager?

12. Have you used AWS Lambda for secret rotation?

13. What is the difference between Continuous Delivery and Continuous Deployment?

14. What kind of work have you done with Terraform?

15. Suppose you have a VPC module and an RDS module. The RDS module requires the VPC ID and subnet IDs. How would you make sure the VPC is created before RDS?

16. What is a dynamic block in Terraform? Give an example.

17. You mentioned developing an internal tool using Go. What kind of tool did you develop?

18. Have you worked with Jenkins and GitHub Actions?

19. Suppose a Jenkins pipeline fails with "No space left on device." How would you troubleshoot it?

20. What cleanup activities would you perform to resolve a "No space left on device" issue?

21. How would you prevent the "No space left on device" issue from happening again?

22. What is the use of the post block in Jenkins?

23. What kind of Dockerfiles have you developed?

24. What are some Dockerfile best practices?

25. Have you used HashiCorp Vault?

26. Suppose you have 10–20 VPCs containing applications, databases, and services that need to communicate with each other. How would you design the connectivity?

27. How would you establish connectivity between an on-premises environment and AWS?

28. How would you design a zero-downtime deployment strategy?

29. What kind of shell scripting have you done?

30. Suppose you start getting HTTP 503 errors after a deployment. How would you troubleshoot the issue?

31. Have you performed any AWS cost optimization activities?

32. Have you handled any P1 incidents? What did you learn from them?

33. Can you explain how a request flows from a browser to the pod where the application is running?

34. What type of DNS record would you use to map the domain to the load balancer?

35. How is the load balancer created in EKS? Do you create it manually?

36. What can cause an ALB target group to become unhealthy?

37. How would you upgrade an EKS cluster while maintaining high availability?

38. What technologies have you used to send container logs to a Grafana dashboard?

39. How do you keep yourself updated with the latest tools and technologies?

40. What different types of roles or responsibilities have you handled while deploying applications?

41. What are the different types of Kubernetes probes?

42. What is the purpose of Kyverno in Kubernetes?
```
