<html>
<body>
<!--StartFragment--><html><head></head><body><p>Absolutely. I’ve cleaned up the interview, removed the conversational filler, corrected technically inaccurate answers, and rewritten the responses into <strong>professional, interview-ready answers</strong>.</p><h1>Cloud &amp; DevOps Interview — Questions &amp; Answers</h1><h2>1. Tell me about yourself.</h2><p><strong>Answer:</strong></p><p>Hi, my name is Manukumar. I’m a Cloud and DevOps Engineer with around 3 years of experience working with AWS, Azure, and DevOps technologies.</p><p>I started my career at LTI Mindtree as a Cloud Infrastructure Engineer, primarily working with Azure. Later, I transitioned into a DevOps role, where I gained experience with Jenkins, CI/CD pipelines, Git, Docker, Kubernetes, and AWS.</p><p>I have worked on automating infrastructure provisioning, application deployments, containerization, and CI/CD processes. I also have experience with AWS services such as EC2, S3, ECR, VPC, IAM, Lambda, and SNS.</p><p>I recently completed my Master's in Cloud Computing from the National College of Ireland. I also hold certifications such as <strong>AWS Solutions Architect – Associate</strong> and <strong>Microsoft Azure Fundamentals (AZ-900)</strong>, and I’m currently preparing for the <strong>CKA certification</strong>.</p><hr><h1>CI/CD &amp; Jenkins</h1><h2>2. How do you start your day as a DevOps Engineer?</h2><p><strong>Answer:</strong></p><p>I usually start my day by checking emails, Slack or Teams notifications, and any alerts or incidents.</p><p>Then I review the Jira tickets assigned to me and check the status of ongoing tasks. If there are production incidents or business-critical issues, I prioritize those first.</p><p>For incidents, I investigate the root cause, coordinate with the relevant teams, provide an RCA, and implement corrective or preventive actions.</p><p>After that, I continue working on the planned DevOps tasks such as infrastructure changes, CI/CD improvements, deployments, or automation.</p><hr><h2>3. What is the difference between Continuous Delivery and Continuous Deployment?</h2><p><strong>Answer:</strong></p><p><strong>Continuous Delivery</strong> means that every code change is automatically built, tested, and prepared for release. The application is always in a deployable state, but production deployment generally requires manual approval.</p><p><strong>Continuous Deployment</strong> goes one step further. Once the code passes all automated checks, it is automatically deployed to production without manual intervention.</p><h3>Example:</h3><pre><code class="language-text">Developer
   ↓
Git
   ↓
Build
   ↓
Test
   ↓
Security Scan
   ↓
Artifact/Image
   ↓
Continuous Delivery → Manual Approval → Production
                             
Continuous Deployment → Automatically → Production</code></pre><hr><h2>4. How do you manage sensitive information in Jenkins?</h2><p><strong>Answer:</strong></p><p>I never hardcode passwords, tokens, SSH keys, or cloud credentials directly in Jenkinsfiles.</p><p>I use <strong>Jenkins Credentials Manager</strong> to securely store sensitive information.</p><p>During the pipeline, I access those credentials using Jenkins credential bindings, for example:</p><pre><code class="language-groovy">withCredentials([
    usernamePassword(
        credentialsId: 'docker-creds',
        usernameVariable: 'USERNAME',
        passwordVariable: 'PASSWORD'
    )
]) {
    sh 'docker login -u $USERNAME -p $PASSWORD'
}</code></pre><p>For AWS deployments, I would preferably use IAM roles or workload identity mechanisms rather than long-lived access keys whenever possible.</p><hr><h2>5. What stages have you used in a Jenkins pipeline?</h2><p><strong>Answer:</strong></p><p>A typical pipeline I have worked with contains stages such as:</p><ol><li><p>Checkout source code</p></li><li><p>Compile/Build</p></li><li><p>Unit testing</p></li><li><p>Static code analysis</p></li><li><p>Security scanning</p></li><li><p>Build Docker image</p></li><li><p>Scan Docker image</p></li><li><p>Push image to ECR</p></li><li><p>Deploy to Kubernetes</p></li><li><p>Integration testing</p></li><li><p>Approval</p></li><li><p>Production deployment</p></li></ol><p>For example:</p><pre><code class="language-text">Git Checkout
     ↓
