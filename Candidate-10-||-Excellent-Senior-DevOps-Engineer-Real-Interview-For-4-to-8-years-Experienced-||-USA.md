<html>
<body>
<!--StartFragment--><html><head></head><body><p>Absolutely. I’ve cleaned up both interview transcripts and converted them into a <strong>structured DevOps interview Q&amp;A guide</strong>, correcting inaccurate answers and filling in the missing technical details.</p><h1>DevOps Engineer Interview Questions &amp; Answers</h1><h2>1. Introduction</h2><h3>Q1. Tell me about yourself.</h3><p><strong>Answer:</strong></p><p>I have around 7 years of experience in IT, with strong experience in DevOps and Cloud technologies. My core expertise includes <strong>AWS, Linux, Bash/Python scripting, Docker, Kubernetes, Terraform, Ansible, Jenkins, and CI/CD</strong>.</p><p>On AWS, I have worked with services such as <strong>EC2, VPC, S3, IAM, Lambda, RDS, ECS/EKS, CloudWatch, SNS, SQS, and DynamoDB</strong>.</p><p>In DevOps, I have worked on:</p><ul><li><p>CI/CD pipeline implementation</p></li><li><p>Infrastructure provisioning using Terraform</p></li><li><p>Configuration management using Ansible</p></li><li><p>Containerization using Docker</p></li><li><p>Container orchestration using Kubernetes</p></li><li><p>AWS infrastructure and networking</p></li><li><p>Monitoring using Prometheus and Grafana</p></li><li><p>Deployment strategies such as rolling, blue-green, and canary deployments</p></li><li><p>Linux administration and troubleshooting</p></li></ul><p>I have also worked in Agile environments and collaborated with developers, QA, and operations teams to automate and improve the software delivery process.</p><hr><h1>AWS / EC2</h1><h2>2. How do you differentiate between a public and private EC2 instance?</h2><p><strong>Answer:</strong></p><p>An EC2 instance is considered <strong>publicly accessible</strong> when it has a path to the internet through:</p><ol><li><p>A public subnet</p></li><li><p>A route table containing a route such as:<br><code inline="">0.0.0.0/0 → Internet Gateway</code></p></li><li><p>A public IPv4 address or Elastic IP</p></li><li><p>Appropriate Security Group/NACL rules</p></li></ol><p>A private EC2 instance normally does not have a public IP and does not have a direct route to an Internet Gateway.</p><p>For example:</p><pre><code class="language-text">Public Subnet
     |
Route Table
     |
0.0.0.0/0 → Internet Gateway
     |
EC2 + Public IP</code></pre><p>Private:</p><pre><code class="language-text">Private Subnet
     |
Route Table
     |
0.0.0.0/0 → NAT Gateway
     |
Internet</code></pre><p>A private instance can therefore initiate outbound internet connections through a NAT Gateway without being directly reachable from the internet.</p><hr><h2>3. What does 0.0.0.0/0 mean?</h2><p><strong>Answer:</strong></p><p><code inline="">0.0.0.0/0</code> represents <strong>all IPv4 addresses</strong>.</p><p>For example:</p><pre><code class="language-text">Destination: 0.0.0.0/0
Target: Internet Gateway</code></pre><p>means traffic destined for any IPv4 address can be routed through the Internet Gateway, subject to security controls.</p><p>It does <strong>not automatically mean that the server is publicly accessible</strong>. Public accessibility also depends on the subnet, public IP, Security Group, NACL, and other configuration.</p><hr><h2>4. How can you automate installation of software whenever an EC2 instance is launched?</h2><p><strong>Answer:</strong></p><p>We can use <strong>EC2 User Data</strong>.</p><p>User Data allows us to execute scripts automatically during the initial boot of an EC2 instance.</p><p>Example:</p><pre><code class="language-bash">#!/bin/bash

yum update -y
yum install -y python3
yum install -y git</code></pre><p>For Ubuntu:</p><pre><code class="language-bash">#!/bin/bash

