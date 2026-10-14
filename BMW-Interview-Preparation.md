Rohit, based on this DevOps/SRE Engineer JD and your AWS, Terraform, Docker, EKS, Jenkins, and Argo CD experience, I recommend preparing primarily for Kubernetes troubleshooting, production incident management, GitOps, CI/CD, monitoring, and cloud security.

This is not just a pipeline-building role. The JD emphasizes operating production platforms, providing 24×7 support, resolving incidents, improving reliability, and implementing security and deployment best practices.

### 1\. Interview preparation priority

### Priority 1 — Kubernetes and EKS

Must prepare deeply

Highest priority for technical and scenario-based rounds.

* Pod Pending, CrashLoopBackOff, ImagePullBackOff, OOMKilled

* Deployment failures, readiness/liveness probes

* Node NotReady, node pressure, pod scheduling

* CPU/memory requests and limits, HPA, VPA, KEDA

* Services, Ingress, AWS Load Balancer Controller

* Helm charts, ConfigMaps, Secrets, PVC/PV

* EKS upgrades, node groups, autoscaling and availability across AZs

### Priority 2 — Production support and SRE

Must prepare deeply

* P1/P2 incident response and escalation

* High CPU, memory leaks, disk full, network failures

* Application returning 502/503/504

* Monitoring alerts, log analysis and root-cause analysis

* Incident communication, postmortems and preventive actions

* SLIs, SLOs, SLAs, error budgets and actionable alerts

### Priority 3 — CI/CD and GitOps

* Jenkinsfile and GitHub Actions/GitLab CI

* Argo CD sync, OutOfSync, health and drift

* CI pipeline vs CD vs GitOps

* Docker build, ECR push and EKS deployment

* Rolling, blue-green and canary releases

* Failed deployment rollback and configuration management

### Priority 4 — Observability

* Prometheus, Grafana, Alertmanager

* Kubernetes metrics: CPU, memory, restarts, node health

* ELK/Loki and application log troubleshooting

* OpenTelemetry basics: metrics, logs and traces

* Alert thresholds, dashboards, runbooks and alert fatigue

### Priority 5 — Terraform, security and Linux

* Terraform state, remote backend, locking, modules and plan/apply

* IAM least privilege, IRSA, Kubernetes RBAC

* Secrets, TLS, certificate expiry, image scanning

* Network policies, OPA Gatekeeper and Kyverno

* Linux CPU/memory/disk/network commands

* DNS, routing, ports, TLS handshake and Bash/Python scripting

### 2\. Scenario-based questions you should practise

These are the kinds of questions I would prepare from this JD. For each one, practise explaining the alert → investigation → root cause → resolution → prevention.

| No. | Interview question                                                                                             |
| --- | -------------------------------------------------------------------------------------------------------------- |
| 1   | A production pod is stuck in Pending. How will you troubleshoot it?                                            |
| 2   | A pod is continuously restarting with CrashLoopBackOff. What will you check?                                   |
| 3   | A pod is Running, but the application is not accessible. How will you investigate?                             |
| 4   | After a deployment, users receive HTTP 502 or 503. What is your approach?                                      |
| 5   | An EKS node becomes NotReady. How do you restore service safely?                                               |
| 6   | CPU utilization suddenly reaches 95%. How will you identify the process or pod causing it?                     |
| 7   | Memory utilization keeps increasing and pods are getting OOMKilled. What will you do?                          |
| 8   | HPA is configured but the replica count is not increasing. How will you troubleshoot it?                       |
| 9   | Argo CD shows OutOfSync or Degraded. How do you fix it?                                                        |
| 10  | A deployment fails halfway through. How do you roll back without increasing downtime?                          |
| 11  | A Terraform change proposes deleting a production load balancer. What precautions will you take?               |
| 12  | Prometheus is not scraping Kubernetes metrics. How will you troubleshoot it?                                   |
| 13  | A TLS certificate expires and production traffic fails. How do you respond?                                    |
| 14  | An application cannot connect to a database. How do you isolate DNS, network, credentials and database issues? |
| 15  | A production release increases error rates. How do you decide whether to roll back or fix forward?             |

### Commands you must know for troubleshooting

Pod troubleshooting

```bash
kubectl get pods -A
kubectl describe pod <pod> -n <namespace>
kubectl logs <pod> -n <namespace>
kubectl logs <pod> -n <namespace> --previous
kubectl get events -n <namespace> --sort-by=.lastTimestamp
```

Node and resource troubleshooting

```bash
kubectl get nodes -o wide
kubectl describe node <node>
kubectl top nodes
kubectl top pods -A
kubectl get hpa -A
```

Service and deployment troubleshooting

```bash
kubectl get deploy,svc,ingress -A
kubectl get endpointslice -n <namespace>
kubectl rollout status deployment/<name> -n <namespace>
kubectl rollout history deployment/<name> -n <namespace>
kubectl rollout undo deployment/<name> -n <namespace>
```

Linux production support

```bash
top
ps aux --sort=-%cpu | head
free -h
df -h
du -sh * 2>/dev/null
iostat -xz 1
ss -tulpn
journalctl -u <service> --since "30 minutes ago"
```

Be prepared to explain what each command tells you and what you would do next. For example, `kubectl describe pod` may reveal an insufficient-memory scheduling error, failed volume mount, or image pull issue; the solution depends on the evidence.

### 3\. Topics within each technical area

### Kubernetes and EKS