Build
     ↓
Unit Test
     ↓
SonarQube
     ↓
Security Scan
     ↓
Docker Build
     ↓
Image Scan
     ↓
Push to ECR
     ↓
Deploy to EKS</code></pre><hr><h1>Git &amp; Branching</h1><h2>6. Explain your complete CI/CD process from developer code to production.</h2><p><strong>Answer:</strong></p><p>The process generally starts when a developer creates or modifies code and pushes it to a Git repository.</p><p>A typical flow is:</p><pre><code class="language-text">Developer
   ↓
Feature Branch
   ↓
Pull Request
   ↓
Code Review
   ↓
CI Pipeline
   ↓
Build
   ↓
Unit Tests
   ↓
SonarQube / Security Scan
   ↓
Docker Build
   ↓
Image Scan
   ↓
Push Image to ECR
   ↓
Deploy to Dev
   ↓
Testing
   ↓
Approval
   ↓
Staging
   ↓
Production</code></pre><p>The exact process depends on the organization's branching and release strategy.</p><hr><h2>7. What branching strategy do you follow?</h2><p><strong>Answer:</strong></p><p>One common approach is to maintain branches such as:</p><ul><li><p><code inline="">main</code> — production-ready code</p></li><li><p><code inline="">develop</code> — integration/development</p></li><li><p><code inline="">feature/*</code> — individual features</p></li><li><p><code inline="">hotfix/*</code> — urgent production fixes</p></li></ul><p>For example:</p><pre><code class="language-text">main
 ├── develop
 │    ├── feature/login
 │    └── feature/payment
 │
 └── hotfix/security-fix</code></pre><p>Developers work on feature branches and create pull requests for code review before merging into the appropriate branch.</p><hr><h2>8. How do you manage application versions?</h2><p><strong>Answer:</strong></p><p>I prefer using <strong>Git tags</strong> and semantic versioning.</p><p>For example:</p><pre><code class="language-text">v1.0.0
v1.1.0
v1.1.1
v2.0.0</code></pre><p>This makes releases traceable and allows us to identify exactly which source-code version produced a particular Docker image or deployment.</p><hr><h1>Hotfix</h1><h2>9. Suppose version 1.0.0 has a production bug. How would you handle a hotfix?</h2><p><strong>Answer:</strong></p><p>I would create a dedicated hotfix branch from the current production version.</p><p>For example:</p><pre><code class="language-text">main
  ↓
v1.0.0

hotfix/payment-fix</code></pre><p>I would implement the fix, run automated tests and security checks, and then create a pull request.</p><p>After validation, the hotfix would be merged back into the production branch and, depending on the branching strategy, also into the development branch to ensure the fix is not lost in future releases.</p><p>I would then create a new version such as:</p><pre><code class="language-text">v1.0.1</code></pre><p>and deploy it.</p><p>If necessary, I would also roll back to the last known-good version before deploying the fix.</p><hr><h1>AWS</h1><h2>10. What AWS services have you worked with?</h2><p><strong>Answer:</strong></p><p>I have worked with several AWS services, including:</p><ul><li><p>EC2</p></li><li><p>S3</p></li><li><p>VPC</p></li><li><p>IAM</p></li><li><p>ECR</p></li><li><p>EKS</p></li><li><p>Lambda</p></li><li><p>SNS</p></li><li><p>SQS</p></li><li><p>Route 53</p></li><li><p>CloudWatch</p></li><li><p>Auto Scaling</p></li><li><p>Load Balancers</p></li><li><p>RDS</p></li></ul><p>I have mainly used these services for infrastructure provisioning, application hosting, networking, monitoring, security, and CI/CD automation.</p><hr><h2>11. How would you transfer S3 data between two AWS accounts?</h2><p><strong>Answer:</strong></p><p>For transferring data between S3 buckets in different AWS accounts, I can use <strong>cross-account S3 access</strong>.</p><p>The source and destination buckets can be configured with appropriate IAM policies and bucket policies.</p><p>For a large or ongoing replication requirement, I can use <strong>S3 Replication</strong>, including cross-account replication.</p><p>For a one-time migration, I could also use AWS CLI or S3 Batch Operations depending on the size and requirements.</p><p>The important part is to follow the principle of least privilege and grant only the required permissions.</p><hr><h1>AWS High Availability &amp; Auto Scaling</h1><h2>12. How would you make an application highly available and scalable in AWS?</h2><p><strong>Answer:</strong></p><p>I would deploy the application across multiple Availability Zones.</p><p>A typical architecture would be:</p><pre><code class="language-text">                Route 53
                    ↓
             Load Balancer
              ↙          ↘
          AZ-1             AZ-2
           ↓                 ↓
        EC2/EKS           EC2/EKS
           ↓                 ↓
              Database</code></pre><p>I would use:</p><ul><li><p>Application Load Balancer</p></li><li><p>Multiple Availability Zones</p></li><li><p>Auto Scaling Groups or Kubernetes HPA</p></li><li><p>Health checks</p></li><li><p>Multi-AZ database configuration</p></li><li><p>CloudWatch monitoring</p></li><li><p>Appropriate backup and disaster-recovery mechanisms</p></li></ul><p>This provides both <strong>high availability</strong> and <strong>scalability</strong>.</p><hr><h2>13. What Auto Scaling policies are available in AWS?</h2><p><strong>Answer:</strong></p><p>Common Auto Scaling policies include:</p><h3>1. Target Tracking</h3><p>Maintains a specific target metric.</p><p>For example:</p><pre><code class="language-text">Target CPU = 60%</code></pre><p>If CPU increases above the target, Auto Scaling adds instances.</p><h3>2. Step Scaling</h3><p>Scaling happens based on predefined ranges.</p><p>For example:</p><pre><code class="language-text">CPU &lt; 50%       → No scaling
