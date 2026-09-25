UNEXPECTED REAL-WORLD DEVOPS / SRE PRODUCTION INCIDENTS

ASSUMPTION:
- CI/CD pipeline was successful.
- Deployment was successful.
- Kubernetes manifests were valid.
- No obvious manual mistake was made.
- Incident happened because of runtime, infrastructure, traffic, dependency, or capacity behavior.


1. KUBERNETES NODE SUDDENLY BECOMES NOTREADY

Issue:
A production Kubernetes worker node suddenly changed from Ready to NotReady even though no deployment was happening.

Detection:
Node health monitoring generated an alert.

Impact:
Pods running on the affected node became unavailable or were rescheduled.

Investigation:
- Check kubectl get nodes.
- Check kubectl describe node.
- Check which Pods were running on the node.
- Check node CPU and memory.
- Check disk pressure.
- Check kubelet status.
- Check container runtime.
- Check node network connectivity.
- Check cloud VM health.

Possible Root Cause:
Kubelet failure, node OS issue, network failure, disk problem, cloud VM issue, or infrastructure degradation.

Immediate Fix:
Move workloads to healthy nodes or replace/recover the unhealthy node.

Permanent Fix:
Investigate the node failure and improve node redundancy and health monitoring.

Prevention:
Node health monitoring, multiple worker nodes, proper capacity planning, and automatic node replacement.


2. NODE MEMORY PRESSURE CAUSES POD EVICTION

Issue:
Several production Pods were unexpectedly evicted even though there was no deployment.

Detection:
Kubernetes events showed Pod eviction.

Impact:
Application capacity decreased and latency increased.

Investigation:
- Check kubectl get events.
- Check node memory.
- Check node conditions.
- Check which workloads consumed memory.
- Check Pod memory usage.
- Check for unexpected workload growth.

Possible Root Cause:
A workload unexpectedly consumed more memory than normal, causing node-level memory pressure.

Immediate Fix:
Restore cluster capacity and allow critical workloads to reschedule.

Permanent Fix:
Identify the workload causing abnormal memory consumption and correct resource sizing/capacity.

Prevention:
Node memory monitoring, workload memory monitoring, alerts, and sufficient cluster capacity.


3. NODE DISK PRESSURE

Issue:
A production Kubernetes node unexpectedly entered DiskPressure state.

Detection:
Node monitoring showed DiskPressure=True.

Impact:
Pods were evicted or new Pods could not be scheduled properly.

Investigation:
- Check node conditions.
- Check filesystem usage.
- Check container runtime storage.
- Check container logs.
- Check image storage.
- Check temporary files.

Possible Root Cause:
Unexpected growth of container logs, images, temporary files, or application-generated data.

Immediate Fix:
Free safe disk space and restore node health.

Permanent Fix:
Fix the underlying storage growth and configure appropriate cleanup/retention.

Prevention:
Disk monitoring and alerts before reaching critical utilization.


4. COREDNS SUDDENLY BECOMES UNHEALTHY

Issue:
Production applications suddenly started experiencing DNS resolution failures even though all application Pods were healthy.

Detection:
Application logs showed DNS timeout or hostname resolution errors.

Impact:
Services could not communicate with internal or external dependencies.

Investigation:
- Check CoreDNS Pods.
- Check CoreDNS logs.
- Test DNS resolution from a Pod.
- Check DNS latency.
- Check node networking.
- Check DNS upstream servers.

Possible Root Cause:
CoreDNS overload, DNS infrastructure issue, upstream DNS failure, or unexpected DNS query volume.

Immediate Fix:
Restore DNS capacity/availability.

Permanent Fix:
Address the DNS bottleneck and improve DNS redundancy.

Prevention:
Monitor CoreDNS health, DNS latency, query failures, and resource usage.


5. EXTERNAL API SUDDENLY BECOMES SLOW

Issue:
Our application was healthy, but a third-party API suddenly increased its response time from 200 ms to 10 seconds.

Detection:
Application latency and downstream dependency monitoring showed increased latency.

Impact:
Application requests became slow and eventually started timing out.

