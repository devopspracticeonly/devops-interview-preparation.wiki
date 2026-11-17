### Complete DevOps Interview Questions with Detailed Answers and Practical Solutions

These questions are particularly valuable because they cover real interview scenarios for experienced DevOps Engineers, AWS Cloud Engineers and SREs.

I'll use your supplied question list as the source and preserve the original questions, including repeated questions where they test slightly different wording.

How I'll structure the answers:

* What the interviewer expects.

* Step-by-step technical solution.

* Practical AWS, Linux, Kubernetes or Terraform commands.

* Real-world architecture and implementation examples.

* A natural interview-ready answer in simple Indian English.

I'll also distinguish between an architecture/design question and a troubleshooting question, because interviewers expect different approaches.

### Section 1. Cloud Architecture, Networking & AWS

### Q1. How would you design a secure cloud network for running a production application?

What the interviewer expects: VPC design, subnet architecture, network security, high availability and controlled internet access.

![Simple, Secure, and Highly Available Web Server AWS Architecture | by Ajie Nofrizan | Medium](https://images.openai.com/static-rsc-4/-DhIvQIU_eikHqv7SuWkM3cntAsenqTkZtG-G_QpF7ZIPgFk_xWBadh9DJfdWccoRWVdPf5YaYPGVBWf8MgH0SJpwk0xAGqnKB_2o0GDsTsriJN-w-L7DQTdZEEAjSsZnNps0W4kyw5w9lleFcMdHY1g_HaWTV0DfGmlSVTQ9Hk-E1xkRKHZ7G01uxkiwRkC?purpose=fullsize)

Step-by-step solution:

Step 1: Create a VPC

* Create a VPC with a suitable CIDR range, such as `10.0.0.0/16`.

* Divide it into public, private application and private database subnets.

* Use at least two Availability Zones for production workloads.

Step 2: Configure public subnets

* Deploy an internet-facing Application Load Balancer.

* Attach an Internet Gateway to the VPC.

* Configure public route tables.

Step 3: Configure private subnets

* Deploy EC2 instances or EKS worker nodes in private subnets.

* Configure NAT Gateway for outbound internet access where required.

* Do not assign public IP addresses to application workloads unnecessarily.

Step 4: Configure database subnets

* Keep RDS or other databases in isolated private subnets.

* Allow database access only from authorized application Security Groups.

Step 5: Implement security

* Use Security Groups and NACLs.

* Use IAM roles instead of hardcoded AWS credentials.

* Encrypt data using AWS KMS.

* Store application secrets in Secrets Manager.

Step 6: Enable monitoring

* Enable VPC Flow Logs.

* Configure CloudWatch monitoring.

* Enable CloudTrail for API activity.

* Use AWS WAF where web application protection is required.

Interview-ready answer:

"In my approach, I create a VPC across multiple Availability Zones with separate public, private application and database subnets. I keep application servers and databases in private subnets and expose the application through an ALB. I configure Security Groups, IAM roles, encryption and VPC Flow Logs. I also enable monitoring through CloudWatch. This way, I achieve security, availability and controlled network access."

### Q2. How would you achieve 99% availability for a customer application?

What the interviewer expects: High availability, redundancy, load balancing, autoscaling and disaster recovery.

Step-by-step solution:

Step 1: Understand availability requirements

First, confirm the required SLA/SLO, RTO and RPO.

For example, 99% availability allows approximately 7 hours and 18 minutes of downtime in a 30-day month.

Step 2: Deploy across multiple AZs

* Use at least two Availability Zones.

* Deploy application instances or EKS worker nodes across them.

* Avoid a single point of failure.

Step 3: Configure load balancing

* Use ALB to distribute traffic.

* Configure target health checks.

* Remove unhealthy targets automatically.

Step 4: Configure autoscaling

* Use EC2 Auto Scaling or Kubernetes HPA.

* Scale workloads based on CPU, memory or application metrics.

* Use Cluster Autoscaler or Karpenter for EKS node capacity where appropriate.

Step 5: Make the database highly available

* Use RDS Multi-AZ where appropriate.

* Configure backups and recovery procedures.

* Consider read replicas for read scaling, where required.

Step 6: Monitoring and alerting

* CloudWatch for AWS resources.

* Prometheus and Grafana for Kubernetes.

* Configure alerts for availability, latency and errors.

Step 7: Disaster recovery

* Define recovery objectives.

* Test backup restoration.

* Prepare a cross-region recovery strategy if required.

Interview-ready answer:

"I would deploy the application across multiple Availability Zones behind an ALB. I would configure health checks, autoscaling and database high availability. I would also implement monitoring, backups and disaster recovery. Finally, I would test failure scenarios to make sure the application continues working even if one component or Availability Zone fails."

### Q3. Suppose you have an e-commerce application and need to make it highly available and scalable. What architecture and steps would you implement?

![Scaling EKS Architecture for 100k RPS with AWS Components | Akshay Shinde posted on the topic | LinkedIn](https://images.openai.com/static-rsc-4/ovMTKGXtFK4PziVh1VHDtunBH5ciYZ8CUOkJIoa2Kq96RbUGr7pYVAFCqcu0VHS9nUJiXBB6zs39Dsj-eLUp9L4zY1IV25qfdQkcrdl9-W4THefCiGfJrnKjNo7Scu_LvSn269_M90MBHszvUuwiEktgtqSSws8nqS3iIwUD-swH_PxIS3glrLizvwpYZpaO?purpose=fullsize)

Step-by-step solution:

Step 1: Understand the application components

An e-commerce application may contain:

* User authentication.

* Product catalogue.

* Shopping cart.

* Order management.

* Payment service.

* Inventory management.

Step 2: Configure the entry point

* Route 53 for DNS.

* CloudFront for content delivery.

* AWS WAF for web security.

* ALB for application traffic distribution.

Step 3: Deploy microservices

* Deploy microservices on EKS.

* Keep worker nodes across multiple AZs.

* Use Kubernetes Services for internal communication.

* Use HPA for pod scaling.

Step 4: Configure databases and caching

* RDS for transactional data.

* ElastiCache Redis for frequently accessed information.

* S3 for product images and static files.

Step 5: Configure asynchronous processing

Use SQS for tasks such as:

* Order notifications.

* Email processing.

* Background inventory updates.

This prevents slow background operations from blocking user requests.

Step 6: Configure CI/CD

* GitHub Actions for pipeline automation.

* SonarQube for code quality.

* Trivy for image vulnerability scanning.

* ECR for Docker image storage.

* ArgoCD for GitOps deployment.

Step 7: Monitoring and scaling

* Prometheus and Grafana for application metrics.

* CloudWatch for AWS metrics.

* Configure alerts for latency, errors and resource utilization.

Interview-ready answer:

"I would design the e-commerce application using microservices on EKS. I would use CloudFront, WAF and ALB for the entry layer, RDS for transactional data, Redis for caching and SQS for asynchronous processing. I would distribute workloads across multiple Availability Zones and configure autoscaling. I would also implement CI/CD, monitoring and disaster recovery."

### Q4. How would you design an application to be highly available and scalable?

This is similar to Q2 and Q3, but here the interviewer wants the general design principles.

Solution:

* Remove single points of failure by using multiple AZs.

* Use load balancing to distribute requests.

* Keep application components stateless wherever possible.

* Configure horizontal scaling based on workload.

* Use database replication, caching and connection pooling.

* Implement monitoring, health checks, automated recovery and backups.

Important concepts:

* Horizontal scaling: Add more application instances.

* Vertical scaling: Increase CPU and memory of an existing instance.

* High availability: Keep the service working despite component failures.

* Fault tolerance: Continue operating despite failures.

* Scalability: Handle increasing workloads.

Interview-ready answer:

"I design applications with multiple availability zones, load balancing and horizontal scaling. I avoid single points of failure, use caching and optimize database access. I also configure monitoring and automated recovery. This way, the application can handle increasing traffic and recover from infrastructure failures."

### Q5. How do you decide whether to deploy an application on EC2 or EKS?

Step-by-step solution:

First, I understand the application's architecture and operational requirements.

| Requirement             | EC2                    | EKS                      |
| ----------------------- | ---------------------- | ------------------------ |
| Simple application      | Suitable               | May be unnecessary       |
| Microservices           | Possible               | Very suitable            |
| Container orchestration | Must manage separately | Kubernetes               |
| Autoscaling             | EC2 Auto Scaling       | HPA and node autoscaling |
| Operational complexity  | Lower initially        | Higher                   |
| Kubernetes expertise    | Not required           | Required                 |

Step 1: Check application architecture

* Monolithic application: EC2 may be sufficient.

* Containerized microservices: EKS may be a better fit.

Step 2: Check scaling requirements

* If scaling requirements are simple, EC2 Auto Scaling may be enough.

* If individual microservices need independent scaling, EKS offers more flexibility.

Step 3: Check operational requirements

Consider deployment frequency, service discovery, rollout strategies and infrastructure complexity.

Step 4: Check cost

EKS involves cluster management costs, worker-node costs and additional operational overhead. Compare the full cost rather than only compute prices.

Step 5: Make a decision

Select the simplest platform that meets the requirements.

Interview-ready answer:

"If the application is simple or monolithic, I would consider EC2 because it is straightforward to manage. If it is a containerized microservices application requiring independent scaling, service discovery and advanced deployment strategies, I would consider EKS. I also evaluate cost, team expertise and operational complexity before deciding."

### Q6. Where would you deploy a web application: EC2, Docker, or Kubernetes?

Important clarification: EC2, Docker and Kubernetes are not exactly alternatives at the same architectural level. EC2 is compute infrastructure, Docker packages and runs containers, and Kubernetes orchestrates containers.

Step-by-step solution:

* For a small application with straightforward requirements, deploy directly on EC2.

* For a portable, consistent runtime, package the application using Docker.

* For multiple containers or microservices requiring orchestration, use Kubernetes.

* For AWS-managed Kubernetes, use EKS.

* Store container images in ECR.

* Select based on scalability, reliability, cost and operational requirements.

Example architecture:

```text
User
  |
  v
AWS ALB
  |
  v
EKS Cluster
  |
  v
Kubernetes Service
  |
  v
Application Pods
  |
  v
Database
```

Interview-ready answer:

"I would not directly compare EC2, Docker and Kubernetes because they serve different purposes. EC2 provides compute, Docker packages the application into containers, and Kubernetes manages those containers. For a simple application, I may use EC2, while for a scalable microservices application, I would prefer Docker with EKS."

### Q7. Have you worked on cloud cost optimization? What activities have you performed?

Step-by-step solution:

I would divide cost optimization into compute, storage, networking and operational areas.

Step 1: Identify expensive resources

Use:

* AWS Cost Explorer.

* Cost and Usage Reports.

* AWS Compute Optimizer.

* Trusted Advisor.

Step 2: Optimize EC2

* Identify underutilized instances.

* Right-size instance types.

* Use Auto Scaling.

* Evaluate Savings Plans or Reserved Instances for predictable workloads.

* Use Spot Instances for suitable fault-tolerant workloads.

Step 3: Optimize EKS

* Configure accurate pod resource requests and limits.

* Use HPA.

* Use Karpenter or Cluster Autoscaler.

* Use Spot node groups for suitable workloads.

* Remove unused worker nodes and resources.

Step 4: Optimize storage

* Identify unattached EBS volumes.

* Remove obsolete snapshots according to retention policies.

* Use appropriate S3 storage classes.

* Configure lifecycle policies.

Step 5: Optimize networking

* Review NAT Gateway data processing costs.

* Avoid unnecessary cross-AZ traffic.

* Use VPC endpoints where they are cost-effective.

Step 6: Monitor continuously

Create monthly cost reports and alerts for unusual spending.

Interview-ready answer:

"I start with Cost Explorer to identify expensive resources. Then I check EC2 utilization, EKS node utilization, unattached EBS volumes and S3 storage. I implement right-sizing, autoscaling, lifecycle policies and suitable Spot Instances. I also monitor costs regularly to ensure optimization does not affect application availability."

Experience caution: Mention only optimization activities you have personally performed; present other measures as recommendations rather than claimed achievements.

### Q8. How would you troubleshoot an unhealthy target group?

Step-by-step troubleshooting:

![AWS Global Load Balancing and High Availability Architecture | Daniel López Azaña Portfolio](https://images.openai.com/static-rsc-4/ga_5dRccSD5mpTg7c2ZM7jzs1D_lJZGzSD2MlcCF62SxHe7q4oAjFaq4NNdujA9VyyvZcwEWragWav6bAm-hWJeNni6lUeUAuL1DizoUcqOfgZ947LQilB8-ue6meO78prYwwa2kOSmpsa2i05h8PP1yTrbVdLnQMkmEXB6J7LMJy-oE5-qF4HhdUgV3lA5G?purpose=fullsize)

Step 1: Check target health

Go to:

AWS Console → EC2 → Target Groups → Targets.

Identify the unhealthy target and its health status reason.

Step 2: Check health check configuration

Verify:

* Health check path.

* Health check port.

* Protocol.

* Timeout.

* Success status codes.

Step 3: Check Security Groups

Ensure the target allows traffic from the ALB Security Group on the application and health-check ports.

Step 4: Check application

Connect to the instance or pod and test:

```bash
curl -v http://localhost:8080/health
```

Step 5: Check application logs

```bash
sudo journalctl -u application -n 100
```

For EKS:

```bash
kubectl logs <pod-name>
kubectl describe pod <pod-name>
```

Step 6: Check networking

Verify:

* Routing.

* NACLs.

* Target port.

* Network interface configuration.

Step 7: Fix and verify

Correct the root cause and wait for health checks to pass.

Interview-ready answer:

"First, I check the target group's health status and reason for failure. Then I verify the health-check path, port, Security Groups and application response. If the target is an EKS pod, I also check pod readiness, Service endpoints and application logs. After fixing the issue, I verify that the target becomes healthy."

### Q9. How would you secure data stored in an S3 bucket?

Step-by-step solution:

* Enable S3 Block Public Access at the account and bucket levels unless public access is explicitly required.

* Disable ACL-based access where possible and use bucket policies.

* Enable encryption using SSE-S3 or SSE-KMS, depending on requirements.

* Use IAM roles and least-privilege permissions.

* Enable bucket versioning for recovery.

* Configure access logging, CloudTrail data events where needed, and monitoring.

* Use TLS for data in transit.

* Apply lifecycle policies and retention controls.

Example bucket policy concept:

Deny requests that do not use HTTPS:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::my-secure-bucket",
        "arn:aws:s3:::my-secure-bucket/*"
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

Interview-ready answer:

"I secure S3 using Block Public Access, bucket policies, IAM least privilege and encryption. I enable versioning and appropriate logging. I also enforce HTTPS and regularly review access permissions."

### Q10. How do you secure credentials stored in AWS Secrets Manager?

Step-by-step solution:

* Store passwords, API keys and database credentials in Secrets Manager rather than source code.

* Encrypt secrets using AWS KMS.

* Create IAM policies allowing only authorized workloads to access specific secrets.

* Retrieve secrets dynamically through the AWS SDK or supported Kubernetes integrations.

* Configure automatic rotation where supported.

* Monitor secret access through CloudTrail.

* Avoid printing secret values in application and pipeline logs.

Example AWS CLI:

```bash
aws secretsmanager get-secret-value \
  --secret-id prod/database
```

For EKS, workloads can access secrets using IAM roles through IRSA or EKS Pod Identity and a supported secret integration.

Interview-ready answer:

"I never hardcode credentials in GitHub or application code. I store them in Secrets Manager, encrypt them using KMS and grant access through IAM roles. I also configure rotation and monitor access using CloudTrail."

### Q11. What are the different record types available in Route 53?

Answer:

Route 53 supports several DNS record types.

| Record | Purpose                                         |
| ------ | ----------------------------------------------- |
| A      | Maps domain to IPv4 address                     |
| AAAA   | Maps domain to IPv6 address                     |
| CNAME  | Maps one DNS name to another                    |
| MX     | Mail server records                             |
| TXT    | Verification and text information               |
| NS     | Name server records                             |
| SOA    | DNS zone authority information                  |
| SRV    | Service location records                        |
| PTR    | Reverse DNS records                             |
| CAA    | Specifies permitted certificate authorities     |
| Alias  | AWS-specific routing to supported AWS resources |

Step-by-step example:

Suppose our application is hosted behind an ALB.

* Open Route 53.

* Select the hosted zone.

* Create an A record.

* Enable Alias.

* Select the ALB as the destination.

* Save and verify DNS resolution.

Command:

```bash
nslookup example.com
```

Or:

```bash
dig example.com
```

Important interview point: Alias is an AWS Route 53-specific feature, not a standard DNS record type. CNAME generally cannot be used at the zone apex.

### Q12. An application is in AWS Account A, while the database is in Account B. How would you establish communication between them?

![Visualize and diagnose network reachability across AWS accounts using Reachability Analyzer | Networking & Content Delivery](https://images.openai.com/static-rsc-4/XVuJmlM5ZA0aGleYl2l1YfvcMH9y51Ai2cv3VnnTWvQb-PqywHyy53wGUynGagQVpztfF0Wzr2F8ePavRsybCUICWmQs1Lu1hogJBWVO0zmi8h4Lu1Qclmuz7_9oL0GXzcnplRhXHOwQwoc4tgQuBCWtxXQxQno7NbVlPbHRwSsAyA_ArY9-UMbuXpPL39F-?purpose=fullsize)

Step-by-step solution:

Step 1: Check VPC CIDR ranges

Confirm that the VPC CIDR ranges do not overlap if using VPC Peering or Transit Gateway routing.

Step 2: Select connectivity method

Depending on architecture:

* VPC Peering for a straightforward connection between two VPCs.

* Transit Gateway for multiple VPCs and centralized connectivity.

* PrivateLink for private access to a supported service without general network-level connectivity.

Step 3: Establish connectivity

For VPC Peering:

* Create a peering connection.

* Accept it in the other account.

* Update route tables in both VPCs.

Step 4: Configure Security Groups

Allow database traffic only from the application-side network or authorized security identity.

Step 5: Configure database access

Create the appropriate database user and grant minimum required permissions.

Step 6: Test connectivity

```bash
nc -vz <database-private-ip> 5432
```

For MySQL, use port 3306; for PostgreSQL, use 5432.

Step 7: Verify the application connection

Check application logs and database connection status.

Interview-ready answer:

"I first check the VPC CIDR ranges and select an appropriate connectivity method. For a simple two-VPC setup, I can use VPC Peering, while for multiple accounts and VPCs, I prefer Transit Gateway. I configure routing, Security Groups and database permissions, then test connectivity using netcat and the application."

### Q13. How would you configure an AWS Transit Gateway?

What the interviewer expects: Multi-VPC connectivity, centralized networking, route tables and account-level networking.

![Field Notes: How to Scale Your Networks on Amazon Web Services | AWS Architecture Blog](https://images.openai.com/static-rsc-4/ftB1bIaJtoi4C2-pJvwQ7alUZcdL3sliTFhbpu2cgvjJ0pNKWN_FD4KqcffU9Qy6Y2PYARslDcfVUU147VpBGogdhEWF9GTp8Bb2YKon3DN7wvf2AzX4p0OH4RpgRkwmlDYf3T4iQHTxg5-1agKC343U8uOn7SYNnk0wbxkdrYvr6wUG_5EqQJTZMRu3gjKQ?purpose=fullsize)

Step-by-step solution:

Step 1: Create Transit Gateway

* Open AWS VPC Console.

* Select Transit Gateways.

* Create a Transit Gateway.

* Configure ASN, DNS support and default route table association as required.

Step 2: Attach VPCs

Create Transit Gateway attachments for each VPC.

For example:

* Development VPC.

* Staging VPC.

* Production VPC.

* Shared services VPC.

Step 3: Update VPC route tables

Add routes pointing to the Transit Gateway.

Example:

```text
Destination: 10.20.0.0/16
Target: Transit Gateway
```

Step 4: Configure Transit Gateway route tables

* Associate VPC attachments with appropriate route tables.

* Configure propagation or static routes.

* Control which VPCs can communicate.

Step 5: Configure security

Update Security Groups and NACLs to permit only required traffic.

Step 6: Test connectivity

```bash
ping <destination-private-ip>
nc -vz <destination-private-ip> 8080
```

Step 7: Monitor

Use VPC Flow Logs and Transit Gateway monitoring metrics.

Interview-ready answer:

"Transit Gateway works as a central networking hub. I create the Transit Gateway, attach the required VPCs, update their route tables and configure Transit Gateway route tables. I also implement security restrictions and test communication between the VPCs."

### Q14. How would you troubleshoot an application where the website works but images stored in S3 are not loading?

What the interviewer expects: Browser debugging, S3 permissions, CORS, DNS, object URLs and CloudFront.

Step-by-step troubleshooting:

Step 1: Check browser developer tools

Open browser → Developer Tools → Network.

Check the image request and HTTP status:

* 403: Access denied.

* 404: Object not found.

* CORS error: Cross-origin restriction.

* 5xx: Service or upstream issue.

Step 2: Check S3 object

```bash
aws s3api head-object \
  --bucket my-bucket \
  --key images/product.png
```

Confirm the object exists.

Step 3: Check bucket permissions

* S3 Block Public Access.

* Bucket policy.

* IAM permissions.

* Object ownership and access configuration.

Step 4: Check image URL

Make sure the application uses the correct S3 object URL or CloudFront URL.

Step 5: Check CORS

If the browser is requesting images from a different origin, check the S3 CORS configuration.

Step 6: Check CloudFront

If CloudFront is used:

* Check origin configuration.

* Check Origin Access Control.

* Check cache behavior.

* Invalidate stale cached objects if necessary.

Step 7: Verify

Open the image URL directly and test it through the application.

Interview-ready answer:

"First, I check the browser Network tab to identify whether the image request is failing with 403, 404 or a CORS error. Then I verify the S3 object, bucket permissions, IAM access and URL. If CloudFront is involved, I check Origin Access Control and cache configuration. After fixing the issue, I verify image loading from the application."

### Q15. Your web application works, but images stored in S3 are not loading. The application is in a private network. How would you troubleshoot?

This question is slightly different from Q14 because it specifically tests private networking.

![Amazon S3 - DEV Community](https://images.openai.com/static-rsc-4/T74mPuFmR4MR4kxjIQCl36-67h3N4DuSmNH5X3SyeTDZSVDObk_HigGKS6NUjXlAxAVMf5p3wlYA42rvY3B5UHBjWClUz77CGJ92dMe0T0cRdJ0lySUaAVdzosGxxHuzn973gv_r7bh-STPXZpxyA-_tVVWTTqMVm7IYaOs95ZMgpuzv1IYlRg1dLsADChw8?purpose=fullsize)

Step-by-step solution:

Step 1: Understand the architecture

Determine whether:

* The application server accesses S3 directly.

* The browser accesses S3 directly.

* CloudFront serves images.

* An application backend proxies image requests.

This distinction is important.

Step 2: Check S3 connectivity

If the application backend is in a private subnet, verify whether it has S3 connectivity.

Step 3: Configure S3 VPC Endpoint

For private application access to S3, configure a Gateway VPC Endpoint where appropriate.

* Go to VPC → Endpoints.

* Create an endpoint for S3.

* Select the VPC.

* Associate the relevant private route tables.

Step 4: Check IAM permissions

The application role should have the required permissions, such as:

```json
{
  "Effect": "Allow",
  "Action": [
    "s3:GetObject"
  ],
  "Resource": "arn:aws:s3:::my-bucket/images/*"
}
```

Step 5: Check bucket policy

Verify that the bucket policy allows access through the configured VPC endpoint if endpoint restrictions are applied.

Step 6: Test connectivity

```bash
aws s3 ls s3://my-bucket/images/
```

```bash
aws s3api get-object \
  --bucket my-bucket \
  --key images/product.png \
  /tmp/product.png
```

Step 7: Verify browser access

If the browser directly accesses S3, remember that the browser is not automatically using the application's private VPC endpoint. Use an appropriate CloudFront distribution or application-mediated access design.

Interview-ready answer:

"First, I identify whether the backend or browser is accessing S3. If the backend runs in a private subnet, I check the route table and configure an S3 Gateway VPC Endpoint where required. Then I verify IAM role permissions, bucket policy and object access. If images are accessed directly by users, I would consider CloudFront with a private S3 origin using Origin Access Control."

### Q16. What security best practices do you follow in AWS and Jenkins?

Step-by-step solution:

AWS security:

* Follow least-privilege IAM permissions.

* Use IAM roles and OIDC instead of long-lived access keys wherever possible.

* Encrypt data using KMS.

* Store secrets in Secrets Manager.

* Restrict network access using Security Groups and NACLs.

* Enable CloudTrail and CloudWatch monitoring.

* Enable S3 Block Public Access.

* Regularly review IAM policies and unused resources.

Jenkins security:

* Enable authentication and role-based authorization.

* Restrict Jenkins administrative access.

* Store credentials in Jenkins Credentials Store.

* Avoid printing passwords or tokens in logs.

* Keep Jenkins and plugins patched.

* Use isolated agents and secure communication.

* Restrict access to production deployment jobs.

* Scan application code and Docker images.

Interview-ready answer:

"In AWS, I follow least privilege, IAM roles, encryption and network restrictions. In Jenkins, I secure credentials, configure role-based access, isolate agents and regularly update plugins. I also integrate SonarQube and Trivy into CI/CD to identify code and image vulnerabilities."

### Section 2. Kubernetes & Amazon EKS

### Q17. What Kubernetes mechanisms would you use to achieve high availability?

![Introducing PodTopologySpread | Kubernetes](https://images.openai.com/static-rsc-4/bP__7isGRPVooLt6AB_qKOgZy7LN0FETaYFXc5_nsTAQ1e6Ag-q9epGBTFzoQc4Oh08aC5Kq7TNK1TBAL7urtzCXZxUNlebUwXAOdkXynRISI1MKoZ_6FgMhu2S_GFRg2Ipu5TXUVguB2mC8reYOTh9bgPDMGZFvTQzWBtzxb8YXOAt6fUFu3ckMzuoGgSJa?purpose=fullsize)

Step-by-step solution:

Step 1: Run multiple replicas

Use Deployment replicas.

```yaml
spec:
  replicas: 3
```

Step 2: Distribute pods across nodes

Use pod anti-affinity or topology spread constraints.

This prevents all replicas from running on one worker node or in one AZ.

Step 3: Configure health probes

* Readiness probe: Controls traffic eligibility.

* Liveness probe: Detects unhealthy containers.

* Startup probe: Protects slow-starting applications.

Step 4: Configure autoscaling

Use HPA to increase or decrease pod replicas based on workload.

Step 5: Configure node availability

Use multiple worker nodes across Availability Zones.

Use Cluster Autoscaler or Karpenter where appropriate.

Step 6: Configure disruption protection

Use PodDisruptionBudgets to maintain minimum available replicas during voluntary disruptions.

Step 7: Verify

```bash
kubectl get pods -o wide
kubectl get nodes
kubectl get pdb
```

Interview-ready answer:

"I achieve Kubernetes high availability using multiple pod replicas, node distribution and multi-AZ worker nodes. I configure readiness and liveness probes, HPA and PodDisruptionBudgets. I also use topology spread constraints to avoid placing all replicas on the same node or AZ."

### Q18. How can pods in different Kubernetes namespaces communicate?

Answer:

By default, Kubernetes permits pod-to-pod communication across namespaces unless network policies or other network controls restrict it.

Step 1: Understand DNS

Kubernetes provides DNS-based service discovery.

The full service DNS name is:

```text
service-name.namespace.svc.cluster.local
```

Step 2: Create a Service

Suppose we have:

* Frontend namespace.

* Backend namespace.

The backend Service is called `backend-service`.

Step 3: Access the Service

From the frontend pod:

```bash
curl http://backend-service.backend.svc.cluster.local:8080
```

Step 4: Verify DNS

```bash
nslookup backend-service.backend.svc.cluster.local
```

Step 5: Check network policies

If communication fails, inspect NetworkPolicies and the cluster networking implementation.

```bash
kubectl get networkpolicy -A
```

Interview-ready answer:

"Pods in different namespaces can communicate using Kubernetes Service DNS. For example, a frontend pod can access `backend-service.backend.svc.cluster.local`. I also check NetworkPolicies because they can restrict cross-namespace communication."

### Q19. What happens if a Deployment requires 5 replicas but only 3 pods are running?

Answer:

Kubernetes continuously tries to maintain the desired state.

Step 1: Understand desired state

The Deployment requires five replicas:

```yaml
spec:
  replicas: 5
```

Step 2: Check actual state

```bash
kubectl get deployment
kubectl get pods
```

If only three pods are running, Kubernetes identifies the difference.

Step 3: ReplicaSet takes action

The ReplicaSet controller attempts to create two additional pods.

Step 4: Check why pods are not starting

```bash
kubectl describe pod <pod-name>
kubectl get events --sort-by=.lastTimestamp
```

Possible reasons:

* Insufficient CPU or memory.

* Node selector mismatch.

* Taints and tolerations.

* Image pull failure.

* Resource quota limits.

* Storage provisioning failure.

Step 5: Resolve

Correct the scheduling, image, resource or storage issue.

Step 6: Verify

```bash
kubectl get pods -w
```

Interview-ready answer:

"If the Deployment requires five replicas but only three are running, the ReplicaSet controller tries to create two additional pods. If they are not starting, I check pod events, node capacity, resource requests, image availability and scheduling constraints."

### Q20. How would you restrict communication between multiple Kubernetes namespaces?

Answer:

I would use Kubernetes NetworkPolicies with a compatible CNI that enforces them.

Step 1: Identify namespaces

```bash
kubectl get namespaces
```

Example:

* frontend

* backend

* database

Step 2: Apply default-deny policy

Example:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
  namespace: backend
spec:
  podSelector: {}
  policyTypes:
    - Ingress
```

This denies ingress traffic to selected pods in the backend namespace unless explicitly allowed by another applicable policy.

Step 3: Allow frontend traffic

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend
  namespace: backend
spec:
  podSelector:
    matchLabels:
      app: backend
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: frontend
      ports:
        - protocol: TCP
          port: 8080
  policyTypes:
    - Ingress
```

Step 4: Apply policies

```bash
kubectl apply -f network-policy.yaml
```

Step 5: Test

Try accessing the backend from authorized and unauthorized namespaces.

Interview-ready answer:

"I use NetworkPolicies to control pod communication. I generally start with a default-deny policy and then explicitly allow required traffic from trusted namespaces. I also verify that the cluster networking plugin supports NetworkPolicy enforcement."

### Q21. Suppose an application deployed on EKS is failing. How would you troubleshoot the issue?

Step-by-step troubleshooting:

Step 1: Check application pods

```bash
kubectl get pods -n production
```

Check whether pods are Running, Pending, Error or CrashLoopBackOff.

Step 2: Describe the pod

```bash
kubectl describe pod <pod-name> -n production
```

Check events, container status and probe failures.

Step 3: Check application logs

```bash
kubectl logs <pod-name> -n production
```

If the container restarted:

```bash
kubectl logs <pod-name> --previous
```

Step 4: Check resources

```bash
kubectl top pods -n production
kubectl top nodes
```

Check CPU, memory and node capacity.

Step 5: Check Service and Ingress

```bash
kubectl get svc,ingress -n production
kubectl get endpoints -n production
```

Step 6: Check dependencies

Verify:

* Database connectivity.

* Secrets and ConfigMaps.

* DNS.

* NetworkPolicies.

* External API connectivity.

Step 7: Check AWS infrastructure

Investigate ALB target health, EKS node status, IAM permissions and VPC connectivity.

Step 8: Fix and verify

Apply the fix, verify pod readiness and test the application endpoint.

Interview-ready answer:

"First, I check the pod status and events. Then I inspect application logs, resource utilization, Services and Ingress. If Kubernetes looks healthy, I check AWS networking, ALB health, IAM and application dependencies. After identifying the root cause, I fix it and verify the application endpoint."

### Q22. Suppose the application is running, but users are experiencing high latency. How would you troubleshoot it?

Step 1: Identify where latency occurs

Check whether latency is:

* At the load balancer.

* At the application.

* Between microservices.

* At the database.

* In an external API.

Step 2: Check ALB metrics

Review:

* TargetResponseTime.

* RequestCount.

* HTTPCode_Target_5XX_Count.

* HTTPCode_ELB_5XX_Count.

Step 3: Check Kubernetes resources

```bash
kubectl top pods
kubectl top nodes
```

Look for CPU throttling, memory pressure and overloaded nodes.

Step 4: Check application logs and tracing

Identify slow API requests and downstream dependency latency.

Use distributed tracing if available.

Step 5: Check database

Investigate:

* Slow queries.

* Connection pool exhaustion.

* Locks.

* Database CPU and storage performance.

Step 6: Check network

Look for DNS delays, packet drops and cross-AZ or external network latency.

Step 7: Resolve and verify

Optimize slow queries, fix resource bottlenecks, scale the affected service or adjust caching.

Interview-ready answer:

"First, I identify which layer is causing the latency using ALB metrics and application monitoring. Then I check pod CPU and memory, application logs, database queries and downstream services. Once I identify the bottleneck, I optimize or scale the affected component and monitor response time again."

### Q23. In which scenarios can a readiness probe fail?

Answer:

Readiness probe fails when Kubernetes cannot confirm that the application is ready to accept traffic.

Common scenarios:

* Application startup is not complete.

* Health endpoint returns HTTP 500.

* Incorrect probe path or port.

* Application cannot connect to a required dependency.

* High CPU or memory pressure makes the health endpoint slow.

* Incorrect timeout or probe configuration.

* Application is temporarily overloaded.

Troubleshooting:

```bash
kubectl describe pod <pod-name>
```

Check readiness probe events.

Test the endpoint:

```bash
kubectl exec -it <pod-name> -- \
curl -v localhost:8080/health
```

Review probe configuration:

```bash
kubectl get deployment <name> -o yaml
```

Interview-ready answer:

"Readiness can fail if the application is still starting, its health endpoint is returning errors, or it cannot access required dependencies. I check pod events, application logs and the health endpoint. Then I correct the application or probe configuration and verify that the pod becomes Ready."

### Q24. A Kubernetes pod is getting OOMKilled. How would you troubleshoot it?

Step 1: Check pod status

```bash
kubectl get pods
```

Step 2: Describe the pod

```bash
kubectl describe pod <pod-name>
```

Look for:

```text
Reason: OOMKilled
Exit Code: 137
```

Step 3: Check memory usage

```bash
kubectl top pod <pod-name>
```

Step 4: Check memory limits

```bash
kubectl get deployment <deployment-name> -o yaml
```

Example:

```yaml
resources:
  requests:
    memory: "256Mi"
  limits:
    memory: "512Mi"
```

Step 5: Identify the root cause

Check:

* Application memory leaks.

* Sudden traffic spikes.

* JVM heap settings, if applicable.

* Incorrect memory limits.

* Memory usage of sidecar containers.

Step 6: Resolve

Optimize the application, fix leaks, adjust resource limits based on measured usage or scale workloads.

Step 7: Verify

```bash
kubectl get pods
kubectl top pods
```

### Q25. A Kubernetes application returns HTTP 401 or 403. How do you troubleshoot it?

Important difference:

* HTTP 401: Authentication is missing or invalid.

* HTTP 403: The request is understood, but access is forbidden.

Step 1: Check the response source

Determine whether the error comes from:

* ALB or another gateway.

* Ingress.

* Application.

* Authentication service.

Step 2: Check authentication

For 401:

* Verify JWT token.

* Check token expiry.

* Check authorization header.

* Check authentication configuration.

Step 3: Check permissions

For 403:

* Check user roles.

* Check RBAC policies.

* Check application authorization.

* Check WAF or gateway restrictions.

Step 4: Check application logs

```bash
kubectl logs <pod-name>
```

Step 5: Check Ingress and ALB rules

```bash
kubectl describe ingress <ingress-name>
```

Step 6: Test

```bash
curl -v https://application.example.com/api
```

Step 7: Fix and verify

Correct the authentication token, permission policy or routing rule based on the actual error source.

Interview-ready answer:

"First, I identify which component is returning the 401 or 403. For 401, I check authentication and token validity. For 403, I check user permissions, RBAC and authorization rules. I also review application and gateway logs before making changes."

### Q26. Suppose you start getting HTTP 503 errors after a deployment. How would you troubleshoot the issue?

Step 1: Check deployment status

```bash
kubectl rollout status deployment/<deployment-name>
kubectl get pods
```

Step 2: Check new pod logs

```bash
kubectl logs <pod-name>
```

Step 3: Check readiness probes

```bash
kubectl describe pod <pod-name>
```

Verify whether new pods are ready to receive traffic.

Step 4: Check Service endpoints

```bash
kubectl get endpoints <service-name>
```

If no ready endpoints exist, the Service cannot route traffic to ready pods.

Step 5: Check ALB target health

Check whether the new targets are healthy and whether target registration is working.

Step 6: Check deployment configuration

Look for:

* Incorrect image version.

* Missing environment variables.

* Wrong container port.

* Incorrect Service selectors.

* Configuration or secret changes.

Step 7: Roll back if necessary

If the new deployment is causing production impact:

```bash
kubectl rollout undo deployment/<deployment-name>
```

Step 8: Verify

```bash
kubectl rollout status deployment/<deployment-name>
kubectl get pods
```

Test the application endpoint.

Interview-ready answer:

"First, I check whether the issue started after the new deployment. Then I check pod status, application logs, readiness probes, Service endpoints and ALB target health. If the new version is causing the issue and the previous version is known to be stable, I roll back and verify application availability."

### Q27. How would you schedule production Pods only on C5.xlarge worker nodes?

What the interviewer expects: Node labels, node selectors, affinity and taints.

Step 1: Identify C5.xlarge nodes

```bash
kubectl get nodes -L node.kubernetes.io/instance-type
```

Step 2: Label the appropriate nodes

```bash
kubectl label nodes <node-name> \
workload=production
```

Repeat for all C5.xlarge nodes.

Step 3: Configure nodeSelector

In the production Deployment:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: production-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: production-app
  template:
    metadata:
      labels:
        app: production-app
    spec:
      nodeSelector:
        workload: production
      containers:
        - name: app
          image: nginx:latest
```

Step 4: Verify scheduling

```bash
kubectl get pods -o wide
```

Step 5: Apply stronger isolation if required

Use taints and tolerations to prevent other workloads from using those dedicated nodes.

Important: A node label does not verify the underlying instance type. Apply the label only after verifying the EC2 instance type. For a production-grade design, use required node affinity against the actual instance-type label, or use dedicated node groups with controlled labels.

Interview-ready answer:

"I would identify the C5.xlarge worker nodes, label them and configure nodeSelector or node affinity in the production Deployment. If I need strict workload isolation, I would also use taints and tolerations. Then I verify pod placement using `kubectl get pods -o wide`."

### Q28. How would you upgrade an EKS cluster from one Kubernetes version to another?

Step-by-step solution:

![EKS managed Node Groups — what are they and how they work?](https://images.openai.com/static-rsc-4/ZnNPPuG_QnxlB21I-am7yGIXAoLgnR0caeUv4OdGDblx3CytarBCOUt2dR8IJJxDZ072LhnEsZPE7LcXzs3KfzXs9qVBKHkOS7YNQHIpSkdeR8S6f9WNyHcRSVOoI3ZmJ05GeB77RelIn3a6iTrUKd5xqgXU7ZzagXyTIaIAjJFpi8C95uqPZUvuNOx61EaW?purpose=fullsize)

Step 1: Check current version

```bash
aws eks describe-cluster \
  --name production-cluster \
  --query 'cluster.version'
```

Step 2: Check compatibility

Review:

* Kubernetes deprecated APIs.

* EKS add-on compatibility.

* AWS Load Balancer Controller.

* CoreDNS.

* VPC CNI.

* kube-proxy.

* Helm charts and CRDs.

Step 3: Backup important configuration

Back up required Kubernetes manifests and confirm application data backups.

Step 4: Upgrade control plane

Upgrade EKS control plane to the next supported minor version.

For example:

```text
1.31 → 1.32
```

Avoid skipping unsupported intermediate versions.

Step 5: Upgrade EKS add-ons

Upgrade compatible add-ons such as:

* VPC CNI.

* CoreDNS.

* kube-proxy.

* EBS CSI Driver.

Step 6: Upgrade worker nodes

Upgrade managed node groups using a controlled rollout or a new node group.

Step 7: Validate

```bash
kubectl get nodes
kubectl get pods -A
kubectl get events -A
```

Step 8: Application testing

Test application endpoints, ingress, DNS, storage and autoscaling.

Interview-ready answer:

"I first check Kubernetes API compatibility and EKS add-on versions. Then I upgrade the control plane, upgrade compatible add-ons and finally upgrade worker nodes using a controlled rollout. After that, I validate nodes, pods, networking and application availability."

### Q29. How would you upgrade an EKS cluster while maintaining high availability?

Answer:

I would use a rolling or blue-green node-group upgrade strategy, depending on the application's criticality.

Step 1: Check cluster health

```bash
kubectl get nodes
kubectl get pods -A
```

Step 2: Verify replicas

Ensure applications have sufficient replicas across multiple nodes and AZs.

Step 3: Configure PodDisruptionBudgets

Example:

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: app-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: myapp
```

Step 4: Upgrade control plane

Perform the supported EKS control-plane upgrade.

Step 5: Create new node group

Create a new managed node group using the required Kubernetes-compatible AMI and version.

Step 6: Migrate workloads

Drain old nodes gradually:

```bash
kubectl drain <node-name> \
  --ignore-daemonsets
```

Check for PodDisruptionBudget restrictions and workload scheduling before proceeding.

Step 7: Remove old nodes

After all workloads are healthy on the new node group, remove the old group.

Step 8: Verify

```bash
kubectl get nodes
kubectl get pods -A
kubectl get pdb -A
```

Interview-ready answer:

"I prefer a rolling or blue-green node-group upgrade. I maintain multiple replicas, configure PodDisruptionBudgets and distribute workloads across AZs. I create a new node group, migrate pods gradually and remove old nodes only after validating application health."

### Q30. How would you upgrade an EKS cluster with minimal or zero downtime?

Answer:

I would use a blue-green node-group migration strategy with careful application-level availability controls.

Step 1: Validate current environment

Check cluster health, application replicas and node capacity.

Step 2: Upgrade control plane

Perform the supported control-plane upgrade after checking compatibility.

Step 3: Create a new node group

Provision a new node group with the required version and compatible instance types.

Step 4: Prepare capacity

Ensure the new group has enough resources for workloads.

Step 5: Migrate applications

Cordon and drain old nodes one by one:

```bash
kubectl cordon <old-node>
kubectl drain <old-node> --ignore-daemonsets
```

Step 6: Validate application health

Check:

* Pod readiness.

* ALB target health.

* Application response time.

* Error rates.

Step 7: Remove old node group

Only after all workloads have migrated successfully.

Step 8: Final testing

Run application smoke tests and monitor production traffic.

Important: Zero downtime cannot be guaranteed merely by using a blue-green node-group upgrade. Applications must support graceful termination, have enough healthy replicas and maintain compatible dependencies and persistent storage.

### Q31. You have worked with 20+ EKS clusters across multiple AWS accounts. How do you manage authentication and security?

What the interviewer expects: Multi-account governance, centralized access, IAM, Kubernetes RBAC and audit logging.

Step 1: Centralized identity

Use AWS IAM Identity Center or an approved federation solution for engineer access.

Step 2: Configure cross-account access

Use dedicated IAM roles in each AWS account.

Avoid sharing static access keys.

Step 3: Configure EKS authentication

Use EKS access entries and associated access policies, or supported Kubernetes groups mapped to RBAC.

Step 4: Configure Kubernetes RBAC

Provide permissions based on responsibilities:

* Platform team: Cluster administration.

* DevOps team: Deployment and operational access.

* Developers: Namespace-level access.

* Read-only users: Monitoring and inspection.

Step 5: Configure security

* Private cluster endpoints where required.

* Restricted control-plane access.

* Encryption of Kubernetes secrets using appropriate KMS configuration.

* Secrets Manager integration.

* Network policies.

Step 6: Audit and monitoring

Use:

* CloudTrail.

* EKS control-plane audit logs.

* CloudWatch.

* AWS Config where appropriate.

Step 7: Standardize management

Use Terraform and controlled GitOps configuration to maintain consistent settings across clusters.

Interview-ready answer:

"For multiple EKS clusters, I use centralized identity and cross-account IAM roles. I configure EKS access entries, Kubernetes RBAC and namespace-level permissions. I also enable audit logging, restrict API endpoint access and use Terraform to standardize cluster configurations."

If you haven't personally managed 20+ clusters, explain this as your proposed architecture rather than claiming that experience.

### Q32. Can you explain how a request flows from a browser to the pod where the application is running?

![Why mTLS Between CloudFront and ALB Is a Production Architecture Requirement (Not an Optional Feature)](https://images.openai.com/static-rsc-4/zix46q5JF_BRioMs8u81U4alYYUvOz78PWzlW8QqimdInZCraVU7XaQA1cVGASXE9wqAKczIsj3Lym9I515J44DMyeA75a1LhO4Q5paBT31Bpjb8nO1y_2vDvKSEvrkC9wRpMry66LESfrl8Xg6ZP8hsrGpWg3EEFT4RDPHuOxzY4pCXSSPfZ3B4VnjALs-J?purpose=fullsize)

Step-by-step request flow:

Step 1: Browser request

The user enters:

```text
https://app.example.com
```

Step 2: DNS resolution

Route 53 resolves the domain to the configured endpoint, such as CloudFront or ALB.

Step 3: CDN and security

If configured, CloudFront serves cached content and AWS WAF inspects requests.

Step 4: Application Load Balancer

The request reaches the ALB listener and is matched against listener rules.

Step 5: Target group

ALB forwards traffic to the configured targets.

With AWS Load Balancer Controller, the targets can be IPs representing Kubernetes pods or instances, depending on the target type.

Step 6: Kubernetes Service

In an instance-target setup, traffic typically reaches a NodePort and then the selected pod. In an IP-target setup, traffic can go directly to the pod IP.

Step 7: Application pod

The container receives the request and processes it.

Step 8: Response

The response returns through the network path to the browser.

Interview-ready answer:

"When a user accesses the application, Route 53 resolves the domain. The request reaches CloudFront or ALB, depending on the architecture. ALB listener rules forward traffic to a target group. From there, traffic reaches the Kubernetes pod through either an instance-target or IP-target configuration. The application processes the request and returns the response."

### Section 3. Docker & Containerization

### Q33. What kind of Dockerfiles have you developed?

Answer:

For an experienced DevOps Engineer, I would explain Dockerfiles for applications such as Java, Node.js and Python, based on actual project exposure.

Examples:

* Node.js application Dockerfile.

* Java Spring Boot application Dockerfile.

* Python application Dockerfile.

* Multi-stage Dockerfile.

* Dockerfile with non-root user.

* Dockerfile with optimized image layers.

Example: Node.js Dockerfile

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY . .

USER node

EXPOSE 3000

CMD ["node", "server.js"]
```

Step-by-step explanation:

* `FROM`: Selects the base image.

* `WORKDIR`: Sets the working directory.

* `COPY`: Copies dependency files.

* `RUN`: Installs dependencies.

* `COPY . .`: Copies application source.

* `USER`: Runs the application as a non-root user.

* `EXPOSE`: Documents the application port.

* `CMD`: Starts the application.

Interview-ready answer:

"I have worked with Dockerfile concepts for containerizing applications. I generally use a suitable base image, set the working directory, install dependencies, copy the application code and configure the startup command. I also follow best practices such as multi-stage builds, non-root users and smaller base images."

### Q34. What are the basic steps to containerize an application?

Step 1: Understand the application

Identify:

* Programming language.

* Runtime version.

* Dependencies.

* Application startup command.

* Required port.

Step 2: Create a Dockerfile

Define the base image, working directory, dependencies and startup command.

Step 3: Create .dockerignore

Example:

```text
node_modules
.git
.env
coverage
```

Step 4: Build image

```bash
docker build -t myapp:v1 .
```

Step 5: Run container

```bash
docker run -d -p 3000:3000 myapp:v1
```

Step 6: Test application

```bash
docker ps
docker logs <container-id>
curl http://localhost:3000
```

Step 7: Push image to registry

```bash
docker tag myapp:v1 \
123456789012.dkr.ecr.ap-south-1.amazonaws.com/myapp:v1
```

Authenticate and push to ECR.

Step 8: Deploy

Deploy the image using Kubernetes or another supported container platform.

### Q35. What would a basic Dockerfile for a Node.js application contain?

Answer:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

Explanation:

* `FROM`: Uses the Node.js runtime.

* `WORKDIR`: Creates the working directory.

* `COPY`: Copies dependency manifests.

* `RUN`: Installs packages.

* `COPY`: Copies application source.

* `EXPOSE`: Documents the application port.

* `CMD`: Starts the application.

Build and run:

```bash
docker build -t node-app .
docker run -d -p 3000:3000 node-app
```

For production, I would also consider multi-stage builds, dependency pruning, a non-root user and a suitable health check.

### Q36. What Dockerfile best practices do you follow?

Answer:

* Use official and trusted base images.

* Use specific image tags instead of relying on `latest`.

* Use multi-stage builds.

* Use `.dockerignore`.

* Install only required dependencies.

* Run containers using a non-root user.

* Keep layers efficient and avoid unnecessary packages.

* Scan images using Trivy.

* Avoid hardcoding secrets.

* Pin dependencies and maintain reproducible builds.

Example:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY --chown=node:node . .

USER node

CMD ["node", "server.js"]
```

### Q37. How do you optimize Docker images?

Step 1: Check current image size

```bash
docker images
```

Step 2: Use a smaller base image

Use suitable Alpine or slim variants when compatible with application dependencies.

Step 3: Use multi-stage builds

Example:

```dockerfile
FROM node:22 AS builder

WORKDIR /app
COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

FROM node:22-alpine AS runtime

WORKDIR /app

COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules

USER node

CMD ["node", "dist/server.js"]
```

This keeps build-only tools out of the runtime image.

Step 4: Use .dockerignore

Exclude Git files, local dependencies and temporary files.

Step 5: Remove unnecessary dependencies

Install only the required runtime packages.

Step 6: Scan the image

```bash
trivy image myapp:v1
```

Step 7: Verify

```bash
docker images
docker history myapp:v1
```

Interview-ready answer:

"I optimize Docker images using multi-stage builds, smaller trusted base images, dependency pruning and .dockerignore. I also avoid running as root and scan the final image for vulnerabilities."

### Q38. What are the best practices for writing a Dockerfile?

This question is similar to Q36, but you can explain the practical rules in a little more depth.

* Keep the Dockerfile simple and readable.

* Choose a supported and trusted base image.

* Pin the base image and dependency versions.

* Copy dependency manifests before application source to improve layer caching.

* Use `.dockerignore`.

* Use multi-stage builds.

* Run as a non-root user.

* Do not store secrets inside the image.

* Add appropriate health checks where applicable.

* Scan and regularly rebuild images to incorporate security updates.

### Section 4. Infrastructure as Code – Terraform & Ansible

### Q39. If Terraform modules are going to be consumed by 50+ teams, what approach would you follow?

What the interviewer expects: Enterprise Terraform module design, reusability, versioning, security and governance.

![Operating Terraform for Multiple teams and Applications](https://images.openai.com/static-rsc-4/t5mHdm7xHIxf5gcr1ab7N2sUNLniTo4J-TzZ3uNyjiFKX_Z7ChDBJw7aJAJ0UY0JnhQ39o7IfHZOuyHZp5fqKUZO9H1gRZBg4RNLQYrE1s5Xc1vjmdpjUTEedyKNCqtUgkMVD-QyTxX38dfv5AXqbwuQRGYkzDiWLkBlKEN5rqmfaS253MafEFJTJnGrbH4v?purpose=fullsize)

Step-by-step solution:

Step 1: Create reusable modules

Create standard modules for:

* VPC.

* EC2.

* EKS.

* IAM.

* Security Groups.

* RDS.

* S3.

Step 2: Maintain a central module repository

Example:

```text
terraform-modules/
│
├── vpc/
├── eks/
├── ec2/
├── iam/
├── rds/
└── s3/
```

Step 3: Use versioning

Publish stable module versions.

Example:

```hcl
module "vpc" {
  source = "git::https://github.com/company/terraform-modules.git//vpc?ref=v1.2.0"
}
```

Teams should pin approved versions instead of always consuming the latest code.

Step 4: Define standard inputs and outputs

Provide variables for CIDR ranges, instance types, subnet configurations and tags.

Step 5: Implement security and governance

* Enforce tagging standards.

* Apply least-privilege IAM.

* Validate configurations.

* Scan infrastructure using Checkov or tfsec.

* Use policy-as-code where required.

Step 6: Implement CI/CD for modules

Run:

```bash
terraform fmt -check
terraform init
terraform validate
terraform plan
```

Add automated tests and review before publishing releases.

Step 7: Maintain backward compatibility

Use semantic versioning and release notes. Deprecate old module versions through a controlled process.

Interview-ready answer:

"If 50+ teams consume Terraform modules, I would maintain a centralized and version-controlled module repository. I would create reusable modules with standard inputs, outputs, tagging and security controls. I would publish versioned releases and implement automated validation and testing. This way, teams can reuse infrastructure consistently without duplicating code."

### Q40. Can you give me a high-level overview of your Terraform repository structure?

Answer:

I would explain a modular repository with separate environment configurations.

Example:

```text
terraform-infrastructure/
│
├── modules/
│   ├── vpc/
│   ├── eks/
│   ├── iam/
│   ├── ec2/
│   ├── s3/
│   └── security-group/
│
├── environments/
│   ├── dev/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── backend.tf
│   │
│   ├── stage/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── backend.tf
│   │
│   └── prod/
│       ├── main.tf
│       ├── variables.tf
│       └── backend.tf
│
├── global/
├── scripts/
└── README.md
```

Explanation:

* `modules`: Contains reusable infrastructure components.

* `environments`: Contains environment-specific configurations.

* `main.tf`: Calls the required modules.

* `variables.tf`: Defines configurable inputs.

* `outputs.tf`: Exposes useful resource information.

* `backend.tf`: Configures remote state.

* `global`: Contains shared resources if needed.

* `scripts`: Contains automation scripts.

Execution workflow:

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

Interview-ready answer:

"I maintain reusable modules separately from environment-specific configurations. Each environment has its own configuration and remote state. This helps us reuse code, maintain separation between environments and manage changes safely."

### Q41. How do you manage different configurations for different customers or environments in Terraform?

Step-by-step solution:

Step 1: Create reusable modules

Maintain one common module for infrastructure resources.

Step 2: Maintain customer-specific configurations

Example:

```text
customers/
├── customer-a/
│   ├── dev/
│   └── prod/
│
├── customer-b/
│   ├── dev/
│   └── prod/
```

Step 3: Use variable files

Customer A:

```hcl
# customer-a.tfvars
environment = "dev"
region      = "ap-south-1"
instance_type = "t3.medium"
```

Customer B:

```hcl
# customer-b.tfvars
environment = "prod"
region      = "ap-south-1"
instance_type = "m7i.large"
```

Step 4: Use shared modules

Both customers can consume the same VPC or EKS module with different inputs.

Step 5: Maintain separate state

Each customer and environment should have an appropriately isolated state location and locking mechanism.

Step 6: Use CI/CD

Select the customer and environment through controlled pipeline inputs.

Step 7: Verify

Run separate plans and approvals before applying changes.

Interview-ready answer:

"I use reusable modules and maintain customer-specific variable files. Each customer and environment has separate configuration and state. I also use a common CI/CD pipeline with controlled environment selection and approvals."

### Q42. How would you manage Terraform state for 10 customers and 30 environments?

What the interviewer expects: State isolation, S3, locking, access control and scalability.

Step-by-step solution:

Step 1: Use centralized S3 storage

Create a dedicated Terraform state bucket in an appropriate AWS account.

Step 2: Separate state by customer and environment

Example:

```text
s3://company-terraform-state/
│
├── customer-a/dev/terraform.tfstate
├── customer-a/prod/terraform.tfstate
├── customer-b/dev/terraform.tfstate
├── customer-b/prod/terraform.tfstate
```

Repeat for the remaining environments.

Step 3: Configure locking

Use S3 native lockfiles with supported Terraform versions:

```hcl
terraform {
  backend "s3" {
    bucket       = "company-terraform-state"
    key          = "customer-a/dev/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

Step 4: Enable versioning and encryption

* S3 versioning.

* SSE-KMS where required.

* Restricted bucket access.

* Appropriate retention policies.

Step 5: Configure IAM access

Grant each team access only to the state files and AWS resources it needs.

Step 6: Automate execution

Use GitHub Actions with customer and environment-specific configuration.

Step 7: Monitor and audit

Use CloudTrail and controlled pipeline execution.

Interview-ready answer:

"For 10 customers and 30 environments, I maintain separate state files for each customer-environment combination in a centralized S3 bucket. I enable versioning, encryption and state locking. I also configure IAM permissions to isolate customer access and use CI/CD to manage Terraform operations."

### Q43. What Terraform functions have you used?

Answer:

Terraform provides built-in functions for manipulating strings, lists, maps and values.

Some commonly used functions are:

| Function       | Purpose                  | Example                             |
| -------------- | ------------------------ | ----------------------------------- |
| lookup()       | Get map value            | lookup(var.tags,"env","dev")        |
| length()       | Get number of elements   | length(var.subnets)                 |
| join()         | Join list strings        | join(",",var.names)                 |
| split()        | Split string             | split(",",var.names)                |
| merge()        | Combine maps             | merge(var.common,var.extra)         |
| concat()       | Combine lists            | concat(var.list1,var.list2)         |
| lower()        | Convert to lowercase     | lower(var.name)                     |
| upper()        | Convert to uppercase     | upper(var.name)                     |
| contains()     | Check list element       | contains(var.envs,"prod")           |
| element()      | Select list element      | element(var.subnets,0)              |
| toset()        | Convert to set           | toset(var.names)                    |
| file()         | Read file content        | file("user-data.sh")                |
| templatefile() | Render template          | templatefile("init.tpl",{})         |
| try()          | Handle expression errors | try(var.config.region,"ap-south-1") |

Practical example:

```hcl
variable "common_tags" {
  default = {
    project = "devops"
    owner   = "platform"
  }
}

variable "environment" {
  default = "prod"
}

locals {
  final_tags = merge(
    var.common_tags,
    {
      environment = lower(var.environment)
    }
  )
}
```

Interview-ready answer:

"I have used functions such as lookup, merge, concat, length, join, split, lower, contains and try. For example, I use merge to combine common and environment-specific tags, and lookup to retrieve values from maps."

### Q44. What kind of Ansible playbook have you created?

Answer:

Ansible is used for configuration management, software installation and server automation.

For example, we can create a playbook to install and configure Nginx on multiple EC2 instances.

Step 1: Create inventory

```ini
[webservers]
server1 ansible_host=10.0.1.10
server2 ansible_host=10.0.2.10
```

Step 2: Create playbook

```yaml
---
- name: Configure web servers
  hosts: webservers
  become: yes

  tasks:
    - name: Install Nginx
      package:
        name: nginx
        state: present

    - name: Start Nginx
      service:
        name: nginx
        state: started
        enabled: yes
```

Step 3: Execute

```bash
ansible-playbook -i inventory.ini nginx.yml
```

Step 4: Verify

```bash
ansible webservers -i inventory.ini \
-m shell -a "systemctl status nginx"
```

Other practical playbooks:

* Install Docker.

* Install Java.

* Configure Linux users.

* Deploy application packages.

* Configure Nginx.

* Rotate or manage log files.

* Patch operating systems.

Interview-ready answer:

"I have worked with Ansible playbook concepts for automating server configuration. For example, we can install packages, configure services, manage users and deploy application dependencies across multiple servers. I use inventories to identify target servers and playbooks to define repeatable tasks."

### Section 5. CI/CD, Build Automation & Release Engineering

### Q45. How do you build a CI/CD pipeline for an application deployed to EKS?

![How to Build a Secure CI/CD Pipeline with GitHub Actions | Hemant Sawant posted on the topic | LinkedIn](https://images.openai.com/static-rsc-4/BUGA6fWNup1BaHUtB2K44HL1pPHOFJxNeU9ra3YhPxU8OeuVeQCHTFJNsHSRVZ46bQK_bG52Y-QLgnZRPFeIc_ZO_hlkqaB28MMsrBaX-dEWakSojkF5BIC5x1Tuo9VP4x1rvBLZ_ZJKWk4f9c3JzewhTHJtuV93889DPDhb_lOGa9ybUEE1pi71EKzeBort?purpose=fullsize)

Step-by-step solution:

Step 1: Source code management

Developer pushes code to GitHub.

Step 2: Pipeline trigger

GitHub Actions or Jenkins starts the pipeline.

Step 3: Checkout code

```yaml
- name: Checkout code
  uses: actions/checkout@v4
```

Step 4: Code quality and testing

* Install dependencies.

* Run unit tests.

* Execute SonarQube analysis.

* Validate the Quality Gate.

Step 5: Build Docker image

```bash
docker build -t myapp:${GITHUB_SHA} .
```

Step 6: Security scanning

```bash
trivy image myapp:${GITHUB_SHA}
```

Configure vulnerability policies and fail builds for findings that violate the organization's security policy.

Step 7: Push to ECR

Authenticate using AWS OIDC or another approved identity method.

```bash
docker push <ecr-repository>:<tag>
```

Step 8: Update deployment configuration

Update the Kubernetes manifest or Helm values with the immutable image tag.

Step 9: Deploy

ArgoCD detects the Git change and synchronizes the configuration to EKS.

Step 10: Verify

```bash
kubectl rollout status deployment/myapp
kubectl get pods
```

Perform smoke tests and monitor the application.

Interview-ready answer:

"My pipeline starts with a GitHub commit. GitHub Actions triggers the workflow, checks out code, runs tests and SonarQube analysis, then builds and scans a Docker image. The image is pushed to ECR. We update the Kubernetes configuration in Git, and ArgoCD synchronizes it with EKS. Finally, we verify deployment health and application availability."

### Q46. You have six microservices with separate GitHub Actions workflows. How would you create one central pipeline that can trigger all six?

What the interviewer expects: Reusable workflows, workflow orchestration, parallel execution and maintainability.

Step 1: Maintain separate service workflows

For example:

```text
.github/workflows/
├── service-a.yml
├── service-b.yml
├── service-c.yml
├── service-d.yml
├── service-e.yml
└── service-f.yml
```

Step 2: Create a central workflow

Use reusable workflows through `workflow_call`, or use a central workflow that dispatches the individual workflows.

Example:

```yaml
name: Central Pipeline

on:
  workflow_dispatch:

jobs:
  service-a:
    uses: ./.github/workflows/service-a.yml

  service-b:
    uses: ./.github/workflows/service-b.yml

  service-c:
    uses: ./.github/workflows/service-c.yml

  service-d:
    uses: ./.github/workflows/service-d.yml

  service-e:
    uses: ./.github/workflows/service-e.yml

  service-f:
    uses: ./.github/workflows/service-f.yml
```

Each called workflow must define `on: workflow_call`.

Step 3: Execute jobs in parallel

By default, jobs without dependencies can execute in parallel.

Step 4: Control execution

Use:

* `needs` for dependencies.

* `if` for conditional execution.

* `concurrency` to manage overlapping runs.

* Environment approvals for production.

Step 5: Collect results

Use GitHub Actions job status and summaries to identify which microservices succeeded or failed.

Step 6: Verify deployment

Test individual service endpoints after deployment.

Interview-ready answer:

"I would create a central reusable workflow that calls all six microservice workflows. I would execute independent services in parallel and use job dependencies wherever needed. I would also collect individual job results so that we can identify which service failed without unnecessarily stopping unrelated deployments."

### Q47. How do you maintain security in GitHub Actions pipelines?

Step 1: Secure AWS authentication

Use GitHub OIDC to assume an IAM role instead of storing long-term AWS access keys.

Step 2: Protect secrets

* Store required credentials in GitHub Secrets or a supported external secret manager.

* Restrict who can access environments.

* Avoid exposing secrets in logs.

Step 3: Secure workflow permissions

Example:

```yaml
permissions:
  contents: read
  id-token: write
```

Grant only the permissions required by each job.

Step 4: Secure third-party actions

* Pin actions to reviewed full commit SHAs.

* Review action permissions.

* Avoid untrusted external actions.

Step 5: Add security scanning

Use:

* SonarQube.

* Trivy.

* Dependency vulnerability scanning.

* Secret scanning.

Step 6: Protect production deployment

Use:

* Protected branches.

* Environment approvals.

* Restricted deployment permissions.

Step 7: Monitor

Review workflow logs and audit events.

Interview-ready answer:

"I secure GitHub Actions using OIDC-based AWS authentication, least-privilege permissions and protected environments. I avoid hardcoded secrets, pin third-party actions to reviewed versions and integrate security scanning. This way, the pipeline remains secure and controlled."

### Q48. How do you integrate SonarQube into Jenkins?

![](https://images.openai.com/static-rsc-4/8ZgoKL-ljCNOLaDfHwTlg0YbJyFHSmjA7lNDVhGxMS49YaupH4bue5-hvPA3PZnElavHQD1Z7UhzJcIaDBexPVXH9Ez-BICeU4gxSY9wjfA2tGOsDR9eEqRz2fCGMERaA1gy79bX3eXXXCyGf3a_Gqpc58yMaDlCTMV7tM8bV1BHiEnSCypBrNn8qksSMEu2?purpose=fullsize)

Step 1: Install SonarQube

Deploy SonarQube on a suitable server or supported platform.

Step 2: Configure Jenkins integration

Install the SonarQube Scanner plugin in Jenkins.

Step 3: Configure SonarQube server

Go to:

Jenkins → Manage Jenkins → System → SonarQube Servers.

Configure:

* Server URL.

* Authentication token.

* Server name.

Step 4: Configure scanner

Configure the SonarQube Scanner installation or use a scanner provided by the build environment.

Step 5: Add pipeline stage

Example:

```groovy
stage('SonarQube Analysis') {
    steps {
        withSonarQubeEnv('SonarQube') {
            sh '''
              sonar-scanner \
                -Dsonar.projectKey=myapp \
                -Dsonar.sources=.
            '''
        }
    }
}
```

Step 6: Configure Quality Gate

Use the Jenkins `waitForQualityGate` step and configure a webhook from SonarQube to Jenkins.

Example:

```groovy
stage('Quality Gate') {
    steps {
        timeout(time: 5, unit: 'MINUTES') {
            waitForQualityGate abortPipeline: true
        }
    }
}
```

Step 7: Verify

Open SonarQube and check the project dashboard, bugs, vulnerabilities, code smells and Quality Gate status.

Interview-ready answer:

"I integrate SonarQube using the Jenkins SonarQube Scanner plugin. I configure the SonarQube server and authentication token, execute code analysis in the pipeline and use the Quality Gate to control whether the pipeline can proceed. I also configure the webhook so Jenkins receives the Quality Gate result."

### Q49. You mentioned improving deployment efficiency by 30%. How did you achieve that?

Important: The interviewer wants evidence, not just a percentage.

Use this structure, but replace the examples with your actual work.

Step 1: Identify the existing problem

For example:

* Manual deployment steps.

* Repeated dependency downloads.

* Long build times.

* Manual approvals and configuration.

* Unnecessary pipeline execution.

Step 2: Analyse pipeline execution time

Check how long each pipeline stage takes.

Step 3: Automate manual activities

Introduce reusable pipeline steps and automated deployment scripts.

Step 4: Optimize build stages

* Cache dependencies.

* Reuse Docker layers.

* Run independent tests in parallel.

* Avoid duplicate builds.

Step 5: Improve deployment

Use automated manifest updates and controlled ArgoCD synchronization.

Step 6: Measure the result

For example, if a deployment previously took 50 minutes:

50 \\times 0.70 = 35 \\text{ minutes}

That is a 30% reduction, not a 30-minute reduction.

Interview-ready answer:

"We identified repeated manual activities and unnecessary pipeline execution. We automated the deployment steps, optimized Docker builds and parallelized independent stages. We then compared the average deployment duration before and after the changes. Based on actual pipeline measurements, we achieved the reported improvement."

### Q50. You mentioned reducing deployment time by 70%. How did you achieve that?

This question is different from Q49 because the interviewer may expect a more significant technical improvement.

Step 1: Measure the original deployment

Example:

```text
Previous deployment: 60 minutes
```

Step 2: Identify bottlenecks

Check:

* Dependency downloads.

* Docker builds.

* Image pushes.

* Manual approvals.

* Sequential deployment steps.

* Unnecessary pipeline stages.

Step 3: Optimize Docker

Use:

* Multi-stage builds.

* Dependency caching.

* Layer caching.

* Smaller images.

Step 4: Parallelize builds

Build independent microservices simultaneously where runner capacity permits.

Step 5: Automate deployment

Use GitHub Actions and ArgoCD rather than manually executing Kubernetes commands.

Step 6: Calculate improvement

If deployment time reduces from 60 minutes to 18 minutes:

\\frac{60-18}{60}\\times100 = 70\\%

Interview-ready answer:

"We analysed the complete deployment pipeline and identified slow build and deployment stages. We optimized Docker image builds, introduced caching, parallelized independent jobs and automated deployment through our GitOps workflow. We compared execution times before and after the changes to calculate the improvement."

Never claim the 70% result unless you can explain the actual before-and-after measurements.

### Q51. What deployment strategy are you currently following for Kubernetes?

Answer:

There are different strategies, and the correct answer depends on what your project actually uses.

1\. Rolling deployment

* Gradually replaces old pods with new pods.

* Maintains availability when configured correctly.

* Commonly used for regular application releases.

2\. Blue-green deployment

* Maintains two environments.

* Deploys the new version separately.

* Switches traffic after validation.

3\. Canary deployment

* Releases the new version to a small percentage of traffic.

* Monitors results.

* Gradually increases traffic.

4\. Recreate deployment

* Stops the old version before starting the new version.

* May cause downtime.

Example Kubernetes rolling deployment:

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 0
```

Interview-ready answer:

"In my deployment approach, I would generally use rolling updates for regular application releases because they gradually replace old pods. For high-risk releases, I would consider canary or blue-green deployment. I also configure readiness probes and rollback procedures to maintain application availability."

### Q52. What deployment strategies can you use in Kubernetes?

Answer:

| Strategy   | How it works                          | Suitable use            |
| ---------- | ------------------------------------- | ----------------------- |
| Rolling    | Gradually replaces old pods           | Regular releases        |
| Recreate   | Replaces all pods                     | Downtime acceptable     |
| Blue-green | Switches traffic between environments | High-risk releases      |
| Canary     | Releases to small traffic percentage  | Gradual validation      |
| A/B        | Routes users based on rules           | Feature experimentation |

Important Kubernetes detail:

Deployment natively supports RollingUpdate and Recreate. Blue-green, canary and A/B patterns generally require additional routing, orchestration or progressive-delivery tooling.

Interview-ready answer:

"I use rolling updates for normal releases. For high-risk production releases, I consider blue-green or canary deployment. The choice depends on application availability, traffic patterns, rollback requirements and infrastructure cost."

### Q53. How would you design a zero-downtime deployment strategy?

Step 1: Maintain multiple replicas

```yaml
spec:
  replicas: 3
```

Step 2: Configure readiness probes

Only ready pods should receive traffic.

Step 3: Configure rolling deployment

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 0
```

Step 4: Implement graceful shutdown

Configure:

* Appropriate `terminationGracePeriodSeconds`.

* Application SIGTERM handling.

* Connection draining.

* `preStop` hook if needed.

Step 5: Maintain backward compatibility

Database migrations should support old and new application versions during the transition.

Step 6: Deploy gradually

Monitor:

* Pod readiness.

* ALB target health.

* Application errors.

* Request latency.

Step 7: Roll back if required

```bash
kubectl rollout undo deployment/myapp
```

Interview-ready answer:

"I implement zero-downtime deployment using multiple replicas, readiness probes, rolling updates and graceful shutdown. I also make sure database changes are backward compatible. During deployment, I monitor target health and application errors and use rollback if the new version creates issues."

### Q54. What deployment strategy would you follow when moving from version 10.0 to 11.0, 12.0, and later versions?

What the interviewer expects: Progressive delivery, release management, compatibility and rollback.

Step-by-step solution:

Step 1: Check release compatibility

Review API changes, database migrations, configuration and dependencies.

Step 2: Build immutable images

```text
myapp:10.0
myapp:11.0
myapp:12.0
```

Avoid using `latest` as the production release identifier.

Step 3: Deploy the new version to a lower environment

Deploy 11.0 to development and staging first.

Step 4: Execute automated tests

Run:

* Unit tests.

* Integration tests.

* Security scans.

* Smoke tests.

Step 5: Use canary or blue-green deployment

Gradually release the new version and monitor application health.

Step 6: Promote to production

After successful validation, promote the approved version.

Step 7: Keep rollback capability

Maintain the previous stable version and compatible database schema.

Step 8: Repeat for subsequent releases

Use the same controlled release process for 12.0 and later versions.

Interview-ready answer:

"I follow a version-controlled release process. I first validate the new version in lower environments, run automated tests and then deploy using canary or blue-green strategy depending on the application. I monitor errors and latency and maintain rollback capability."

### Q55. How do you detect which microservices failed during deployment?

Step 1: Maintain separate deployment status

Track each microservice's pipeline and deployment result independently.

Step 2: Check Kubernetes deployments

```bash
kubectl get deployments -A
```

Step 3: Check rollout status

```bash
kubectl rollout status deployment/service-a
kubectl rollout status deployment/service-b
```

Step 4: Check pod status

```bash
kubectl get pods -A
```

Step 5: Check events and logs

```bash
kubectl get events -A \
  --sort-by=.lastTimestamp
```

```bash
kubectl logs <pod-name>
```

Step 6: Check ArgoCD

Use the ArgoCD application view or CLI to identify:

* SyncFailed.

* Degraded.

* OutOfSync.

* Healthy.

Step 7: Generate a deployment report

Maintain a central status report containing:

| Microservice | Deployment status |
| ------------ | ----------------- |
| Service A    | Success           |
| Service B    | Success           |
| Service C    | Failed            |
| Service D    | Success           |

Interview-ready answer:

"I track deployment status at the individual microservice level using pipeline results, Kubernetes rollout status and ArgoCD application health. This helps me identify exactly which services failed and avoid unnecessary rollback of healthy services."

### Q56. Suppose 25 microservices are deployed and 4 fail. Would you roll back the entire environment or only those microservices?

Answer:

I would not automatically roll back the entire environment. First, I would check the failure impact and dependencies.

Step 1: Identify failed services

Check individual deployment and pod health.

Step 2: Understand dependencies

Determine whether the four failed services affect other services.

Step 3: Check API and database compatibility

If the failed release introduced incompatible shared database or API changes, a wider rollback may be necessary.

Step 4: Roll back affected services

If failures are isolated, roll back only those four services.

```bash
kubectl rollout undo deployment/service-c
```

Repeat for the other affected services.

Step 5: Validate dependent services

Check whether healthy services are still functioning correctly.

Step 6: Verify production

Run smoke tests and monitor errors and latency.

Interview-ready answer:

"If four out of 25 microservices fail, I first check whether their failures are isolated or affecting dependent services. If they are independent, I roll back only those four. If there is a shared database or API compatibility issue, I evaluate a wider rollback. My goal is to minimize the production impact."

### Q57. You have 5 customers, 2+ environments per customer, and 25–30 microservices. How would you design a scalable multi-customer CI/CD architecture?

![Guidance for Building SaaS applications on Amazon EKS using GitOps | AWS Solutions Library Samples](https://images.openai.com/static-rsc-4/aPAUZmHFnyZPgllfaFBxoaKMXQfBhkjNg_bcq5Vu3vaYuuKu3ink4a9aj1Z5f-OM13195z0kMNa2GNRFCeZBjtXeyojjZIQQQ0r-IBbyx5BpjGLZzI1s7EG8vGNhsI4ospoI6UmfQMYBUt4Y_-1hN9OZG75P6Fy9ZHddxBFn4leFSBTgsiAuSFq8oNoLisRf?purpose=fullsize)

Step-by-step solution:

Step 1: Standardize source repositories

Maintain a consistent repository strategy for the microservices.

Step 2: Create reusable workflows

Develop shared GitHub Actions workflows for:

* Code validation.

* SonarQube.

* Trivy scanning.

* Docker builds.

* ECR publishing.

* Deployment configuration updates.

Step 3: Separate customer configurations

Example:

```text
deployments/
├── customer-a/
│   ├── dev/
│   └── prod/
│
├── customer-b/
│   ├── dev/
│   └── prod/
│
└── customer-c/
    ├── dev/
    └── prod/
```

Repeat for the remaining customers and environments.

Step 4: Manage container images

Use immutable image tags and appropriate ECR repositories or namespaces.

Step 5: Separate deployment permissions

Use customer-specific AWS roles, environments and approvals.

Step 6: Use GitOps

Use ArgoCD Applications or ApplicationSets to manage deployments across clusters and environments.

Step 7: Implement release governance

* Development: Automated deployment.

* Staging: Automated tests.

* Production: Controlled approval.

Step 8: Monitor independently

Track deployment status, errors and availability per customer.

Interview-ready answer:

"I would build a centralized CI/CD platform using reusable GitHub Actions workflows. Each microservice would use common build, test and security stages. I would maintain customer-specific deployment configurations, isolated environments and IAM roles. ArgoCD would handle deployment synchronization, while centralized monitoring would provide customer-wise visibility."

### Q58. What change-management process do you follow for production deployment?

Step 1: Raise change request

Create a change request with:

* Change description.

* Business reason.

* Affected services.

* Planned deployment window.

Step 2: Perform impact assessment

Identify:

* Dependencies.

* Potential risks.

* Downtime expectations.

* Rollback requirements.

Step 3: Obtain approval

Follow the organization's change approval process.

Step 4: Validate release

Complete code reviews, testing, security scans and staging validation.

Step 5: Prepare rollback plan

Keep the previous stable image and configuration available.

Step 6: Deploy

Execute the approved CI/CD workflow during the deployment window.

Step 7: Post-deployment validation

Check application health, logs, monitoring and business functionality.

Step 8: Close the change

Record deployment outcome, incidents and follow-up actions.

Interview-ready answer:

"For production deployments, I follow a controlled change-management process. I raise a change request, assess impact, obtain approvals, validate the release in staging and prepare a rollback plan. After deployment, I perform smoke tests and monitor the application before closing the change."

### Q59. How would you deploy an older version of the same product for a new customer?

What the interviewer expects: Version management, environment isolation, artifact management and configuration separation.

Step 1: Identify the required version

For example:

```text
Existing customer: myapp:12.0
New customer: myapp:10.0
```

Step 2: Check artifact availability

Verify whether the old image exists in ECR.

```bash
aws ecr describe-images \
  --repository-name myapp
```

Step 3: Verify security and compatibility

Check whether the old version:

* Has known vulnerabilities.

* Is still supported.

* Is compatible with its dependencies.

* Requires a different database schema.

Step 4: Create customer-specific configuration

Maintain separate Helm values or Kubernetes manifests.

Step 5: Deploy the exact version

Example:

```yaml
image:
  repository: 123456789012.dkr.ecr.ap-south-1.amazonaws.com/myapp
  tag: "10.0"
```

Step 6: Maintain isolation

Use separate namespaces, clusters or accounts according to the customer's isolation requirements.

Step 7: Verify

Check deployment status, application endpoint and logs.

Interview-ready answer:

"I maintain immutable versioned images in ECR. For a new customer, I identify the required version, validate its security and compatibility, and create customer-specific deployment configuration. I deploy that exact image using Helm or Kubernetes manifests and verify the application."

### Section 6. Linux Administration & Host Troubleshooting

### Q60. How would you troubleshoot a slow Linux server?

What the interviewer expects: CPU, memory, disk, network and process-level troubleshooting.

Step 1: Check system load

```bash
uptime
top
```

Check load average and CPU utilization.

Step 2: Check CPU-consuming processes

```bash
ps aux --sort=-%cpu | head -10
```

Step 3: Check memory

```bash
free -h
```

Check available memory and swap utilization.

Step 4: Check disk utilization

```bash
df -h
```

Step 5: Check disk I/O

```bash
iostat -xz 1
```

High disk latency or utilization may cause application slowness.

Step 6: Check network

```bash
ss -s
```

Also check DNS, connectivity and network errors.

Step 7: Check application and system logs

```bash
journalctl -p err -n 100
```

Step 8: Resolve and verify

Identify the bottleneck, apply the fix and compare system performance before and after.

Interview-ready answer:

"First, I check CPU utilization and load average using top and uptime. Then I check memory, disk space and disk I/O. I identify resource-consuming processes and check application and system logs. If required, I investigate network latency. Once I find the bottleneck, I resolve it and monitor the server again."

### Q61. How would you troubleshoot a Linux server with poor performance?

This question is similar to Q60, but the interviewer may expect deeper investigation.

Step 1: Check load average

```bash
uptime
```

Step 2: Check CPU utilization

```bash
mpstat -P ALL 1
```

Step 3: Check memory and swap

```bash
free -h
vmstat 1
```

Step 4: Check disk performance

```bash
iostat -xz 1
```

Step 5: Check processes

```bash
ps aux --sort=-%cpu | head
ps aux --sort=-%mem | head
```

Step 6: Check kernel messages

```bash
dmesg -T | tail -50
```

Step 7: Check application logs

Look for exceptions, thread exhaustion and dependency failures.

Step 8: Fix the identified bottleneck

For example:

* CPU bottleneck: Optimize application processing.

* Memory bottleneck: Investigate leaks.

* Disk bottleneck: Resolve I/O pressure.

* Network bottleneck: Investigate latency or packet drops.

Important interview point: High load average does not always mean high CPU usage. It may also indicate processes waiting for disk I/O.

### Q62. How do you troubleshoot disk space issues on Linux?

Step 1: Identify the full partition

```bash
df -h
```

Step 2: Identify large directories

```bash
sudo du -xhd1 /var | sort -hr
```

Step 3: Identify large files

```bash
sudo find /var -type f -size +500M
```

Step 4: Check log files

```bash
sudo du -sh /var/log/*
```

Step 5: Check deleted but open files

```bash
sudo lsof +L1
```

Step 6: Check inode usage

```bash
df -i
```

Sometimes disk space is available but inodes are exhausted because of too many small files.

Step 7: Clean safely

* Remove unnecessary temporary files.

* Apply log rotation.

* Remove obsolete files after verification.

* Restart the affected service if a deleted open file is still consuming space.

Step 8: Verify

```bash
df -h
df -i
```

### Q63. Suppose a Jenkins pipeline fails with "No space left on device." How would you troubleshoot it?

Step 1: Identify the affected machine

Check whether the issue is on:

* Jenkins controller.

* Jenkins agent.

* Docker build host.

* Shared storage.

Step 2: Check disk utilization

```bash
df -h
```

Step 3: Check inode usage

```bash
df -i
```

Step 4: Identify large directories

```bash
sudo du -xhd1 /var | sort -hr
```

Step 5: Check Docker disk usage

```bash
docker system df
```

Step 6: Clean unnecessary data

With appropriate approval, remove:

* Old build artifacts.

* Obsolete Docker images.

* Unused containers.

* Unused volumes after checking data ownership.

* Temporary workspace files.

Example:

```bash
docker image prune
```

Do not blindly prune shared or production data.

Step 7: Configure prevention

* Jenkins build retention policies.

* Workspace cleanup.

* Docker cleanup automation.

* Log rotation.

* Disk utilization alerts.

Step 8: Retry and verify

Rerun the pipeline and monitor disk usage.

Interview-ready answer:

"First, I identify whether the issue is on the Jenkins agent or Docker host. I check disk and inode utilization, then identify large workspaces, logs and Docker artifacts. I clean only unused data after verification and configure build retention and Docker cleanup to prevent recurrence."

### Q64. Your Jenkins pipeline fails with "No space left on device." How would you troubleshoot it?

This is a repeated version of Q63. The additional point is to investigate the build process itself.

Step 1: Check the exact pipeline stage that failed.

Step 2: Check the runner's filesystem:

```bash
df -h
df -i
```

Step 3: Check workspace size:

```bash
du -sh "$WORKSPACE"
```

Step 4: Check Docker build cache:

```bash
docker system df -v
```

Step 5: Check whether temporary files, build artifacts or caches are accumulating.

Step 6: Configure post-build cleanup and appropriate retention policies.

Example Jenkins pipeline:

```groovy
post {
    always {
        cleanWs()
    }
}
```

Step 7: Rerun the pipeline and verify that cleanup is working.

Interview-ready answer:

"I check the failed stage, runner disk usage, workspace size and Docker cache. If build artifacts or images are consuming space, I clean unused data and configure automatic workspace cleanup using cleanWs. I also monitor disk utilization to avoid repeated failures."

### Q65. How would you handle log files consuming too much disk space?

Step 1: Identify large log files

```bash
sudo du -sh /var/log/*
```

Step 2: Identify the largest files

```bash
sudo find /var/log -type f -size +100M
```

Step 3: Check the process generating logs

```bash
sudo lsof /var/log/application.log
```

Step 4: Configure logrotate

Example:

```text
/var/log/application.log {
    daily
    rotate 7
    compress
    missingok
    notifempty
    copytruncate
}
```

Step 5: Validate configuration

```bash
sudo logrotate -d /etc/logrotate.conf
```

Step 6: Execute rotation if appropriate

```bash
sudo logrotate -f /etc/logrotate.conf
```

Step 7: Verify

```bash
df -h
ls -lh /var/log/
```

Step 8: Long-term solution

Use centralized logging such as Fluent Bit with CloudWatch or another log management platform.

Interview-ready answer:

"I identify the log files consuming the most space and check which process is generating them. Then I configure logrotate with suitable retention and compression. For production systems, I also prefer centralized logging so that logs can be retained without filling local disks."

### Section 7. Incident Management & Production Support

### Q66. Your team has frequent production incidents even though monitoring and alerts are already configured. What process would you introduce to reduce recurring incidents?

What the interviewer expects: Problem management, RCA, preventive actions and operational maturity.

Step 1: Analyse incident history

Collect recurring incidents and group them by root cause.

Step 2: Identify patterns

For example:

* Memory leaks.

* Disk exhaustion.

* Database connection failures.

* Deployment issues.

* Network failures.

Step 3: Perform RCA

For every major incident, identify the actual technical and process-related root causes.

Step 4: Introduce preventive automation

Examples:

* Automated cleanup.

* Autoscaling.

* Health checks.

* Automatic rollback.

* Resource monitoring.

* Configuration validation.

Step 5: Improve alert quality

Configure alerts based on meaningful symptoms and service impact rather than every minor metric change.

Step 6: Create runbooks

Document common incidents, commands, escalation paths and recovery procedures.

Step 7: Review incidents regularly

Conduct problem-management reviews and track preventive actions to completion.

Interview-ready answer:

"If incidents continue despite monitoring, I would introduce a structured problem-management process. I would analyse incident history, identify recurring root causes, perform RCA and automate preventive actions. I would also improve alerts, create runbooks and track corrective actions. This helps reduce repeated incidents instead of only reacting to alerts."

### Q67. Have you handled any P1 incidents? What did you learn from them?

This is a behavioural question. The interviewer wants to understand your incident-handling approach.

Suggested answer structure:

Step 1: Incident identification

Explain how the issue was detected.

Step 2: Impact assessment

Explain which application, users or business operations were affected.

Step 3: Communication

Explain how you coordinated with:

* Application team.

* Infrastructure team.

* Database team.

* Incident manager.

Step 4: Troubleshooting

Explain the technical investigation and evidence collected.

Step 5: Recovery

Explain how service was restored.

Step 6: Learning

Explain the preventive actions taken afterward.

Sample interview answer:

"In a production incident, my first priority is to understand the business impact and restore service. I check monitoring alerts, application logs and infrastructure health. I coordinate with the relevant teams and follow the incident-management process. After service recovery, I participate in RCA and identify preventive actions. My main learning is that timely communication and proper monitoring are equally important as technical troubleshooting."

If you have personally handled a P1, replace this general answer with the actual incident. Never invent an incident or claim ownership you did not have.

### Q68. How do you troubleshoot a production issue from beginning to end?

Step 1: Incident detection

Receive alerts from CloudWatch, Prometheus, Grafana or application monitoring.

Step 2: Assess impact

Understand:

* Affected service.

* Affected users.

* Environment.

* Severity.

* Start time.

Step 3: Check recent changes

Review deployments, configuration changes and infrastructure changes.

Step 4: Collect evidence

Check:

* Application logs.

* System logs.

* Kubernetes events.

* CPU and memory.

* Network connectivity.

* Database metrics.

Step 5: Identify root cause

Isolate the failing component.

Step 6: Restore service

Apply the safest recovery action, such as:

* Rollback.

* Restart, when appropriate.

* Scaling.

* Configuration correction.

* Dependency recovery.

Step 7: Verify

Run smoke tests and monitor application health.

Step 8: RCA

Document the timeline, impact, root cause, resolution and preventive measures.

Interview-ready answer:

"I follow a structured incident-management approach. First, I assess the impact and check recent changes. Then I investigate application logs, infrastructure metrics and dependencies. Once I identify the root cause, I restore the service and verify the application. After that, I document RCA and preventive actions."

### Q69. After fixing a production issue, how do you make sure the same issue does not happen again?

Step 1: Perform RCA

Identify why the issue happened, not just what failed.

Step 2: Identify preventive actions

For example:

* Fix application bugs.

* Correct infrastructure configuration.

* Improve resource limits.

* Add missing health checks.

Step 3: Add monitoring

Create alerts that detect the issue before it affects users.

Step 4: Automate recovery

Where safe, use automated remediation or rollback.

Step 5: Update runbooks

Document the symptoms, troubleshooting and recovery procedure.

Step 6: Add testing

Introduce regression tests or failure-scenario tests.

Step 7: Track actions

Assign owners and deadlines for preventive work.

Interview-ready answer:

"After restoring service, I perform RCA and identify the permanent corrective action. I update monitoring and alerts, add automated checks where possible, and document the incident. I also track preventive actions to make sure the issue is not repeated."

### Q70. Tell me about a production outage/incident you have handled recently.

Sample scenario: Kubernetes application outage

Use this only if it reflects an incident you have actually experienced.

Step 1: Incident

An application started becoming unavailable because several Kubernetes pods were repeatedly restarting.

Step 2: Detection

Monitoring alerts showed an increase in pod restarts and application errors.

Step 3: Investigation

```bash
kubectl get pods -n prod
kubectl describe pod <pod-name> -n prod
```

The container termination reason showed OOMKilled.

Step 4: Root cause

I investigated resource utilization and application logs to identify excessive memory consumption.

Step 5: Resolution

The application team addressed the memory issue, and the required resource configuration was corrected.

Step 6: Verification

```bash
kubectl get pods -n prod
kubectl rollout status deployment/<deployment-name> -n prod
```

Step 7: Prevention

We improved memory alerts and reviewed the application resource configuration.

Interview-ready answer:

"One type of production issue I would explain is repeated pod restarts due to memory pressure. I first checked pod status and events, then investigated memory utilization and application logs. After identifying the cause, I coordinated the fix, verified application recovery and improved monitoring to detect similar issues earlier."

### Q71. What major challenges have you faced in a real-time environment?

Answer:

You can explain these technical challenges, choosing only those you have actually encountered.

* Production deployments failing due to incorrect configuration.

* Kubernetes pods restarting because of memory pressure.

* Terraform state conflicts during parallel execution.

* CI/CD pipelines failing due to self-hosted runner resource limitations.

* AWS networking issues involving Security Groups, NACLs and routing.

* Monitoring gaps causing delayed incident detection.

* Coordinating application and infrastructure teams during outages.

Sample interview answer:

"In a real-time environment, some common challenges are production deployment failures, Kubernetes resource issues and infrastructure connectivity problems. I focus on identifying the root cause using logs, monitoring and configuration checks. I also coordinate with application and infrastructure teams to restore service safely."

### Q72. What major technical challenge have you faced as a DevOps Engineer?

Sample answer – Infrastructure automation challenge:

"One major technical challenge in DevOps is managing infrastructure consistently across multiple environments."

Step 1: Identify configuration differences between environments.

Step 2: Create reusable Terraform modules.

Step 3: Maintain separate environment variables and remote state.

Step 4: Integrate Terraform with GitHub Actions.

Step 5: Add validation, planning and approval stages.

Step 6: Monitor infrastructure changes and detect drift.

Interview-ready answer:

"One technical challenge is maintaining consistent infrastructure across development, staging and production. I address this through reusable Terraform modules, environment-specific configuration and remote state. I also integrate Terraform with CI/CD so changes are validated before applying them."

### Q73. What are some challenging issues you have faced as a DevOps Engineer?

Answer:

You can discuss:

* Debugging production application failures.

* Handling high CPU or memory utilization.

* Resolving Kubernetes scheduling problems.

* Fixing failed infrastructure deployments.

* Optimizing Docker image size.

* Troubleshooting CI/CD runner overload.

* Managing security vulnerabilities.

* Reducing application deployment time.

Interview-ready answer:

"Some challenging areas in DevOps are production troubleshooting, infrastructure automation and deployment reliability. For example, when an application fails after deployment, I investigate pod health, application logs, Service configuration and infrastructure dependencies. I focus on resolving the issue with minimum production impact."

### Q74. What major challenge have you faced during your DevOps journey?

Sample answer:

"One major challenge is working across multiple technologies and understanding the complete application lifecycle rather than only infrastructure provisioning."

Step-by-step explanation:

* Understand the application architecture.

* Work with developers to understand build requirements.

* Containerize the application.

* Automate infrastructure provisioning.

* Build CI/CD pipelines.

* Implement deployment and monitoring.

* Troubleshoot production issues.

Interview-ready answer:

"One major challenge during my DevOps journey has been understanding and managing the complete application lifecycle. I have focused on learning application architecture, infrastructure automation, CI/CD, Kubernetes and monitoring so that I can troubleshoot issues across the complete deployment flow."

### Section 8. Background, Behavioral & Leadership Questions

These questions are important because interviewers want to know whether you can independently handle responsibilities, communicate with teams and take ownership.

### Q75. Can you explain your day-to-day activities and the roles and responsibilities you are currently handling in your project?

What the interviewer expects: Your actual responsibilities, tools, ownership and daily workflow.

Sample answer:

"In my current project, I work as a DevOps/SRE Engineer. My responsibilities involve infrastructure automation, CI/CD, Kubernetes operations and application monitoring."

My daily activities:

* Infrastructure management: Work on AWS resources and Terraform configurations.

* CI/CD: Maintain GitHub Actions workflows and troubleshoot pipeline failures.

* Kubernetes: Manage EKS deployments, pods, Services, ConfigMaps and application troubleshooting.

* GitOps: Maintain ArgoCD application configurations and deployment synchronization.

* Monitoring: Check Prometheus, Grafana and CloudWatch dashboards and investigate alerts.

* Security: Work on vulnerability scanning, IAM permissions and secrets management.

* Production support: Troubleshoot deployment failures and coordinate with development teams.

Interview-ready answer:

"My daily activities include maintaining AWS infrastructure using Terraform, managing GitHub Actions pipelines, supporting EKS deployments and maintaining ArgoCD configurations. I also monitor applications using Prometheus and Grafana, troubleshoot production issues and coordinate with developers. Apart from this, I work on infrastructure improvements and automation."

### Q76. Tell me about your day-to-day activities and roles and responsibilities in your current project.

This is a repeated question, but you should use it to explain your actual ownership in more detail.

Suggested answer:

"I start my day by checking application health, monitoring dashboards and pending production alerts. Then I review ongoing deployment activities and infrastructure changes.

My responsibilities include:

* Managing AWS infrastructure and Terraform modules.

* Maintaining CI/CD pipelines and self-hosted runners.

* Supporting Kubernetes and EKS deployments.

* Managing ArgoCD synchronization and application configuration.

* Monitoring application performance and investigating incidents.

* Coordinating with developers and other teams for production releases."

If the interviewer asks what you personally handle:

Explain which repositories, pipelines, clusters or services you directly own. Give one concrete example rather than saying that you handle everything.

### Q77. Can you explain the architecture of your current project?

Suggested architecture based on the tools you have discussed:

![Building an End-to-End DevOps Pipeline on AWS EKS with Terraform, GitHub Actions, and Argo CD | by Hardik Ajmeriya | Feb, 2026 | Medium](https://images.openai.com/static-rsc-4/DXYJuPakSPMeg9feCPfLNsi0d5f3d5qAfDmzPFyQ92cgHB-YOkBU6vkEjJNkkI2VGx9L5XDDPIOJKZvjjw2stR3uJNFgIt66pgTpm20KrXJ2S-0PQqz5jsNTzxLuJcF0YEdxwDfUA_GP0BpnSR2jH9hEt92DD6jV_KouFKFPOI4iL5wOlkyzRiJnn0VnqvrP?purpose=fullsize)

Step-by-step explanation:

Step 1: Source code management

We maintain application and infrastructure code in GitHub repositories.

Step 2: Infrastructure provisioning

Terraform manages AWS infrastructure such as:

* VPC.

* Subnets.

* IAM.

* EKS.

* Security Groups.

Step 3: CI/CD automation

GitHub Actions triggers pipelines when code changes are pushed.

Step 4: Build and security

* SonarQube for code quality.

* Docker for containerization.

* Trivy for vulnerability scanning.

* ECR for image storage.

Step 5: Kubernetes deployment

EKS runs application workloads.

Step 6: GitOps

ArgoCD synchronizes Kubernetes configuration from Git repositories.

Step 7: Monitoring

Prometheus, Grafana and CloudWatch monitor application and infrastructure health.

Interview-ready answer:

"Our architecture is based on AWS and Kubernetes. We maintain infrastructure code in Terraform repositories and automate provisioning through GitHub Actions. Application code is built into Docker images and stored in ECR. Applications run on EKS, and ArgoCD manages deployment synchronization. We use Prometheus, Grafana and CloudWatch for monitoring."

Use this only for components that match your actual project. Do not claim that every component is implemented if it is only part of your preparation.

### Q78. What different types of roles or responsibilities have you handled while deploying applications?

Answer:

I divide application deployment responsibilities into different stages.

1\. Development coordination

Understand application requirements and deployment dependencies.

2\. Infrastructure preparation

Prepare AWS resources using Terraform.

3\. Containerization

Create or maintain Dockerfiles and build images.

4\. CI/CD implementation

Automate testing, building, scanning and deployment.

5\. Kubernetes deployment

Configure:

* Deployment.

* Service.

* Ingress.

* ConfigMap.

* Secret.

* Resource requests and limits.

6\. Monitoring

Verify deployment health using Prometheus, Grafana and CloudWatch.

7\. Production support

Troubleshoot failures, coordinate with teams and support rollback when necessary.

Interview-ready answer:

"My responsibilities cover the complete deployment lifecycle, starting from understanding application requirements and preparing infrastructure to building Docker images, configuring CI/CD and deploying on Kubernetes. After deployment, I validate application health, monitor performance and support production troubleshooting."

### Q79. How do you handle multiple production issues at the same time?

What the interviewer expects: Prioritization, communication, ownership and incident management.

Step 1: Prioritize based on severity

Classify incidents according to business impact.

For example:

* P1: Complete production outage.

* P2: Major application functionality affected.

* P3: Limited impact or workaround available.

Step 2: Assess business impact

Identify which application affects the highest number of users or critical business operations.

Step 3: Assign ownership

Coordinate with team members and delegate independent investigations.

Step 4: Focus on service restoration

Prioritize restoring critical services before performing detailed RCA.

Step 5: Communicate regularly

Provide updates to stakeholders and incident management teams.

Step 6: Document

Maintain incident timelines and recovery actions.

Step 7: Perform RCA

After recovery, investigate all incidents and define preventive actions.

Interview-ready answer:

"When multiple production issues occur, I first prioritize them based on severity and business impact. I focus on critical outages, coordinate with relevant teams and delegate tasks where possible. I provide regular updates and work towards restoring services. After recovery, I perform RCA for each issue."

### Q80. How do you handle conflicts between teams during a production outage?

Answer:

Step 1: Focus on the incident

My priority is restoring production, not deciding which team is responsible.

Step 2: Collect technical evidence

Check logs, metrics, deployment history and configuration changes.

Step 3: Bring teams together

Coordinate with application, infrastructure, database and networking teams.

Step 4: Divide responsibilities

Assign clear investigation tasks.

Step 5: Make decisions based on evidence

Avoid assumptions and personal blame.

Step 6: Communicate

Keep stakeholders updated about impact, progress and recovery.

Step 7: Perform blameless RCA

Identify technical and process improvements.

Interview-ready answer:

"During a production outage, I keep the discussion focused on restoring the application. I collect technical evidence, coordinate with the relevant teams and assign clear responsibilities. I avoid blaming individuals and focus on identifying the root cause. After recovery, we conduct a blameless RCA."

### Q81. If you get an opportunity to become a team contributor/lead rather than remaining an individual contributor, what would you prefer?

Answer:

This question tests your career direction and flexibility.

Recommended answer:

"I am comfortable working as an individual contributor because I enjoy solving technical problems and implementing automation. At the same time, I am open to taking leadership responsibilities.

If I get an opportunity to lead a team, I would focus on technical guidance, task coordination, knowledge sharing and delivery quality. I believe a good technical lead should remain connected with implementation while helping the team grow.

My preference is to take responsibility based on project requirements and contribute wherever I can add the most value."

Important: Don't say you are unwilling to lead or that you only want a managerial position.

### Q82. Why should we hire you?

What the interviewer expects: Technical strengths, ownership, problem-solving and relevance to the job description.

Suggested answer:

"You should hire me because I have practical knowledge of DevOps and cloud technologies and understand the complete application deployment lifecycle.

My strengths include:

* AWS infrastructure and cloud networking.

* Terraform-based infrastructure automation.

* Docker and Kubernetes application deployment.

* CI/CD automation using Jenkins and GitHub Actions.

* Monitoring and troubleshooting using Prometheus, Grafana and CloudWatch.

* Production support, problem-solving and coordination with development teams.

I am comfortable learning new technologies and taking ownership of technical responsibilities. I can contribute to improving deployment automation, infrastructure reliability and operational efficiency."

### Final Master Preparation Checklist

Here is a checklist to track your preparation across the complete question bank.

Preparation progress

0/82

### 0%

Cloud Architecture, Networking & AWS

16 questions

Kubernetes & EKS

16 questions

Docker & Containerization

6 questions

Terraform & Ansible

6 questions

CI/CD & Release Engineering

15 questions

Linux Administration

6 questions

Incident Management

9 questions

Behavioral & Leadership

8 questions

Reset progress

The checklist tracks topic completion, not individual answers.

### My final recommendation

For your target of 4–6 years experienced DevOps/SRE roles, don't prepare all these questions at the same depth.

| Preparation level            | Topics                                                     |
| ---------------------------- | ---------------------------------------------------------- |
| Deep practical preparation   | AWS, Kubernetes, EKS, Terraform                            |
| Strong technical preparation | Docker, Jenkins, GitHub Actions, Linux                     |
| Architecture preparation     | CI/CD, AWS networking, EKS, System Design                  |
| Scenario preparation         | 503, 504, OOMKilled, runner failures, production incidents |
| Interview preparation        | Project explanation, RCA, responsibilities, leadership     |

One important interview strategy: For every major tool, prepare four things:

* Architecture – How does it work?

* Implementation – How have you configured it?

* Troubleshooting – What happens when it fails?

* Scenario – How would you use it in production?

This will prepare you for follow-up questions, not just the initial interview question.

You now have 82 numbered questions from your supplied list, with repeated topics preserved and their answers consolidated where appropriate.
