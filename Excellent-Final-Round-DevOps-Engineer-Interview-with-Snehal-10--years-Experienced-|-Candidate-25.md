<html>
<body>
<!--StartFragment--><html><head></head><body><p>Absolutely. I’ve consolidated <strong>only the interview questions from the latest prompt</strong>, removed repetitions/filler words, corrected terminology, and improved the answers using standard DevOps/GCP/AWS/Kubernetes/Terraform knowledge.</p><p>I’ve divided the response into:</p><ol><li><p><strong>Clean Interview Questions + Strong Answers</strong></p></li><li><p><strong>Copyable Box containing ONLY the questions</strong></p></li></ol><hr><h1>1. DevOps Interview Questions &amp; Answers</h1><h2>1. Tell me about yourself.</h2><p><strong>Answer:</strong></p><p>Hi, my name is Snehal. I have around 10 years of experience in DevOps, Platform Engineering, CI/CD, and Cloud Infrastructure.</p><p>Currently, I primarily work with <strong>Google Cloud Platform</strong>, where we follow a microservices-based architecture. We containerize applications using <strong>Docker</strong> and deploy them on <strong>Kubernetes/GKE</strong>.</p><p>My core responsibilities include designing and managing CI/CD pipelines, release management, production deployment troubleshooting, infrastructure provisioning, security, monitoring, and rollback activities.</p><p>I have hands-on experience with tools and technologies such as <strong>GCP, AWS, Kubernetes, GKE, Docker, Jenkins, Terraform, Ansible, Git/GitHub, Helm, SonarQube, Nexus/Artifact Registry</strong>, and security tools.</p><p>I also work closely with application, testing, SRE, operations, and platform teams to coordinate deployments and resolve production issues.</p><hr><h2>2. Which cloud platform have you primarily worked with?</h2><p><strong>Answer:</strong></p><p>Currently, my primary cloud platform is <strong>GCP</strong>. I have also worked with AWS, although my recent and stronger experience is with GCP.</p><hr><h2>3. What GCP services have you worked with?</h2><p><strong>Answer:</strong></p><p>I have primarily worked with:</p><ul><li><p>Compute Engine</p></li><li><p>GKE</p></li><li><p>IAM</p></li><li><p>VPC</p></li><li><p>Subnets</p></li><li><p>Firewall Rules</p></li><li><p>Cloud NAT</p></li><li><p>Secret Manager</p></li><li><p>Artifact Registry</p></li><li><p>Cloud Logging and Monitoring</p></li><li><p>Load Balancing</p></li><li><p>Cloud Run</p></li></ul><p>My main focus has been GKE-based application deployments, networking, IAM, CI/CD, and infrastructure automation.</p><hr><h2>4. Have you worked with Compute Engine?</h2><p><strong>Answer:</strong></p><p>Yes. I have worked with Compute Engine, although most of our application workloads are deployed on GKE.</p><p>Compute Engine is useful when we need direct control over virtual machines, operating systems, installed packages, and infrastructure configuration. For containerized workloads, however, we generally prefer GKE because it provides Kubernetes orchestration, scaling, self-healing, rolling deployments, and workload management.</p><hr><h1>GKE / Kubernetes</h1><h2>5. How would you upgrade a GKE cluster from an older version to the latest supported version?</h2><p><strong>Answer:</strong></p><p>I would follow a controlled upgrade strategy:</p><ol><li><p>Review the GKE release notes and compatibility requirements.</p></li><li><p>Check Kubernetes API deprecations and application compatibility.</p></li><li><p>Test the upgrade in development and staging first.</p></li><li><p>Take backups and verify disaster-recovery procedures.</p></li><li><p>Upgrade the control plane according to GKE's supported upgrade path.</p></li><li><p>Upgrade node pools separately.</p></li><li><p>Use rolling node upgrades so nodes are replaced gradually.</p></li><li><p>Configure proper <strong>PodDisruptionBudgets</strong> and sufficient replicas.</p></li><li><p>Ensure applications have appropriate readiness and liveness probes.</p></li><li><p>Monitor application health, latency, errors, and resource utilization during the upgrade.</p></li><li><p>Upgrade production during an approved maintenance/change window where required.</p></li></ol><p>The important point is that <strong>cluster infrastructure should be upgraded independently from application releases whenever possible</strong>, with enough replicas and disruption controls to maintain availability.</p><hr><h2>6. How do you ensure zero or near-zero downtime during a GKE cluster upgrade?</h2><p><strong>Answer:</strong></p><p>I would ensure that workloads remain available while nodes are being upgraded.</p><p>The key mechanisms are:</p><ul><li><p>Multiple application replicas</p></li><li><p>PodDisruptionBudgets</p></li><li><p>Readiness probes</p></li><li><p>Proper liveness probes</p></li><li><p>Rolling node-pool upgrades</p></li><li><p>Multiple availability zones where applicable</p></li><li><p>Load balancing</p></li><li><p>Proper resource requests and limits</p></li><li><p>Graceful pod termination</p></li><li><p>Application-level redundancy</p></li></ul><p>Before terminating an old node, Kubernetes should safely evict workloads and schedule replacement pods on healthy nodes.</p><p>For critical production applications, I would also monitor traffic and application health throughout the upgrade.</p><hr><h2>7. What happens if one pod is terminated during a cluster upgrade while it is serving traffic?</h2><p><strong>Answer:</strong></p><p>A pod should not simply disappear while actively receiving traffic.</p><p>During graceful termination, Kubernetes removes the pod from the service endpoints and gives it a termination grace period. The readiness probe also ensures that only healthy and ready pods receive traffic.</p><p>If the application has multiple replicas, traffic can continue to be served by the remaining healthy pods while the replacement pod starts.</p><p>For additional protection, I would use:</p><ul><li><p>Multiple replicas</p></li><li><p>PodDisruptionBudget</p></li><li><p>Readiness probes</p></li><li><p>Graceful shutdown handling</p></li><li><p>Proper termination grace period</p></li><li><p>Rolling node upgrades</p></li></ul><p>This provides <strong>zero or near-zero application downtime</strong>, assuming the application itself is designed for high availability.</p><hr><h2>8. What is the difference between Compute Engine, GKE, and Cloud Run?</h2><p><strong>Answer:</strong></p>
Service | Purpose
-- | --
Compute Engine | Infrastructure-level VM management
GKE | Managed Kubernetes platform for containerized applications
Cloud Run | Fully managed serverless container execution