Investigation:
- Check application latency.
- Check external API latency.
- Check timeout errors.
- Check connection pools.
- Check application CPU/memory.
- Compare healthy requests with failed requests.

Possible Root Cause:
Third-party service degradation.

Immediate Fix:
Scale application capacity if required and activate fallback/circuit-breaker behavior if available.

Permanent Fix:
Improve resilience against slow dependencies.

Prevention:
Dependency latency monitoring, timeout configuration, circuit breakers, retries with backoff, and fallback mechanisms.


6. DATABASE SUDDENLY BECOMES SLOW

Issue:
Application suddenly became slow without any deployment.

Detection:
API latency alert triggered.

Impact:
Users experienced slow responses and some requests timed out.

Investigation:
- Check application latency.
- Check database CPU.
- Check database connections.
- Check slow queries.
- Check database locks.
- Check storage latency.
- Check query execution time.

Possible Root Cause:
Database resource pressure, lock contention, slow query, storage degradation, or database maintenance/failover.

Immediate Fix:
Reduce database load and restore normal database performance.

Permanent Fix:
Optimize queries, address resource bottlenecks, or tune database capacity.

Prevention:
Database performance monitoring, slow-query monitoring, connection monitoring, and capacity planning.


7. DATABASE CONNECTIONS SUDDENLY EXHAUSTED

Issue:
Database connections unexpectedly reached the configured maximum.

Detection:
Database monitoring showed connection count reaching the limit.

Impact:
New application requests failed with connection timeout errors.

Investigation:
- Check active connections.
- Check connection age.
- Check application connection pool.
- Check long-running queries.
- Check database CPU.
- Check traffic.
- Compare healthy and unhealthy application instances.

Possible Root Cause:
Unexpected traffic, long-running transactions, connection leak, or database performance degradation.

Immediate Fix:
Restore available database connections and stabilize application traffic.

Permanent Fix:
Fix connection handling and tune database/application connection pools.

Prevention:
Connection utilization monitoring and early warning alerts.


8. SUDDEN TRAFFIC SPIKE

Issue:
Production traffic unexpectedly increased by 10x without a planned release.

Detection:
Load balancer and application metrics showed abnormal traffic.

Impact:
CPU increased, latency increased, and Pods started scaling.

Investigation:
- Check request rate.
- Check source traffic.
- Check API endpoints receiving traffic.
- Check HPA.
- Check cluster capacity.
- Check database load.

Possible Root Cause:
Viral traffic, customer activity, unexpected external integration, bot traffic, or business event.

Immediate Fix:
Scale the application and cluster capacity.

Permanent Fix:
Improve autoscaling and capacity planning.

Prevention:
Traffic anomaly detection, autoscaling, rate limiting, caching, and capacity planning.


9. HPA SCALES BUT CLUSTER CANNOT PROVIDE CAPACITY

Issue:
Application traffic increased and HPA correctly increased the desired Pod count, but many new Pods remained Pending.

Detection:
HPA showed increased replicas while Pods remained Pending.

Impact:
Existing Pods became overloaded and application latency increased.

Investigation:
- Check HPA.
- Check Pending Pods.
- Check node capacity.
- Check cluster autoscaler.
- Check cloud provider quotas.
- Check CPU/memory availability.

Possible Root Cause:
Cluster had insufficient capacity or node autoscaling could not provision additional nodes.

Immediate Fix:
Increase available cluster capacity.

Permanent Fix:
Fix autoscaling/capacity configuration and account for cloud quotas.

Prevention:
Monitor Pending Pods, cluster capacity, autoscaler health, and cloud quotas.


10. CONTAINER REGISTRY BECOMES UNAVAILABLE

Issue:
Existing application Pods continued running, but newly created Pods suddenly failed to pull images.

Detection:
New Pods showed ImagePullBackOff.

Impact:
Replacement Pods could not start.

Investigation:
- Check Pod events.
- Check registry availability.
- Check DNS.
- Check node connectivity.
- Check registry authentication.
- Check image availability.

Possible Root Cause:
Container registry outage, network issue, or registry throttling.

Immediate Fix:
Restore registry connectivity or use an available cached image where operationally safe.

Permanent Fix:
Improve registry reliability and disaster-recovery strategy.

