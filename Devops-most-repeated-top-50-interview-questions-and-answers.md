### Top 50 DevOps & SRE Interview Questions – Detailed Answers

I'll cover all 50 technical and scenario-based questions + 8 mock test questions, with practical explanations, commands, troubleshooting steps and real-world AWS/DevOps examples.

The answers are designed for a 4–6 years experienced DevOps/SRE Engineer and will use simple, natural Indian English so you can speak them directly in interviews.

For troubleshooting questions, follow this sequence:

* First, identify the issue.

* Check logs, metrics and configuration.

* Find the root cause.

* Apply the fix.

* Verify the result.

### 1\. Linux – Top 10 Questions

### Q1. How do you check CPU, memory and disk utilization?

Answer:

In Linux, I use different commands to monitor CPU, memory and disk utilization.

Step 1: Check CPU utilization

```bash
top
```

* Shows running processes and CPU usage.

* Press `1` to view individual CPU core utilization.

Alternative:

```bash
mpstat -P ALL 1
```

Step 2: Check memory utilization

```bash
free -h
```

* Shows total, used and available memory.

* I mainly check available memory and swap usage.

Step 3: Check disk utilization

```bash
df -h
```

* Shows filesystem-wise disk utilization.

* Helps identify which partition is full.

Step 4: Check disk I/O

```bash
iostat -xz 1
```

\- Helps identify high disk utilization and I/O latency.

Step 5: Identify resource-consuming processes

```bash
ps aux --sort=-%cpu | head
ps aux --sort=-%mem | head
```

This way, I can identify whether the server issue is related to CPU, memory, disk or a particular process.

### Q2. What is the difference between `df -h` and `du -sh`?

Answer:

Both commands are used to check disk usage, but they serve different purposes.

1\. df -h

```bash
df -h
```

* Displays filesystem-level disk utilization.

* Shows total, used and available disk space.

* Helps identify which partition is full.

2\. du -sh

```bash
du -sh /var/log
```

* Displays the total size of a particular directory.

* Helps identify which folder is consuming disk space.

Practical scenario:

Suppose my server disk usage reaches 95%.

First, I execute:

```bash
df -h
```

Then I identify the largest directories:

```bash
du -sh /var/* 2>/dev/null
```

Then I drill down:

```bash
du -ah /var/log | sort -rh | head -10
```

This helps me identify large log files and clean up safely.

Main difference: `df` checks filesystem usage, whereas `du` checks directory and file usage.

### Q3. What is the difference between absolute path and relative path?

Answer:

An absolute path starts from the root directory `/`, whereas a relative path starts from the current working directory.

Absolute path example:

```bash
cd /var/log
```

* Starts from the root directory.

* Works regardless of the current directory.

Relative path example:

```bash
cd logs
```

* Starts from the current directory.

* Works only if the `logs` directory exists relative to the current location.

Another example:

```bash
pwd
```

Output:

```text
/home/ubuntu
```

If I execute:

```bash
cd /var/log
```

It uses an absolute path.

If I execute:

```bash
cd ../
```

It uses a relative path.

### Q4. How do you find which process is using port 8080?

Answer:

First, I check which process is listening on port 8080.

Step 1: Check the port

```bash
sudo ss -tulnp | grep :8080
```

Step 2: Alternative command

```bash
sudo lsof -i :8080
```

Step 3: Identify the process ID

Example output:

```text
java  1234  ubuntu  TCP *:8080 (LISTEN)
```

Here, `1234` is the PID.

Step 4: Check process details

```bash
ps -fp 1234
```

Step 5: Stop the process if required and approved

```bash
sudo kill 1234
```

Verify again:

```bash
sudo ss -tulnp | grep :8080
```

I always identify the process before stopping it, especially on production servers.

### Q5. How do you troubleshoot a Linux server when disk usage reaches 100%?

Answer:

This is a common production issue. I follow these steps.

Step 1: Check disk utilization

```bash
df -h
```

Identify which filesystem has reached 100%.

Step 2: Identify large directories

```bash
sudo du -xhd1 /var 2>/dev/null | sort -hr
```

Step 3: Identify large files

```bash
sudo find /var -type f -size +500M -exec ls -lh {} \;
```

Step 4: Check log files

```bash
sudo du -sh /var/log/*
```

If unnecessary old logs are consuming space, I clean them according to the retention policy.

Step 5: Check deleted files still held open

```bash
sudo lsof +L1
```

Sometimes a deleted log file continues consuming disk space because an application still has it open. Restarting the relevant service safely can release that space.

Step 6: Verify

```bash
df -h
```

I also configure log rotation using `logrotate` to prevent the same issue from happening again.

### Q6. What is the difference between chmod and chown?

Answer:

Both commands are used for Linux file permissions.

1\. chmod – Change permissions

```bash
chmod 755 script.sh
```

It controls who can read, write and execute a file.

Permission values:

| Number | Permission             |
| ------ | ---------------------- |
| 4      | Read                   |
| 2      | Write                  |
| 1      | Execute                |
| 7      | Read + Write + Execute |

2\. chown – Change ownership

```bash
sudo chown ubuntu:ubuntu script.sh
```

It changes the file owner and group.

Practical example:

If an application user cannot execute a script, I check its permissions:

```bash
ls -l script.sh
```

If permissions are incorrect, I use `chmod`. If ownership is incorrect, I use `chown`.

### Q7. How do you check live application logs?

Answer:

I generally use the `tail` command to monitor application logs in real time.

Step 1: Navigate to the log directory

```bash
cd /var/log
```

Step 2: Display the latest logs

```bash
tail -n 100 application.log
```

Step 3: Monitor logs continuously

```bash
tail -f application.log
```

Step 4: Filter errors

```bash
tail -f application.log | grep -i error
```

Step 5: Search for a particular keyword

```bash
grep -i "Exception" application.log
```

For system services, I also use:

```bash
journalctl -u nginx -f
```

This helps me identify application errors, exceptions and service failures.

### Q8. What is the difference between kill and kill -9?

Answer:

Both commands terminate processes, but they work differently.

1\. kill

```bash
kill 1234
```

* Sends SIGTERM (signal 15) by default.

* Requests the process to terminate gracefully.

* Allows the application to perform cleanup.

2\. kill -9

```bash
kill -9 1234
```

* Sends SIGKILL (signal 9).

* Immediately terminates the process.

* The process cannot handle the signal or perform normal cleanup.

Practical scenario:

If an application is not responding, I first try:

```bash
kill 1234
```

If it does not stop and termination is necessary, I use:

```bash
kill -9 1234
```

I avoid using `kill -9` directly unless required.

### Q9. How do you troubleshoot a service that is not starting?

Answer:

I follow a step-by-step troubleshooting approach.

Step 1: Check service status

```bash
sudo systemctl status nginx
```

Step 2: Check service logs

```bash
sudo journalctl -u nginx -n 100
```

Step 3: Check configuration

For Nginx:

```bash
sudo nginx -t
```

Step 4: Check port conflicts

```bash
sudo ss -tulnp
```

Step 5: Check permissions and dependencies

```bash
ls -l /etc/nginx/
```

I also check whether required dependencies and configuration files are available.

Step 6: Restart the service

```bash
sudo systemctl restart nginx
```

Step 7: Verify

```bash
sudo systemctl status nginx
```

I also check the application endpoint to confirm that the service is working.

### Q10. How do you transfer files from EC2 to your local machine?

Answer:

I generally use SCP or SFTP to transfer files securely.

Step 1: Download the EC2 private key

Make sure I have the correct `.pem` file.

Step 2: Set key permissions

```bash
chmod 400 my-key.pem
```

Step 3: Download a file from EC2

```bash
scp -i my-key.pem ubuntu@EC2_PUBLIC_IP:/home/ubuntu/app.log .
```

Step 4: Download a complete directory

```bash
scp -r -i my-key.pem ubuntu@EC2_PUBLIC_IP:/home/ubuntu/logs .
```

Step 5: Verify

```bash
ls -lh
```

The file will be downloaded to my current local directory.

For uploading a file from local to EC2, I reverse the source and destination paths.

### 2\. AWS – Top 10 Questions

