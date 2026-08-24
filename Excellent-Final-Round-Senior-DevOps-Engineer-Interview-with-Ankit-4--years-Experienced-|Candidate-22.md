Absolutely. I understand the **2 requirements**:

1. Convert the interview into **clean, technically accurate, interview-ready Questions & Answers**, improving the answers using my knowledge rather than simply repeating the candidate's wording.
2. Provide a **separate copyable box containing ONLY the consolidated interview questions** from the prompt.

I’ve consolidated both interview portions you provided and removed repetitions, filler words, music markers, and unclear speech.

# Interview Questions & Answers — AWS / DevOps / Kubernetes / Terraform

## 1. Tell me about yourself and your current roles and responsibilities.

**Answer:**

I have around 4 years of experience in Cloud and DevOps engineering, primarily working with AWS, Kubernetes, CI/CD, infrastructure automation, monitoring, and production support.

In my current project, I work with multiple microservices deployed on Amazon EKS. My responsibilities include:

* Managing and troubleshooting production and non-production Kubernetes workloads.
* Handling incidents and Jira/ServiceNow tickets.
* Managing CI/CD pipelines using Jenkins, Argo CD, and AWS CodeBuild.
* Working with Bitbucket for source-code management and JFrog Artifactory for artifact/container-image management.
* Managing AWS infrastructure using Terraform.
* Monitoring applications using Dynatrace, Prometheus, and Grafana.
* Troubleshooting Kubernetes deployments, pods, services, ingress, and networking issues.
* Implementing security and governance using Kubernetes policies such as Kyverno.
* Working on cost optimization, automation, and operational improvements.
* Participating in production deployments, incident management, RCA, and post-incident reviews.

---

## 2. What is something you have done that is not mentioned on your resume?

**Answer:**

Apart from the technical responsibilities mentioned on my resume, I have also taken ownership of production issues and worked on automation and operational improvements.

I have handled production incidents, collaborated with application, network, security, and infrastructure teams, and helped document solutions and root-cause analysis.

I have also worked on improving manual processes through scripting and automation wherever possible. In addition, I have contributed to knowledge sharing and supporting team members during critical activities.

---

## 3. Are you comfortable working from office, hybrid, or remote?

**Answer:**

Yes. I am flexible depending on the organization's requirements.

My preference may be for a hybrid or remote model when possible, but if the project requires working from the office, especially for critical activities or collaboration, I am comfortable with that as well.

---

## 4. How do you maintain work-life balance when there are weekend or night production activities?

**Answer:**

For production activities, I first evaluate the business criticality, customer impact, risk, and required teams.

If the activity is critical, I make sure that:

* The required team members are available.
* Responsibilities are clearly assigned.
* A proper change ticket is created.
* Downtime and communication plans are established.
* Rollback procedures are ready.
* Stakeholders are informed.
* The workload is distributed among team members.

For non-critical activities, I prefer scheduling them during normal working hours rather than taking unnecessary production risks during weekends or late evenings.

I believe production support requires flexibility, but it should also be planned properly so that it does not result in burnout.

---

## 5. How would you handle a team member who has already planned leave while you have an important production task?

**Answer:**

If the leave is planned in advance, I would account for it during resource planning.

I would:

1. Identify the critical tasks assigned to that person.
2. Find another team member who can take ownership.
3. Arrange knowledge transfer before the person goes on leave.
4. Document the current progress, pending activities, dependencies, and possible issues.
5. Keep the stakeholder informed if there is any risk to the timeline.

The important thing is to avoid dependency on a single engineer.

---

## 6. What if only that particular engineer knows the technology required for the task?

**Answer:**

I would first arrange a proper knowledge-transfer session before the engineer goes on leave.

I would document:

* Architecture.
* Current implementation.
* Deployment process.
* Dependencies.
* Troubleshooting steps.
* Known issues.
* Important commands or procedures.

If the replacement engineer gets blocked, I would provide support myself or involve another subject-matter expert.

Going forward, I would make sure that critical knowledge is shared across the team instead of depending on one individual.

---

# Kubernetes / EKS

## 7. A pod is failing in EKS. How would you troubleshoot it?

**Answer:**

I would follow a systematic troubleshooting approach.

First, I would check the pod status:

```bash
kubectl get pods -n <namespace>
```

Then I would describe the pod:

```bash
kubectl describe pod <pod-name> -n <namespace>
```

This helps identify events such as:

* ImagePullBackOff
* CrashLoopBackOff
* OOMKilled
* FailedMount
* FailedScheduling
* Probe failures

Then I would check application logs:

```bash
kubectl logs <pod-name> -n <namespace>
```

For a previous crashed container:

```bash
kubectl logs <pod-name> -n <namespace> --previous
```

I would also check:

```bash
kubectl get events -n <namespace> --sort-by=.lastTimestamp
```

Depending on the issue, I would then investigate resources, configuration, secrets, volumes, networking, probes, or the container image.

---

## 8. Your application is running but users are experiencing high latency. How would you troubleshoot it?

**Answer:**

I would troubleshoot it layer by layer rather than assuming that Kubernetes itself is the problem.

I would check:

1. Application response time and error rate in Dynatrace/APM.
2. Pod CPU and memory utilization.
3. Pod restart counts.
4. OOMKilled events.
5. Container logs.
6. Kubernetes events.
7. Readiness/liveness probe failures.
8. Service and endpoint health.
9. Ingress/load-balancer latency.
10. Database response time.
11. Network latency.
12. External dependencies.

For example, if one container is repeatedly restarting because it has insufficient resources, that can cause application latency. I would verify this through Kubernetes events and monitoring before increasing resources.

---

## 9. What is the difference between Kubernetes resource requests and limits?

**Answer:**

**Requests** define the amount of CPU or memory Kubernetes reserves for scheduling the pod.

**Limits** define the maximum amount of CPU or memory the container is allowed to consume.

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

* Kubernetes uses `500m CPU` and `512Mi memory` when making scheduling decisions.
* The container can consume up to `1 CPU` and `1Gi memory`.

If a container exceeds its memory limit, it can be terminated with an `OOMKilled` status.

---

## 10. What are liveness and readiness probes?

**Answer:**

A **liveness probe** determines whether the container is still functioning correctly. If the liveness probe repeatedly fails, Kubernetes can restart the container.

A **readiness probe** determines whether the pod is ready to receive traffic.

The key difference is:

* **Liveness:** "Should Kubernetes restart this container?"
* **Readiness:** "Should this pod receive traffic?"

For example, an application may be running but still initializing its dependencies. During that time, the readiness probe can fail, preventing Kubernetes Service from sending traffic to it.

---

## 11. Why do we need readiness probes if we already have liveness probes?

**Answer:**

Because they solve two different problems.

Suppose an application is running but temporarily cannot process requests because it is:

* Loading configuration.
* Connecting to a database.
* Warming up caches.
* Waiting for another service.
* Experiencing temporary overload.

The container itself may still be alive, so the liveness probe can succeed.

However, the readiness probe can fail and Kubernetes will temporarily remove the pod from the Service's endpoints.

Therefore, readiness prevents traffic from reaching an unhealthy or unready pod, while liveness helps recover a stuck or unhealthy container.

---

## 12. Give a real-world scenario where a readiness probe can fail.

**Answer:**

Consider an application that starts successfully but requires a database connection before it can process requests.

The pod may show:

```text
1/1 Running
```

but the application may still not be ready to handle requests.

The readiness endpoint could return a failure until the database connection is established.

Once the application becomes ready, the readiness probe succeeds and Kubernetes adds the pod back to the Service endpoints.

---

# AWS Architecture

## 13. How would you design a highly available and scalable e-commerce application on AWS?

**Answer:**

I would design it using a multi-AZ architecture.

A high-level architecture would be:

```text
Route 53
    |
CloudFront
    |
ALB
    |
EKS
 |     |     |
AZ-1  AZ-2  AZ-3
    |
RDS Multi-AZ
```

Key components would include:

* Custom VPC.
* Multiple Availability Zones.
* Public and private subnets.
* Internet Gateway for public connectivity.
* NAT Gateway for private-subnet outbound connectivity.
* EKS nodes in private subnets.
* ALB for application traffic.
* Route 53 for DNS.
* CloudFront for caching and edge delivery where appropriate.
* HPA for pod-level scaling.
* Cluster/node autoscaling for infrastructure scaling.
* RDS Multi-AZ for database high availability.
* Secrets Manager for sensitive credentials.
* Security Groups and Network ACLs.
* CloudWatch/Dynatrace/Prometheus/Grafana for monitoring.
* S3 for object storage where required.

For cost optimization, I would also evaluate NAT Gateway usage, instance sizing, Spot capacity, storage, and unnecessary resources.

---

## 14. Why would you deploy EKS worker nodes in private subnets?

**Answer:**

Worker nodes generally do not need to be directly accessible from the public internet.

Keeping them in private subnets provides an additional security layer.

Internet-facing traffic can enter through the ALB in public subnets, while the ALB forwards traffic to workloads running on private EKS nodes.

Private nodes can access the internet for required outbound operations through NAT Gateway or appropriate VPC endpoints.

---

## 15. Why would you use multiple NAT Gateways?

