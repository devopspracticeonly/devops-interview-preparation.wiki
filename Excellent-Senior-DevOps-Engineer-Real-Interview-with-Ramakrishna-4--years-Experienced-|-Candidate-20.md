Absolutely. I’ve consolidated the interview into a **clean, corrected, interview-ready Q&A format**. I’ve also improved the answers using DevOps/AWS best practices rather than simply reproducing the candidate’s responses.

## Part 1 — Interview Questions & Strong Answers

### 1. Tell me about yourself, your current role, responsibilities, and skill set.

**Answer:**
I have around four years of experience in AWS and DevOps. My experience includes AWS, Linux, CI/CD, Jenkins, Docker, Kubernetes/EKS, Terraform, Prometheus, Grafana, and Python/Boto3.

In my previous role, I worked as a DevOps Engineer and was responsible for provisioning AWS infrastructure, managing VPCs and networking, deploying applications on EC2, building CI/CD pipelines using Jenkins, monitoring applications, and supporting developers with infrastructure and deployment-related issues.

I also worked on automation using Python and Boto3. One such automation identified EC2 instances based on expiration tags and sent notifications before terminating unused development instances. Currently, I am strengthening my DevOps skills through hands-on projects involving AWS, Kubernetes, Terraform, Docker, and CI/CD.

---

### 2. What kind of projects have you worked on?

**Answer:**
I have worked on both application deployment and infrastructure automation projects.

One project was a login/logout/signup application with a frontend, backend, and database. I deployed the application on AWS using EC2, an Application Load Balancer, RDS, CloudFront, and Route 53.

I also worked on a Java-based banking application that I cloned from GitHub and deployed on AWS to gain hands-on experience with AWS and DevOps concepts.

Additionally, I developed an EC2 cleanup automation using Python, Boto3, Lambda, and EventBridge. The automation checks expiration tags on EC2 instances and sends notifications before instances are terminated.

---

### 3. What automation did you build using Python and Boto3?

**Answer:**
I created an EC2 lifecycle automation using Python and Boto3.

The idea was to identify development EC2 instances based on an expiration-date tag. For example, when an instance is created, the developer specifies how long the instance is required.

A Lambda function runs periodically through Amazon EventBridge. It compares the expiration date with the current date and identifies instances that are expiring today or soon. It then sends notifications through email or Slack.

This helps prevent unused development instances from running indefinitely and reduces AWS costs.

---

### 4. How do you determine when an EC2 instance should be terminated?

**Answer:**
I use an expiration tag on the EC2 instance, for example:

`ExpirationDate = 2026-08-25`

The automation retrieves the tag using Boto3, compares it with the current date, and categorizes instances into:

* Expiring today
* Expiring soon
* Already expired

Based on the result, it can notify the owner or terminate the instance according to the organization's policy.

---

### 5. What AWS services have you used?

**Answer:**
I have worked with several AWS services, including:

* EC2 – compute
* VPC – networking
* S3 – object storage
* RDS – managed databases
* IAM – identity and access management
* ALB – application load balancing
* Auto Scaling Groups – scaling EC2 instances
* EKS – Kubernetes
* ECR – container image registry
* CloudFront – CDN
* Route 53 – DNS
* Lambda – serverless automation
* EventBridge – event scheduling and automation
* CloudWatch – monitoring and alerting
* AWS Config – configuration and compliance monitoring

---

### 6. Explain the architecture of your login/signup application.

**Answer:**
The application follows a two-tier architecture.

The application code contains the frontend and backend/application logic, while the database is hosted separately in Amazon RDS.

A typical flow is:

**User → Route 53 → CloudFront → Application Load Balancer → EC2 → RDS**

The EC2 instances are deployed across multiple Availability Zones for high availability. RDS is placed in private subnets, and the application servers can also be placed in private subnets when the ALB is public.

Security groups control communication between the ALB, EC2, and RDS.

---

### 7. Which load balancer did you use and why?

**Answer:**
I used an **Application Load Balancer (ALB)** because it operates at Layer 7 and is suitable for HTTP/HTTPS applications.

It supports features such as:

* Host-based routing
* Path-based routing
* HTTP/HTTPS listeners
* Integration with Auto Scaling
* Health checks
* Integration with ECS/EKS

For example, `/login` and `/api` can be routed to different target groups.

---

### 8. Why would you use CloudFront in front of the application?

**Answer:**
CloudFront is a CDN that caches and delivers content from edge locations closer to users.

It can improve:

* Application performance
* Latency
* Global content delivery
* Security
* Bandwidth efficiency

It is particularly useful for static content such as images, CSS, JavaScript, and other assets.

---

### 9. What is Route 53 and what records have you used?

**Answer:**
Route 53 is AWS's managed DNS service.

Common records include:

* A – maps a hostname to an IPv4 address
* AAAA – maps a hostname to an IPv6 address
* CNAME – maps one hostname to another hostname
* MX – mail exchange records
* NS – name server records
* TXT – text/verification records
* Alias – AWS-specific record that can point to resources such as ALB, CloudFront, and S3

For an ALB, I would generally prefer an **Alias record** rather than a CNAME at the zone apex.

---

### 10. How would you design disaster recovery if the primary application environment goes down?

**Answer:**
The approach depends on the required RTO, RPO, and budget.

For a highly available architecture, I would first deploy resources across multiple Availability Zones.

For regional disaster recovery, I could maintain a secondary environment in another AWS Region. Route 53 can use a **failover routing policy** with health checks so that traffic is directed to the secondary environment when the primary becomes unhealthy.

Depending on the business requirement, the DR strategy could be:

* Backup and restore
* Pilot light
* Warm standby
* Multi-site/active-active

---

### 11. What is Route 53 failover routing?

**Answer:**
Failover routing is used to route traffic between a primary and secondary resource.

For example:

**Route 53 → Primary ALB**

If the health check determines that the primary endpoint is unhealthy:

**Route 53 → Secondary ALB**

This provides DNS-level disaster recovery.

---

### 12. How do you upgrade an EKS cluster?

**Answer:**
I would first check the Kubernetes and EKS version compatibility and review AWS's upgrade requirements.

A typical process is:

1. Check the current cluster and node versions.
2. Review deprecated APIs and workloads.
3. Upgrade the EKS control plane.
4. Upgrade the managed node groups.
5. Upgrade add-ons such as VPC CNI, CoreDNS, and kube-proxy where required.
6. Validate workloads after the upgrade.
7. Drain/replace old worker nodes safely.
8. Monitor application health.

For managed node groups, a new node group can also be created with the new AMI/version, workloads can be migrated using cordon/drain, and the old node group can then be removed.

---

### 13. What is RBAC in Kubernetes?

**Answer:**
RBAC stands for **Role-Based Access Control**. It controls what users, groups, or service accounts can do within a Kubernetes cluster.

The main resources are:

* Role
* ClusterRole
* RoleBinding
* ClusterRoleBinding

A Role usually provides permissions within a namespace, whereas a ClusterRole can provide cluster-wide permissions.

---

### 14. Explain the complete flow from a user's browser to a container running in EKS.

**Answer:**
A typical flow is:

**Browser → Route 53 → CloudFront/ALB → Kubernetes Service → Pod → Container**

The ALB receives the HTTP/HTTPS request and routes it to the appropriate Kubernetes Service. The Service selects healthy Pods based on labels. The request is then forwarded to the container's target port.

In EKS, the AWS Load Balancer Controller can manage the ALB based on Kubernetes Ingress resources.

---

### 15. What are the basic steps to containerize an application?

**Answer:**
The general process is:

1. Create a Dockerfile.
2. Select an appropriate base image.
3. Copy dependency files.
4. Install dependencies.
5. Copy application source code.
6. Build the application if required.
7. Expose the application port.
8. Define the startup command using `CMD` or `ENTRYPOINT`.
9. Build the image.
10. Run and test the container.
11. Push the image to a registry such as Amazon ECR.

---

### 16. What would a basic Dockerfile for a Node.js application contain?

**Answer:**

```dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build

EXPOSE 3000

CMD ["npm", "start"]
```

In production, I would also consider multi-stage builds, a smaller runtime image, non-root execution, and proper dependency management.

---

### 17. What is the difference between CMD and ENTRYPOINT in Docker?

**Answer:**
Both define the default process that runs when a container starts, but they behave differently when runtime arguments are supplied.

`CMD` provides a default command or default arguments and can easily be overridden.

`ENTRYPOINT` defines the main executable. Runtime arguments are generally appended to the entrypoint.

For example:

```dockerfile
ENTRYPOINT ["python"]
CMD ["app.py"]
```

Running:

```bash
docker run image app2.py
```

results in the equivalent of:

```bash
python app2.py
```

A common pattern is to use `ENTRYPOINT` for the fixed executable and `CMD` for default arguments.

---

### 18. How do you pass environment variables to a Docker container?

**Answer:**
There are multiple approaches.

