<html>
<body>
<!--StartFragment--><html><head></head><body><h1>DevOps Engineer Interview Questions &amp; Answers</h1><h2>AWS | Terraform | Kubernetes | Jenkins | Docker | Linux | Git</h2><h3>1. Tell me about yourself.</h3><p><strong>Answer:</strong></p><p>I’m DH Kumar, and I have around four years of experience as a DevOps Engineer and Infrastructure Analyst at DXE Technology.</p><p>My primary experience includes building and managing CI/CD pipelines using Jenkins, provisioning AWS infrastructure using Terraform, deploying applications on Kubernetes, and managing Docker containers.</p><p>I have hands-on experience with AWS services such as EC2, S3, VPC, IAM, RDS, Lambda, CloudWatch, SNS, and VPC endpoints.</p><p>On the DevOps side, I have worked with Git, GitHub, Jenkins, Docker, Kubernetes, Terraform, Ansible, and basic Linux shell scripting.</p><p>I have also completed AWS Cloud Practitioner and AWS SysOps Administrator certifications.</p><hr><h1>AWS Interview Questions</h1><h3>2. What AWS services have you worked with?</h3><p><strong>Answer:</strong></p><p>I have worked with several AWS services, mainly:</p><ul><li><p>EC2 – compute</p></li><li><p>S3 – object storage</p></li><li><p>VPC – networking</p></li><li><p>IAM – identity and access management</p></li><li><p>RDS – managed databases</p></li><li><p>Lambda – serverless computing</p></li><li><p>CloudWatch – monitoring and logging</p></li><li><p>SNS – notifications</p></li><li><p>EBS – block storage</p></li><li><p>VPC Endpoints – private connectivity to AWS services</p></li><li><p>Transit Gateway – connecting multiple VPCs</p></li><li><p>Auto Scaling Groups – application scalability</p></li></ul><hr><h3>3. How would you troubleshoot a slow EC2 instance?</h3><p><strong>Answer:</strong></p><p>I would troubleshoot it systematically:</p><ol><li><p>Check CPU and memory utilization using CloudWatch.</p></li><li><p>Log in to the Linux server and use:</p><ul><li><p><code inline="">top</code></p></li><li><p><code inline="">htop</code></p></li><li><p><code inline="">ps</code></p></li></ul></li><li><p>Check disk utilization using <code inline="">df -h</code>.</p></li><li><p>Check disk I/O using tools such as <code inline="">iostat</code>.</p></li><li><p>Check memory using <code inline="">free -m</code>.</p></li><li><p>Check network-related metrics if required.</p></li><li><p>Identify processes consuming excessive resources.</p></li><li><p>Check application and system logs.</p></li><li><p>Check whether the instance type is sufficient for the workload.</p></li><li><p>If necessary, resize the EC2 instance or increase EBS capacity.</p></li></ol><p>I would avoid immediately killing a process without understanding why it is consuming resources.</p><hr><h3>4. What is the difference between a public and private EC2 instance?</h3><p><strong>Answer:</strong></p><p>A public EC2 instance is placed in a public subnet and has a route to an Internet Gateway. It can have a public IPv4 address or Elastic IP and can communicate with the internet according to its security rules.</p><p>A private EC2 instance is placed in a private subnet and does not have a direct route to an Internet Gateway. If it needs outbound internet access, it can use a NAT Gateway.</p><p>The important point is that <strong>subnet routing determines whether the instance is publicly reachable</strong>, not simply whether the instance has a public IP.</p><hr><h3>5. How do you create a public and private subnet?</h3><p><strong>Answer:</strong></p><p>I would:</p><ol><li><p>Create a VPC.</p></li><li><p>Create an Internet Gateway and attach it to the VPC.</p></li><li><p>Create public and private subnets.</p></li><li><p>Create a route table for the public subnet.</p></li><li><p>Add:</p></li></ol><pre><code class="language-text">0.0.0.0/0 → Internet Gateway
</code></pre><ol start="6"><li><p>Associate that route table with the public subnet.</p></li><li><p>Create a separate route table for the private subnet.</p></li><li><p>If private instances require outbound internet access, create a NAT Gateway in the public subnet and route private-subnet traffic through it.</p></li></ol><p>Therefore, a subnet is considered public when its route table contains a route to an Internet Gateway.</p><hr><h3>6. How do you troubleshoot an EC2 storage issue?</h3><p><strong>Answer:</strong></p><p>First, I check filesystem utilization:</p><pre><code class="language-bash">df -h
</code></pre><p>Then I identify which directories are consuming space:</p><pre><code class="language-bash">du -sh /*
</code></pre><p>I also check inode utilization:</p><pre><code class="language-bash">df -i
</code></pre><p>If the EBS volume itself is running out of capacity, I increase the EBS volume size and then extend the partition/filesystem inside the Linux instance.</p><p>For example, depending on the filesystem, I may use:</p><pre><code class="language-bash">lsblk
growpart
resize2fs
xfs_growfs
</code></pre><p>I would also check application logs because excessive log generation is a common cause of disk-space issues.</p><hr><h3>7. How do you monitor EC2 CPU and memory?</h3><p><strong>Answer:</strong></p><p>CloudWatch provides metrics such as:</p><ul><li><p>CPU utilization</p></li><li><p>Network traffic</p></li><li><p>Disk-related metrics depending on configuration</p></li><li><p>Status checks</p></li></ul><p>For memory utilization, I would install and configure the <strong>CloudWatch Agent</strong>, because EC2 does not provide memory utilization as a standard CloudWatch metric by default.</p><p>I can then create CloudWatch alarms based on thresholds such as CPU or memory utilization.</p><hr><h3>8. What is the difference between CloudWatch Logs, Metrics, Alarms and Events/EventBridge?</h3><p><strong>Answer:</strong></p><p><strong>CloudWatch Metrics:</strong> Numerical time-series data such as CPU utilization.</p><p><strong>CloudWatch Logs:</strong> Collect and store application, operating-system, and service logs.</p><p><strong>CloudWatch Alarms:</strong> Monitor metrics and trigger actions when thresholds are crossed.</p><p><strong>EventBridge:</strong> Handles event-driven integrations and can trigger targets based on AWS or custom events.</p><p>For example, if EC2 CPU utilization exceeds 80%, a CloudWatch alarm can trigger an SNS notification.</p><hr><h3>9. What is SNS and how have you used it?</h3><p><strong>Answer:</strong></p><p>Amazon SNS is a pub/sub messaging service.</p><p>I can create an SNS topic and subscribe endpoints such as:</p><ul><li><p>Email</p></li><li><p>SMS</p></li><li><p>Lambda</p></li><li><p>SQS</p></li><li><p>HTTP/HTTPS endpoints</p></li></ul><p>For example:</p><pre><code class="language-text">EC2 → CloudWatch Metric → CloudWatch Alarm → SNS Topic → Email
</code></pre><p>If CPU utilization exceeds the configured threshold, the alarm publishes a message to SNS.</p><hr><h3>10. How can you provide temporary access to an S3 object without making the bucket public?</h3><p><strong>Answer:</strong></p><p>I would use an <strong>S3 pre-signed URL</strong>.</p><p>A pre-signed URL provides temporary access to a specific S3 object without making the bucket public.</p><p>It can have an expiration time, for example 15 minutes or 1 hour.</p><p>This is a secure approach when someone needs temporary access to a private object.</p><hr><h3>11. What are S3 lifecycle rules?</h3><p><strong>Answer:</strong></p><p>S3 Lifecycle rules automatically transition or expire objects based on predefined conditions.</p><p>For example:</p><pre><code class="language-text">Day 0       → S3 Standard
Day 30      → Standard-IA
Day 90      → Glacier
Day 365     → Delete
</code></pre><p>This helps reduce storage costs and automate data retention.</p><hr><h3>12. How would you connect three VPCs in three different AWS accounts?</h3><p><strong>Answer:</strong></p><p>For three or more VPCs across AWS accounts, I would prefer <strong>AWS Transit Gateway</strong>.</p><p>The high-level architecture would be:</p><pre><code class="language-text">VPC-A ──┐
VPC-B ──┼── Transit Gateway
VPC-C ──┘
</code></pre><p>The Transit Gateway can be shared across AWS accounts using AWS RAM.</p><p>I would then configure the appropriate VPC route tables and Transit Gateway route tables to allow communication between the required networks.</p><p>For only two VPCs, VPC Peering may be appropriate, but for multiple VPCs, Transit Gateway provides a more scalable architecture.</p><hr><h3>13. How can a private EC2 instance access S3 without internet or NAT Gateway?</h3><p><strong>Answer:</strong></p><p>I would use an <strong>S3 VPC Gateway Endpoint</strong>.</p><p>The architecture would be:</p><pre><code class="language-text">Private EC2
    ↓
Private Subnet Route Table
    ↓
S3 Gateway Endpoint
    ↓
Amazon S3
</code></pre><p>This allows private instances to access S3 without requiring an Internet Gateway or NAT Gateway.</p><hr><h3>14. What are the types of VPC endpoints?</h3><p><strong>Answer:</strong></p><p>The main types are:</p><ol><li><p><strong>Gateway Endpoint</strong></p><ul><li><p>Used for S3 and DynamoDB.</p></li><li><p>Configured through route tables.</p></li></ul></li><li><p><strong>Interface Endpoint</strong></p><ul><li><p>Uses AWS PrivateLink.</p></li><li><p>Creates private network interfaces in the subnet.</p></li><li><p>Used for many AWS services, including Lambda and API-related services.</p></li></ul></li></ol><hr><h1>Jenkins / CI-CD</h1><h3>15. How did you reduce deployment time by 40%?</h3><p><strong>Answer:</strong></p><p>I optimized the CI/CD pipeline by automating and streamlining several stages.</p><p>A typical pipeline was:</p><pre><code class="language-text">GitHub
   ↓
Jenkins
   ↓
Maven Build
   ↓
Unit Tests
   ↓
SonarQube
   ↓
Trivy/Image Scan
   ↓
Docker Build
   ↓
Container Registry
   ↓
GitOps / Argo CD
   ↓
Kubernetes
</code></pre><p>We reduced deployment time by:</p><ul><li><p>Using lightweight Docker base images.</p></li><li><p>Automating the complete build and deployment process.</p></li><li><p>Optimizing Jenkins stages.</p></li><li><p>Running independent stages in parallel where possible.</p></li><li><p>Automating security and code-quality checks.</p></li><li><p>Using GitOps for Kubernetes deployments.</p></li></ul><hr><h3>16. How do you achieve zero-downtime deployment in Kubernetes?</h3><p><strong>Answer:</strong></p><p>Kubernetes Rolling Updates can provide zero-downtime deployment when the application and deployment are configured correctly.</p><p>For example:</p><pre><code class="language-yaml">strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 0
    maxSurge: 1
</code></pre><p>I would also configure:</p><ul><li><p>Readiness probes</p></li><li><p>Liveness probes</p></li><li><p>Multiple replicas</p></li><li><p>Proper Service configuration</p></li><li><p>PodDisruptionBudget where appropriate</p></li></ul><p>The new pods become ready before old pods are terminated, allowing traffic to continue flowing.</p><hr><h3>17. What is the difference between Rolling Update and Blue-Green Deployment?</h3><p><strong>Answer:</strong></p>
Rolling Update | Blue-Green
-- | --
Gradually replaces old pods | Runs old and new versions simultaneously
Requires fewer resources | Requires additional resources
Deployment happens incrementally | Traffic can switch almost instantly
Rollback can be more involved | Rollback is usually easier
Good for normal application updates | Good when quick rollback is important

</body></html><!--EndFragment-->
</body>
</html>