**Answer:**

For high availability, I would typically deploy a NAT Gateway in each Availability Zone where private workloads require outbound internet access.

If a NAT Gateway in one AZ fails, workloads in another AZ can continue using their local NAT Gateway.

There is a cost consideration, however, because NAT Gateways incur hourly and data-processing charges. Therefore, the architecture should balance availability requirements against cost.

---

## 16. How would you secure secrets used by applications running in EKS?

**Answer:**

I would avoid storing production passwords directly in Git repositories or plain Kubernetes manifests.

I would use AWS Secrets Manager and integrate it with EKS using a mechanism such as the External Secrets Operator or Secrets Store CSI Driver.

The architecture could be:

```text
AWS Secrets Manager
        |
External Secrets / CSI Driver
        |
Kubernetes
        |
Application Pod
```

I would also use IAM-based access control so that only the required workload can access the required secret.

Additional security measures include:

* Encryption at rest.
* Encryption in transit.
* Least-privilege IAM policies.
* Secret rotation.
* Audit logging.
* Avoiding secrets in source code and container images.

---

## 17. How would you implement automatic password rotation for production databases?

**Answer:**

For production database credentials, I would use AWS Secrets Manager's rotation capability.

A typical approach is:

1. Store the database credentials in Secrets Manager.
2. Configure automatic rotation.
3. Use a supported rotation mechanism, commonly involving AWS Lambda.
4. Update the database password periodically.
5. Ensure the application retrieves the current secret dynamically.
6. Validate that the application can reconnect using the rotated credentials.

The rotation interval should be based on the organization's security policy, such as every 30, 60, or 90 days.

If the application consumes the secret dynamically, the deployment does not necessarily need to be recreated for every rotation, depending on how the secret is mounted or consumed.

---

# CI/CD

## 18. What is the difference between Continuous Delivery and Continuous Deployment?

**Answer:**

**Continuous Delivery** means that code changes are automatically built, tested, and prepared for release, but production deployment may require manual approval.

**Continuous Deployment** goes one step further: successfully validated changes are automatically deployed to production without a manual approval step.

For example:

```text
Code → Build → Test → Artifact → Staging → Approval → Production
```

is typically Continuous Delivery.

Whereas:

```text
Code → Build → Test → Staging → Production
```

with automatic production deployment represents Continuous Deployment.

---

## 19. How do you perform a production deployment using Argo CD?

**Answer:**

In a GitOps-based setup, the deployment configuration is maintained in Git.

A typical process is:

```text
Developer
   ↓
Git Repository
   ↓
CI Pipeline
   ↓
Container Image
   ↓
JFrog/ECR
   ↓
GitOps Repository
   ↓
Argo CD
   ↓
EKS
```

For non-production environments, synchronization can be automated.

For production, I would typically use approval controls and change-management procedures before synchronization.

This provides better auditability and control over production deployments.

---

## 20. What change-management process do you follow for production deployments?

**Answer:**

Before production deployment, I would ensure:

* Change ticket is created.
* Business/stakeholder approval is obtained.
* Deployment plan is documented.
* Risk and impact are assessed.
* Maintenance window is confirmed.
* Rollback plan is ready.
* Required teams are available.
* Monitoring is active.
* Stakeholders are notified.

After deployment, I would verify application health and close the change only after successful validation.

---

# Jenkins

## 21. Your Jenkins pipeline fails with "No space left on device." How would you troubleshoot it?

**Answer:**

First, I would identify the filesystem that is full:

```bash
df -h
df -i
```

Then I would investigate large directories:

```bash
du -sh /*
du -sh /var/*
```

I would check:

* Jenkins workspace.
* Old build artifacts.
* Docker images.
* Docker containers.
* Container logs.
* Temporary files.
* Jenkins build history.
* Package caches.

If Docker is being used, I would also check:

```bash
docker system df
```

Then I would safely clean unnecessary resources.

---

## 22. How would you prevent Jenkins disk-space issues from happening again?

**Answer:**

I would implement several preventive measures:

* Jenkins build retention policies.
* Workspace cleanup.
* Docker image cleanup.
* Log rotation.
* Artifact retention policies.
* Monitoring disk utilization.
* Alerts when disk usage crosses a threshold.
* Periodic cleanup jobs where appropriate.
* Using ephemeral Jenkins agents instead of permanently accumulating files on one machine.

For example, Jenkins Pipeline's `post` block can be used with workspace cleanup:

```groovy
post {
    always {
        cleanWs()
    }
}
```

For larger environments, I would prefer ephemeral agents and proper artifact lifecycle management instead of relying only on cleanup scripts.

---

