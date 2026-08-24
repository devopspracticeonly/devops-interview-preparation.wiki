<html>
<body>
<!--StartFragment--><html><head></head><body><h1>DevOps Engineer Interview Questions &amp; Answers</h1><h2>1. Tell me about yourself.</h2><p><strong>Answer:</strong></p><p>I have around five years of experience in DevOps and have worked extensively with AWS, Docker, Kubernetes, CI/CD, Terraform, GitHub Actions, Jenkins, and GitLab.</p><p>In Kubernetes, I have worked with Deployments, Services, Ingress, YAML configurations, and containerized application deployments. I have also helped developers with Dockerfile creation and application containerization.</p><p>On AWS, I have hands-on experience with services such as EC2, VPC, RDS, CloudWatch, Route 53, IAM, S3, Load Balancers, and Auto Scaling.</p><p>For Infrastructure as Code, I have worked with Terraform and created reusable modules for EC2, RDS, VPC, networking, and related infrastructure.</p><p>For CI/CD, I currently work with GitHub Actions and have previously worked with Jenkins and GitLab CI/CD.</p><p>Overall, my experience is mainly focused on automating infrastructure, application deployments, monitoring, and improving the reliability and scalability of applications.</p><hr><h1>AWS</h1><h2>2. Your application is running on EC2 and experiences high traffic during business hours. How would you handle it?</h2><p><strong>Answer:</strong></p><p>I would use an <strong>Application Load Balancer with an EC2 Auto Scaling Group</strong>.</p><p>The architecture would look like:</p><pre><code class="language-text">Users
   |
   v
Application Load Balancer
   |
   +--------+--------+
   |        |        |
  EC2      EC2      EC2
   \        |        /
      Auto Scaling
</code></pre><p>I would configure:</p><ul><li><p>Minimum number of instances</p></li><li><p>Desired capacity</p></li><li><p>Maximum number of instances</p></li><li><p>Health checks</p></li><li><p>Scaling policies</p></li></ul><p>For example, if CPU utilization consistently exceeds 70%, the Auto Scaling Group can launch additional instances.</p><p>During low-traffic periods, instances can scale in to reduce cost.</p><p>The Load Balancer distributes traffic across healthy EC2 instances.</p><p>For predictable business-hour traffic, I can also use <strong>scheduled scaling</strong> in addition to dynamic scaling.</p><hr><h2>3. What would you do if an EC2 instance crashes unexpectedly?</h2><p><strong>Answer:</strong></p><p>I would troubleshoot it systematically.</p><h3>Step 1 — Check EC2 status checks</h3><p>I would check the EC2 console for:</p><ul><li><p>System status check</p></li><li><p>Instance status check</p></li></ul><h3>Step 2 — Check CloudWatch</h3><p>I would review:</p><ul><li><p>CPU utilization</p></li><li><p>Memory utilization, if CloudWatch Agent is configured</p></li><li><p>Disk utilization</p></li><li><p>Network metrics</p></li><li><p>Application logs</p></li></ul><h3>Step 3 — Check the instance</h3><p>If I can connect to the server:</p><pre><code class="language-bash">top
free -m
df -h
</code></pre><p>I would identify whether CPU, memory, disk, or a specific process caused the issue.</p><h3>Step 4 — Check logs</h3><p>I would examine system and application logs.</p><h3>Step 5 — Recovery</h3><p>Depending on the root cause, I may:</p><ul><li><p>Restart a failed service</p></li><li><p>Reboot the instance</p></li><li><p>Replace the instance through Auto Scaling</p></li><li><p>Resize the instance</p></li><li><p>Increase EBS capacity</p></li></ul><p>For production applications, I would ideally design the architecture so that a single EC2 failure does not cause downtime.</p><hr><h2>4. A private EC2 instance cannot download files from the internet. What could be wrong?</h2><p><strong>Answer:</strong></p><p>If the EC2 instance is in a private subnet, it needs a <strong>NAT Gateway</strong> for outbound internet access.</p><p>I would check the following:</p><h3>1. NAT Gateway</h3><p>Verify that the NAT Gateway exists and is available.</p><h3>2. NAT Gateway location</h3><p>The NAT Gateway should be deployed in a <strong>public subnet</strong>.</p><h3>3. Public subnet route table</h3><p>The public subnet containing the NAT Gateway should have:</p><pre><code class="language-text">0.0.0.0/0 → Internet Gateway
</code></pre><h3>4. Private subnet route table</h3><p>The private subnet should have:</p><pre><code class="language-text">0.0.0.0/0 → NAT Gateway
</code></pre><h3>5. Security Group/NACL</h3><p>Check whether outbound traffic is allowed.</p><h3>6. DNS</h3><p>Verify that DNS resolution is working.</p><p>For example:</p><pre><code class="language-bash">nslookup google.com
curl https://example.com
</code></pre><p>The important architecture is:</p><pre><code class="language-text">Private EC2
     |
