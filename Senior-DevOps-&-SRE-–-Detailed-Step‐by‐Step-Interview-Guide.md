<html>
<body>
<!--StartFragment--><div><div></div><div><div><p>I have reviewed your uploaded <span><strong>Senior DevOps &amp; SRE – Detailed Step-by-Step Interview Guide (21 pages)</strong></span>.</p><p>The document covers eight major interview areas:</p><ol><li><div><div><p>Cloud Architecture, AWS Networking and Cost Optimization</p></div></div></li><li><div><div><p>Kubernetes, EKS Architecture, Scheduling and Troubleshooting</p></div></div></li><li><div><div><p>Docker and Containerization</p></div></div></li><li><div><div><p>Terraform and Infrastructure as Code</p></div></div></li><li><div><div><p>CI/CD, GitHub Actions and Jenkins</p></div></div></li><li><div><div><p>Linux Administration and Performance Troubleshooting</p></div></div></li><li><div><div><p>Production Support, P1 Incidents, RCA and Reliability</p></div></div></li><li><div><div><p>Behavioral Questions, Project Architecture and Leadership</p></div></div></li></ol><p>I'll turn this into a detailed interview preparation series, following the questions and terminology in your PDF.</p><h3><strong>How I'll explain each question</strong></h3><p>For every question, I'll provide:</p><ul><li><div><div><p><span><strong>Question:</strong></span> The actual interview question from your PDF.</p></div></div></li><li><div><div><p><span><strong>Concept:</strong></span> What the interviewer expects you to understand.</p></div></div></li><li><div><div><p><span><strong>Step-by-step answer:</strong></span> How to approach it in a real production environment.</p></div></div></li><li><div><div><p><span><strong>Commands/configuration:</strong></span> Practical commands, YAML or Terraform wherever relevant.</p></div></div></li><li><div><div><p><span><strong>Real-world scenario:</strong></span> How this works in an actual DevOps project.</p></div></div></li><li><div><div><p><span><strong>Interview answer:</strong></span> A natural, first-person answer you can speak during an interview.</p></div></div></li><li><div><div><p><span><strong>Follow-up questions:</strong></span> Likely questions the interviewer may ask next.</p></div></div></li></ul><p>I'll keep the answers detailed enough for a Senior DevOps/SRE interview, while distinguishing example scenarios from experience you have personally handled.</p><h1><strong>Part 1 – Cloud Architecture, AWS Networking &amp; Cost Optimization</strong></h1><p>This section contains 10 interview topics from your PDF. We'll cover them in order.</p><h2><strong>Q1. How would you design a secure cloud network for a production application?</strong></h2><div>Architecture + AWS Networking</div><p><span><strong>What the interviewer expects:</strong></span> They want to know whether you can design a production VPC with public/private subnets, routing, security groups, NAT, load balancing and network security.</p><h3><strong>Step 1. Understand the application requirements</strong></h3><p>Before creating infrastructure, identify:</p><ul><li><div><div><p>How many application tiers are required?</p></div></div></li><li><div><div><p>Is the application internet-facing?</p></div></div></li><li><div><div><p>Which database is being used?</p></div></div></li><li><div><div><p>How much traffic is expected?</p></div></div></li><li><div><div><p>What are the availability and disaster recovery requirements?</p></div></div></li><li><div><div><p>Are there any compliance requirements?</p></div></div></li></ul><p>For example, assume we have an e-commerce application with:</p><ul><li><div><div><p>Frontend</p></div></div></li><li><div><div><p>Backend microservices</p></div></div></li><li><div><div><p>RDS database</p></div></div></li><li><div><div><p>EKS cluster</p></div></div></li></ul><h3><strong>Step 2. Create a VPC</strong></h3><p>Create a custom VPC with a non-overlapping CIDR range.</p><p>Example:</p><div><div><pre dir="ltr"><code>VPC: 10.0.0.0/16</code></pre></div></div><p>Create subnets across two Availability Zones.</p><div><div>
Availability Zone | Public subnet | Private subnet
-- | -- | --
ap-south-1a | 10.0.1.0/24 | 10.0.11.0/24
ap-south-1b | 10.0.2.0/24 | 10.0.12.0/24

</div></div><p>I'll use practical <code>kubectl</code> commands, Kubernetes YAML, EKS architecture diagrams, troubleshooting scenarios and spoken interview answers.</p><p><span><strong>Important:</strong></span> Practise explaining why you execute each command, what output you expect and what action you take next. That is what makes an answer sound like a real production SRE engineer rather than someone who has memorized definitions.</p></div></div></div><div></div><!--EndFragment-->
</body>
</html>I have reviewed your uploaded **Senior DevOps & SRE – Detailed Step-by-Step Interview Guide (21 pages)**.

The document covers eight major interview areas:

1. Cloud Architecture, AWS Networking and Cost Optimization
2. Kubernetes, EKS Architecture, Scheduling and Troubleshooting
3. Docker and Containerization
4. Terraform and Infrastructure as Code
5. CI/CD, GitHub Actions and Jenkins
6. Linux Administration and Performance Troubleshooting
7. Production Support, P1 Incidents, RCA and Reliability
8. Behavioral Questions, Project Architecture and Leadership