## 23. What is the purpose of the `post` block in Jenkins?

**Answer:**

The `post` section allows us to execute actions after a pipeline or stage completes.

It can be used for:

* Workspace cleanup.
* Sending notifications.
* Publishing reports.
* Handling success/failure actions.
* Performing final cleanup.

Example:

```groovy
post {
    always {
        cleanWs()
    }

    success {
        echo 'Build successful'
    }

    failure {
        echo 'Build failed'
    }
}
```

---

# Docker

## 24. What Dockerfiles have you worked with?

**Answer:**

I have worked with Dockerfiles for applications such as Node.js and PHP-based applications.

The Dockerfile typically handles:

* Selecting a base image.
* Installing dependencies.
* Copying application code.
* Configuring environment variables.
* Exposing the required port.
* Defining the application startup command.

---

## 25. What are Dockerfile best practices?

**Answer:**

Some important practices are:

1. Use a minimal trusted base image.
2. Prefer multi-stage builds.
3. Avoid running applications as root.
4. Minimize unnecessary packages.
5. Use `.dockerignore`.
6. Combine related `RUN` operations where appropriate.
7. Pin important dependency/base-image versions.
8. Do not hardcode secrets.
9. Order layers efficiently to improve caching.
10. Keep containers focused on one primary responsibility.

I would not blindly choose Alpine for every application; compatibility, security, performance, and image size should all be considered.

---

# Terraform

## 26. What kind of work have you done with Terraform?

**Answer:**

I have used Terraform to provision AWS infrastructure such as:

* VPCs.
* Subnets.
* Security Groups.
* EC2.
* RDS.
* EKS-related infrastructure.

I have created reusable Terraform modules for different environments such as development, staging, and production.

I have also integrated Terraform execution with Jenkins pipelines.

---

## 27. How do you pass the VPC ID from one Terraform module to another?

**Answer:**

I would expose the VPC ID through an output from the VPC module.

For example:

```hcl
output "vpc_id" {
  value = aws_vpc.main.id
}
```

Then I can pass it into the RDS module:

```hcl
module "rds" {
  source = "./modules/rds"

  vpc_id = module.vpc.vpc_id
}
```

This creates an implicit dependency between the modules.

Terraform understands that the RDS module requires the VPC module's output and therefore creates the required dependency automatically.

---

## 28. How do you ensure that the VPC is created before the RDS resources?

**Answer:**

If the RDS module consumes an output from the VPC module, Terraform automatically creates an implicit dependency.

For example:

```hcl
vpc_id = module.vpc.vpc_id
```

Terraform knows that the RDS resource depends on the VPC output.

I would avoid unnecessary `depends_on` when a natural dependency already exists. Explicit `depends_on` should be used only when Terraform cannot infer the dependency.

---

## 29. What is a Terraform dynamic block?

**Answer:**

A dynamic block allows us to generate repeated nested configuration blocks dynamically.

For example, instead of manually defining multiple security-group ingress rules, we can iterate over a variable:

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

This makes Terraform code reusable and reduces duplication.

---

## 30. Have you developed any internal tools?

**Answer:**

Yes. I have worked on an internal tool where data was being migrated from an older system to a newer tool.

The data structure and key-value format had changed, so I worked on APIs to fetch the required data and transform it into the format expected by the new system.

The goal was to automate the migration/data-access process rather than manually handling individual records.

---

# AWS Networking

## 31. You have 10–20 VPCs that need to communicate with each other. How would you design it?

**Answer:**

For a large number of VPCs, I would use AWS Transit Gateway.

Instead of creating individual VPC peering connections between every VPC, the VPCs can attach to the Transit Gateway.

```text
VPC 1 ──┐
VPC 2 ──┤
VPC 3 ──┤
VPC 4 ──┤── Transit Gateway
VPC 5 ──┤
VPC 6 ──┘
```

This provides centralized routing and scales much better than creating many individual peering connections.

I would also use separate route tables and segmentation where required for security.

---

## 32. How would you connect an on-premises environment to AWS?

**Answer:**

For a basic or moderate requirement, I could use AWS Site-to-Site VPN over the internet.

For high-bandwidth and more consistent enterprise connectivity, I would consider AWS Direct Connect, potentially combined with VPN for resilience.

The choice depends on:

* Bandwidth.
* Latency requirements.
* Security.
* Availability.
* Cost.
* Existing network architecture.

---

# Zero Downtime

## 33. How would you implement zero-downtime deployment in Kubernetes?

**Answer:**

I would use a combination of:

* Multiple pod replicas.
* RollingUpdate strategy.
* Readiness probes.
* PodDisruptionBudget.
* Proper termination handling.
* Appropriate `maxUnavailable` and `maxSurge`.
* Monitoring during deployment.