Private Route Table
     |
NAT Gateway
     |
Internet Gateway
     |
Internet
</code></pre><hr><h2>5. Someone accidentally deleted data from S3. How would you restore it?</h2><p><strong>Answer:</strong></p><p>If <strong>S3 Versioning</strong> was enabled, I can restore the deleted object from a previous version.</p><p>When an object is deleted from a versioned bucket, S3 generally adds a delete marker rather than permanently removing the previous version.</p><p>I can remove the delete marker or restore the required previous version.</p><p>For stronger protection, I would also consider:</p><ul><li><p>S3 Versioning</p></li><li><p>S3 Object Lock where appropriate</p></li><li><p>Cross-Region Replication</p></li><li><p>AWS Backup where applicable</p></li><li><p>Appropriate lifecycle policies</p></li></ul><p>If versioning or another backup mechanism was not enabled before deletion, recovery options may be limited.</p><hr><h2>6. How do you connect an on-premises data center to AWS?</h2><p><strong>Answer:</strong></p><p>There are two common approaches:</p><h3>Site-to-Site VPN</h3><p>Creates an encrypted connection between the on-premises network and AWS VPC over the internet.</p><h3>AWS Direct Connect</h3><p>Provides a dedicated network connection between the on-premises environment and AWS.</p><p>The choice depends on requirements such as:</p><ul><li><p>Performance</p></li><li><p>Latency</p></li><li><p>Reliability</p></li><li><p>Cost</p></li><li><p>Security</p></li><li><p>Bandwidth</p></li></ul><p>For example:</p><pre><code class="language-text">On-Premises
     |
Site-to-Site VPN / Direct Connect
     |
AWS
     |
VPC
</code></pre><hr><h1>AWS Networking</h1><h2>7. Two EC2 instances are in different VPCs and cannot communicate. How would you fix it?</h2><p><strong>Answer:</strong></p><p>The two VPCs are separate networks, so communication must be explicitly established.</p><p>For two VPCs, one option is <strong>VPC Peering</strong>.</p><p>The process is:</p><ol><li><p>Create a VPC peering connection.</p></li><li><p>Accept the peering request from the other VPC.</p></li><li><p>Add routes to both VPC route tables.</p></li><li><p>Allow the required traffic through Security Groups.</p></li><li><p>Check Network ACLs if applicable.</p></li><li><p>Ensure the CIDR ranges do not overlap.</p></li></ol><p>For example:</p><pre><code class="language-text">VPC A
10.0.0.0/16
    |
VPC Peering
    |