apt-get update -y
apt-get install -y python3
apt-get install -y git</code></pre><p>For more complex environments, we can use tools such as:</p><ul><li><p>Terraform</p></li><li><p>Ansible</p></li><li><p>AWS Systems Manager</p></li><li><p>Custom AMIs</p></li><li><p>Packer</p></li></ul><hr><h2>5. Can you make a public EC2 instance private without changing its route table?</h2><p><strong>Answer:</strong></p><p>Yes, if the requirement is specifically to remove its public internet identity, we can <strong>remove/disable the public IPv4 address</strong> associated with the instance's network interface.</p><p>However, simply removing the public IP does not necessarily change the subnet itself from public to private.</p><p>A subnet is considered public based primarily on its route to an <strong>Internet Gateway</strong>.</p><p>For an existing EC2 instance, the safer architectural approach is often to launch/move the workload into an appropriately configured private subnet rather than relying only on removing the public IP.</p><hr><h2>6. What is an ENI?</h2><p><strong>Answer:</strong></p><p>ENI stands for <strong>Elastic Network Interface</strong>.</p><p>It is a virtual network interface attached to AWS resources such as EC2 instances.</p><p>An ENI can have:</p><ul><li><p>Private IPv4 address</p></li><li><p>Secondary private IPs</p></li><li><p>Public IPv4 address association</p></li><li><p>Elastic IP association</p></li><li><p>Security groups</p></li><li><p>MAC address</p></li></ul><p>The ENI provides the network connectivity between the EC2 instance and the VPC.</p><hr><h2>7. What is an EC2 key pair?</h2><p><strong>Answer:</strong></p><p>An EC2 key pair is used primarily for <strong>secure authentication to EC2 instances</strong>.</p><p>It consists of:</p><ul><li><p>Public key — stored by AWS/on the instance</p></li><li><p>Private key — downloaded and securely maintained by the user</p></li></ul><p>For Linux instances, we commonly use:</p><pre><code class="language-bash">ssh -i my-key.pem ec2-user@&lt;IP&gt;</code></pre><p>The private key should never be publicly exposed.</p><hr><h2>8. How does an EC2 instance get its private IP address?</h2><p><strong>Answer:</strong></p><p>When an EC2 instance is launched into a subnet, AWS assigns a private IP address from the subnet's CIDR range.</p><p>For example:</p><pre><code class="language-text">VPC: 10.0.0.0/16
Subnet: 10.0.1.0/24</code></pre><p>An EC2 instance in that subnet may receive:</p><pre><code class="language-text">10.0.1.25</code></pre><p>The IP assignment is managed through the instance's ENI.</p><p>We can also specify a particular private IP during instance/network-interface configuration, provided it belongs to the subnet's CIDR range and is available.</p><hr><h1>S3</h1><h2>9. How can you provide temporary access to a specific S3 object?</h2><p><strong>Answer:</strong></p><p>We can use an <strong>S3 pre-signed URL</strong>.</p><p>A pre-signed URL provides temporary access to a specific object without making the entire bucket public.</p><p>For example:</p><pre><code class="language-text">Private S3 Bucket
      |
      └── interview.mp4
              |
              ↓
      Pre-signed URL
              |
        Valid for 5 minutes</code></pre><p>Using AWS CLI:</p><pre><code class="language-bash">aws s3 presign s3://my-bucket/interview.mp4 \
    --expires-in 300</code></pre><p>Here <code inline="">300</code> seconds means 5 minutes.</p><p>This is a common solution when we want to give temporary access to a private S3 object.</p><hr><h2>10. What is an S3 bucket policy?</h2><p><strong>Answer:</strong></p><p>An S3 bucket policy is a <strong>resource-based IAM policy</strong> attached to an S3 bucket.</p><p>It controls who can perform actions such as:</p><ul><li><p><code inline="">s3:GetObject</code></p></li><li><p><code inline="">s3:PutObject</code></p></li><li><p><code inline="">s3:DeleteObject</code></p></li><li><p><code inline="">s3:ListBucket</code></p></li></ul><p>It can control access based on:</p><ul><li><p>AWS account</p></li><li><p>IAM principal</p></li><li><p>IP address</p></li><li><p>VPC endpoint</p></li><li><p>Conditions</p></li><li><p>Specific objects/prefixes</p></li></ul><hr><h2>11. How can you trigger an action when an object is uploaded to S3?</h2><p><strong>Answer:</strong></p><p>We can configure <strong>S3 Event Notifications</strong>.</p><p>For example:</p><pre><code class="language-text">S3 Upload
   ↓
S3 Event
   ↓
Lambda
   ↓
Processing</code></pre><p>S3 can also send events to:</p><ul><li><p>Lambda</p></li><li><p>SQS</p></li><li><p>SNS</p></li><li><p>EventBridge</p></li></ul><p>For a more complex event-driven architecture:</p><pre><code class="language-text">S3
 ↓
EventBridge/SQS
 ↓
Lambda
 ↓
Step Functions
 ↓
ECS</code></pre><hr><h2>12. How can you automatically delete S3 objects after 6 months?</h2><p><strong>Answer:</strong></p><p>We should use an <strong>S3 Lifecycle Rule</strong> rather than writing a custom script.</p><p>For example:</p><pre><code class="language-text">Object uploaded
      ↓
180 days
      ↓
Delete object</code></pre><p>We can also filter the lifecycle rule by object prefix or suffix.</p><p>For example, only delete:</p><pre><code class="language-text">*.pdf</code></pre><p>after 180 days.</p><hr><h2>13. How can you move S3 objects to another storage class automatically?</h2><p><strong>Answer:</strong></p><p>We can use <strong>S3 Lifecycle Rules</strong>.</p><p>For example:</p><pre><code class="language-text">S3 Standard
     ↓