Prevention:
Registry monitoring, image caching/mirroring, and resilient deployment architecture.


11. CLOUD LOAD BALANCER DEGRADATION

Issue:
Kubernetes Pods were healthy, but production traffic suddenly started receiving 502/503 errors.

Detection:
Load balancer monitoring showed increased backend errors.

Impact:
Users experienced intermittent application failures.

Investigation:
- Check Kubernetes Pods.
- Check Service endpoints.
- Check Load Balancer target health.
- Check network connectivity.
- Check cloud provider health.
- Compare affected and unaffected zones.

Possible Root Cause:
Cloud load balancer degradation or infrastructure/network issue.

Immediate Fix:
Route traffic through healthy infrastructure where possible.

Permanent Fix:
Improve redundancy and investigate the cloud infrastructure issue.

Prevention:
Multi-zone architecture and load balancer monitoring.


12. AVAILABILITY ZONE FAILURE

Issue:
A complete availability zone unexpectedly experienced infrastructure problems.

Detection:
Multiple services in the same zone started failing simultaneously.

Impact:
Some application capacity became unavailable.

Investigation:
- Check affected nodes.
- Check Pods by availability zone.
- Check load balancer targets.
- Check database availability.
- Check cloud provider status.
- Compare other availability zones.

Possible Root Cause:
Cloud infrastructure failure in one availability zone.

Immediate Fix:
Shift workloads/traffic to healthy availability zones.

Permanent Fix:
Ensure proper multi-AZ architecture.

Prevention:
Multi-AZ deployment, topology spread, redundancy, and failure testing.


13. NETWORK PACKET LOSS

Issue:
Application remained available but experienced intermittent connection failures and high latency.

Detection:
Network monitoring showed packet loss and increased latency.

Impact:
Requests intermittently failed or became slow.

Investigation:
- Check application latency.
- Check node-to-node communication.
- Check Pod-to-Pod communication.
- Check network metrics.
- Check CNI health.
- Check cloud networking.

Possible Root Cause:
Network degradation, CNI issue, cloud networking issue, or packet loss.

Immediate Fix:
Move workloads away from affected infrastructure if possible.

Permanent Fix:
Resolve network infrastructure issue.

Prevention:
Network monitoring, latency monitoring, and redundancy.


14. CERTIFICATE RENEWAL AUTOMATION FAILS

Issue:
Certificate renewal normally happens automatically, but renewal unexpectedly fails.

Detection:
Certificate monitoring showed approaching expiration.

Impact:
HTTPS traffic may fail once the certificate expires.

Investigation:
- Check certificate management system.
- Check renewal logs.
- Check DNS validation.
- Check ACME/provider connectivity.
- Check certificate deployment status.

Possible Root Cause:
Certificate provider issue, DNS validation failure, rate limit, or automation failure.

Immediate Fix:
Renew and deploy certificate.

Permanent Fix:
Fix certificate automation.

Prevention:
Certificate expiry alerts and renewal testing.


15. MEMORY LEAK APPEARS ONLY AFTER MANY HOURS

Issue:
Application starts normally but memory usage continuously increases over several hours.

Detection:
Long-term memory monitoring shows a steady upward trend.

Impact:
Pods eventually reach memory limits and are OOMKilled.

Investigation:
- Compare memory usage with Pod age.
- Check restart history.
- Check traffic volume.
- Compare different application versions.
- Check application memory metrics.

Possible Root Cause:
Application memory leak.

Immediate Fix:
Restart affected Pods or temporarily increase capacity.

Permanent Fix:
Fix the application memory leak.

Prevention:
Memory trend monitoring and long-running performance testing.


16. SLOW MEMORY LEAK ON ONE NODE

Issue:
Only workloads running on one node experience increasing memory pressure.

Detection:
One node's memory usage continuously increases while other nodes remain normal.

Impact:
Pods on that node become unstable or are evicted.

Investigation:
- Compare nodes.
- Identify workloads on the affected node.
- Check container memory usage.
- Check node processes.
- Check kubelet/runtime health.

Possible Root Cause:
Node-level process or runtime issue.

