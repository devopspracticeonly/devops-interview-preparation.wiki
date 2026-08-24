<html>
<body>
<!--StartFragment--><html><head></head><body><p>Absolutely. I’ll handle the <strong>two requirements separately</strong>:</p><ol><li><p><strong>All interview questions + technically improved, interview-ready answers</strong> based only on this prompt.</p></li><li><p><strong>All questions consolidated in one copyable box — questions only</strong>, with no answers.</p></li></ol><p>I’ve also corrected technically inaccurate or incomplete statements from the transcript so the answers are stronger for an actual DevOps interview.</p><hr><h1>1. Interview Questions &amp; Improved Answers</h1><h2>1. Tell me about your day-to-day activities and roles and responsibilities in your current project.</h2><p><strong>Answer:</strong></p><p>I have around four years of IT experience. I started my career in production support, where I worked mainly on Apache Tomcat administration, incident management, application monitoring, and service restarts. Later, I transitioned into a DevOps role.</p><p>Currently, my responsibilities include:</p><ul><li><p>Managing and maintaining CI/CD pipelines.</p></li><li><p>Provisioning AWS infrastructure using Terraform.</p></li><li><p>Supporting EC2, S3, RDS, VPC, IAM, ECR, and EKS.</p></li><li><p>Supporting application deployments on EC2 and EKS.</p></li><li><p>Monitoring applications using Grafana, Datadog, and CloudWatch.</p></li><li><p>Troubleshooting deployment and infrastructure-related issues.</p></li><li><p>Working with Docker for containerization.</p></li><li><p>Supporting production and non-production environments.</p></li><li><p>Automating repetitive operational activities using scripting.</p></li></ul><p>My role is a combination of <strong>cloud infrastructure, CI/CD, monitoring, automation, and production support</strong>.</p><hr><h2>2. What AWS services have you worked with?</h2><p><strong>Answer:</strong></p><p>I have worked with several AWS services, including:</p><ul><li><p><strong>EC2</strong> – compute resources.</p></li><li><p><strong>S3</strong> – object storage.</p></li><li><p><strong>RDS</strong> – managed relational databases.</p></li><li><p><strong>IAM</strong> – identity and access management.</p></li><li><p><strong>VPC</strong> – networking and isolation.</p></li><li><p><strong>ECR</strong> – storing Docker container images.</p></li><li><p><strong>EKS</strong> – managed Kubernetes service.</p></li><li><p><strong>Route 53</strong> – DNS management.</p></li><li><p><strong>CloudWatch</strong> – monitoring, logging, and alarms.</p></li></ul><p>My primary hands-on experience is around EC2, VPC, IAM, S3, ECR, EKS, and CI/CD integration.</p><hr><h2>3. How do you differentiate between a public and private EC2 instance?</h2><p><strong>Answer:</strong></p><p>The important point is that <strong>public/private is primarily determined by the subnet's routing and the instance's network configuration</strong>, not simply by whether an instance has a public IP.</p><p>A typical <strong>public EC2 instance</strong>:</p><ul><li><p>Resides in a public subnet.</p></li><li><p>Its subnet route table has a route to an Internet Gateway.</p></li><li><p>It may have a public IPv4 address or Elastic IP.</p></li><li><p>Security groups and NACLs must also allow the required traffic.</p></li></ul><p>A typical <strong>private EC2 instance</strong>:</p><ul><li><p>Resides in a private subnet.</p></li><li><p>Does not have a directly reachable public IP.</p></li><li><p>It can access the internet through a NAT Gateway if required.</p></li><li><p>It is normally accessed through a bastion/jump host, VPN, Direct Connect, or another private connectivity mechanism.</p></li></ul><p>So, while checking an instance, I would inspect the <strong>subnet, route table, Internet Gateway/NAT Gateway configuration, and IP addressing</strong>.</p><hr><h2>4. How do you identify whether a subnet is public or private?</h2><p><strong>Answer:</strong></p><p>I check the subnet's associated route table.</p><p>A subnet is generally considered <strong>public</strong> when its route table contains a route such as:</p><pre><code class="language-text">0.0.0.0/0 → Internet Gateway</code></pre><p>A <strong>private subnet</strong> typically does not have a direct route to an Internet Gateway. If outbound internet access is required, it may have:</p><pre><code class="language-text">0.0.0.0/0 → NAT Gateway</code></pre><p>So I don't determine public/private status simply by looking at the subnet name. I verify the <strong>route table and gateway configuration</strong>.</p><hr><h2>5. Have you worked with Route 53? What types of DNS records do you know?</h2><p><strong>Answer:</strong></p><p>Yes, I have worked with Route 53 for DNS management.</p><p>Common DNS record types include:</p><ul><li><p><strong>A</strong> – maps a hostname to an IPv4 address.</p></li><li><p><strong>AAAA</strong> – maps a hostname to an IPv6 address.</p></li><li><p><strong>CNAME</strong> – maps one hostname to another hostname.</p></li><li><p><strong>Alias</strong> – AWS-specific routing to services such as ALB, CloudFront, and S3 website endpoints.</p></li><li><p><strong>MX</strong> – mail exchange records.</p></li><li><p><strong>TXT</strong> – verification and other text-based information.</p></li><li><p><strong>NS</strong> – name server records.</p></li><li><p><strong>PTR</strong> – reverse DNS, generally managed through the appropriate reverse DNS service.</p></li></ul><p>For example, if I want:</p><pre><code class="language-text">app.example.com → Application Load Balancer</code></pre><p>I can typically use an <strong>Alias record</strong> in Route 53.</p><hr><h2>6. What is an IAM Permission Boundary?</h2><p><strong>Answer:</strong></p><p>An IAM permission boundary is a policy that defines the <strong>maximum permissions an IAM user or role can have</strong>.</p><p>It does not itself grant permissions. Instead, it places an upper limit on the permissions that identity-based policies can provide.</p><p>For example, suppose a developer has an IAM policy allowing access to multiple AWS services, but the permission boundary only allows access to S3 and CloudWatch. The developer cannot obtain permissions beyond that boundary.</p><p>The effective permission is essentially limited by the intersection of:</p><p><strong>Identity-based permissions + Permission Boundary + other applicable policies</strong></p><p>Permission boundaries are useful when delegating IAM administration while maintaining security guardrails.</p><hr><h2>7. How would you automate software installation on an EC2 instance?</h2><p><strong>Answer:</strong></p><p>For a temporary or newly launched EC2 instance, I would use <strong>EC2 User Data</strong> to automate the initial installation.</p><p>For example, I can provide a Bash script through user data that:</p><ol><li><p>Updates the package repository.</p></li><li><p>Installs Git.</p></li><li><p>Installs Python.</p></li><li><p>Installs required dependencies.</p></li><li><p>Clones the application repository.</p></li><li><p>Starts the application.</p></li></ol><p>Example:</p><pre><code class="language-bash">#!/bin/bash

