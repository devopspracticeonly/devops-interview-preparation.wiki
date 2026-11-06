SENIOR DEVOPS & SRE
DETAILED STEP-BY-STEP INTERVIEW
GUIDE
Practical answers • Troubleshooting sequence • AWS • EKS/Kubernetes • Terraform • CI/CD • Linux •
Production support
<b>How to use this guide</b>
Read the steps to understand the reasoning, then practise the short “Speak in the interview” response aloud. Commands and
YAML are examples; replace placeholders such as &lt;namespace&gt;, &lt;pod&gt; and &lt;service&gt; with values from your
environment.
<b>Important:</b> The source PDF contains example project claims and incident stories. Treat them as answer structures, not
personal facts. Use only tools, experience and results you have actually worked with. Do not claim a metric or incident as your own
unless it is true.
Contents
1. CLOUD ARCHITECTURE, NETWORKING & COST OPTIMIZATION
2. KUBERNETES ARCHITECTURE, SCHEDULING & OPERATIONS
3. DOCKER & CONTAINERIZATION
4. TERRAFORM & INFRASTRUCTURE AS CODE
5. CI/CD, GITHUB ACTIONS & JENKINS
6. LINUX SYSTEMS & PERFORMANCE TROUBLESHOOTING
7. PRODUCTION SUPPORT, INCIDENT MANAGEMENT & RELIABILITY
8. BEHAVIORAL, PROJECT EXPERIENCE & LEADERSHIP
Page 1
Senior DevOps & SRE — Detailed Step-by-Step Interview Guide
1. CLOUD ARCHITECTURE, NETWORKING & COST OPTIMIZATION
1. Design a secure cloud network for a production application
<b>Step 1.</b> Clarify requirements first: public entry points, application tiers, database tiers, compliance, expected traffic,
availability and recovery objectives.
<b>Step 2.</b> Create a custom VPC with a non-overlapping CIDR and subnets across multiple Availability Zones. Put
internet-facing ALBs in public subnets; place EKS nodes/EC2 and databases in private subnets.
<b>Step 3.</b> Attach an Internet Gateway. Public route tables send internet-bound traffic to the IGW. Private subnets use NAT
Gateways for required outbound access; deploy NAT per AZ when AZ-level independence is required.
<b>Step 4.</b> Apply least-privilege Security Groups: internet to ALB on HTTPS; ALB security group to application port; application
security group to database port. NACLs provide an additional stateless subnet boundary.
<b>Step 5.</b> Use VPC endpoints for supported AWS services such as S3, ECR and Secrets Manager where appropriate. Review
endpoint policies as well as IAM and bucket/resource policies.
<b>Step 6.</b> Add AWS WAF, CloudTrail, VPC Flow Logs, GuardDuty and centralized logging. Define log retention and alert
ownership.
<b>Step 7.</b> Validate every route and trust boundary: test allowed and denied flows, DNS, TLS, failover, endpoint access and
database isolation.
Speak: I will separate public, application and database tiers, spread resources across AZs, apply least-privilege security groups and private endpoints, and enable logging and threat detection. Then I will test both permitted and blocked traffic paths.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
2. Achieve 99% availability
<b>Step 1.</b> Confirm the availability measurement window and downtime budget. 99% availability permits about 3.65 days of
downtime per year, so clarify whether the target is monthly or annual.
<b>Step 2.</b> Deploy multiple application replicas across AZs behind an ALB. Configure health checks so unhealthy targets stop
receiving traffic.
<b>Step 3.</b> Use Kubernetes Deployments, readiness/liveness/startup probes, HPA and node auto-scaling. Use topology spread
or anti-affinity to avoid placing every replica on one node/AZ.
<b>Step 4.</b> Protect data with a suitable Multi-AZ database design, automated backups and point-in-time recovery. Test restore
procedures; standby replication is not a substitute for backup.
<b>Step 5.</b> Monitor availability, p95/p99 latency, errors, saturation, pod restarts, target health and database metrics. Alert on
customer-impacting symptoms.
<b>Step 6.</b> Run controlled failure tests for pod, node and AZ loss. Validate failover, data recovery and runbooks.
<b>Step 7.</b> Review incidents and error-budget consumption, then prioritize recurring failure causes.
Speak: I will remove single points of failure, distribute compute across AZs, protect the data tier, configure automated recovery and continuously test failover. I will measure availability from the user's point of view.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
7. Cloud cost optimization
<b>Step 1.</b> Start with visibility: enforce tags such as Environment, Application, Team and CostCenter; review Cost Explorer,
Cost and Usage Reports and service-level allocation.
<b>Step 2.</b> Identify idle and oversized resources: EC2, EBS, snapshots, load balancers, NAT data processing, unattached IPs
and unused clusters.
<b>Step 3.</b> Right-size using historical CPU and memory trends. For EKS, compare pod requests/limits with actual usage; use
Kubecost or equivalent for namespace attribution.
<b>Step 4.</b> Use Savings Plans/Reserved Instances for predictable baseline usage. Use Spot only for interruption-tolerant
workloads with retry and graceful disruption handling.
<b>Step 5.</b> Apply S3 lifecycle policies, suitable storage classes, log retention and artifact cleanup. Schedule non-production
shutdowns where safe.
Page 2
Senior DevOps & SRE — Detailed Step-by-Step Interview Guide
<b>Step 6.</b> Evaluate Graviton or newer instance families only after compatibility and performance testing.
<b>Step 7.</b> Compare normalized cost per request/workload before and after changes; retain evidence for claimed savings.
Speak: I first identify where the money is going, then right-size compute, remove idle resources, optimize storage and use suitable pricing models. I validate savings against actual utilization and workload performance.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
8. Troubleshoot unhealthy ALB target group
<b>Step 1.</b> Check target-health reason codes in the console or CLI to distinguish failed health checks, timeout, response
mismatch or registration issue.
<b>Step 2.</b> Confirm target registration, target type, IP/instance, port and protocol.
<b>Step 3.</b> Check security groups and network paths. Target ingress must allow the health-check port from the ALB security
group; verify NACLs and routes.
<b>Step 4.</b> On the host/pod, confirm the application listens on the expected interface and port. Binding only to 127.0.0.1 usually
prevents external target access.
<b>Step 5.</b> Check health-check path, success-code matcher, interval, timeout and thresholds. The endpoint should return the
expected code quickly.
<b>Step 6.</b> After correction, confirm target health becomes healthy and test a real request through the ALB.
Speak: I check the target reason code first, then registration, security groups, listening port and health endpoint. After fixing the root cause, I verify target health and test the application through the load balancer.
<b>Speak in the interview:</b> aws elbv2 describe-target-health --target-group-arn <target-group-arn> ss -lntp curl -i
http://127.0.0.1:<port>/healthz
22. Highly available and scalable e-commerce architecture
<b>Step 1.</b> Use Route 53 for DNS and CloudFront for edge caching where appropriate. Protect public entry points with WAF.
<b>Step 2.</b> Run stateless microservices on EKS across multiple AZs behind ALB ingress. Configure HPA, node autoscaling,
resource requests/limits and health probes.
<b>Step 3.</b> Decouple long-running tasks such as order processing and notifications with SQS/EventBridge so traffic spikes do
not overwhelm downstream systems.
<b>Step 4.</b> Use Redis/ElastiCache for suitable hot reads and session data. Define cache expiry and invalidation behaviour.
<b>Step 5.</b> Choose data stores by access pattern: Multi-AZ relational database for transactions, read replicas for read scaling,
and DynamoDB for suitable key-value/document access.
<b>Step 6.</b> Use idempotency keys, bounded retries with backoff, dead-letter queues and clear transaction boundaries for
payment/order flows.
<b>Step 7.</b> Load-test flash-sale traffic. Monitor queue depth, database connections, p95/p99 latency and autoscaling behaviour.
Speak: I would use edge caching and WAF, run stateless services across AZs, scale pods and nodes, decouple burst traffic with queues, and scale the database/cache layer based on access patterns.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
30/57. Website works but S3 images do not load
<b>Step 1.</b> Open browser Developer Tools fi Network and inspect the exact image URL, status code, response headers and
console error.
<b>Step 2.</b> For 404, verify bucket, object key, prefix, capitalization and URL encoding. S3 object keys are case-sensitive.
<b>Step 3.</b> For 403, check Block Public Access, bucket policy, IAM permissions and intended access model. Do not make a
private bucket public as a shortcut.
<b>Step 4.</b> If CloudFront is used, verify origin, cache behaviour and Origin Access Control. Ensure the bucket policy grants the
distribution access to the correct objects.
<b>Step 5.</b> If browser JavaScript accesses S3 cross-origin, validate CORS allowed origins/methods/headers. CORS does not
grant authorization.
Page 3
Senior DevOps & SRE — Detailed Step-by-Step Interview Guide
<b>Step 6.</b> For a private workload, verify S3 Gateway VPC Endpoint route-table association, endpoint policy, DNS and
workload IAM role. Add kms:Decrypt if SSE-KMS requires it.
<b>Step 7.</b> Test through the intended path (CloudFront or private application) and verify a successful response.
Speak: I inspect the browser error first, verify the object key, then check bucket policy, IAM and CloudFront OAC. If the workload is private, I also verify the S3 VPC endpoint and route table. Finally, I test the same URL again.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
43. Secure AWS Secrets Manager credentials
<b>Step 1.</b> Store credentials in Secrets Manager, not source code, images, committed tfvars or plain configuration files.
<b>Step 2.</b> Encrypt with KMS. Use a customer-managed key when custom key policy, audit or separation of duties is required.
<b>Step 3.</b> Grant only the required workload role secretsmanager:GetSecretValue on the exact secret ARN. For EKS, use EKS
Pod Identity or IRSA.
<b>Step 4.</b> Use VPC endpoints where private connectivity is required and scope endpoint policies.
<b>Step 5.</b> Enable rotation for supported credentials and ensure the application refreshes connections safely.
<b>Step 6.</b> Audit access with CloudTrail, alert on unusual reads and never log secret values.
<b>Step 7.</b> Test secret retrieval and rotation in a non-production environment.
Speak: I keep secrets outside the code, encrypt them with KMS, grant access only to the required workload identity, enable rotation and audit every access.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
60. Secure data in S3
<b>Step 1.</b> Enable Block Public Access at account and bucket level unless a reviewed exception exists.
<b>Step 2.</b> Enable default encryption, using SSE-KMS when customer-managed key control is needed. Restrict KMS key use.
<b>Step 3.</b> Require TLS using aws:SecureTransport in the bucket policy, while ensuring required AWS service access is not
unintentionally blocked.
<b>Step 4.</b> Enable versioning and consider Object Lock for immutable retention requirements. Define lifecycle and retention
rules.
<b>Step 5.</b> Use least-privilege IAM and bucket policies. Separate data access from administrative permissions.
<b>Step 6.</b> Enable CloudTrail data events for sensitive buckets, logging and Macie where appropriate; alert on suspicious
access.
<b>Step 7.</b> Periodically test encryption, public-access prevention, recovery and retention.
Speak: I block public access, enforce encryption in transit and at rest, restrict IAM and bucket policies, enable versioning and audit access. I also test recovery and retention controls.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
69. Configure AWS Transit Gateway
<b>Step 1.</b> Plan CIDRs and confirm VPC ranges do not overlap. Decide which environments/accounts need connectivity.
<b>Step 2.</b> Create the Transit Gateway in the network/shared-services account and choose association and propagation
behaviour deliberately.
<b>Step 3.</b> Share it with member accounts using AWS RAM where appropriate.
<b>Step 4.</b> Create VPC attachments using subnets in the required AZs and wait for attachments to become available.
<b>Step 5.</b> Create separate TGW route tables for production, non-production and shared services. Associate and propagate
only intended attachments.
<b>Step 6.</b> Update VPC route tables with destination CIDRs targeting the TGW and ensure return routes exist.
<b>Step 7.</b> Validate security groups, NACLs, DNS and inspection paths. Test both directions and review flow logs.
Speak: I plan the CIDRs, create and share the TGW, attach VPCs, configure segmented TGW route tables and update VPC routes. Then I validate return paths and security controls.
Page 4
Senior DevOps & SRE — Detailed Step-by-Step Interview Guide
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
70/71. Route 53 records and cross-account application/database connectivity
<b>Step 1.</b> A records map names to IPv4; AAAA to IPv6; CNAME maps one hostname to another; Route 53 Alias can point to
supported AWS resources and work at the zone apex.
<b>Step 2.</b> MX is for mail routing; TXT supports SPF/DKIM/DMARC and verification; NS/SOA describe DNS delegation/zone
metadata; PTR supports reverse DNS; SRV describes service host and port.
<b>Step 3.</b> For cross-account connectivity, first confirm non-overlapping VPC CIDRs and whether direct network connectivity or
isolated service exposure is required.
<b>Step 4.</b> VPC peering suits a small direct connection: create and accept the peering request, add routes on both sides and
allow the database port in security groups.
<b>Step 5.</b> Transit Gateway suits many VPCs/accounts and central route segmentation. PrivateLink suits exposing a service
through an endpoint service, typically behind an internal NLB.
<b>Step 6.</b> Configure DNS, security groups, NACLs and database authentication separately. Network reachability does not
grant database login permission.
<b>Step 7.</b> Test TCP connectivity and an authenticated database connection from the application environment.
Speak: For a small setup I can use cross-account VPC peering; for many VPCs I prefer Transit Gateway; for isolated service exposure I consider PrivateLink. I configure routes and security on both sides and test authenticated connectivity.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
2. KUBERNETES ARCHITECTURE, SCHEDULING & OPERATIONS
3. Kubernetes high availability
<b>Step 1.</b> Run multiple replicas with Deployments; avoid relying on one pod or one worker node.
<b>Step 2.</b> Spread pods across nodes and AZs with topologySpreadConstraints or pod anti-affinity. Confirm topology labels
match the cluster.
<b>Step 3.</b> Use readiness probes to control traffic, liveness probes to restart stuck containers and startup probes for slow
initialization.
<b>Step 4.</b> Set PodDisruptionBudgets to limit voluntary evictions during drains. A PDB does not prevent every involuntary
failure.
<b>Step 5.</b> Configure HPA and Cluster Autoscaler/Karpenter. Resource requests must be realistic for scheduling and scaling.
<b>Step 6.</b> Monitor replica availability, pending pods, restarts, node pressure and service-level indicators.
Speak: I use multiple replicas, spread them across nodes and AZs, configure probes and PDBs, and enable pod and node autoscaling. I also monitor whether the service remains available during failures.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
10. Troubleshoot OOMKilled pod
<b>Step 1.</b> Confirm the state and identify the affected container.
<b>Step 2.</b> kubectl get pod <pod> -n <ns> kubectl describe pod <pod> -n <ns> kubectl logs <pod> -n <ns> --previous
<b>Step 3.</b> Look for Last State: Terminated, Reason: OOMKilled and exit code 137. Review events to determine whether
container limit or node memory pressure is involved.
<b>Step 4.</b> Check historical memory metrics in Prometheus/Grafana or CloudWatch. A gradual increase may indicate a leak; a
sudden spike may indicate traffic or cache growth.
<b>Step 5.</b> Review application logs and runtime metrics. For JVM, compare heap settings with the container limit; use heap
dump/profiling tools where appropriate.
<b>Step 6.</b> If usage is legitimate, adjust requests/limits with node capacity in mind. If there is a leak or unbounded cache, fix the
application instead of only increasing memory.
Page 5
Senior DevOps & SRE — Detailed Step-by-Step Interview Guide
<b>Step 7.</b> Deploy safely and verify memory remains stable under representative traffic.
Speak: I confirm OOMKilled in pod status, check previous logs and events, then review memory metrics to identify a leak or traffic spike. I fix the application or right-size resources and verify stability.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
11. Cross-namespace communication
<b>Step 1.</b> Call a Kubernetes Service rather than depending on an ephemeral pod IP. DNS format is
service.namespace.svc.cluster.local.
<b>Step 2.</b> Example: orders-api.payments.svc.cluster.local:8080.
<b>Step 3.</b> Verify the Service selector matches pod labels and endpoints are populated.
<b>Step 4.</b> Check NetworkPolicies in source and destination namespaces. Default-deny ingress/egress requires explicit allow
rules.
<b>Step 5.</b> Test DNS and connectivity from a diagnostic pod using nslookup/curl. Check ports, protocol and application
authentication.
<b>Step 6.</b> Verify only intended namespaces can communicate.
Speak: I use the service FQDN, verify Service selectors and endpoints, then check DNS and NetworkPolicies. I test from the calling namespace and confirm both allowed and denied paths.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
12. Deployment wants five replicas but only three run
<b>Step 1.</b> Compare desired and actual state with kubectl get deployment,replicaset,pods.
<b>Step 2.</b> The Deployment controller updates the ReplicaSet, which creates the missing pod objects.
<b>Step 3.</b> Describe Pending or failing pods and inspect events for scheduling, image pull, quota, volume, admission or probe
failures.
<b>Step 4.</b> kubectl describe pod <pod> -n <ns> kubectl get events -n <ns> --sort-by=.lastTimestamp
<b>Step 5.</b> For FailedScheduling, check CPU/memory requests, node capacity, taints/tolerations, affinity, topology spread and
ResourceQuota.
<b>Step 6.</b> If node capacity is insufficient, verify Cluster Autoscaler/Karpenter, cloud quota and instance availability.
<b>Step 7.</b> Fix the actual blocker and confirm all five pods become Ready.
Speak: I check desired versus actual replicas, describe the missing pods and inspect events. Most often the reason is capacity, scheduling constraints, quota or image/configuration failure. I resolve that and verify five Ready replicas.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
16. Troubleshoot failing application on EKS
<b>Step 1.</b> Define scope: one pod, service, namespace, AZ or entire cluster. Check recent deployment/configuration changes.
<b>Step 2.</b> kubectl get pods -n <ns> -o wide kubectl get deploy,svc,ingress -n <ns>
<b>Step 3.</b> Describe pods and inspect events for scheduling, image pull, mount, probe or permission errors.
<b>Step 4.</b> kubectl describe pod <pod> -n <ns> kubectl logs <pod> -n <ns> --all-containers kubectl logs <pod> -n <ns>--previous
<b>Step 5.</b> Check ConfigMaps, Secrets, service account/IAM permissions, DNS, NetworkPolicies, endpoints and database
connectivity.
<b>Step 6.</b> If many workloads fail, inspect node health, disk/memory pressure, CNI and CoreDNS.
<b>Step 7.</b> Mitigate with safe rollback, dependency recovery or scaling, then verify rollout, health endpoint and user-facing
request.
Speak: I start with pod and deployment status, inspect events and previous logs, then validate configuration, secrets, networking and dependencies. I mitigate, verify the user path and complete RCA.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
Page 6
Senior DevOps & SRE — Detailed Step-by-Step Interview Guide
19. Readiness probe failure scenarios
<b>Step 1.</b> Application startup or cache loading takes longer than the configured initial delay.
<b>Step 2.</b> A required dependency is unavailable and the readiness check intentionally marks the pod unable to serve.
<b>Step 3.</b> CPU throttling, exhausted worker threads, long garbage collection or connection-pool exhaustion causes probe
timeout.
<b>Step 4.</b> Wrong port, path, scheme or expected HTTP code makes the probe fail.
<b>Step 5.</b> Deadlock or memory exhaustion prevents the health endpoint from responding.
<b>Step 6.</b> Use describe/events/logs and test the endpoint inside the pod. Tune probe thresholds based on measured
behaviour; do not hide a genuine application failure.
Speak: Readiness can fail because of slow startup, dependency failure, resource pressure, deadlock or wrong probe configuration. I inspect events and test the endpoint before tuning probe settings.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
21. Troubleshoot high application latency
<b>Step 1.</b> Confirm scope and timeframe. Compare p50/p95/p99 latency, error rate and affected endpoints/regions.
<b>Step 2.</b> Check ALB/Ingress TargetResponseTime, 5xx rate and target health to isolate edge versus backend delay.
<b>Step 3.</b> Inspect pod CPU throttling, memory, restarts, request queues, thread pools and HPA behaviour.
<b>Step 4.</b> Use distributed tracing/APM to identify the slow span: database query, service-to-service call, external API or
application processing.
<b>Step 5.</b> Check DB connection pool, slow queries, locks, CPU, IOPS and network/DNS latency.
<b>Step 6.</b> Apply mitigation and compare p95/p99 latency with baseline.
Speak: I isolate the delay from load balancer to pod, inspect resource throttling, use traces to find the slow dependency, then fix the bottleneck and validate latency.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
25. Browser-to-pod request flow
<b>Step 1.</b> Browser resolves DNS through Route 53. The record points to CloudFront or an ALB depending on architecture.
<b>Step 2.</b> CloudFront may serve cached content; WAF evaluates requests. ALB receives dynamic traffic and can terminate
TLS using an ACM certificate.
<b>Step 3.</b> ALB listener rules select a target group. With AWS Load Balancer Controller, Ingress resources can program ALB
rules and target groups.
<b>Step 4.</b> Traffic may go to node ports or directly to pod IPs depending on target mode. Kubernetes Service provides a stable
virtual endpoint.
<b>Step 5.</b> kube-proxy rules or an eBPF data plane routes traffic to a healthy pod endpoint.
<b>Step 6.</b> The pod processes the request and returns the response. Security groups, NetworkPolicies and application
authentication can affect each hop.
<b>Step 7.</b> Troubleshoot hop by hop: DNS fi ALB fi target health fi Ingress fi Service/endpoints fi pod logs and local health
endpoint.
Speak: DNS resolves the domain, traffic reaches CloudFront/WAF and ALB, then Ingress and Service route it to a healthy pod. I troubleshoot each hop in order, including target health, endpoints and pod logs.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
27/31/76. EKS upgrade with minimal downtime
<b>Step 1.</b> Read EKS release notes and check deprecated APIs with kubent/Pluto. Confirm add-on, Helm and controller
compatibility.
<b>Step 2.</b> Confirm backups, replica spread, PDBs, spare node capacity and a rollback/contingency plan.
<b>Step 3.</b> Test the upgrade in development/staging with application, ingress, DNS, storage and autoscaling tests.
Page 7
Senior DevOps & SRE — Detailed Step-by-Step Interview Guide
<b>Step 4.</b> Upgrade the EKS control plane following supported version-skew rules; do not skip unsupported minor versions.
<b>Step 5.</b> Upgrade compatible managed add-ons such as VPC CNI, CoreDNS and kube-proxy, plus controllers such as AWS
Load Balancer Controller.
<b>Step 6.</b> Create or update a new node group with the target-compatible AMI/version. Wait until nodes are Ready and
workloads can schedule.
<b>Step 7.</b> Cordon and drain old nodes one at a time, respecting PDBs and graceful termination. Monitor pods after every
drain.
<b>Step 8.</b> Run smoke tests and inspect system pods and application metrics. Remove old nodes only after stability is
confirmed.
Speak: I validate compatibility and PDBs, test in lower environments, upgrade the control plane and add-ons, then roll nodes gradually using a new node group. I drain one node at a time and verify application health.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
34. HTTP 503 after deployment
<b>Step 1.</b> Identify whether 503 comes from ALB, ingress, service mesh or application using headers and logs.
<b>Step 2.</b> kubectl get pods -n <ns> -o wide kubectl get svc,endpoints -n <ns>
<b>Step 3.</b> Check pod readiness and events. Running but NotReady pods may leave the Service with no usable endpoints.
<b>Step 4.</b> Compare Service selector labels with Deployment pod-template labels. Confirm port and targetPort.
<b>Step 5.</b> Check Ingress rules, target registration, target type, health-check path and security-group connectivity.
<b>Step 6.</b> Review application logs and recent config/secret changes. Roll back if the release is clearly responsible and impact
is ongoing.
<b>Step 7.</b> Verify healthy endpoints, target group status and a real request through the public URL.
Speak: I identify where 503 is generated, check pod readiness and Service endpoints, validate selectors and ports, then inspect Ingress and target health. I roll back if needed and verify the public URL.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
36. Schedule production pods only on C5.xlarge
<b>Step 1.</b> Label the intended nodes and verify the label. A stable organization-defined label is often preferable to depending
only on an automatically populated label.
<b>Step 2.</b> Use required node affinity so production pods only match the intended instance type/label.
<b>Step 3.</b> If nodes are dedicated, add a NoSchedule taint and matching toleration to the workload.
<b>Step 4.</b> Ensure the node group/Karpenter configuration can provision that instance type in required AZs and that
quotas/capacity exist.
<b>Step 5.</b> Verify placement with kubectl get pods -o wide. If Pending, inspect scheduling events.
Speak: I label or provision the required nodes, configure required node affinity and tolerations, and verify actual pod placement. I also ensure the autoscaler can create that instance type.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
44/46. GitOps and Kubernetes deployment strategies
<b>Step 1.</b> Store desired state in a protected Git repository using Helm or Kustomize overlays for environments.
<b>Step 2.</b> CI validates code, tests, builds and scans the image, then pushes an immutable image to ECR.
<b>Step 3.</b> CI updates the image reference in the GitOps repo through a reviewed PR. Avoid broad direct production cluster
write access from CI.
<b>Step 4.</b> Argo CD compares Git desired state with the live cluster and syncs approved changes.
<b>Step 5.</b> Rolling update gradually replaces pods; Recreate causes a service gap; Blue-Green switches traffic between two
environments; Canary shifts a small percentage and evaluates metrics; A/B testing routes user cohorts.
<b>Step 6.</b> Choose the method based on risk, capacity, traffic control, data compatibility and rollback requirements.
Page 8
Senior DevOps & SRE — Detailed Step-by-Step Interview Guide
<b>Step 7.</b> Monitor rollout, health and SLIs; revert Git for a controlled GitOps rollback.
Speak: We use Git as the source of truth. CI builds and scans the image, updates Helm values, and Argo CD syncs EKS. For critical services, canary or blue-green gives safer promotion and rollback.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
47. Four of 25 microservices fail: roll back all?
<b>Step 1.</b> Check dependencies, API contracts, event schemas and database migrations to see whether the four failures affect
healthy services.
<b>Step 2.</b> If services are independent, roll back or fix only the four failing services to reduce blast radius.
<b>Step 3.</b> Use GitOps revert or a targeted deployment rollback, following the release procedure.
<b>Step 4.</b> If a shared breaking schema/configuration change affects all services, a coordinated rollback or forward-fix may be
needed.
<b>Step 5.</b> Validate end-to-end business flows, not only pod readiness, and document the decision.
Speak: I first check dependency and schema impact. If the services are independent, I roll back only the four. I roll back the broader release only when a shared contract or platform change affects the other services.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
49/77. Multi-cluster security and namespace network isolation
<b>Step 1.</b> Centralize workforce access with IAM Identity Center/SSO and federated identity. Avoid static IAM user keys.
<b>Step 2.</b> Use EKS Access Entries and Kubernetes RBAC for least-privilege human access. Use Pod Identity/IRSA for
workload AWS permissions.
<b>Step 3.</b> Enforce standards with Kyverno or OPA Gatekeeper: non-root, resource limits, approved registries and secure
context.
<b>Step 4.</b> Confirm the CNI supports NetworkPolicy enforcement. Apply default-deny ingress/egress and explicit
namespaceSelector/podSelector allow rules.
<b>Step 5.</b> Allow required DNS and dependency traffic explicitly; otherwise legitimate workloads may fail.
<b>Step 6.</b> Centralize audit logs, metrics and security alerts. Test allowed and denied paths and review access regularly.
Speak: I centralize identity, use EKS access controls and workload roles, enforce policies as code, and apply default-deny network policies with explicit allow rules. I audit and test the controls.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
3. DOCKER & CONTAINERIZATION
23. Types of Dockerfiles
<b>Step 1.</b> Node.js/React: build assets in a builder stage, then copy only runtime output into a small NGINX or Node image.
<b>Step 2.</b> Java/Spring Boot: compile with Maven/Gradle in a JDK stage and run the JAR in a smaller JRE stage.
<b>Step 3.</b> Python/FastAPI: install pinned dependencies and run using Uvicorn/Gunicorn in a slim runtime image.
<b>Step 4.</b> Go: compile a static binary in a builder stage and copy only the binary and required certificates into a minimal
runtime.
<b>Step 5.</b> Across all types, pin base images, run non-root, exclude secrets, scan images and separate build/runtime
dependencies.
<b>Step 6.</b> Describe only languages and Dockerfiles you personally built or maintained.
Speak: I have used multi-stage Dockerfiles based on application requirements. I separate build and runtime dependencies, use a minimal base image, run as non-root and scan before pushing.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
35. Containerize an application
Page 9
Senior DevOps & SRE — Detailed Step-by-Step Interview Guide
<b>Step 1.</b> Identify runtime, dependencies, startup command, port, configuration, persistent data and health endpoint.
<b>Step 2.</b> Write a Dockerfile with a pinned base image, working directory, dependency installation, source copy and startup
command.
<b>Step 3.</b> Create .dockerignore for .git, local dependencies, build output, logs, credentials and temporary files.
<b>Step 4.</b> Build and run locally; map the port and pass configuration safely.
<b>Step 5.</b> docker build -t sample-app:v1 . docker run --rm -p 8080:8080 --env-file .env sample-app:v1
<b>Step 6.</b> Test health endpoint and graceful shutdown. Scan with Trivy or approved scanner, fix critical findings and push to
ECR.
<b>Step 7.</b> Deploy an immutable tag/digest and verify logs, readiness and application behaviour.
Speak: I identify dependencies and ports, create the Dockerfile and .dockerignore, build and test locally, scan the image and push it to ECR. Then I deploy and verify health.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
37. Basic Node.js Dockerfile
<b>Step 1.</b> Use a builder stage and install dependencies from the lock file with npm ci for reproducible builds.
<b>Step 2.</b> Copy only required runtime files to the final stage. Create a non-root user and run the app as that user.
<b>Step 3.</b> Use exec-form CMD/ENTRYPOINT so SIGTERM reaches the Node process correctly.
<b>Step 4.</b> Check that the final image contains all runtime dependencies and the build output path is correct.
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build
FROM node:20-alpine
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder /app/package*.json ./
RUN npm ci --omit=dev && addgroup -S app && adduser -S app -G app
COPY --from=builder /app/dist ./dist
USER app
EXPOSE 3000
CMD ["node", "dist/index.js"]
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
51/64/74. Dockerfile best practices and image optimization
<b>Step 1.</b> Use trusted pinned base-image versions and update them regularly; avoid floating latest tags.
<b>Step 2.</b> Use multi-stage builds to keep compilers and test tools out of runtime images.
<b>Step 3.</b> Copy dependency manifests before source code to maximize layer caching.
<b>Step 4.</b> Use .dockerignore to exclude Git history, local dependencies, logs and credentials. Never bake secrets into ENV or
ARG.
<b>Step 5.</b> Run as non-root, set working directory and use exec-form ENTRYPOINT/CMD for signal handling.
<b>Step 6.</b> Use BuildKit cache mounts; remove package caches in the same layer where created.
<b>Step 7.</b> Use minimal images only after checking CA certificates, native libraries and debugging needs.
<b>Step 8.</b> Generate SBOM, scan vulnerabilities, sign images where supported and rebuild for security updates.
Speak: I optimize images using multi-stage builds, pinned minimal bases, dependency caching, .dockerignore and non-root execution. I also keep secrets out and scan images before release.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
4. TERRAFORM & INFRASTRUCTURE AS CODE
Page 10
Senior DevOps & SRE — Detailed Step-by-Step Interview Guide
4. Terraform modules for 50+ teams
<b>Step 1.</b> Host reusable modules in version-controlled repositories with clear ownership, semantic version tags and
changelogs.
<b>Step 2.</b> Define stable inputs/outputs and secure defaults such as encryption, logging and private networking.
<b>Step 3.</b> Separate breaking changes into major versions. Consumers pin tested versions instead of tracking a moving
branch.
<b>Step 4.</b> Run fmt, validate, tflint, Checkov/tfsec and automated tests on pull requests. Use Terratest for integration tests
where suitable.
<b>Step 5.</b> Generate documentation with terraform-docs and publish examples.
<b>Step 6.</b> Define release, deprecation and support policies so consumers can upgrade safely.
Speak: I would build versioned reusable modules with secure defaults, documented inputs and outputs, and CI checks for formatting, validation, security and tests. Teams pin versions to avoid unexpected changes.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
5. Terraform repository structure
<b>Step 1.</b> Keep reusable modules separate from environment root configurations. Modules contain main.tf, variables.tf and
outputs.tf.
<b>Step 2.</b> Use environment folders such as dev, staging and prod. Each root calls shared modules with environment-specific
values.
<b>Step 3.</b> Keep a unique remote state key per environment/account/customer. Protect state with encryption, versioning and
locking.
<b>Step 4.</b> Do not commit secrets in tfvars. Retrieve sensitive values from an approved secret store.
<b>Step 5.</b> Protect production applies with reviewed plans, approvals and restricted IAM roles.
terraform-root/
  modules/
    vpc/
    eks/
    rds/
    security-groups/
  environments/
    dev/
    staging/
    prod/
  .github/workflows/terraform-ci.yml
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
61. Different Terraform configurations per customer/environment
<b>Step 1.</b> Use separate root directories and state files for production isolation and clear ownership.
<b>Step 2.</b> Use tfvars or environment-specific input files for non-secret differences such as CIDRs, instance sizes and tags.
<b>Step 3.</b> Use workspaces only when environments share the same configuration and isolation requirements are understood;
they are not a substitute for strong account/state separation.
<b>Step 4.</b> Use Terragrunt or shared module patterns to reduce duplication while keeping customer inputs separate.
<b>Step 5.</b> Validate plans independently and ensure a dev apply cannot select or overwrite production state.
Speak: For production I prefer separate environment/customer roots and isolated state. I reuse common modules and pass environment-specific values through tfvars or Terragrunt. This reduces duplication and limits blast radius.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
72. Terraform state for 10 customers and 30 environments
<b>Step 1.</b> Create separate state keys for each customer/environment combination; never combine unrelated customer
production states into one state file.
Page 11
Senior DevOps & SRE — Detailed Step-by-Step Interview Guide
<b>Step 2.</b> Use an S3 backend with encryption, versioning and tightly scoped access. Enable state locking using the locking
mechanism supported by the Terraform/backend version in use.
<b>Step 3.</b> Give each CI execution role access only to the required account, bucket key and resources.
<b>Step 4.</b> Run plan on pull request and retain the plan artifact. Require review/approval before production apply.
<b>Step 5.</b> Use separate workspaces/accounts/roles according to isolation needs and test recovery from a prior state version.
Speak: I isolate state by customer and environment in S3, enable encryption, versioning and locking, and restrict IAM access. CI generates a reviewed plan and applies only with approval.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
75. Terraform functions
<b>Step 1.</b> Collection: lookup, merge, flatten, toset, element and for expressions help transform maps and lists.
<b>Step 2.</b> String: format, join, split, lower and replace build names, tags and identifiers.
<b>Step 3.</b> Encoding: jsonencode/jsondecode are useful for IAM policies and structured values; base64encode can be used for
user data where required.
<b>Step 4.</b> Networking: cidrsubnet calculates subnet CIDRs from a parent range.
<b>Step 5.</b> Filesystem/safety: file and templatefile load templates; try and can handle optional or uncertain expressions.
<b>Step 6.</b> Use functions to keep configuration readable; avoid overly complex expressions that are difficult to test.
Speak: I commonly use lookup and merge for maps, join and format for strings, cidrsubnet for network ranges, jsonencode for policies, and try/can for optional values.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
5. CI/CD, GITHUB ACTIONS & JENKINS
20/38. Jenkins “No space left on device”
<b>Step 1.</b> Identify the affected controller/agent and filesystem. Check both disk blocks and inodes.
<b>Step 2.</b> df -h df -i
<b>Step 3.</b> Find large directories in Jenkins home, workspace, build records, artifacts, Docker storage and temp folders.
<b>Step 4.</b> du -xhd1 /var/lib/jenkins 2>/dev/null | sort -h docker system df
<b>Step 5.</b> If df shows full but du does not, check deleted-but-open files using lsof +L1.
<b>Step 6.</b> Clean only confirmed disposable data. Do not blindly prune Docker volumes on shared hosts; volumes may contain
persistent data.
<b>Step 7.</b> Prevent recurrence with build retention, workspace cleanup, artifact lifecycle, log rotation, disk alerts and ephemeral
agents.
Speak: I check filesystem and inode usage, identify the largest Jenkins or Docker directories, clean only safe data and check deleted open files. Then I configure retention and monitoring to prevent recurrence.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
29/52. Improve deployment efficiency / reduce deployment time
<b>Step 1.</b> Measure the baseline and break down queue, build, tests, image creation, approval and deployment time.
<b>Step 2.</b> Parallelize independent tests, lint and scans while preserving mandatory quality gates.
<b>Step 3.</b> Cache dependencies and Docker layers with safe cache keys; invalidate when lock files/build inputs change.
<b>Step 4.</b> Use reusable workflows or Jenkins Shared Libraries to remove duplicated pipeline code.
<b>Step 5.</b> Use right-sized ephemeral agents to reduce queue contention and configuration drift.
<b>Step 6.</b> Automate smoke tests and remove only unnecessary manual work; retain required production approvals.
<b>Step 7.</b> Compare multiple runs before claiming a 30% or 70% improvement.
Page 12
Senior DevOps & SRE — Detailed Step-by-Step Interview Guide
Speak: I first identify the slow pipeline stages, then parallelize independent checks, cache dependencies, standardize shared pipeline logic and automate smoke tests. I measure before and after to confirm the improvement.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
40. CI/CD pipeline for application on EKS
<b>Step 1.</b> Trigger on pull request and approved branch events. Checkout code and install required toolchain.
<b>Step 2.</b> Run formatting, lint, unit and integration tests. Fail early on test errors.
<b>Step 3.</b> Run SonarQube/static analysis and enforce quality gate. Scan dependencies and secrets.
<b>Step 4.</b> Build a uniquely tagged image, scan with Trivy and push to ECR. Prefer immutable digest references.
<b>Step 5.</b> Update image digest/tag in the GitOps repository through a reviewed change.
<b>Step 6.</b> Argo CD syncs the approved state to EKS. Check rollout status and run smoke tests.
<b>Step 7.</b> On failure, stop promotion, notify owners and revert GitOps or use the documented rollback.
Speak: My pipeline has checkout, test, code quality, security scan, Docker build, ECR push, GitOps update and deployment validation. Argo CD deploys the approved manifest change to EKS.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
42. Central pipeline triggers six microservices
<b>Step 1.</b> Select orchestration pattern: central workflow_dispatch, repository_dispatch to child repos, or a matrix strategy.
<b>Step 2.</b> Pass only required inputs such as service and environment. Use narrowly scoped credentials and validate incoming
events.
<b>Step 3.</b> Run independent service deployments in parallel, but control concurrency for shared environments/dependencies.
<b>Step 4.</b> Capture per-service exit code, version, commit and environment.
<b>Step 5.</b> Aggregate success/failure and send a summary to the correct owners.
Speak: I create a central orchestrator that accepts target services, triggers each workflow through dispatch or a matrix, runs independent jobs in parallel and aggregates each service's result.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
45. Detect failed microservices during deployment
<b>Step 1.</b> Give every service an independent pipeline job or matrix result.
<b>Step 2.</b> Use kubectl rollout status with a timeout for each deployment.
<b>Step 3.</b> kubectl rollout status deployment/<service> -n <ns> --timeout=180s
<b>Step 4.</b> Inspect failing pods, events, logs, readiness, endpoints and Argo CD health.
<b>Step 5.</b> Aggregate service name, environment, image digest, commit and error reason.
<b>Step 6.</b> Do not mark the release successful if a required service failed; halt dependent promotions and decide targeted
rollback.
Speak: I check each job result and rollout status independently, inspect the failing service's pods and Argo CD health, and publish a report with exact service and failure reason.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
48. Secure GitHub Actions
<b>Step 1.</b> Use GitHub OIDC to assume a narrowly scoped AWS IAM role instead of long-lived AWS keys.
<b>Step 2.</b> Set minimum workflow permissions, for example contents: read, and grant write permissions only to jobs that require
them.
<b>Step 3.</b> Pin third-party actions to reviewed full commit SHAs.
<b>Step 4.</b> Protect production environments with required reviewers, branch restrictions and concurrency controls.
<b>Step 5.</b> Store secrets securely and never print them in logs or expose them to untrusted pull-request code.
Page 13
Senior DevOps & SRE — Detailed Step-by-Step Interview Guide
<b>Step 6.</b> Scan source, dependencies, workflow files and images. Restrict the AWS role trust policy to the intended repository,
branch and environment.
Speak: I use OIDC, least-privilege workflow permissions, pinned actions, protected environments and secure secret handling. I also scan workflows and restrict which GitHub context can assume AWS roles.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
53. Security best practices in AWS and Jenkins
<b>Step 1.</b> AWS: least-privilege IAM, SSO/MFA, private subnets, restricted security groups, encryption, CloudTrail, GuardDuty
and Security Hub.
<b>Step 2.</b> Jenkins: RBAC, disable anonymous access, integrate SSO, restrict credential permissions and patch
plugins/controller.
<b>Step 3.</b> Use Credentials Store or external secret manager; mask secrets and never print them.
<b>Step 4.</b> Run builds on isolated/ephemeral agents and tightly control privileged Docker access.
<b>Step 5.</b> Protect pipeline code and scan dependencies/artifacts.
Speak: In AWS I focus on IAM, network isolation, encryption and audit. In Jenkins I focus on RBAC, SSO, secret management, isolated agents and regular patching.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
58. Integrate SonarQube with Jenkins
<b>Step 1.</b> Configure SonarQube server URL and token in Jenkins credentials/global configuration. Install the required scanner
integration.
<b>Step 2.</b> Add analysis to the Jenkinsfile using the project-specific scanner/build tool.
<b>Step 3.</b> Configure SonarQube webhook back to Jenkins so the quality-gate result is reported.
<b>Step 4.</b> Use waitForQualityGate with abortPipeline true to stop promotion if the gate fails.
<b>Step 5.</b> Review the result and fix issues before release. Never hardcode the token.
pipeline {
  stages {
    stage('SonarQube') {
      steps {
        withSonarQubeEnv('SonarQube') {
          sh 'mvn sonar:sonar'
        }
      }
    }
    stage('Quality Gate') {
      steps {
        timeout(time: 5, unit: 'MINUTES') {
          waitForQualityGate abortPipeline: true
        }
      }
    }
  }
}
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
59. Ansible playbooks
<b>Step 1.</b> Typical automation includes OS baseline hardening, package installation, user/group management, service
configuration, domain joining and log rotation.
<b>Step 2.</b> Organize playbooks with inventory, variables, roles, tasks and handlers. Use privilege escalation only where
required.
<b>Step 3.</b> Make tasks idempotent so repeated runs converge to the same desired state.
<b>Step 4.</b> Validate with check mode and a small host group before broad rollout. Store sensitive values in Ansible Vault or an
approved secret store.
<b>Step 5.</b> Describe only playbooks you actually created or supported.
Page 14
Senior DevOps & SRE — Detailed Step-by-Step Interview Guide
Speak: I have worked with configuration automation such as package installation, user management, service setup and OS baseline tasks. I keep playbooks idempotent, test them on limited hosts and manage secrets securely.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
6. LINUX SYSTEMS & PERFORMANCE TROUBLESHOOTING
6/14/28. Troubleshoot a slow Linux server
<b>Step 1.</b> Confirm impact and time window. Determine whether one process, host, AZ or dependency is affected.
<b>Step 2.</b> Check load average and CPU count. Load can represent CPU demand or tasks waiting for I/O.
<b>Step 3.</b> uptime nproc top
<b>Step 4.</b> In top/htop inspect user CPU, system CPU, iowait, steal time and top processes.
<b>Step 5.</b> Check memory and swapping with free -h and vmstat 1. Sustained swap-in/out indicates memory pressure.
<b>Step 6.</b> Check disk latency/utilization with iostat -xz 1; look at await, queue and device utilization.
<b>Step 7.</b> Check network throughput, drops and socket states using sar -n DEV, ss -s and interface counters.
<b>Step 8.</b> Correlate metrics with application logs and recent changes, mitigate the bottleneck and verify recovery.
Speak: I check load and CPU first, then memory and swap, disk I/O and network. I identify the saturated resource, correlate it with the application and verify performance after fixing it.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
13. Troubleshoot Linux disk space
<b>Step 1.</b> Identify the full mount and whether blocks or inodes are exhausted.
<b>Step 2.</b> df -h df -i
<b>Step 3.</b> Find large directories on that filesystem. Use -x to avoid crossing mounts.
<b>Step 4.</b> du -xhd1 /var 2>/dev/null | sort -h find /var/log -type f -size +500M -ls
<b>Step 5.</b> If df and du disagree, check deleted-but-open files with lsof +L1.
<b>Step 6.</b> Inspect logs, package caches, temp files, container layers and application data. Confirm retention/ownership before
cleanup.
<b>Step 7.</b> Extend the volume/filesystem if growth is legitimate. Verify free blocks and inodes after remediation.
Speak: I check df -h and df -i, locate the largest directories with du, and check deleted open files if usage does not match. I clean only safe files and verify space is recovered.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
54. Logs consume too much disk
<b>Step 1.</b> Identify the process and file growing, and confirm whether it is actively written.
<b>Step 2.</b> Truncate a confirmed active log safely instead of deleting it while the process holds the file handle.
<b>Step 3.</b> truncate -s 0 /var/log/application.log
<b>Step 4.</b> Configure logrotate with correct frequency, retention, compression, permissions and post-rotate behaviour. Test
configuration before forcing rotation.
<b>Step 5.</b> Ship logs centrally to CloudWatch/OpenSearch and define local retention.
<b>Step 6.</b> Add disk alerts and review application log levels. Verify the process continues writing and disk usage drops.
Speak: I identify the growing log, safely truncate only if required, configure logrotate and central log shipping, then add disk alerts and verify rotation works.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
Page 15
Senior DevOps & SRE — Detailed Step-by-Step Interview Guide
7. PRODUCTION SUPPORT, INCIDENT MANAGEMENT &
RELIABILITY
9. Reduce recurring production incidents
<b>Step 1.</b> Review incidents over the previous months and group them by code, capacity, configuration drift, third-party
dependency and human error.
<b>Step 2.</b> Separate actionable paging alerts from informational alerts. Every page needs an owner, severity, runbook and
clear action.
<b>Step 3.</b> Conduct blameless post-incident reviews and build a timeline using logs, metrics, traces and change history.
<b>Step 4.</b> Track corrective work: code fix, capacity change, safer rollout, config validation, dependency resilience or
automation.
<b>Step 5.</b> Add regression tests, synthetic monitoring, canary analysis and controlled resilience tests.
<b>Step 6.</b> Measure whether recurrence, MTTR and customer impact improve.
Speak: I analyse incident trends, remove noisy alerts, ensure every page has a runbook, conduct blameless RCA and track preventive actions. I add tests and monitoring so the same issue is detected or prevented earlier.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
15. HTTP 401 vs 403
<b>Step 1.</b> Identify which component returns the status: application, API Gateway, ALB/WAF, ingress or Kubernetes API.
<b>Step 2.</b> 401 normally means authentication is missing or invalid. Check token presence, expiry, signature, issuer, audience
and header format.
<b>Step 3.</b> 403 normally means identity is recognized but lacks permission. Check application roles, IAM, WAF or Kubernetes
RBAC.
<b>Step 4.</b> For Kubernetes API authorization, test the exact identity and action.
<b>Step 5.</b> kubectl auth can-i get pods -n <ns> --as=<user>
<b>Step 6.</b> Inspect Role/RoleBinding or ClusterRole/ClusterRoleBinding and verify namespace scope.
<b>Step 7.</b> Use safe test requests and audit/application logs. Never share live bearer tokens.
Speak: I first identify where the 401/403 is generated. For 401 I validate token and authentication; for 403 I check roles, IAM, WAF or RBAC permissions. Then I test with the same identity.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
24/79. Production P1 incident or outage story
<b>Step 1.</b> Use a real incident and explain Situation, Impact, Investigation, Mitigation, Result and Learning.
<b>Step 2.</b> State the first symptom, customer impact, service affected and your responsibility.
<b>Step 3.</b> Explain evidence used: dashboards, error rate, pod/host status, logs, traces, recent deployment and dependency
health.
<b>Step 4.</b> Describe the mitigation that restored service—rollback, scale, failover, traffic shift or dependency recovery.
<b>Step 5.</b> After recovery, explain the permanent fix, test, monitoring and runbook improvement.
<b>Step 6.</b> Do not claim the source guide's payment/OOM or database connection-pool incident as your own unless it actually
happened.
Speak: During the incident, I first assessed customer impact and checked monitoring, logs and recent changes. I focused on restoring service safely, verified recovery, and then worked on RCA and preventive actions. I will use a real incident from my experience.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
32. Roles during deployment
<b>Step 1.</b> Release coordinator: confirm approved window, scope, dependencies, communications, checklist and rollback plan.
Page 16
Senior DevOps & SRE — Detailed Step-by-Step Interview Guide
<b>Step 2.</b> CI/CD engineer: maintain pipeline, quality gates, artifact versioning, secrets and automation.
<b>Step 3.</b> Infrastructure owner: provision cloud resources, validate capacity/networking and maintain Terraform modules.
<b>Step 4.</b> Deployment execution: monitor rollout, readiness, logs and change records; coordinate with developers and
operations.
<b>Step 5.</b> Post-deployment: run smoke tests, observe telemetry and initiate rollback if agreed thresholds are exceeded.
Speak: My responsibilities can include release coordination, pipeline automation, infrastructure readiness, deployment monitoring and post-release validation. I explain which parts I personally own.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
33. Zero-downtime deployment
<b>Step 1.</b> Maintain multiple healthy replicas and enough spare capacity; spread them across nodes/AZs.
<b>Step 2.</b> Configure readiness so new pods receive traffic only after initialization and old pods stop receiving traffic before
termination.
<b>Step 3.</b> Handle SIGTERM gracefully: stop accepting new work, finish in-flight requests within a bounded grace period and
close connections.
<b>Step 4.</b> Use rolling update settings such as maxUnavailable: 0 and suitable maxSurge, considering capacity and PDBs.
<b>Step 5.</b> Use preStop only where needed to coordinate deregistration/drain timing; choose duration based on measured
behaviour.
<b>Step 6.</b> Keep database changes backward-compatible with expand-and-contract: add compatible schema, deploy code,
migrate data, then remove old schema later.
<b>Step 7.</b> Monitor errors and latency during rollout; keep rollback possible until the new version is proven healthy.
Speak: I maintain extra capacity, configure readiness and graceful shutdown, use safe rolling-update settings and backward-compatible database migrations. I monitor the rollout and roll back if health checks fail.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
39/56. EC2, Docker or Kubernetes?
<b>Step 1.</b> EC2 suits VM-level control, legacy dependencies or simple workloads where orchestration overhead is not justified.
<b>Step 2.</b> Docker packages applications consistently. A standalone container or managed container service can be sufficient
for a small service estate.
<b>Step 3.</b> EKS/Kubernetes helps with many services needing orchestration, self-healing, autoscaling, service discovery,
policies and progressive delivery.
<b>Step 4.</b> Compare operational complexity, team skills, availability, scaling, release frequency and cost—not popularity.
<b>Step 5.</b> Explain the trade-off: Kubernetes provides capabilities but adds platform operations and learning overhead.
Speak: I choose based on workload complexity. EC2 is good for VM-oriented workloads, Docker standardizes packaging, and Kubernetes is useful for larger distributed applications that need orchestration and autoscaling.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
62. Explain current project architecture
<b>Step 1.</b> Describe only the architecture you have actually worked on. Start with traffic: DNS/edge fi WAF/ALB fi ingress fi
EKS services fi data/dependencies.
<b>Step 2.</b> Explain where workloads run, how they scale, how services communicate and where state is stored.
<b>Step 3.</b> Describe infrastructure provisioning such as Terraform, CI build/release and GitOps/Argo CD deployment if used.
<b>Step 4.</b> Explain monitoring/logging/tracing, secrets handling, IAM and network boundaries.
<b>Step 5.</b> Finish with your own responsibilities and one genuine production or automation improvement.
Speak: Our application traffic enters through DNS and the load balancer, then reaches services running on EKS. Infrastructure and deployment are automated, and we monitor application and cluster health. I will explain my actual components and responsibilities.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
Page 17
Senior DevOps & SRE — Detailed Step-by-Step Interview Guide
63. Highly available and scalable application
<b>Step 1.</b> Keep application instances stateless where possible; store session state in a shared cache/data store.
<b>Step 2.</b> Run replicas across AZs behind a load balancer and configure health checks and autoscaling.
<b>Step 3.</b> Scale using CPU/memory and meaningful custom metrics such as request rate or queue depth.
<b>Step 4.</b> Choose database read/write scaling, connection pooling, backups and failover according to workload and
consistency requirements.
<b>Step 5.</b> Use queues for asynchronous work, retries with backoff, idempotency and dead-letter handling.
<b>Step 6.</b> Load-test dependency failures and recovery. Track p95/p99 latency, error rate, saturation and availability.
Speak: I design stateless services across AZs, autoscale using workload metrics, protect the data tier, and use queues for burst traffic. I validate the design with load and failure testing.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
65. Production issue from beginning to end
<b>Step 1.</b> Acknowledge alert; establish severity, customer impact, affected services and incident roles/bridge.
<b>Step 2.</b> Build a timeline and check recent releases, configuration changes, infrastructure changes and provider events.
<b>Step 3.</b> Correlate dashboards, logs and traces. Assign parallel investigations with clear ownership.
<b>Step 4.</b> Mitigate first: rollback, fail over, scale, disable a feature or restore a dependency using a reversible action.
<b>Step 5.</b> Verify recovery with customer-facing tests and telemetry; communicate status and close only when stable.
<b>Step 6.</b> Complete RCA and assign preventive work with owners and due dates.
Speak: I assess impact, correlate telemetry and recent changes, isolate the failing layer, restore service with the safest mitigation, verify recovery and then complete RCA with preventive actions.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
66. Prevent recurrence after fixing an incident
<b>Step 1.</b> Run a blameless review and identify technical and process contributors.
<b>Step 2.</b> Add a regression test or automated check that would have caught the failure.
<b>Step 3.</b> Improve symptom-based monitoring, SLI/SLO alerts and runbooks.
<b>Step 4.</b> Update deployment guardrails, configuration validation, capacity or dependency resilience.
<b>Step 5.</b> Share learning with on-call engineers and test runbooks through a game day.
<b>Step 6.</b> Track completion and review incident trends.
Speak: I conduct blameless RCA, add regression coverage, improve monitoring and runbooks, and track preventive actions until they are completed.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
67. Production change management
<b>Step 1.</b> Create a change request with scope, reason, affected services, risk, test evidence, implementation steps and
rollback plan.
<b>Step 2.</b> Obtain peer/technical review and required CAB/business approval.
<b>Step 3.</b> Confirm pre-checks: artifact version, backup/migration readiness, capacity, access and communication.
<b>Step 4.</b> Deploy through the approved pipeline during the authorized window and monitor service metrics.
<b>Step 5.</b> Run smoke tests and business validation. Record outcome and close the ticket.
Speak: I raise a change with impact, risk, test evidence and rollback plan, get required approvals, deploy through the pipeline, monitor and validate, then close with evidence.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
Page 18
Senior DevOps & SRE — Detailed Step-by-Step Interview Guide
68. Deploy older version for a new customer
<b>Step 1.</b> Identify the exact approved release tag and compatibility requirements. Avoid mutable branches or latest tags.
<b>Step 2.</b> Retrieve the matching immutable image digest from ECR and verify provenance if required.
<b>Step 3.</b> Use customer-specific configuration and secrets without modifying the application artifact.
<b>Step 4.</b> Deploy into the correct account/cluster/namespace with isolated state and access.
<b>Step 5.</b> Run compatibility checks and customer acceptance tests; record the exact version deployed.
Speak: I select the approved immutable release, retrieve the matching image digest, apply customer-specific configuration and deploy to the isolated environment. Then I run compatibility and smoke tests.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
73. Upgrade from version 10 to 11, 12 and later
<b>Step 1.</b> Read the supported upgrade path and release notes. Confirm whether major-version jumps are allowed.
<b>Step 2.</b> Plan sequential upgrades when schema migrations or compatibility rules require them. Back up data and test
restore.
<b>Step 3.</b> Test each intermediate version in non-production, including API, database and integrations.
<b>Step 4.</b> Use canary or blue-green deployment for each release where possible.
<b>Step 5.</b> Monitor errors, latency and business flows before promotion. Stop and roll back/forward-fix if acceptance criteria fail.
<b>Step 6.</b> Keep database migrations backward-compatible and document the rollback boundary.
Speak: I follow the supported upgrade path, test each major version, validate schema compatibility, and promote through canary or blue-green after metrics pass.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
80. Handle multiple production issues
<b>Step 1.</b> Prioritize by customer/business impact, severity, affected users and urgency.
<b>Step 2.</b> Assign owners and split investigations to avoid duplicated effort; retain one incident coordinator.
<b>Step 3.</b> Communicate concise status updates at an agreed cadence and state the next update time.
<b>Step 4.</b> Track mitigation, dependencies and risks; escalate when needed.
<b>Step 5.</b> After stabilization, confirm each incident has an owner and follow-up review.
Speak: I prioritize by business impact, own or coordinate the highest-severity issue, delegate other investigations and keep stakeholders updated. I ensure every issue has a clear owner.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
81. Team conflict during outage
<b>Step 1.</b> Refocus everyone on restoring service and reducing customer impact.
<b>Step 2.</b> Use objective evidence—metrics, traces, logs, deployment history and network data—instead of assumptions.
<b>Step 3.</b> Assign clear investigation boundaries and avoid uncoordinated changes.
<b>Step 4.</b> Defer blame and ownership debates until service is restored; conduct a blameless review using facts.
<b>Step 5.</b> Document decisions and actions to prevent recurrence.
Speak: I bring the discussion back to service restoration, use monitoring data to guide investigation, assign clear owners and defer blame discussions until the post-incident review.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
82. Why should we hire you?
<b>Step 1.</b> Connect your real experience to the role: production operations, cloud infrastructure, automation, containers and
troubleshooting.
Page 19
Senior DevOps & SRE — Detailed Step-by-Step Interview Guide
<b>Step 2.</b> Give one or two specific examples with measurable outcomes only when you have evidence.
<b>Step 3.</b> Explain your reliability mindset: safe changes, observability, automation, ownership and learning from incidents.
<b>Step 4.</b> Do not exaggerate skills or claim tools you have not used.
Speak: You should consider me because I bring practical experience in cloud and DevOps operations, automation and production troubleshooting. I focus on reliable deployments, clear ownership and continuous improvement, and I can contribute while continuing to learn the platform.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
8. BEHAVIORAL, PROJECT EXPERIENCE & LEADERSHIP
18/26. Day-to-day responsibilities
<b>Step 1.</b> Review monitoring and alerts, deployments, open incidents and operational tickets.
<b>Step 2.</b> Maintain CI/CD pipelines and infrastructure automation that you personally own.
<b>Step 3.</b> Manage Kubernetes/EKS workloads, releases, configuration and access where relevant.
<b>Step 4.</b> Participate in on-call, troubleshoot production issues and coordinate with developers.
<b>Step 5.</b> Improve observability, runbooks, security, automation and cost efficiency.
<b>Step 6.</b> Collaborate through stand-ups, sprint planning, reviews and knowledge sharing.
Speak: My day starts with monitoring and deployment checks, then I work on pipeline/infrastructure tasks, support production issues and coordinate with developers. I also focus on automation and reliability improvements.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
17/28/41/55. Major DevOps challenge
<b>Step 1.</b> Choose a genuine challenge and explain the environment, scale, constraints and your responsibility.
<b>Step 2.</b> Explain how you investigated it using logs, metrics, Git history or configuration comparison.
<b>Step 3.</b> Describe the solution, tools and how you controlled risk or obtained agreement.
<b>Step 4.</b> Share the outcome with evidence; do not invent percentages.
<b>Step 5.</b> Explain what you learned and how the solution is maintained.
Speak: One major challenge I faced was [real challenge]. I investigated it using [evidence], implemented [solution] with the team, and achieved [verified outcome]. The key learning was [lesson].
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
78. Individual contributor or team lead?
<b>Step 1.</b> State your genuine preference and show openness to responsibility.
<b>Step 2.</b> Explain that leadership includes mentoring, setting standards, planning work and removing blockers.
<b>Step 3.</b> Show that you want to retain technical depth through architecture, troubleshooting and critical decisions.
<b>Step 4.</b> Emphasize team outcomes rather than title.
Speak: I would welcome the opportunity to grow into a technical lead while staying hands-on. I can mentor team members, improve standards and remove blockers, while continuing to contribute to complex technical work.
<b>Speak in the interview:</b> I will first understand the impact, then check status, logs, events and dependencies in sequence. I
will apply the safest fix, verify recovery through monitoring and an end-to-end test, and document the root cause.
Page 20
Senior DevOps & SRE — Detailed Step-by-Step Interview Guide
QUICK COMMAND REFERENCE
Linux performance
uptime
nproc
top
free -h
vmstat 1
iostat -xz 1
sar -n DEV 1
ss -s
Linux disk
df -h
df -i
du -xhd1 /var 2>/dev/null | sort -h
lsof +L1
Kubernetes triage
kubectl get pods -A -o wide
kubectl describe pod <pod> -n <ns>
kubectl logs <pod> -n <ns> --previous
kubectl get svc,endpoints -n <ns>
kubectl get events -n <ns> --sort-by=.lastTimestamp
kubectl rollout status deployment/<name> -n <ns> --timeout=180s
AWS target group and S3
aws elbv2 describe-target-health --target-group-arn <arn>
aws s3 ls s3://<bucket>/<prefix>/
Docker
docker build -t app:v1 .
docker run --rm -p 8080:8080 app:v1
docker image ls
docker system df
docker logs <container>
Terraform
terraform fmt -check
terraform init
terraform validate
terraform plan -out=tfplan
terraform show tfplan
terraform apply tfplan
<b>Universal troubleshooting order:</b> impact fi scope fi recent changes fi health/status fi logs/events fi
network/dependencies fi mitigation fi verification fi RCA/prevention.
Page 21
Senior DevOps & SRE — Detailed Step-by-Step Interview Guide