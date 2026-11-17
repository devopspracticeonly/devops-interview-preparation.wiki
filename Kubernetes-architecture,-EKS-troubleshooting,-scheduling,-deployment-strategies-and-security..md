<html>
<body>
<!--StartFragment--><div><div></div><div><div><h1><span><strong>Part 2 – Kubernetes Architecture, EKS, Scheduling &amp; Troubleshooting</strong></span></h1><div>Based on pages 5–9 of your PDF</div><p><span>This section is particularly important for SRE and DevOps interviews because interviewers often give you a production problem and expect you to explain how you would investigate it, which commands you would run, and how you would restore service.</span></p><p><span>We'll follow the topics in your PDF. The question numbers below retain the document's numbering where available.</span></p><div></div><h2><span><strong>Q1. How do you achieve high availability in Kubernetes?</strong></span></h2><p><span><span><strong>Concept:</strong></span></span><span> High availability means keeping an application available even when individual pods, worker nodes or Availability Zones fail.</span></p><h3><span><strong>Step 1. Run multiple replicas</strong></span></h3><p><span>Never depend on a single pod for a production application.</span></p><div><pre dir="ltr"><code>apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: payment
  template:
    metadata:
      labels:
        app: payment
    spec:
      containers:
        - name: payment
          image: nginx:1.27
          ports:
            - containerPort: 80</code></pre></div><p><span>Apply and verify:</span></p><div><pre dir="ltr"><code>kubectl apply -f deployment.yaml
kubectl get deployment payment-service
kubectl get pods -o wide</code></pre></div><p><span>If one pod crashes, the Deployment controller and ReplicaSet work to bring the desired replica count back to three.</span></p><h3><span><strong>Step 2. Distribute pods across nodes and AZs</strong></span></h3><p><span>Running three pods on the same node is not enough. If that node fails, all three may become unavailable.</span></p><p><span>Use topology spread constraints:</span></p><div><pre dir="ltr"><code>apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: payment
  template:
    metadata:
      labels:
        app: payment
    spec:
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: DoNotSchedule
          labelSelector:
            matchLabels:
              app: payment
      containers:
        - name: payment
          image: nginx:1.27</code></pre></div><p><span>This encourages an even distribution across zones. The cluster must have suitable nodes and topology labels for scheduling to succeed.</span></p><h3><span><strong>Step 3. Configure health probes</strong></span></h3><div><div>
Probe | Purpose
-- | --
Readiness | Determines whether the pod can receive traffic
Liveness | Restarts a container if it is unhealthy
Startup | Gives slow-starting applications time to initialize

</div></div><h2><span><strong>Test yourself – Senior DevOps/SRE interview</strong></span></h2><p><span>Try answering these without looking at the notes.</span></p><div><div><p><span><span><strong>Interview practice</strong></span></span></p><div>0/5 answers revealed</div></div><div><p><span><span><strong>1</strong></span><span><strong>. </strong></span><span><strong>Your pod is Running but NotReady. What will you check first?</strong></span></span></p>Reveal answer</div><div></div><div><p><span><span><strong>2</strong></span><span><strong>. </strong></span><span><strong>Five replicas are configured, but only three are running. What is your approach?</strong></span></span></p>Reveal answer</div><div></div><div><p><span><span><strong>3</strong></span><span><strong>. </strong></span><span><strong>Your application suddenly starts returning 503 after deployment. What do you do?</strong></span></span></p>Reveal answer</div><div></div><div><p><span><span><strong>4</strong></span><span><strong>. </strong></span><span><strong>A pod is OOMKilled repeatedly. Do you immediately increase memory?</strong></span></span></p>Reveal answer</div><div></div><div><p><span><span><strong>5</strong></span><span><strong>. </strong></span><span><strong>Four microservices fail out of 25. Do you roll back all services?</strong></span></span></p>Reveal answer</div>Reset practice</div><p><span><span><strong>Part 2 completed:</strong></span></span><span> Kubernetes architecture, EKS troubleshooting, scheduling, deployment strategies and security.</span></p><p><span>Next in your PDF is </span><span><span><strong>Part 3 – Docker &amp; Containerization</strong></span></span><span>, including Dockerfile types, containerizing applications, Node.js Dockerfiles, multi-stage builds, image optimization and Docker best practices.</span></p></div></div></div><div></div><!--EndFragment-->
</body>
</html># **Part 2 – Kubernetes Architecture, EKS, Scheduling & Troubleshooting**

Based on pages 5–9 of your PDF

This section is particularly important for SRE and DevOps interviews because interviewers often give you a production problem and expect you to explain how you would investigate it, which commands you would run, and how you would restore service.

We'll follow the topics in your PDF. The question numbers below retain the document's numbering where available.

## **Q1. How do you achieve high availability in Kubernetes?**

**Concept:** High availability means keeping an application available even when individual pods, worker nodes or Availability Zones fail.

### **Step 1. Run multiple replicas**

Never depend on a single pod for a production application.

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: payment
  template:
    metadata:
      labels:
        app: payment
    spec:
      containers:
        - name: payment
          image: nginx:1.27
          ports:
            - containerPort: 80
```

Apply and verify:

```
kubectl apply -f deployment.yaml
kubectl get deployment payment-service
kubectl get pods -o wide
```

If one pod crashes, the Deployment controller and ReplicaSet work to bring the desired replica count back to three.

### **Step 2. Distribute pods across nodes and AZs**

Running three pods on the same node is not enough. If that node fails, all three may become unavailable.

Use topology spread constraints:

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: payment
  template:
    metadata:
      labels:
        app: payment
    spec:
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: DoNotSchedule
          labelSelector:
            matchLabels:
              app: payment
      containers:
        - name: payment
          image: nginx:1.27
```

This encourages an even distribution across zones. The cluster must have suitable nodes and topology labels for scheduling to succeed.

### **Step 3. Configure health probes**

| Probe     | Purpose                                             |
| --------- | --------------------------------------------------- |
| Readiness | Determines whether the pod can receive traffic      |
| Liveness  | Restarts a container if it is unhealthy             |
| Startup   | Gives slow-starting applications time to initialize |