30 days
     ↓
S3 Standard-IA
     ↓
90 days
     ↓
S3 Glacier
     ↓
180 days
     ↓
Delete</code></pre><p>This helps reduce storage costs while retaining data according to business requirements.</p><hr><h1>IAM</h1><h2>14. What is an IAM Trust Relationship?</h2><p><strong>Answer:</strong></p><p>A trust relationship defines <strong>who or what is allowed to assume an IAM role</strong>.</p><p>For example, an EC2 role can have a trust policy allowing the EC2 service to assume it.</p><p>Conceptually:</p><pre><code class="language-text">EC2
 ↓
AssumeRole
 ↓
IAM Role
 ↓
Permissions</code></pre><p>The <strong>trust policy</strong> answers:</p><blockquote><p>Who can assume this role?</p></blockquote><p>The <strong>permissions policy</strong> answers:</p><blockquote><p>What can the role do?</p></blockquote><hr><h2>15. What is an IAM Permission Boundary?</h2><p><strong>Answer:</strong></p><p>A permission boundary defines the <strong>maximum permissions an IAM user or role can have</strong>.</p><p>For example:</p><pre><code class="language-text">IAM Role
  ↓
S3 Full Access
  +
Permission Boundary
  ↓
S3 Read Only</code></pre><p>The effective permission cannot exceed the boundary.</p><p>A simplified way to remember it:</p><blockquote><p><strong>Identity policy grants permissions; permission boundary limits the maximum permissions.</strong></p></blockquote><hr><h2>16. If an IAM role has S3 Full Access but the permission boundary allows only S3 Read Access, what can the role do?</h2><p><strong>Answer:</strong></p><p>The effective permissions are restricted by the permission boundary.</p><p>Therefore, the role can perform only the S3 operations allowed by both policies.</p><p>If the boundary allows only read operations, the role cannot perform:</p><pre><code class="language-text">PutObject
DeleteObject</code></pre><p>even though the identity policy contains S3 Full Access.</p><hr><h1>AWS Networking</h1><h2>17. How can a private EC2 instance access the internet?</h2><p><strong>Answer:</strong></p><p>We use a <strong>NAT Gateway</strong>.</p><p>The NAT Gateway should be created in a <strong>public subnet</strong>.</p><p>Architecture:</p><pre><code class="language-text">Private EC2
    |
Private Route Table
    |
0.0.0.0/0
    |
NAT Gateway
    |
Public Subnet
    |
Internet Gateway
    |
Internet</code></pre><p>Important point:</p><blockquote><p><strong>NAT Gateway is created in a public subnet, not a private subnet.</strong></p></blockquote><p>The private subnet's route table points internet-bound traffic to the NAT Gateway.</p><hr><h2>18. Where should a NAT Gateway be created?</h2><p><strong>Answer:</strong></p><p>A NAT Gateway should be created in a <strong>public subnet</strong>.</p><p>It requires connectivity to an Internet Gateway and normally uses an Elastic IP for internet access.</p><p>Private subnet route:</p><pre><code class="language-text">0.0.0.0/0 → NAT Gateway</code></pre><p>Public subnet route:</p><pre><code class="language-text">0.0.0.0/0 → Internet Gateway</code></pre><hr><h2>19. How can two VPCs in different AWS accounts communicate?</h2><p><strong>Answer:</strong></p><p>Several approaches are possible.</p><h3>VPC Peering</h3><p>Suitable for relatively simple one-to-one VPC communication.</p><pre><code class="language-text">Account A
VPC A
  |
VPC Peering
  |
VPC B
Account B</code></pre><h3>Transit Gateway</h3><p>Better for connecting many VPCs and/or hybrid networks.</p><pre><code class="language-text">VPC A ─┐
VPC B ─┼── Transit Gateway
VPC C ─┘
           |
       On-Premises</code></pre><p>For cross-account connectivity, we also need appropriate route tables, Security Groups/NACLs, and IAM/resource-sharing configuration.</p><hr><h2>20. VPC Peering vs Transit Gateway?</h2>
VPC Peering | Transit Gateway
-- | --
Point-to-point | Centralized hub
Good for a small number of VPCs | Good for many VPCs
No transitive routing | Supports transitive routing through TGW
Simpler | More scalable
Mesh can become difficult to manage | Centralized architecture