<p>Permissions can also be scoped by <strong>folders</strong>, jobs, and environments.</p><p>For example:</p><pre><code class="language-text">Jenkins
├── Development
│   ├── App-A
│   ├── App-B
│
├── QA
│   ├── App-A
│   ├── App-B
│
└── Production
    ├── App-A
    ├── App-B</code></pre><p>Then access can be granted at the folder/job level.</p><hr><h2>30. How would you prevent developers from seeing production pipelines?</h2><p><strong>Answer:</strong></p><p>I would organize Jenkins jobs into separate folders and apply folder-level authorization.</p><p>For example:</p><pre><code class="language-text">Development/
QA/
Staging/
Production/</code></pre><p>Developers can receive permissions only on the Development folder.</p><p>QA can receive permissions on QA.</p><p>Operations/DevOps can receive permissions on Production.</p><p>This can be implemented using Jenkins authorization strategies and folder-level permissions.</p><hr><h1>Terraform</h1><h2>31. Have you worked with infrastructure provisioning?</h2><p><strong>Answer:</strong></p><p>Yes. I have primarily used <strong>Terraform</strong> for infrastructure provisioning.</p><p>I have worked with reusable modules such as:</p><ul><li><p>GKE</p></li><li><p>IAM</p></li><li><p>Networking</p></li><li><p>Compute</p></li><li><p>Load Balancers</p></li><li><p>Other cloud infrastructure components</p></li></ul><hr><h2>32. How do you make Terraform modules reusable?</h2><p><strong>Answer:</strong></p><p>I make Terraform modules reusable by separating the infrastructure logic from environment-specific values.</p><p>For example:</p><pre><code class="language-text">modules/
  gke/
  network/
  iam/
  compute/</code></pre><p>Each module contains reusable resources and variables.</p><p>Environment-specific configurations provide:</p><ul><li><p>Project/account</p></li><li><p>Region</p></li><li><p>Machine type</p></li><li><p>Network</p></li><li><p>Subnet</p></li><li><p>Replica count</p></li><li><p>Labels</p></li><li><p>Environment-specific values</p></li></ul><p>This allows the same module to be reused across development, staging, QA, and production.</p><hr><h2>33. How would you design Terraform modules for development, QA, staging, and production?</h2><p><strong>Answer:</strong></p><p>I would separate reusable modules from environment configurations.</p><p>For example:</p><pre><code class="language-text">terraform/
