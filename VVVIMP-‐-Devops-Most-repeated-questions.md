### Complete DevOps, AWS, Kubernetes & SRE Interview Preparation Guide

This guide covers all the questions you shared, with detailed, practical, scenario-based answers suitable for a Senior DevOps Engineer / AWS Cloud Engineer / SRE / DevOps L3 interview (5 years experience).

I will explain each topic using:

* What it means and why we use it.

* How it works internally.

* Practical implementation using AWS and DevOps tools.

* Troubleshooting steps in the correct order.

* Real-world production examples wherever relevant.

The answers are written in natural Indian English so you can understand the concepts and explain them confidently to an interviewer.

### 1\. Cloud Architecture, Networking & Cost Optimization

### Q1. Design a secure cloud network for a production application.

Answer:

For a production application, I would design a secure and highly available VPC architecture using public and private subnets across multiple Availability Zones.

My architecture would look like this:

![Recommandations AWS](https://images.openai.com/static-rsc-4/iAaR-Vbtlr_F83BVEdCxyQr2CEk71iNTV9S0e0NfRTZE6Y7nqFh76HFHdaBIKXZ7KskJuPTK5MOgx-R7C1GINZ8wyfKSobogUEpX5QHChZevAFsPjaWXbiV3bRjFnqw_V0WSLbomRuaVqRwiJV3_y8yjJDBK45brApC5D071Q_lcGnWNChCD6CEZk_Eh_J-f?purpose=fullsize)

1\. VPC creation

* First, I will create a VPC with a suitable CIDR range, for example `10.0.0.0/16`.

* I will divide it into public and private subnets across at least two Availability Zones.

* This helps achieve high availability and network isolation.

2\. Public subnet configuration

* I will deploy an Internet-facing Application Load Balancer in public subnets.

* I will attach an Internet Gateway to the VPC.

* Only the required inbound traffic, such as HTTP (80) and HTTPS (443), will be allowed.

3\. Private subnet configuration

* Application workloads such as EKS worker nodes, EC2 instances and application services will run in private subnets.

* The database will be deployed in isolated private subnets.

* Private workloads will not have direct inbound internet access.

4\. NAT Gateway

* I will configure NAT Gateways to allow private resources to access the internet for downloading packages, pulling external dependencies and updates.

* For production high availability, I prefer one NAT Gateway per Availability Zone.

5\. Security configuration

* I will configure Security Groups with least-privilege rules.

* NACLs can provide additional subnet-level security.

* IAM roles will control access to AWS resources.

* AWS WAF can protect the application against common web attacks.

6\. Monitoring and logging

* CloudWatch will monitor infrastructure metrics.

* VPC Flow Logs will capture network traffic information.

* CloudTrail will track AWS API activities.

* AWS GuardDuty can detect suspicious activities.

Example traffic flow:

Browser → Route 53 → CloudFront (optional) → Internet-facing ALB → Private application subnet → Application → Private RDS database.

This way, I ensure network isolation, security, scalability and high availability.

### Q2. How would you achieve 99% availability for an application?

Answer:

To achieve 99% availability, I will focus on eliminating single points of failure and ensuring that the application can recover automatically from failures.

99% availability means approximately:

* 7.2 hours downtime per month (using a 30-day month).

* 3.65 days downtime per year.

My approach would be:

1\. Multi-AZ architecture

* I will deploy application instances across at least two Availability Zones.

* If one AZ becomes unavailable, traffic can continue through another AZ.

* For databases, I will use Amazon RDS Multi-AZ where appropriate.

2\. Load balancing

* I will configure an Application Load Balancer.

* It distributes incoming requests across healthy application instances or Kubernetes pods.

* Unhealthy targets are removed from normal traffic routing.

3\. Auto Scaling

* I will configure EC2 Auto Scaling or Kubernetes HPA.

* Based on CPU, memory or application metrics, additional instances or pods can be created.

* This helps handle sudden traffic increases.

4\. Health checks and self-healing

* I will configure ALB health checks.

* In Kubernetes, I will configure readiness and liveness probes.

* Kubernetes will restart containers when necessary and replace failed pods.

5\. Database availability

* I will use RDS Multi-AZ for automatic failover.

* Automated backups and point-in-time recovery will help in disaster recovery.

6\. Monitoring and incident management

* CloudWatch, Prometheus and Grafana will monitor application and infrastructure health.

* I will configure alerts for high latency, 5xx errors, CPU, memory and database failures.

* I will maintain rollback and disaster recovery procedures.

Important interview point: 99% availability is not the same as 99.9% or 99.99%. I would first understand the application's SLA and RTO/RPO requirements before finalizing the architecture.

### Q3. How do you optimize cloud costs in AWS?

Answer:

I follow a combination of resource optimization, rightsizing, automation and continuous monitoring.

I divide cost optimization into the following areas.

1\. EC2 optimization

* I regularly check CPU and memory utilization.

* If an EC2 instance is consistently underutilized, I will rightsize it.

* I use Spot Instances for fault-tolerant workloads such as CI/CD runners and non-production workloads.

* For predictable workloads, I consider Savings Plans or Reserved Instances.

2\. EKS optimization

* I configure HPA to scale application pods based on workload.

* I use Cluster Autoscaler or Karpenter to scale worker nodes.

* I use appropriate instance families and avoid oversized nodes.

* I configure requests and limits properly to improve bin-packing.

3\. Storage optimization

* I identify unused EBS volumes and snapshots.

* I use S3 Lifecycle Policies to move older data to cheaper storage classes.

* I remove unnecessary snapshots and unused resources after checking retention requirements.

4\. NAT Gateway and data transfer optimization

* NAT Gateway processing and cross-AZ traffic can increase costs.

* I use VPC endpoints for services such as S3 and DynamoDB where appropriate.

* I optimize traffic routing and avoid unnecessary cross-AZ data transfer.

5\. Non-production environment optimization

* I schedule development and testing environments to stop outside working hours.

* I remove temporary resources after testing.

* I use automation to clean up unused resources.

6\. Cost monitoring

* AWS Cost Explorer helps identify cost trends.

* AWS Budgets helps configure spending alerts.

* Compute Optimizer provides rightsizing recommendations.

* Cost and Usage Reports help perform detailed cost analysis.

Example:

Suppose we have 10 EC2 instances, but most of them are using only 10–15% CPU. I will analyze their actual workload and rightsize them instead of running oversized instances.

This way, I reduce AWS spending without compromising application performance or availability.

### Q4. An ALB target group is unhealthy. How would you troubleshoot it?

Answer:

If an ALB target group shows unhealthy targets, I will troubleshoot it layer by layer.

![AWS Global Load Balancing and High Availability Architecture | Daniel López Azaña Portfolio](https://images.openai.com/static-rsc-4/ga_5dRccSD5mpTg7c2ZM7jzs1D_lJZGzSD2MlcCF62SxHe7q4oAjFaq4NNdujA9VyyvZcwEWragWav6bAm-hWJeNni6lUeUAuL1DizoUcqOfgZ947LQilB8-ue6meO78prYwwa2kOSmpsa2i05h8PP1yTrbVdLnQMkmEXB6J7LMJy-oE5-qF4HhdUgV3lA5G?purpose=fullsize)

1\. Check target group health

First, I will check the target group in AWS Console.

I will verify:

* Target health status.

* Health check port.

* Health check path.

* Protocol.

* Health check success codes.

CLI:

```bash
aws elbv2 describe-target-health \
  --target-group-arn <target-group-arn>
```

2\. Check application health

I will connect to the EC2 instance or test the application inside the pod.

```bash
curl -v http://localhost:8080/health
```

I will verify whether the application is listening on the expected port.

```bash
ss -tulnp
```

3\. Check Security Groups

* ALB Security Group should allow incoming traffic on the required port.

* Target Security Group should allow traffic from the ALB Security Group.

* I will avoid opening application ports to the entire internet.

4\. Check application logs

For EC2:

```bash
sudo journalctl -u application -f
```

For Kubernetes:

```bash
kubectl logs <pod-name>
```

I will check application startup failures, connection errors and port mismatches.

5\. Check health check configuration

For example, if the application health endpoint is `/health` but ALB checks `/`, it might return HTTP 404.

I will correct the health check path and success codes based on the application's actual health endpoint.

6\. Verify the fix

After correcting the issue, I will check target health again.

```bash
aws elbv2 describe-target-health \
  --target-group-arn <target-group-arn>
```

I will also test the application through the ALB DNS.

Common reasons:

* Incorrect health check path.

* Wrong application port.

* Application not running.

* Security Group restrictions.

* Application returning HTTP 500.

* Slow application startup.

* Incorrect target type or networking configuration.

### Q5. Design a highly available and scalable e-commerce architecture.

Answer:

For an e-commerce application, I would use a microservices-based architecture deployed on AWS EKS.

![AWS Partner Solutions Finder](https://images.openai.com/static-rsc-4/c4EoYF3KyDvP8szs1pOpYDNtTGfbUWcZozeiuaCvsGDVPKJISGtalP3pegYuER3fYnzgv_7WswwamaBalyQA4hzn-hvjywHenFGQiKj7tXKoVe190pkDwadFcGCC3HJKucIPHbK_Ie9ppNxNpdW3AtHjjLBEDOdUE7vJJA7kG_tMNm_KoZooLZSX0LKxKbzA?purpose=fullsize)

1\. DNS and content delivery

* Route 53 will manage domain resolution.

* CloudFront will cache static content such as images, CSS and JavaScript.

* AWS WAF will protect against SQL injection, cross-site scripting and other common web attacks.

2\. Load balancing

* An internet-facing ALB will receive incoming requests.

* AWS Load Balancer Controller can integrate Kubernetes Ingress resources with ALB.

* Traffic will be routed to the correct microservice based on host or path rules.

3\. Application layer

I will deploy microservices on EKS, such as:

* User Service.

* Product Service.

* Order Service.

* Payment Service.

* Inventory Service.

Each service can scale independently using HPA.

4\. Database layer

* Amazon RDS or Aurora for transactional data.

* DynamoDB for suitable key-value access patterns.

* ElastiCache Redis for frequently accessed data.

* Database Multi-AZ deployment for high availability.

5\. Asynchronous communication

* SQS will handle asynchronous tasks.

* SNS can distribute notifications.

* For example, after placing an order, the order service can publish an event for inventory and notification processing.

6\. Storage and monitoring

* S3 will store product images, invoices and documents.

* CloudWatch, Prometheus and Grafana will monitor application health.

* CI/CD using GitHub Actions and Argo CD will automate deployments.

Scaling approach:

* HPA scales pods.

* Karpenter or Cluster Autoscaler scales worker nodes.

* CloudFront reduces load on application servers.

* Redis reduces repeated database queries.

This architecture provides independent scaling, fault isolation, high availability and better performance.

### Q6. The website is loading, but images stored in S3 are not loading. How would you troubleshoot?

Answer:

If the website loads but images from S3 are not loading, I will focus on S3 access, object permissions, networking and URL configuration.

1\. Check the image URL

First, I will copy the image URL and test it directly.

```bash
curl -I https://bucket-name.s3.amazonaws.com/image.png
```

I will check the HTTP response.

* 200: Object is accessible.

* 403: Access denied.

* 404: Object not found.

* 301/307: Possible redirect or endpoint issue.

2\. Verify object existence

I will check whether the image exists in the correct bucket and folder.

```bash
aws s3 ls s3://bucket-name/images/
```

3\. Check IAM permissions

If the application uses an IAM role, I will verify whether it has the required permissions.

For example:

```json
{
  "Effect": "Allow",
  "Action": [
    "s3:GetObject"
  ],
  "Resource": "arn:aws:s3:::bucket-name/images/*"
}
```

4\. Check bucket policy

I will verify whether the bucket policy explicitly denies access.

I will also check:

* S3 Block Public Access.

* Object Ownership settings.

* Bucket encryption.

* Cross-account access requirements.

I will not make the bucket public just to fix the issue.

5\. Check CloudFront if configured

If images are served through CloudFront, I will check:

* Origin configuration.

* Origin Access Control (OAC).

* Cache behavior.

* Allowed HTTP methods.

* Cache policy.

* S3 bucket policy allowing the CloudFront distribution.

6\. Check application configuration

I will verify whether the application is generating the correct image URLs and whether the frontend is using the correct environment-specific bucket.

I will also check browser developer tools for CORS errors.

Important: CORS issues usually affect browser JavaScript access to cross-origin responses; they are not the same as an S3 authorization failure.

After fixing the root cause, I will invalidate the CloudFront cache if necessary and verify image loading from the browser.

### Q7. How do you securely manage credentials using AWS Secrets Manager?

Answer:

I use AWS Secrets Manager to securely store sensitive information such as database passwords, API keys and application credentials.

1\. Create a secret

```bash
aws secretsmanager create-secret \
  --name prod/database \
  --secret-string '{"username":"admin","password":"StrongPassword"}'
```

2\. Configure IAM permissions

I will create an IAM role with only the required permissions.

For example:

```json
{
  "Effect": "Allow",
  "Action": [
    "secretsmanager:GetSecretValue"
  ],
  "Resource": "arn:aws:secretsmanager:region:account:secret:prod/database-*"
}
```

3\. Enable encryption

Secrets Manager encrypts secrets using AWS KMS.

I can use the AWS-managed key or a customer-managed KMS key.

4\. Application integration

The application retrieves the secret at runtime using the AWS SDK.

Example Python:

```python
import boto3
import json

client = boto3.client("secretsmanager")

response = client.get_secret_value(
    SecretId="prod/database"
)

secret = json.loads(response["SecretString"])

username = secret["username"]
password = secret["password"]
```

5\. Automatic rotation

I can configure automatic rotation using Lambda for supported databases and rotation workflows.

This reduces the risk of using the same credentials for a long time.

6\. Auditing and monitoring

* CloudTrail tracks Secrets Manager API activity.

* IAM controls who can access secrets.

* CloudWatch can monitor relevant events and operational issues.

For EKS, I can use IAM Roles for Service Accounts or EKS Pod Identity and integrate with Secrets Manager using the AWS Secrets and Configuration Provider.

I never store production passwords directly in GitHub repositories, Dockerfiles or plain-text configuration files.

### Q8. How do you secure data stored in Amazon S3?

Answer:

I secure S3 at multiple levels.

1\. Block public access

* I enable S3 Block Public Access.

* I avoid public bucket policies unless there is a clearly approved business requirement.

* I use CloudFront OAC when serving private S3 content publicly through a distribution.

2\. Encryption at rest

* I enable server-side encryption using SSE-S3 or SSE-KMS.

* For sensitive workloads, I prefer customer-managed KMS keys.

* I restrict KMS key usage through IAM and key policies.

3\. Encryption in transit

I enforce HTTPS access using bucket policies.

Example:

```json
{
  "Effect": "Deny",
  "Principal": "*",
  "Action": "s3:*",
  "Resource": [
    "arn:aws:s3:::my-bucket",
    "arn:aws:s3:::my-bucket/*"
  ],
  "Condition": {
    "Bool": {
      "aws:SecureTransport": "false"
    }
  }
}
```

4\. IAM and bucket policies

* I follow least-privilege access.

* I grant only the required S3 actions.

* I use IAM roles instead of hardcoded access keys.

* For cross-account access, I configure the appropriate bucket and identity policies.

5\. Versioning and backup

* I enable S3 Versioning.

* I configure lifecycle policies.

* For critical data, I consider replication to another region or account.

* I use Object Lock when immutable retention is required.

6\. Monitoring

* CloudTrail data events can track object-level API activity.

* S3 server access logging can provide access records.

* GuardDuty S3 Protection can identify suspicious access patterns.

### Q9. How would you configure AWS Transit Gateway for multiple VPCs/accounts?

Answer:

AWS Transit Gateway acts as a central network hub that connects multiple VPCs and on-premises networks.

Instead of creating individual VPC peering connections between every VPC, I can connect them through Transit Gateway.

![AWS Organizations | Networking & Content Delivery](https://images.openai.com/static-rsc-4/rYv2CsMOnpIP0PlDZgGIGmu4KKcRYxP8k6dXxtNtX6M-n9CEefPsBhUlgiAbQ8bwKosVsJ-hAV1cC2sx3yuU9DMotYFmPqFmEe61wl8KokC-Zayzbv6t8W3OYgbgm52N-SAzr9XKEXCFspN2NfjceBVPLC5I7MbHTKhz1xIuq3CnRbtYvz9sOYDzebGLcS4X?purpose=fullsize)

1\. Create Transit Gateway

I will create a Transit Gateway in the central networking account.

I will configure:

* ASN.

* DNS support.

* Default route table association and propagation according to the network design.

* VPN and other required attachment settings.

2\. Share Transit Gateway

If VPCs belong to different AWS accounts, I will use AWS Resource Access Manager (RAM) to share the Transit Gateway.

The other accounts can accept the shared resource and create VPC attachments.

3\. Create VPC attachments

I will attach required VPCs to the Transit Gateway.

For example:

* Production VPC.

* Development VPC.

* Testing VPC.

* Shared Services VPC.

4\. Configure route tables

I will update VPC route tables to send traffic for remote VPC CIDRs through Transit Gateway.

Example:

```text
Destination       Target
10.1.0.0/16       tgw-id
10.2.0.0/16       tgw-id
```

I will also configure Transit Gateway route table associations and propagations.

5\. Configure isolation

I can create separate Transit Gateway route tables for production, development and shared services.

This ensures that only approved networks can communicate.

6\. Verify connectivity

I will test connectivity using:

```bash
ping <private-ip>
```

And:

```bash
traceroute <private-ip>
```

I will also check Security Groups, NACLs, DNS and VPC Flow Logs.

Important: Transit Gateway provides connectivity, but it does not automatically allow all traffic. Routing and security rules must permit the communication.

### Q10. Explain Route 53 record types and how you would enable cross-account application-to-database connectivity.

Answer:

Amazon Route 53 is an AWS DNS service used to resolve domain names into IP addresses or other DNS records.

### Route 53 record types

| Record | Purpose                                         | Example                  |
| ------ | ----------------------------------------------- | ------------------------ |
| A      | Maps domain to IPv4                             | app.example.com          |
| AAAA   | Maps domain to IPv6                             | app.example.com          |
| CNAME  | Maps one domain to another                      | www → example.com        |
| MX     | Mail server routing                             | Mail server              |
| TXT    | Verification and policies                       | SPF, domain verification |
| NS     | Name server records                             | Hosted zone delegation   |
| PTR    | Reverse DNS                                     | IP to hostname           |
| SRV    | Service discovery                               | Host and port            |
| Alias  | AWS-specific routing to supported AWS resources | ALB, CloudFront          |

Route 53 also supports routing policies:

* Simple routing.

* Weighted routing.

* Latency-based routing.

* Failover routing.

* Geolocation routing.

* Geoproximity routing.

* Multivalue answer routing.

### Cross-account application-to-database connectivity

Suppose the application is running in Account A and the RDS database is running in Account B.

![Visualize and diagnose network reachability across AWS accounts using Reachability Analyzer | Networking & Content Delivery](https://images.openai.com/static-rsc-4/tQ_v1XjsbCpY88Kz_R7kCnjgXIrt0KtvAt8h5sPQySlOC1LavVNYJ07Bse-MMDTZiovrc7pj7TbCxFh_Qnp2viFl9-2IKmViV1czJJvQhzoiRRkjh29yfKtw4kTyIcaSpfmBvixpWs6b6gEpsMcfhpoZnIU8PiJOCoprfXcYA3h-h-zHvlgSthwjI7MV3cn5?purpose=fullsize)

1\. Establish network connectivity

I will use Transit Gateway or VPC Peering depending on the network requirements.

For larger multi-account architectures, Transit Gateway is generally easier to manage centrally.

2\. Configure route tables

I will add routes for the remote VPC CIDR in both VPCs.

3\. Configure database Security Group

In Account B, I will allow the application subnet or application Security Group to access the database port.

For example:

```text
Type: MySQL
Port: 3306
Source: Application security group
```

Where cross-VPC Security Group referencing is not supported by the chosen network topology, I will use the appropriate CIDR-based rules.

4\. Configure private DNS

I will use Route 53 Private Hosted Zones for private database DNS resolution.

If hosted zones are in different accounts, I will configure cross-account VPC associations or use Route 53 Resolver according to the architecture.

5\. Configure IAM and database authentication

I will use secure database credentials through Secrets Manager or supported IAM database authentication.

6\. Test connectivity

```bash
nslookup database.internal.example.com
```

```bash
nc -zv <database-endpoint> 3306
```

Then I will verify the application database connection.

### 2\. Kubernetes Architecture, Scheduling & Operations

### Q11. How do you design Kubernetes for high availability?

Answer:

For Kubernetes high availability, I focus on control plane availability, worker node distribution, application replication and persistent storage.

![Amazon Elastic Container Service for Kubernetes | AWS News Blog](https://images.openai.com/static-rsc-4/tBQ1NRsdS-xNGGQjTGSXvW4wIkyvICypr8VtXpB9ukHUoKy1PMo0rvMR_0_8qP3PlZSlxov0xTWa0hwRodub_lSBX3KaCeXOSCUIXkggyVp7tiKN75RQPE5d2fUtjFX79cEMGXUwCQiKdzQVQkTjyCKRXnUqCfngc-wpFVb2mouFdA0lohV909EZqcU75LUc?purpose=fullsize)

1\. Control plane availability

* In Amazon EKS, AWS manages the Kubernetes control plane.

* EKS provides a highly available control plane across multiple Availability Zones.

* I monitor API server availability and cluster health.

2\. Worker node distribution

* I deploy worker nodes across at least two or three Availability Zones.

* This ensures that application workloads can continue if a node or AZ fails.

3\. Multiple replicas

I configure at least two or three replicas for critical applications.

```yaml
spec:
  replicas: 3
```

4\. Pod anti-affinity and topology spread

I use pod anti-affinity or topology spread constraints to distribute replicas across different nodes and zones.

5\. Autoscaling

* HPA scales pods.

* Karpenter or Cluster Autoscaler scales worker nodes.

* This helps handle sudden traffic increases.

6\. Probes and disruption management

* Readiness probes control traffic eligibility.

* Liveness probes detect unhealthy containers.

* Pod Disruption Budgets help maintain minimum available replicas during voluntary disruptions.

This way, I minimize single points of failure and maintain application availability.

### Q12. A pod is showing OOMKilled. How would you troubleshoot it?

Answer:

OOMKilled means the container exceeded its available memory limit and was terminated by the Linux kernel.

I would troubleshoot it in the following order.

1\. Check pod status

```bash
kubectl get pods
```

```bash
kubectl describe pod <pod-name>
```

I will look for:

```text
Reason: OOMKilled
Exit Code: 137
```

2\. Check resource limits

```bash
kubectl get pod <pod-name> -o yaml
```

I will check:

```yaml
resources:
  requests:
    memory: "256Mi"
  limits:
    memory: "512Mi"
```

If the application requires more memory than the configured limit, it can be terminated.

3\. Check memory utilization

```bash
kubectl top pod <pod-name>
```

```bash
kubectl top nodes
```

I will compare actual memory consumption with the configured limit.

4\. Check application logs

```bash
kubectl logs <pod-name> --previous
```

I will look for memory leaks, large data processing, inefficient queries or unexpected traffic.

5\. Fix the issue

Depending on the root cause:

* Increase memory limits.

* Optimize application memory usage.

* Fix memory leaks.

* Reduce batch processing size.

* Tune JVM or Node.js memory settings if applicable.

6\. Verify

I will redeploy the application and monitor memory usage.

I will also configure alerts in Prometheus and Grafana.

Important: Increasing the memory limit is not always the correct solution. First, I identify whether it is genuine workload growth or a memory leak.

### Q13. How does communication work between namespaces in Kubernetes?

Answer:

By default, Kubernetes allows pods in different namespaces to communicate with each other, unless network policies restrict the traffic.

For example, suppose I have:

```text
Namespace: frontend
Pod: frontend-pod

Namespace: backend
Pod: backend-pod
```

The frontend pod can communicate with the backend service using Kubernetes DNS.

1\. Service creation

In the backend namespace, I will create a ClusterIP service.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend-service
  namespace: backend
spec:
  selector:
    app: backend
  ports:
    - port: 80
      targetPort: 8080
```

2\. Communication using service DNS

From the frontend pod:

```bash
curl http://backend-service.backend.svc.cluster.local
```

DNS format:

```text
service-name.namespace.svc.cluster.local
```

3\. How it works internally

* Frontend pod sends a request to the backend service DNS.

* CoreDNS resolves the service name.

* The service ClusterIP is returned.

* Kubernetes networking and the CNI route the traffic to one of the backend pod endpoints.

4\. Network Policies

If I want to restrict communication, I will use Kubernetes Network Policies.

For example, I can allow only the frontend namespace to communicate with backend pods.

5\. Verify communication

```bash
kubectl get svc -n backend
```

```bash
kubectl get endpoints -n backend
```

```bash
kubectl exec -it <frontend-pod> -n frontend -- sh
```

Then I will test using curl.

### Q14. A Deployment requests 5 replicas, but only 3 are running. How do you troubleshoot?

Answer:

First, I will identify why Kubernetes cannot create the remaining two pods.

1\. Check deployment

```bash
kubectl get deployment
```

```bash
kubectl describe deployment <deployment-name>
```

I will check desired replicas and available replicas.

2\. Check pod status

```bash
kubectl get pods -o wide
```

Possible statuses:

* Pending.

* ImagePullBackOff.

* CrashLoopBackOff.

* ContainerCreating.

3\. Describe pending pods

```bash
kubectl describe pod <pod-name>
```

I will check Events for errors such as:

```text
Insufficient CPU
Insufficient memory
FailedScheduling
```

4\. Check node capacity

```bash
kubectl get nodes
```

```bash
kubectl describe node <node-name>
```

I will verify whether enough CPU and memory are available.

5\. Check other possibilities

* Incorrect node selector.

* Taints and tolerations mismatch.

* PVC not bound.

* Image pull authentication failure.

* ResourceQuota reached.

* LimitRange restrictions.

* Pod affinity constraints.

6\. Fix and verify

Depending on the issue, I will:

* Add more worker nodes.

* Reduce unnecessary resource requests.

* Correct scheduling rules.

* Fix PVC or image pull issues.

Finally:

```bash
kubectl get deployment <deployment-name>
```

I will verify that all five replicas are available.

### Q15. An application is failing in EKS. Describe your troubleshooting approach.

Answer:

I follow a layer-by-layer troubleshooting approach, starting from the application pod and moving towards networking and AWS infrastructure.

1\. Check pod status

```bash
kubectl get pods -n <namespace>
```

I identify whether pods are Pending, CrashLoopBackOff or ImagePullBackOff.

2\. Check pod details

```bash
kubectl describe pod <pod-name>
```

I inspect events, scheduling errors, probes and container termination reasons.

3\. Check application logs

```bash
kubectl logs <pod-name>
```

For previous container logs:

```bash
kubectl logs <pod-name> --previous
```

4\. Check Service and Endpoints

```bash
kubectl get svc -n <namespace>
kubectl get endpoints -n <namespace>
```

If endpoints are empty, I check whether Service selectors match pod labels and whether the pods are ready.

5\. Check Ingress and ALB

```bash
kubectl get ingress -A
kubectl describe ingress <ingress-name>
```

I verify:

* ALB listener rules.

* Target group health.

* Security Groups.

* Ingress configuration.

* AWS Load Balancer Controller logs.

6\. Check AWS dependencies

I investigate:

* RDS connectivity.

* IAM permissions.

* Secrets Manager.

* DNS resolution.

* VPC routes.

* Security Groups.

After identifying the root cause, I fix it, verify the application and monitor it to ensure the issue does not recur.

### Q16. What are common readiness probe failure scenarios?

Answer:

A readiness probe determines whether a pod is ready to receive application traffic.

If readiness fails, Kubernetes marks the pod as NotReady and removes it from the Service's ready endpoints.

Common scenarios include:

1\. Application startup is taking longer

The application needs more time to initialize.

Solution: Configure an appropriate startup probe or adjust initial delay settings.

2\. Incorrect readiness endpoint

For example, the application exposes `/health` but the probe checks `/ready`.

Solution: Correct the HTTP path.

3\. Wrong port

The readiness probe checks port 8080, but the application listens on 3000.

Solution: Configure the correct port.

4\. Application dependency failure

The application may not be ready because it cannot connect to a required database or service.

Solution: Investigate the dependency and implement an appropriate readiness check.

5\. Resource pressure

High CPU or memory usage can cause health checks to time out.

Solution: Analyze resource utilization and tune the probe timeout.

Example:

```yaml
readinessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 5
  timeoutSeconds: 2
  failureThreshold: 3
```

Important: Readiness and liveness are different. Readiness controls traffic eligibility, whereas liveness determines whether a container should be restarted.

### Q17. An application has high latency. How would you troubleshoot?

Answer:

I will first identify whether the latency is coming from the application, infrastructure, network or database.

1\. Identify the problem

* Check whether all users are affected or only specific users.

* Check when the latency started.

* Check whether it happened after a deployment or traffic increase.

2\. Check monitoring

Using Prometheus and Grafana, I will check:

* CPU utilization.

* Memory utilization.

* Request rate.

* Response time.

* Error rate.

* Pod restarts.

3\. Check Kubernetes resources

```bash
kubectl top pods
kubectl top nodes
```

I will check whether pods are CPU throttled or under memory pressure.

4\. Check application logs

```bash
kubectl logs <pod-name>
```

I will look for slow API calls, database timeouts and external service failures.

5\. Check database performance

I will check:

* Slow queries.

* Connection pool exhaustion.

* Database CPU and memory.

* Lock contention.

* Query execution time.

6\. Check network and scaling

I will verify ALB response time, target response time, DNS, network latency and dependency connectivity.

If required, I will scale pods, optimize queries or fix the application bottleneck.

Finally, I will compare latency metrics before and after the fix.

### Q18. Explain the complete request flow from Browser → Route 53 → ALB → Ingress → Service → Pod.

Answer:

Let me explain this using an application deployed on AWS EKS.

![☁️ Exposing Kubernetes Apps to the Internet with Load Balancer & Route 53 (Step-by-Step) | by Althaf Hussain | T3CH | Medium](https://images.openai.com/static-rsc-4/fskWK0Ja3plCBm1BHlhn1fUcRegS3nRSZrGbekFB5mRTyyErEg02Hp-sLGBUAb-HGp0_essSdMAsAKz1A4m-AYHVjO1qo6hUEhuR9H9xoaQaF8oXdeMHgncCzKJXT8LShtmRnXAn49YuL9QuxBtqkE8rdo3FJk610Uj7xl0OBttOqlvzDyEVF3Or-OJVm0bA?purpose=fullsize)

Step 1: Browser

The user enters:

```text
https://app.example.com
```

The browser initiates a DNS lookup.

Step 2: Route 53

Route 53 resolves the domain name.

If the domain uses an Alias record pointing to the ALB, Route 53 returns the ALB destination information.

Step 3: Application Load Balancer

The request reaches the ALB.

* The ALB terminates HTTPS if TLS termination is configured there.

* It evaluates listener rules.

* It forwards traffic to the appropriate target group.

Step 4: Ingress

When AWS Load Balancer Controller is used, Kubernetes Ingress resources define routing rules, and the controller provisions and configures the ALB.

For example:

```text
/api/users → User Service
/api/orders → Order Service
```

Important: In the AWS ALB Ingress model, the ALB generally forwards directly to pod IP targets or node targets. There is not always a separate Kubernetes Service forwarding hop at runtime.

Step 5: Kubernetes Service

In an architecture using an internal ingress controller, the request reaches the ingress controller, which forwards traffic to a Kubernetes Service.

The Service selects matching pods using labels.

Step 6: Pod

The request finally reaches the application container.

The application processes the request and returns a response through the reverse network path.

Useful commands:

```bash
kubectl get ingress -A
kubectl get svc -A
kubectl get endpoints -A
kubectl get pods -o wide
```

This is the complete request flow, although the exact path depends on whether we use ALB directly or an in-cluster ingress controller.

### Q19. How would you perform an EKS cluster upgrade with minimal downtime?

Answer:

I follow a planned upgrade process because Kubernetes version upgrades can impact workloads, APIs and add-ons.

1\. Check current version

```bash
aws eks describe-cluster \
  --name production-cluster \
  --query "cluster.version"
```

I check Kubernetes version compatibility and supported upgrade paths.

2\. Review deprecated APIs

I scan Kubernetes manifests and Helm charts for deprecated APIs.

I also check application compatibility with the target version.

3\. Upgrade control plane

I upgrade the EKS control plane to the next supported version.

```bash
aws eks update-cluster-version \
  --name production-cluster \
  --kubernetes-version <version>
```

4\. Upgrade add-ons

I upgrade compatible add-ons, such as:

* VPC CNI.

* CoreDNS.

* kube-proxy.

* EBS CSI Driver.

5\. Upgrade worker nodes

I upgrade managed node groups or replace self-managed nodes.

For minimal downtime, I use a rolling replacement strategy:

* Create or upgrade replacement capacity.

* Cordon old nodes.

* Drain workloads.

* Allow pods to reschedule.

* Verify application health.

* Remove old nodes.

6\. Validate

```bash
kubectl get nodes
kubectl get pods -A
kubectl get events -A
```

I also verify application health, ingress connectivity, monitoring and autoscaling.

Important: I maintain Pod Disruption Budgets, sufficient spare capacity and multiple replicas before draining nodes.

### Q20. Users receive HTTP 503 errors after deployment. How do you investigate?

Answer:

HTTP 503 generally indicates that the service is temporarily unavailable or cannot handle the request.

I will troubleshoot it in the following order.

1\. Check deployment status

```bash
kubectl rollout status deployment/<deployment-name>
```

2\. Check pod health

```bash
kubectl get pods
```

I check for:

* CrashLoopBackOff.

* ImagePullBackOff.

* Pending pods.

* NotReady pods.

3\. Check application logs

```bash
kubectl logs <pod-name>
```

I investigate startup failures, configuration errors and dependency issues.

4\. Check Service endpoints

```bash
kubectl get endpoints <service-name>
```

If no endpoints are available, I check pod readiness and Service selectors.

5\. Check ALB target health

I check target group health, health check paths, ports and Security Groups.

6\. Rollback if required

If the deployment introduced the issue and the previous version was healthy:

```bash
kubectl rollout undo deployment/<deployment-name>
```

I verify recovery using application health checks and ALB metrics.

### Q21. Production pods must be scheduled only on C5.xlarge nodes. How would you enforce this?

Answer:

I would use node labels and Kubernetes node selectors or node affinity.

1\. Create a dedicated node group

I will create an EKS managed node group with the required instance type:

```text
Instance type: c5.xlarge
```

2\. Add node labels

For example:

```bash
kubectl label nodes <node-name> \
  instance-type-group=c5
```

3\. Configure nodeSelector

In the deployment:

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
        instance-type-group: c5
      containers:
        - name: app
          image: nginx:latest
```

4\. Add taints if required

I can taint dedicated nodes:

```bash
kubectl taint nodes <node-name> \
  dedicated=production:NoSchedule
```

Then configure matching tolerations in the pod.

5\. Verify scheduling

```bash
kubectl get pods -o wide
```

Important: A label like `instance-type-group=c5` only works if I apply and maintain it correctly. I can also use the built-in `node.kubernetes.io/instance-type` label for exact instance-type matching.

For strict enforcement, I would combine node affinity, dedicated node groups and admission controls.

### Q22. Explain GitOps and Kubernetes deployment strategies such as Rolling, Blue-Green, Canary and A/B deployments.

Answer:

GitOps is an approach where Git acts as the single source of truth for application and infrastructure configuration.

I commonly use Argo CD for GitOps-based Kubernetes deployments.

![GitOps on Kubernetes with ArgoCD. Implementing declarative, automated… | by Jakub Jakubowski | Apr, 2026 | Medium](https://images.openai.com/static-rsc-4/OLpjz0UGO4iqdVu9QFnA-euRcmyZPjJBiVvWqly4ob0HQpwULzx_bMpKfLVh_tCmQxJ4JDHXbASIc733pholhjxx7henL3NLOe1UgEIbyAOSkUNPDYHpo83l3JMX1hQxMjaXkZuPX18ddo8SvLe3KeBRHrwD6prC2dxcGvoO6B-JlOKcZ0OGCEQR4QbdTSyv?purpose=fullsize)

### GitOps workflow

* Developer pushes Kubernetes manifests or Helm changes to Git.

* Argo CD continuously monitors the repository.

* Argo CD detects configuration differences.

* It synchronizes the desired state with the Kubernetes cluster.

* It reports application health and sync status.

### Deployment strategies

1\. Rolling deployment

In a rolling deployment, old pods are gradually replaced with new pods.

Example:

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 0
```

Advantages:

* Minimal downtime.

* No need for two complete environments.

Disadvantage:

\- Old and new versions run simultaneously during deployment.

2\. Blue-Green deployment

* Blue represents the current production version.

* Green represents the new version.

* I deploy and test Green.

* After validation, I switch traffic to Green.

Advantages:

* Quick rollback.

* Easy production validation.

Disadvantage:

\- Requires additional infrastructure capacity.

3\. Canary deployment

* Initially, I deploy the new version to a small percentage of users.

* I monitor latency, error rates and application health.

* If everything is good, I gradually increase traffic.

For example:

```text
5% → 20% → 50% → 100%
```

Tools include Argo Rollouts and service mesh traffic management.

4\. A/B deployment

* Two versions are exposed to different user groups.

* The application team compares user behavior and business metrics.

* The winning version can be selected based on results.

Difference: Canary focuses mainly on gradual risk-controlled rollout; A/B testing focuses on comparing different user experiences or business outcomes.

### Q23. Out of 25 microservices, 4 fail after deployment. Would you roll back all services? Why?

Answer:

No, I would not immediately roll back all 25 microservices.

I would first identify the dependency and impact of the four failing services.

1\. Identify failed services

I will check deployment status:

```bash
kubectl get deployments -A
kubectl get pods -A
```

2\. Identify dependencies

I will understand whether the failed services are independent or whether other services depend on them.

For example, if the payment service fails, checkout functionality may be affected.

3\. Check logs and metrics

I will investigate application logs, pod events, error rates and dependency failures.

4\. Roll back only affected services

If the new version is responsible, I will roll back the four affected services independently.

```bash
kubectl rollout undo deployment/payment-service
```

5\. Verify dependent services

I will check whether the remaining 21 services are functioning properly.

6\. Prevent further impact

I will pause additional deployments, communicate the incident and investigate the root cause.

However, if all services share a breaking API or database schema change, a coordinated rollback may be necessary.

My decision is always based on dependency analysis and business impact, not simply the number of failed services.

### Q24. How do you secure multi-cluster Kubernetes environments and isolate namespace traffic?

Answer:

For multi-cluster Kubernetes security, I focus on identity, network isolation, secrets, workload security and centralized monitoring.

1\. Cluster-level access control

* Use IAM authentication for EKS.

* Configure Kubernetes RBAC.

* Give users and service accounts only the permissions they require.

2\. Namespace isolation

I create separate namespaces for applications or teams.

For example:

```text
production
development
testing
monitoring
```

3\. Network Policies

I configure Network Policies to control pod-to-pod communication.

For example, only frontend pods can communicate with backend pods.

4\. Secrets management

I use AWS Secrets Manager and appropriate IAM integration.

I avoid storing production credentials directly in manifests.

5\. Container security

I follow:

* Non-root containers.

* Image vulnerability scanning.

* Read-only root filesystem where possible.

* Resource requests and limits.

* Restricted Linux capabilities.

6\. Centralized monitoring

I use Prometheus, Grafana, CloudWatch and centralized logging to monitor all clusters.

For stronger multi-cluster management, I can use tools such as Argo CD, AWS EKS management capabilities and centralized identity and policy controls.

### 3\. Docker & Containerization

### Q25. What different types of Dockerfiles have you worked with?

Answer:

In practical DevOps work, I commonly use different Dockerfile approaches depending on the application and deployment requirements.

1\. Single-stage Dockerfile

Used for simple applications.

```dockerfile
FROM node:20
WORKDIR /app
COPY . .
RUN npm install
CMD ["npm", "start"]
```

The same image contains dependencies and runtime components.

2\. Multi-stage Dockerfile

Used to reduce final image size.

```dockerfile
FROM node:20 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
CMD ["node", "dist/server.js"]
```

3\. Production Dockerfile

Includes:

* Specific base image.

* Non-root user.

* Dependency management.

* Multi-stage builds.

* Health checks where appropriate.

* Minimal runtime dependencies.

4\. Development Dockerfile

Used for local development with debugging tools, hot reload and development dependencies.

5\. Language-specific Dockerfiles

I have worked with or can design Dockerfiles for Node.js, Python, Java and other application runtimes.

The main objective is to make images lightweight, secure, reproducible and easy to deploy.

### Q26. Explain the complete process of containerizing an application.

Answer:

Containerization means packaging an application along with its dependencies into an image so it can run consistently across different environments.

My process is:

1\. Understand the application

I identify:

* Programming language.

* Application entry point.

* Dependencies.

* Required ports.

* Configuration.

* Runtime requirements.

2\. Create Dockerfile

I write the Dockerfile with the required base image, dependencies and startup command.

3\. Create .dockerignore

I exclude unnecessary files:

```text
node_modules
.git
.env
coverage
logs
```

4\. Build the image

```bash
docker build -t myapp:v1 .
```

5\. Test locally

```bash
docker run -d -p 3000:3000 myapp:v1
```

I verify:

```bash
docker ps
docker logs <container-id>
```

6\. Push to registry

I tag and push the image to Amazon ECR.

```bash
docker tag myapp:v1 \
  <account-id>.dkr.ecr.<region>.amazonaws.com/myapp:v1
```

After ECR authentication:

```bash
docker push \
  <account-id>.dkr.ecr.<region>.amazonaws.com/myapp:v1
```

Then I deploy it on EKS using Kubernetes Deployment and Service manifests.

Finally, I verify pod health, service connectivity and application functionality.

### Q27. Write and explain a production-ready Node.js Dockerfile.

Answer:

For a production Node.js application, I prefer a multi-stage Dockerfile.

Example:

```dockerfile
# Stage 1: Dependency installation
FROM node:20-alpine AS builder

WORKDIR /app

COPY package*.json ./

RUN npm ci

# Copy application source
COPY . .

# Build application
RUN npm run build

# Stage 2: Production image
FROM node:20-alpine AS production

WORKDIR /app

ENV NODE_ENV=production

COPY package*.json ./

RUN npm ci --omit=dev && \
    npm cache clean --force

COPY --from=builder /app/dist ./dist

# Create non-root user
USER node

EXPOSE 3000

CMD ["node", "dist/server.js"]
```

### Explanation

1\. Multi-stage build

The first stage installs dependencies and builds the application.

The second stage contains only the production runtime and required application files.

2\. Alpine image

I use a lightweight base image where application compatibility permits.

3\. npm ci

It installs dependencies based on the lock file, providing more reproducible builds.

4\. Production environment

```dockerfile
ENV NODE_ENV=production
```

This enables production-specific application behavior.

5\. Non-root user

```dockerfile
USER node
```

This reduces security risk because the application does not run as root.

6\. Startup command

```dockerfile
CMD ["node", "dist/server.js"]
```

This starts the Node.js application.

Additional best practices:

* Pin base image versions or digests.

* Scan images for vulnerabilities.

* Never copy `.env` files or secrets into the image.

* Use a `.dockerignore` file.

* Add appropriate health checks at the orchestration layer.

* Run as a non-root user.

* Use a minimal runtime image.

* Consider graceful shutdown handling.

### Q28. What Dockerfile best practices and image optimization techniques do you follow?

Answer:

I follow these practices:

1\. Use lightweight base images

I use Alpine or slim images when compatible with the application.

2\. Use multi-stage builds

I separate build-time dependencies from runtime dependencies.

3\. Optimize Docker layer caching

I copy dependency files first.

```dockerfile
COPY package*.json ./
RUN npm ci
COPY . .
```

This prevents reinstalling dependencies when only source code changes.

4\. Use .dockerignore

I exclude unnecessary files such as:

* `.git`.

* `node_modules`.

* Logs.

* Temporary files.

* Local configuration files.

5\. Avoid unnecessary packages

I install only the packages required at runtime.

6\. Improve security

* Use non-root users.

* Scan images using tools such as Trivy.

* Avoid hardcoded credentials.

* Pin image versions.

* Use trusted base images.

7\. Optimize image size

I clean package caches and remove unnecessary build dependencies.

8\. Use image tagging properly

I prefer immutable version tags or commit SHA-based tags instead of relying only on `latest`.

### 4\. Terraform & Infrastructure as Code

### Q29. How would you design reusable Terraform modules for 50+ teams?

Answer:

For 50+ teams, I would design a centralized Terraform module repository with standardized, reusable modules.

![How Terraform’s partial backend configuration enables infrastructure automation at scale  | Thoughtworks United States](https://images.openai.com/static-rsc-4/yHyPSXYQl4OZEmQvLHBCGgzz2xbrc0CT2FERMvx5-GqL2CMzUxZWu2CL9dbGdBaIdPulPeqs_ARoHWkFb5ZKnW0wP-ztzcH-_Jx-KuRnqf-b0pLUOiUnAEd-lDNu1Kdfp3cn6LLCXQ6sexvc_tIfFLiqGwaivef2gSCgGs6-Cm5ekZoFnD5tqVxIevo2ohwh?purpose=fullsize)

1\. Centralized module repository

I will create separate modules for:

```text
terraform-modules/
├── vpc/
├── eks/
├── ec2/
├── rds/
├── iam/
├── s3/
├── alb/
└── security-group/
```

2\. Input variables

Each module will expose configurable variables.

For example, the VPC module can accept:

```hcl
variable "vpc_cidr" {
  type = string
}

variable "environment" {
  type = string
}
```

3\. Outputs

I will expose required values such as:

* VPC ID.

* Subnet IDs.

* Security Group IDs.

* Cluster endpoint.

4\. Versioning

I will use Git tags or Terraform Registry versioning to maintain module versions.

For example:

```hcl
module "vpc" {
  source = "git::https://github.com/company/terraform-modules.git//vpc?ref=v1.2.0"
}
```

5\. Standardization

I will enforce:

* Naming conventions.

* Mandatory tags.

* Encryption defaults.

* Security policies.

* Standard logging.

* Approved resource configurations.

6\. CI/CD

I will integrate GitHub Actions with Terraform:

```text
Format → Validate → Security Scan → Plan → Approval → Apply
```

This way, multiple teams can use the same tested modules while maintaining their own configurations.

### Q30. What is your preferred Terraform repository structure?

Answer:

I prefer separating reusable modules from environment-specific root configurations.

Example:

```text
terraform/
│
├── modules/
│   ├── vpc/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   └── versions.tf
│   │
│   ├── eks/
│   ├── rds/
│   └── iam/
│
├── environments/
│   ├── dev/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── terraform.tfvars
│   │
│   ├── uat/
│   └── prod/
│
├── backend/
│
└── README.md
```

Explanation:

* `modules/`: Contains reusable infrastructure components.

* `environments/`: Contains environment-specific configurations.

* `main.tf`: Defines infrastructure resources and module calls.

* `variables.tf`: Defines input variables.

* `outputs.tf`: Exposes useful outputs.

* `terraform.tfvars`: Stores environment-specific values.

* `versions.tf`: Defines Terraform and provider versions.

For production, I prefer separate state files for independent infrastructure components or environments, depending on dependency and operational boundaries.

I also maintain module versions and avoid making every environment depend on an unpinned module branch.

### Q31. How do you maintain different Terraform configurations for multiple customers or environments?

Answer:

I maintain separate environment-specific configurations while reusing common Terraform modules.

1\. Reusable modules

I create common modules for VPC, EC2, EKS, RDS and IAM.

2\. Separate configurations

For example:

```text
customers/
├── customer-a/
│   ├── dev/
│   ├── uat/
│   └── prod/
│
├── customer-b/
│   ├── dev/
│   ├── uat/
│   └── prod/
```

3\. Environment-specific variables

Each customer and environment will have separate variables.

Example:

```hcl
environment = "production"
region      = "ap-south-1"
```

4\. Separate state files

I maintain independent state for each customer/environment combination.

5\. Access control

I use separate AWS accounts or roles where required to isolate customer infrastructure.

6\. CI/CD automation

I use GitHub Actions with environment-specific workflows and approvals.

For example, production applies require manual approval.

This structure provides isolation, reusability and easier maintenance.

### Q32. How would you manage Terraform state for 10 customers across 30 environments?

Answer:

For 10 customers and three environments each, I would manage 30 independent Terraform state files.

1\. Centralized S3 backend

I will store state files in a dedicated S3 bucket.

Example:

```text
terraform-state-bucket/
├── customer-a/dev/terraform.tfstate
├── customer-a/uat/terraform.tfstate
├── customer-a/prod/terraform.tfstate
├── customer-b/dev/terraform.tfstate
└── ...
```

2\. State locking

For a new deployment, I would prefer S3 native state locking if supported by the Terraform version.

For existing setups, DynamoDB-based locking is also common, but it is deprecated for newer Terraform S3 backend configurations.

3\. Enable versioning

I enable S3 versioning so previous state versions can be recovered if needed.

4\. Enable encryption

I use SSE-KMS or SSE-S3 for state encryption.

5\. Access control

I use IAM roles to restrict access to the appropriate customer/environment state paths.

6\. Backup and recovery

I configure appropriate backup, retention and recovery procedures.

Example backend configuration:

```hcl
terraform {
  backend "s3" {
    bucket       = "company-terraform-state"
    key          = "customer-a/prod/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

Important: Terraform state may contain sensitive information, so I never expose it publicly or commit it to Git.

### Q33. Which Terraform functions do you commonly use and why?

Answer:

I commonly use the following Terraform functions.

| Function       | Purpose                     | Example                          |
| -------------- | --------------------------- | -------------------------------- |
| lookup()       | Get map value               | lookup(var.tags, "env", "dev")   |
| element()      | Get element from list       | element(var.azs, 0)              |
| length()       | Count elements              | length(var.subnets)              |
| join()         | Join strings                | join(",", var.subnets)           |
| split()        | Split string                | split(",", var.names)            |
| merge()        | Combine maps                | merge(var.tags, local.tags)      |
| flatten()      | Flatten nested lists        | flatten(var.subnet_list)         |
| concat()       | Combine lists               | concat(var.list1, var.list2)     |
| file()         | Read file contents          | file("policy.json")              |
| templatefile() | Render templates            | templatefile("user_data.sh", {}) |
| cidrsubnet()   | Calculate subnet CIDRs      | cidrsubnet("10.0.0.0/16", 8, 1)  |
| try()          | Handle expression errors    | try(var.config.name, "default")  |
| coalesce()     | Select first non-null value | coalesce(var.name, "default")    |

Example:

```hcl
locals {
  common_tags = {
    Environment = var.environment
    Project     = var.project
  }

  final_tags = merge(
    local.common_tags,
    var.additional_tags
  )
}
```

I use these functions to make Terraform configurations dynamic, reusable and easier to maintain.

### 5\. CI/CD, GitHub Actions & Jenkins

### Q34. Jenkins shows "No space left on device." How do you troubleshoot?

Answer:

First, I will identify whether the issue is caused by disk space, inode exhaustion, Docker storage or Jenkins workspace growth.

1\. Check disk usage

```bash
df -h
```

This shows filesystem utilization.

2\. Check inode usage

```bash
df -i
```

Sometimes disk space is available, but the system has exhausted inodes because of too many small files.

3\. Identify large directories

```bash
sudo du -sh /var/lib/jenkins/*
```

Check:

```bash
du -sh /var/lib/jenkins/workspace/*
```

4\. Check Docker storage

```bash
docker system df
```

Identify unused images, containers and build cache.

5\. Clean unnecessary files

After verifying that they are not needed for active builds or recovery:

```bash
docker image prune -a
```

I will also clean old Jenkins workspaces and archived artifacts according to retention requirements.

6\. Long-term solution

* Configure Jenkins build retention.

* Use workspace cleanup.

* Move large artifacts to S3.

* Increase disk capacity if required.

* Monitor disk utilization using CloudWatch or Prometheus.

I never delete Jenkins jobs, configuration or build artifacts blindly because it can impact ongoing deployments.

### Q35. How would you improve deployment efficiency and reduce deployment time?

Answer:

I would optimize the complete CI/CD pipeline rather than focusing only on the deployment stage.

1\. Parallel execution

I run independent pipeline stages in parallel.

For example:

```text
       ┌── Unit Tests
Build ──┼── SonarQube
       └── Security Scan
```

2\. Docker build optimization

* Use multi-stage builds.

* Optimize layer caching.

* Use BuildKit.

* Avoid installing unnecessary dependencies.

3\. Dependency caching

I configure caching for dependencies such as npm, Maven or Python packages.

4\. Optimize testing

I separate fast unit tests from longer integration and end-to-end tests.

5\. Deployment strategy

I use rolling or canary deployment depending on the application requirements.

6\. Infrastructure optimization

I use self-hosted runners or appropriately sized runners to avoid resource bottlenecks.

I also use prebuilt images and reusable workflows.

7\. Monitoring

I measure pipeline execution time and identify the slowest stages.

This way, I reduce deployment time while maintaining security and quality checks.

### Q36. Design a CI/CD pipeline for applications deployed on EKS.

Answer:

I would design the pipeline using GitHub Actions or Jenkins for CI and Argo CD for GitOps-based CD.

![Complete CI/CD Pipeline GitHub Actions, GitHub, SonarCloud, Docker, Trivy & Amazon ECR & EKS | by Hasnain Hakim | Medium](https://images.openai.com/static-rsc-4/6RgXf2us4Xbo2U70KGgbOhlay7OCoGUY_H9w5UWkHMdROiZOge_DFD7XVR8ag3MEY_9qsDDSyv5tMgVoCJv3Kr-cDjMIKxI4tLmIGrw0f-XKm0HaytoA69BV__CVWRwt9-teqOpOO7JQXaR854WY_MzyUvvTwOaUBjkLtjlSMUdJuBoSKNupBjqXY9e8_KDy?purpose=fullsize)

### Pipeline flow

```text
Developer Push
      |
      v
GitHub Repository
      |
      v
CI Pipeline
      |
      v
Code Checkout
      |
      v
Dependency Installation
      |
      v
Unit Testing
      |
      v
SonarQube Analysis
      |
      v
Security Scanning
      |
      v
Docker Build
      |
      v
Image Scan
      |
      v
Push Image to ECR
      |
      v
Update Kubernetes Manifest
      |
      v
GitOps Repository
      |
      v
Argo CD
      |
      v
EKS Deployment
      |
      v
Health Check
```

1\. Source code checkout

The pipeline checks out the latest application code.

2\. Build and testing

It installs dependencies, builds the application and executes unit tests.

3\. Code quality

SonarQube performs static code analysis.

I configure Quality Gates to prevent poor-quality code from moving forward.

4\. Security scanning

I integrate tools such as Trivy for container image and dependency scanning.

5\. Docker image creation

I build the application image and tag it using the commit SHA.

6\. Push to ECR

I authenticate using an IAM role and push the image to Amazon ECR.

7\. GitOps deployment

I update the image tag in the deployment repository.

Argo CD detects the change and synchronizes the Kubernetes cluster.

8\. Post-deployment validation

I check pod status, rollout status, ALB health and application response.

```bash
kubectl rollout status deployment/myapp
```

For production, I include manual approvals and rollback mechanisms.

### Q37. How would you design a central pipeline that triggers deployments for six microservices?

Answer:

I would create a centralized CI/CD pipeline with reusable workflows and service-specific deployment configurations.

1\. Maintain a common repository

I can maintain all six microservices in a monorepo or separate repositories.

2\. Identify changed services

In a monorepo, I will use path filters.

For example:

```text
services/
├── user-service/
├── order-service/
├── payment-service/
├── inventory-service/
├── notification-service/
└── product-service/
```

3\. Build independent services

Only the changed services will be built unless a shared dependency requires rebuilding others.

4\. Use reusable workflows

I will create one reusable workflow for:

* Build.

* Test.

* SonarQube.

* Docker build.

* Security scan.

* ECR push.

5\. Deploy independently

Each service will have its own Kubernetes Deployment and Helm values.

6\. Monitor deployment

The pipeline will track deployment results for all six services.

For example:

```text
User Service       SUCCESS
Order Service      SUCCESS
Payment Service    FAILED
Inventory Service  SUCCESS
Notification       SUCCESS
Product Service    SUCCESS
```

If one service fails, I can roll back that service independently unless there is a shared dependency or incompatible interface change.

### Q38. How do you detect which microservice failed during deployment?

Answer:

I use deployment-level status, pod events, application logs and monitoring.

1\. Check all deployments

```bash
kubectl get deployments -A
```

2\. Check rollout status

```bash
kubectl rollout status deployment/payment-service
```

3\. Check pod status

```bash
kubectl get pods -n production
```

4\. Check deployment details

```bash
kubectl describe deployment payment-service
```

5\. Check application logs

```bash
kubectl logs <pod-name> -n production
```

6\. Check Argo CD

In Argo CD, I can identify which application is OutOfSync, Degraded or in a failed sync state.

I also configure the CI/CD pipeline to capture deployment status separately for each microservice.

This makes it easier to identify and troubleshoot failures without affecting healthy services.

### Q39. How do you secure GitHub Actions workflows?

Answer:

I follow security best practices at both repository and workflow levels.

1\. Secure secrets

I store credentials in GitHub Secrets or use OIDC to obtain short-lived AWS credentials.

I avoid hardcoded access keys.

2\. Use OIDC

Instead of storing permanent AWS credentials, I configure GitHub OIDC with an AWS IAM role.

3\. Least privilege

I configure minimum required permissions.

```yaml
permissions:
  id-token: write
  contents: read
```

4\. Pin third-party actions

I prefer pinning third-party actions to full commit SHAs instead of relying on mutable tags.

5\. Protect branches

I configure:

* Branch protection.

* Pull request reviews.

* Required status checks.

* Restricted production deployment permissions.

6\. Security scanning

I use dependency scanning, code scanning and container image scanning.

7\. Environment protection

I configure production environments with required reviewers and deployment restrictions.

This reduces the possibility of unauthorized deployments and credential exposure.

### Q40. What security best practices do you follow in AWS and Jenkins?

Answer:

I follow security at the identity, infrastructure, pipeline and application levels.

AWS security:

* IAM least privilege.

* MFA for privileged access.

* Private subnets for application and database workloads.

* Security Groups with restricted access.

* KMS encryption for sensitive data.

* Secrets Manager for credentials.

* CloudTrail and GuardDuty for monitoring.

Jenkins security:

* Configure role-based access control.

* Restrict administrator access.

* Store credentials in Jenkins Credentials Store.

* Use secure agents and isolated build environments.

* Keep Jenkins and plugins updated.

* Restrict inbound network access.

* Avoid exposing secrets in console logs.

CI/CD security:

* SonarQube for code quality and static analysis.

* Trivy for vulnerability scanning.

* Dependency scanning.

* Approval gates for production.

* Immutable artifact management.

I also review access permissions regularly and investigate suspicious activities.

### Q41. How do you integrate SonarQube with Jenkins and enforce Quality Gates?

Answer:

SonarQube helps identify code quality issues, bugs, vulnerabilities and security hotspots.

1\. Configure SonarQube

I install and configure SonarQube and create a project.

2\. Configure Jenkins integration

I install the SonarQube Scanner plugin and configure the SonarQube server in Jenkins.

3\. Configure credentials

I create a SonarQube token and securely store it in Jenkins Credentials.

4\. Configure pipeline

Example:

```groovy
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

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

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate(
                        abortPipeline: true
                    )
                }
            }
        }
    }
}
```

5\. Configure Quality Gate

I define conditions for:

* New code coverage.

* Bugs.

* Vulnerabilities.

* Code smells.

* Security hotspots review.

6\. Pipeline enforcement

If the Quality Gate fails, Jenkins stops the pipeline.

The application will not proceed to deployment until the quality issues are addressed or an approved exception is provided.

### Q42. Explain Ansible playbooks you have created or managed.

Answer:

Ansible is an automation and configuration management tool used to perform repetitive infrastructure and application configuration tasks.

I use YAML-based playbooks to automate server administration.

Example: Installing and starting Nginx

```yaml
---
- name: Install and configure Nginx
  hosts: webservers
  become: yes

  tasks:

    - name: Update packages
      apt:
        update_cache: yes

    - name: Install Nginx
      apt:
        name: nginx
        state: present

    - name: Start Nginx
      service:
        name: nginx
        state: started
        enabled: yes
```

Explanation:

* `hosts`: Defines target servers.

* `become`: Executes tasks with elevated privileges.

* `tasks`: Contains automation steps.

* `apt`: Installs required packages.

* `service`: Manages service state.

Other automation scenarios:

* Installing packages.

* Creating users.

* Configuring SSH.

* Updating configuration files.

* Restarting services.

* Deploying application artifacts.

* Performing patch management.

Run command:

```bash
ansible-playbook -i inventory.ini nginx.yml
```

For production, I use Ansible Vault for sensitive information and validate playbooks before executing them.

### 6\. Linux Troubleshooting

### Q43. A Linux server is slow. How would you troubleshoot it?

Answer:

If a Linux server is slow, I will investigate CPU, memory, disk, network and application performance.

1\. Check system load

```bash
uptime
```

This shows load averages.

I compare load average with the number of CPU cores and check whether the system is overloaded.

2\. Check CPU utilization

```bash
top
```

Or:

```bash
htop
```

I identify processes consuming high CPU.

3\. Check memory

```bash
free -h
```

I check memory usage and swap utilization.

4\. Check disk

```bash
df -h
```

```bash
iostat -xz 1 5
```

I check disk capacity, I/O utilization and disk latency.

5\. Check network

```bash
ss -tulnp
```

```bash
sar -n DEV 1 5
```

I investigate network utilization and connection issues.

6\. Check logs

```bash
journalctl -xe
```

```bash
dmesg
```

I look for kernel errors, application failures and resource exhaustion.

After identifying the bottleneck, I fix it and verify system performance.

### Q44. Linux disk space is full. How do you troubleshoot and fix it?

Answer:

1\. Check filesystem utilization

```bash
df -h
```

This identifies which filesystem is full.

2\. Identify large directories

```bash
du -sh /* 2>/dev/null
```

3\. Identify large files

```bash
find /var -type f -size +500M
```

4\. Check inode utilization

```bash
df -i
```

5\. Clean unnecessary files

Depending on the findings:

* Remove old temporary files.

* Clean package caches.

* Remove obsolete logs after verifying retention.

* Remove unused Docker images.

* Archive older data.

6\. Verify

```bash
df -h
```

I also investigate why disk usage increased and configure log rotation or monitoring to prevent recurrence.

Important: If a deleted file is still held open by a running process, `df` may not show the expected space recovery. I will investigate using:

```bash
sudo lsof +L1
```

### Q45. Logs are consuming excessive disk space. What would you do?

Answer:

I would first identify which application or service is generating excessive logs.

1\. Identify large log directories

```bash
du -sh /var/log/*
```

2\. Identify large log files

```bash
find /var/log -type f -size +100M
```

3\. Check active log files

```bash
lsof | grep /var/log
```

I will identify whether a process is generating excessive logs.

4\. Configure log rotation

I use `logrotate` to rotate and compress old logs.

Example:

```text
/var/log/myapp/*.log {
    daily
    rotate 7
    compress
    missingok
    notifempty
    copytruncate
}
```

5\. Centralize logging

I can forward logs to CloudWatch Logs, OpenSearch or another centralized logging platform.

6\. Prevent recurrence

I configure:

* Log retention policies.

* Log levels.

* Disk utilization alerts.

* Log rotation.

* Monitoring for unusually high log generation.

I avoid blindly deleting active log files because this can cause unexpected application behavior.

### 7\. Production Support, Incident Management & Reliability

### Q46. How would you reduce recurring production incidents?

Answer:

My approach is to move from reactive incident handling to proactive problem management.

1\. Identify recurring incidents

I review incident tickets, monitoring alerts and historical logs.

I identify patterns and repeated failure points.

2\. Perform Root Cause Analysis

I use the 5 Whys or Fishbone analysis to identify the actual reason.

3\. Automate repetitive operations

I automate manual activities using:

* Terraform.

* Ansible.

* Jenkins.

* GitHub Actions.

* Python and Shell scripting.

4\. Improve monitoring

I configure useful alerts for:

* High CPU and memory.

* Application latency.

* Error rates.

* Pod restarts.

* Database availability.

* Disk utilization.

5\. Improve deployment reliability

I introduce automated testing, canary deployment and rollback procedures.

6\. Create preventive actions

I document runbooks, conduct post-incident reviews and track corrective actions.

This way, I reduce repeated failures and improve system reliability.

### Q47. Explain the difference between HTTP 401 and HTTP 403 with troubleshooting examples.

Answer:

Both are HTTP client error codes, but they indicate different problems.

| HTTP 401                                       | HTTP 403                                            |
| ---------------------------------------------- | --------------------------------------------------- |
| Unauthorized                                   | Forbidden                                           |
| Authentication is missing or invalid           | Access is not permitted                             |
| User identity cannot be properly authenticated | User may be authenticated but lacks permission      |
| Token may be missing or expired                | IAM/RBAC/application permission may be insufficient |

Example of HTTP 401:

Suppose an application requires a JWT token.

If the user sends an expired token, the application can return 401.

Troubleshooting:

* Check Authorization header.

* Verify token expiration.

* Check token signature.

* Verify authentication configuration.

Example of HTTP 403:

Suppose a user successfully logs in but tries to access an administrator API.

The application returns 403 because the user does not have the required role.

Troubleshooting:

* Check user roles.

* Check IAM permissions.

* Check Kubernetes RBAC if applicable.

* Check application authorization rules.

Practical example:

```bash
curl -H "Authorization: Bearer <token>" \
https://api.example.com/admin
```

A 401 means authentication failed or was not accepted. A 403 means access was denied.

### Q48. Describe a P1 production outage you handled from start to finish.

Answer:

For this question, use an incident you have actually handled. Do not claim a fictional incident as personal experience.

Here is a sample scenario you can adapt to your real experience.

Scenario: Production application became unavailable after deployment.

1\. Incident identification

We received an alert that the production application was returning HTTP 503 errors.

I acknowledged the alert and started investigating.

2\. Initial investigation

I checked:

```bash
kubectl get pods -n production
```

I found that some application pods were in CrashLoopBackOff.

3\. Root cause analysis

I checked application logs:

```bash
kubectl logs <pod-name> -n production
```

The logs indicated that the application was unable to connect to the database because of an incorrect configuration introduced during deployment.

4\. Immediate mitigation

Since the previous application version was healthy, I coordinated with the team and rolled back the deployment.

```bash
kubectl rollout undo deployment/<deployment-name>
```

5\. Verification

I verified:

* All pods were Ready.

* ALB targets were healthy.

* Application APIs were responding.

* Error rates returned to normal.

6\. RCA and prevention

After service recovery, I documented the root cause and preventive actions.

We introduced configuration validation, deployment health checks and improved monitoring.

Closing statement:

My priority during a P1 incident is service restoration first, followed by root cause analysis and preventive action.

### Q49. What roles and responsibilities do you perform during deployments?

Answer:

My deployment responsibilities cover preparation, execution, monitoring and post-deployment validation.

1\. Deployment preparation

I review deployment requirements, change tickets, release notes and implementation plans.

2\. Pipeline execution

I monitor Jenkins or GitHub Actions pipelines and verify build and test results.

3\. Infrastructure readiness

I verify that required infrastructure, Kubernetes resources, secrets and configurations are available.

4\. Deployment execution

I deploy the application using Helm, Kubernetes manifests or Argo CD.

5\. Post-deployment validation

I check pod health, application logs, ALB target health and API responses.

6\. Rollback and communication

If deployment fails, I coordinate rollback and communicate status to the relevant teams.

I also document deployment results and any issues encountered.

### Q50. How do you perform zero-downtime deployments?

Answer:

Zero-downtime deployment means releasing a new application version without interrupting service availability.

I achieve this through multiple replicas, health checks and controlled traffic management.

1\. Run multiple replicas

```yaml
spec:
  replicas: 3
```

2\. Configure readiness probes

Only healthy and ready pods should receive traffic.

3\. Configure rolling deployment

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 0
```

4\. Graceful shutdown

I configure the application to stop accepting new requests and finish existing requests before termination.

I also configure an appropriate `terminationGracePeriodSeconds` and preStop behavior if required.

5\. Maintain backward compatibility

Database schema changes should support both old and new application versions during the rollout.

I prefer expand-and-contract database migration strategies.

6\. Monitor deployment

I monitor application latency, error rates and pod readiness.

If the new version causes issues, I roll back to the previous version.

This way, I maintain application availability throughout deployment.

### Q51. When would you choose EC2, Docker or Kubernetes?

Answer:

These technologies solve different problems, so I select them based on application requirements.

| EC2                                     | Docker                                      | Kubernetes                                      |
| --------------------------------------- | ------------------------------------------- | ----------------------------------------------- |
| Virtual machine                         | Containerization platform                   | Container orchestration platform                |
| Provides OS-level infrastructure        | Packages application and dependencies       | Manages containerized workloads                 |
| Suitable for traditional workloads      | Suitable for portable application packaging | Suitable for large-scale container environments |
| Manual or automated instance management | Container lifecycle management              | Automated scheduling and scaling                |

When I choose EC2:

* Traditional applications.

* Applications requiring OS-level control.

* Workloads that do not need container orchestration.

When I choose Docker:

* Applications that need consistent environments.

* Microservices.

* CI/CD packaging.

* Local development and testing.

When I choose Kubernetes:

* Multiple containerized applications.

* Automatic scaling.

* Self-healing.

* Service discovery.

* Rolling deployments.

* Large-scale microservices.

Example:

If I have a simple application, EC2 may be sufficient.

If I want to package it consistently, I use Docker.

If I have multiple microservices requiring automated scheduling, scaling and self-healing, I use Kubernetes such as Amazon EKS.

### Q52. Explain your current project architecture.

Answer:

Based on the project responsibilities you have described previously, you can explain your architecture in the following way. Adjust the details to match your actual implementation.

![End-to-end CI/CD on EKS: GitHub Actions, OIDC, and ArgoCD GitOps | by Ibrahim Cisse | Apr, 2026 | Medium](https://images.openai.com/static-rsc-4/PULb2DoKN8P0-g8OMJ16PuR7olM-BvQl_iDYbQDDpRDZfLnhQvyOqqyURUzo59cvfNs_rRzs4jrAxULZKvEJnNHt20a7CLcbQENfT__OWJKu7B6t3jh2VknLzoRsMt21hFiCeZw0WFGvW2SaMEbaX4aKrRafna2WbYiKO08F8iyQ0RhaKIuBbFrbZ7La6xwJ?purpose=fullsize)

"In my current project, I am working as part of the BizOps/SRE team, where we manage AWS-based applications across multiple environments such as Development, Stage, UAT and Production.

Our infrastructure and deployment process is largely automated."

1\. Cloud infrastructure

* We use AWS as our primary cloud provider.

* We manage application infrastructure across multiple environments.

* We use services such as EKS, EC2, IAM, VPC, S3 and CloudWatch depending on workload requirements.

2\. Infrastructure as Code

* We maintain a centralized Terraform module repository in GitHub.

* We use reusable modules to provision and manage infrastructure.

* We maintain environment-specific configurations.

3\. CI/CD automation

* We use GitHub Actions for CI/CD automation.

* We maintain workflows for Terraform validation, planning and deployment.

* We manage runner infrastructure for executing workflows.

4\. Kubernetes deployment

* Applications are deployed on Kubernetes/EKS.

* We maintain Kubernetes configurations and deployment manifests.

* We use Argo CD for GitOps-based application synchronization.

5\. Monitoring and operations

* We monitor application and infrastructure health.

* We investigate pod failures, deployment issues and connectivity problems.

* We support production incidents and coordinate with application teams.

6\. My responsibilities

"My major responsibilities include Terraform module maintenance, CI/CD pipeline management, GitHub Actions runner support, Argo CD configuration, Kubernetes troubleshooting and production support."

Closing:

"This architecture helps us standardize infrastructure provisioning, automate deployments and maintain consistency across different environments."

### Q53. How would you design a highly available and scalable application?

Answer:

I would design the application using a distributed, multi-AZ architecture with independent application scaling and managed database services.

1\. DNS and traffic management

* Route 53 for DNS.

* CloudFront for content delivery.

* AWS WAF for web application protection.

2\. Load balancing

* ALB distributes incoming traffic across application targets.

* Health checks remove unhealthy targets.

3\. Application layer

* Deploy application containers on EKS.

* Run multiple replicas across different Availability Zones.

* Use HPA for pod scaling.

4\. Infrastructure scaling

* Use Karpenter or Cluster Autoscaler for node scaling.

* Configure resource requests and limits.

* Use appropriate instance types.

5\. Database layer

* Use RDS Multi-AZ or Aurora.

* Use read replicas for read-heavy workloads where appropriate.

* Use Redis caching for frequently accessed data.

6\. Monitoring and disaster recovery

* CloudWatch and Prometheus for monitoring.

* Automated backups.

* Multi-region disaster recovery if required by the business.

I would also define the required SLA, RTO and RPO before deciding the final architecture.

### Q54. Explain how you handle a production issue from beginning to end.

Answer:

I follow a structured incident management process.

1\. Incident detection

I identify the issue through monitoring alerts, customer complaints or incident tickets.

2\. Assess impact and severity

I identify:

* Affected application.

* Number of affected users.

* Business impact.

* Severity and priority.

3\. Investigation

I check infrastructure metrics, application logs, Kubernetes events, database health and network connectivity.

4\. Mitigation

My first priority is restoring service.

Depending on the situation, I may:

* Restart an unhealthy component if appropriate.

* Scale application pods.

* Roll back a deployment.

* Correct configuration.

* Fail over to a healthy component.

5\. Verification and communication

I verify application health and communicate updates to stakeholders.

6\. RCA and prevention

I document the root cause, timeline, impact and corrective actions.

I also update monitoring, automation and runbooks to prevent recurrence.

### Q55. After fixing an incident, how do you prevent recurrence?

Answer:

After resolving an incident, I perform a post-incident review.

1\. Identify the root cause

I investigate what actually caused the issue instead of stopping at the immediate symptom.

2\. Perform RCA

I use the 5 Whys technique.

For example:

* Why did the application fail? Database connection failed.

* Why did the connection fail? Connection pool was exhausted.

* Why was the pool exhausted? Traffic increased beyond the configured capacity.

* Why was there no protection? No appropriate connection monitoring or scaling.

* What is the corrective action? Tune connection pooling and add monitoring.

3\. Introduce preventive measures

I improve application configuration, infrastructure or deployment processes.

4\. Add monitoring

I configure alerts for the failure indicators.

5\. Automate repetitive fixes

Where appropriate, I automate health checks, cleanup and recovery procedures.

6\. Update documentation

I update runbooks and share findings with the team.

### Q56. Explain your production change management process.

Answer:

I follow a controlled change management process to reduce production deployment risks.

1\. Change request

The application team raises a change request with the scope, purpose and implementation details.

2\. Impact analysis

I identify affected services, dependencies, risks and possible downtime.

3\. Approval

The required technical and business approvals are obtained according to the organization's change policy.

4\. Implementation plan

I prepare:

* Deployment steps.

* Validation steps.

* Rollback plan.

* Required communication.

5\. Execute change

I execute the deployment during the approved change window.

I monitor the pipeline and application health.

6\. Post-change validation

I verify application functionality, infrastructure health and monitoring.

I update the change ticket with the final result.

For emergency changes, I follow the organization's emergency change procedure rather than bypassing approval controls.

### Q57. A customer requires an older application version. How would you deploy it?

Answer:

First, I will understand why the customer requires the older version and confirm that the version is still supported and secure.

1\. Identify the requested version

I will check the image registry or artifact repository.

For example:

```text
myapp:v1.5
myapp:v1.6
myapp:v2.0
```

2\. Check compatibility

I will verify:

* Database compatibility.

* Configuration compatibility.

* API dependencies.

* Security vulnerabilities.

* Infrastructure requirements.

3\. Deploy the specific version

For Kubernetes:

```yaml
containers:
  - name: myapp
    image: myapp:v1.5
```

4\. Use separate configuration

If required, I will maintain customer-specific Helm values or deployment configurations.

5\. Validate

I will verify application health, connectivity and customer-specific functionality.

6\. Document

I will document the deployed version and any limitations.

I will avoid using an old version if it contains a critical security vulnerability without the necessary risk approval.

### Q58. How would you upgrade an application from version 10 to 11, 12 and later versions?

Answer:

I prefer a controlled, incremental upgrade approach rather than upgrading directly to the latest version without checking compatibility.

1\. Review release notes

I check changes between versions, deprecated features, API compatibility and database migration requirements.

2\. Validate dependencies

I check compatibility with:

* Database schema.

* External APIs.

* Libraries.

* Runtime versions.

* Infrastructure components.

3\. Test in lower environments

I deploy version 11 in Development and UAT.

I perform functional, integration, regression and performance testing.

4\. Deploy using a controlled strategy

I use rolling, blue-green or canary deployment depending on the application requirements.

5\. Monitor and validate

I monitor application errors, latency, resource utilization and business functionality.

6\. Repeat for later versions

Once version 11 is stable, I proceed to version 12 and subsequent versions based on the supported upgrade path.

Important: Some products require intermediate versions or specific database migration sequences. I always follow the vendor's upgrade documentation.

### Q59. How do you handle multiple production issues simultaneously?

Answer:

I prioritize issues based on business impact, severity and urgency.

1\. Assess severity

I identify which issues are P1, P2 or P3.

For example:

* P1: Complete production outage.

* P2: Major functionality unavailable.

* P3: Limited impact or minor issue.

2\. Prioritize critical incidents

I focus on issues affecting the highest number of users or critical business functionality.

3\. Delegate responsibilities

I coordinate with application, database, networking and infrastructure teams.

Different team members can investigate separate issues in parallel.

4\. Maintain communication

I provide regular updates to stakeholders and incident managers.

5\. Track every issue

I maintain incident tickets and ensure that no issue is missed.

6\. Verify and document

After resolving each issue, I verify service recovery and document the resolution.

My priority is to restore critical business services first without losing visibility of the other incidents.

### Q60. How do you handle team conflicts during a production outage?

Answer:

During a production outage, my priority is service restoration rather than discussing blame.

1\. Stay calm

I focus on technical facts and avoid emotional arguments.

2\. Establish clear ownership

I identify who is responsible for application, infrastructure, database and network investigation.

3\. Focus on evidence

I use logs, monitoring metrics and recent deployment changes instead of assumptions.

4\. Communicate clearly

I keep everyone updated about the current findings, impact and next actions.

5\. Escalate when required

If teams disagree about the root cause or mitigation, I involve the incident manager or technical lead.

6\. Conduct a blameless review

After recovery, I discuss what happened and identify preventive actions without blaming individuals.

This way, the team remains focused on resolving the incident and restoring production services.

### Q61. Why should we hire you?

Answer:

"You should hire me because I have practical experience in DevOps, AWS infrastructure, Kubernetes and CI/CD automation.

I have worked on infrastructure automation using Terraform, where I understand reusable modules and environment-specific configurations.

I also have experience with GitHub Actions, CI/CD workflows, runner management and Argo CD for Kubernetes deployments.

From the SRE perspective, I understand application monitoring, production troubleshooting, incident management and deployment reliability.

I am comfortable working with AWS services, Docker, Kubernetes, Linux and automation tools.

I also believe in continuous learning and improving existing processes rather than just completing assigned tasks.

I can contribute to your team in infrastructure automation, deployment optimization, production support and improving application reliability."

### 8\. Important Practical Commands – Quick Revision

These are commands I strongly recommend practising because interviewers frequently ask you to troubleshoot using actual commands.

### AWS commands

| Task                    | Command                                                 |
| ----------------------- | ------------------------------------------------------- |
| List EC2 instances      | aws ec2 describe-instances                              |
| Check S3 objects        | aws s3 ls s3://bucket-name/                             |
| Check ALB target health | aws elbv2 describe-target-health --target-group-arn ARN |
| List EKS clusters       | aws eks list-clusters                                   |
| Describe EKS cluster    | aws eks describe-cluster --name cluster-name            |
| Check secrets           | aws secretsmanager describe-secret --secret-id name     |

### Kubernetes commands

| Task                    | Command                                        |
| ----------------------- | ---------------------------------------------- |
| List pods               | kubectl get pods -A                            |
| Describe pod            | kubectl describe pod pod-name                  |
| Check logs              | kubectl logs pod-name                          |
| Previous container logs | kubectl logs pod-name --previous               |
| Check deployments       | kubectl get deployments -A                     |
| Check services          | kubectl get svc -A                             |
| Check ingress           | kubectl get ingress -A                         |
| Check endpoints         | kubectl get endpoints -A                       |
| Check resource usage    | kubectl top pods                               |
| Check node usage        | kubectl top nodes                              |
| Rollback deployment     | kubectl rollout undo deployment/name           |
| Check rollout           | kubectl rollout status deployment/name         |
| Check events            | kubectl get events -A --sort-by=.lastTimestamp |
| Check node details      | kubectl describe node node-name                |

### Linux commands

| Task                | Command                    |
| ------------------- | -------------------------- |
| CPU and process     | top                        |
| Memory              | free -h                    |
| Disk                | df -h                      |
| Inodes              | df -i                      |
| Disk usage          | du -sh *                   |
| Network connections | ss -tulnp                  |
| System logs         | journalctl -xe             |
| Kernel logs         | dmesg                      |
| Large files         | find / -type f -size +500M |
| Open deleted files  | lsof +L1                   |
| Disk I/O            | iostat -xz 1               |

### 9\. Most Important Topics to Practise Before Your Interview

If you have limited preparation time, prioritize these topics. They cover a large portion of practical DevOps and SRE interview scenarios.

Priority 1 – Production troubleshooting

Very important

* ALB unhealthy targets

* HTTP 503 after deployment

* Kubernetes CrashLoopBackOff

* OOMKilled

* Readiness and liveness probes

* Linux CPU, memory and disk troubleshooting

* Production incident management

    Priority 2 – Kubernetes and EKS

    Very important

* Complete request flow

* Kubernetes architecture

* Pod scheduling

* HPA and node autoscaling

* EKS cluster upgrade

* Rolling, Blue-Green and Canary deployments

* Argo CD and GitOps

    Priority 3 – AWS architecture

* VPC architecture

* Public and private subnets

* NAT Gateway and Internet Gateway

* ALB and Route 53

* S3 security

* Secrets Manager

* Transit Gateway

* Cross-account connectivity

    Priority 4 – Automation

* Terraform module design

* Terraform remote state

* GitHub Actions

* Jenkins pipeline

* SonarQube Quality Gates

* Docker multi-stage builds

* Ansible playbooks

    Priority 5 – SRE and production operations

* SLA, SLI and SLO

* Error budgets

* RCA

* Incident prioritization

* Zero-downtime deployment

* Cost optimization

* Disaster recovery

### 10\. How I Recommend You Practise

Don't just memorize these answers. Practise the following hands-on scenarios:

* Create a VPC with public and private subnets using Terraform.

* Deploy a simple Node.js application using Docker.

* Push the image to Amazon ECR.

* Deploy it on an EKS cluster.

* Configure an ALB Ingress using AWS Load Balancer Controller.

* Configure HPA and test automatic pod scaling.

* Integrate Argo CD and deploy using GitOps.

* Break the application intentionally and troubleshoot CrashLoopBackOff, OOMKilled and 503 errors.

* Create a GitHub Actions pipeline with SonarQube and Trivy.

* Practise a complete production deployment and rollback.

My biggest interview recommendation: For every troubleshooting question, explain your answer in this order:

Identify the issue → Check status → Collect logs and metrics → Find root cause → Apply fix → Verify recovery → Prevent recurrence.

This demonstrates that you understand production operations rather than just knowing definitions.

You can use this entire guide as your master preparation material for DevOps L3, Senior DevOps Engineer, AWS Cloud Engineer and SRE interviews.