For example:

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 0
    maxSurge: 1
```

This allows Kubernetes to create a new pod before terminating an old one, provided the readiness checks are correctly configured.

For higher-risk releases, I could use canary or blue-green deployment.

---

## 34. What is a canary deployment?

**Answer:**

In a canary deployment, the new version is initially exposed to only a small percentage of traffic.

For example:

```text
Version 1 → 90%
Version 2 → 10%
```

We monitor:

* Error rate.
* Latency.
* CPU/memory.
* Business metrics.
* Application logs.

If the new version is healthy, we gradually increase its traffic.

If problems occur, we route traffic back to the stable version.

---

# Production Troubleshooting

## 35. You receive a 503 error after deployment. How would you troubleshoot it?

**Answer:**

I would troubleshoot from the external entry point toward the application.

I would check:

1. Load Balancer health.
2. Target group health.
3. Ingress configuration.
4. Ingress-controller logs.
5. Kubernetes Service.
6. Service endpoints.
7. Pod readiness.
8. Pod logs.
9. Network policies.
10. Application port configuration.

For example:

```bash
kubectl get ingress -n <namespace>
kubectl get svc -n <namespace>
kubectl get endpoints -n <namespace>
kubectl get pods -n <namespace>
kubectl logs <pod-name> -n <namespace>
```

If the Service has no healthy endpoints, I would investigate readiness probes, selectors, and pod health.

---

## 36. What can cause an AWS load-balancer target group to become unhealthy?

**Answer:**

Common causes include:

* Incorrect health-check path.
* Wrong health-check port.
* Application not listening on the expected port.
* Security Group blocking traffic.
* Network ACL restrictions.
* Incorrect target registration.
* Application returning a non-success status.
* Pod/container not ready.
* Incorrect Service or target configuration.
* Network connectivity issues.

I would verify the target-group health reason first and then trace connectivity toward the application.

---

## 37. How do you troubleshoot an EKS application returning 503 through an ALB?

**Answer:**

I would follow this path:

```text
Client
 ↓
Route 53
 ↓
ALB
 ↓
Target Group
 ↓
Ingress
 ↓
Service
 ↓
Pod
```

I would verify each layer.

First, check ALB target health. Then verify the ingress rules, Service selectors, endpoints, pod readiness, container ports, and application logs.

I would also verify Security Groups and network policies if applicable.

---

# EKS Upgrade

## 38. How do you upgrade an EKS cluster with minimal or zero downtime?

**Answer:**

I would perform the upgrade in a controlled sequence.

### Before upgrade

* Check Kubernetes version compatibility.
* Review deprecated APIs.
* Verify workloads.
* Ensure multiple replicas.
* Configure PDBs.
* Validate readiness probes.
* Check cluster add-ons.
* Take appropriate backups.
* Test the upgrade process in a lower environment.

### Upgrade

1. Upgrade the EKS control plane.
2. Upgrade EKS add-ons such as VPC CNI, CoreDNS, and kube-proxy.
3. Create or upgrade the worker node group.
4. Gradually cordon and drain old nodes.
5. Validate pod rescheduling.
6. Monitor application health.
7. Remove old nodes after successful validation.

For node groups, a blue-green approach can provide better control because new nodes can be validated before old nodes are removed.

---

## 39. What is the purpose of cordon and drain during an EKS upgrade?

**Answer:**

`cordon` prevents new pods from being scheduled onto a node.

```bash
kubectl cordon <node>
```

`drain` safely evicts existing pods from the node so they can be rescheduled elsewhere.

```bash
kubectl drain <node> --ignore-daemonsets
```

With proper replica counts and PDBs, this allows workloads to move to the new nodes while minimizing disruption.

---

# Monitoring / Logging

## 40. What monitoring and logging tools have you used?

**Answer:**

I have worked with:

* Dynatrace for production application monitoring and APM.
* Prometheus for metrics collection.
* Grafana for dashboards and visualization.
* Fluent Bit/Fluentd for log collection.
* Elasticsearch for log storage/search.
* Kibana for log analysis.

A typical logging flow is:

```text
Pod
 ↓
Fluent Bit / Fluentd
 ↓
Elasticsearch
 ↓
Kibana
```

And metrics can follow:

```text
Application / Kubernetes
 ↓
Prometheus
 ↓