├── modules/
│   ├── network/
│   ├── compute/
│   ├── gke/
│   ├── iam/
│   └── database/
│
└── environments/
    ├── dev/
    ├── qa/
    ├── staging/
    └── prod/</code></pre><p>Each environment calls the same modules but provides different variables.</p><p>For example:</p><pre><code class="language-text">dev  → small instances, fewer replicas
qa   → testing configuration
stage → production-like configuration
prod → highly available configuration</code></pre><p>This avoids duplicating infrastructure code.</p><hr><h2>34. How would you design a Terraform repository for 10 customers with three environments each?</h2><p><strong>Answer:</strong></p><p>For 10 customers and three environments each, I would separate reusable modules from customer/environment configurations.</p><p>A possible structure is:</p><pre><code class="language-text">terraform/
├── modules/
│   ├── network/
│   ├── compute/
│   ├── load_balancer/
│   ├── database/
│   ├── gke/
│   ├── lambda/
│   └── iam/
│
└── customers/
    ├── customer-a/
    │   ├── preprod/
    │   ├── staging/
    │   └── prod/
    │
    ├── customer-b/
    │   ├── preprod/
    │   ├── staging/
    │   └── prod/
    │
    └── ...</code></pre><p>Each environment calls the same reusable modules with different variables.</p><p>The state should also be isolated per customer and environment to prevent accidental changes across customers.</p><hr><h2>35. What is the purpose of the Terraform <code inline="">destroy</code> command?</h2><p><strong>Answer:</strong></p><p><code inline="">terraform destroy</code> removes resources managed by the current Terraform configuration and state.</p><p>For example:</p><pre><code class="language-bash">terraform destroy</code></pre><p>Terraform calculates which managed resources need to be deleted and asks for confirmation before destruction.</p><p>It should be used carefully, especially in production.</p><hr><h2>36. How can you destroy a specific Terraform resource without running <code inline="">terraform destroy</code>?</h2><p><strong>Answer:</strong></p><p>You can target a specific resource using:</p><pre><code class="language-bash">terraform destroy -target=aws_instance.example</code></pre><p>However, targeted operations should be used cautiously because they can result in a state/configuration that does not represent the complete dependency graph.</p><p>A safer approach is generally to modify the Terraform configuration appropriately and let Terraform determine the required changes.</p><hr><h2>37. How can Terraform use an already existing VPC that was created manually?</h2><p><strong>Answer:</strong></p><p>If the VPC already exists outside Terraform, I would use a <strong>Terraform data source</strong> to retrieve its details rather than attempting to create it again.</p><p>For example:</p><pre><code class="language-hcl">data "aws_vpc" "existing" {
  filter {
    name   = "tag:Name"
    values = ["demo-vpc"]
  }
}</code></pre><p>Then I can reference:</p><pre><code class="language-hcl">data.aws_vpc.existing.id</code></pre><p>from other resources.</p><p>For a subnet, I could similarly use an AWS subnet data source.</p><p>This allows Terraform to consume existing infrastructure without managing its creation.</p><hr><h2>38. What is a Terraform data block/data source?</h2><p><strong>Answer:</strong></p><p>A Terraform data source allows Terraform to <strong>read information about existing infrastructure</strong> without creating that infrastructure.</p><p>For example, if a VPC already exists, I can use a data source to retrieve its VPC ID and then use that ID when creating an EC2 instance.</p><p>This is particularly useful when infrastructure is partially managed by Terraform and partially managed externally.</p><hr><h1>Monitoring</h1><h2>39. What monitoring tools have you used?</h2><p><strong>Answer:</strong></p><p>Currently, I primarily work with GCP's native logging and monitoring capabilities.</p><p>For Kubernetes/GKE, I monitor:</p><ul><li><p>CPU</p></li><li><p>Memory</p></li><li><p>Pod health</p></li><li><p>Node health</p></li><li><p>Application logs</p></li><li><p>Error rates</p></li><li><p>Request latency</p></li><li><p>Restart counts</p></li><li><p>Resource utilization</p></li></ul><p>I also understand the use of Prometheus and Grafana for Kubernetes metrics and dashboards.</p><hr><h2>40. How would you monitor CPU, memory, and database health for a GKE application?</h2><p><strong>Answer:</strong></p><p>I would use <strong>Google Cloud Monitoring</strong> and Kubernetes metrics.</p><p>For GKE I would monitor:</p><ul><li><p>Node CPU</p></li><li><p>Node memory</p></li><li><p>Pod CPU</p></li><li><p>Pod memory</p></li><li><p>Pod restart count</p></li><li><p>Container OOM events</p></li><li><p>Request latency</p></li><li><p>Error rates</p></li></ul><p>For databases, I would monitor:</p><ul><li><p>CPU utilization</p></li><li><p>Memory</p></li><li><p>Storage utilization</p></li><li><p>Connection count</p></li><li><p>Query latency</p></li><li><p>IOPS</p></li><li><p>Replication health</p></li><li><p>Database errors</p></li></ul><p>I would also create alerts for critical thresholds and visualize the metrics through dashboards.</p><hr><h1>Ansible / Automation</h1><h2>41. What Ansible playbooks have you developed?</h2><p><strong>Answer:</strong></p><p>One example is server patching automation.</p><p>Previously, patching thousands of servers involved manually logging into individual servers and running commands.</p><p>I automated this using Ansible:</p><ol><li><p>Created an inventory containing the target servers.</p></li><li><p>Created an Ansible playbook.</p></li><li><p>Used the appropriate package-management module.</p></li><li><p>Applied updates to multiple servers.</p></li><li><p>Added validation steps.</p></li><li><p>Executed the playbook centrally.</p></li></ol><p>This significantly reduced manual effort and improved consistency.</p><hr><h2>42. What Bash scripts have you developed?</h2><p><strong>Answer:</strong></p><p>Before moving to Ansible, I used Bash scripts to automate repetitive server-management tasks such as package updates and executing common administrative operations across multiple servers.</p><p>However, as the environment grew, Ansible became a better solution because it provides:</p><ul><li><p>Centralized inventory</p></li><li><p>Idempotency</p></li><li><p>Better error handling</p></li><li><p>Structured modules</p></li><li><p>Easier scalability</p></li><li><p>Better reporting</p></li></ul><hr><h1>Git / GitHub</h1><h2>43. How would you contribute to an existing GitHub repository?</h2><p><strong>Answer:</strong></p><p>I would follow the standard Git workflow:</p><ol><li><p>Clone the repository.</p></li><li><p>Create a feature branch.</p></li><li><p>Make the required changes.</p></li><li><p>Test the changes locally.</p></li><li><p>Commit the changes.</p></li><li><p>Push the branch.</p></li><li><p>Create a Pull Request.</p></li><li><p>Address review comments.</p></li><li><p>Get approval.</p></li><li><p>Merge according to the organization's branching strategy.</p></li></ol><hr><h2>44. What Git commands would you use?</h2><p><strong>Answer:</strong></p><p>Typical commands include:</p><pre><code class="language-bash">git clone &lt;repository&gt;
git checkout -b feature/my-change
git status
git add .
git commit -m "Add required change"
git push origin feature/my-change</code></pre><p>I would then create a Pull Request through GitHub.</p><hr><h1>Kubernetes Troubleshooting</h1><h2>45. How would you troubleshoot a GKE application whose pods are failing to start?</h2><p><strong>Answer:</strong></p><p>I would troubleshoot systematically.</p><p>First:</p><pre><code class="language-bash">kubectl get pods</code></pre><p>Then:</p><pre><code class="language-bash">kubectl describe pod &lt;pod-name&gt;</code></pre><p>Then:</p><pre><code class="language-bash">kubectl logs &lt;pod-name&gt;</code></pre><p>I would check for:</p><ul><li><p>ImagePullBackOff</p></li><li><p>CrashLoopBackOff</p></li><li><p>OOMKilled</p></li><li><p>Scheduling failures</p></li><li><p>Missing ConfigMaps</p></li><li><p>Missing Secrets</p></li><li><p>Resource limits</p></li><li><p>Node capacity</p></li><li><p>RBAC issues</p></li><li><p>Network problems</p></li><li><p>Readiness/liveness probe failures</p></li></ul><p>I would also check:</p><pre><code class="language-bash">kubectl get events
kubectl get nodes</code></pre><hr><h2>46. How would you troubleshoot an OOMKilled pod?</h2><p><strong>Answer:</strong></p><p>First, I would confirm the OOM condition:</p><pre><code class="language-bash">kubectl describe pod &lt;pod-name&gt;</code></pre><p>Then I would check the configured:</p><pre><code class="language-yaml">resources:
  requests:
    memory: ...
  limits:
    memory: ...</code></pre><p>I would compare the application's actual memory consumption against its configured limit.</p><p>I would also investigate:</p><ul><li><p>Memory leaks</p></li><li><p>Traffic spikes</p></li><li><p>Large requests</p></li><li><p>Incorrect JVM/Python/Node memory configuration</p></li><li><p>Container limits</p></li></ul><p>If the application genuinely requires more memory, I would increase the limit appropriately. But I would not blindly increase memory without identifying the underlying cause.</p><hr><h2>47. What commands would you use to troubleshoot Kubernetes issues?</h2><p><strong>Answer:</strong></p><p>Some of the most useful commands are:</p><pre><code class="language-bash">kubectl get pods