Focus on these concepts:

* Kubernetes architecture: API server, scheduler, controller manager, etcd, kubelet and kube-proxy.

* Pod lifecycle, ReplicaSets, Deployments, StatefulSets and DaemonSets.

* Requests vs limits; CPU throttling vs memory OOM kills.

* HPA vs VPA vs Cluster Autoscaler/Karpenter vs KEDA.

* Pod affinity/anti-affinity, taints/tolerations and topology spread constraints.

* ClusterIP, NodePort, LoadBalancer, Ingress and AWS ALB.

* CNI networking, CoreDNS and NetworkPolicy.

* Helm install, upgrade, values files, rollback and chart versioning.

* Persistent volumes, storage classes, EBS CSI and availability-zone constraints.

* Safe EKS upgrades, node draining, PodDisruptionBudgets and workload availability.

### CI/CD, GitOps and release engineering

Prepare to describe a complete production deployment:

`Git commit → CI tests → quality/security scans → Docker build → ECR push → image tag/digest update → Argo CD sync → EKS rollout → health verification`

Know how to handle:

* Jenkins pipeline stages, agents, credentials and failed builds.

* GitHub Actions workflows, jobs, runners and secrets.

* Argo CD automatic vs manual sync, self-healing, pruning and rollback limitations.

* Immutable image tags and promotion between dev, test and production.

* Rolling vs blue-green vs canary deployment.

* Why GitOps changes should generally be reverted in Git rather than making conflicting manual cluster changes.

### Monitoring and SRE

Learn these terms clearly:

* SLI: A measured reliability indicator, such as successful request rate.

* SLO: A target for that indicator, such as 99.9% successful requests over a defined window.

* SLA: An agreement with defined service commitments and possible consequences.

* Error budget: The unreliability permitted by the SLO over its measurement window.

Practise using Prometheus queries for CPU, memory, pod restarts, request latency and HTTP error rates. Understand Grafana dashboards, Alertmanager routing, centralized logs, distributed tracing and post-incident reviews.

### Security and networking

You should be able to explain:

* IAM roles, policies, least privilege, IRSA and EKS Pod Identity basics.

* Kubernetes RBAC vs AWS IAM.

* Kubernetes Secrets vs external secret managers; encryption and access control.

* Trivy/image scanning, SBOMs and image signing.

* TLS certificates, cert-manager, DNS resolution and load-balancer health checks.

* Security groups vs network ACLs vs Kubernetes NetworkPolicies.

* OPA Gatekeeper vs Kyverno and Pod Security Standards.

* Secrets rotation and certificate expiry monitoring.

### Terraform and cloud infrastructure

Practise remote state in S3, state locking, state versioning, module reuse, `count` vs `for_each`, data sources, imports, drift detection and safe plans. Review VPC/subnet design, routing tables, NAT gateways, ALB/NLB, IAM, ECR, EKS, CloudWatch and backup/DR.

For the JD's Pulumi requirement, understand that it is an infrastructure-as-code tool using general-purpose programming languages; you don't need to prioritize it above your established Terraform skills unless the interviewer says it is a core requirement.

### 4\. A practical 7-day preparation plan

Assuming you have about 2–3 hours per day, use this order.

Day 1

Kubernetes fundamentals

Pod lifecycle, architecture, probes, requests/limits, scheduling, services and Ingress.

Day 2

EKS troubleshooting

Pending pods, OOMKilled, CrashLoopBackOff, node failures, HPA, CNI and DNS.

Day 3

CI/CD and Argo CD

Explain your Jenkins pipeline, ECR-to-EKS flow, GitOps, deployment failure and rollback.

Day 4

Monitoring and incidents

Prometheus, Grafana, logs, alerts, SLIs/SLOs and two detailed production incidents.

Day 5

Terraform and AWS

State locking, modules, IAM, VPC, EKS upgrades, load balancers and cost optimization.

Day 6

Security, Linux and networking

RBAC, secrets, Trivy, TLS, DNS, Bash, CPU/memory/disk and connectivity debugging.

Day 7

Mock interview

Practise 15 scenarios, explain your project architecture and prepare concise answers about on-call support.

### 5\. Questions about your own experience

Prepare clear, honest answers to these before the interview:

* Explain your current AWS/EKS architecture and your role in it.

* Walk me through a production incident you personally investigated.

* Describe a failed deployment and how you restored the application.

* How do you manage Terraform changes across environments?

* How do you deploy an application using Jenkins, Docker, ECR, EKS and Argo CD?

* What monitoring tools have you personally used, and what alerts have you configured?

* How do you handle a P1 incident during an on-call shift?

* How do you reduce deployment downtime and prevent the same incident from recurring?

For each incident, use this structure: Impact → Alert → Investigation → Root cause → Resolution → Prevention. Distinguish what you have used hands-on from what you have only studied.

### 6\. What not to prioritize initially

Don't spend most of your preparation time memorizing every feature of Istio, Linkerd, Pulumi, Flux, KEDA, OPA, Kyverno and OpenTelemetry. Know their purpose and basic architecture, but first get strong at EKS troubleshooting, Argo CD, Terraform, Linux and production incidents. Those topics also align with the AWS/DevOps work you have been preparing for in previous interviews.

My recommendation: Start with Kubernetes troubleshooting and production incident scenarios, then practise explaining a complete CI/CD-to-Argo-CD deployment and rollback. Those are the strongest areas to demonstrate practical SRE capability in this interview.