I'll turn this into a detailed interview preparation series, following the questions and terminology in your PDF.

### **How I'll explain each question**

For every question, I'll provide:

- **Question:** The actual interview question from your PDF.
- **Concept:** What the interviewer expects you to understand.
- **Step-by-step answer:** How to approach it in a real production environment.
- **Commands/configuration:** Practical commands, YAML or Terraform wherever relevant.
- **Real-world scenario:** How this works in an actual DevOps project.
- **Interview answer:** A natural, first-person answer you can speak during an interview.
- **Follow-up questions:** Likely questions the interviewer may ask next.

I'll keep the answers detailed enough for a Senior DevOps/SRE interview, while distinguishing example scenarios from experience you have personally handled.

# **Part 1 – Cloud Architecture, AWS Networking & Cost Optimization**

This section contains 10 interview topics from your PDF. We'll cover them in order.

## **Q1. How would you design a secure cloud network for a production application?**

Architecture + AWS Networking

**What the interviewer expects:** They want to know whether you can design a production VPC with public/private subnets, routing, security groups, NAT, load balancing and network security.

### **Step 1. Understand the application requirements**

Before creating infrastructure, identify:

- How many application tiers are required?
- Is the application internet-facing?
- Which database is being used?
- How much traffic is expected?
- What are the availability and disaster recovery requirements?
- Are there any compliance requirements?

For example, assume we have an e-commerce application with:

- Frontend
- Backend microservices
- RDS database
- EKS cluster

### **Step 2. Create a VPC**

Create a custom VPC with a non-overlapping CIDR range.

Example:

```
VPC: 10.0.0.0/16
```

Create subnets across two Availability Zones.

| Availability Zone | Public subnet | Private subnet |
| ----------------- | ------------- | -------------- |
| ap-south-1a       | 10.0.1.0/24   | 10.0.11.0/24   |
| ap-south-1b       | 10.0.2.0/24   | 10.0.12.0/24   |

The architecture looks like this:

[[Recommandations AWS](https://images.openai.com/static-rsc-4/aSWGtNtx62CXVkf_s2UCIrGucO2P4csB6ZffzHr_HY10DpdNlX3ps0f4ZJO--cyKDaKWZKoGFaFpxL-5FZ3K314rt6okC2ZV7QTUuWaYxeXcEVpZHF4NXajjTVnpJhdIrgCK4coOPPln9nTjRxdAAKyR-WArEURw6e8i3B89NXQ?purpose=inline)](https://images.openai.com/static-rsc-4/aSWGtNtx62CXVkf_s2UCIrGucO2P4csB6ZffzHr_HY10DpdNlX3ps0f4ZJO--cyKDaKWZKoGFaFpxL-5FZ3K314rt6okC2ZV7QTUuWaYxeXcEVpZHF4NXajjTVnpJhdIrgCK4coOPPln9nTjRxdAAKyR-WArEURw6e8i3B89NXQ?purpose=inline)

[[docs.aws.amazon.com](https://docs.aws.amazon.com/fr_fr/prescriptive-guidance/latest/patterns/minimum-viable-data-space-share-data-organizations.html?utm_source=chatgpt.com)](https://docs.aws.amazon.com/fr_fr/prescriptive-guidance/latest/patterns/minimum-viable-data-space-share-data-organizations.html?utm_source=chatgpt.com)

- Public subnets: Application Load Balancer and NAT Gateway.
- Private subnets: EKS worker nodes and application workloads.
- Database subnets: RDS database in private isolated subnets.

### **Step 3. Configure Internet Gateway and NAT Gateway**

**Internet Gateway (IGW):**

- Attach IGW to the VPC.
- Configure public route tables.
- Add `0.0.0.0/0` route pointing to IGW.

**NAT Gateway:**

- Deploy NAT Gateway in a public subnet.
- Configure private route tables to send outbound internet traffic through NAT.
- For higher availability, use NAT Gateways in multiple AZs.

Important distinction:

- IGW allows resources with appropriate public addressing and security rules to communicate with the internet.
- NAT Gateway allows private subnet resources to initiate outbound internet connections without accepting unsolicited inbound internet connections.

### **Step 4. Configure Security Groups and NACLs**

Create separate security groups for each application layer.

| Security group | Inbound access                              |
| -------------- | ------------------------------------------- |
| ALB-SG         | Internet HTTPS 443                          |
| Application-SG | Application port, e.g. 8080, from ALB-SG    |
| Database-SG    | Database port 3306/5432 from Application-SG |

NACLs provide an additional stateless subnet-level security boundary.

### **Step 5. Configure VPC endpoints**

Use VPC endpoints for supported AWS services such as:

- S3
- ECR
- Secrets Manager

This allows private connectivity to supported services without requiring internet or NAT access for those paths.

### **Step 6. Enable monitoring and security**

Configure:

- AWS WAF – Web application protection.
- CloudTrail – API activity auditing.
- VPC Flow Logs – Network traffic visibility.
- GuardDuty – Threat detection.
- CloudWatch – Metrics, logs and alarms.

### **Step 7. Validate the architecture**

Test:

- Public application access.
- Private database access.
- DNS resolution.
- TLS certificates.
- Security group restrictions.
- AZ failover.
- VPC endpoint connectivity.

**Interview answer – Speak naturally:**

"I would start by creating a custom VPC across multiple Availability Zones. I would keep the load balancer in public subnets and application and database workloads in private subnets. I would configure Internet and NAT Gateways for the required traffic, implement least-privilege security groups, and use VPC endpoints for private AWS service access. Finally, I would enable CloudTrail, VPC Flow Logs, GuardDuty and CloudWatch to monitor and secure the environment."

*Likely follow-up questions:*

1. What is the difference between a public and private subnet?
2. What happens if the NAT Gateway goes down?
3. Can a private subnet access the internet?
4. What is the difference between a Security Group and NACL?
5. Why do we use multiple Availability Zones?

## **Q2. How do you achieve 99% application availability?**

High Availability + SRE

**What the interviewer expects:** They want to understand how you eliminate single points of failure and maintain application availability.

### **Step 1. Understand the availability requirement**

Availability is calculated as:

\\[ Availability = \frac{Uptime}{Total\ Time}\times100 \\]

For 99% annual availability:

- Total hours in a year: 8,760
- Allowed downtime: approximately 87.6 hours.
- This is approximately 3.65 days.

Always clarify whether the target is monthly or annual.

### **Step 2. Deploy multiple application replicas**

Suppose the application runs on EKS.

Instead of running one pod:

```
replicas: 1
```

Run multiple replicas:

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: payment-service
  template:
    metadata:
      labels:
        app: payment-service
    spec:
      containers:
        - name: payment
          image: payment:v1
          ports:
            - containerPort: 8080
```

Now, if one pod fails, Kubernetes can recreate it while the remaining replicas continue serving traffic.

### **Step 3. Distribute pods across Availability Zones**

Use Kubernetes topology spread constraints or pod anti-affinity.

Why?

If all three pods run on one worker node and that node fails, the entire application can become unavailable.

Spread replicas across different nodes and AZs.

### **Step 4. Configure health checks**

Three important probes:

| Probe     | Purpose                                                          |
| --------- | ---------------------------------------------------------------- |
| Readiness | Determines whether a pod can receive traffic                     |
| Liveness  | Detects stuck containers and triggers restart                    |
| Startup   | Allows slow-starting applications sufficient initialization time |

### **Step 5. Configure autoscaling**

Use:

- HPA – Scales pods based on resource or custom metrics.
- Cluster Autoscaler or Karpenter – Adds or removes worker nodes.

For example, when CPU usage increases and the HPA threshold is reached, Kubernetes can increase pod replicas.

### **Step 6. Protect the database**

Use:

- RDS Multi-AZ.
- Automated backups.
- Point-in-time recovery.
- Read replicas when appropriate for read scaling.

Remember: Multi-AZ standby replication is not a replacement for backups.

### **Step 7. Monitor availability**

Monitor:

- Application uptime.
- HTTP 5xx errors.
- p95/p99 latency.
- CPU and memory.
- Pod restarts.
- ALB target health.
- Database connections.

Use CloudWatch, Prometheus/Grafana or your organization's monitoring platform.

### **Step 8. Perform failure testing**

Test:

- Pod failure.
- Worker node failure.
- AZ failure.
- Database failover.

Verify that the application recovers and customer-facing requests succeed.

**Interview answer – Speak naturally:**

"To achieve 99% availability, I would remove single points of failure. I would deploy multiple application replicas across different Availability Zones behind an ALB. On EKS, I would configure readiness and liveness probes, HPA and node autoscaling. I would also use a Multi-AZ database, automated backups and proper monitoring. Finally, I would regularly test pod, node and AZ failures to validate recovery."

*Likely follow-up questions:*

1. What is the difference between 99%, 99.9% and 99.99% availability?
2. What is an SLO?
3. What is an error budget?
4. How does Kubernetes self-healing work?
5. What happens if all pods fail simultaneously?

## **Q3. How do you optimize AWS cloud costs?**

FinOps + AWS

**What the interviewer expects:** They want to see whether you can reduce cloud expenditure without affecting application performance or availability.

### **Step 1. Identify where the money is going**

Start with:

- AWS Cost Explorer.
- Cost and Usage Reports.
- AWS Budgets.

Use resource tags:

```
Environment = Production
Application = Payment
Team = DevOps
CostCenter = Engineering
```

This helps identify which team or application is consuming the budget.

### **Step 2. Identify unused resources**

Check for:

- Idle EC2 instances.
- Unattached EBS volumes.
- Old snapshots.
- Unused load balancers.
- Unused Elastic IP addresses.
- Unused EKS clusters.
- Excessive NAT Gateway data processing.

Never delete resources without confirming ownership and dependencies.

### **Step 3. Right-size EC2 and EKS workloads**

For EC2, review historical CPU and memory utilization.

For EKS, compare actual pod consumption against configured CPU and memory requests/limits.

Example:

If a pod requests 2 CPU but normally consumes only 200 millicores, its resource request may be unnecessarily high.

Right-sizing can improve cluster utilization.

### **Step 4. Use purchasing models**

- Savings Plans: Useful for predictable baseline compute usage.
- Reserved Instances: Useful for suitable predictable workloads.
- Spot Instances: Useful for interruption-tolerant workloads.

Do not put critical workloads on Spot without interruption handling and recovery mechanisms.

### **Step 5. Optimize storage**

Configure:

- S3 lifecycle policies.
- Appropriate S3 storage classes.
- Log retention.
- Old artifact cleanup.
- EBS volume optimization.

### **Step 6. Schedule non-production resources**

For example, development and testing environments can be stopped outside working hours where safe.

### **Step 7. Measure savings**

Compare cost per request, cost per deployment or cost per workload before and after optimization.

Do not claim a percentage saving without supporting evidence.

**Interview answer:**

"I start by analysing AWS expenditure using Cost Explorer and Cost and Usage Reports. Then I identify idle resources, right-size EC2 instances and EKS workloads, optimize S3 storage and log retention, and use Savings Plans for predictable workloads. I also automate non-production shutdowns where possible. Finally, I compare costs against workload usage to make sure optimization doesn't affect performance or availability."

*Likely follow-ups:*

1. How do you reduce EKS costs?
2. What is the difference between Savings Plans and Reserved Instances?
3. What is Spot Instance interruption?
4. How do you identify unused EBS volumes?
5. How do you optimize NAT Gateway costs?

## **Q4. How do you troubleshoot an unhealthy AWS ALB Target Group?**

Production Troubleshooting

**Scenario:** Your application is deployed on EKS, but the ALB Target Group shows all targets as unhealthy. Users are receiving 503 errors.

### **Step 1. Check Target Group health**

First, identify the exact reason why the target is unhealthy.

Command:

```
aws elbv2 describe-target-health \
  --target-group-arn <target-group-arn>
```

Look for:

- Target.Timeout
- Target.FailedHealthChecks
- Target.ResponseCodeMismatch
- Target.NotInUse

Each reason points towards a different issue.

### **Step 2. Check target registration**

Verify:

- Are the correct EC2 instances or pod IPs registered?
- Is the target type correct?
- Is the target port correct?
- Is the target group associated with the correct ALB?

For EKS, target type can be `instance` or `ip`, depending on the architecture.

### **Step 3. Check Security Groups**

Verify the traffic path:

```
Internet
   |
   v
ALB Security Group
   |
   v
Application Security Group
   |
   v
Application Port
```

The application security group should allow traffic from the ALB security group on the health-check/application port.

Also check NACLs and routing.

### **Step 4. Check whether the application is listening**

Connect to the target host and execute:

```
sudo ss -lntp
```

Check whether the application is listening on the expected port.

For example:

```
curl -i http://127.0.0.1:8080/healthz
```

Important: If the application listens only on `127.0.0.1`, it may not accept connections through the pod or host network interface. Verify the expected binding address.

### **Step 5. Check health-check configuration**

Verify:

- Health-check path.
- Protocol.
- Port.
- Success-code matcher.
- Timeout.
- Healthy and unhealthy thresholds.

For example:

```
Protocol: HTTP
Path: /health
Port: 8080
Success code: 200
```

The application must return the expected status code.

### **Step 6. Fix and verify**

After correcting the issue:

```
aws elbv2 describe-target-health \
  --target-group-arn <target-group-arn>
```

Confirm targets are healthy.

Then test the application using the ALB DNS name.

**Interview answer:**

"If an ALB Target Group becomes unhealthy, I first check the target health reason codes. Then I verify target registration, port mapping, security groups and application connectivity. I also check the health-check endpoint and response code. Once the issue is fixed, I confirm the targets become healthy and test the complete application through the ALB."

**Follow-up questions:**

1. What is the difference between ALB and NLB?
2. What happens if the health-check path returns 404?
3. What is the difference between instance and IP target types?
4. Why does ALB return 503?
5. How does the AWS Load Balancer Controller work with EKS?

## **Q5. Design a highly available and scalable e-commerce application on AWS.**

System Design

**Scenario:** An e-commerce company expects a large traffic spike during a flash sale. Design infrastructure that can handle thousands of requests without affecting application availability.

### **Step 1. Configure DNS and edge security**

Use:

- Route 53 for DNS.
- CloudFront for caching static content.
- AWS WAF for web application protection.

CloudFront reduces requests reaching the origin by serving cached content from edge locations.

### **Step 2. Configure the load balancer**

Use an Application Load Balancer to distribute incoming requests across application services.

```
Users
  |
Route 53
  |
CloudFront + WAF
  |
Application Load Balancer
  |
EKS Ingress
```

### **Step 3. Deploy microservices on EKS**

Separate the application into microservices:

- User service.
- Product service.
- Cart service.
- Order service.
- Payment service.
- Notification service.

Deploy multiple replicas across Availability Zones.

Configure:

- HPA.
- Cluster Autoscaler/Karpenter.
- Resource requests and limits.
- Readiness and liveness probes.

### **Step 4. Introduce asynchronous processing**

Suppose 10,000 customers place orders simultaneously.

If every order request directly triggers inventory updates, payment processing and email notifications synchronously, downstream systems can become overloaded.

Instead, use SQS and EventBridge for suitable asynchronous workflows.

[[e-commerce application architecture on AWS cloud](https://images.openai.com/static-rsc-4/-CaVntrNJmVSyWvXOMcEcrb9JGRKhulPOU1uEx1j90JLCR_0-JQSGcZ8oCx1L3WimNF1FnS1-4wfYnJ_3ArfbGiGVN4NGfIFzrMeehF4HrcByyzQU5Ki4o5dfHO9RJ0ZQpWFQBTwZvZKBRYq4HSIvg8iUO8_H_k84dX_Ihx3Tck?purpose=inline)](https://images.openai.com/static-rsc-4/-CaVntrNJmVSyWvXOMcEcrb9JGRKhulPOU1uEx1j90JLCR_0-JQSGcZ8oCx1L3WimNF1FnS1-4wfYnJ_3ArfbGiGVN4NGfIFzrMeehF4HrcByyzQU5Ki4o5dfHO9RJ0ZQpWFQBTwZvZKBRYq4HSIvg8iUO8_H_k84dX_Ihx3Tck?purpose=inline)

[[linkedin.com](https://www.linkedin.com/pulse/e-commerce-application-architecture-aws-cloud-suvendu-mohanty?utm_source=chatgpt.com)](https://www.linkedin.com/pulse/e-commerce-application-architecture-aws-cloud-suvendu-mohanty?utm_source=chatgpt.com)

Example:

```
Customer
   |
   v
Order Service
   |
   v
SQS Queue
   |
   +------> Payment Service
   |
   +------> Inventory Service
   |
   +------> Notification Service
```

This decouples processing and helps absorb traffic spikes.

### **Step 5. Configure caching**

Use ElastiCache Redis for frequently accessed information.

Examples:

- Product information.
- Session information.
- Frequently accessed catalog data.

Define appropriate cache expiry and invalidation rules.

### **Step 6. Select the database**

Use the database based on application requirements.

| Service          | Purpose                               |
| ---------------- | ------------------------------------- |
| RDS Multi-AZ     | Transactional data                    |
| RDS Read Replica | Read scaling                          |
| DynamoDB         | Suitable key-value/document workloads |
| ElastiCache      | Frequently accessed data              |

### **Step 7. Handle payment and order reliability**

This is extremely important.

Suppose a customer clicks Pay twice because the first request takes too long.

Without proper handling, duplicate payment processing can occur.

Use:

- Idempotency keys.
- Bounded retries.
- Exponential backoff.
- Dead-letter queues.
- Proper transaction boundaries.

### **Step 8. Perform load testing and monitoring**

Use tools such as k6 or JMeter.

Monitor:

- Request rate.
- HTTP 5xx errors.
- p95/p99 latency.
- SQS queue depth.
- Database connections.
- CPU and memory.
- Pod scaling.
- ALB target health.

**Interview answer:**

"I would design the e-commerce platform using Route 53, CloudFront and WAF at the entry layer. Application services would run as stateless microservices on EKS across multiple Availability Zones behind an ALB. I would use HPA and node autoscaling for traffic spikes, SQS for asynchronous processing, Redis for caching, and RDS Multi-AZ for transactional data. I would also implement idempotency, retries and dead-letter queues to make order processing reliable. Finally, I would validate the architecture through load testing and monitoring."

**Follow-up questions:**

1. What happens when SQS messages fail?
2. What is a Dead Letter Queue?
3. How does HPA work?
4. What is the difference between Redis and RDS?
5. How would you handle 50,000 requests per second?

## **Q6. Website is working, but images stored in S3 are not loading. How do you troubleshoot?**

AWS S3 + CloudFront

**Scenario:** Your frontend is accessible, but product images are returning errors.

### **Step 1. Open browser Developer Tools**

Open:

```
F12 → Network → Img
```

Inspect:

- Image URL.
- HTTP status code.
- Response headers.
- Browser console errors.

The status code gives you the first clue.

### **Step 2. If the response is 404**

A 404 generally indicates the object cannot be found at the requested key.

Check:

- Bucket name.
- Object key.
- Folder/prefix.
- Uppercase and lowercase letters.
- URL encoding.

Example:

```
Bucket:
company-images

Correct object:
products/mobile.png

Incorrect object:
Products/Mobile.png
```

S3 object keys are case-sensitive.

### **Step 3. If the response is 403**

Check:

- S3 Block Public Access.
- Bucket policy.
- IAM permissions.
- CloudFront Origin Access Control, if applicable.
- KMS permissions, if the object uses SSE-KMS.

Do not make a private bucket public just to fix the issue.

### **Step 4. Check CloudFront**

If the application uses CloudFront, verify:

- Correct S3 origin.
- Cache behavior.
- Origin Access Control.
- Bucket policy permissions for the distribution.
- Cached error responses.

You may need to invalidate cached objects after fixing the origin or permissions.

### **Step 5. Check CORS**

If browser JavaScript directly accesses S3 from another origin, verify the CORS configuration.

Example:

```
{
  "CORSRules": [
    {
      "AllowedOrigins": [
        "https://example.com"
      ],
      "AllowedMethods": [
        "GET",
        "HEAD"
      ],
      "AllowedHeaders": [
        "*"
      ]
    }
  ]
}
```

Remember: CORS controls browser cross-origin access. It does not grant S3 authorization.

### **Step 6. Check private connectivity**

If the workload accesses S3 privately, verify:

- S3 Gateway VPC Endpoint.
- Route table association.
- Endpoint policy.
- IAM role.
- KMS decrypt permission, if needed.

### **Step 7. Test again**

```
aws s3 ls s3://company-images/products/
```

Then test the image through the intended application path.

**Interview answer:**

"If the website works but S3 images don't load, I first inspect the browser Network tab and identify whether the issue is 403, 404 or CORS-related. For 404, I verify the object key. For 403, I check bucket policies, IAM and CloudFront OAC. I also validate CORS and KMS permissions where applicable. Finally, I test image delivery through the actual application URL."

**Follow-up questions:**

1. What is the difference between S3 bucket policy and IAM policy?
2. What is CloudFront OAC?
3. What is CORS?
4. What is the difference between SSE-S3 and SSE-KMS?
5. How do you host a static website using S3 and CloudFront?

## **Q7. How do you securely manage credentials using AWS Secrets Manager?**

AWS Security + IAM

**Scenario:** Your application needs database username/password, API keys and other credentials. How would you store and retrieve them securely?

### **Step 1. Never hardcode credentials**

Bad practice:

```
DB_PASSWORD = "admin123"
```

Never store credentials in:

- Source code.
- Docker images.
- Git repositories.
- Terraform committed `.tfvars` files.
- Plain-text configuration files.

Instead, use AWS Secrets Manager.

### **Step 2. Create a secret**

Example:

```
aws secretsmanager create-secret \
  --name production/database \
  --secret-string '{"username":"appuser","password":"example-password"}'
```

The example password is illustrative, not a real credential.

### **Step 3. Encrypt secrets using KMS**

Secrets Manager encrypts secrets using AWS KMS.

You can use:

- AWS-managed encryption key.
- Customer-managed KMS key.

A customer-managed key is useful when you need more control over key policies, auditing and separation of duties.

### **Step 4. Configure IAM permissions**

Create a workload IAM role that allows only the required secret to be retrieved.

Example IAM policy:

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue"
      ],
      "Resource": "arn:aws:secretsmanager:ap-south-1:123456789012:secret:production/database-*"
    }
  ]
}
```

Do not use unrestricted `secretsmanager:*` permissions.

### **Step 5. Integrate with EKS**

For Kubernetes workloads, use:

- EKS Pod Identity, or
- IAM Roles for Service Accounts (IRSA).

The application assumes the appropriate workload identity and retrieves the secret.

### **Step 6. Configure rotation**

Enable automatic rotation where supported.

For example, rotate database credentials periodically and make sure the application can refresh its connection safely.

### **Step 7. Enable auditing**

Use CloudTrail to audit secret access.

Never print secret values in application logs or Jenkins logs.

### **Step 8. Test the integration**

Validate:

- Application can retrieve the secret.
- Unauthorized workloads cannot retrieve it.
- Rotation works.
- Application reconnects after rotation.

**Interview answer:**

"I use AWS Secrets Manager to store database credentials and API keys instead of hardcoding them. Secrets are encrypted using KMS, and I configure least-privilege IAM permissions for the required workload. For EKS, I use IRSA or EKS Pod Identity. I also enable secret rotation, CloudTrail auditing and proper monitoring. This ensures credentials remain secure throughout the application lifecycle."

**Follow-up questions:**

1. What is the difference between Secrets Manager and SSM Parameter Store?
2. What is IRSA?
3. How does EKS Pod Identity work?
4. How do you rotate database credentials without downtime?
5. What is a KMS key policy?

## **Q8. How do you secure data stored in Amazon S3?**

AWS Storage Security

**Scenario:** Your company stores customer documents, application logs and backup files in S3. How do you protect the data?

### **Step 1. Block public access**

Enable S3 Block Public Access at account and bucket levels unless there is a reviewed requirement for public access.

This prevents accidental public exposure.

### **Step 2. Enable encryption at rest**

Use:

- SSE-S3 – S3-managed encryption keys.
- SSE-KMS – KMS-managed encryption keys.

Choose SSE-KMS when customer-managed key control and detailed key access management are required.

### **Step 3. Enforce HTTPS**

Use a bucket policy to deny insecure transport.

Example:

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyInsecureTransport",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::company-data",
        "arn:aws:s3:::company-data/*"
      ],
      "Condition": {
        "Bool": {
          "aws:SecureTransport": "false"
        }
      }
    }
  ]
}
```

### **Step 4. Enable versioning**

Versioning helps recover objects after accidental deletion or overwriting.

Example:

```
aws s3api put-bucket-versioning \
  --bucket company-data \
  --versioning-configuration Status=Enabled