kubectl describe pod &lt;pod&gt;
kubectl logs &lt;pod&gt;
kubectl get events
kubectl get nodes
kubectl describe node &lt;node&gt;
kubectl get deployments
kubectl describe deployment &lt;deployment&gt;
kubectl get services
kubectl get endpoints</code></pre><p>For resource utilization:</p><pre><code class="language-bash">kubectl top pods
kubectl top nodes</code></pre><hr><h2>48. What are pod affinity, pod anti-affinity, and node affinity?</h2><p><strong>Answer:</strong></p><h3>Node Affinity</h3><p>Controls which nodes a pod can or should run on based on node labels.</p><h3>Pod Affinity</h3><p>Attempts to place pods close to other specified pods.</p><h3>Pod Anti-Affinity</h3><p>Attempts to keep pods away from other specified pods.</p><p>For example, pod anti-affinity can be used to distribute replicas across different nodes or availability zones to improve availability.</p><hr><h1>Linux / SSH Troubleshooting</h1><h2>49. How would you troubleshoot a slow server?</h2><p><strong>Answer:</strong></p><p>I would troubleshoot it layer by layer.</p><p>First, check CPU:</p><pre><code class="language-bash">top</code></pre><p>or:</p><pre><code class="language-bash">htop</code></pre><p>Then memory:</p><pre><code class="language-bash">free -m</code></pre><p>Disk:</p><pre><code class="language-bash">df -h</code></pre><p>Disk I/O:</p><pre><code class="language-bash">iostat</code></pre><p>Processes:</p><pre><code class="language-bash">ps aux</code></pre><p>Network:</p><pre><code class="language-bash">ss -tulnp</code></pre><p>I would also check system/application logs and determine whether the problem is related to CPU, memory, disk I/O, network, application performance, or an external dependency.</p><hr><h2>50. How would you troubleshoot an SSH connection that is not working?</h2><p><strong>Answer:</strong></p><p>I would follow this sequence:</p><h3>1. Verify network connectivity</h3><pre><code class="language-bash">ping &lt;server-ip&gt;</code></pre><p>or:</p><pre><code class="language-bash">nc -vz &lt;server-ip&gt; 22</code></pre><h3>2. Verify SSH port</h3><p>The default SSH port is:</p><pre><code class="language-text">22</code></pre><h3>3. Check firewall/security rules</h3><p>Verify that TCP port 22 is allowed from the source IP/network.</p><h3>4. Verify credentials</h3><p>Check:</p><ul><li><p>Correct username</p></li><li><p>Correct private key</p></li><li><p>Correct key permissions</p></li><li><p>Correct public key on the server</p></li></ul><p>For example:</p><pre><code class="language-bash">chmod 400 key.pem</code></pre><h3>5. Check SSH service</h3><p>On the server:</p><pre><code class="language-bash">systemctl status sshd</code></pre><h3>6. Check SSH logs</h3><p>Review authentication and system logs for the exact failure reason.</p><hr><h1>Kubernetes Architecture</h1><h2>51. Explain the complete flow of a request from a browser to an application running on Kubernetes.</h2><p><strong>Answer:</strong></p><p>A typical flow is:</p><pre><code class="language-text">User Browser
     |
     v