Example:

```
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

For slow-starting applications, configure a startup probe so liveness checks do not restart the application prematurely.

### **Step 4. Configure Pod Disruption Budget**

A PDB limits how many pods can be voluntarily disrupted during operations such as node draining.

```
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: payment-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: payment
```

This ensures that at least two matching pods remain available during supported voluntary disruptions. It does not prevent involuntary failures.

### **Step 5. Configure autoscaling**

- HPA: increases or decreases pod replicas.
- Cluster Autoscaler: adjusts the number of nodes in a node group.
- Karpenter: provisions suitable nodes based on pending workload requirements.

Example:

```
kubectl autoscale deployment payment-service \
  --cpu-percent=70 \
  --min=3 \
  --max=10
```

This requires metrics to be available, usually through Metrics Server for CPU-based HPA.

### **Step 6. Monitor the application**

Monitor:

- Available and unavailable replicas.
- Pending pods.
- Pod restarts.
- Node CPU and memory pressure.
- Application error rate and latency.

**Interview answer:**

"To achieve high availability, I deploy multiple replicas and distribute them across worker nodes and Availability Zones. I configure readiness, liveness and startup probes, and use Pod Disruption Budgets to protect availability during maintenance. I also configure HPA for pod scaling and Cluster Autoscaler or Karpenter for node scaling. Finally, I monitor pod health, node capacity and application-level SLIs."

**Follow-up questions:**

1. What is the difference between HPA and Cluster Autoscaler?
2. What is a Pod Disruption Budget?
3. Does a PDB protect against a node crash?
4. What happens if all replicas run on one node?
5. How does Kubernetes recover a failed pod?

## **Q2. How do you troubleshoot an OOMKilled pod?**

Common production scenario

**Scenario:** Your application pod keeps restarting. In Kubernetes, you see `OOMKilled`.

**What does OOMKilled mean?**

It means the container was terminated because it exceeded its memory limit, or it was affected by memory exhaustion at the node level.

### **Step 1. Identify the affected pod**

```
kubectl get pods -n production
```

Example:

```
NAME                  READY   STATUS    RESTARTS
payment-service-abc   0/1     Running   5
```

### **Step 2. Describe the pod**

```
kubectl describe pod payment-service-abc -n production
```

Look for:

```
Last State: Terminated
Reason: OOMKilled
Exit Code: 137
```

Exit code 137 commonly indicates termination by SIGKILL. Confirm the `OOMKilled` reason rather than assuming every 137 exit is an OOM event.

### **Step 3. Check previous container logs**

```
kubectl logs payment-service-abc \
  -n production --previous
```

Why `--previous`?

Because the container has restarted, and you may need the logs from its previous execution to understand what happened before termination.

### **Step 4. Check memory requests and limits**

```
kubectl get pod payment-service-abc -n production \
  -o yaml
```

Example configuration:

```
resources:
  requests:
    memory: "256Mi"
    cpu: "250m"
  limits:
    memory: "512Mi"
    cpu: "500m"
```

- Request: memory Kubernetes uses for scheduling decisions.
- Limit: maximum memory the container can consume before it can be terminated for exceeding that limit.

### **Step 5. Check memory usage**

```
kubectl top pod payment-service-abc -n production
kubectl top nodes
```

Also inspect historical Prometheus/Grafana or CloudWatch metrics.

Look for:

- Gradual memory growth: possible memory leak.
- Sudden spike: traffic increase or cache growth.
- JVM heap too close to container memory limit.
- Node-level memory pressure.

### **Step 6. Fix the actual issue**

There are two common possibilities.

**Case A – Legitimate workload needs more memory**

Increase the memory request and limit after checking node capacity.

**Case B – Application memory leak**

Investigate the application:

- Unbounded cache.
- Memory leak.
- Large object allocation.
- Incorrect JVM heap configuration.
- Excessive concurrent requests.

Do not just keep increasing memory limits if the application has a leak.

### **Step 7. Deploy and validate**

```
kubectl rollout restart deployment payment-service -n production

kubectl rollout status deployment payment-service -n production

kubectl get pods -n production
```

Observe memory consumption under representative traffic.

**Interview answer:**

"When a pod gets OOMKilled, I first check its status and describe output to confirm the termination reason. Then I check previous container logs and inspect memory requests, limits and historical usage. I try to identify whether the problem is a memory leak, traffic spike or insufficient memory allocation. Based on the findings, I fix the application or adjust resources, deploy safely and monitor memory usage to confirm the issue is resolved."

**Follow-up questions:**

1. What is the difference between requests and limits?
2. Why does a pod get exit code 137?
3. What is node memory pressure?
4. How do you troubleshoot a Java heap memory issue?
5. How do you identify a memory leak?

## **Q3. How do pods communicate across namespaces?**

**Scenario:** You have two namespaces:

```
Namespace: frontend
Namespace: payments
```

The frontend application needs to communicate with the payment service.

### **Step 1. Understand Kubernetes Service DNS**

Kubernetes provides internal DNS through CoreDNS.

The standard Service DNS format is:

```
service-name.namespace-name.svc.cluster.local
```

Example:

```
orders-api.payments.svc.cluster.local
```

### **Step 2. Create a Service**

Assume the payment application has pods labelled `app: payment`.

```
apiVersion: v1
kind: Service
metadata:
  name: orders-api
  namespace: payments
spec:
  selector:
    app: payment
  ports:
    - port: 8080
      targetPort: 8080
  type: ClusterIP
```

The Service gives the application a stable internal endpoint.

### **Step 3. Verify endpoints**

```
kubectl get svc -n payments

kubectl get endpoints orders-api -n payments

kubectl get pods -n payments --show-labels
```

If there are no endpoints, check whether the Service selector matches the pod labels and whether the pods are Ready.

### **Step 4. Test DNS from the frontend namespace**

Run a diagnostic pod:

```
kubectl run debug \
  -n frontend \
  --image=busybox:1.36 \
  --restart=Never \
  -- sleep 3600
```

Check DNS:

```
kubectl exec -it debug -n frontend -- \
  nslookup orders-api.payments.svc.cluster.local