yum update -y
yum install -y git python3

git clone &lt;repository&gt;
cd &lt;application&gt;
python3 app.py</code></pre><p>For more complex or repeatable configuration management, I would consider <strong>Ansible, Packer, Terraform, or a pre-baked AMI</strong> depending on the requirement.</p><p>If the same environment needs to be recreated repeatedly, creating a <strong>custom AMI using Packer</strong> is also a good approach because the software is pre-installed.</p><hr><h2>8. What is an Auto Scaling Group?</h2><p><strong>Answer:</strong></p><p>An Auto Scaling Group, or ASG, manages a group of EC2 instances and maintains the desired capacity.</p><p>It can automatically:</p><ul><li><p>Launch new instances when demand increases.</p></li><li><p>Terminate instances when demand decreases.</p></li><li><p>Replace unhealthy instances.</p></li><li><p>Maintain minimum, maximum, and desired capacity.</p></li></ul><p>For example:</p><pre><code class="language-text">Min capacity = 2
Desired capacity = 2
Max capacity = 6</code></pre><p>If CPU utilization increases significantly, the ASG can launch additional instances according to the configured scaling policy.</p><hr><h2>9. What are the different scaling policies in an Auto Scaling Group?</h2><p><strong>Answer:</strong></p><p>The common scaling policies are:</p><h3>Target Tracking</h3><p>Maintains a specific metric around a target value.</p><p>Example:</p><pre><code class="language-text">Target CPU utilization = 60%</code></pre><p>ASG automatically adds or removes instances to maintain approximately 60% CPU utilization.</p><h3>Step Scaling</h3><p>Uses CloudWatch alarm thresholds and adjusts capacity by different amounts.</p><p>Example:</p><pre><code class="language-text">CPU &gt; 60% → add 2 instances
CPU &gt; 80% → add 4 instances
CPU &gt; 90% → add 5 instances</code></pre><h3>Simple Scaling</h3><p>Uses a single scaling adjustment based on a CloudWatch alarm. It is an older approach and target tracking or step scaling is generally preferred for modern implementations.</p><h3>Scheduled Scaling</h3><p>Changes capacity based on a known schedule.</p><p>For example, if traffic is always high during business hours, we can increase capacity before that period.</p><hr><h2>10. What is the difference between CloudWatch Alarms and CloudWatch Events/EventBridge?</h2><p><strong>Answer:</strong></p><p><strong>CloudWatch Alarms</strong> monitor metrics and perform actions when a threshold is reached.</p><p>For example:</p><pre><code class="language-text">CPU utilization &gt; 80%</code></pre><p>The alarm can trigger an SNS notification or an Auto Scaling action.</p><p><strong>EventBridge</strong>, previously known as CloudWatch Events, is primarily an event-routing service. It can react to events from AWS services or scheduled rules.</p><p>For example:</p><pre><code class="language-text">Every day at 8 AM
        ↓
EventBridge
        ↓
Lambda
        ↓