DNS
     |
     v
Load Balancer
     |
     v
Ingress
     |
     v
Kubernetes Service
     |
     v
Application Pod
     |
     v
Container</code></pre><p>The detailed flow is:</p><ol><li><p>The user accesses the application's domain.</p></li><li><p>DNS resolves the domain to the load balancer.</p></li><li><p>The load balancer receives the request.</p></li><li><p>The request is forwarded to the Kubernetes ingress/load-balancing layer.</p></li><li><p>Ingress uses routing rules to determine the appropriate Kubernetes Service.</p></li><li><p>The Service selects healthy pod endpoints.</p></li><li><p>Traffic is forwarded to the selected pod.</p></li><li><p>The application container processes the request.</p></li><li><p>If the application needs backend data, it communicates with the required database/service.</p></li><li><p>The response follows the reverse path back to the client.</p></li></ol><p>Behind the scenes, Kubernetes components such as the API server, scheduler, controllers, kubelet, and etcd maintain the desired cluster state. They are <strong>not all directly involved in every user request</strong>.</p><hr><h1>2. Copyable Box — ONLY Interview Questions</h1><pre><code class="language-text">1. Can you introduce yourself?

2. Which cloud platform have you primarily worked with?

3. What GCP services have you worked with?

4. Have you worked with Compute Engine?