Grafana
```

---

## 41. How do you handle a production incident?

**Answer:**

I follow a structured incident-management process:

1. Acknowledge the incident.
2. Determine severity and customer impact.
3. Start troubleshooting immediately.
4. Check monitoring dashboards and alerts.
5. Identify recent changes.
6. Bring in required teams.
7. Apply mitigation or rollback.
8. Continuously communicate status to stakeholders.
9. Validate service recovery.
10. Document the incident.
11. Perform RCA.
12. Implement preventive actions.

The immediate priority is service restoration; detailed root-cause analysis can follow after stabilization.

---

## 42. How do you ensure that a production incident does not happen again?

**Answer:**

After resolving the incident, I would conduct a blameless post-incident review.

We would identify:

* Root cause.
* Contributing factors.
* Why monitoring did or did not detect it.
* Why existing controls did or did not prevent it.
* Corrective actions.
* Preventive actions.

Actions could include:

* Adding monitoring.
* Improving alerts.
* Adding validation.
* Automating deployment checks.
* Improving resource configuration.
* Updating documentation.
* Implementing better rollback mechanisms.

---

## 43. Have you handled any P1 incidents?

**Answer:**

Yes. I have handled production issues involving application availability, resource exhaustion, and HTTP 503 errors.

For example, in an OOM-related issue, I investigated pod events, resource utilization, and restart behavior. After identifying insufficient resource allocation, I adjusted the appropriate resource configuration and monitored the application afterward.

For a 503 incident, I investigated the load-balancer/ingress path, service endpoints, pod health, and application behavior to isolate the failing layer.

---

# Request Flow

## 44. Explain the end-to-end request flow from a browser to a pod in EKS.

**Answer:**

A typical flow can be:

```text
Browser
   ↓
Route 53
   ↓
CloudFront (if used)
   ↓
ALB
   ↓
Ingress / AWS Load Balancer Controller
   ↓
Kubernetes Service
   ↓
Pod
   ↓
Application Container
```

For example, when a user accesses:

```text
https://abc.com/images
```

Route 53 resolves the domain to the configured endpoint.

The request reaches the ALB, which uses its listener rules and target configuration to route traffic toward the Kubernetes workload.

The ingress configuration determines which Service should receive the request.

The Service selects the appropriate pods, and traffic reaches a healthy pod where the application processes the request.

---

## 45. How is the ALB created in an EKS environment?

**Answer:**

Typically, I would deploy the AWS Load Balancer Controller in the EKS cluster.

Then I would create an Ingress resource with the appropriate annotations and ingress class.

The controller watches the Kubernetes Ingress and provisions/configures the corresponding AWS Application Load Balancer.

This avoids manually creating and maintaining every ALB.

---

# Cost Optimization

## 46. What cost-optimization activities have you performed?

**Answer:**

I have worked on identifying unnecessary infrastructure consumption and optimizing Kubernetes compute costs.

For EKS, I would evaluate:

* Node utilization.
* Instance types.
* Over-provisioned workloads.
* HPA configuration.
* Cluster autoscaling.
* Karpenter.
* Spot Instances.
* Idle resources.
* Storage utilization.
* NAT Gateway usage.
* Log retention.
* Unused load balancers and volumes.

For example, Karpenter can provision appropriately sized nodes based on pending pod requirements and can also be configured to use cost-effective capacity such as Spot Instances where workloads can tolerate interruption.

---

# Scripting

## 47. What kind of scripting have you done?

**Answer:**

I have primarily used shell scripting for operational automation.

Examples include:

* Checking CPU/memory utilization.
* Checking whether services are running.
* Restarting services when required.
* Generating operational reports.
* Sending notifications.
* Performing routine cleanup.

I have used Bash scripts along with cron jobs for scheduled operational tasks.

---

# Architecture / Application Design

## 48. How would you design an application architecture from scratch considering security, scalability, availability, and cost?

**Answer:**

I would start by understanding the application's business and technical requirements.

I would evaluate:

1. Expected traffic.
2. Availability requirements.
3. RTO/RPO.
4. Security requirements.
5. Compliance requirements.
6. Data requirements.
7. Performance requirements.
8. Budget.
9. Deployment frequency.
10. Disaster-recovery requirements.

For AWS, a typical design could include:

```text
Route 53
   ↓
CloudFront
   ↓
ALB
   ↓
EKS
   ↓
RDS
```

with:

* Multi-AZ deployment.
* Private subnets for workloads.
* IAM least privilege.
* Secrets Manager.
* Encryption.
* Security Groups.
* Network controls.
* Autoscaling.
* Monitoring.
* Centralized logging.
* CI/CD.
* Disaster recovery.

I would also involve the FinOps/cloud-cost team early to make sure the architecture fits within the approved budget.

---

## 49. What branching and release strategy have you used?

**Answer:**

I have worked with Git-based branching strategies, including release branches.

A typical flow could be:

```text
Feature Branch
      ↓