```

### **Step 5. Test connectivity**

```
kubectl exec -it debug -n frontend -- \
  wget -qO- http://orders-api.payments.svc.cluster.local:8080
```

You can also use `curl` from a diagnostic image that contains it.

### **Step 6. Check NetworkPolicies**

If DNS resolves but traffic fails, check NetworkPolicies in both namespaces.

A default-deny policy can block ingress or egress. Add explicit rules for:

- Frontend-to-payment application traffic.
- DNS access.
- Other required dependencies.

### **Step 7. Validate application security**

Network connectivity alone does not mean the request is authorized. Also validate authentication, service credentials and application-level authorization.

**Interview answer:**

"Pods in different namespaces can communicate using Kubernetes Service DNS. I use the service FQDN, such as orders-api.payments.svc.cluster.local, instead of depending on pod IPs. If communication fails, I check Service selectors, endpoints and CoreDNS, then verify NetworkPolicies, ports and application authentication. Finally, I test connectivity from a diagnostic pod."

**Follow-up questions:**

1. What is ClusterIP?
2. What is CoreDNS?
3. Can two namespaces communicate by default?
4. What is a NetworkPolicy?
5. Why should we not use pod IPs directly?

## **Q4. Deployment requires five replicas, but only three are running. How do you troubleshoot?**

**Scenario:** Your deployment configuration specifies five replicas, but only three pods are running.

### **Step 1. Check desired and actual replicas**

```
kubectl get deployment -n production
```

Example:

```
NAME              READY   UP-TO-DATE   AVAILABLE
payment-service   3/5     5            3
```

This indicates the deployment wants five replicas, but only three are available.

### **Step 2. Check ReplicaSet and pods**

```
kubectl get rs -n production

kubectl get pods -n production -o wide
```

Identify whether the remaining two pods are:

- Pending.
- ImagePullBackOff.
- CrashLoopBackOff.
- CreateContainerConfigError.

### **Step 3. Describe a failing or Pending pod**

```
kubectl describe pod <pod-name> -n production
```

Check the Events section.

Example:

```
Warning FailedScheduling
0/3 nodes are available:
Insufficient cpu
```

This indicates that the scheduler cannot find enough available CPU on eligible nodes.

### **Step 4. Check common causes**

| Problem                 | What to inspect                          |
| ----------------------- | ---------------------------------------- |
| Insufficient CPU/memory | Node capacity and pod requests           |
| Taints                  | Pod tolerations                          |
| Node affinity           | Required node labels                     |
| Topology spread         | Eligible nodes across zones              |
| ResourceQuota           | Namespace quota                          |
| ImagePullBackOff        | Image name, tag and registry permissions |
| PVC issue               | Storage class and volume binding         |
| Admission failure       | Policy or webhook rejection              |

### **Step 5. Check node capacity**

```
kubectl get nodes

kubectl describe nodes

kubectl top nodes
```

Remember that scheduling depends on resource requests and allocatable capacity, not just current CPU usage.

### **Step 6. Check node autoscaling**

If there is insufficient capacity:

- Verify Cluster Autoscaler or Karpenter.
- Check EC2 instance availability.
- Check AWS service quotas.
- Check subnet IP availability for EKS networking.

### **Step 7. Validate**

Once the blocker is resolved:

```
kubectl get pods -n production -w
```

Confirm all five replicas become Ready.

**Interview answer:**

"If a deployment needs five replicas but only three are running, I first compare the desired and actual replica counts. Then I inspect the ReplicaSet, identify the two missing pods and describe them to check scheduling events. I investigate CPU and memory capacity, taints, affinity, resource quotas, image pulls and storage issues. If node capacity is insufficient, I check Cluster Autoscaler or Karpenter. Finally, I confirm all five replicas are Ready."

**Follow-up questions:**

1. What is FailedScheduling?
2. What is the difference between requests and limits?
3. What is a taint and toleration?
4. How does Cluster Autoscaler work?
5. What happens when a pod cannot be scheduled?

## **Q5. How do you troubleshoot a failing application on EKS?**

End-to-end EKS troubleshooting

**Scenario:** Your application was working yesterday. Today users report that it is not responding.

The key is to troubleshoot layer by layer rather than randomly restarting pods.

### **Step 1. Identify the scope**

First ask:

- Is only one pod failing?
- Is the entire deployment failing?
- Is one namespace affected?
- Is the entire cluster affected?
- Did a recent deployment or configuration change happen?

This helps identify the blast radius.

### **Step 2. Check pod status**

```
kubectl get pods -n production -o wide
```

Check for:

- CrashLoopBackOff.
- ImagePullBackOff.
- Pending.
- OOMKilled.
- ContainerCreating.
- Running but NotReady.

### **Step 3. Inspect pod events**

```
kubectl describe pod <pod-name> -n production
```

Look for:

- FailedScheduling.
- FailedMount.
- Failed image pull.
- Probe failures.
- Permission errors.

### **Step 4. Check application logs**

```
kubectl logs <pod-name> -n production

kubectl logs <pod-name> -n production --previous

kubectl logs <pod-name> -n production --all-containers
```

Use `--previous` when the container has restarted and you need the preceding instance's logs.

### **Step 5. Check Kubernetes configuration**

Verify:

```
kubectl get deployment,service,ingress -n production

kubectl get configmap -n production

kubectl get secrets -n production
```

Also check:

- Environment variables.
- ConfigMap and Secret references.
- ServiceAccount and IAM permissions.
- DNS resolution.
- NetworkPolicies.
- Service endpoints.
- Database connectivity.

### **Step 6. If multiple applications are affected, inspect the cluster**

```
kubectl get nodes

kubectl describe nodes

kubectl get pods -n kube-system
```

Check:

- Node NotReady.
- Disk or memory pressure.
- VPC CNI issues.
- CoreDNS failures.
- Network connectivity.
- Node group capacity.

### **Step 7. Mitigate and validate**

Depending on the cause:

- Roll back the faulty release.
- Restore a failed dependency.
- Fix a secret or configuration.
- Scale capacity.
- Resolve networking issues.

Then verify:

```
kubectl rollout status deployment/payment-service -n production