VPC B
10.1.0.0/16
</code></pre><p>The route tables need appropriate routes such as:</p><pre><code class="language-text">10.1.0.0/16 → VPC Peering Connection
</code></pre><p>and:</p><pre><code class="language-text">10.0.0.0/16 → VPC Peering Connection
</code></pre><p>For many VPCs, I would generally consider <strong>Transit Gateway</strong> instead of creating many individual peering connections.</p><hr><h2>8. How can an EC2 instance securely access an S3 bucket?</h2><p><strong>Answer:</strong></p><p>I would preferably use an <strong>IAM role attached to the EC2 instance</strong>.</p><p>I would:</p><ol><li><p>Create an IAM role.</p></li><li><p>Attach a least-privilege policy allowing the required S3 actions.</p></li><li><p>Attach the IAM role to the EC2 instance.</p></li><li><p>The application can then use the AWS SDK/CLI without storing access keys on the server.</p></li></ol><p>For example, if the application only needs to download objects, I would provide only the required <code inline="">s3:GetObject</code> permission.</p><p>If the EC2 instance is private and must access S3 without NAT or internet access, I can also configure an <strong>S3 VPC Gateway Endpoint</strong>.</p><p>So there are two separate concerns:</p><pre><code class="language-text">IAM Role → Authorization
VPC Endpoint → Private Network Connectivity
</code></pre><hr><h1>Kubernetes</h1><h2>9. Explain the Kubernetes architecture.</h2><p><strong>Answer:</strong></p><p>Kubernetes consists mainly of a <strong>control plane</strong> and <strong>worker nodes</strong>.</p><h3>Control Plane</h3><p>Important components include:</p><ul><li><p><strong>kube-apiserver</strong> — entry point for Kubernetes API requests.</p></li><li><p><strong>etcd</strong> — stores Kubernetes cluster state.</p></li><li><p><strong>kube-scheduler</strong> — decides which node should run a pod.</p></li><li><p><strong>kube-controller-manager</strong> — runs controllers that maintain the desired state.</p></li><li><p><strong>cloud-controller-manager</strong> — integrates Kubernetes with cloud-provider functionality where applicable.</p></li></ul><h3>Worker Node</h3><p>Important components include:</p><ul><li><p><strong>kubelet</strong> — communicates with the API server and manages pods on the node.</p></li><li><p><strong>Container runtime</strong> — runs containers.</p></li><li><p><strong>kube-proxy</strong> — provides/maintains networking rules for Kubernetes Services, depending on the cluster networking implementation.</p></li></ul><p>Simple architecture:</p><pre><code class="language-text">                Control Plane
        +---------------------------+
        | API Server                |
        | Scheduler                 |
        | Controller Manager        |
        | etcd                      |
        +-------------+-------------+
                      |
          +-----------+-----------+
          |           |           |
       Worker      Worker      Worker
        Node        Node        Node
          |           |           |
        Pods        Pods        Pods
</code></pre><hr><h2>10. How would you upgrade an EKS cluster?</h2><p><strong>Answer:</strong></p><p>I would first review AWS/EKS version compatibility and the Kubernetes version upgrade path.</p><p>A typical process is:</p><ol><li><p>Review the current EKS and node versions.</p></li><li><p>Check Kubernetes API deprecations and workload compatibility.</p></li><li><p>Upgrade the EKS control plane.</p></li><li><p>Upgrade managed node groups or replace nodes with the new version.</p></li><li><p>Cordon and drain nodes safely.</p></li><li><p>Verify that workloads are rescheduled successfully.</p></li><li><p>Validate applications, networking, ingress, monitoring, and autoscaling.</p></li><li><p>Remove old nodes after successful validation.</p></li></ol><p>For a node:</p><pre><code class="language-bash">kubectl cordon &lt;node&gt;
kubectl drain &lt;node&gt; --ignore-daemonsets --delete-emptydir-data
</code></pre><p>After the new node is ready:</p><pre><code class="language-bash">kubectl uncordon &lt;node&gt;
</code></pre><p>I would also ensure that <strong>PodDisruptionBudgets, multiple replicas, readiness probes, and sufficient capacity</strong> are configured so that the upgrade does not cause application downtime.</p><hr><h2>11. You have 10 pods and want one pod on every Kubernetes node. How would you achieve this?</h2><p><strong>Answer:</strong></p><p>I would use a <strong>DaemonSet</strong>.</p><p>A DaemonSet ensures that a pod runs on every eligible node.</p><p>This is commonly used for:</p><ul><li><p>Filebeat</p></li><li><p>Fluent Bit</p></li><li><p>Node Exporter</p></li><li><p>Monitoring agents</p></li><li><p>Security agents</p></li></ul><p>Example:</p><pre><code class="language-text">Node 1 → Filebeat
Node 2 → Filebeat
Node 3 → Filebeat
Node 4 → Filebeat
</code></pre><p>If I instead need to distribute replicas as evenly as possible, I would consider <strong>pod anti-affinity</strong> or <strong>topology spread constraints</strong>.</p><p>So:</p><ul><li><p>One pod per node → <strong>DaemonSet</strong></p></li><li><p>Evenly distribute replicas → <strong>Topology Spread Constraints / Anti-affinity</strong></p></li></ul><hr><h1>Kubernetes Application Exposure</h1><h2>12. Your application runs inside Kubernetes and should be accessible using <code inline="">ring.com</code>. How would you configure it?</h2><p><strong>Answer:</strong></p><p>I would use:</p><pre><code class="language-text">Internet
   |