Immediate Fix:
Cordon/drain or replace the unhealthy node according to the incident procedure.

Permanent Fix:
Investigate node-level issue.

Prevention:
Node-level resource monitoring.


17. QUEUE BACKLOG SUDDENLY EXPLODES

Issue:
Message queue depth suddenly increases from thousands to millions.

Detection:
Queue monitoring shows backlog growing rapidly.

Impact:
Business processing becomes delayed.

Investigation:
- Check producer rate.
- Check consumer rate.
- Check consumer Pods.
- Check consumer errors.
- Check downstream database/API.
- Check consumer latency.

Possible Root Cause:
Consumer slowdown, downstream dependency degradation, traffic spike, or consumer infrastructure issue.

Immediate Fix:
Restore consumers and scale them where appropriate.

Permanent Fix:
Remove the processing bottleneck.

Prevention:
Queue-depth alerts, consumer autoscaling, and dependency monitoring.


18. KUBERNETES CONTROL PLANE BECOMES SLOW

Issue:
Applications are still running, but Kubernetes operations such as get/list/watch become slow.

Detection:
Kubernetes API latency increases.

Impact:
Deployments, scaling, and controller operations become delayed.

Investigation:
- Check Kubernetes API latency.
- Check control-plane health.
- Check API request volume.
- Check controller/operator activity.
- Check etcd health where accessible.

Possible Root Cause:
Control-plane resource pressure, excessive API requests, controller issue, or etcd performance degradation.

Immediate Fix:
Reduce unnecessary API load and restore control-plane health.

Permanent Fix:
Identify the source of excessive load and improve control-plane capacity/configuration.

Prevention:
API server monitoring and control-plane resource monitoring.


19. CLOUD QUOTA EXHAUSTION

Issue:
Application suddenly cannot scale even though autoscaling is working correctly.

Detection:
Cluster autoscaler reports that new cloud resources cannot be provisioned.

Impact:
Pods remain Pending and application capacity is insufficient.

Investigation:
- Check Pending Pods.
- Check autoscaler logs.
- Check cloud provider quota.
- Check instance availability.
- Check subnet/IP capacity.

Possible Root Cause:
Cloud resource quota exhausted.

Immediate Fix:
Use available capacity or request/increase quota.

Permanent Fix:
Capacity and quota planning.

Prevention:
Monitor quotas and set alerts before reaching limits.


20. SUBNET IP EXHAUSTION

Issue:
New Kubernetes Pods suddenly cannot obtain IP addresses.

Detection:
Pods remain Pending or networking events indicate IP allocation failure.

Impact:
Application cannot scale during traffic increase.

Investigation:
- Check available subnet IPs.
- Check node/pod networking.
- Check CNI.
- Check subnet capacity.
- Check IP allocation metrics.

Possible Root Cause:
Subnet has insufficient available IP addresses.

Immediate Fix:
Move workloads to available capacity or expand networking capacity where supported.

Permanent Fix:
Increase subnet/IP capacity and improve cluster networking design.

Prevention:
Monitor available IP addresses and forecast cluster growth.


21. TIME SYNCHRONIZATION ISSUE

Issue:
Some production nodes suddenly have incorrect system time.

Detection:
Authentication, TLS, or distributed-system errors appear on only some nodes.

Impact:
Requests fail intermittently.

Investigation:
- Compare system time across nodes.
- Check NTP/time synchronization.
- Check affected workloads.
- Check authentication/TLS logs.

Possible Root Cause:
Node time synchronization failure.

Immediate Fix:
Restore time synchronization.

Permanent Fix:
Fix node time configuration and monitoring.

Prevention:
Monitor clock drift.


22. FILE DESCRIPTOR EXHAUSTION

Issue:
Application suddenly starts failing to open new connections/files even though CPU and memory are normal.

Detection:
Application logs show errors such as "too many open files."

Impact:
Requests fail and application components become unhealthy.

Investigation:
- Check open file descriptors.
- Check process limits.
- Check application connections.
- Check socket usage.
- Check whether descriptors are being released.

Possible Root Cause:
Application/resource leak or unusually high connection count.

Immediate Fix:
Restart affected workload if necessary to restore service.