In the Dockerfile:

```dockerfile
ENV APP_ENV=production
```

At runtime:

```bash
docker run -e APP_ENV=production image
```

For multiple variables, I can use an environment file:

```bash
docker run --env-file .env image
```

For Kubernetes deployments, I would normally use ConfigMaps and Secrets rather than hardcoding sensitive values in the Dockerfile.

---

### 19. What is the difference between ARG and ENV in Docker?

**Answer:**

**ARG** is primarily used during image build time.

```dockerfile
ARG APP_VERSION
```

It can be passed during:

```bash
docker build --build-arg APP_VERSION=1.0 .
```

**ENV** defines environment variables that are available in the image/container runtime.

```dockerfile
ENV APP_ENV=production
```

The important distinction is:

**ARG → build time**
**ENV → runtime/environment**

Sensitive credentials should not be passed through either mechanism in plain text.

---

### 20. Can you delete a Docker image while a container created from it is running?

**Answer:**
A running container uses the image's underlying layers. Docker normally prevents removal of an image that is still referenced by a running container.

The safe approach is to stop/remove the container first and then remove the image if it is no longer required.

---

### 21. What Docker network types do you know?

**Answer:**
Common Docker network drivers include:

* Bridge
* Host
* None
* Overlay
* Macvlan

The default network for standalone Docker containers is generally the **bridge** network.

---

### 22. What information is present in a Kubernetes Deployment YAML?

**Answer:**
A Deployment normally contains:

* `apiVersion`
* `kind`
* `metadata`
* `spec`
* `replicas`
* `selector`
* Pod template
* Labels
* Container name
* Container image
* Container ports
* Environment variables
* ConfigMaps/Secrets
* Resource requests and limits
* Volumes where required
* Probes where required

A simplified structure is:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web-app
  template:
    metadata:
      labels:
        app: web-app
    spec:
      containers:
        - name: web-app
          image: example/web-app:1.0
          ports:
            - containerPort: 3000
```

---

### 23. How do you allocate CPU and memory to containers in Kubernetes?

**Answer:**
I use the `resources` section.

It has two main concepts:

* `requests` – resources Kubernetes uses when scheduling the Pod.
* `limits` – maximum resources the container is allowed to consume.

Example:

```yaml
resources:
  requests:
    cpu: "500m"
    memory: "512Mi"
  limits:
    cpu: "1"
    memory: "1Gi"
```

The scheduler uses requests to determine whether a node has sufficient capacity.

---

### 24. What is the difference between Kubernetes resource requests and limits?

**Answer:**

**Requests:**
The amount of CPU/memory Kubernetes reserves for scheduling purposes.

**Limits:**
The maximum amount the container can consume.

For example:

```yaml
requests:
  memory: 512Mi

limits:
  memory: 1Gi
```

The Pod needs a node capable of satisfying the requested resources, while the container can consume up to the configured limit.

---

### 25. What are Kubernetes startup, liveness, and readiness probes?

**Answer:**

**Startup probe:**
Checks whether an application has successfully started. It is useful for slow-starting applications.

**Liveness probe:**
Checks whether the application is still healthy. If it repeatedly fails, Kubernetes can restart the container.

**Readiness probe:**
Checks whether the application is ready to receive traffic. If it fails, the Pod is removed from the Service's ready endpoints, but the container is not necessarily restarted.

---

### 26. What kind of checks can you perform using a readiness probe?

**Answer:**
A readiness probe can check whether the application is capable of serving requests.

For example, it can call:

```text
GET /health
```

The endpoint might verify that the application is initialized and that critical dependencies, such as a database connection, are available.

If the application is not ready, Kubernetes removes the Pod from the Service's ready endpoints so it does not receive normal traffic.

---

### 27. How would you schedule production Pods only on C5.xlarge worker nodes?

**Answer:**
I would use **node labels and node affinity**. Taints and tolerations can also be used when I want to reserve nodes for specific workloads.

For example, label the desired nodes:

```bash
kubectl label nodes <node-name> workload=production
```

Then use node affinity in the Pod specification:

```yaml
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
        - matchExpressions:
            - key: workload
              operator: In
              values:
                - production