5. How would you upgrade a GKE cluster from an older version to the latest supported version?

6. How do you ensure zero or near-zero downtime during a GKE cluster upgrade?

7. What happens if one pod is terminated during a cluster upgrade while it is serving traffic?

8. What is the difference between Compute Engine, GKE, and Cloud Run?

9. How would you secure an application running on Kubernetes/GKE?

10. What is Workload Identity and why is it useful?

11. What is the role of a Kubernetes ServiceAccount?

12. How does RBAC help secure a Kubernetes application?

13. How would you design a highly secure web application on GCP?

14. Would you use Kubernetes Secrets, GCP Secret Manager, or HashiCorp Vault?

15. Why would you use HashiCorp Vault instead of GCP Secret Manager?

16. What AWS services have you worked with?

17. What is the use case of AWS Lambda?

18. You repeatedly create and terminate EC2 instances. How can you avoid reinstalling Git, Python, and other tools every time?

19. How would you connect an application running on GKE to a third-party service such as a customer's BigQuery or external API?

20. Does Cloud NAT provide authentication and authorization to a third-party service?

21. What are the best practices you follow while writing a Dockerfile?

22. What is the difference between ADD and COPY in Docker?

23. What is the difference between CMD and ENTRYPOINT?

24. What happens when both CMD and ENTRYPOINT are specified?

25. What IAM policies or security policies have you worked with?

26. How would you give developers access to create infrastructure without allowing them to modify each other's resources?

27. Which CI/CD tools have you worked with?

28. What security concerns do you consider while developing Jenkins pipelines?

29. How would you provide different Jenkins permissions to QA, developers, SRE, operations, and DevOps teams?

30. How would you prevent developers from seeing production pipelines?

31. Have you worked with infrastructure provisioning?

32. How do you make Terraform modules reusable?

33. How would you design Terraform modules for development, QA, staging, and production?

34. How would you design a Terraform repository for 10 customers with three environments each?

35. What is the purpose of the Terraform destroy command?

36. How can you destroy a specific Terraform resource without running terraform destroy?

37. How can Terraform use an already existing VPC that was created manually?

38. What is a Terraform data block/data source?

39. What monitoring tools have you used?

40. How would you monitor CPU, memory, and database health for a GKE application?

41. What Ansible playbooks have you developed?

42. What Bash scripts have you developed?

43. How would you contribute to an existing GitHub repository?

44. What Git commands would you use?

45. How would you troubleshoot a GKE application whose pods are failing to start?

46. How would you troubleshoot an OOMKilled pod?

47. What commands would you use to troubleshoot Kubernetes issues?

48. What are pod affinity, pod anti-affinity, and node affinity?

49. How would you troubleshoot a slow server?

50. How would you troubleshoot an SSH connection that is not working?

51. Explain the complete flow of a request from a browser to an application running on Kubernetes.</code></pre></body></html><!--EndFragment-->
</body>
</html>