Route 53
   |
Load Balancer
   |
Ingress Controller
   |
Ingress
   |
Service
   |
Pods
</code></pre><h3>Step 1 — Deployment</h3><p>Deploy the application pods.</p><h3>Step 2 — Service</h3><p>Create a Kubernetes Service to provide stable access to the pods.</p><h3>Step 3 — Ingress</h3><p>Create an Ingress resource with the required host:</p><pre><code class="language-yaml">host: ring.com
</code></pre><p>and configure the routing rules.</p><h3>Step 4 — Ingress Controller</h3><p>Deploy an appropriate Ingress Controller, such as AWS Load Balancer Controller depending on the architecture.</p><h3>Step 5 — AWS Load Balancer</h3><p>The controller can provision/configure the appropriate AWS load-balancing resources.</p><h3>Step 6 — Route 53</h3><p>Create a DNS record for:</p><pre><code class="language-text">ring.com
</code></pre><p>pointing to the appropriate load balancer endpoint.</p><h3>Step 7 — TLS</h3><p>For HTTPS, configure TLS using ACM/cert-manager or the appropriate certificate-management approach.</p><hr><h1>Terraform</h1><h2>13. You need to create 10 identical EC2 instances. How would you do it in Terraform?</h2><p><strong>Answer:</strong></p><p>I can use either <code inline="">count</code> or <code inline="">for_each</code>.</p><p>For identical resources:</p><pre><code class="language-hcl">resource "aws_instance" "app" {
  count = 10

  ami           = var.ami_id
  instance_type = var.instance_type
}
</code></pre><p>Terraform will create:</p><pre><code class="language-text">aws_instance.app[0]
aws_instance.app[1]
...
aws_instance.app[9]
</code></pre><p>If I need to create resources based on unique keys or different configurations, I would prefer <code inline="">for_each</code>.</p><hr><h2>14. How would you use a VPC that already exists in AWS?</h2><p><strong>Answer:</strong></p><p>If the VPC already exists, I can use a Terraform <strong>data source</strong>.</p><p>For example:</p><pre><code class="language-hcl">data "aws_vpc" "existing" {
  filter {
    name   = "tag:Name"
    values = ["production-vpc"]
  }
}
</code></pre><p>Then I can reference:</p><pre><code class="language-hcl">data.aws_vpc.existing.id
</code></pre><p>This allows Terraform to read existing infrastructure without creating it.</p><p>I would prefer a data source over hardcoding a VPC ID when the infrastructure needs to dynamically identify the VPC.</p><hr><h2>15. What happens if someone manually deletes a Terraform-managed resource?</h2><p><strong>Answer:</strong></p><p>Suppose Terraform created a VPC and someone manually deletes it from AWS.</p><p>Terraform state still contains information about that resource, but the actual infrastructure no longer exists.</p><p>When I run:</p><pre><code class="language-bash">terraform plan
</code></pre><p>Terraform refreshes the state against the real infrastructure and detects that the resource is missing.</p><p>Terraform will generally propose creating the missing resource again to bring the infrastructure back to the desired configuration.</p><p>I would always run <code inline="">terraform plan</code> first and review the changes before running <code inline="">terraform apply</code>.</p><hr><h2>16. How do you pass output from one Terraform module to another?</h2><p><strong>Answer:</strong></p><p>I would use module outputs.</p><p>For example, suppose the VPC module creates a VPC:</p><pre><code class="language-hcl">output "vpc_id" {
  value = aws_vpc.main.id
}
</code></pre><p>Then the root module can pass it to the EC2 module:</p><pre><code class="language-hcl">module "ec2" {
  source = "./modules/ec2"

  vpc_id = module.vpc.vpc_id
}
</code></pre><p>Terraform automatically understands that the EC2 module depends on the VPC output.</p><p>This creates an implicit dependency:</p><pre><code class="language-text">VPC Module
    |
    | vpc_id
    v