kubectl get pods -n production

kubectl get endpoints -n production
```

Finally, test the real application URL, not just pod status.

**Interview answer:**

"When an application fails on EKS, I first identify the scope and check whether there were recent deployment changes. Then I inspect pod status, describe output, events and application logs. I validate ConfigMaps, Secrets, IAM permissions, Service endpoints, DNS and database connectivity. If multiple workloads are affected, I inspect worker nodes, CNI and CoreDNS. After identifying the root cause, I apply a safe rollback or fix and verify recovery through an end-to-end request."

**Follow-up questions:**

1. What is CrashLoopBackOff?
2. How do you troubleshoot ImagePullBackOff?
3. What is the role of VPC CNI?
4. How do you troubleshoot CoreDNS?
5. What is the difference between `kubectl logs` and `kubectl describe`?

## **Q6. What are the common reasons for readiness probe failures?**

**Scenario:** Your pod is Running, but it is not receiving traffic.

This is an important distinction:

**Running does not mean Ready.**

A readiness probe determines whether Kubernetes should send Service traffic to a container.

### **Step 1. Check pod readiness**

```
kubectl get pods -n production
```

Example:

```
NAME                  READY   STATUS
payment-service-abc   0/1     Running
```

The container is running, but it is not ready.

### **Step 2. Describe the pod**

```
kubectl describe pod payment-service-abc -n production
```

Check Events for:

```
Readiness probe failed
HTTP probe failed with statuscode: 503
```

### **Step 3. Understand common causes**

| Cause                  | Explanation                                 |
| ---------------------- | ------------------------------------------- |
| Slow startup           | Application takes longer to initialize      |
| Dependency unavailable | Database or required service is down        |
| Wrong health path      | Probe calls an incorrect endpoint           |
| Wrong port             | Application listens on a different port     |
| CPU throttling         | Health endpoint cannot respond on time      |
| Memory pressure        | Application becomes unresponsive            |
| Thread pool exhaustion | No worker available to process health check |
| Deadlock               | Application is stuck                        |

### **Step 4. Test the endpoint inside the pod**

```
kubectl exec -it payment-service-abc -n production -- \
  curl -i http://localhost:8080/health
```

If the health endpoint does not respond, inspect application logs and resource metrics.

### **Step 5. Review probe configuration**

Example:

```
readinessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 15
  periodSeconds: 5
  timeoutSeconds: 2
  failureThreshold: 3
```

For applications with longer initialization, use a startup probe.

### **Step 6. Fix and validate**

Fix the actual problem:

- Correct the endpoint or port.
- Restore a required dependency.
- Resolve resource exhaustion.
- Adjust thresholds based on measured startup and response times.

Do not simply increase probe delays to hide a genuine application failure.

**Interview answer:**

"Readiness probe failures can happen due to slow application startup, dependency failures, incorrect health-check configuration, CPU throttling or thread exhaustion. I first check pod events and application logs, then test the health endpoint from inside the container. I validate the port, path and response code, and investigate application resources and dependencies. I tune probe thresholds only after understanding the actual behaviour."

**Follow-up questions:**

1. What is the difference between readiness and liveness?
2. What is a startup probe?
3. Does a readiness failure restart a container?
4. What happens to Service traffic when a pod becomes NotReady?
5. How do you configure a TCP readiness probe?

## **Q7. How do you troubleshoot high application latency?**

Real production SRE scenario

**Scenario:** Users report that the application is responding slowly. The application is not completely down, but requests are taking 5–10 seconds.

The objective is to identify which layer is causing the delay.

### **Step 1. Confirm the impact**

Check:

- When did the latency start?
- Are all users affected?
- Is it one API or all APIs?
- Is it one region or multiple regions?
- Did a deployment or infrastructure change happen?

Look at latency percentiles:

| Metric | Meaning                                   |
| ------ | ----------------------------------------- |
| p50    | 50% of requests complete within this time |
| p95    | 95% of requests complete within this time |
| p99    | 99% of requests complete within this time |

Example:

```
p50 = 200 ms
p95 = 5 seconds
p99 = 9 seconds
```

This indicates that most requests are fast, but a smaller proportion are experiencing significant delays.

### **Step 2. Check the load balancer**

For AWS ALB, inspect:

- TargetResponseTime.
- HTTPCode_ELB_5XX_Count.
- HTTPCode_Target_5XX_Count.
- HealthyHostCount.
- RequestCount.

This helps identify whether the delay is occurring before requests reach the application or inside the backend.

### **Step 3. Check Kubernetes resources**

```
kubectl top pods -n production

kubectl top nodes