Start EC2 instances</code></pre><p>So, in simple terms:</p><ul><li><p><strong>CloudWatch Alarm → metric-based monitoring and actions</strong></p></li><li><p><strong>EventBridge → event-based or scheduled automation</strong></p></li></ul><hr><h2>11. What Terraform modules have you created?</h2><p><strong>Answer:</strong></p><p>I have worked with reusable Terraform modules for infrastructure such as:</p><ul><li><p>VPC</p></li><li><p>EC2</p></li><li><p>S3</p></li><li><p>Security Groups</p></li><li><p>IAM</p></li></ul><p>The main purpose of modules is to create <strong>reusable and standardized infrastructure components</strong>.</p><p>For example, instead of writing EC2 configuration separately for every environment, I can create an EC2 module and pass variables such as:</p><pre><code class="language-text">instance_type
ami_id
subnet_id
security_group_ids
environment</code></pre><p>This improves consistency, reusability, and maintainability.</p><hr><h2>12. What is the use of a Terraform data block?</h2><p><strong>Answer:</strong></p><p>A Terraform <code inline="">data</code> block is used to <strong>retrieve information about existing infrastructure or external data</strong> rather than creating a new resource.</p><p>For example, if an AMI already exists, I can retrieve it using a data source:</p><pre><code class="language-hcl">data "aws_ami" "example" {
  ...
}</code></pre><p>Then I can reference:</p><pre><code class="language-hcl">data.aws_ami.example.id</code></pre><p>Other examples include retrieving:</p><ul><li><p>Existing VPCs.</p></li><li><p>Subnets.</p></li><li><p>Security groups.</p></li><li><p>Availability zones.</p></li><li><p>AMIs.</p></li></ul><p>So:</p><p><strong><code inline="">resource</code> → creates/manages infrastructure</strong></p><p><strong><code inline="">data</code> → reads existing information</strong></p><hr><h2>13. How do you create conditional resources in Terraform?</h2><p><strong>Answer:</strong></p><p>Terraform supports conditional resource creation mainly using the <code inline="">count</code> or <code inline="">for_each</code> meta-arguments.</p><p>For example:</p><pre><code class="language-hcl">resource "aws_instance" "example" {
  count = var.create_instance ? 1 : 0

  instance_type = var.instance_type
}</code></pre><p>If:</p><pre><code class="language-text">create_instance = true</code></pre><p>the resource is created.</p><p>If:</p><pre><code class="language-text">create_instance = false</code></pre><p>the resource is not created.</p><p>For multiple uniquely identifiable resources, I would generally prefer <code inline="">for_each</code>.</p><hr><h2>14. Explain the CI/CD pipeline you have worked with.</h2><p><strong>Answer:</strong></p><p>A typical pipeline I have worked with looks like this:</p><pre><code class="language-text">Developer
   ↓
Git
   ↓
Jenkins Pipeline
   ↓
Build
   ↓
Unit Tests
   ↓
SonarQube Analysis
   ↓
Quality Gate
   ↓
Package/Artifact
   ↓
Deploy
   ↓
EC2 / EKS
   ↓