Development
      ↓
Release Branch
      ↓
UAT
      ↓
Production
```

The exact strategy depends on the organization's development and release process.

The important aspects are controlled promotion, code review, testing, versioning, and traceability between source code and deployed artifacts.

---

## 50. What is your sprint/release cycle?

**Answer:**

The sprint cycle depends on the team's Agile process. In my experience, requirements are generally planned in weekly or sprint-based cycles, while production releases may follow a separate release schedule.

I don't assume that every release must happen at a fixed interval; production releases depend on business requirements, testing, approvals, and change-management processes.

---

# Behavioral / Leadership

## 51. How do you prioritize multiple production issues at the same time?

**Answer:**

I prioritize based on:

1. Customer impact.
2. Business impact.
3. Severity.
4. Number of affected users.
5. Revenue/payment impact.
6. Production availability.
7. Security implications.
8. SLA deadlines.

For example:

* **P1:** Major customer/business impact or production outage.
* **P2:** Significant degradation with a workaround.
* **P3:** Limited impact or non-critical issue.

I would immediately focus on the highest-impact incident while distributing lower-priority issues among available team members.

---

## 52. How do you handle conflicts between teams during a production outage?

**Answer:**

During an outage, the priority should be restoring the service rather than determining who is responsible.

For example, if the network team believes the issue is with the cloud team and the cloud team believes it is a network issue, I would bring both teams together and use evidence from:

* Monitoring.
* Logs.
* Network connectivity tests.
* Recent changes.
* Load-balancer metrics.
* Application metrics.

Once the service is restored, we can conduct an RCA and determine the actual root cause without blaming individuals.

---

## 53. How do you keep yourself updated with new tools and technologies?

**Answer:**

I use a combination of:

* Official AWS documentation.
* Kubernetes documentation.
* Vendor documentation.
* Technical blogs.
* Hands-on labs.
* YouTube/tutorials.
* Internal technical sessions.
* Proof-of-concept projects.
* AI-assisted learning tools.

I prefer validating new concepts through hands-on experimentation rather than relying only on theoretical knowledge.

---

## 54. Why should we hire you?

**Answer:**

You should hire me because I bring practical experience in AWS, Kubernetes, DevOps, CI/CD, infrastructure automation, monitoring, and production support.

I have experience working with real production environments where availability, troubleshooting, deployment safety, and incident response are important.

I can contribute in areas such as:

* AWS and EKS.
* Terraform.
* Jenkins and Argo CD.
* Kubernetes troubleshooting.
* Monitoring and logging.
* Production incident management.
* Automation.
* Cost optimization.
* Cross-team collaboration.

I also understand that DevOps is not only about tools. It is about reliability, automation, communication, security, and continuously improving the delivery process.

---

## 55. Would you prefer to remain an individual contributor or move toward a team contributor/leadership role?

**Answer:**

I would like to gradually move toward a team-contributor or technical-leadership role while continuing to remain technically hands-on.

I believe a strong DevOps engineer should be able to contribute individually but also share knowledge, mentor team members, distribute responsibilities, and reduce single-person dependencies.

My goal would be to remain technically involved while taking greater ownership of team-level outcomes.

---

# Additional Technical Questions Consolidated From the Interview

## 56. What is Kyverno and how have you used it?

**Answer:**

Kyverno is a Kubernetes-native policy engine used to validate, mutate, and generate Kubernetes resources.

For example, I can create a cluster-wide validation policy that prevents deployments from using the `latest` image tag.

A policy can also enforce requirements such as:

* Resource requests and limits.
* Security contexts.
* Approved registries.
* Required labels.
* Non-root containers.

A validating admission webhook evaluates the Kubernetes resource before it is accepted by the API server.

---

## 57. How would you prevent developers from deploying images with the `latest` tag?

**Answer:**

I would implement an admission policy using Kyverno.

The policy would inspect the container image field in Deployments, StatefulSets, Jobs, etc., and reject resources where the image uses the `latest` tag or lacks an explicit version/digest, depending on the organization's policy.

For example:

```text
myrepo/payment:latest
```

could be rejected, while:

```text
myrepo/payment:v1.4.2
```

would be allowed.

For stronger immutability, I could also use image digests.

---

## 58. How would you implement HPA in Kubernetes?

**Answer:**

Horizontal Pod Autoscaler increases or decreases the number of pod replicas based on metrics such as CPU or memory utilization.

For example:

```text
Low utilization → fewer replicas
High utilization → more replicas
```

I would ensure that:

* Resource requests are configured.
* Metrics Server or another metrics provider is available.
* Minimum and maximum replicas are defined.
* Scaling behavior is appropriate.
* Application performance is monitored.

HPA should be combined with node-level scaling so that the cluster has enough capacity for newly created pods.

---

## 59. How would you implement Kubernetes security best practices?

**Answer:**

I would implement:

* Non-root containers.
* SecurityContext.
* Read-only root filesystem where possible.
* Resource requests and limits.
* NetworkPolicies.
* Least-privilege RBAC.
* IAM roles for service accounts/workloads.
* Image scanning.
* Trusted container registries.
* Admission policies using Kyverno.
* Secrets management through AWS Secrets Manager.
* Encryption.
* Audit logging.

I would also enforce these practices through automated CI/CD and admission controls instead of relying only on developer discipline.

---

## 60. How would you optimize Kubernetes/EKS costs?

**Answer:**

I would first identify where the cost is coming from.

For compute, I would review:

* Node utilization.
* Pod requests versus actual consumption.
* Instance types.
* Autoscaling configuration.
* Spot usage.
* Idle nodes.

Then I would use tools such as Karpenter or Cluster Autoscaler where appropriate.

I would also review:

* EBS volumes.
* NAT Gateway traffic.
* Load balancers.
* CloudWatch/logging costs.
* Unused resources.
* Data-transfer costs.

The objective is not simply to reduce infrastructure; it is to achieve the required reliability and performance at the lowest reasonable cost.

---

# Copyable Box — Questions Only

```text
1. Tell me about yourself and your current roles and responsibilities?