kubectl get hpa -n production
```

Look for:

- High CPU.
- Memory pressure.
- CPU throttling.
- Pod restarts.
- HPA not scaling.
- Insufficient replicas.

### **Step 4. Check application performance**

Use APM or distributed tracing tools such as:

- Dynatrace.
- AppDynamics.
- OpenTelemetry-based tracing.

Identify which operation is slow:

- Database query.
- External API.
- Service-to-service call.
- Application processing.
- Authentication.

### **Step 5. Check database performance**

Check:

- Slow queries.
- Database CPU.
- Database connections.
- Connection pool exhaustion.
- Locks and waits.
- Storage IOPS.

For example, an application may have healthy pods but still respond slowly because the database is taking four seconds to execute a query.

### **Step 6. Apply mitigation**

Depending on the cause:

- Increase replicas if application capacity is insufficient.
- Optimize slow database queries.
- Tune connection pools.
- Introduce caching for appropriate read-heavy workloads.
- Fix slow external API calls.
- Resolve CPU throttling.
- Roll back a problematic release.

### **Step 7. Validate recovery**

Compare p95 and p99 latency with the original baseline.

Also verify that error rates and customer-facing transactions have recovered.

**Interview answer:**

"When application latency increases, I first check the affected endpoints and compare p50, p95 and p99 latency. Then I inspect ALB response time, 5xx errors and target health. On EKS, I check CPU throttling, memory, pod restarts and HPA behaviour. I use APM or distributed tracing to identify whether the delay is coming from the application, database or an external dependency. After applying the fix, I compare latency against the baseline and validate the user-facing transaction."

**Follow-up questions:**

1. What is p95 latency?
2. What is CPU throttling in Kubernetes?
3. How do you identify slow SQL queries?
4. What is distributed tracing?
5. How can caching reduce latency?

## **Q8. Explain the complete request flow from browser to Kubernetes pod.**

Architecture + Networking

This is one of the most important architecture questions for an EKS interview.

### **Step 1. User enters the application URL**

Example:

```
https://app.example.com
```

The browser needs to resolve the domain name.

### **Step 2. Route 53 performs DNS resolution**

Route 53 resolves the domain to the configured CloudFront distribution or ALB endpoint.

### **Step 3. CloudFront and WAF**

If configured:

- CloudFront serves cached static content.
- AWS WAF inspects requests against configured security rules.
- Dynamic requests are forwarded to the origin.

### **Step 4. ALB receives the request**

The ALB:

- Terminates HTTPS using an ACM certificate.
- Evaluates listener rules.
- Selects the appropriate target group.

### **Step 5. AWS Load Balancer Controller and Ingress**

In an EKS architecture using AWS Load Balancer Controller, Kubernetes Ingress resources can be used to configure ALB routing.

For example:

```
/api/users     → User Service
/api/payments  → Payment Service
/api/orders    → Order Service
```

The controller reconciles Kubernetes resources with AWS load balancer configuration.

### **Step 6. Traffic reaches the pod**

There are two common target modes:

- **Instance target mode:** ALB sends traffic to worker nodes through NodePort, and Kubernetes networking forwards it to the pod.
- **IP target mode:** ALB registers pod IP addresses and sends traffic directly to those pod IPs.

The exact path depends on the EKS networking and load-balancer configuration.

### **Step 7. Kubernetes Service and pod**

The Kubernetes Service provides a stable endpoint for application communication. The cluster networking data plane routes traffic to a healthy pod endpoint.

The pod processes the request and returns the response.

[[EKS Best Practices — Network Design | by Bhanu Reddy | Medium](https://images.openai.com/static-rsc-4/A3aaHHiJoJkzR4X1jik857FyAwBZKiuxiPYfNuc2XLCdLWLCuYmU-oTT8cvXM1yZ8MUeQVd0WURliyzkK1ygVrDyFpBUVh2MEA58Ewto2gi7M7x4sDeID-J8IyU4WV4iKmcHoiWlkEr_P00WTPoCzKeGiPpIWDcRtNJUMUy2qxE?purpose=inline)](https://images.openai.com/static-rsc-4/A3aaHHiJoJkzR4X1jik857FyAwBZKiuxiPYfNuc2XLCdLWLCuYmU-oTT8cvXM1yZ8MUeQVd0WURliyzkK1ygVrDyFpBUVh2MEA58Ewto2gi7M7x4sDeID-J8IyU4WV4iKmcHoiWlkEr_P00WTPoCzKeGiPpIWDcRtNJUMUy2qxE?purpose=inline)

[[bhanuprathapreddy.medium.com](https://bhanuprathapreddy.medium.com/eks-best-practices-networking-d70584c05984?utm_source=chatgpt.com)](https://bhanuprathapreddy.medium.com/eks-best-practices-networking-d70584c05984?utm_source=chatgpt.com)

### **Step 8. How do you troubleshoot if the request fails?**

Follow the request path:

```
DNS
 ↓
CloudFront / WAF
 ↓
ALB
 ↓
Target Group
 ↓
Ingress
 ↓
Service / Endpoints
 ↓
Pod
 ↓
Application
```

Useful commands:

```
kubectl get ingress -A

kubectl get svc -n production

kubectl get endpoints -n production

kubectl get pods -n production -o wide

kubectl logs <pod-name> -n production
```

**Interview answer:**

"When a user accesses the application, Route 53 resolves the domain. Depending on the architecture, traffic reaches CloudFront and WAF, then the ALB. The ALB uses listener rules and target groups to route traffic. In EKS, AWS Load Balancer Controller manages the ALB integration through Ingress resources. Traffic reaches the application through either NodePort or pod IP target mode. The Kubernetes networking layer routes it to a healthy pod, which processes the request and returns the response."

**Follow-up questions:**

1. What is the AWS Load Balancer Controller?
2. What is the difference between ALB and NLB?
3. What is the difference between instance and IP target types?
4. What is an Ingress resource?
5. What happens if a Service has no endpoints?

## **Q9. How do you upgrade an EKS cluster with minimal downtime?**

EKS upgrade + production maintenance

**Scenario:** Your production EKS cluster is running Kubernetes 1.30, and you need to upgrade to a supported newer version.

The objective is to upgrade the cluster without disrupting application traffic.

### **Step 1. Review compatibility**

Before upgrading, check:

- EKS release notes.
- Kubernetes API deprecations.
- Helm chart compatibility.
- AWS Load Balancer Controller compatibility.
- VPC CNI compatibility.
- CoreDNS compatibility.
- kube-proxy compatibility.

Tools such as `kubent` or `Pluto` can help identify deprecated API usage.

### **Step 2. Check application readiness**

```
kubectl get nodes

kubectl get pods -A

kubectl get pdb -A

kubectl get hpa -A
```

Confirm:

- All critical applications are healthy.
- Replicas are distributed.
- PDBs are configured appropriately.
- There is enough spare capacity.
- Backups and recovery procedures are available.

### **Step 3. Test in a lower environment**

Perform the upgrade in development or staging first.

Test:

- Application deployment.
- Ingress.
- DNS.
- Storage.
- Autoscaling.
- Network connectivity.
- Monitoring and logging.

### **Step 4. Upgrade the EKS control plane**

Upgrade the control plane following AWS-supported version-skew rules.

Do not skip unsupported intermediate minor versions.

### **Step 5. Upgrade EKS add-ons**

Upgrade compatible versions of:

- VPC CNI.
- CoreDNS.
- kube-proxy.

Also verify controllers such as AWS Load Balancer Controller.

### **Step 6. Upgrade worker nodes**

A safe approach is to create or update a new node group with the target-compatible AMI and Kubernetes version.

Example:

```
Old node group: EKS-NodeGroup-v1
New node group: EKS-NodeGroup-v2
```

Wait until the new nodes are Ready and workloads can be scheduled.

### **Step 7. Cordon and drain old nodes**

First prevent new pods from being scheduled on an old node:

```
kubectl cordon <node-name>
```

Then drain it:

```
kubectl drain <node-name> \
  --ignore-daemonsets \
  --delete-emptydir-data
