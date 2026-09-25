Sure — here is a **plain copyable format** you can paste into Notes, Word, or your interview preparation document.

```
PRODUCTION DEVOPS INCIDENT BANK

For every incident, prepare the answer using:

Issue
Detection
Impact
Investigation
Root Cause
Immediate Fix
Permanent Fix
Monitoring / Prevention

1. 503 ERROR

Issue:
Production API suddenly started returning HTTP 503 errors for a large number of requests.

Detection:
Monitoring/alerting showed a sudden increase in 5xx errors.

Impact:
Users were unable to access the application or specific APIs.

Investigation:
- Check load balancer/Ingress health.
- Check Pod status.
- Check application logs.
- Check readiness probes.
- Check Service endpoints.
- Check recent infrastructure/application changes.

Root Cause:
Backend Pods became unavailable or unhealthy.

Immediate Fix:
Restore healthy Pods and remove unhealthy instances from traffic.

Permanent Fix:
Fix the underlying application/infrastructure issue and improve health checks and alerting.

Monitoring/Prevention:
Monitor 5xx rate, Pod availability, readiness status, and load balancer target health.

2. HIGH CPU

Issue:
CPU utilization suddenly increased to 95-100% on multiple production Pods/nodes.

Detection:
CPU alert triggered.

Impact:
Application latency increased and requests started timing out.

Investigation:
- Check CPU metrics.
- Identify affected Pods/nodes.
- Check recent traffic increase.
- Check application logs.
- Check running processes.
- Check HPA behavior.

Root Cause:
Unexpected traffic, CPU-intensive workload, batch job, or inefficient application process.

Immediate Fix:
Scale the application or remove the unhealthy workload if required.

Permanent Fix:
Fix the underlying workload and tune resource requests/limits and autoscaling.

Monitoring/Prevention:
CPU alerts, HPA monitoring, capacity planning, and performance monitoring.

3. HIGH MEMORY / OOMKILLED

Issue:
Memory utilization continuously increased and containers were OOMKilled.

Detection:
Memory alerts and Kubernetes events showed OOMKilled containers.

Impact:
Pods restarted and application availability was affected.

Investigation:
- Check Pod memory usage.
- Check Pod restart count.
- Check kubectl describe pod.
- Check application logs.
- Compare memory usage over time.
- Check recent application changes.

Root Cause:
Memory leak or insufficient memory allocation.

Immediate Fix:
Restart/replace affected Pods and scale if required.

Permanent Fix:
Fix the memory leak or correctly size resource requests and limits.

Monitoring/Prevention:
Memory utilization alerts, OOMKilled alerts, and application memory monitoring.

4. DISK FULL

Issue:
Production node disk utilization unexpectedly reached 100%.

Detection:
Disk usage alert triggered.

Impact:
Applications could not write files/logs and some Pods became unhealthy.

Investigation:
- Check df -h.
- Identify filesystem consuming space.
- Check logs.
- Check container runtime storage.
- Check temporary files.
- Check large files/directories.

Root Cause:
Unexpected log growth, container images, temporary files, or application-generated files.

Immediate Fix:
Free safe disk space and restore application functionality.

Permanent Fix:
Fix log rotation/storage cleanup and increase capacity if required.

Monitoring/Prevention:
Disk utilization alerts and automated cleanup/retention policies.

5. POD CRASHLOOPBACKOFF

Issue:
Multiple production Pods unexpectedly entered CrashLoopBackOff.

Detection:
Kubernetes monitoring showed increasing restart counts.

Impact:
Application availability was partially affected.

Investigation:
- kubectl get pods
- kubectl describe pod
- kubectl logs
- kubectl logs --previous
- Check Kubernetes events.
- Check application startup logs.

Root Cause:
Application startup failure, dependency failure, configuration issue, or resource problem.

Immediate Fix:
Restore healthy Pods and resolve the immediate dependency/configuration problem.

Permanent Fix:
Fix the application or infrastructure issue.

Monitoring/Prevention:
Pod restart alerts and application startup monitoring.

6. POD EVICTION

Issue:
Critical Pods were unexpectedly evicted.

Detection:
Kubernetes events showed Pod eviction.

Impact:
Application capacity decreased and latency increased.

Investigation:
- Check kubectl get events.
- Check node status.
- Check node memory.
- Check node disk.
- Check DiskPressure/MemoryPressure.
- Identify other Pods consuming resources.

Root Cause:
Node resource pressure.

Immediate Fix:
Restore node capacity and allow workloads to reschedule.

Permanent Fix:
Right-size workloads, increase cluster capacity, and improve autoscaling.

Monitoring/Prevention:
Node resource monitoring and alerts for memory/disk pressure.

7. NODE NOTREADY

Issue:
A production Kubernetes worker node suddenly became NotReady.

Detection:
Node health alert triggered.

Impact:
Pods running on the node became unavailable or were rescheduled.

Investigation:
- kubectl get nodes
- kubectl describe node
- Check kubelet.
- Check node CPU/memory/disk.
- Check network connectivity.
- Check container runtime.
- Check cloud VM health.

Root Cause:
Node infrastructure, kubelet, runtime, network, or cloud infrastructure failure.

Immediate Fix:
Restore or replace the unhealthy node and reschedule workloads.

Permanent Fix:
Improve node health monitoring and cluster capacity/redundancy.

Monitoring/Prevention:
Node health alerts and sufficient cluster capacity.

8. HIGH API LATENCY

Issue:
Application remained available, but API response time increased from 200 ms to several seconds.

Detection:
Latency monitoring showed a sudden increase.

Impact:
Users experienced slow application response and timeouts.

Investigation:
- Check application latency.
- Check CPU/memory.
- Check database latency.
- Check external API latency.
- Check network latency.
- Check recent traffic.

Root Cause:
Slow database, downstream API, network issue, or application performance problem.

Immediate Fix:
Reduce load, scale the service, or mitigate the slow dependency.

Permanent Fix:
Optimize the bottleneck and improve timeout/circuit-breaker behavior.

Monitoring/Prevention:
Latency monitoring and dependency monitoring.

9. HTTP 502

Issue:
Users started receiving HTTP 502 Bad Gateway errors.

Detection:
Load balancer/Ingress monitoring showed an increase in 502 responses.

Impact:
Requests failed intermittently or completely.

Investigation:
- Check Load Balancer/Ingress.
- Check backend health.
- Check Service endpoints.
- Check Pod status.
- Check application port.
- Check application logs.

Root Cause:
Backend unavailable, connection failure, or unhealthy target.

Immediate Fix:
Restore healthy backend targets.

Permanent Fix:
Fix the underlying backend/network/health-check problem.

Monitoring/Prevention:
Monitor backend health, 502 rate, and application availability.

10. HTTP 504

Issue:
Production APIs started returning HTTP 504 Gateway Timeout.

Detection:
Gateway timeout alert triggered.

Impact:
Requests took too long and eventually failed.

Investigation:
- Check application response time.
- Check database latency.
- Check downstream services.
- Check network.
- Check load balancer timeout.
- Check application logs.

Root Cause:
Backend request processing exceeded configured timeout.

Immediate Fix:
Restore the slow dependency/application if possible.

Permanent Fix:
Optimize the slow operation and correctly configure timeout values.

Monitoring/Prevention:
Monitor latency and dependency response time.

11. DATABASE CONNECTION EXHAUSTION

Issue:
Database connections unexpectedly reached the configured maximum.

Detection:
Database monitoring showed connection count near maximum.

Impact:
New application requests failed with connection timeout/errors.

Investigation:
- Check active DB connections.
- Check application connection pool.
- Check long-running queries.
- Check application logs.
- Check recent deployments.
- Check database CPU/memory.

Root Cause:
Connection leak, slow queries, connection pool misconfiguration, or traffic increase.

Immediate Fix:
Restore available connections and stabilize application traffic.

Permanent Fix:
Fix connection handling and tune connection-pool settings.

Monitoring/Prevention:
Monitor DB connection utilization and alert before reaching limits.

12. DNS FAILURE

Issue:
Production services suddenly became unable to resolve internal/external hostnames.

Detection:
Applications started reporting DNS timeout/resolution errors.

Impact:
Service-to-service communication failed.

Investigation:
- Check CoreDNS.
- Check DNS resolution from Pods.
- Check DNS service.
- Check network connectivity.
- Check DNS upstream dependency.

Root Cause:
CoreDNS issue, upstream DNS failure, network issue, or excessive DNS traffic.

Immediate Fix:
Restore DNS service/connectivity.

Permanent Fix:
Fix DNS infrastructure and improve capacity/redundancy.

Monitoring/Prevention:
Monitor DNS latency, failures, and CoreDNS health.

13. CERTIFICATE EXPIRY

Issue:
Production API suddenly started failing TLS connections.

Detection:
Users/services reported SSL/TLS errors.

Impact:
HTTPS requests failed.

Investigation:
- Check certificate expiration.
- Check certificate chain.
- Check Ingress/Load Balancer certificate.
- Check certificate management system.

Root Cause:
Certificate expired or renewal failed.

Immediate Fix:
Renew and deploy the correct certificate.

Permanent Fix:
Automate certificate renewal.

Monitoring/Prevention:
Certificate expiry alerts well before expiration.

14. HPA SCALING ISSUE

Issue:
HPA unexpectedly scaled the application from 10 Pods to 50+ Pods while latency continued increasing.

Detection:
HPA and workload monitoring showed abnormal scaling.

Impact:
Cluster capacity was consumed and application performance degraded.

Investigation:
- Check HPA configuration.
- Check CPU/memory metrics.
- Check custom metrics.
- Check cluster capacity.
- Check pending Pods.
- Check traffic levels.

Root Cause:
Incorrect scaling signal, traffic spike, metrics issue, or insufficient cluster capacity.

Immediate Fix:
Stabilize workload and provide sufficient capacity.

Permanent Fix:
Tune HPA and cluster autoscaling.

Monitoring/Prevention:
Monitor HPA behavior, Pending Pods, and cluster capacity.

15. IMAGE PULL FAILURE

Issue:
New Pods suddenly failed with ImagePullBackOff.

Detection:
Kubernetes events showed image pull errors.

Impact:
New application Pods could not start.

Investigation:
- Check Pod events.
- Check image name/tag.
- Check container registry.
- Check node network.
- Check registry authentication.
- Check registry availability.

Root Cause:
Registry outage, network issue, authentication problem, or unavailable image.

Immediate Fix:
Restore image availability/connectivity.

Permanent Fix:
Improve registry reliability and image management.

Monitoring/Prevention:
Monitor registry availability and image-pull failures.

16. NETWORK CONNECTIVITY FAILURE

Issue:
Application suddenly lost connectivity to a database or downstream service.

Detection:
Application logs showed connection timeout/refused errors.

Impact:
Application requests failed or became slow.

Investigation:
- Test connectivity.
- Check DNS.
- Check network policies.
- Check security groups/firewalls.
- Check routes.
- Check node/CNI health.

Root Cause:
Network routing, firewall, security policy, CNI, or external network issue.

Immediate Fix:
Restore network connectivity.

Permanent Fix:
Correct network configuration and improve monitoring.

Monitoring/Prevention:
Network latency and connectivity monitoring.

17. QUEUE BACKLOG

Issue:
Message queue depth unexpectedly increased from hundreds to millions.

Detection:
Queue monitoring showed rapidly increasing backlog.

Impact:
Message processing was delayed significantly.

Investigation:
- Check producer rate.
- Check consumer rate.
- Check consumer Pods.
- Check consumer CPU/memory.
- Check downstream dependencies.
- Check consumer errors.

Root Cause:
Consumer slowdown, consumer failure, traffic spike, or downstream dependency issue.

Immediate Fix:
Restore consumers and scale them if appropriate.

Permanent Fix:
Fix consumer bottleneck and tune autoscaling.

Monitoring/Prevention:
Monitor queue depth, processing rate, and consumer health.

18. EXTERNAL DEPENDENCY FAILURE

Issue:
Application was healthy, but a critical third-party API became unavailable.

Detection:
Application error rate increased and downstream API latency/errors increased.

Impact:
Specific application functionality became unavailable.

Investigation:
- Check application health.
- Check external API latency.
- Check timeout/error rate.
- Check network connectivity.
- Check provider status if available.

Root Cause:
Third-party service outage or degradation.

Immediate Fix:
Use fallback behavior, retry/circuit breaker, or temporarily disable affected functionality where appropriate.

Permanent Fix:
Improve resilience and dependency handling.

Monitoring/Prevention:
Monitor external dependency health and latency.

GENERAL P1 TROUBLESHOOTING FORMAT

1. What happened?
2. What was the business impact?
3. How was the issue detected?
4. What did I check first?
5. What changed recently?
6. Which component was affected?
7. What evidence did logs/metrics show?
8. What was the root cause?
9. What immediate action did I take?
10. How did I verify recovery?
11. What was the permanent fix?
12. What did we do to prevent recurrence?

IMPORTANT INTERVIEW FORMULA

Impact
    ↓
Detection
    ↓
Monitoring
    ↓
Recent Changes
    ↓
Isolate the Layer
    ↓
Logs + Metrics + Events
    ↓
Root Cause
    ↓
Mitigation
    ↓
Verify Recovery
    ↓
RCA
    ↓
Prevention

KUBERNETES TROUBLESHOOTING COMMANDS

kubectl get pods -A
kubectl get nodes
kubectl get svc
kubectl get endpoints
kubectl get events -A
kubectl get hpa
kubectl describe pod <pod-name>
kubectl describe node <node-name>
kubectl logs <pod-name>
kubectl logs <pod-name> --previous
kubectl top pods
kubectl top nodes
kubectl rollout status deployment/<deployment-name>

LINUX TROUBLESHOOTING COMMANDS

top
free -m
df -h
du -sh /*
ps aux --sort=-%cpu
ps aux --sort=-%mem
uptime
ss -tulpn
curl
nslookup
dig

KEY INTERVIEW PRINCIPLE

Do not say:

"I checked everything and restarted the Pod."

Instead say:

"The alert showed increased 5xx errors, so I first checked whether the issue was application-wide or isolated to specific Pods. I compared healthy and unhealthy instances, checked metrics and logs, and then traced the request path to identify the failing component. After confirming the root cause, I applied the safest mitigation to restore service and monitored the system to verify recovery. After the incident, we performed RCA and implemented preventive measures."
```