CPU 50–70%      → Add 1 instance
CPU 70–85%      → Add 2 instances
CPU &gt; 85%       → Add 4 instances</code></pre><h3>3. Scheduled Scaling</h3><p>Scaling occurs at predefined times.</p><p>For example:</p><pre><code class="language-text">9 AM → Scale to 5
6 PM → Scale to 2</code></pre><h3>4. Simple Scaling</h3><p>Older scaling mechanism based on a CloudWatch alarm and cooldown period.</p><hr><h2>14. If scheduled scaling says to reduce servers to 2 at 6 PM, but CPU utilization is still high, what happens?</h2><p><strong>Answer:</strong></p><p>Scheduled scaling and dynamic scaling policies can both influence the desired capacity.</p><p>However, the final behavior depends on the Auto Scaling configuration and the active scaling policies.</p><p>If the application is still under heavy load, a dynamic policy such as target tracking can subsequently increase capacity again.</p><p>Therefore, we should not assume that the environment will permanently remain at exactly two instances simply because a scheduled action occurred.</p><p>The important point is that <strong>scheduled scaling changes capacity based on time, while dynamic scaling reacts to metrics such as CPU utilization.</strong></p><hr><h1>Kubernetes &amp; EKS</h1><h2>15. Explain the request flow from <code inline="">example.com</code> to a Kubernetes Pod.</h2><p><strong>Answer:</strong></p><p>A typical request flow could be:</p><pre><code class="language-text">User Browser
     ↓
Route 53
     ↓
Application Load Balancer
     ↓
Ingress Controller
     ↓
Kubernetes Service
     ↓
Pod
     ↓
Container
     ↓
Application</code></pre><p>For example:</p><ol><li><p>The user requests <code inline="">example.com</code>.</p></li><li><p>Route 53 resolves the domain.</p></li><li><p>Route 53 points to the ALB.</p></li><li><p>The ALB receives the request.</p></li><li><p>The Ingress Controller applies routing rules.</p></li><li><p>The request is forwarded to the appropriate Kubernetes Service.</p></li><li><p>The Service selects a healthy Pod.</p></li><li><p>The request reaches the application container.</p></li></ol><hr><h2>16. Which Route 53 record would you use for an AWS Load Balancer?</h2><p><strong>Answer:</strong></p><p>For an AWS ALB, I would generally prefer an <strong>Alias record</strong> in Route 53.</p><p>For example:</p><pre><code class="language-text">example.com
     ↓
Route 53 Alias
     ↓