```

If those nodes are also tainted, the Pod needs a matching toleration.

---

### 28. What are taints and tolerations?

**Answer:**
A **taint** is applied to a node to prevent Pods from being scheduled there unless they tolerate that taint.

A **toleration** is specified in the Pod and allows the Pod to be scheduled onto a tainted node.

For example, production nodes can be tainted:

```text
workload=production:NoSchedule
```

Only Pods with the corresponding toleration can be scheduled there.

Taints/tolerations control **whether a Pod is allowed onto a node**. Node affinity controls **which nodes a Pod prefers or requires**.

---

### 29. What is the difference between Pod affinity and node affinity?

**Answer:**

**Node affinity** schedules a Pod based on node labels.

Example:

> Schedule this Pod on nodes labeled `disk=ssd`.

**Pod affinity** schedules a Pod based on the location of other Pods.

Example:

> Schedule the frontend Pod close to Pods labeled `app=backend`.

There is also **Pod anti-affinity**, which can be used to spread replicas across different nodes or Availability Zones for better availability.

---

### 30. How can you conditionally select an EC2 instance type in Terraform?

**Answer:**
Terraform supports conditional expressions.

For example:

```hcl
variable "duration_hours" {
  type = number
}

resource "aws_instance" "example" {
  ami           = var.ami_id
  instance_type = var.duration_hours > 24 ? "c5.xlarge" : "t3.medium"
}
```

The syntax is:

```text
condition ? true_value : false_value
```

So if the duration is greater than 24 hours, the instance type is `c5.xlarge`; otherwise, it is `t3.medium`.

---

### 31. How would you create 1,000 EC2 instances with the same configuration using Terraform?

**Answer:**
For identical resources, I can use `count`.

```hcl
resource "aws_instance" "example" {
  count         = 1000
  ami           = var.ami_id
  instance_type = "t3.medium"
}
```

Terraform will create 1,000 instances.

However, for resources where each instance needs a unique key or independent configuration, `for_each` is generally preferable.

---

### 32. An existing VPC was created manually. How can Terraform create EC2 instances inside that VPC?

**Answer:**
I would use Terraform **data sources** to read the existing infrastructure rather than recreate it.

For example:

```hcl
data "aws_vpc" "existing" {
  filter {
    name   = "tag:Name"
    values = ["customer-a-vpc"]
  }
}
```

Then I can retrieve the VPC ID and use it to find the required subnets.

The important concept is:

**Resources create/manage infrastructure.**
**Data sources read existing infrastructure.**

---

### 33. What is a Terraform data block?

**Answer:**
A Terraform data block is used to retrieve information about existing infrastructure or external data without creating that resource.

For example, I can use a data source to retrieve:

* Existing VPC
* Existing subnet
* Existing AMI
* Existing security group
* Existing AWS account information

This is useful when some infrastructure is managed outside Terraform.

---

### 34. How would you create multiple security-group rules dynamically in Terraform?

**Answer:**
For multiple rules inside a resource, I can use a dynamic block when the resource supports nested blocks.

For example:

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

The dynamic block generates multiple nested `ingress` blocks from a variable.

For AWS security groups, separate `aws_vpc_security_group_ingress_rule` resources with `for_each` are also a clean modern approach.

---

### 35. How do you build a CI/CD pipeline for an application deployed to EKS?

**Answer:**
A typical pipeline would be:

**Developer → GitHub → Jenkins → Build → Test → SonarQube → Docker Build → ECR → Kubernetes Deployment → EKS**

Typical stages are:

1. Checkout source code.
2. Install dependencies.
3. Run unit tests.
4. Perform SonarQube analysis.
5. Validate the quality gate.
6. Build the application.
7. Build the Docker image.
8. Scan the image if required.
9. Push the image to ECR.
10. Update the Kubernetes deployment.
11. Deploy to EKS.
12. Run post-deployment validation.

For production, I would also include approval gates and rollback strategies where appropriate.

---

### 36. How do you manage credentials in Jenkins?

**Answer:**
I use the Jenkins Credentials Manager rather than hardcoding credentials in the Jenkinsfile.

Credentials can include:

* Username/password
* SSH keys
* API tokens
* Secret text
* Cloud credentials

The pipeline can access them using Jenkins credential bindings, such as `withCredentials`.

Secrets should never be committed to GitHub or printed in pipeline logs.

---

### 37. What is the difference between Continuous Delivery and Continuous Deployment?

**Answer:**

**Continuous Delivery:**
The application is automatically built, tested, and prepared for production, but production deployment may require manual approval.

**Continuous Deployment:**
Every change that successfully passes the required automated checks is automatically deployed to production without manual approval.

So:

**Continuous Delivery → deployment can require approval.**

**Continuous Deployment → deployment is fully automated.**

---

### 38. Your Jenkins pipeline fails with "No space left on device." How would you troubleshoot it?

**Answer:**
First, I would identify whether the Jenkins controller, agent, or another filesystem is full.

I would check:

```bash
df -h
df -i
```

Then identify large directories:

```bash
du -sh /*
du -sh /var/*
```

For Jenkins, I would check the Jenkins home and workspace directories.

I would look for:

* Old Jenkins builds
* Large workspaces
* Docker images/containers
* Build artifacts
* Large log files
* Temporary files

Then I would clean unnecessary data and implement preventive measures such as:

* Jenkins build retention
* Log rotation
* Workspace cleanup
* Docker image cleanup
* Artifact retention policies
* Increasing EBS volume size if necessary

---

### 39. How would you clean up Jenkins workspaces?

**Answer:**
A Jenkins pipeline can use the Workspace Cleanup Plugin and the `cleanWs()` step.

Example:

```groovy
post {
    always {
        cleanWs()
    }
}
```

I can also configure build-discarder policies to remove old builds and artifacts automatically.

The exact workspace path depends on the Jenkins configuration and agent. It is commonly under the Jenkins agent's workspace directory.

---

### 40. How would you troubleshoot a Kubernetes application showing CrashLoopBackOff?

**Answer:**
I would troubleshoot systematically:

1. Check Pod status:

```bash
kubectl get pods -n <namespace>
```

2. Check Pod details:

```bash
kubectl describe pod <pod-name> -n <namespace>
```

3. Check current logs:

```bash
kubectl logs <pod-name> -n <namespace>
```

4. Check logs from the previous crashed container:

```bash
kubectl logs <pod-name> -n <namespace> --previous
```

5. Check events.
6. Verify ConfigMaps and Secrets.
7. Verify environment variables.
8. Check container command/arguments.
9. Check resource limits and possible OOMKilled status.
10. Verify application dependencies such as databases or APIs.

`CrashLoopBackOff` means Kubernetes is repeatedly restarting a container that is failing to stay running.

---

### 41. How would you list all Pods in a namespace that are in CrashLoopBackOff?

**Answer:**
I can first list all Pods:

```bash
kubectl get pods -n <namespace>
```

Then filter the output:

```bash
kubectl get pods -n <namespace> | grep CrashLoopBackOff
```

For more reliable automation, I would use Kubernetes JSON output with `jsonpath` or `jq` rather than relying only on text matching.

---

### 42. How would you connect five different VPCs?

**Answer:**
For a small number of VPCs, VPC peering is possible.

However, for five or more VPCs, I would generally prefer **AWS Transit Gateway** because it provides a hub-and-spoke architecture.

Instead of creating many individual peering connections:

**VPC A ↔ VPC B ↔ VPC C...**

I can use:

**VPCs → Transit Gateway → VPCs**

Each VPC attaches to the Transit Gateway, and appropriate route-table entries allow communication between the VPCs.

---

### 43. Explain `chmod 7` in Linux.

**Answer:**
Linux permissions use three categories:

* User/owner
* Group
* Others

The numeric values are:

* Read = 4
* Write = 2
* Execute = 1

Therefore:

**7 = 4 + 2 + 1 = read + write + execute**

For example:

```bash
chmod 777 file
```

means:

* Owner → read/write/execute
* Group → read/write/execute
* Others → read/write/execute

However, `777` is generally insecure and should be avoided unless there is a specific requirement.

---

### 44. How do you decide whether to deploy an application on EC2 or EKS?

**Answer:**
The decision depends on the application's architecture, operational requirements, scalability, team expertise, and cost.

I would consider **EKS** when:

* The application is containerized.
* It consists of microservices.
* Frequent deployments are required.
* Horizontal scaling is important.
* Kubernetes features are required.
* The organization already has Kubernetes expertise.

I would consider **EC2** when:

* The application is legacy or difficult to containerize.
* Kubernetes would introduce unnecessary operational complexity.
* The workload has simpler infrastructure requirements.
* The organization does not need Kubernetes capabilities.

For databases, I would generally prefer managed services such as RDS rather than running the database inside Kubernetes unless there is a strong reason to do so.

---

### 45. What monitoring work have you done with CloudWatch?

**Answer:**
I have used CloudWatch for monitoring AWS resources and creating alarms.

Examples include monitoring:

* EC2 CPU utilization
* Network metrics
* Application metrics
* ALB metrics
* HTTP 4xx/5xx errors
* Auto Scaling metrics
* Logs

CloudWatch alarms can trigger actions such as notifications or Auto Scaling policies.

For example, if average CPU utilization remains above a defined threshold, an alarm can trigger an Auto Scaling policy.

---

### 46. What are the different Auto Scaling policies?

**Answer:**
Common EC2 Auto Scaling policies include:

1. **Target Tracking Scaling**
   Maintains a metric around a target value, such as average CPU utilization of 60%.

2. **Step Scaling**
   Scales by different amounts depending on how far the metric crosses a threshold.

3. **Simple Scaling**
   Uses a single adjustment based on an alarm. Target tracking or step scaling is generally preferred for many modern use cases.

There are also scheduled scaling and predictive scaling capabilities for specific workloads.

---

### 47. What major challenges have you faced in a real-time environment?

**Answer:**
One issue involved a networking configuration change where public access/routing was accidentally removed, causing application instances to become unreachable.

We investigated the route tables and networking configuration, identified the missing route, restored the required Internet Gateway route, and validated connectivity.

Another serious security incident occurred when an access key was accidentally committed to a Git repository. The appropriate response would be to immediately revoke/rotate the exposed credentials, investigate CloudTrail activity, remove the secret from source control, and implement secret scanning and preventive controls.

The main lesson was that infrastructure and security changes need proper review and controlled access.

---

### 48. Have you handled any production outage?

**Answer:**
Yes. One issue involved workloads using EC2 Spot Instances. Due to Spot capacity constraints, new instances were not launching as expected.

The workload consumed messages from an SQS queue, and because the required compute capacity was unavailable, messages accumulated in the queue.

We identified that the queue depth was increasing because the Auto Scaling capacity was not coming up. We investigated the Spot capacity issue and considered capacity diversification and fallback options to restore processing.

For production workloads, I would reduce dependency on a single Spot capacity pool by diversifying instance types/AZs and using On-Demand capacity where appropriate.

---

# Part 2 — All Interview Questions Only

Below is the **copyable box containing only the questions** extracted/consolidated from the prompt.

```text
1. Tell me about yourself, your current role, responsibilities, and skill set.

2. What kind of projects have you worked on?

3. What automation did you build using Python and Boto3?

4. How do you determine when an EC2 instance should be terminated?

5. What AWS services have you used?

6. Explain the architecture of your login/signup application.

7. Which load balancer did you use and why?

8. Why would you use CloudFront in front of the application?

9. What is Route 53 and what records have you used?

10. How would you design disaster recovery if the primary application environment goes down?

11. Have you heard about Route 53 failover routing?

12. How do you upgrade an EKS cluster?

13. What is RBAC in Kubernetes?

14. Explain the complete flow from a user's browser to a container running in EKS.

15. What are the basic steps to containerize an application?

16. What would a basic Dockerfile for a Node.js application contain?

17. What is the difference between CMD and ENTRYPOINT in Docker?

18. How do you pass environment variables to a Docker container?

19. What is the difference between ARG and ENV in Docker?

20. Can you delete a Docker image while a container created from it is running?

21. What Docker network types do you know?

22. What information is present in a Kubernetes Deployment YAML?

23. How do you allocate CPU and memory to containers in Kubernetes?

24. What is the difference between Kubernetes resource requests and limits?

25. What are Kubernetes startup, liveness, and readiness probes?

26. What kind of checks can you perform using a readiness probe?

27. How would you schedule production Pods only on C5.xlarge worker nodes?

28. What are taints and tolerations?

29. What is the difference between Pod affinity and node affinity?

30. How can you conditionally select an EC2 instance type in Terraform?

31. How would you create 1,000 EC2 instances with the same configuration using Terraform?

32. An existing VPC was created manually. How can Terraform create EC2 instances inside that VPC?

33. What is a Terraform data block?

34. How would you create multiple security-group rules dynamically in Terraform?

35. How do you build a CI/CD pipeline for an application deployed to EKS?

36. How do you manage credentials in Jenkins?

37. What is the difference between Continuous Delivery and Continuous Deployment?

38. Your Jenkins pipeline fails with "No space left on device." How would you troubleshoot it?

39. How would you clean up Jenkins workspaces?

40. How would you troubleshoot a Kubernetes application showing CrashLoopBackOff?

41. How would you list all Pods in a namespace that are in CrashLoopBackOff?

42. How would you connect five different VPCs?

43. Explain chmod 7 in Linux.

44. How do you decide whether to deploy an application on EC2 or EKS?

45. What monitoring work have you done with CloudWatch?

46. What are the different Auto Scaling policies?

47. What major challenges have you faced in a real-time environment?

48. Have you handled any production outage?
```