```

Drain one node at a time, respecting PDBs and graceful termination.

Do not force-delete workloads without understanding the availability impact.

### **Step 8. Validate the upgraded cluster**

```
kubectl get nodes

kubectl get pods -A

kubectl get deployments -A
```

Check:

- System pods.
- Application health.
- ALB target health.
- Application error rate.
- Latency.
- Storage and networking.

Only remove the old node group after the new environment is stable.

**Interview answer:**

"For an EKS upgrade, I first review release notes, deprecated APIs and compatibility of add-ons and controllers. I check application health, PDBs, backups and spare node capacity. I test the upgrade in staging, then upgrade the control plane and compatible add-ons. After that, I roll out a new node group, wait for the nodes to become Ready, and cordon and drain old nodes one by one. Finally, I run smoke tests and validate application availability before removing old nodes."

**Follow-up questions:**

1. What is a PDB?
2. What is the difference between cordon and drain?
3. What happens if a PDB blocks a node drain?
4. What are EKS managed add-ons?
5. How do you identify deprecated Kubernetes APIs?

## **Q10. Application returns HTTP 503 immediately after deployment. How do you troubleshoot?**

Frequently asked production incident

**Scenario:** You deploy a new version of your application to EKS. Immediately after deployment, users start receiving HTTP 503 errors.

### **Step 1. Identify where 503 is generated**

It could come from:

- ALB.
- Kubernetes Ingress.
- Service mesh.
- Application itself.

Check response headers, ALB logs, Ingress logs and application logs.

### **Step 2. Check pod status**

```
kubectl get pods -n production
```

If pods are Running but NotReady, the Service may not have usable endpoints.

### **Step 3. Check Service and endpoints**

```
kubectl get svc -n production

kubectl get endpoints -n production
```

If endpoints are empty, verify the Service selector.

Example:

```
selector:
  app: payment
```

The Deployment's pod template must have the matching label:

```
labels:
  app: payment
```

### **Step 4. Check port mapping**

Verify:

```
ports:
  - port: 80
    targetPort: 8080
```

The application must actually listen on port 8080.

### **Step 5. Check Ingress and target group**

Verify:

- Ingress rules.
- Target registration.
- ALB target type.
- Health-check path.
- Security groups.
- Health-check success codes.

### **Step 6. Check recent changes**

Look at:

- New image version.
- ConfigMap changes.
- Secret changes.
- Application port changes.
- Health endpoint changes.
- Database or other dependency failures.

If the deployment caused the issue and impact is ongoing, consider a controlled rollback.

### **Step 7. Verify recovery**

```
kubectl get pods -n production

kubectl get endpoints -n production

kubectl rollout status deployment/payment-service -n production
```

Then test the real application URL and verify the ALB target group is healthy.

**Interview answer:**

"If I receive 503 errors immediately after deployment, I first identify whether the response is coming from ALB, Ingress or the application. Then I check pod readiness, Service endpoints and selector labels. I verify port mapping, Ingress rules, target group health checks and security groups. I also review recent configuration and image changes. If the release is responsible, I perform a controlled rollback and verify recovery through the public application URL."

**Follow-up questions:**

1. What is the difference between HTTP 502 and 503?
2. Why does a Kubernetes Service have no endpoints?
3. What is a target group health check?
4. How do you roll back a deployment?
5. How do you troubleshoot CrashLoopBackOff after deployment?

## **Q11. How do you schedule production pods only on C5.xlarge EC2 instances?**

**Scenario:** Your company wants production workloads to run only on EC2 instances of type `c5.xlarge`.

You can use node labels, node affinity and taints/tolerations.

### **Step 1. Identify the required nodes**

```
kubectl get nodes -o wide
```

Check the instance type using:

```
kubectl get nodes \
  -L node.kubernetes.io/instance-type
```

### **Step 2. Label the intended nodes**

```
kubectl label nodes <node-name> \
  workload-type=production
```

Verify:

```
kubectl get nodes --show-labels
```

### **Step 3. Configure required node affinity**

Use required node affinity so production pods cannot be scheduled on nodes without the required label.

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: production-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: production-app
  template:
    metadata:
      labels:
        app: production-app
    spec:
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:
                  - key: workload-type
                    operator: In
                    values:
                      - production
      containers:
        - name: app
          image: nginx:1.27
```

### **Step 4. Add taints if nodes are dedicated**

```
kubectl taint nodes <node-name> \
  workload-type=production:NoSchedule
```

Add the matching toleration:

```
tolerations:
  - key: workload-type
    operator: Equal
    value: production
    effect: NoSchedule
```

Remember:

- Node affinity determines where the pod must run.
- Taints prevent workloads without matching tolerations from running on dedicated nodes.
- A toleration alone does not force a pod onto a node.

### **Step 5. Configure the EKS node group**

Make sure the node group or Karpenter provisioning configuration can create `c5.xlarge` instances in the required AZs.

Check:

- EC2 quotas.
- Instance availability.
- Subnet capacity.
- Required node labels and taints.

### **Step 6. Validate placement**

```
kubectl get pods -o wide
```

Verify that production pods are running on the intended nodes.

**Interview answer:**

"I would configure a dedicated EKS node group using C5.xlarge instances. I would label those nodes and use required node affinity in the production deployment. If the nodes are dedicated, I would also apply a NoSchedule taint and configure matching tolerations. Finally, I would verify pod placement and ensure the autoscaling configuration can provision the required instance type."

**Follow-up questions:**

1. What is node affinity?
2. What is the difference between nodeSelector and node affinity?
3. What is a taint and toleration?
4. What happens if no matching node is available?
5. What is the difference between preferred and required node affinity?