<hr><h1>Scenario-Based Questions You Should Prepare</h1><p>For a <strong>7+ years DevOps interview</strong>, I would especially prepare these scenarios because interviewers commonly use them to distinguish practical experience from theoretical knowledge:</p><h3>AWS</h3><ol><li><p>Design a highly available VPC.</p></li><li><p>Public vs private subnet.</p></li><li><p>NAT Gateway vs Internet Gateway.</p></li><li><p>ALB target unhealthy troubleshooting.</p></li><li><p>Cross-account S3 access.</p></li><li><p>Cross-account VPC connectivity.</p></li><li><p>S3 lifecycle architecture.</p></li><li><p>S3 pre-signed URLs.</p></li><li><p>IAM role vs user vs policy.</p></li><li><p>IAM permission boundary.</p></li><li><p>CloudWatch alarm vs EventBridge.</p></li><li><p>EC2 troubleshooting.</p></li><li><p>RDS cost optimization.</p></li><li><p>Multi-AZ vs Read Replica.</p></li></ol><h3>Kubernetes</h3><ol start="15"><li><p>Pod stuck in <code inline="">Pending</code>.</p></li><li><p><code inline="">CrashLoopBackOff</code>.</p></li><li><p><code inline="">ImagePullBackOff</code>.</p></li><li><p>Service not reaching Pods.</p></li><li><p>Ingress troubleshooting.</p></li><li><p>Target group unhealthy.</p></li><li><p>Readiness vs liveness.</p></li><li><p>Node affinity vs pod affinity.</p></li><li><p>Taints and tolerations.</p></li><li><p>RBAC.</p></li><li><p>ConfigMap vs Secret.</p></li><li><p>StatefulSet vs Deployment.</p></li><li><p>DaemonSet.</p></li><li><p>Rolling vs blue-green vs canary.</p></li><li><p>Kubernetes networking.</p></li><li><p>Production node isolation.</p></li></ol><h3>Terraform</h3><ol start="31"><li><p>Data block vs resource.</p></li><li><p>Terraform import.</p></li><li><p>State file.</p></li><li><p>Remote backend.</p></li><li><p>State locking.</p></li><li><p>Modules.</p></li><li><p>Module outputs.</p></li><li><p>Variables.</p></li><li><p><code inline="">depends_on</code>.</p></li><li><p>Terraform provisioners.</p></li><li><p>Terraform workspace.</p></li><li><p>Drift detection.</p></li><li><p><code inline="">terraform plan</code> vs <code inline="">apply</code>.</p></li><li><p>How to handle secrets in Terraform.</p></li></ol><h3>Docker</h3><ol start="45"><li><p>CMD vs ENTRYPOINT.</p></li><li><p>COPY vs ADD.</p></li><li><p>Multi-stage builds.</p></li><li><p>Docker networking.</p></li><li><p>Docker volumes.</p></li><li><p>Image optimization.</p></li><li><p>Container troubleshooting.</p></li><li><p>Container vs VM.</p></li></ol><h3>CI/CD</h3><ol start="53"><li><p>Jenkins declarative vs scripted pipeline.</p></li><li><p>Jenkins credentials.</p></li><li><p>Pipeline approval.</p></li><li><p>Git branching strategy.</p></li><li><p>SonarQube integration.</p></li><li><p>Container vulnerability scanning.</p></li><li><p>Artifact management.</p></li><li><p>Rollback strategy.</p></li></ol><h3>Linux</h3><ol start="61"><li><p>High CPU troubleshooting.</p></li><li><p>High memory troubleshooting.</p></li><li><p>Disk full troubleshooting.</p></li><li><p>High load average.</p></li><li><p>Zombie processes.</p></li><li><p>File permissions.</p></li><li><p><code inline="">chmod</code> vs <code inline="">chown</code>.</p></li><li><p>Linux networking troubleshooting.</p></li><li><p>Process management.</p></li><li><p>Log troubleshooting.</p></li></ol><hr><h2>Best Interview Answering Strategy</h2><p>For scenario questions, avoid giving only a one-line answer. Use this structure:</p><blockquote><p><strong>1. Identify the problem → 2. Check the relevant configuration → 3. Run commands → 4. Find the root cause → 5. Apply the fix → 6. Validate → 7. Prevent recurrence</strong></p></blockquote><p>For example, if asked:</p><p><strong>"ALB target is unhealthy. What will you do?"</strong></p><p>Don't simply say:</p><blockquote><p>"I will check the logs."</p></blockquote><p>Instead say:</p><blockquote><p>"First I will check the target group's health status and reason code. Then I will verify the health-check protocol, port and path. I will test the application endpoint directly using curl, then check Security Groups, NACLs and routing. If the target is Kubernetes-based, I'll also verify the Service, Endpoints/EndpointSlices, readiness probe and Pod status. Finally, I'll validate the fix by checking that the target becomes healthy and traffic is successfully served."</p></blockquote><p>That style demonstrates <strong>real production troubleshooting experience</strong>, which is what a senior DevOps interviewer generally looks for.</p></body></html><!--EndFragment-->
</body>
</html>