### Q11. Explain your AWS infrastructure architecture.

Answer:

In my project, we use AWS to host and manage application infrastructure. We follow a highly available and secure architecture.

![PJe da Justiça do Trabalho na Nuvem AWS | O blog da AWS](https://images.openai.com/static-rsc-4/b2E9K2Gj38irgo5HFaHlcav2PjsNOCTpTLbNgbAhlFVUpxnmDl93vfT3VJk_oxhy6xIeTpAaPYVwReof-uUGAtzoSsDK_h6AzOfrdYVdk3b4t60XIgAszbeUAYrqVsNczn_9Yp1pgDAAyoAmrXsNQE9W-ddQ12SW-50vS_HjB2TtpovtFfQm91uTbH1qdaUp?purpose=fullsize)

Step 1: VPC setup

* We create a VPC with a defined CIDR range.

* We divide it into public and private subnets across multiple Availability Zones.

Step 2: Internet connectivity

* Internet Gateway is attached to the VPC.

* Public subnets use the Internet Gateway.

* Private subnets use NAT Gateway for outbound internet access, where required.

Step 3: Load balancing

\- We use an Application Load Balancer to distribute incoming HTTP/HTTPS traffic.

Step 4: Application deployment

* Applications are deployed on EKS clusters.

* Container images are stored in ECR.

* Kubernetes manages application pods and scaling.

Step 5: Security

* IAM roles provide permissions to AWS services.

* Security Groups control inbound and outbound traffic.

* Secrets Manager stores application secrets.

Step 6: Monitoring

* CloudWatch monitors AWS resources.

* Prometheus and Grafana monitor Kubernetes applications.

Step 7: Infrastructure automation

* We use Terraform to provision infrastructure.

* GitHub Actions automates Terraform and application deployment workflows.

This way, we maintain a secure, scalable and highly available AWS infrastructure.

### Q12. What is the difference between ALB, NLB and CLB?

Answer:

AWS provides three major types of load balancers.

![Navigating AWS Load Balancers: Choosing Between CLB, ALB, and NLB for Optimal Performance | by Isaac Tonyloi | Medium](https://images.openai.com/static-rsc-4/wScN6dIVmbvlKL942kntSdTPWMJyHRu_h6BhNafSj3rLx6lPJxvNvQGANBXo7ZbJ1mHszvsvUuVn4m_kNxRBhKRuqIWW1iPdp5AqDqEa_NLIdJ_RQAiYn-q6OMpVfJvbTuo947FGkguP2sRZ_sF-2lzMVykuthkXZuTLz3hew0JcIESfEqwv5GS4z_dk5Dvv?purpose=fullsize)

| Feature     | ALB                 | NLB                              | CLB                |
| ----------- | ------------------- | -------------------------------- | ------------------ |
| Layer       | Layer 7             | Layer 4                          | Layer 4 and 7      |
| Traffic     | HTTP/HTTPS          | TCP/UDP/TLS                      | HTTP/HTTPS/TCP/SSL |
| Routing     | Path and host-based | Connection-based                 | Basic routing      |
| Performance | Application-level   | Very high performance            | Legacy             |
| Use case    | Web applications    | High-performance network traffic | Older applications |

Step 1: ALB

* Works at Layer 7.

* Supports path-based routing.

* Supports host-based routing.

* Example: `/api` goes to one target group and `/admin` goes to another.

Step 2: NLB

* Works at Layer 4.

* Supports TCP, UDP and TLS.

* Handles high volumes of network traffic with low latency.

* Useful for applications requiring static IP addresses.

Step 3: CLB

* It is the older generation of AWS load balancer.

* Supports basic load balancing.

* Generally, we prefer ALB or NLB for new deployments.

Interview example: For a web application running on EKS, I generally use ALB with AWS Load Balancer Controller.

### Q13. What is the difference between Security Groups and NACLs?

Answer:

Both are used to control network traffic in AWS.

| Feature         | Security Group        | NACL                       |
| --------------- | --------------------- | -------------------------- |
| Level           | Instance/ENI          | Subnet                     |
| Type            | Stateful              | Stateless                  |
| Rules           | Allow only            | Allow and deny             |
| Return traffic  | Automatically allowed | Must be explicitly allowed |
| Rule evaluation | All applicable rules  | Rules evaluated by number  |

Step 1: Security Group

* Attached to EC2 instances or network interfaces.

* Controls inbound and outbound traffic.

* Stateful, so return traffic is automatically allowed.

Example:

Allow HTTP traffic on port 80.

Step 2: NACL

* Attached to a subnet.

* Controls traffic entering and leaving the subnet.

* Stateless, so both inbound and outbound rules are required.

Example:

Allow port 80 and the required return traffic through ephemeral ports.

Practical scenario:

If an EC2 instance is not reachable:

* Check the Security Group.

* Check the NACL.

* Check route tables.

* Check network connectivity.

### Q14. Explain public and private subnets.

Answer:

A subnet is a range of IP addresses inside a VPC.

![If AWS Networking Confuses You — This Guide Is Your Missing Map | by Muhammad Shahbaj | Medium](https://images.openai.com/static-rsc-4/Ec2waY3UUyc1VWBggxuUzdfoVHvbLPI5-S-K86JtCemubcBW2C7QpASLKmy0UbPTAEIkqYQGAqaSPHeU92vVncM4zfpeLagYdbsWWaTJ-_QbFzftYA4RTFxBOu9hCZZEtM8q1dfuss-R4XX3NB-wJvECN4EkaMZ9pTBALSDzJAv2hrm2-PnXRnI4YKOiLdbr?purpose=fullsize)

1\. Public subnet

* Has a route to an Internet Gateway.

* Resources can communicate with the internet if they have appropriate public IPs and security rules.

* Commonly used for public-facing load balancers and NAT Gateways.

2\. Private subnet

* Does not have a direct route to an Internet Gateway.

* Commonly used for application servers, databases and private EKS worker nodes.

* Can access the internet through a NAT Gateway if configured.

Practical example:

Suppose we have a three-tier application:

* Web tier: Public subnet.

* Application tier: Private subnet.

* Database tier: Private subnet.

This architecture improves security because databases and application servers are not directly exposed to the internet.

### Q15. What is VPC Peering and how do you configure it?

Answer:

VPC Peering allows two VPCs to communicate privately using their private IP addresses.

![Amazon VPC for On-Premises Network Engineers – Part 2 | AWS Partner Network (APN) Blog](https://images.openai.com/static-rsc-4/pMb5G2Qx1k85HPLFT-g5SAum3C6JPHeEdi_DW3zn1abcWYfOqEvl7O-oYb-KMncg0xVtIxQ3_ijfPdNHiFwzXmBik_e126Ymn4-oC1neiOyuTp96voRlmNV2qqjV2sPCecLDTkPYOjQfmQY9_NO0xAycO5khi9wZu6AvSAIsYs3szJwWcpXbOW3ULic2DHSA?purpose=fullsize)

Step 1: Create two VPCs

Example:

* VPC A: `10.0.0.0/16`

* VPC B: `172.16.0.0/16`

CIDR ranges must not overlap.

Step 2: Create VPC Peering connection

Go to:

AWS Console → VPC → Peering Connections → Create Peering Connection.

Select requester and accepter VPCs.

Step 3: Accept the connection

The owner of the accepter VPC accepts the request.

Step 4: Update route tables

In VPC A:

```text
Destination: 172.16.0.0/16
Target: Peering Connection
```

In VPC B:

```text
Destination: 10.0.0.0/16
Target: Peering Connection
```

Step 5: Update security rules

Allow the required traffic in Security Groups and NACLs.

Step 6: Test connectivity

```bash
ping PRIVATE_IP
```

Or test a specific application port:

```bash
nc -vz PRIVATE_IP 8080
```

One important point: VPC Peering does not support transitive routing.

### Q16. How do you troubleshoot an EC2 instance that is not reachable?

Answer:

First, I identify whether the issue is related to network connectivity, operating system or application availability.

Step 1: Check EC2 status

* Verify instance state is running.

* Check system status checks.

* Check instance status checks.

Step 2: Check Security Group

Verify that required ports are allowed.

For SSH:

```text
Port: 22
Source: Authorized IP address
```

Step 3: Check NACL

Verify inbound and outbound rules, including return traffic.

Step 4: Check route table

* Public subnet should have a route to the Internet Gateway.

* Private subnet should use an appropriate private connectivity method.

Step 5: Check public IP

For direct internet SSH access, verify that the instance has a public IPv4 address or Elastic IP.

Step 6: Check SSH connectivity

```bash
ssh -i key.pem ubuntu@PUBLIC_IP
```

Step 7: Check operating system

If network connectivity is available but SSH fails, check SSH service and system logs using an appropriate recovery method such as EC2 Serial Console or Systems Manager Session Manager.

This way, I isolate whether the issue is at the AWS network, instance or operating-system level.

### Q17. What is the difference between IAM roles and IAM users?

Answer:

IAM users and IAM roles are both used to manage access to AWS resources.

IAM User:

* Represents an individual user or application identity.

* Can have long-term credentials.

* Permissions are assigned using policies.

IAM Role:

* Provides temporary credentials.

* Can be assumed by AWS services, users or external identities.

* Does not have permanent access keys attached to it.

Practical example:

Suppose an EC2 instance needs to access an S3 bucket.

Instead of storing AWS access keys on the EC2 instance:

* Create an IAM role.

* Attach an S3 access policy.

* Configure the role's trust relationship for EC2.

* Attach the role to the EC2 instance.

* The application obtains temporary credentials automatically.

For EKS workloads, we can use IAM Roles for Service Accounts (IRSA) or EKS Pod Identity.

My preference: I use IAM roles wherever possible because they avoid hardcoded credentials and improve security.

### Q18. How do you check VPC Flow Logs?

Answer:

VPC Flow Logs capture information about IP traffic going to and from network interfaces in a VPC.

Step 1: Open AWS VPC Console

Go to:

VPC → Your VPC → Flow Logs.

Step 2: Create Flow Logs

Select the required VPC, subnet or network interface.

Step 3: Select traffic type

* ACCEPT: Traffic accepted.

* REJECT: Traffic rejected.

* ALL: Both accepted and rejected traffic.

Step 4: Select destination

We can send Flow Logs to:

* CloudWatch Logs.

* Amazon S3.

* Amazon Data Firehose.

Step 5: Analyse logs

Example query in CloudWatch Logs Insights:

```sql
fields @timestamp, srcAddr, dstAddr,
       dstPort, action
| filter action = "REJECT"
| sort @timestamp desc
| limit 50
```

Step 6: Identify the issue

For example, if traffic to port 8080 is rejected, I investigate Security Groups, NACLs and routing.

Important: Flow Logs are not packet captures. They provide traffic metadata, not the complete packet contents.

### Q19. How do you launch 100 EC2 instances simultaneously?

Answer:

If I need to launch 100 EC2 instances, I would automate the process rather than launching them manually.

Step 1: Check AWS service quotas

Verify:

* EC2 vCPU quota.

* Instance type availability.

* Availability Zone capacity.

* Required networking resources.

Step 2: Prepare configuration

Define:

* AMI ID.

* Instance type.

* Key pair, if required.

* Security Group.

* Subnet.

* IAM instance profile.

Step 3: Use Terraform

Example:

```hcl
resource "aws_instance" "servers" {
  count         = 100
  ami           = var.ami_id
  instance_type = "t3.micro"

  subnet_id              = var.subnet_id
  vpc_security_group_ids = [var.sg_id]

  tags = {
    Name = "server-${count.index + 1}"
  }
}
```

Step 4: Execute Terraform

```bash
terraform init
terraform plan
terraform apply
```

Step 5: Verify instances

```bash
aws ec2 describe-instances \
  --filters Name=tag:Name,Values=server-*
```

Alternative: AWS CLI RunInstances, Auto Scaling Groups or EC2 Fleet can be used depending on the requirement.

For production workloads, I would prefer Auto Scaling Groups if the instances need to scale dynamically.

### Q20. How do you troubleshoot 503 and 504 errors behind an ALB?

Answer:

First, I understand the difference.

* 503 Service Unavailable: ALB may not have healthy targets or a suitable target group to serve the request.

* 504 Gateway Timeout: ALB did not receive a timely response from the target or another required connection timed out.

Step 1: Check ALB status

Check:

* Listener configuration.

* Listener rules.

* Target group association.

Step 2: Check target health

Go to:

EC2 → Target Groups → Targets → Health Status.

Step 3: Check health check configuration

Verify:

* Health check path.

* Health check port.

* Expected success codes.

* Timeout and interval.

Step 4: Check Security Groups

Ensure ALB can communicate with the backend on the required application port.

Step 5: Check application logs

```bash
kubectl logs <pod-name>
```

Look for slow requests, application errors and connection failures.

Step 6: Check application response time

Check CPU, memory, thread pools, database connections and downstream dependencies.

Step 7: Verify

Test the endpoint:

```bash
curl -v https://application.example.com
```

If the problem is a timeout, I also compare application response time with the ALB idle timeout and other relevant connection timeouts.

### 3\. Kubernetes and EKS – Top 10 Questions

### Q21. Explain Kubernetes architecture.

Answer:

Kubernetes is a container orchestration platform used to deploy, manage and scale containerized applications.

![Medium](https://images.openai.com/static-rsc-4/C3sdNZB86KrYDlGbuCymh7bQNnxVRRHacPyATgIRMbW7w7pECs0ZL8KAyJO_bY3UWZxjhcLLOemLNpFPh0tG1p2H26HrNoOQe7WDkHsmx5AiEZ95QwNAkTbjmMr5-wOijG86IG9gGvq_d7c4A8AfqbjYx-0TH0ImxTPVbfIsx1oMUlRs2j63ZvrTCUjbL4Fn?purpose=fullsize)

Kubernetes architecture has two major components.

1\. Control Plane

It manages the entire Kubernetes cluster.

* API Server: Entry point for Kubernetes requests.

* Scheduler: Decides which worker node should run a pod.

* Controller Manager: Maintains the desired cluster state.

* etcd: Stores cluster configuration and state.

2\. Worker Nodes

They run application workloads.

* Kubelet: Communicates with the API Server and manages pods on the node.

* Kube-proxy: Implements Service networking rules, where used.

* Container Runtime: Runs containers, such as containerd.

* Pods: Smallest deployable units in Kubernetes.

Practical workflow:

* Developer applies a Deployment YAML.

* API Server receives the request.

* The desired state is stored in etcd.

* Scheduler selects a suitable worker node.

* Kubelet starts the pod through the container runtime.

* Kubernetes continuously monitors the desired state.

In EKS, AWS manages the Kubernetes control plane, while we manage worker nodes or Fargate workloads.

### Q22. Difference between Deployment, StatefulSet and DaemonSet?

Answer:

These are Kubernetes workload controllers used for different application requirements.

![⎈ A Hands-On Guide to Kubernetes: Deployments, StatefulSets, and DaemonSets 🛠️ | by Anvesh Muppeda | Medium](https://images.openai.com/static-rsc-4/9B12g-H228MBMn4pxadNwWyMlZBKXGlzEyDMzK8r4Ir0JQTQgyGu6nKELcQZk0RZnWdz___1RM5xfJ-_v1sFfHDA5jsy3tZApCOQUmrMz3DPoE-p066eYcrNe5c0Vt3jbAeHjdSWVt0ch8YzkowmMQnSF8-kk11CicEE_rFKdy4e78HT1LXDPP-JyTzgyZ3v?purpose=fullsize)

1\. Deployment

* Used for stateless applications.

* Supports rolling updates and rollbacks.

* Pods are interchangeable.

* Example: Java, Node.js and React applications.

2\. StatefulSet

* Used for stateful applications.

* Provides stable pod names and identities.

* Supports persistent storage through volume claims.

* Example: Databases and Kafka brokers.

3\. DaemonSet

* Ensures a pod runs on each eligible node.

* Automatically creates pods on newly added eligible nodes.

* Example: Node-level monitoring agents and log collectors.

Interview example:

For an application running multiple replicas, I use Deployment. For a database requiring stable identity and storage, I consider StatefulSet. For Prometheus node exporters or logging agents, I use DaemonSet.

### Q23. Difference between ClusterIP, NodePort and LoadBalancer?

Answer:

These are Kubernetes Service types.

![Kubernetes Networking Explained. Master Kubernetes networking in one… | by DevOps voice | Write A Catalyst | Apr, 2026 | Medium](https://images.openai.com/static-rsc-4/9SrO4eBXU7gVxfe6NO4EOgjLqPR3dSqYtAC6W1pr_6mfHyQ6V2H_0WCnvNMMjEyGxlgzQU5UZ5NscYp1Sui0fx4W5NpHkYG5SdGfBDIv2yB4Q_HoeuKB648OT1_yV5sHUT3OHB7vfRWytTOd2EG8BLjWVniUqy3Pn4UN8JSqvYwiCkWbBPRUatZlIpxtfYcy?purpose=fullsize)

1\. ClusterIP

```yaml
spec:
  type: ClusterIP
```

* Default Service type.

* Exposes the application inside the cluster.

* Used for internal communication.

2\. NodePort

```yaml
spec:
  type: NodePort
  ports:
    - port: 80
      targetPort: 8080
      nodePort: 30080
```

* Exposes the application on a port on each eligible node.

* Default NodePort range is 30000–32767.

* Useful for basic external access and certain integrations.

3\. LoadBalancer

```yaml
spec:
  type: LoadBalancer
```

* Requests an external or internal load balancer from a supported cloud provider.

* In AWS, the exact load balancer provisioned depends on the configured controller and annotations.

Example:

* ClusterIP: Internal microservice.

* NodePort: Access through node IP and port.

* LoadBalancer: External access through a cloud load balancer.

### Q24. What is CrashLoopBackOff and how do you troubleshoot it?

Answer:

CrashLoopBackOff means a container repeatedly starts, crashes and Kubernetes waits before attempting to restart it again.

Step 1: Check pod status

```bash
kubectl get pods
```

Step 2: Describe the pod

```bash
kubectl describe pod <pod-name>
```

Check events and container termination details.

Step 3: Check current logs

```bash
kubectl logs <pod-name>
```

Step 4: Check previous container logs

```bash
kubectl logs <pod-name> --previous
```

This is very useful because the container may have already restarted.

Step 5: Check common reasons

* Application startup error.

* Incorrect environment variables.

* Missing secrets or ConfigMaps.

* Incorrect container command.

* Dependency connection failure.

* Memory-related termination.

Step 6: Fix and verify

Correct the configuration or application issue.

```bash
kubectl rollout restart deployment <deployment-name>
kubectl get pods -w
```

Finally, verify application logs and readiness.

### Q25. What is OOMKilled and how do you resolve it?

Answer:

OOMKilled means the Linux kernel terminated a container because it exceeded its available memory limit or the system encountered memory pressure.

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

Step 3: Check memory consumption

```bash
kubectl top pod <pod-name>
```

Step 4: Check resource limits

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

Step 5: Identify root cause

Check:

* Memory leaks.

* High traffic.

* Application heap configuration.

* Incorrect memory limits.

* Sudden workload spikes.

Step 6: Resolve

Depending on the root cause:

* Fix memory leaks.

* Optimize application memory.

* Adjust requests and limits.

* Scale the application or nodes when necessary.

Step 7: Verify

```bash
kubectl top pods
kubectl get pods
```

I don't blindly increase memory limits without understanding why the application is consuming more memory.

### Q26. Difference between readiness and liveness probes?

Answer:

Both probes check application health, but they serve different purposes.

1\. Readiness Probe

* Checks whether the application is ready to receive traffic.

* If readiness fails, Kubernetes removes the pod from Service endpoints.

* It does not restart the container just because readiness fails.

2\. Liveness Probe

* Checks whether the application is still running properly.

* If liveness fails repeatedly, Kubernetes restarts the container.

Example YAML:

```yaml
readinessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 5

livenessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 20
  periodSeconds: 10
```

Practical scenario:

Suppose an application starts but takes 30 seconds to load.

* Readiness probe prevents traffic until the application is ready.

* Liveness probe checks whether it is still functioning.

I also use a startup probe for applications that need a longer initialization time.

### Q27. How does a request flow from the user to a Kubernetes pod?

Answer:

In AWS EKS, a typical request flow looks like this:

![Kubernetes Services vs. Ingress มันต่างกันยังไงนะ? | by Nopnithi Khaokaew (Game) | Medium](https://images.openai.com/static-rsc-4/-x2EUHAK6URj2BlWgVm-bsvsWcbXNKQX4-mrGmdRD-ePLG0xjNPjyvBvAznXVqqBIlQrGsVk6V1hhOV8ypfz_tMTbV75N5xq4-PahfN-QCfj3zEUbCytYjLhoEFPahaQls61r-AIm6L-Q6m79m7X-nQNmn5h2DFfaS3ih2sj2RMHzxU4JMa_MoYA84eVwCmH?purpose=fullsize)

Step 1: User request

The user accesses the application URL.

Step 2: DNS resolution

Route 53 resolves the domain to the appropriate endpoint.

Step 3: Load balancer

The request reaches the Application Load Balancer.

Step 4: Ingress

The ALB listener rules and routing configuration direct traffic to the appropriate backend.

With AWS Load Balancer Controller, Kubernetes Ingress resources can be translated into ALB configuration.

Step 5: Kubernetes Service

The Service provides stable access to the backend pods.

Step 6: Pod

Traffic reaches the selected application pod through the configured target type and networking setup.

Step 7: Application response

The application processes the request and sends the response back through the network path.

This way, the request reaches the correct application pod through controlled routing.

### Q28. How do you troubleshoot a pod that is running but not ready?

Answer:

A Running pod does not always mean the application is ready to receive traffic.

Step 1: Check pod status

```bash
kubectl get pods
```

Check the READY column.

Example:

```text
NAME       READY   STATUS
app-pod    0/1     Running
```

Step 2: Describe the pod

```bash
kubectl describe pod app-pod
```

Check readiness probe failures and events.

Step 3: Check application logs

```bash
kubectl logs app-pod
```

Step 4: Check readiness probe

Verify:

* Health endpoint.

* Port.

* Initial delay.

* Timeout.

* Expected response code.

Step 5: Test from inside the pod

```bash
kubectl exec -it app-pod -- sh
```

Then:

```bash
curl -v localhost:8080/health
```

Step 6: Verify dependencies

Check database connections, external APIs and required environment variables.

Step 7: Fix and verify

Update the application or probe configuration.

```bash
kubectl get pods -w
```

### Q29. How do you troubleshoot intermittent 503 errors when pods are healthy?

Answer:

If pods are healthy but users are receiving intermittent 503 errors, I investigate the complete traffic flow instead of assuming that the application is healthy.

Step 1: Check ALB target health

Verify whether all targets are healthy and whether any targets are intermittently becoming unhealthy.

Step 2: Check Kubernetes endpoints

```bash
kubectl get endpoints <service-name>
```

Or:

```bash
kubectl get endpointslice
```

Confirm that the Service has the expected pod endpoints.

Step 3: Check Service selectors

```bash
kubectl describe svc <service-name>
```

Verify that Service selectors match pod labels.

Step 4: Check ingress and ALB configuration

```bash
kubectl describe ingress <ingress-name>
```

Verify listener rules, target group settings and backend configuration.

Step 5: Check application performance

```bash
kubectl top pods
```

Check CPU throttling, memory, request latency and connection limits.

Step 6: Check logs

```bash
kubectl logs <pod-name>
```

Also check ALB access logs and CloudWatch metrics.

Step 7: Fix and verify

Depending on the findings:

* Correct Service selectors.

* Fix health checks.

* Adjust scaling.

* Resolve application bottlenecks.

* Correct target group configuration.

I also check whether the ALB is reporting 503 or the application itself is returning 503 because the root causes are different.

### Q30. How do you add worker nodes to an EKS cluster?

Answer:

In EKS, worker nodes can be added using managed node groups, self-managed node groups or Fargate.

I generally prefer managed node groups when using EC2 workers.

![5 Ways to Run Your Containerized App on AWS in 2026](https://images.openai.com/static-rsc-4/LdngM4oKgWwXhXkhTJ5pAKDgwCXmuTFqiGeeozgq2621QbL55nNIzpwr2usmRsb-1epQDZCv8xjHytPVde0VXJ2e3DsOIsyte8mYGBx8u9PAAbogqfg0TtsWsUwxatkFpfdLszqtFLESQu4P3yTLQnOsNRBMDN_Z5_i1A65xDht0A8mspBCzMyAHpbMn5-M4?purpose=fullsize)

Step 1: Open EKS Console

Go to:

EKS → Clusters → Select Cluster → Compute.

Step 2: Create node group

Select Add Node Group.

Step 3: Configure IAM role

Select an appropriate node IAM role with required permissions.

Step 4: Configure compute

Choose:

* Instance type.

* Desired capacity.

* Minimum size.

* Maximum size.

* Subnets.

Step 5: Create node group

AWS provisions the EC2 worker nodes.

Step 6: Verify nodes

```bash
kubectl get nodes
```

Step 7: Verify workloads

```bash
kubectl get pods -A
```

We can also use Terraform or EKS managed node group configuration to automate this process.

### 4\. Terraform – Top 7 Questions

### Q31. Explain your Terraform project architecture.

Answer:

In my project, we use Terraform to automate AWS infrastructure provisioning. We maintain reusable configurations and manage different environments separately.

![automatioFrom n8n Chaos to Professional Automation: Git, CI/CD, and Production Deployment | by Chairi Mohamed Amin | Medium](https://images.openai.com/static-rsc-4/lyQwvfnjUOUx8Nx_whzgJhmSQ-m7bfVkSLHZPdxOwiz7g9F15_3V9C97q43PQ5lLZJQRH8dLm2J1uj6Te9D4X9B1quE6wUk7ryKbQsTigkvrkazXZrLXwybcf85kFKMuDcYYN9qT6sz-wrF68bcRV-P2PlRscjNjaFyHrVE5ELKqDpz-5qilT5SI2FDf-_aV?purpose=fullsize)

Step 1: Project structure

We maintain Terraform code in a GitHub repository.

Example:

```text
terraform-project/
│
├── modules/
│   ├── vpc/
│   ├── eks/
│   ├── iam/
│   └── security-group/
│
├── environments/
│   ├── dev/
│   ├── stage/
│   └── prod/
│
├── main.tf
├── variables.tf
├── outputs.tf
└── providers.tf
```

Step 2: Provider configuration

We configure the AWS provider and region.

```hcl
provider "aws" {
  region = "ap-south-1"
}
```

Step 3: Modules

We create reusable modules for VPC, EKS, IAM and other resources.

Step 4: Backend configuration

We store Terraform state remotely in an S3 bucket and configure state locking using the supported S3 lockfile mechanism or a compatible locking setup.

Step 5: CI/CD integration

We integrate Terraform with GitHub Actions.

Pipeline stages:

* Terraform format.

* Terraform init.

* Terraform validate.

* Terraform plan.

* Approval.

* Terraform apply.

Step 6: Environment management

We maintain separate configurations and state for development, staging and production.

This way, we maintain reusable, consistent and automated infrastructure across environments.

### Q32. What Terraform modules have you created from scratch?

Answer:

In Terraform, modules help us create reusable infrastructure components.

In my project, I would explain modules based on the actual resources I have worked on.

For example, a VPC module can be created from scratch.

Step 1: Create module directory

```text
modules/
   vpc/
      main.tf
      variables.tf
      outputs.tf
```

Step 2: Create main.tf

```hcl
resource "aws_vpc" "main" {
  cidr_block = var.vpc_cidr

  tags = {
    Name = var.vpc_name
  }
}
```

Step 3: Create variables.tf

```hcl
variable "vpc_cidr" {
  type = string
}

variable "vpc_name" {
  type = string
}
```

Step 4: Create outputs.tf

```hcl
output "vpc_id" {
  value = aws_vpc.main.id
}
```

Step 5: Call the module

In the root `main.tf`:

```hcl
module "vpc" {
  source   = "./modules/vpc"
  vpc_cidr = "10.0.0.0/16"
  vpc_name = "dev-vpc"
}
```

Step 6: Execute

```bash
terraform init
terraform plan
terraform apply
```

Similarly, we can create modules for EKS, IAM roles, Security Groups and EC2.

### Q33. What is Terraform state and how do you manage remote state?

Answer:

Terraform state is a file that maintains the mapping between Terraform configuration and actual infrastructure resources.

By default, Terraform creates a local state file called:

```text
terraform.tfstate
```

Step 1: Understand state

Terraform uses state to:

* Track created resources.

* Identify resource changes.

* Maintain resource relationships.

* Calculate infrastructure changes.

Step 2: Configure remote backend

We use an S3 bucket to store the state centrally.

Example:

```hcl
terraform {
  backend "s3" {
    bucket       = "company-terraform-state"
    key          = "dev/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

Step 3: Initialize backend

```bash
terraform init
```

Step 4: Enable security

* Enable S3 versioning.

* Enable encryption.

* Restrict bucket access using IAM policies.

* Avoid committing state files to Git.

Step 5: Verify

```bash
terraform state list
```

This way, multiple team members can work with centrally managed Terraform state.

### Q34. What is Terraform state locking?

Answer:

State locking prevents multiple users or processes from modifying the same Terraform state simultaneously.

Practical scenario:

Suppose two engineers run `terraform apply` at the same time.

Without locking:

* Both may try to update the state.

* This can lead to conflicting operations.

Step 1: Configure remote state

Use an S3 backend with locking enabled.

For example:

```hcl
terraform {
  backend "s3" {
    bucket       = "company-terraform-state"
    key          = "dev/terraform.tfstate"
    region       = "ap-south-1"
    use_lockfile = true
  }
}
```

Step 2: Initialize

```bash
terraform init
```

Step 3: Execute Terraform

```bash
terraform apply
```

Terraform acquires the state lock before modifying the state.

Step 4: Check locking

If another operation is running, Terraform normally reports that the state is locked.

Step 5: Resolve stale locks carefully

```bash
terraform force-unlock LOCK_ID
```

I use this only after confirming that no active Terraform operation is running.

Important interview point: Older Terraform S3 backend setups commonly used DynamoDB-based locking. Current Terraform S3 backend also supports native S3 lockfiles through `use_lockfile = true`.

### Q35. How do you detect and resolve Terraform drift?

Answer:

Terraform drift happens when actual infrastructure changes outside Terraform configuration.

For example, someone manually changes an EC2 instance type through the AWS Console.

Step 1: Check current configuration

Review the Terraform code.

Step 2: Run Terraform refresh-only plan

```bash
terraform plan -refresh-only
```

This checks differences between the real infrastructure and the state.

Step 3: Run normal plan

```bash
terraform plan
```

Terraform identifies the differences between configuration, state and actual infrastructure.

Step 4: Identify the reason

Check whether the change was:

* Manual modification.

* Unauthorized configuration change.

* An intentional emergency fix.

* An application or infrastructure automation change.

Step 5: Resolve

If the change is required, update Terraform configuration.

If the change is unwanted, allow Terraform to restore the declared configuration after reviewing the plan.

Step 6: Apply

```bash
terraform apply
```

Step 7: Verify

```bash
terraform plan
```

The plan should show no unexpected changes.

### Q36. What is the difference between count and for_each in Terraform?

Answer:

Both are used to create multiple similar resources.

1\. count

* Uses numeric indexes.

* Resources are identified by index.

* Best when resources are identical or based on a stable list.

Example:

```hcl
resource "aws_instance" "server" {
  count         = 3
  ami           = var.ami_id
  instance_type = "t3.micro"
}
```

Resources:

```text
aws_instance.server[0]
aws_instance.server[1]
aws_instance.server[2]
```

2\. for_each

* Uses map keys or set elements.

* Resources have meaningful identities.

* Better when each resource has its own configuration.

Example:

```hcl
resource "aws_instance" "server" {
  for_each = toset(["dev", "stage", "prod"])

  ami           = var.ami_id
  instance_type = "t3.micro"

  tags = {
    Name = each.key
  }
}
```

Resources:

```text
aws_instance.server["dev"]
aws_instance.server["stage"]
aws_instance.server["prod"]
```

Practical difference:

If I remove one element from a list used with `count`, indexes can shift and cause unnecessary resource changes.

With `for_each`, resource identity is based on keys, so it is generally more predictable for named resources.

### Q37. What is a dynamic block in Terraform?

Answer:

A dynamic block is used to generate repeated nested configuration blocks inside a Terraform resource.

For example, suppose an EC2 Security Group needs multiple ingress rules.

Instead of writing each rule manually, we can use a dynamic block.

Step 1: Define a variable

```hcl
variable "ingress_rules" {
  default = [
    {
      port = 80
    },
    {
      port = 443
    },
    {
      port = 8080
    }
  ]
}
```

Step 2: Use a dynamic block

```hcl
resource "aws_security_group" "app" {
  name   = "app-sg"
  vpc_id = var.vpc_id

  dynamic "ingress" {
    for_each = var.ingress_rules

    content {
      from_port   = ingress.value.port
      to_port     = ingress.value.port
      protocol    = "tcp"
      cidr_blocks = ["10.0.0.0/16"]
    }
  }
}
```

Step 3: Initialize and validate

```bash
terraform init
terraform validate
```

Step 4: Review plan

```bash
terraform plan
```

Terraform generates three ingress blocks.

Main difference: `for_each` creates multiple resource instances, whereas a dynamic block generates repeated nested blocks within a resource.

### 5\. CI/CD – Top 5 Questions

### Q38. Explain your CI/CD pipeline architecture.

Answer:

In my project, we use GitHub Actions to automate infrastructure and application deployment.

![\[AEWS 3기 - 8주차\] CI/CD  - Github + Git Actions + ArgoCD + ECR + EKS Full Automation 실습 — 개발자](https://images.openai.com/static-rsc-4/AziHKxNB_2o1HDX-vWGeT-iAwdovnUbtxcVDttAT2xjbZi5KP3QtLj7NgddF24B7WxQMACtll2qTekuiKNpjyibP2Ya7qka-209hQhCQHCcT3QmnyRPYPoJbNkYl_TYRdvB-B_zEAoG-KXyLJRUuSeAuomipkBut8OSQPZ60nbFocPl_7dWsbwmD6FihdQUf?purpose=fullsize)

Step 1: Code commit

Developers push application code to GitHub.

Step 2: Trigger pipeline

GitHub Actions starts the workflow based on a push or pull request event.

Step 3: Code validation

The pipeline performs:

* Code checkout.

* Unit tests.

* SonarQube code quality analysis.

* Security and vulnerability scanning.

Step 4: Build Docker image

```bash
docker build -t myapp:latest .
```

Step 5: Push image to ECR

Authenticate with AWS and push the Docker image to Amazon ECR.

Step 6: Deployment

We update the Kubernetes deployment configuration with the new image.

ArgoCD can detect the Git configuration change and synchronize it with EKS.

Step 7: Verification

```bash
kubectl get pods
kubectl rollout status deployment/myapp
```

If deployment fails, we check logs and deployment events and follow the rollback procedure.

This way, we achieve automated, repeatable and controlled application deployment.

### Q39. What is the difference between Jenkins controller and agent?

Answer:

Jenkins follows a distributed architecture where the controller manages the pipeline and agents execute the jobs.

![](https://images.openai.com/static-rsc-4/vKHwthCltzk3-GXlwmjFSp75ahJtsm1TDQ-qyTdQd5J5bCw0Ckq7D0hws4gl7DJYO0DzijUp4KxxS-4ZQRXTVbtHm_JqLl5VF5Q4ybTsvFq10nSxjYEa2-o4-qXOUqYFbweWPAZ71hy8k9I_wm15ytfpCEW8W6wvfZwX0Lv3m5UQrRwxO3sZXuXWYLT6ZvlQ?purpose=fullsize)

1\. Jenkins Controller

* Manages Jenkins configuration.

* Maintains job and pipeline information.

* Schedules jobs.

* Manages agents.

* Provides the Jenkins UI.

2\. Jenkins Agent

* Executes pipeline jobs.

* Runs build commands.

* Performs testing.

* Builds Docker images.

* Can be configured on different machines.

Practical example:

Suppose we have three pipelines:

* Java build.

* Docker build.

* Terraform deployment.

The controller schedules these jobs, and agents execute the actual workload.

Why do we use agents?

To distribute workloads and avoid overloading the Jenkins controller.

### Q40. Difference between GitHub-hosted and self-hosted runners?

Answer:

Both are used to execute GitHub Actions workflows.

| Feature        | GitHub-hosted               | Self-hosted                 |
| -------------- | --------------------------- | --------------------------- |
| Infrastructure | Managed by GitHub           | Managed by us               |
| Maintenance    | GitHub                      | Our team                    |
| Customization  | Limited to available images | More control                |
| Cost           | Based on usage and plan     | Infrastructure cost         |
| Network access | GitHub-hosted environment   | Can access private networks |
| Scaling        | Managed by GitHub           | Must be configured          |

1\. GitHub-hosted runner

Example:

```yaml
runs-on: ubuntu-latest
```

GitHub provides the machine to execute the job.

2\. Self-hosted runner

Example:

```yaml
runs-on: self-hosted
```

We configure and manage our own runner on EC2, a VM or another supported environment.

Practical example:

If our Terraform pipeline needs access to private AWS infrastructure or internal resources, we may use a self-hosted runner with appropriate network connectivity and IAM permissions.

### Q41. How do you troubleshoot pipeline failures?

Answer:

First, I identify the failed stage and then investigate the actual error.

Step 1: Check pipeline execution

Open GitHub Actions or Jenkins and identify the failed job.

Step 2: Check logs

Read the logs from the failed step and identify the exact error.

Step 3: Check common issues

* Incorrect credentials.

* Missing environment variables.

* Docker build failures.

* Terraform validation errors.

* Network connectivity issues.

* Dependency installation failures.

Step 4: Verify credentials

For AWS, check IAM permissions and authentication.

For GitHub Actions, check repository secrets and configured permissions.

Step 5: Reproduce the issue

Run the failed command locally or in a controlled environment.

Example:

```bash
terraform validate
docker build -t test .
```

Step 6: Fix and rerun

Correct the configuration or code and rerun the workflow.

Step 7: Verify

Confirm all stages are successful and the application is deployed correctly.

### Q42. How do you prevent multiple parallel jobs from overloading self-hosted runners?

Answer:

Suppose developers trigger 50 parallel jobs on only two self-hosted runners. This can cause high CPU, memory consumption and node failure.

I would optimize job execution without immediately increasing infrastructure cost.

Step 1: Limit parallel jobs

Use GitHub Actions concurrency:

```yaml
concurrency:
  group: application-build
  cancel-in-progress: false
```

This controls overlapping runs within the specified concurrency group.

Step 2: Configure runner capacity

Use runner groups and appropriate job distribution.

Step 3: Add job-level limits

```yaml
jobs:
  build:
    runs-on: self-hosted
    timeout-minutes: 30
```

Step 4: Optimize pipelines

* Avoid duplicate builds.

* Cache dependencies.

* Reuse Docker layers.

* Reduce unnecessary workflow triggers.

Step 5: Control container resources

Configure CPU and memory limits for jobs or containers where applicable.

Step 6: Monitor runners

Use:

```bash
top
free -h
df -h
```

Also monitor runner queue length, job duration and system metrics.

Step 7: Verify

Run multiple test jobs and check whether runner utilization remains within safe limits.

This way, we improve runner utilization, reduce unnecessary execution and control infrastructure costs.

### 6\. Monitoring and SRE – Top 5 Questions

### Q43. What is the difference between SLA, SLO and SLI?

Answer:

These three terms are used in Site Reliability Engineering to measure service reliability.

1\. SLI – Service Level Indicator

It is the actual measurement of service performance.

Example:

* Application availability.

* Request latency.

* Error rate.

2\. SLO – Service Level Objective

It is the target we want to achieve.

Example:

```text
Application availability target = 99.9%
```

3\. SLA – Service Level Agreement

It is a formal agreement between the service provider and customer.

It may define penalties or service credits if the agreed service level is not met.

Practical example:

Suppose we operate an e-commerce application.

* SLI: Actual availability is 99.95%.

* SLO: Target availability is 99.9%.

* SLA: Customer agreement guarantees 99.5% availability.

Easy way to remember:

* SLI = What we measure.

* SLO = What we target.

* SLA = What we promise.

### Q44. How do you monitor Kubernetes applications using Prometheus and Grafana?

Answer:

Prometheus collects metrics, and Grafana visualizes those metrics through dashboards.

![How to Build a Production-Grade Prometheus Monitoring Stack for Kubernetes | Procedure Blog](https://images.openai.com/static-rsc-4/6nbq-hK5UN5a0YZldS_5VpG9k8mAqImMxZ_oc5qJx6Y2TJdntndtLf5b-aQ-Rk0hotMiauvrpgdsDI6DQrPxZ7NHAQ7Pcuqsmd0ccCXkEvEutbBuTv2LutntSVbiNZJpuHzJPFQ63WiczTSzz7mM7BhMDHVKXz6bK--q_PGVjDjiO339aBkLgvMJNO88X3jl?purpose=fullsize)

Step 1: Install Prometheus

We can install Prometheus using Helm.

```bash
helm repo add prometheus-community \
https://prometheus-community.github.io/helm-charts

helm install monitoring prometheus-community/kube-prometheus-stack
```

Step 2: Configure metrics collection

Prometheus collects metrics from:

* Kubernetes nodes.

* Pods.

* Applications.

* Kube-state-metrics.

* Node Exporter.

Step 3: Install Grafana

Grafana can be installed as part of the kube-prometheus-stack.

Step 4: Configure Prometheus as data source

Add Prometheus as the Grafana data source.

Step 5: Create dashboards

We create dashboards for:

* CPU utilization.

* Memory utilization.

* Pod restarts.

* Node health.

* Request rate.

* Application latency.

* Error rate.

Step 6: Configure alerts

Example PromQL query:

```promql
sum(rate(container_cpu_usage_seconds_total[5m]))
```

For pod restart monitoring:

```promql
increase(kube_pod_container_status_restarts_total[15m])
```

We can configure Alertmanager to send alerts to Slack, email or supported notification systems.

Step 7: Troubleshoot and verify

Check metrics, dashboard data and alerts to ensure monitoring is working correctly.

### Q45. How do you troubleshoot missing data in Grafana?

Answer:

If Grafana dashboards show no data, I check the complete monitoring flow.

Step 1: Check Grafana data source

Go to:

Grafana → Connections → Data Sources.

Verify Prometheus connection and click Save & Test.

Step 2: Check Prometheus status

```bash
kubectl get pods -n monitoring
```

Step 3: Check Prometheus targets

Open Prometheus UI:

```text
http://PROMETHEUS_URL:9090/targets
```

Check whether targets are UP or DOWN.

Step 4: Execute PromQL query

Example:

```promql
up
```

If no metrics are returned, investigate the collection process.

Step 5: Check ServiceMonitor configuration

```bash
kubectl get servicemonitor -A
```

Verify selectors, namespaces and scrape configuration.

Step 6: Check application metrics endpoint

```bash
curl http://APPLICATION_IP:8080/metrics
```

Step 7: Check Grafana dashboard settings

Verify:

* Time range.

* Query.

* Labels.

* Dashboard variables.

This helps identify whether the issue is in Grafana, Prometheus, scraping configuration or the application metrics endpoint.

### Q46. Explain a major production incident you resolved.

Answer – Sample scenario:

One production incident I can explain is an application becoming unavailable because Kubernetes pods were restarting repeatedly.

Step 1: Incident identification

We received an alert from our monitoring system that application availability had decreased.

Step 2: Initial investigation

I checked:

```bash
kubectl get pods -n prod
```

I noticed that some application pods were restarting.

Step 3: Root cause analysis

I checked:

```bash
kubectl describe pod <pod-name> -n prod
```

I found that some containers were getting OOMKilled.

Step 4: Detailed investigation

I checked memory utilization:

```bash
kubectl top pods -n prod
```

I also checked application logs and resource configurations.

Step 5: Resolution

After identifying the memory consumption issue, I worked on the application resource configuration and coordinated the required application-side optimization.

We adjusted the resource limits based on the findings and restored the affected workloads.

Step 6: Verification

```bash
kubectl get pods -n prod
kubectl rollout status deployment/<deployment-name> -n prod
```

I verified application availability and monitored memory utilization.

Step 7: Prevention

We improved memory monitoring and configured alerts to identify similar issues earlier.

Interview tip: This is a sample scenario. Replace it with an incident you have actually handled. Do not claim that you personally resolved an incident unless it reflects your experience.

### Q47. How do you perform RCA and reduce MTTR?

Answer:

RCA means Root Cause Analysis, and MTTR means Mean Time to Recovery or Repair, depending on the organization's definition.

Step 1: Identify the incident

Monitor alerts from CloudWatch, Prometheus or Grafana.

Step 2: Understand the impact

Identify:

* Which application is affected.

* Which environment is affected.

* How many users are impacted.

* When the issue started.

Step 3: Collect evidence

Check:

* Application logs.

* Kubernetes events.

* CPU and memory metrics.

* Network metrics.

* Deployment history.

Step 4: Identify root cause

For example:

* High memory consumption.

* Database connection failure.

* Network issue.

* Incorrect deployment.

* Configuration change.

Step 5: Restore service

Apply the safest corrective action, such as rolling back a deployment, restoring connectivity or fixing resource configuration.

Step 6: Prepare RCA

Document:

* Incident summary.

* Timeline.

* Business impact.

* Root cause.

* Resolution.

* Preventive actions.

Step 7: Reduce MTTR

I focus on:

* Better monitoring and alerting.

* Automated rollback.

* Runbooks.

* Health checks.

* Standard troubleshooting procedures.

* Automated recovery where safe.

This way, we reduce recovery time and prevent repeated production incidents.

### 7\. Scenario-Based Questions – Top 3

### Q48. Application is running, pods are healthy, but users are getting intermittent 503 errors. How will you troubleshoot?

Answer:

First, I will check the complete traffic flow because healthy pods do not always guarantee successful application requests.

![Using GitOps with Amazon Elastic Kubernetes Service with Landbay | AWS Startups](https://images.openai.com/static-rsc-4/6vWMeyA4jsUn7RJcSMlbspsmjR4WkQVH1gt5sPg23krlcHIe5QtJ-rHJt-NhtODS9T0Vt27Q6WhDURI4QsF0Xg3yXLNpIfZMqiWP-pryBcP6hozfGlHKhCsKyZAxBxcYMuzU0fhsTwutxXHIHIrAIi0zqzifg0UX8Bz93vMzvfVa6tPDeGoL0E206_tkYlqW?purpose=fullsize)

Step 1: Check ALB

* Check ALB CloudWatch metrics.

* Check HTTP 503 response count.

* Check target group health.

* Check access logs.

Step 2: Check Kubernetes Service

```bash
kubectl get svc
kubectl describe svc <service-name>
```

Verify Service selectors and ports.

Step 3: Check endpoints

```bash
kubectl get endpoints <service-name>
```

Verify that all expected pods are registered as endpoints.

Step 4: Check Ingress

```bash
kubectl describe ingress <ingress-name>
```

Verify routing rules and ALB configuration.

Step 5: Check application performance

```bash
kubectl top pods
```

Check:

* CPU throttling.

* Memory consumption.

* Request latency.

* Connection pool exhaustion.

Step 6: Check logs

```bash
kubectl logs <pod-name>
```

Check application errors and ALB access logs to understand where 503 is generated.

Step 7: Fix and verify

Depending on the root cause:

* Correct target group health checks.

* Fix Service selectors.

* Resolve application bottlenecks.

* Configure appropriate autoscaling.

* Fix networking issues.

Finally, I test the application repeatedly and monitor 503 metrics.

### Q49. A developer runs 50 parallel pipeline jobs on two self-hosted runners, causing OOM and node failure. How will you resolve it without increasing infrastructure budget?

Answer:

First, I will control the job execution and optimize the existing runner capacity instead of increasing infrastructure immediately.

Step 1: Identify resource utilization

```bash
top
free -h
df -h
```

Check CPU, memory, disk and running processes.

Step 2: Control parallel execution

Use GitHub Actions concurrency groups and runner groups to manage overlapping jobs.

```yaml
concurrency:
  group: build-pipeline
  cancel-in-progress: false
```

Step 3: Optimize pipeline

* Avoid duplicate builds.

* Cache dependencies.

* Reuse Docker layers.

* Remove unnecessary steps.

* Use lightweight build images.

Step 4: Control resource usage

Configure job-level resource limits using containers or other suitable execution isolation.

Step 5: Improve runner distribution

Distribute jobs across the available runners based on their capabilities.

Avoid scheduling too many resource-heavy jobs simultaneously.

Step 6: Monitor

Monitor CPU, memory, disk, queue length and job execution time.

Step 7: Verify

Run multiple test pipelines and confirm that neither runner becomes overloaded.

This way, I improve the existing runner utilization without increasing the infrastructure budget.

### Q50. Application returns 504 Gateway Timeout. Explain your troubleshooting steps from the load balancer to the application pod.

Answer:

A 504 Gateway Timeout means a gateway or proxy did not receive a timely response from its upstream target.

I troubleshoot from the external entry point towards the application.

![504 Gateway Timeout error within 10 seconds for EKS endpoints, despite the AWS ALB timeout configured for 60 seconds. | by Tony Thomas | Medium](https://images.openai.com/static-rsc-4/Sh-ZZt4H926x33BNsbvH2__rmqXJd5rMVlXGehAcpYK1Qb5kw1rcSG-ZfJA4HphmJHVgNwLxYuBJ5tW8vHNmK27OagQjngCf_lFYd7IhxriowbZTwUQyai7_R0L6w4sDYTm0BqWhUko6PV4CIPmqf4E0cRuFz3HD57LGyQpxsqVP6kMxdsTASPtzJvS9_q-1?purpose=fullsize)

Step 1: Check ALB

* Check ALB CloudWatch metrics.

* Check target response time.

* Check 504 error count.

* Check access logs.

Step 2: Check target group

Verify:

* Target health.

* Health check path.

* Target port.

* Target registration.

Step 3: Check Ingress

```bash
kubectl describe ingress <ingress-name>
```

Verify routing rules, backend service and ALB configuration.

Step 4: Check Kubernetes Service

```bash
kubectl describe svc <service-name>
kubectl get endpoints <service-name>
```

Verify that traffic is reaching the correct pods.

Step 5: Check application pods

```bash
kubectl get pods
kubectl logs <pod-name>
kubectl top pods
```

Look for:

* High CPU.

* Memory pressure.

* Slow application response.

* Thread pool exhaustion.

* Application exceptions.

Step 6: Check downstream dependencies

If the application connects to a database or external API, check connection latency and timeouts.

Step 7: Fix and verify

Depending on the issue:

* Optimize slow application requests.

* Fix database performance.

* Correct network connectivity.

* Adjust timeout settings where appropriate.

* Scale the application if required.

Finally, I test the endpoint and verify that response time and 504 errors have returned to normal.

### 8\. Quick DevOps Mock Test – 8 Questions with Answers

### Q51. Which command checks Linux disk utilization?

Correct answer: B

Options:

* A. `free -h`

* B. `df -h`

* C. `top`

* D. `ps -ef`

Explanation:

```bash
df -h
```

Displays filesystem disk usage, including total, used and available space.

### Q52. Which Terraform feature helps create multiple similar resources?

Correct answer: B

Options:

* A. output

* B. count

* C. provider

* D. backend

Explanation:

```hcl
resource "aws_instance" "server" {
  count         = 3
  ami           = var.ami_id
  instance_type = "t3.micro"
}
```

The `count` argument creates three instances.

### Q53. What does OOMKilled indicate in Kubernetes?

Correct answer: B

Options:

* A. DNS failure

* B. Memory limit exceeded

* C. Image unavailable

* D. Network policy issue

Explanation:

OOMKilled indicates that a container was terminated due to memory pressure or exceeding its available memory limit.

Check using:

```bash
kubectl describe pod <pod-name>
```

### Q54. Which AWS service distributes HTTP traffic?

Correct answer: C

Options:

* A. S3

* B. IAM

* C. ALB

* D. CloudTrail

Explanation:

Application Load Balancer distributes HTTP/HTTPS traffic across multiple targets.

It supports:

* Path-based routing.

* Host-based routing.

* Target groups.

* Health checks.

### Q55. What is the purpose of Terraform state locking?

Correct answer: B

Options:

* A. Encrypt passwords

* B. Prevent concurrent state modifications

* C. Create resources

* D. Delete old state

Explanation:

State locking prevents multiple Terraform operations from modifying the same state simultaneously.

### Q56. Which command checks listening ports in Linux?

Correct answer: A

Options:

* A. `ss -tulnp`

* B. `df -h`

* C. `pwd`

* D. `free -h`

Explanation:

```bash
sudo ss -tulnp
```

Displays listening TCP/UDP ports and associated processes.

### Q57. What does readiness probe check?

Correct answer: A

Options:

* A. Whether pod can receive traffic

* B. Whether node has disk space

* C. Whether container image exists

* D. Whether Terraform is initialized

Explanation:

Readiness probe checks whether the application is ready to receive traffic.

If it fails, Kubernetes removes the pod from the Service's ready endpoints.

### Q58. What is an SLO?

Correct answer: A

Options:

* A. Service Level Objective

* B. System Linux Operation

* C. Server Load Output

* D. Service Log Operation

Explanation:

SLO defines the target reliability or performance level of a service.

Example:

```text
Application availability target = 99.9%
```

### Interactive Mock Test

Try answering these questions without looking at the explanations.

DevOps Mock Test

0/8 answered

Q1. Which command checks disk utilization?

A. free -h

B. df -h

C. top

D. ps -ef

Q2. Which Terraform feature creates multiple similar resources?

A. output

B. count

C. provider

D. backend

Q3. What does OOMKilled indicate?

A. DNS failure

B. Memory limit exceeded

C. Image unavailable

D. Network policy issue

Q4. Which AWS service distributes HTTP traffic?

A. S3

B. IAM

C. ALB

D. CloudTrail

Q5. What is Terraform state locking used for?

A. Encrypt passwords

B. Prevent concurrent state modifications

C. Create resources

D. Delete state

Q6. Which command checks listening ports?

A. ss -tulnp

B. df -h

C. pwd

D. free -h

Q7. What does a readiness probe check?

A. Whether pod can receive traffic

B. Node disk space

C. Image existence

D. Terraform initialization

Q8. What is an SLO?

A. Service Level Objective

B. System Linux Operation

C. Server Load Output

D. Service Log Operation

Submit test

### Final preparation strategy

For your 4–6 years DevOps/SRE interviews, I recommend preparing in this order:

| Priority | Topic            | Questions |
| -------- | ---------------- | --------- |
| 1        | Kubernetes & EKS | 10        |
| 2        | AWS              | 10        |
| 3        | Linux            | 10        |
| 4        | Terraform        | 7         |
| 5        | CI/CD            | 5         |
| 6        | Monitoring & SRE | 5         |
| 7        | Scenarios        | 3         |
| 8        | Mock test        | 8         |

Important areas to practise practically:

* Linux troubleshooting commands.

* AWS VPC, IAM, ALB and EC2.

* Kubernetes pod troubleshooting.

* EKS networking and deployment.

* Terraform modules, state and locking.

* GitHub Actions and Jenkins pipelines.

* Prometheus, Grafana and RCA.

* Production 503 and 504 troubleshooting.

Total: 58 questions covered — 50 interview questions and 8 mock-test questions.

My recommendation is to practise these answers aloud, not just read them. Interviewers for experienced DevOps roles generally focus heavily on troubleshooting, architecture and real project scenarios.