EC2 Module
</code></pre><p>I would use <code inline="">depends_on</code> only when there is a dependency that Terraform cannot infer through resource references.</p><hr><h1>Jenkins / CI-CD</h1><h2>17. Explain the stages of a Jenkins pipeline for deploying an application.</h2><p><strong>Answer:</strong></p><p>The exact stages depend on the application, but a typical pipeline would be:</p><pre><code class="language-text">Checkout
   ↓
Build
   ↓
Unit Test
   ↓
Code Quality
   ↓
Security Scan
   ↓
Docker Build
   ↓
Image Scan
   ↓
Push Image
   ↓
Deploy
   ↓
Smoke Test
</code></pre><p>For a Java application, for example:</p><ol><li><p>Checkout code from Git.</p></li><li><p>Build using Maven.</p></li><li><p>Run unit tests.</p></li><li><p>Run SonarQube analysis.</p></li><li><p>Build the Docker image.</p></li><li><p>Scan the image using a tool such as Trivy.</p></li><li><p>Push the image to a container registry.</p></li><li><p>Deploy to Kubernetes.</p></li><li><p>Run smoke/health checks.</p></li><li><p>Notify the team of the result.</p></li></ol><p>I would also use Jenkins credentials or a dedicated secret-management solution instead of hardcoding credentials in the pipeline.</p><hr><h1>Linux</h1><h2>18. A script gives "Permission Denied". How would you troubleshoot it?</h2><p><strong>Answer:</strong></p><p>First, I would check the file permissions:</p><pre><code class="language-bash">ls -l script.sh
</code></pre><p>If execute permission is missing:</p><pre><code class="language-bash">chmod +x script.sh
</code></pre><p>Then:</p><pre><code class="language-bash">./script.sh
</code></pre><p>If it still fails, I would check:</p><ul><li><p>File ownership</p></li><li><p>Directory permissions</p></li><li><p>User permissions</p></li><li><p>Whether the filesystem is mounted with <code inline="">noexec</code></p></li><li><p>Shebang/interpreter</p></li><li><p>SELinux/AppArmor if applicable</p></li></ul><p>For example:</p><pre><code class="language-bash">ls -l script.sh
id
mount
</code></pre><p>If the script requires root privileges, I would use:</p><pre><code class="language-bash">sudo ./script.sh
</code></pre><p>rather than blindly changing permissions to <code inline="">777</code>.</p><hr><h2>19. Your Linux server is performing very slowly. How would you troubleshoot it?</h2><p><strong>Answer:</strong></p><p>I would troubleshoot the issue layer by layer.</p><h3>1. Check CPU and processes</h3><pre><code class="language-bash">top
</code></pre><p>or:</p><pre><code class="language-bash">htop
</code></pre><p>I would identify processes consuming excessive CPU.</p><h3>2. Check memory</h3><pre><code class="language-bash">free -m
</code></pre><p>I would check available memory and swap usage.</p><h3>3. Check disk space</h3><pre><code class="language-bash">df -h
</code></pre><h3>4. Check inode usage</h3><pre><code class="language-bash">df -i
</code></pre><h3>5. Check disk I/O</h3><pre><code class="language-bash">iostat
</code></pre><h3>6. Check system load</h3><pre><code class="language-bash">uptime
</code></pre><h3>7. Check logs</h3><p>I would inspect system and application logs for errors.</p><h3>8. Check network</h3><p>If the issue appears network-related, I would investigate connectivity, latency, packet loss, and network utilization.</p><h3>9. Identify the root cause</h3><p>For example:</p><pre><code class="language-text">High CPU
   ↓