Application Load Balancer</code></pre><p>An Alias record is AWS-native and can point directly to AWS resources such as ALB, NLB, CloudFront, and S3 website endpoints.</p><hr><h2>17. One target in an ALB Target Group is unhealthy. How would you troubleshoot it?</h2><p><strong>Answer:</strong></p><p>I would troubleshoot it systematically.</p><h3>Step 1 — Check Target Health</h3><p>In AWS, I would check:</p><ul><li><p>Target state</p></li><li><p>Health-check status</p></li><li><p>Health-check failure reason</p></li><li><p>Port</p></li><li><p>Protocol</p></li></ul><h3>Step 2 — Check Application</h3><p>Verify that the application is actually listening on the expected port.</p><pre><code class="language-bash">ss -lntp</code></pre><h3>Step 3 — Test Health Endpoint</h3><p>For example:</p><pre><code class="language-bash">curl http://localhost:8080/health</code></pre><h3>Step 4 — Check Security Groups</h3><p>Verify that the target allows traffic from the load balancer's security group.</p><h3>Step 5 — Check Network ACLs and Routing</h3><p>Verify subnet routing and NACL rules.</p><h3>Step 6 — Check Application Logs</h3><pre><code class="language-bash">journalctl</code></pre><p>or application-specific logs.</p><h3>Step 7 — Check Resource Utilization</h3><pre><code class="language-bash">top
free -h
df -h</code></pre><p>I would then fix the actual root cause rather than simply restarting the target.</p><hr><h1>Docker</h1><h2>18. What are the different Docker network types?</h2><p><strong>Answer:</strong></p><p>The commonly used Docker network drivers are:</p><h3>Bridge</h3><p>The default network driver for standalone containers.</p><pre><code class="language-text">Container → Docker Bridge → Host</code></pre><h3>Host</h3><p>The container shares the host's network namespace.</p><h3>None</h3><p>The container has no network connectivity except the loopback interface.</p><h3>Overlay</h3><p>Used for communication between containers across multiple Docker hosts, commonly in Docker Swarm.</p><h3>Macvlan</h3><p>Allows containers to appear as physical devices on the network with their own MAC addresses.</p><hr><h2>19. Why are containers considered lightweight?</h2><p><strong>Answer:</strong></p><p>Containers are lightweight because they share the host operating system's kernel instead of running a complete guest operating system for every application.</p><p>A virtual machine generally looks like:</p><pre><code class="language-text">Host OS
   ↓
Hypervisor
   ↓
Guest OS
   ↓
Application</code></pre><p>Containers look more like:</p><pre><code class="language-text">Host OS
   ↓
Container Runtime
   ↓
Container
   ↓
Application</code></pre><p>Because containers don't require a complete guest OS, they generally start faster and consume fewer resources than traditional virtual machines.</p><hr><h2>20. Can you delete a Docker image while a container created from it is running?</h2><p><strong>Answer:</strong></p><p>Normally, Docker prevents deleting an image that is being used by a running container.</p><p>If the container is stopped, the image can generally be removed if no other containers depend on it.</p><p>Even when an image is removed after a container has been created, the running container may continue using its existing filesystem layers. However, removing the image means you cannot simply recreate another identical container from that local image unless the image is available elsewhere.</p><p>So I would <strong>not delete an image that is required by a running workload</strong> unless I have a clear reason and recovery plan.</p><hr><h1>Kubernetes</h1><h2>21. Why do we use Kubernetes?</h2><p><strong>Answer:</strong></p><p>Kubernetes is a <strong>container orchestration platform</strong>.</p><p>It helps manage containerized applications at scale.</p><p>It provides capabilities such as:</p><ul><li><p>Container scheduling</p></li><li><p>Self-healing</p></li><li><p>Service discovery</p></li><li><p>Load balancing</p></li><li><p>Rolling deployments</p></li><li><p>Rollbacks</p></li><li><p>Horizontal scaling</p></li><li><p>Configuration management</p></li><li><p>Secret management</p></li><li><p>Resource management</p></li></ul><p>For example, instead of manually managing hundreds of containers, Kubernetes can automatically schedule and maintain them across multiple worker nodes.</p><hr><h2>22. How would you prevent Pods in two namespaces from communicating with each other?</h2><p><strong>Answer:</strong></p><p>I would use <strong>Kubernetes NetworkPolicies</strong>.</p><p>By default, Kubernetes networking often allows Pod-to-Pod communication depending on the CNI implementation.</p><p>I can create NetworkPolicies that restrict ingress and/or egress traffic based on:</p><ul><li><p>Namespace</p></li><li><p>Pod labels</p></li><li><p>IP blocks</p></li><li><p>Ports</p></li></ul><p>For example:</p><pre><code class="language-text">namespace: production
        ↓