```

For immutable retention requirements, consider S3 Object Lock.

### **Step 5. Apply least-privilege access**

Separate permissions for:

- Application read/write access.
- Backup administration.
- Security auditing.
- Bucket administration.

Use IAM and bucket policies together.

### **Step 6. Enable monitoring**

Configure:

- CloudTrail S3 data events for sensitive buckets.
- S3 access logging where appropriate.
- Amazon Macie for sensitive-data discovery.
- CloudWatch alerts for relevant security events.

### **Step 7. Configure lifecycle policies**

Move older objects to appropriate storage classes and expire data according to approved retention policies.

**Interview answer:**

"I secure S3 by enabling Block Public Access, encryption at rest, HTTPS-only access and least-privilege IAM policies. I also enable versioning for recovery, use Object Lock when immutable retention is required, and configure lifecycle policies. For auditing, I use CloudTrail data events and appropriate security monitoring. I periodically verify that data can be recovered and unauthorized access is blocked."

**Follow-up questions:**

1. What is S3 versioning?
2. What is S3 Object Lock?
3. What is the difference between SSE-S3 and SSE-KMS?
4. What happens if someone deletes a versioned S3 object?
5. How do you recover accidentally deleted S3 data?

## **Q9. How do you configure AWS Transit Gateway?**

AWS Networking + Multi-account Architecture

**Scenario:** Your company has 10 AWS VPCs across multiple accounts. Every VPC needs to communicate with shared services and selected application networks.

Instead of creating multiple VPC peering connections, you can use Transit Gateway.

### **Step 1. Understand the architecture**

Example:

```
             AWS Transit Gateway
                     |
       +-------------+-------------+
       |             |             |
      VPC-A         VPC-B         VPC-C
       |             |             |
   Production     Development    Shared Services