Post-deployment Validation</code></pre><p>The pipeline can be parameterized depending on the environment or application.</p><p>For EC2-based deployments, Jenkins can connect to the target server through SSH and deploy the application.</p><p>For EKS deployments, the pipeline can build the Docker image, push it to ECR, and deploy the application to Kubernetes.</p><hr><h2>15. How would you upgrade an EKS cluster from one Kubernetes version to another?</h2><p><strong>Answer:</strong></p><p>I would follow a controlled upgrade process.</p><h3>Step 1 — Check compatibility</h3><p>Review:</p><ul><li><p>Current Kubernetes version.</p></li><li><p>Target version.</p></li><li><p>EKS add-ons.</p></li><li><p>Kubernetes APIs.</p></li><li><p>Ingress controllers.</p></li><li><p>CSI drivers.</p></li><li><p>Workloads.</p></li></ul><h3>Step 2 — Test in non-production</h3><p>Upgrade the development/staging cluster first and validate applications.</p><h3>Step 3 — Upgrade the EKS control plane</h3><p>Upgrade the EKS control plane to the supported target version.</p><h3>Step 4 — Upgrade add-ons</h3><p>Upgrade components such as:</p><ul><li><p>VPC CNI</p></li><li><p>CoreDNS</p></li><li><p>kube-proxy</p></li><li><p>EBS CSI driver</p></li></ul><h3>Step 5 — Upgrade worker nodes</h3><p>Upgrade managed node groups or self-managed nodes using a controlled rollout.</p><h3>Step 6 — Validate</h3><p>Check:</p><pre><code class="language-bash">kubectl get nodes
kubectl get pods -A
kubectl get events -A</code></pre><p>Then validate application health, ingress, networking, storage, and monitoring.</p><p>For production, I would always follow a documented change process and have a rollback/recovery strategy.</p><hr><h2>16. You mentioned improving deployment efficiency by 30%. How did you achieve that?</h2><p><strong>Answer:</strong></p><p>The improvement came mainly from automating manual deployment activities through CI/CD.</p><p>Previously, deployment involved multiple manual steps such as:</p><ul><li><p>Building the application.</p></li><li><p>Performing validations.</p></li><li><p>Copying artifacts.</p></li><li><p>Logging into servers.</p></li><li><p>Restarting services.</p></li><li><p>Performing post-deployment checks.</p></li></ul><p>By implementing a standardized CI/CD pipeline, these steps became automated and repeatable.</p><p>I would measure the improvement by comparing:</p><pre><code class="language-text">Previous average deployment time
vs.
New automated deployment time</code></pre><p>Other improvements could include parallel execution, reusable pipeline components, caching, automated testing, and removing unnecessary manual approvals.</p><hr><h2>17. What is a Multibranch Pipeline in Jenkins?</h2><p><strong>Answer:</strong></p><p>A Multibranch Pipeline automatically discovers branches in a Git repository and creates a pipeline for each branch containing a Jenkinsfile.</p><p>For example:</p><pre><code class="language-text">dev
staging
main
feature/*</code></pre><p>Each branch can have its own pipeline execution.</p><p>The major advantages are:</p><ul><li><p>Automatic branch discovery.</p></li><li><p>Branch-specific Jenkinsfile.</p></li><li><p>CI for feature branches.</p></li><li><p>Better support for Git-based development.</p></li><li><p>No need to manually create a separate Jenkins job for every branch.</p></li></ul><hr><h2>18. Your Jenkins pipeline fails with "No space left on device." How would you troubleshoot it?</h2><p><strong>Answer:</strong></p><p>First, I would identify which filesystem is full.</p><pre><code class="language-bash">df -h</code></pre><p>Then I would check inode utilization:</p><pre><code class="language-bash">df -i</code></pre><p>because "No space left on device" can also occur when inodes are exhausted.</p><p>Next, I would identify large directories/files:</p><pre><code class="language-bash">du -sh /*
du -sh /var/*
du -sh /var/lib/*</code></pre><p>Depending on the Jenkins setup, I would investigate:</p><ul><li><p>Old Jenkins workspaces.</p></li><li><p>Old build artifacts.</p></li><li><p>Docker images.</p></li><li><p>Docker containers.</p></li><li><p>Docker volumes.</p></li><li><p>Jenkins logs.</p></li><li><p>Temporary files.</p></li><li><p>Core dumps.</p></li></ul><p>For Docker:</p><pre><code class="language-bash">docker system df</code></pre><p>After identifying the cause, I would clean up safely according to organizational policy.</p><p>If additional capacity is genuinely required, I would increase the disk volume and extend the filesystem rather than simply asking another team without first identifying the root cause.</p><hr><h2>19. How would you troubleshoot a Kubernetes pod in CrashLoopBackOff?</h2><p><strong>Answer:</strong></p><p>I would troubleshoot it systematically.</p><p>First:</p><pre><code class="language-bash">kubectl get pods -n &lt;namespace&gt;</code></pre><p>Then:</p><pre><code class="language-bash">kubectl describe pod &lt;pod-name&gt; -n &lt;namespace&gt;</code></pre><p>I would check the events, container state, exit code, probes, mounts, and scheduling information.</p><p>Then check logs:</p><pre><code class="language-bash">kubectl logs &lt;pod-name&gt; -n &lt;namespace&gt;</code></pre><p>If the container restarted:</p><pre><code class="language-bash">kubectl logs &lt;pod-name&gt; -n &lt;namespace&gt; --previous</code></pre><p>I would investigate common causes such as:</p><ul><li><p>Application crash.</p></li><li><p>Incorrect environment variables.</p></li><li><p>Missing Secrets or ConfigMaps.</p></li><li><p>Incorrect command/entrypoint.</p></li><li><p>Failed liveness/readiness probes.</p></li><li><p>Resource limits.</p></li><li><p>Permission issues.</p></li><li><p>Dependency/database connectivity.</p></li><li><p>Configuration errors.</p></li></ul><hr><h2>20. How do you list namespaces in Kubernetes?</h2><p><strong>Answer:</strong></p><pre><code class="language-bash">kubectl get namespaces</code></pre><p>or:</p><pre><code class="language-bash">kubectl get ns</code></pre><hr><h2>21. How do you list all pods running in the production namespace?</h2><p><strong>Answer:</strong></p><pre><code class="language-bash">kubectl get pods -n production</code></pre><p>To list pods across all namespaces:</p><pre><code class="language-bash">kubectl get pods -A</code></pre><hr><h2>22. What is the difference between CMD and ENTRYPOINT in Docker?</h2><p><strong>Answer:</strong></p><p>Both define what runs when a container starts, but they behave differently.</p><h3>ENTRYPOINT</h3><p>Defines the main executable of the container.</p><h3>CMD</h3><p>Provides default arguments or a default command that can be overridden.</p><p>For example:</p><pre><code class="language-dockerfile">ENTRYPOINT ["python3"]
CMD ["app.py"]</code></pre><p>Running:</p><pre><code class="language-bash">docker run myimage</code></pre><p>results in:</p><pre><code class="language-text">python3 app.py</code></pre><p>If I run:</p><pre><code class="language-bash">docker run myimage another.py</code></pre><p>the CMD is replaced, resulting in:</p><pre><code class="language-text">python3 another.py</code></pre><p>So a simple way to remember it is:</p><p><strong>ENTRYPOINT = main executable</strong></p><p><strong>CMD = default argument/command</strong></p><hr><h2>23. What is the difference between ARG and ENV in Docker?</h2><p><strong>Answer:</strong></p><p><code inline="">ARG</code> is primarily used during <strong>image build time</strong>.</p><p>Example:</p><pre><code class="language-dockerfile">ARG APP_VERSION</code></pre><p>It can be passed using:</p><pre><code class="language-bash">docker build --build-arg APP_VERSION=1.0 .</code></pre><p><code inline="">ENV</code> defines an environment variable that is available in the resulting image/container.</p><p>Example:</p><pre><code class="language-dockerfile">ENV APP_ENV=production</code></pre><p>So:</p>
ARG | ENV
-- | --
Mainly build-time | Available in the image/container
Not automatically available at runtime | Available to the application at runtime
Useful for build parameters | Useful for runtime configuration

<p>Sensitive credentials should <strong>not</strong> be baked into either <code inline="">ARG</code> or <code inline="">ENV</code>.</p><hr><h2>24. How would you reduce the size of a Docker image?</h2><p><strong>Answer:</strong></p><p>I would use several techniques:</p><ol><li><p>Use a smaller base image where appropriate.</p></li><li><p>Use multi-stage builds.</p></li><li><p>Remove unnecessary packages and files.</p></li><li><p>Combine related <code inline="">RUN</code> commands where it makes sense.</p></li><li><p>Use <code inline="">.dockerignore</code>.</p></li><li><p>Avoid copying unnecessary files.</p></li><li><p>Remove package-manager caches.</p></li><li><p>Use production-only dependencies.</p></li><li><p>Choose the correct runtime image.</p></li></ol><p>For example, multi-stage builds allow us to compile an application in a larger builder image and copy only the required artifacts into a smaller runtime image.</p><hr><h2>25. How do you manage credentials in Jenkins?</h2><p><strong>Answer:</strong></p><p>I use the <strong>Jenkins Credentials Manager</strong> instead of hardcoding credentials in the Jenkinsfile.</p><p>Credentials can include:</p><ul><li><p>Username/password.</p></li><li><p>SSH keys.</p></li><li><p>API tokens.</p></li><li><p>Secret text.</p></li><li><p>Certificates.</p></li></ul><p>In the pipeline, I can use the <code inline="">withCredentials</code> mechanism to inject credentials only for the required stage.</p><p>For example:</p><pre><code class="language-groovy">withCredentials([string(credentialsId: 'api-token', variable: 'TOKEN')]) {
    sh 'some-command'
}</code></pre><p>I also make sure secrets are not printed in console logs and follow the principle of least privilege.</p><hr><h2>26. How would you manage Jenkins access for different teams?</h2><p><strong>Answer:</strong></p><p>I would implement <strong>role-based access control (RBAC)</strong>.</p><p>For example:</p><h3>Developers</h3><ul><li><p>View jobs.</p></li><li><p>Build selected pipelines.</p></li><li><p>View relevant logs.</p></li></ul><h3>QA</h3><ul><li><p>Execute test/deployment pipelines where required.</p></li><li><p>View build and test results.</p></li></ul><h3>DevOps</h3><ul><li><p>Create and modify pipelines.</p></li><li><p>Manage credentials and agents where authorized.</p></li></ul><h3>Operations</h3><ul><li><p>Access production deployment jobs according to their responsibilities.</p></li></ul><p>Access should follow the <strong>least-privilege principle</strong>.</p><hr><h2>27. How would you add another EC2 instance as a Jenkins agent?</h2><p><strong>Answer:</strong></p><p>I would perform the following steps:</p><ol><li><p>Launch the EC2 instance.</p></li><li><p>Install the required Java/runtime dependency.</p></li><li><p>Configure network connectivity between Jenkins controller and the agent.</p></li><li><p>Create the node/agent configuration in Jenkins.</p></li><li><p>Configure the connection method, such as SSH or an inbound agent.</p></li><li><p>Provide the required credentials securely.</p></li><li><p>Assign labels to the agent.</p></li><li><p>Verify that the agent becomes online.</p></li><li><p>Run a test pipeline using that label.</p></li></ol><p>For example:</p><pre><code class="language-text">Jenkins Controller
       |
       +---- Agent 1
       |
       +---- Agent 2
       |
       +---- New EC2 Agent</code></pre><p>Modern Jenkins terminology generally uses <strong>controller and agents</strong> rather than master/slave.</p><hr><h2>28. Have you worked with AWS Lambda?</h2><p><strong>Answer:</strong></p><p>In the transcript, the answer was that Lambda had not been used directly. A good interview response would be:</p><p><strong>Answer:</strong></p><p>I have limited hands-on experience with Lambda. I understand that AWS Lambda is a serverless compute service used to execute code without managing servers.</p><p>For example, Lambda can be triggered by:</p><ul><li><p>EventBridge.</p></li><li><p>S3 events.</p></li><li><p>API Gateway.</p></li><li><p>SNS.</p></li><li><p>SQS.</p></li><li><p>CloudWatch-related events.</p></li></ul><p>For EC2 scheduling, I would typically use <strong>EventBridge Scheduler/EventBridge rule + Lambda</strong>, or use Systems Manager Automation depending on the requirement.</p><hr><h2>29. How would you troubleshoot an application where the website works but images stored in S3 are not loading?</h2><p><strong>Answer:</strong></p><p>I would troubleshoot it layer by layer.</p><h3>1. Check browser/network errors</h3><p>Use browser developer tools and inspect the failed image request.</p><p>Check:</p><ul><li><p>HTTP status code.</p></li><li><p>S3 URL.</p></li><li><p>DNS.</p></li><li><p>CORS.</p></li><li><p>Access denied errors.</p></li></ul><h3>2. Validate the S3 object</h3><p>Confirm:</p><ul><li><p>Object exists.</p></li><li><p>Correct bucket/key is being used.</p></li><li><p>Correct region.</p></li><li><p>Object is not deleted or incorrectly named.</p></li></ul><h3>3. Check IAM permissions</h3><p>If the EC2 application accesses S3 using an IAM role, verify that the role has the required permissions.</p><p>For example:</p><pre><code class="language-text">s3:GetObject</code></pre><h3>4. Check bucket policy</h3><p>Verify that the bucket policy does not explicitly deny the required access.</p><h3>5. Check networking</h3><p>If the EC2 instance is private and needs private S3 connectivity, verify the <strong>S3 VPC endpoint</strong> and its endpoint policy/routing.</p><h3>6. Check application configuration</h3><p>Verify that the application is generating the correct S3 object URL.</p><h3>7. Check CORS if applicable</h3><p>If the browser directly accesses S3 from a different origin, validate the S3 CORS configuration.</p><p>I would not immediately make the bucket public because that could create a security issue.</p><hr><h2>30. What is VPC Peering and when would you use it?</h2><p><strong>Answer:</strong></p><p>VPC Peering provides private network connectivity between two VPCs using private IP addresses.</p><p>For example:</p><pre><code class="language-text">VPC A
10.0.0.0/16
    |
    | VPC Peering
    |
VPC B
10.1.0.0/16</code></pre><p>It is useful for relatively simple connectivity requirements between VPCs.</p><p>Important considerations:</p><ul><li><p>CIDR ranges must not overlap.</p></li><li><p>Routes must be configured in the relevant route tables.</p></li><li><p>Security groups/NACLs must allow the traffic.</p></li><li><p>Peering is not transitive.</p></li></ul><hr><h2>31. When would you use Transit Gateway instead of VPC Peering?</h2><p><strong>Answer:</strong></p><p>I would use <strong>Transit Gateway</strong> when there are many VPCs or hybrid connectivity requirements.</p><p>For example:</p><pre><code class="language-text">             VPC A
               |
VPC B ---- Transit Gateway ---- VPC C
               |
           On-Premises</code></pre><p>With many VPCs, individual peering connections can become difficult to manage.</p><p>Transit Gateway provides a centralized hub-and-spoke architecture.</p><p>For example:</p><ul><li><p>2 VPCs → VPC Peering may be sufficient.</p></li><li><p>Dozens of VPCs → Transit Gateway is usually easier to manage.</p></li><li><p>Multiple VPCs + on-premises connectivity → Transit Gateway is particularly useful.</p></li></ul><hr><h2>32. How would you contribute to a GitHub repository when you only have read access?</h2><p><strong>Answer:</strong></p><p>If I only have read access, I cannot directly push changes to the repository.</p><p>I would:</p><ol><li><p>Clone the repository.</p></li></ol><pre><code class="language-bash">git clone &lt;repository-url&gt;</code></pre><ol start="2"><li><p>Create a feature branch.</p></li></ol><pre><code class="language-bash">git checkout -b fix-jenkins-pipeline</code></pre><ol start="3"><li><p>Make the required changes.</p></li><li><p>Test the Dockerfile/Jenkinsfile.</p></li><li><p>Commit the changes.</p></li></ol><pre><code class="language-bash">git add .
git commit -m "Fix Jenkins pipeline"</code></pre><ol start="6"><li><p>Push the branch to a repository where I have write access, such as my fork.</p></li></ol><pre><code class="language-bash">git push origin fix-jenkins-pipeline</code></pre><ol start="7"><li><p>Create a Pull Request against the original repository.</p></li></ol><p>If the organization allows contributor access through a fork-based workflow, this is the standard approach.</p><p>If I need to push directly to the original repository, I would need appropriate write permission.</p><hr><h2>33. How do you clone a Git repository?</h2><p><strong>Answer:</strong></p><p>I can use:</p><pre><code class="language-bash">git clone &lt;repository-url&gt;</code></pre><p>For example:</p><pre><code class="language-bash">git clone https://github.com/company/project.git</code></pre><p>Then:</p><pre><code class="language-bash">cd project</code></pre><p>I can create a branch using:</p><pre><code class="language-bash">git checkout -b feature/my-change</code></pre><hr><h2>34. What monitoring tools have you used?</h2><p><strong>Answer:</strong></p><p>I have worked with:</p><ul><li><p>Prometheus</p></li><li><p>Grafana</p></li><li><p>Datadog</p></li><li><p>AWS CloudWatch</p></li></ul><p>Prometheus is useful for collecting time-series metrics.</p><p>Grafana provides visualization and dashboards.</p><p>CloudWatch is AWS's native monitoring and observability platform.</p><p>Datadog provides infrastructure monitoring, application monitoring, logs, metrics, traces, and alerting.</p><hr><h2>35. How would you send application logs to Grafana?</h2><p><strong>Answer:</strong></p><p>Grafana itself is primarily a visualization layer; it is not normally the component that directly collects application logs.</p><p>A common architecture is:</p><pre><code class="language-text">Application
    ↓
Log Collector
    ↓
Loki
    ↓
Grafana</code></pre><p>For example, <strong>Promtail, Grafana Alloy, Fluent Bit, or another collector</strong> can collect logs and send them to Grafana Loki.</p><p>Grafana then queries Loki and displays the logs.</p><p>For metrics, the architecture is different:</p><pre><code class="language-text">Application
    ↓
Prometheus
    ↓
Grafana</code></pre><p>So I would first identify whether I'm dealing with <strong>metrics or logs</strong>.</p><hr><h2>36. What do you understand by ARM templates?</h2><p><strong>Answer:</strong></p><p>ARM stands for <strong>Azure Resource Manager</strong>.</p><p>ARM templates are Infrastructure as Code templates used to provision Azure resources declaratively.</p><p>They are similar conceptually to AWS CloudFormation.</p><p>For example, an ARM template can define:</p><ul><li><p>Virtual networks.</p></li><li><p>Virtual machines.</p></li><li><p>Storage accounts.</p></li><li><p>Network interfaces.</p></li><li><p>Security configurations.</p></li></ul><p>I have knowledge of ARM templates, but my primary Infrastructure as Code experience is with Terraform.</p><hr><h2>37. Have you worked with CloudFormation?</h2><p><strong>Answer:</strong></p><p>I have knowledge of AWS CloudFormation, but my primary Infrastructure as Code experience is with Terraform.</p><p>CloudFormation is AWS's native Infrastructure as Code service, whereas Terraform is a multi-cloud Infrastructure as Code tool.</p><hr><h2>38. How do you pass output from one Terraform module to another?</h2><p><strong>Answer:</strong></p><p>We use <strong>outputs and module references</strong>.</p><p>Suppose module A creates a VPC and outputs its VPC ID:</p><pre><code class="language-hcl">output "vpc_id" {
  value = aws_vpc.main.id
}</code></pre><p>Then module B can receive it as an input:</p><pre><code class="language-hcl">module "ec2" {
  source = "./modules/ec2"

  vpc_id = module.vpc.vpc_id
}</code></pre><p>So the flow is:</p><pre><code class="language-text">Module A
   ↓
Output
   ↓
Root Module
   ↓
Input Variable
   ↓
Module B</code></pre><p>This allows modules to remain reusable and loosely coupled.</p><hr><h2>39. What scripting experience do you have?</h2><p><strong>Answer:</strong></p><p>I have used Python scripting for operational automation.</p><p>For example, after deployment, I can use Python with the <code inline="">requests</code> library to validate application endpoints.</p><p>A simple workflow would be:</p><pre><code class="language-text">Deployment
   ↓
Python script
   ↓
HTTP request
   ↓
Check status code
   ↓
200 OK → Success
Other → Failure</code></pre><p>This can be integrated into the CI/CD pipeline as a post-deployment validation step.</p><hr><h2>40. What major challenge have you faced during your DevOps journey?</h2><p><strong>Answer:</strong></p><p>One challenge I faced was a Jenkins pipeline that was failing after the SonarQube quality analysis had already completed successfully.</p><p>Initially, the code analysis and quality gate appeared to be successful, but Jenkins was not proceeding to the next stage.</p><p>After troubleshooting the logs and pipeline configuration, we identified that the required <strong>SonarQube-to-Jenkins webhook integration</strong> had not been configured correctly.</p><p>After configuring the webhook and verifying the Jenkins endpoint, SonarQube was able to notify Jenkins about the quality gate result, and the pipeline proceeded correctly.</p><h3>Key learning:</h3><p>The main learning was that troubleshooting should not stop at the visible application/tool result. I need to verify the <strong>integration between systems</strong>, including:</p><ul><li><p>Webhooks.</p></li><li><p>Credentials.</p></li><li><p>Network connectivity.</p></li><li><p>URLs.</p></li><li><p>Plugin configuration.</p></li><li><p>Logs.</p></li><li><p>Callback mechanisms.</p></li></ul><p>This experience improved my approach to troubleshooting CI/CD integrations.</p><hr><h1>2. All Interview Questions — Questions Only</h1><p>The following box contains <strong>only the questions extracted/consolidated from this prompt</strong>, cleaned up and without answers.</p><pre><code class="language-text">1. Tell me about your day-to-day activities and roles and responsibilities in your current project.

2. What AWS services have you utilized till now?

3. How do you differentiate between a public EC2 instance and a private EC2 instance?

4. How do you identify whether an EC2 instance is present in a public subnet or a private subnet?

5. How do you differentiate between a public subnet and a private subnet?

6. Have you worked with Route 53?

7. What different types of DNS records can be created in Route 53?

8. What do you understand by an IAM Permission Boundary?

9. How would you automate the installation of software such as Git and Python on an EC2 instance?

10. Have you heard about EC2 User Data?

11. What is an Auto Scaling Group (ASG)?

12. What are the different scaling policies available in an Auto Scaling Group?

13. What is Target Tracking Scaling?

14. What is Step Scaling?

15. What is Simple Scaling?

16. What are CloudWatch Alarms?

17. What are CloudWatch Events/EventBridge?

18. What is the difference between CloudWatch Alarms and CloudWatch Events/EventBridge?

19. What kind of Terraform modules have you created?

20. What is the use of a Terraform data block?

21. How do you create conditional resources in Terraform?

22. What kind of CI/CD pipeline have you implemented?

23. How does your Jenkins pipeline deploy applications to EC2?

24. How does your CI/CD pipeline deploy applications to EKS?

25. How would you upgrade an EKS cluster from one Kubernetes version to another?

26. You mentioned that you improved deployment efficiency by 30%. What kind of improvements did you make?

27. What do you understand by a Multibranch Pipeline in Jenkins?

28. What is the use of a Multibranch Pipeline?

29. Suppose your Jenkins pipeline fails with the error "No space left on device." How would you troubleshoot it?

30. Which Linux commands would you use to check filesystem utilization?

31. How would you identify which directory is consuming the most disk space?

32. How would you check whether the issue is related to inode exhaustion?

33. Have you worked with Kubernetes?

34. Suppose an application deployed on EKS is failing with a CrashLoopBackOff error. How would you troubleshoot it?

35. How do you list all namespaces in a Kubernetes cluster?

36. How do you list all pods running in a particular namespace?

37. How do you list all pods running across all Kubernetes namespaces?

38. Have you worked with Docker?

39. What is the difference between CMD and ENTRYPOINT in Docker?

40. What do you understand by ARG and ENV in Docker?

41. What is the difference between ARG and ENV?

42. How would you reduce the size of a Docker image?

43. What is a multi-stage Docker build?

44. How do you manage credentials in Jenkins?

45. How would you manage permissions for different teams in Jenkins?

46. How would you implement role-based access control in Jenkins?

47. Suppose Jenkins is already running with three agents and you need to add a fourth EC2 instance as a Jenkins agent. How would you do it?

48. How would you onboard an EC2 instance as a Jenkins agent?

49. Have you worked with AWS Lambda?

50. How would you troubleshoot an e-commerce application where the application is working but none of the product images are loading?

51. If the images are stored in S3 and the EC2 application is running in a private network, what would you check when the images are not loading?

52. How would you troubleshoot EC2-to-S3 connectivity?

53. What is the use case of a VPC Endpoint for S3?

54. What is VPC Peering?

55. When would you use VPC Peering?

56. When would you use Transit Gateway instead of VPC Peering?

57. What is the difference between VPC Peering and Transit Gateway?

58. Suppose you have a GitHub repository and another developer has only read access. How can that developer contribute changes to the repository?

59. How do you clone a GitHub repository?

60. What steps would you follow after cloning a GitHub repository to contribute your changes?

61. What monitoring tools have you utilized?

62. How do you utilize Grafana?

63. How does Prometheus integrate with Grafana?

64. How would you send application logs to Grafana?

65. What is the difference between metrics and logs in an observability architecture?

66. What do you understand by ARM templates?

67. Have you developed ARM templates?

68. Have you worked with AWS CloudFormation?

69. What is the difference between Terraform and CloudFormation?

70. If you have to pass an output from one Terraform module to another, how would you do it?

71. What kind of scripting have you done using Bash or Python?

72. How would you use Python for post-deployment application validation?

73. What major challenges have you faced during your DevOps journey?

74. How did you troubleshoot a Jenkins pipeline that was failing after the SonarQube quality gate?

75. What is a SonarQube webhook and why is it required for Jenkins integration?</code></pre><h3>Quick interview note</h3><p>For this interview set, the areas you should be especially strong in are <strong>AWS networking, Terraform, Jenkins, Docker, Kubernetes/EKS, IAM, CI/CD troubleshooting, Linux troubleshooting, and S3/VPC Endpoint connectivity</strong>. The interviewer repeatedly tested whether you understand the <strong>underlying concept</strong>, rather than just knowing the service name or command.</p></body></html><!--EndFragment-->
</body>
</html>