NetworkPolicy
        ↓
Allow only production → production</code></pre><p>and deny traffic from the development namespace.</p><hr><h2>23. You have two types of Kubernetes nodes: T2.micro and C5.xlarge. Certain Pods must always run on C5.xlarge. How would you achieve this?</h2><p><strong>Answer:</strong></p><p>I would use <strong>node labels and node affinity</strong>.</p><p>First, I would label the C5.xlarge nodes:</p><pre><code class="language-bash">kubectl label nodes &lt;node-name&gt; workload=critical</code></pre><p>Then I would use <code inline="">nodeSelector</code> or, preferably, <strong>node affinity</strong> in the Pod specification.</p><p>Example:</p><pre><code class="language-yaml">affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
        - matchExpressions:
            - key: workload
              operator: In
              values:
                - critical</code></pre><p>For workloads that absolutely must run on specific nodes, I can also combine <strong>taints and tolerations</strong> with node affinity.</p><hr><h1>Kubernetes Secrets</h1><h2>24. Should you use Kubernetes Secret, ConfigMap, or AWS Secrets Manager for certificates and passwords?</h2><p><strong>Answer:</strong></p><p>For sensitive information such as:</p><ul><li><p>Database passwords</p></li><li><p>API tokens</p></li><li><p>TLS private keys</p></li><li><p>Credentials</p></li></ul><p>I would prefer a dedicated secret-management solution such as <strong>AWS Secrets Manager</strong> when operating on AWS.</p><p>Kubernetes Secrets are appropriate for Kubernetes-native secret distribution, but they should not be treated as automatically secure merely because the object is called a Secret.</p><p>For a production AWS environment, I would consider:</p><pre><code class="language-text">AWS Secrets Manager
        ↓
External Secrets Operator
        ↓
Kubernetes Secret
        ↓
Pod</code></pre><p>This allows centralized secret management, access control, auditing, and rotation.</p><hr><h2>25. How would you rotate a database password stored in AWS Secrets Manager?</h2><p><strong>Answer:</strong></p><p>AWS Secrets Manager supports automated secret rotation.</p><p>A typical approach is:</p><pre><code class="language-text">Secrets Manager
       ↓
Rotation Schedule
       ↓
Lambda Rotation Function
       ↓
Database
       ↓
New Password
       ↓