```

Transit Gateway acts as a central network hub.

### **Step 2. Plan CIDR ranges**

Before connecting VPCs, verify that their CIDR ranges do not overlap.

For example:

```
VPC-A: 10.0.0.0/16
VPC-B: 10.1.0.0/16
VPC-C: 10.2.0.0/16
```

### **Step 3. Create Transit Gateway**

Create Transit Gateway in a central networking or shared-services account.

Decide:

- DNS support.
- Default route-table association.
- Default route propagation.
- Security and network inspection requirements.

### **Step 4. Share Transit Gateway across accounts**

Use AWS Resource Access Manager (RAM) to share the Transit Gateway with other AWS accounts.

Accept the shared resource where required.

### **Step 5. Create VPC attachments**

Create a Transit Gateway VPC attachment for each participating VPC.

Select appropriate subnets in the required AZs.

Wait until the attachments become available.

### **Step 6. Configure Transit Gateway route tables**

Create separate route tables for different network zones.

For example:

| Route table     | Purpose                           |
| --------------- | --------------------------------- |
| Production      | Production VPC connectivity       |
| Non-production  | Development and testing           |
| Shared services | Central DNS, logging and security |

Configure associations and route propagation carefully to prevent unintended connectivity.

### **Step 7. Update VPC route tables**

Each VPC must have routes directing the relevant remote CIDRs to the Transit Gateway.

Also ensure return routes exist.

### **Step 8. Validate connectivity**

Test:

- Application-to-database connectivity.
- DNS resolution.
- Security group permissions.
- NACLs.
- Network inspection.
- Both forward and return paths.

Review VPC Flow Logs and Transit Gateway monitoring.

**Interview answer:**

"If I have multiple VPCs across AWS accounts, I prefer Transit Gateway as a centralized network hub. First, I validate non-overlapping CIDRs, create the Transit Gateway, share it using AWS RAM and attach the required VPCs. Then I configure separate route tables for production, non-production and shared services. Finally, I update VPC routes and validate connectivity, security rules and return traffic."

**Follow-up questions:**

1. What is the difference between Transit Gateway and VPC Peering?
2. What is AWS RAM?
3. Can Transit Gateway connect VPCs across accounts?
4. What happens if VPC CIDRs overlap?
5. What is Transit Gateway route propagation?

## **Q10. Explain Route 53 DNS records and cross-account application-to-database connectivity.**

Route 53 + Network Architecture

This question has two parts.

### **Part A – Explain different DNS records**

| Record | Purpose                                | Example                              |
| ------ | -------------------------------------- | ------------------------------------ |
| A      | Maps hostname to IPv4                  | example.com → IPv4                   |
| AAAA   | Maps hostname to IPv6                  | example.com → IPv6                   |
| CNAME  | Maps one hostname to another           | app.example.com → target.example.net |
| Alias  | Points to supported AWS resources      | Domain → ALB                         |
| MX     | Mail routing                           | Mail server                          |
| TXT    | Domain verification and email security | SPF/DKIM/DMARC                       |
| NS     | Nameserver delegation                  | DNS servers                          |
| SOA    | Zone authority information             | DNS zone metadata                    |
| PTR    | Reverse DNS                            | IP → hostname                        |
| SRV    | Service location                       | Service hostname and port            |

Important interview point:

A CNAME cannot be used at the DNS zone apex, whereas a Route 53 Alias can point to supported AWS resources at the zone apex.

### **Part B – Connect application and database across AWS accounts**

**Scenario:**

- Account A: Application running on EKS.
- Account B: RDS database.
- Application needs private connectivity to the database.

[[ARHS Spikeseed, your experts in cloud computing services and solutions](https://images.openai.com/static-rsc-4/gxyIQ7Cc_VTIxuJgqnVub1ZJ7q58nFb_qiKQRH8DSMbBjzsTYQcQSv7hbIITiNlWhvcrOQd9iYIzzIWJ4q-26hrrk4mMSVa7qvW9bwn7VRc2WeG_x8dgKI9XLvg8FJmu81OUUA3vMoRqaR3aTsnWMloFxneAnxmBRDWtI60oQxg?purpose=inline)](https://images.openai.com/static-rsc-4/gxyIQ7Cc_VTIxuJgqnVub1ZJ7q58nFb_qiKQRH8DSMbBjzsTYQcQSv7hbIITiNlWhvcrOQd9iYIzzIWJ4q-26hrrk4mMSVa7qvW9bwn7VRc2WeG_x8dgKI9XLvg8FJmu81OUUA3vMoRqaR3aTsnWMloFxneAnxmBRDWtI60oQxg?purpose=inline)

[[blog.spikeseed.cloud](https://blog.spikeseed.cloud/accessing-private-aws-resources/?utm_source=chatgpt.com)](https://blog.spikeseed.cloud/accessing-private-aws-resources/?utm_source=chatgpt.com)

There are three common approaches.

**Approach 1: VPC Peering**

Best for a small number of VPCs requiring direct connectivity.

Steps:

1. Verify non-overlapping CIDRs.
2. Create a VPC peering request from Account A.
3. Accept the request in Account B.
4. Update the route table in Account A.
5. Update the route table in Account B.
6. Allow the application security group to access the database port.
7. Configure DNS resolution as required.
8. Test connectivity.

**Approach 2: Transit Gateway**

Best when multiple VPCs and accounts require centralized connectivity.

Steps:

1. Create a Transit Gateway.
2. Share it through AWS RAM.
3. Create VPC attachments.
4. Configure Transit Gateway route tables.
5. Update VPC routes.
6. Configure security groups and NACLs.
7. Test application-to-database communication.

**Approach 3: AWS PrivateLink**

Best when you want to expose a specific service privately without providing general network connectivity to the entire VPC.

Typically:

- Provider creates an endpoint service behind an internal NLB.
- Consumer creates an interface VPC endpoint.
- Consumer accesses the exposed service through private connectivity.

### **Step 3. Validate database connectivity**

From the application environment:

```
nslookup database.example.internal
```

Test TCP connectivity:

```
nc -zv <database-endpoint> 5432
```

Then test authenticated database access using the appropriate database client.

Remember:

**Network connectivity does not automatically grant database authentication.**

You must configure network access, database credentials and database permissions separately.

**Interview answer:**

"For cross-account application-to-database connectivity, I first check whether the VPC CIDRs overlap. If it's a small setup, I can use VPC Peering and configure routes on both sides. If there are multiple VPCs, I prefer Transit Gateway. If I only need to expose a specific service privately, I consider PrivateLink. Finally, I configure security groups, DNS and database authentication separately, and validate both TCP connectivity and actual database login."

**Follow-up questions:**

1. What is the difference between VPC Peering and Transit Gateway?
2. Is VPC Peering transitive?
3. What is PrivateLink?
4. What is the difference between A, CNAME and Alias records?
5. How do you troubleshoot database connection timeout?

## **Part 1 completed**

10 Cloud & AWS topics covered

The questions and technical approach above follow the Cloud Architecture section of your PDF.&#x20;

Senior_DevOps_SRE_Detailed_Step_by_Step_Interview_Guide(1).pdf



### **Next: Part 2 – Kubernetes & EKS**

These are the next questions in your document:

| No. | Interview question                                           |
| --- | ------------------------------------------------------------ |
| 11  | How do you achieve Kubernetes high availability?             |
| 12  | How do you troubleshoot an OOMKilled pod?                    |
| 13  | How do pods communicate across namespaces?                   |
| 14  | Deployment requires 5 replicas, but only 3 are running. Why? |
| 15  | How do you troubleshoot a failing application on EKS?        |
| 16  | What causes readiness probe failures?                        |
| 17  | How do you troubleshoot high application latency?            |
| 18  | Explain browser-to-pod request flow.                         |
| 19  | How do you upgrade EKS with minimal downtime?                |
| 20  | How do you troubleshoot HTTP 503 after deployment?           |
| 21  | How do you schedule production pods only on C5.xlarge nodes? |
| 22  | Explain GitOps, Argo CD and deployment strategies.           |
| 23  | Four out of 25 microservices fail. Should you roll back all? |
| 24  | Explain multi-cluster security and namespace isolation.      |

I'll use practical `kubectl` commands, Kubernetes YAML, EKS architecture diagrams, troubleshooting scenarios and spoken interview answers.

**Important:** Practise explaining why you execute each command, what output you expect and what action you take next. That is what makes an answer sound like a real production SRE engineer rather than someone who has memorized definitions.