2. What is something you have done that is not mentioned on your resume?

3. Are you comfortable working from office, hybrid, or remote?

4. How do you maintain work-life balance when there are weekend or night production activities?

5. How would you handle a team member who has already planned leave while you have an important production task?

6. What if only that particular engineer knows the technology required for the task?

7. A pod is failing in EKS. How would you troubleshoot it?

8. Your application is running but users are experiencing high latency. How would you troubleshoot it?

9. What is the difference between Kubernetes resource requests and limits?

10. What are liveness and readiness probes?

11. Why do we need readiness probes if we already have liveness probes?

12. Give a real-world scenario where a readiness probe can fail.

13. How would you design a highly available and scalable e-commerce application on AWS?

14. Why would you deploy EKS worker nodes in private subnets?

15. Why would you use multiple NAT Gateways?

16. How would you secure secrets used by applications running in EKS?

17. How would you implement automatic password rotation for production databases?

18. What is the difference between Continuous Delivery and Continuous Deployment?

19. How do you perform a production deployment using Argo CD?

20. What change-management process do you follow for production deployments?

21. Your Jenkins pipeline fails with "No space left on device." How would you troubleshoot it?

22. How would you prevent Jenkins disk-space issues from happening again?

23. What is the purpose of the post block in Jenkins?

24. What Dockerfiles have you worked with?

25. What are Dockerfile best practices?

26. What kind of work have you done with Terraform?

27. How do you pass the VPC ID from one Terraform module to another?

28. How do you ensure that the VPC is created before the RDS resources?

29. What is a Terraform dynamic block?

30. Have you developed any internal tools?

31. You have 10–20 VPCs that need to communicate with each other. How would you design it?

32. How would you connect an on-premises environment to AWS?

33. How would you implement zero-downtime deployment in Kubernetes?

34. What is a canary deployment?

35. You receive a 503 error after deployment. How would you troubleshoot it?

36. What can cause an AWS load-balancer target group to become unhealthy?

37. How do you troubleshoot an EKS application returning 503 through an ALB?

38. How do you upgrade an EKS cluster with minimal or zero downtime?

39. What is the purpose of cordon and drain during an EKS upgrade?

40. What monitoring and logging tools have you used?

41. How do you handle a production incident?

42. How do you ensure that a production incident does not happen again?

43. Have you handled any P1 incidents?

44. Explain the end-to-end request flow from a browser to a pod in EKS.

45. How is the ALB created in an EKS environment?

46. What cost-optimization activities have you performed?

47. What kind of scripting have you done?

48. How would you design an application architecture from scratch considering security, scalability, availability, and cost?

49. What branching and release strategy have you used?

50. What is your sprint/release cycle?

51. How do you prioritize multiple production issues at the same time?

52. How do you handle conflicts between teams during a production outage?

53. How do you keep yourself updated with new tools and technologies?

54. Why should we hire you?

55. Would you prefer to remain an individual contributor or move toward a team contributor/leadership role?

56. What is Kyverno and how have you used it?

57. How would you prevent developers from deploying images with the latest tag?

58. How would you implement HPA in Kubernetes?

59. How would you implement Kubernetes security best practices?

60. How would you optimize Kubernetes/EKS costs?
```