Secrets Manager</code></pre><p>The rotation Lambda typically performs the required steps to create or update the new credential, validate it, and finalize the rotation.</p><p>The application should retrieve the secret dynamically rather than hardcoding the password.</p><hr><h1>Route 53</h1><h2>26. What is Route 53 DNS Failover?</h2><p><strong>Answer:</strong></p><p>Route 53 DNS failover allows traffic to be directed to a primary endpoint when it is healthy and to a secondary endpoint when the primary becomes unhealthy.</p><p>For example:</p><pre><code class="language-text">                Route 53
                   ↓
             Health Check
              ↙       ↘
          Primary    Secondary
          Server      Server</code></pre><p>If the primary endpoint fails the health check, Route 53 can return the secondary endpoint.</p><hr><h1>Terraform</h1><h2>27. What is a Terraform <code inline="">for_each</code>?</h2><p><strong>Answer:</strong></p><p><code inline="">for_each</code> is used when I need to create multiple instances of a resource based on a map or set of values.</p><p>For example:</p><pre><code class="language-hcl">resource "aws_instance" "server" {
  for_each = {
    app1 = "t3.micro"
    app2 = "t3.small"
  }

  instance_type = each.value
}</code></pre><p>Terraform will create separate resources for each item.</p><p><code inline="">for_each</code> is particularly useful when each resource needs a unique key or different configuration.</p><hr><h2>28. What is the difference between <code inline="">count</code> and <code inline="">for_each</code>?</h2><p><strong>Answer:</strong></p><h3><code inline="">count</code></h3><p>Best when creating a fixed number of similar resources.</p><pre><code class="language-hcl">count = 3</code></pre><p>Resources are referenced by numeric indexes:</p><pre><code class="language-text">resource[0]
resource[1]
resource[2]</code></pre><h3><code inline="">for_each</code></h3><p>Best when resources need meaningful unique keys.</p><pre><code class="language-hcl">for_each = {
  dev  = "t3.micro"
  prod = "t3.large"
}</code></pre><p>Resources are referenced using keys:</p><pre><code class="language-text">resource["dev"]
resource["prod"]</code></pre><p>In many real-world scenarios, <code inline="">for_each</code> is easier to maintain because resource identity is based on meaningful keys rather than indexes.</p><hr><h2>29. How can Terraform retrieve details of infrastructure that already exists?</h2><p><strong>Answer:</strong></p><p>Terraform <strong>data sources</strong> are used to query existing infrastructure without managing its lifecycle.</p><p>For example:</p><pre><code class="language-hcl">data "aws_vpc" "existing" {
  filter {
    name   = "tag:Name"
    values = ["demo-vpc"]
  }
}</code></pre><p>Then I can use:</p><pre><code class="language-hcl">data.aws_vpc.existing.id</code></pre><p>in another resource.</p><p>This is different from <code inline="">terraform import</code>.</p><ul><li><p><strong>Data source</strong> → Read existing infrastructure.</p></li><li><p><strong>Import</strong> → Bring an existing resource under Terraform management.</p></li></ul><hr><h2>30. How would you manage Terraform state for Dev, Staging, and Production?</h2><p><strong>Answer:</strong></p><p>I would ensure that each environment has isolated state.</p><p>A common production approach is to use:</p><ul><li><p>Remote backend</p></li><li><p>S3 for state storage</p></li><li><p>DynamoDB locking where applicable</p></li><li><p>Separate state per environment</p></li><li><p>Proper IAM permissions</p></li></ul><p>For example:</p><pre><code class="language-text">S3 Bucket
│
├── dev/terraform.tfstate
├── staging/terraform.tfstate
└── prod/terraform.tfstate</code></pre><p>Alternatively, Terraform workspaces can be used in appropriate scenarios.</p><p>For larger organizations, I generally prefer clear environment separation with dedicated state files and backend configurations because it provides better isolation and reduces the risk of accidentally modifying the wrong environment.</p><hr><h1>Linux</h1><h2>31. How do you troubleshoot a slow Linux server?</h2><p><strong>Answer:</strong></p><p>I follow a systematic approach.</p><h3>1. CPU</h3><pre><code class="language-bash">top
htop
uptime</code></pre><p>I check CPU utilization and load average.</p><h3>2. Memory</h3><pre><code class="language-bash">free -h</code></pre><h3>3. Disk Space</h3><pre><code class="language-bash">df -h</code></pre><h3>4. Disk Usage</h3><pre><code class="language-bash">du -sh *</code></pre><h3>5. Processes</h3><pre><code class="language-bash">ps aux --sort=-%cpu
ps aux --sort=-%mem</code></pre><h3>6. Disk I/O</h3><p>I can use:</p><pre><code class="language-bash">iostat</code></pre><h3>7. Network</h3><p>I check network connectivity and interface statistics.</p><h3>8. Logs</h3><pre><code class="language-bash">journalctl</code></pre><p>and application-specific logs.</p><p>I then correlate CPU, memory, disk I/O, network, and application metrics to identify the actual bottleneck.</p><hr><h2>32. What is the difference between <code inline="">df -h</code> and <code inline="">du -sh</code>?</h2><p><strong>Answer:</strong></p><p><code inline="">df -h</code> shows filesystem-level disk utilization.</p><pre><code class="language-bash">df -h</code></pre><p>It tells me:</p><ul><li><p>Total filesystem size</p></li><li><p>Used space</p></li><li><p>Available space</p></li><li><p>Mount point</p></li></ul><p><code inline="">du -sh</code> shows how much space a particular directory or file is consuming.</p><pre><code class="language-bash">du -sh /var/log</code></pre><p>So:</p><blockquote><p><strong>df = filesystem usage</strong><br><strong>du = directory/file usage</strong></p></blockquote><hr><h2>33. What is the <code inline="">chown</code> command?</h2><p><strong>Answer:</strong></p><p><code inline="">chown</code> is used to change the <strong>owner and/or group</strong> of files and directories.</p><p>Example:</p><pre><code class="language-bash">chown user:group file.txt</code></pre><p>To change ownership recursively:</p><pre><code class="language-bash">chown -R user:group /var/www</code></pre><p>It is commonly used to manage Linux file ownership and permissions.</p><hr><h1>SSH</h1><h2>34. What happens when you SSH into a Linux server?</h2><p><strong>Answer:</strong></p><p>When I execute:</p><pre><code class="language-bash">ssh user@server-ip</code></pre><p>the SSH client establishes a secure connection to the SSH server, normally on TCP port 22.</p><p>The process broadly involves:</p><ol><li><p>DNS/IP resolution if a hostname is used.</p></li><li><p>TCP connection establishment.</p></li><li><p>SSH protocol negotiation.</p></li><li><p>Server identity verification using the host key.</p></li><li><p>User authentication.</p></li><li><p>Session establishment.</p></li><li><p>Encrypted communication between client and server.</p></li></ol><p>If public-key authentication is configured, the client proves possession of the private key corresponding to a public key authorized on the server.</p><p>Importantly, the <strong>private key is not sent to the server</strong>.</p><hr><h1>Kubernetes Scheduling</h1><h2>35. How would you ensure critical Pods run only on specific Kubernetes nodes?</h2><p><strong>Answer:</strong></p><p>I would use a combination of:</p><ul><li><p>Node labels</p></li><li><p>Node affinity</p></li><li><p>Taints and tolerations</p></li></ul><p>For example:</p><pre><code class="language-text">C5.xlarge nodes
      ↓