Identify process
   ↓
Check application logs
   ↓
Determine root cause
   ↓
Restart/fix/scale appropriately
</code></pre><p>I would not immediately kill processes unless I understand their purpose and the impact.</p><hr><h1>Important Corrections from the Original Interview</h1><h2>20. Is NAT Gateway required for EC2 → S3 communication?</h2><p><strong>Answer:</strong></p><p><strong>Not necessarily.</strong></p><p>If the EC2 instance is private and only needs access to S3, an <strong>S3 Gateway VPC Endpoint</strong> is usually preferable.</p><pre><code class="language-text">Private EC2
    |
S3 Gateway Endpoint
    |
S3
</code></pre><p>A NAT Gateway is needed when the private instance needs general outbound internet access.</p><pre><code class="language-text">Private EC2
    |
NAT Gateway
    |
Internet Gateway
    |
Internet
</code></pre><p>This distinction is important in interviews because it demonstrates knowledge of both <strong>network connectivity and AWS architecture</strong>.</p><hr><h2>21. Is <code inline="">chmod 777</code> the correct solution for Permission Denied?</h2><p><strong>Answer:</strong></p><p>No.</p><p>I should first identify why permission is denied.</p><p>If only execute permission is missing:</p><pre><code class="language-bash">chmod +x script.sh
</code></pre><p>If ownership is incorrect, I may use:</p><pre><code class="language-bash">chown user:group script.sh
</code></pre><p>I should follow the <strong>principle of least privilege</strong> rather than giving everyone read, write, and execute access using <code inline="">777</code>.</p><hr><h2>22. Are Taints and Tolerations used to distribute pods equally across nodes?</h2><p><strong>Answer:</strong></p><p>Not primarily.</p><p>Taints and tolerations control <strong>whether a pod is allowed to run on a node</strong>.</p><p>For example:</p><pre><code class="language-text">Node has taint
      ↓
Only pods with matching toleration
      ↓
Can schedule there
</code></pre><p>For distributing pods across nodes, better mechanisms include:</p><ul><li><p>Pod anti-affinity</p></li><li><p>Topology spread constraints</p></li><li><p>DaemonSet when one pod per node is required</p></li></ul><p>This is an important Kubernetes interview distinction.</p><hr><h2>23. Should you always use <code inline="">depends_on</code> between Terraform modules?</h2><p><strong>Answer:</strong></p><p>No.</p><p>Terraform can automatically determine dependencies when one module consumes another module's output.</p><p>For example:</p><pre><code class="language-hcl">module "ec2" {
  vpc_id = module.vpc.vpc_id
}
</code></pre><p>Terraform understands:</p><pre><code class="language-text">module.vpc → module.ec2
</code></pre><p>I would use <code inline="">depends_on</code> only when there is a dependency that cannot be inferred from the resource references.</p><hr><h1>Rapid Revision</h1>
Topic | Key Answer
-- | --
EC2 High Traffic | ALB + Auto Scaling
EC2 Failure | Status checks + CloudWatch + logs + recovery
Private EC2 Internet | NAT Gateway
Private EC2 → S3 | S3 Gateway Endpoint
S3 Recovery | Versioning
On-Prem → AWS | Site-to-Site VPN / Direct Connect
VPC → VPC | Peering / Transit Gateway
EC2 → S3 Authentication | IAM Role
Kubernetes Architecture | Control Plane + Worker Nodes
EKS Upgrade | Control plane → nodes → drain/validate
One Pod Per Node | DaemonSet
Even Pod Distribution | Topology Spread / Anti-affinity
Kubernetes External Access | Route 53 → LB → Ingress → Service → Pod
Terraform Repeated Resources | count / for_each
Existing AWS Resource | Data Source
Terraform Dependency | Module Outputs
Jenkins Pipeline | Checkout → Build → Test → Scan → Image → Deploy
Linux Permission | chmod +x, ownership, user, filesystem
Linux Slow Server | CPU → Memory → Disk → I/O → Network → Logs

</body></html><!--EndFragment-->
</body>
</html>