## **Q12. Explain GitOps, Argo CD and Kubernetes deployment strategies.**

CI/CD + GitOps + EKS

**Concept:** GitOps means Git is the source of truth for the desired state of your infrastructure and Kubernetes applications.

### **Step 1. Maintain Kubernetes manifests in Git**

Example repository:

```
application-deployment/
│
├── app/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── ingress.yaml
│
└── environments/
    ├── dev/
    ├── staging/
    └── production/
```

Helm or Kustomize can manage environment-specific configuration.

### **Step 2. CI pipeline builds the application**

A typical pipeline:

```
Developer pushes code
        |
        v
GitHub / GitLab
        |
        v
Jenkins / GitHub Actions
        |
        v
Unit Tests
        |
        v
SonarQube
        |
        v
Docker Build
        |
        v
Trivy Scan
        |
        v
Push Image to ECR
```

Use an immutable image tag or digest so the deployed artifact can be identified precisely.

### **Step 3. Update the GitOps repository**

After the image is built and scanned, CI creates a pull request to update the image reference in the GitOps repository.

Example:

```
image:
  repository: 123456789012.dkr.ecr.ap-south-1.amazonaws.com/payment
  tag: "v1.2.5"
```

Protect the production branch and require appropriate reviews.

### **Step 4. Argo CD synchronizes the cluster**

Argo CD continuously compares:

- Desired state in Git.
- Actual state in Kubernetes.

When an approved change is merged, Argo CD can synchronize the cluster to match Git.