label: workload=critical
      ↓
Node Affinity
      ↓
Critical Pods</code></pre><p>For stronger isolation, I can taint the critical nodes:</p><pre><code class="language-bash">kubectl taint nodes &lt;node&gt; workload=critical:NoSchedule</code></pre><p>and configure the required Pods with the corresponding toleration.</p><p>This ensures that only intended workloads are scheduled on those nodes.</p><hr><h1>Monitoring</h1><h2>36. How would you monitor a Kubernetes cluster?</h2><p><strong>Answer:</strong></p><p>I would typically use a monitoring stack such as:</p><pre><code class="language-text">Kubernetes
    ↓
Prometheus
    ↓
Metrics
    ↓
Grafana
    ↓
Dashboards &amp; Alerts</code></pre><p>Prometheus collects metrics from Kubernetes and applications, while Grafana visualizes those metrics through dashboards.</p><p>I would monitor:</p><ul><li><p>CPU</p></li><li><p>Memory</p></li><li><p>Pod restarts</p></li><li><p>Node health</p></li><li><p>Disk utilization</p></li><li><p>API server metrics</p></li><li><p>Application metrics</p></li><li><p>Request rate</p></li><li><p>Error rate</p></li><li><p>Latency</p></li></ul><p>For AWS EKS, I could also use <strong>CloudWatch Container Insights</strong> depending on the organization's monitoring requirements.</p><hr><h1>Kubernetes / Docker Deployment Decision</h1><h2>37. When would you deploy an application on EC2 versus Kubernetes?</h2><p><strong>Answer:</strong></p><p>It depends on the application's architecture, operational requirements, and scale.</p><h3>EC2 may be appropriate when:</h3><ul><li><p>The application is simple.</p></li><li><p>It is a traditional monolith.</p></li><li><p>Container orchestration is unnecessary.</p></li><li><p>The operational complexity needs to remain low.</p></li></ul><h3>Kubernetes may be appropriate when:</h3><ul><li><p>The application consists of multiple microservices.</p></li><li><p>Containers need to be managed at scale.</p></li><li><p>We need automated scheduling and self-healing.</p></li><li><p>We need rolling deployments and easy scaling.</p></li><li><p>There are multiple independent services.</p></li></ul><p>However, I would not decide purely based on whether the application is monolithic or microservices. Factors such as team expertise, scale, cost, operational complexity, and business requirements are also important.</p><hr><h1>Behavioral / Scenario Questions</h1><h2>38. Tell me about a challenging situation you faced as a DevOps Engineer.</h2><p><strong>Answer:</strong></p><p>One of the important learning experiences in my DevOps career happened during a deployment.</p><p>While working on a Kubernetes environment, an unintended change was applied to a staging environment, which caused application services to become unavailable for approximately an hour.</p><p>The incident helped me understand that automation alone is not enough; we also need proper controls around production-like environments.</p><p>As a corrective action, we introduced stronger deployment controls such as:</p><ul><li><p>Approval gates</p></li><li><p>Better RBAC</p></li><li><p>Environment-specific access</p></li><li><p>Pipeline validations</p></li><li><p>Change-management practices</p></li><li><p>Deployment checklists</p></li></ul><p>The biggest lesson for me was that DevOps is not only about tools and automation. <strong>Safe automation, access control, monitoring, and process discipline are equally important.</strong></p><hr><h2>39. What have you learned recently?</h2><p><strong>Answer:</strong></p><p>Recently, I have been working on GitOps and Kubernetes deployment practices, particularly with <strong>Argo CD</strong>.</p><p>I worked on a project where the application source code was containerized using Docker and deployed to Kubernetes.</p><p>The deployment flow was approximately:</p><pre><code class="language-text">Developer
   ↓