Permanent Fix:
Fix resource leak and tune limits appropriately.

Prevention:
Monitor file descriptors and connection counts.


23. EPHEMERAL STORAGE EXHAUSTION

Issue:
Pod unexpectedly fails because its ephemeral storage is exhausted.

Detection:
Kubernetes reports ephemeral-storage pressure.

Impact:
Pod may be evicted or application writes may fail.

Investigation:
- Check Pod ephemeral storage.
- Check temporary files.
- Check application logs.
- Check container writable layer.
- Check node storage.

Possible Root Cause:
Application generating unexpected temporary data or logs.

Immediate Fix:
Restore storage availability.

Permanent Fix:
Control temporary data and storage usage.

Prevention:
Monitor ephemeral storage and configure appropriate requests/limits.


24. DOWNSTREAM SERVICE RATE LIMITING

Issue:
Application suddenly starts receiving HTTP 429 responses from a downstream API.

Detection:
Application error monitoring shows increased 429 responses.

Impact:
Some production requests fail or are delayed.

Investigation:
- Check downstream response codes.
- Check request rate.
- Check API quota.
- Check retry behavior.
- Check traffic patterns.

Possible Root Cause:
Downstream API rate limit was reached due to unexpected traffic or retry amplification.

Immediate Fix:
Reduce request rate and control retries.

Permanent Fix:
Implement backoff, caching, request throttling, and appropriate capacity.

Prevention:
Monitor downstream quotas and 429 rates.


25. RETRY STORM

Issue:
A downstream service becomes slow, and application retries cause traffic to increase dramatically.

Detection:
Request volume, latency, and error rate all increase simultaneously.

Impact:
Multiple services become overloaded.

Investigation:
- Check request rate.
- Check retry count.
- Check downstream latency.
- Check timeout settings.
- Check connection pools.

Possible Root Cause:
Aggressive retry configuration combined with a degraded dependency.

Immediate Fix:
Reduce retry traffic and stabilize the dependency.

Permanent Fix:
Implement exponential backoff, jitter, circuit breakers, and retry limits.

Prevention:
Monitor retry rates and dependency health.


BEST INTERVIEW INCIDENTS TO PREPARE

1. Node suddenly becomes NotReady
2. Node memory/disk pressure
3. CoreDNS failure
4. Database suddenly becomes slow
5. Database connection exhaustion
6. External API becomes slow
7. Sudden traffic spike
8. HPA scales but cluster has no capacity
9. Container registry outage
10. Availability Zone failure
11. Network packet loss
12. Memory leak over several hours
13. Queue backlog
14. Kubernetes control-plane degradation
15. Cloud quota exhaustion
16. Subnet IP exhaustion
17. File descriptor exhaustion
18. Ephemeral storage exhaustion
19. Downstream API rate limiting
20. Retry storm


P1 INTERVIEW ANSWER STRUCTURE

1. Incident
2. Business impact
3. Detection
4. Initial assessment
5. Metrics checked
6. Logs checked
7. Infrastructure checked
8. Dependency checked
9. Root cause
10. Immediate mitigation
11. Service recovery
12. Verification
13. RCA
14. Preventive action


IMPORTANT:

Do NOT make every incident a deployment problem.

A strong production troubleshooting story can be:

Application was healthy
        ↓
No deployment happened
        ↓
Unexpected production behavior
        ↓
Monitoring detected it
        ↓
Investigated application
        ↓
Investigated Kubernetes
        ↓
Investigated infrastructure
        ↓
Investigated dependencies
        ↓
Found actual bottleneck
        ↓
Mitigated the incident
        ↓
Verified recovery
        ↓
Performed RCA
        ↓
Implemented prevention


STRONG INTERVIEW STATEMENT:

"One thing I learned from production incidents is that a green CI/CD pipeline doesn't guarantee that the production environment will remain healthy. Many P1 incidents are caused by runtime conditions such as traffic spikes, node failures, dependency degradation, network problems, resource exhaustion, cloud infrastructure issues, or gradual memory leaks. So during an incident, I don't assume the latest deployment is the cause. I use metrics, logs, events, traces, and comparison with healthy components to isolate where the failure actually originates."