[[Building CI/CD Pipeline with Jenkins, ArgoCD, and AWS EKS | Aman Shukla posted on the topic | LinkedIn](https://images.openai.com/static-rsc-4/5bTo4eNGKQ32_SUMMkgctNe-sRHBiLJsA3BayaxFkswz-79xlUbB-nT8s6TuWByRskC_mn89r35MPsMlZR8YvxbyrEwIracgWrA2QiKPEOYotTrB0ZKP9dcBju3hu1wS9Qhl4uxobdcGBPUetiFY6xgKlG7nKYtuS0E5PdVTczU?purpose=inline)](https://images.openai.com/static-rsc-4/5bTo4eNGKQ32_SUMMkgctNe-sRHBiLJsA3BayaxFkswz-79xlUbB-nT8s6TuWByRskC_mn89r35MPsMlZR8YvxbyrEwIracgWrA2QiKPEOYotTrB0ZKP9dcBju3hu1wS9Qhl4uxobdcGBPUetiFY6xgKlG7nKYtuS0E5PdVTczU?purpose=inline)

[[linkedin.com](https://www.linkedin.com/feed/update/urn%3Ali%3Aactivity%3A7441373856876879873/?utm_source=chatgpt.com)](https://www.linkedin.com/feed/update/urn%3Ali%3Aactivity%3A7441373856876879873/?utm_source=chatgpt.com)

### **Step 5. Understand deployment strategies**

| Strategy    | Explanation                                               | Typical use             |
| ----------- | --------------------------------------------------------- | ----------------------- |
| Rolling     | Gradually replaces old pods                               | Normal releases         |
| Recreate    | Terminates old pods before starting new ones              | Downtime acceptable     |
| Blue-Green  | Maintains old and new environments, then switches traffic | Higher-risk releases    |
| Canary      | Releases to a small portion of traffic first              | Gradual risk validation |
| A/B testing | Routes user cohorts to different versions                 | Product experimentation |

### **Step 6. Monitor the deployment**

Check:

- Pod readiness.
- Application error rate.
- Latency.
- CPU and memory.
- Business transactions.

### **Step 7. Roll back**

With GitOps, revert the approved Git change and allow Argo CD to reconcile the desired state.

For a Helm-based application, the rollback process should follow the team's release and GitOps policy rather than relying on an untracked manual cluster change.

**Interview answer:**

"In our GitOps approach, Git is the source of truth for Kubernetes manifests. CI validates the code, runs tests and security scans, builds the Docker image and pushes it to ECR. It then updates the image reference in the GitOps repository through a pull request. Argo CD continuously monitors Git and synchronizes the approved configuration with EKS. For deployment, we select rolling, blue-green or canary based on application risk, and we can roll back by reverting the Git change."

**Follow-up questions:**

1. What is the difference between CI and GitOps CD?
2. How does Argo CD detect configuration drift?
3. What is the difference between Argo CD and Jenkins?
4. How do you implement canary deployment?
5. What happens if someone manually changes a deployment in Kubernetes?

## **Q13. You have 25 microservices, but four are failing after deployment. Would you roll back all 25?**

Senior-level decision-making question

**Scenario:** You deployed a new version of 25 microservices. After deployment, four services started failing. The remaining 21 services are healthy.

**Correct approach:** Do not automatically roll back everything. First investigate dependencies and the blast radius.

### **Step 1. Identify the four failing services**

```
kubectl get deployments -n production

kubectl get pods -n production
```

Identify:

- Which services are failing?
- Are they all part of the same release?
- Are the errors related?
- Are downstream services affected?

### **Step 2. Check application dependencies**

For example:

```
Order Service
     |
     v
Payment Service
     |
     v
Notification Service
```

If the Payment Service fails, the Order Service may also experience errors.

Check:

- API contracts.
- Service-to-service dependencies.
- Event schemas.
- Database migrations.
- Shared ConfigMaps and Secrets.

### **Step 3. Decide the rollback scope**

**Case A – Four services are independent**

Roll back or fix only those four services.

This reduces the blast radius and avoids unnecessary changes to healthy services.

**Case B – Shared configuration change caused the problem**

If a shared breaking configuration or schema change affects all services, a coordinated rollback or forward-fix may be required.

**Case C – Database migration is incompatible**

A simple application rollback may not be safe if the new version changed the database schema.

Check migration compatibility and data integrity before deciding.

### **Step 4. Perform a controlled rollback**

For a standard Kubernetes Deployment:

```
kubectl rollout history deployment/payment-service \
  -n production
```

Rollback:

```
kubectl rollout undo deployment/payment-service \
  -n production
```

For a GitOps environment, revert the corresponding Git change and let Argo CD reconcile.

### **Step 5. Validate business functionality**

Do not just check whether the pods are Running.

Test:

- Order creation.
- Payment processing.
- Inventory updates.
- Notifications.
- Relevant end-to-end flows.

### **Step 6. Document the incident**

Record:

- Root cause.
- Impact.
- Affected services.
- Rollback decision.
- Recovery time.
- Preventive actions.

**Interview answer:**

"I would not roll back all 25 microservices immediately. First, I would identify the four failing services and check their dependencies, API contracts, shared configuration and database changes. If they are independent, I would perform a targeted rollback to reduce the blast radius. If a shared breaking change affects the entire application, I would consider a coordinated rollback or forward-fix. Finally, I would validate end-to-end business flows and document the RCA."

**Follow-up questions:**

1. What is blast radius?
2. What is a forward-fix?
3. What is backward-compatible database migration?
4. How do you roll back using Argo CD?
5. How do you prevent one microservice failure from affecting others?

## **Q14. How do you implement multi-cluster security and namespace network isolation?**

EKS Security + Kubernetes RBAC

**Scenario:** Your company has multiple EKS clusters for development, staging and production. Different teams access these clusters, and applications should communicate only with approved services.

### **Step 1. Centralize user access**

Use AWS IAM Identity Center or federated identity for workforce access.

Avoid distributing permanent IAM access keys to developers.

### **Step 2. Configure EKS access and Kubernetes RBAC**

Use EKS Access Entries to associate AWS identities with Kubernetes access.

Use Kubernetes RBAC to control:

- Which namespaces a user can access.
- Which resources they can view.
- Which resources they can create or modify.

Example read-only Role:

```
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: production
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
```

Create a RoleBinding to associate the Role with an authorized user or group.

### **Step 3. Secure workload identity**

For applications that need AWS access, use:

- EKS Pod Identity, or
- IRSA.

For example, a pod that needs to read from S3 should receive only the required S3 permissions through its workload identity.

### **Step 4. Enforce Kubernetes security policies**

Use tools such as:

- Kyverno.
- OPA Gatekeeper.

Enforce policies such as:

- Containers must not run as root.
- Resource requests and limits must be defined.
- Only approved image registries are permitted.
- Privileged containers are restricted.

### **Step 5. Implement namespace isolation**

Apply default-deny NetworkPolicies and explicitly allow required traffic.

Example:

```
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: production
spec:
  podSelector: {}
  policyTypes:
    - Ingress
```

This denies ingress traffic to selected pods, subject to the cluster network plugin's NetworkPolicy support.

Create additional allow policies for required application and DNS communication.

### **Step 6. Centralize monitoring and auditing**

Monitor:

- Kubernetes audit logs.
- EKS control plane logs.
- AWS CloudTrail.
- Application logs.
- Network traffic.
- Security alerts.

### **Step 7. Validate isolation**

Test both permitted and denied communication paths.

For example:

- Frontend can access Payment Service.
- Development namespace cannot access production database.
- Unauthorized users cannot modify production deployments.

**Interview answer:**

"For multi-cluster security, I centralize user identity through IAM Identity Center or federated access and use EKS Access Entries with Kubernetes RBAC for least-privilege permissions. For workloads, I use IRSA or EKS Pod Identity instead of static credentials. I also enforce container security standards using Kyverno or OPA Gatekeeper, and configure default-deny NetworkPolicies with explicit allow rules. Finally, I centralize audit logs and regularly test access isolation."

**Follow-up questions:**

1. What is the difference between IAM and Kubernetes RBAC?
2. What is IRSA?
3. What is EKS Pod Identity?
4. What is a default-deny NetworkPolicy?
5. How do you prevent development pods from accessing production services?

# **Part 2 – Quick revision sheet**

These are the commands you should be comfortable using in an EKS interview.

| Task                | Command                                                           |
| ------------------- | ----------------------------------------------------------------- |
| Check pods          | `kubectl get pods -A`                                             |
| Check nodes         | `kubectl get nodes -o wide`                                       |
| Describe pod        | `kubectl describe pod <pod> -n <ns>`                              |
| Current logs        | `kubectl logs <pod> -n <ns>`                                      |
| Previous logs       | `kubectl logs <pod> -n <ns> --previous`                           |
| Pod resource usage  | `kubectl top pods -A`                                             |
| Node resource usage | `kubectl top nodes`                                               |
| Check deployments   | `kubectl get deployments -A`                                      |
| Check services      | `kubectl get svc -A`                                              |
| Check endpoints     | `kubectl get endpoints -A`                                        |
| Check ingress       | `kubectl get ingress -A`                                          |
| Check events        | `kubectl get events -n <ns> --sort-by=.lastTimestamp`             |
| Check HPA           | `kubectl get hpa -A`                                              |
| Check PDB           | `kubectl get pdb -A`                                              |
| Check rollout       | `kubectl rollout status deployment/<name> -n <ns>`                |
| Rollback            | `kubectl rollout undo deployment/<name> -n <ns>`                  |
| Cordon node         | `kubectl cordon <node>`                                           |
| Drain node          | `kubectl drain <node> --ignore-daemonsets --delete-emptydir-data` |

## **Test yourself – Senior DevOps/SRE interview**

Try answering these without looking at the notes.

**Interview practice**

0/5 answers revealed

**1. Your pod is Running but NotReady. What will you check first?**

Reveal answer

**2. Five replicas are configured, but only three are running. What is your approach?**

Reveal answer

**3. Your application suddenly starts returning 503 after deployment. What do you do?**

Reveal answer

**4. A pod is OOMKilled repeatedly. Do you immediately increase memory?**

Reveal answer

**5. Four microservices fail out of 25. Do you roll back all services?**

Reveal answer

Reset practice

**Part 2 completed:** Kubernetes architecture, EKS troubleshooting, scheduling, deployment strategies and security.

Next in your PDF is **Part 3 – Docker & Containerization**, including Dockerfile types, containerizing applications, Node.js Dockerfiles, multi-stage builds, image optimization and Docker best practices.