Git Repository
   ↓
CI Pipeline
   ↓
Docker Image
   ↓
Container Registry
   ↓
Update Helm Configuration
   ↓
Argo CD
   ↓
Kubernetes</code></pre><p>Argo CD continuously monitors the desired state stored in Git and synchronizes the Kubernetes environment with that state.</p><p>Through this project, I improved my understanding of GitOps, Helm, Docker multi-stage builds, Kubernetes deployments, and monitoring with Prometheus and Grafana.</p><hr><h1>Quick Revision — Important Corrections</h1><p>These are some areas from the original interview where you should be especially careful in your next interview:</p>
Topic | Correct concept
-- | --
EC2 public/private | Determined primarily by subnet routing + public IP association
NAT Gateway | Created in a public subnet, not private subnet
S3 temporary access | Pre-signed URL, not bucket policy
S3 automatic deletion | S3 Lifecycle Rule
S3 lifecycle to Glacier | Lifecycle transition rule
CloudWatch Events | Largely superseded by EventBridge
Kubernetes liveness probe | Checks whether container is alive; failure can trigger restart
Kubernetes readiness probe | Determines whether Pod should receive traffic
Kubernetes Secret | Base64 encoding is not encryption
Docker multi-stage build | Uses multiple FROM stages to produce a smaller final image
Terraform existing infrastructure | Use data sources to read; import is for bringing resources under management
SSH | Private key is not transmitted to server
VPC peering | VPC-to-VPC communication
Transit Gateway | Centralized connectivity between multiple VPCs/on-prem networks
Node affinity | Controls Pod placement based on node labels
NetworkPolicy | Controls Pod network traffic
df -h | Filesystem disk usage
du -sh | Directory/file disk usage
chown | Changes file/directory ownership
for_each | Creates resources from a map/set
count | Creates resources based on a numeric count
Route 53 ALB | Prefer Alias record for AWS load balancer
Secret rotation | Can use AWS Secrets Manager rotation, commonly involving Lambda

<h3>⭐ Most important corrections to memorize</h3><p><strong>NAT Gateway:</strong></p><pre><code class="language-text">Private Subnet
     ↓
Private Route Table
     ↓
NAT Gateway
     ↓
Public Subnet
     ↓
Internet Gateway
     ↓
Internet</code></pre><p>The <strong>NAT Gateway itself is created in a public subnet</strong>.</p><p><strong>S3 temporary object access:</strong></p><pre><code class="language-text">Private S3 Bucket
       ↓
Pre-Signed URL
       ↓
Specific Object
       ↓
Temporary Access
       ↓
Expiration</code></pre><p><strong>Kubernetes probes:</strong></p><pre><code class="language-text">Liveness  → "Should this container be restarted?"
Readiness → "Should this Pod receive traffic?"
Startup   → "Has this slow-starting application finished starting?"</code></pre><p>These distinctions are particularly important because the interviewer in your transcript repeatedly tested <strong>scenario-based AWS, Kubernetes, Terraform, Linux, and DevOps fundamentals</strong>, rather than just asking definitions.</p></body></html><!--EndFragment-->
</body>
</html>