<html>
<body>
<!--StartFragment--><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-reasoning"?><?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-0"?><html><head></head><body><p dir="ltr">Absolutely. This is a <strong>very large senior DevOps interview bank</strong>, so I’d recommend turning it into an interview-ready answer guide rather than giving one-line definitions<?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending-tail"?>.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-1"?><p dir="ltr">I’ll structure the answers around the <strong>Top 50 first</strong>, with answers you can actually speak in an interview, including commands, examples, and troubleshooting<?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending-tail"?> flow. Then we can continue topic-by-topic through the remaining questions.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-2"?><h2 dir="ltr">Part 1 — Top 50 Senior DevOps Interview Answers</h2>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-3"?><h3 dir="ltr">1. Tell<?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending-tail"?> me about yourself, your current role, responsibilities and skill set</h3>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-4"?><p dir="ltr">A strong answer should be based on your actual experience. A good structure is:</p>
<?end ?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-5"?><blockquote>
<p dir="ltr">“I’m a DevOps engineer with experience in AWS, Kubernetes/EKS, Docker, Terraform, Jenkins and monitoring tools. In my current role, I’m responsible for infrastructure provisioning, CI/CD, application deployments, Kubernetes operations, production troubleshooting and monitoring.</p>
<p dir="ltr">I work extensively with AWS services such as EC2, VPC, IAM, ALB, Route 53, S3 and EKS. For Infrastructure as Code, I use Terraform, and for CI/CD I work with Jenkins. I use Docker for containerization and Kubernetes for orchestration.</p>
<p dir="ltr">On the operations side, I troubleshoot production issues such as application failures, high latency, 5xx errors, resource exhaustion and deployment failures. I also work with monitoring and observability tools such as Prometheus and Grafana.</p>
<p dir="ltr">My primary focus is automation, reliability, security, scalability and reducing manual operational work.”</p>
</blockquote>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-6"?><p dir="ltr"><strong>Important:</strong> Don't claim technologies you haven't actually worked with.<?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending-tail"?> Interviewers usually ask follow-up questions based on whatever you mention.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-7"?><hr>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-8"?><h1 dir="ltr">2. Explain your current project architecture</h1>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-9"?><p dir="ltr">A good senior-level answer should describe the architecture from <strong>user → application → infrastructure → monitoring</strong>.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-10"?><p dir="ltr">For example:</p>
<?end ?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-11"?><blockquote>
<p dir="ltr">“We have a typical AWS-based microservices architecture. Users access the application through Route 53. DNS resolves the domain to an Application Load Balancer.</p>
<p dir="ltr">The ALB distributes traffic to applications running on Amazon EKS. Kubernetes Services expose the applications internally, and Pods run the application containers.</p>
<p dir="ltr">The infrastructure is provisioned using Terraform. Application images are built using Docker and pushed to a container registry. Jenkins handles the CI/CD pipeline, including code checkout, build, testing, security scanning, image creation and deployment.</p>
<p dir="ltr">The EKS cluster runs across multiple Availability Zones for high availability. Applications use Kubernetes readiness and liveness probes, resource requests and limits, and appropriate autoscaling.</p>
<p dir="ltr">For monitoring, Prometheus collects metrics and Grafana provides dashboards. Logs are collected centrally, and CloudWatch/AWS services are used for infrastructure-level monitoring.</p>
<p dir="ltr">Secrets are stored in a secure secret-management system rather than hard-coded into applications.”</p>
</blockquote>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-12"?><p dir="ltr">Then be<?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending-tail"?> prepared to draw:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-13"?><pre dir="ltr"><code>User
  |
  v
Route 53
  |
  v
ALB
  |
  v
EKS
  |
  +---- Service
          |
          +---- Pod
          +---- Pod
          +---- Pod
                 |
                 v
              Database
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-14"?><hr>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-15"?><h1 dir="ltr">3. How would you troubleshoot a failing EKS/Kubernetes application?</h1>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-16"?><p dir="ltr">I would follow a layered troubleshooting approach:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-17"?><pre dir="ltr"><code>DNS
 ↓
ALB
 ↓
Target Group
 ↓
Kubernetes Service
 ↓
Endpoints
 ↓
Pod
 ↓
Container
 ↓
Application
 ↓
Database / external dependency
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-18"?><p dir="ltr">First:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-19"?><pre dir="ltr"><code>kubectl get pods -n &lt;namespace&gt;
kubectl get svc -n &lt;namespace&gt;
kubectl get endpoints -n &lt;namespace&gt;
kubectl get ingress -n &lt;namespace&gt;
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-20"?><p dir="ltr">Check Pod<?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending-tail"?> status:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-21"?><pre dir="ltr"><code>kubectl describe pod &lt;pod-name&gt; -n &lt;namespace&gt;
kubectl logs &lt;pod-name&gt; -n &lt;namespace&gt;
kubectl logs &lt;pod-name&gt; -n &lt;namespace&gt; --previous
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-22"?><p dir="ltr">Then check:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-23"?><pre dir="ltr"><code>kubectl get events -n &lt;namespace&gt; --sort-by=.lastTimestamp
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-24"?><p dir="ltr">I would verify:</p>
<?end ?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-25"?><ul><li><p dir="ltr">Pod status</p>
</li><li><p dir="ltr">Container logs</p>
</li><li><p dir="ltr">Events</p>
</li><li><p dir="ltr">Readiness/liveness probes</p>
</li><li><p dir="ltr">CPU/memory</p>
</li><li><p dir="ltr">Service selectors</p>
</li><li><p dir="ltr">Endpoints</p>
</li><li><p dir="ltr">Network policies<?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending-tail"?></p>
</li><li><p dir="ltr">Security groups</p>
</li><li><p dir="ltr">ALB target health</p>
</li><li><p dir="ltr">Application dependencies</p>
</li><li><p dir="ltr">Database connectivity<?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending-tail"?></p>
</li></ul>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-26"?><p dir="ltr">For example, if Pods are healthy but users receive <code>503</code>, I would move upward toward the <strong>Service → Target Group → ALB</strong> layer.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-27"?><hr>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-28"?><h1 dir="ltr">4. How would you troubleshoot CrashLoopBackOff?</h1>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-29"?><p dir="ltr"><code>CrashLoopBackOff</code> means Kubernetes repeatedly starts a container, the container exits/crashes, and Kubernetes waits increasingly longer before restarting it.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-30"?><p dir="ltr">Start with:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-31"?><pre dir="ltr"><code>kubectl get pod &lt;pod&gt;
kubectl describe pod &lt;pod&gt;
kubectl logs &lt;pod&gt;
kubectl logs &lt;pod&gt; --previous
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-32"?><p dir="ltr"><code>--previous</code> is particularly important because the current container may have already restarted.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-33"?><p dir="ltr">Then check:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-34"?><pre dir="ltr"><code>kubectl get events --sort-by=.lastTimestamp
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<p dir="ltr">Common causes:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-35"?><ul><li><p dir="ltr">Application crash</p>
</li><li><p dir="ltr">Incorrect environment variables</p>
</li><li><p dir="ltr">Missing secrets</p>
</li><li><p dir="ltr">Wrong configuration</p>
</li><li><p dir="ltr">Incorrect command/entrypoint</p>
</li><li><p dir="ltr">Missing files</p>
</li><li><p dir="ltr">Database unavailable<?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending-tail"?></p>
</li><li><p dir="ltr">Permission problems</p>
</li><li><p dir="ltr">OOMKilled</p>
</li><li><p dir="ltr">Failed liveness probe</p>
</li></ul>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-36"?><p dir="ltr">For OOM:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-37"?><pre dir="ltr"><code>kubectl describe pod &lt;pod&gt;
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-38"?><p dir="ltr">Look for:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-39"?><pre dir="ltr"><code>Reason: OOMKilled
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-40"?><p dir="ltr">I would then investigate<?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending-tail"?> container memory usage and resource limits.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-41"?><hr>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-42"?><h1 dir="ltr">5. What are liveness, readiness and startup probes?</h1>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-43"?><h3 dir="ltr">Liveness probe</h3>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-44"?><p dir="ltr">Answers:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-45"?><blockquote>
<p dir="ltr">“Is the application still alive?”</p>
</blockquote>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-46"?><p dir="ltr">If it repeatedly fails, Kubernetes rest<?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending-tail"?>arts the container.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-47"?><h3 dir="ltr">Readiness probe</h3>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-48"?><p dir="ltr">Answers:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-49"?><blockquote>
<p dir="ltr">“Can this Pod receive traffic?”</p>
</blockquote>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-50"?><p dir="ltr">If readiness fails, Kubernetes removes the Pod from Service endpoints.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-51"?><p dir="ltr">The container <strong>doesn't necessarily restart</strong>.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-52"?><h3 dir="ltr">Startup probe</h3>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-53"?><p dir="ltr">Used<?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending-tail"?> for slow-starting applications.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-54"?><p dir="ltr">It allows the application enough time to start before liveness checking begins.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-55"?><p dir="ltr">Example:</p>
<?end ?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-56"?><pre dir="ltr"><code>startupProbe:
  httpGet:
    path: /health
    port: 8080
  failureThreshold: 30
  periodSeconds: 10

livenessProbe:
  httpGet:
    path: /health
    port: 8080
  periodSeconds: 10

readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  periodSeconds: 5
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<hr>
<h1 dir="ltr">6. Why do we need readiness probes if we already have liveness probes?</h1>
<p dir="ltr">Because they solve different problems.</p>
<p dir="ltr">Suppose we have:</p>
<pre dir="ltr"><code>Pod A
Pod B
Pod C
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<p dir="ltr">Pod A is running, but its application hasn't finished loading its configuration or establishing a database connection.</p>
<p dir="ltr">The container is <strong>alive</strong>, so liveness succeeds.</p>
<p dir="ltr">But it isn't ready to serve traffic.</p>
<p dir="ltr">Therefore:</p>
<pre dir="ltr"><code>Liveness  → restart if unhealthy
Readiness → remove from traffic if not ready
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<p dir="ltr">This is extremely important for zero-downtime deployments.</p>
<hr>
<h1 dir="ltr">7. How would you troubleshoot HTTP 503 through an ALB?</h1>
<p dir="ltr">I would troubleshoot from the outside inward.</p>
<h3 dir="ltr">Step 1 — Check ALB</h3>
<p dir="ltr">Check:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-57"?><ul><li><p dir="ltr">Listener</p>
</li><li><p dir="ltr">Listener rules</p>
</li><li><p dir="ltr">Target group</p>
</li><li><p dir="ltr">Target health</p>
</li></ul>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-58"?><h3 dir="ltr">Step 2 — Check target group</h3>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-59"?><p dir="ltr">If targets are unhealthy, determine why.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-60"?><p dir="ltr">Typical causes<?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending-tail"?>:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-61"?><ul><li><p dir="ltr">Wrong health-check path</p>
</li><li><p dir="ltr">Wrong port</p>
</li><li><p dir="ltr">Security group issue</p>
</li><li><p dir="ltr">Pod not listening</p>
</li><li><p dir="ltr">Application not ready</p>
</li><li><p dir="ltr">Kubernetes Service configuration issue</p>
</li></ul>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-62"?><h3 dir="ltr">Step 3 — Check Kubernetes</h3>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-63"?><pre dir="ltr"><code>kubectl get svc
kubectl get endpoints
kubectl get pods
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-64"?><p dir="ltr">If the Service has no endpoints, check its selector.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-65"?><p dir="ltr">For example:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-66"?><pre dir="ltr"><code>selector:
  app: nginx
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-67"?><p dir="ltr">must match Pod labels:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-68"?><pre dir="ltr"><code>labels:
  app: nginx
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-69"?><h3 dir="ltr">Step 4 — Check Pod</h3>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-70"?><pre dir="ltr"><code>kubectl logs &lt;pod&gt;
kubectl describe pod &lt;pod&gt;
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-71"?><h3 dir="ltr">Step 5 — Check application</h3>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-72"?><p dir="ltr">Test locally from inside the cluster if necessary.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-73"?><p dir="ltr">The important point is:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-74"?><blockquote>
<?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending-tail"?><p dir="ltr">Don't immediately assume an ALB 503 is an ALB problem. Follow the complete traffic path.</p>
</blockquote>
<hr>
<h1 dir="ltr">8. What causes an ALB target group to become unhealthy?</h1>
<p dir="ltr">Common causes include:</p>
<?end ?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-75"?><ul><li><p dir="ltr">Incorrect health-check path</p>
</li><li><p dir="ltr">Incorrect health-check port</p>
</li><li><p dir="ltr">Application not listening on expected port</p>
</li><li><p dir="ltr">Security group blocking traffic</p>
</li><li><p dir="ltr">Network ACL issues</p>
</li><li><p dir="ltr">Kubernetes Service misconfiguration</p>
</li><li><p dir="ltr">Pod not ready</p>
</li><li><p dir="ltr">Application returning non-2xx response<?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending-tail"?></p>
</li><li><p dir="ltr">Application startup taking too long</p>
</li><li><p dir="ltr">Incorrect target registration</p>
</li><li><p dir="ltr">Network connectivity problems</p>
</li></ul>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-76"?><p dir="ltr">Example:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-77"?><p dir="ltr">ALB health check:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-78"?><pre dir="ltr"><code>GET /health
Port: 8080
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-79"?><p dir="ltr">But application actually exposes:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-80"?><pre dir="ltr"><code>GET /healthz
Port: 8081
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-81"?><p dir="ltr">The target becomes unhealthy.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-82"?><hr>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-83"?><h1 dir="ltr">9. Explain browser → Route 53 → ALB → Kubernetes<?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending-tail"?> → Pod</h1>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-84"?><p dir="ltr">The request flow is:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-85"?><pre dir="ltr"><code>Browser
   |
   | DNS query
   v
Route 53
   |
   | resolves domain
   v
ALB
   |
   | listener/routing rule
   v
Target Group
   |
   v
Kubernetes Service / Target
   |
   v
Pod
   |
   v
Container/Application
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-86"?><p dir="ltr">For example:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-87"?><pre dir="ltr"><code>https://example.com/api/users
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-88"?><ol><li><p dir="ltr">Browser resolves <code>example.com</code>.</p>
</li><li><p dir="ltr">Route 53 returns the ALB address.</p>
</li><li><p dir="ltr">Browser connects to ALB.</p>
</li><li><p dir="ltr">ALB listener receives HTTPS request.</p>
</li><li><p dir="ltr">Listener rule evaluates <code>/api/*</code>.</p>
</li><li><p dir="ltr">ALB forwards to the appropriate target group.</p>
</li><li><p dir="ltr">AWS Load Balancer Controller integrates the ALB with Kubernetes.</p>
</li><li><p dir="ltr">Traffic reaches the appropriate Kubernetes target.</p>
</li><li><p dir="ltr">Application container processes the request.</p>
</li><li><p dir="ltr">Response travels back through the same path.</p>
</li></ol>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-89"?><hr>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-90"?><h1 dir="ltr">10. How do you upgrade EKS with zero/minimal downtime?</h1>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-91"?><p dir="ltr">I would use a controlled<?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending-tail"?> rolling upgrade.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-92"?><p dir="ltr">Typical process:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-93"?><pre dir="ltr"><code>Backup / validate
      ↓
Upgrade control plane
      ↓
Upgrade worker nodes
      ↓
Create new nodes
      ↓
Cordon old nodes
      ↓
Drain old nodes
      ↓
Pods rescheduled
      ↓
Validate application
      ↓
Remove old nodes
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<p dir="ltr">Before upgrading:</p>
<?end ?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-94"?><ul><li><p dir="ltr">Check Kubernetes version compatibility.</p>
</li><li><p dir="ltr">Review deprecated APIs.<?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending-tail"?></p>
</li><li><p dir="ltr">Check workloads.</p>
</li><li><p dir="ltr">Check PodDisruptionBudgets.</p>
</li><li><p dir="ltr">Check capacity.</p>
</li><li><p dir="ltr">Check critical applications.</p>
</li><li><p dir="ltr">Verify monitoring.</p>
</li><li><p dir="ltr">Have rollback/recovery procedures.</p>
</li></ul>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-95"?><p dir="ltr">During node replacement:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-96"?><pre dir="ltr"><code>kubectl cordon &lt;node&gt;
kubectl drain &lt;node&gt; --ignore-daemonsets --delete-emptydir-data
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-97"?><p dir="ltr">Because workloads are distributed<?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending-tail"?> across multiple nodes/AZs and replicas are maintained, traffic can continue during the upgrade.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-98"?><hr>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-99"?><h1 dir="ltr">11. What are cordon and drain?</h1>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-100"?><h3 dir="ltr">Cordon</h3>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-101"?><pre dir="ltr"><code>kubectl cordon node-1
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-102"?><p dir="ltr">Prevents <strong>new Pods</strong> from being scheduled on the node.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-103"?><p dir="ltr">Existing Pods continue running.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-104"?><h3 dir="ltr">Drain</h3>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-105"?><pre dir="ltr"><code>kubectl drain node-1 --ignore-daemonsets
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-106"?><p dir="ltr">Evicts workloads from the node so they can be recreated elsewhere.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-107"?><p dir="ltr">Think:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-108"?><pre dir="ltr"><code>cordon = don't schedule new workloads here

drain = move workloads away from here
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<hr>
<h1 dir="ltr">12. Explain Kubernetes RBAC</h1>
<p dir="ltr">RBAC = <strong>Role-Based Access Control</strong>.</p>
<p dir="ltr">It controls:</p>
<blockquote>
<p dir="ltr">Who can perform what action on which Kubernetes resources?</p>
</blockquote>
<p dir="ltr">The major components are:</p>
<pre dir="ltr"><code>Role
ClusterRole
RoleBinding
ClusterRoleBinding
Subject
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<p dir="ltr">Subjects can include:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-109"?><ul><li><p dir="ltr">User</p>
</li><li><p dir="ltr">Group</p>
</li><li><p dir="ltr">ServiceAccount</p>
</li></ul>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-110"?><p dir="ltr">Example:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-111"?><pre dir="ltr"><code>kind: Role
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: pod-reader
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list", "watch"]
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-112"?><p dir="ltr">Then bind it:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-113"?><pre dir="ltr"><code>kind: RoleBinding
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-114"?><p dir="ltr">Conceptually:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-115"?><pre dir="ltr"><code>User
  ↓
RoleBinding
  ↓
Role
  ↓
Permissions
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-116"?><hr>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-117"?><h1 dir="ltr">13. Role vs ClusterRole</h1>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-118"?><h3 dir="ltr">Role</h3>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-119"?><p dir="ltr">Namespace-scoped.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-120"?><p dir="ltr">Example:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-121"?><pre dir="ltr"><code>Role in namespace: dev
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-122"?><p dir="ltr">can control access to resources in <code>dev</code>.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-123"?><h3 dir="ltr">ClusterRole</h3>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-124"?><p dir="ltr">Cluster-scoped definition.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-125"?><p dir="ltr">It can grant permissions across namespaces or for cluster-scoped resources.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-126"?><p dir="ltr">Simple interview answer:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-127"?><blockquote>
<p dir="ltr">“Role is generally namespace-scoped, whereas ClusterRole can be used for cluster-wide resources or permissions across namespaces.”</p>
</blockquote>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-128"?><hr>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-129"?><h1 dir="ltr">14. RoleBinding vs ClusterRoleBinding</h1>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-130"?><h3 dir="ltr">RoleBinding</h3>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-131"?><p dir="ltr">Grants permissions within a namespace.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-132"?><h3 dir="ltr">ClusterRoleBinding</h3>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-133"?><p dir="ltr">Grants a ClusterRole at cluster scope.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-134"?><p dir="ltr">Example:</p>
<?end ?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-135"?><pre dir="ltr"><code>RoleBinding
User → Role → namespace

ClusterRoleBinding
User → ClusterRole → cluster
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<hr>
<h1 dir="ltr">15. How would you restrict communication between Kubernetes namespaces?</h1>
<p dir="ltr">I would use <strong>NetworkPolicy</strong>.</p>
<p dir="ltr">For example, suppose:</p>
<pre dir="ltr"><code>frontend namespace
backend namespace
database namespace
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<p dir="ltr">I want:</p>
<pre dir="ltr"><code>frontend → backend   ALLOW
frontend → database  DENY
backend → database   ALLOW
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<p dir="ltr">I would create ingress/egress NetworkPolicies using namespace and Pod labels.</p>
<p dir="ltr">Important point:</p>
<blockquote>
<p dir="ltr">NetworkPolicy only works when the Kubernetes networking implementation supports/enforces it.</p>
</blockquote>
<hr>
<h1 dir="ltr">16. What are resource requests and limits?</h1>
<h3 dir="ltr">Request</h3>
<p dir="ltr">The amount of CPU/memory Kubernetes uses when scheduling a Pod.</p>
<h3 dir="ltr">Limit</h3>
<p dir="ltr">The maximum amount the container can consume.</p>
<p dir="ltr">Example:</p>
<pre dir="ltr"><code>resources:
  requests:
    cpu: "250m"
    memory: "256Mi"

  limits:
    cpu: "500m"
    memory: "512Mi"
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<p dir="ltr">Conceptually:</p>
<pre dir="ltr"><code>request → scheduling guarantee
limit   → consumption ceiling
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<p dir="ltr">If a container exceeds its memory limit, it can be killed with <code>OOMKilled</code>.</p>
<p dir="ltr">CPU exceeding its limit is generally throttled rather than causing the same type of memory kill.</p>
<hr>
<h1 dir="ltr">17. Node Affinity, Pod Affinity, Taints and Tolerations</h1>
<h3 dir="ltr">Node Selector</h3>
<p dir="ltr">Simple way of saying:</p>
<blockquote>
<p dir="ltr">Schedule this Pod on nodes with this label.</p>
</blockquote>
<h3 dir="ltr">Node Affinity</h3>
<p dir="ltr">More expressive scheduling rules for nodes.</p>
<h3 dir="ltr">Pod Affinity</h3>
<p dir="ltr">Place a Pod near other Pods.</p>
<p dir="ltr">Example:</p>
<pre dir="ltr"><code>frontend Pod
     ↓
prefer same node/AZ
     ↓
backend Pod
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<h3 dir="ltr">Pod Anti-Affinity</h3>
<p dir="ltr">Spread Pods apart.</p>
<p dir="ltr">Useful for high availability.</p>
<h3 dir="ltr">Taint</h3>
<p dir="ltr">Applied to a node:</p>
<pre dir="ltr"><code>Don't schedule Pods here
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<h3 dir="ltr">Toleration</h3>
<p dir="ltr">Applied to a Pod:</p>
<pre dir="ltr"><code>This Pod is allowed to run on a tainted node
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<p dir="ltr">Easy interview summary:</p>
<pre dir="ltr"><code>Node selector/affinity → where Pod wants to run

Taint → node rejects Pods

Toleration → Pod can tolerate that rejection
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<hr>
<h1 dir="ltr">18. How do you implement zero-downtime deployment?</h1>
<p dir="ltr">I would use:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-136"?><ul><li><p dir="ltr">Multiple replicas</p>
</li><li><p dir="ltr">Rolling updates</p>
</li><li><p dir="ltr">Readiness probes</p>
</li><li><p dir="ltr">Proper resource requests</p>
</li><li><p dir="ltr">PodDisruptionBudgets</p>
</li><li><p dir="ltr">Multiple nodes/AZs</p>
</li><li><p dir="ltr">Graceful application shutdown</p>
</li><li><p dir="ltr">Appropriate deployment strategy</p>
</li></ul>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-137"?><p dir="ltr">Example:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-138"?><pre dir="ltr"><code>strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 0
    maxSurge: 1
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-139"?><p dir="ltr">The new Pod becomes ready before traffic is removed from the old Pod.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-140"?><hr>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-141"?><h1 dir="ltr">19. Rolling vs Blue-Green vs Canary</h1>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-142"?><div dir="auto"><div>
Strategy | Concept
-- | --
Rolling | Gradually replace old Pods
Blue-Green | Maintain old and new environments
Canary | Send small percentage of traffic to new version


</div><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></div><?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-143"?><h3 dir="ltr">Rolling</h3>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-144"?><pre dir="ltr"><code>v1 v1 v1
 ↓
v2 v1 v1
 ↓
v2 v2 v1
 ↓
v2 v2 v2
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-145"?><h3 dir="ltr">Blue-Green</h3>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-146"?><pre dir="ltr"><code>Blue  → v1
Green → v2

Traffic → Blue

Test Green

Traffic → Green
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<h3 dir="ltr">Canary</h3>
<pre dir="ltr"><code>95% → v1
5%  → v2
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<p dir="ltr">Then gradually increase v2.</p>
<hr>
<h1 dir="ltr">20. How do you optimize Docker images?</h1>
<p dir="ltr">I would focus on:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-147"?><ol><li><p dir="ltr">Use a small appropriate base image.</p>
</li><li><p dir="ltr">Use multi-stage builds.</p>
</li><li><p dir="ltr">Avoid unnecessary packages.</p>
</li><li><p dir="ltr">Use <code>.dockerignore</code>.</p>
</li><li><p dir="ltr">Combine appropriate RUN operations.</p>
</li><li><p dir="ltr">Put frequently changing layers later.</p>
</li><li><p dir="ltr">Don't include source/build artifacts unnecessarily.</p>
</li><li><p dir="ltr">Run as a non-root user.</p>
</li><li><p dir="ltr">Scan images for vulnerabilities.</p>
</li><li><p dir="ltr">Pin appropriate versions.</p>
</li></ol>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-148"?><p dir="ltr">Example:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-149"?><pre dir="ltr"><code>FROM node:22 AS build

WORKDIR /app
COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<p dir="ltr">The final image doesn't contain the entire build environment.</p>
<hr>
<h1 dir="ltr">21. Dockerfile best practices</h1>
<p dir="ltr">I would mention:</p>
<?end ?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-150"?><ul><li><p dir="ltr">Use minimal trusted base images.</p>
</li><li><p dir="ltr">Use multi-stage builds.</p>
</li><li><p dir="ltr">Use <code>.dockerignore</code>.</p>
</li><li><p dir="ltr">Don't run as root unnecessarily.</p>
</li><li><p dir="ltr">Don't store secrets in Dockerfiles.</p>
</li><li><p dir="ltr">Pin dependencies appropriately.</p>
</li><li><p dir="ltr">Minimize layers where practical.</p>
</li><li><p dir="ltr">Use explicit versions.</p>
</li><li><p dir="ltr">Keep containers focused on one main responsibility.</p>
</li><li><p dir="ltr">Scan images.</p>
</li><li><p dir="ltr">Make builds reproducible.</p>
</li></ul>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-151"?><hr>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-152"?><h1 dir="ltr">22. CMD vs ENTRYPOINT</h1>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-153"?><h3 dir="ltr">CMD</h3>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-154"?><p dir="ltr">Provides default command/arguments.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-155"?><pre dir="ltr"><code>CMD ["nginx", "-g", "daemon off;"]
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-156"?><p dir="ltr">It can be overridden.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-157"?><h3 dir="ltr">ENTRYPOINT</h3>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-158"?><p dir="ltr">Defines the main executable.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-159"?><pre dir="ltr"><code>ENTRYPOINT ["python"]
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-160"?><p dir="ltr">Then:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-161"?><pre dir="ltr"><code>docker run myimage app.py
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-162"?><p dir="ltr">becomes approximately:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-163"?><pre dir="ltr"><code>python app.py
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-164"?><p dir="ltr">When used together:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-165"?><pre dir="ltr"><code>ENTRYPOINT ["python"]
CMD ["app.py"]
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-166"?><p dir="ltr">CMD supplies default arguments to ENTRYPOINT.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-167"?><p dir="ltr">Interview shortcut:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-168"?><blockquote>
<p dir="ltr">ENTRYPOINT defines what the container fundamentally runs; CMD provides defaults that can be overridden.</p>
</blockquote>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-169"?><hr>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-170"?><h1 dir="ltr">23. ARG vs ENV</h1>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-171"?><h3 dir="ltr">ARG</h3>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-172"?><p dir="ltr">Available during image build.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-173"?><pre dir="ltr"><code>ARG VERSION=1.0
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-174"?><p dir="ltr">Used with:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-175"?><pre dir="ltr"><code>docker build --build-arg VERSION=2.0 .
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-176"?><h3 dir="ltr">ENV</h3>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-177"?><p dir="ltr">Available in the resulting image/container environment.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-178"?><pre dir="ltr"><code>ENV APP_ENV=production
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-179"?><p dir="ltr">Important:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-180"?><blockquote>
<p dir="ltr">Don't use ARG or ENV to store sensitive secrets in a Docker image.</p>
</blockquote>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-181"?><hr>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-182"?><h1 dir="ltr">24. What is a Terraform data source?</h1>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-183"?><p dir="ltr">A data source allows Terraform to <strong>read existing information</strong> rather than create the resource.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-184"?><p dir="ltr">Example:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-185"?><pre dir="ltr"><code>data "aws_vpc" "existing" {
  id = "vpc-123456"
}
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-186"?><p dir="ltr">Then:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-187"?><pre dir="ltr"><code>vpc_id = data.aws_vpc.existing.id
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-188"?><p dir="ltr">This is useful when infrastructure already exists and Terraform only needs to reference it.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-189"?><hr>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-190"?><h1 dir="ltr">25. count vs for_each</h1>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-191"?><h3 dir="ltr">count</h3>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-192"?><p dir="ltr">Good for identical resources where instances can be addressed numerically.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-193"?><pre dir="ltr"><code>count = 3
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-194"?><p dir="ltr">Resources become:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-195"?><pre dir="ltr"><code>resource[0]
resource[1]
resource[2]
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-196"?><h3 dir="ltr">for_each</h3>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-197"?><p dir="ltr">Better when resources are logically identified by keys.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-198"?><pre dir="ltr"><code>for_each = {
  dev  = "t3.small"
  prod = "t3.large"
}
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-199"?><p dir="ltr">Then:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-200"?><pre dir="ltr"><code>resource["dev"]
resource["prod"]
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-201"?><p dir="ltr">For real infrastructure, I generally<?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending-tail"?> prefer <code>for_each</code> when resources have meaningful identities because removing/reordering a list is less likely to cause unintended resource replacement.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-202"?><hr>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-203"?><h1 dir="ltr">26. What is a Terraform dynamic block?</h1>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-204"?><p dir="ltr">A dynamic block generates nested configuration blocks programmatically.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-205"?><p dir="ltr">For example, dynamically creating security-group rules:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-206"?><pre dir="ltr"><code>dynamic "ingress" {
  for_each = var.ingress_rules

  content {
    from_port   = ingress.value.from_port
    to_port     = ingress.value.to_port
    protocol    = ingress.value.protocol
    cidr_blocks = ingress.value.cidr_blocks
  }
}
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<p dir="ltr">It's useful when the number of nested blocks is variable.</p>
<hr>
<h1 dir="ltr">27. How do you pass outputs between Terraform modules?</h1>
<p dir="ltr">Module A:</p>
<pre dir="ltr"><code>output "vpc_id" {
  value = aws_vpc.main.id
}
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<p dir="ltr">Root module:</p>
<pre dir="ltr"><code>module "vpc" {
  source = "./modules/vpc"
}
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<p dir="ltr">Then another module can consume:</p>
<pre dir="ltr"><code>module.vpc.vpc_id
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<p dir="ltr">Example:</p>
<pre dir="ltr"><code>module "rds" {
  source = "./modules/rds"

  vpc_id = module.vpc.vpc_id
}
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<p dir="ltr">Terraform automatically understands the dependency.</p>
<hr>
<h1 dir="ltr">28. How do you manage Terraform state?</h1>
<p dir="ltr">For production, I would use a remote backend with:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-207"?><ul><li><p dir="ltr">Centralized storage</p>
</li><li><p dir="ltr">Encryption</p>
</li><li><p dir="ltr">State locking where supported</p>
</li><li><p dir="ltr">Access control</p>
</li><li><p dir="ltr">Versioning</p>
</li><li><p dir="ltr">Backup/recovery</p>
</li></ul>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-208"?><p dir="ltr">For AWS environments, a common architecture is:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-209"?><pre dir="ltr"><code>Terraform
    |
    v
Remote State
    |
    +---- encryption
    +---- versioning
    +---- restricted IAM access
    +---- locking mechanism
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-210"?><p dir="ltr">Never casually commit:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-211"?><pre dir="ltr"><code>terraform.tfstate
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-212"?><p dir="ltr">to Git.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-213"?><p dir="ltr">State can contain sensitive information.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-214"?><hr>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-215"?><h1 dir="ltr">29. How would you manage Terraform state for multiple customers/environments?</h1>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-216"?><p dir="ltr">I would separate state boundaries.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-217"?><p dir="ltr">For example:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-218"?><pre dir="ltr"><code>customer-a/
    dev/
    qa/
    prod/

customer-b/
    dev/
    qa/
    prod/
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<p dir="ltr">Each environment should have its own state.</p>
<p dir="ltr">Conceptually:</p>
<pre dir="ltr"><code>Customer A Prod → State A
Customer A Dev  → State B

Customer B Prod → State C
Customer B Dev  → State D
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<p dir="ltr">This reduces blast radius.</p>
<p dir="ltr">I would also separate access permissions so a developer working on one environment doesn't automatically have access to every production state.</p>
<hr>
<h1 dir="ltr">30. How do you use an existing manually created VPC in Terraform?</h1>
<p dir="ltr">If I only need to reference it, I don't necessarily need to import it.</p>
<p dir="ltr">I can use a data source:</p>
<pre dir="ltr"><code>data "aws_vpc" "existing" {
  id = var.vpc_id
}
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<p dir="ltr">Then:</p>
<pre dir="ltr"><code>vpc_id = data.aws_vpc.existing.id
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<p dir="ltr">Important distinction:</p>
<pre dir="ltr"><code>data source → read existing infrastructure

terraform import → bring existing infrastructure under Terraform management
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<hr>
<h1 dir="ltr">31. How do you create conditional resources in Terraform?</h1>
<p dir="ltr">Using <code>count</code> or <code>for_each</code>.</p>
<p dir="ltr">Example:</p>
<pre dir="ltr"><code>resource "aws_instance" "example" {
  count = var.create_instance ? 1 : 0

  ami           = var.ami
  instance_type = var.instance_type
}
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<p dir="ltr">If:</p>
<pre dir="ltr"><code>create_instance = false
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<p dir="ltr">the resource isn't created.</p>
<hr>
<h1 dir="ltr">32. What is an IAM Permission Boundary?</h1>
<p dir="ltr">A Permission Boundary defines the <strong>maximum permissions an IAM identity can receive</strong>.</p>
<p dir="ltr">Think:</p>
<pre dir="ltr"><code>Identity Policy
       ∩
Permission Boundary
       =
Effective permissions
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<p dir="ltr">Even if an IAM policy grants:</p>
<pre dir="ltr"><code>s3:*
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<p dir="ltr">the user cannot perform actions outside the permission boundary.</p>
<p dir="ltr">A common enterprise use case is allowing developers or automation systems to create IAM roles while preventing them from creating unrestricted administrative roles.</p>
<hr>
<h1 dir="ltr">33. AWS Secrets Manager vs Kubernetes Secrets vs Vault</h1>
<h3 dir="ltr">Kubernetes Secrets</h3>
<p dir="ltr">Good for Kubernetes-native configuration, but remember that Kubernetes Secrets are not automatically equivalent to a full enterprise secrets-management system.</p>
<h3 dir="ltr">AWS Secrets Manager</h3>
<p dir="ltr">Excellent when applications are running on AWS and you need:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-219"?><ul><li><p dir="ltr">Encryption</p>
</li><li><p dir="ltr">IAM-based access</p>
</li><li><p dir="ltr">Secret rotation</p>
</li><li><p dir="ltr">Centralized management</p>
</li><li><p dir="ltr">AWS integration</p>
</li></ul>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-220"?><h3 dir="ltr">HashiCorp Vault</h3>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-221"?><p dir="ltr">Useful for:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-222"?><ul><li><p dir="ltr">Multi-cloud</p>
</li><li><p dir="ltr">Dynamic secrets</p>
</li><li><p dir="ltr">Advanced secret-management workflows</p>
</li><li><p dir="ltr">Organizations wanting a centralized secrets platform independent of a single cloud</p>
</li></ul>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-223"?><p dir="ltr">My choice depends on the architecture.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-224"?><p dir="ltr">For an AWS-heavy EKS environment, I would strongly consider <strong>AWS Secrets Manager integrated with EKS</strong>, especially when automatic rotation and IAM-based access are requirements.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-225"?><hr>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-226"?><h1 dir="ltr">34. How do you rotate database credentials automatically?</h1>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-227"?><p dir="ltr">A typical architecture is:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-228"?><pre dir="ltr"><code>Secrets Manager
      |
      v
Rotation mechanism
      |
      +---- Generate new password
      |
      +---- Update database
      |
      +---- Update secret
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-229"?><p dir="ltr">AWS can use a Lambda-based rotation workflow.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-230"?><p dir="ltr">Applications retrieve the current secret dynamically rather than having passwords hard-coded in:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-231"?><pre dir="ltr"><code>Dockerfile
Git
Terraform source
Kubernetes manifests
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-232"?><hr>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-233"?><h1 dir="ltr">35. How do you secure applications running in EKS?</h1>
<p dir="ltr">I would use multiple layers:</p>
<h3 dir="ltr">Identity</h3>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-234"?><ul><li><p dir="ltr">IAM</p>
</li><li><p dir="ltr">IRSA / EKS Pod Identity where appropriate</p>
</li><li><p dir="ltr">Kubernetes RBAC</p>
</li></ul>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-235"?><h3 dir="ltr">Network</h3>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-236"?><ul><li><p dir="ltr">Private subnets</p>
</li><li><p dir="ltr">Security groups</p>
</li><li><p dir="ltr">NetworkPolicies</p>
</li><li><p dir="ltr">Restricted ingress/egress</p>
</li></ul>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-237"?><h3 dir="ltr">Secrets</h3>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-238"?><ul><li><p dir="ltr">Secrets Manager</p>
</li><li><p dir="ltr">Avoid hard-coded credentials</p>
</li></ul>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-239"?><h3 dir="ltr">Container</h3>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-240"?><ul><li><p dir="ltr">Minimal images</p>
</li><li><p dir="ltr">Vulnerability scanning</p>
</li><li><p dir="ltr">Non-root containers</p>
</li><li><p dir="ltr">Read-only filesystem where practical</p>
</li></ul>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-241"?><h3 dir="ltr">Kubernetes</h3>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-242"?><ul><li><p dir="ltr">RBAC</p>
</li><li><p dir="ltr">Pod Security controls</p>
</li><li><p dir="ltr">Resource limits</p>
</li><li><p dir="ltr">Network policies</p>
</li><li><p dir="ltr">Admission controls where appropriate</p>
</li></ul>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-243"?><h3 dir="ltr">Monitoring</h3>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-244"?><ul><li><p dir="ltr">Audit logs</p>
</li><li><p dir="ltr">Application logs</p>
</li><li><p dir="ltr">Metrics</p>
</li><li><p dir="ltr">Security monitoring</p>
</li></ul>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-245"?><hr>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-246"?><h1 dir="ltr">36. Public subnet vs private subnet</h1>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-247"?><p dir="ltr">A subnet is considered <strong>public</strong> when its route table has a route to an Internet Gateway.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-248"?><p dir="ltr">Example:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-249"?><pre dir="ltr"><code>0.0.0.0/0 → Internet Gateway
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-250"?><p dir="ltr">A private subnet doesn't have a direct route to the Internet Gateway.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-251"?><p dir="ltr">It may use:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-252"?><pre dir="ltr"><code>0.0.0.0/0 → NAT Gateway
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-253"?><p dir="ltr">for outbound internet access.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-254"?><p dir="ltr">Important:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-255"?><blockquote>
<p dir="ltr">Public/private is primarily determined by routing, not simply whether an instance has a public IP.</p>
</blockquote>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-256"?><hr>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-257"?><h1 dir="ltr">37. How does a private subnet access the internet?</h1>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-258"?><p dir="ltr">Typical architecture:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-259"?><pre dir="ltr"><code>Private EC2
    |
    v
Private Route Table
    |
    v
NAT Gateway
    |
    v
Internet Gateway
    |
    v
Internet
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-260"?><p dir="ltr">The NAT Gateway must be in a <strong>public subnet</strong>.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-261"?><p dir="ltr">The private subnet route table contains:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-262"?><pre dir="ltr"><code>0.0.0.0/0 → NAT Gateway
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-263"?><hr>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-264"?><h1 dir="ltr">38. Where should NAT Gateway be created and why?</h1>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-265"?><p dir="ltr">NAT Gateway should be created in a <strong>public subnet</strong>.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-266"?><p dir="ltr">Because it needs connectivity through the Internet Gateway.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-267"?><p dir="ltr">Typical architecture:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-268"?><pre dir="ltr"><code>                 Internet
                    |
                    v
             Internet Gateway
                    |
          +---------+---------+
          |                   |
     Public subnet       Public subnet
          |                   |
      NAT Gateway         NAT Gateway
          |                   |
     Private subnet      Private subnet
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-269"?><p dir="ltr">For high availability, production environments commonly use NAT Gateway architecture per AZ rather than depending on a single NAT Gateway.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-270"?><hr>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-271"?><h1 dir="ltr">39. VPC Peering vs Transit Gateway</h1>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-272"?><h3 dir="ltr">VPC Peering</h3>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-273"?><p dir="ltr">Direct connection between VPCs.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-274"?><pre dir="ltr"><code>VPC A ↔ VPC B
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-275"?><p dir="ltr">Good for smaller/simple connectivity requirements.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-276"?><h3 dir="ltr">Transit Gateway</h3>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-277"?><p dir="ltr">Central hub:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-278"?><pre dir="ltr"><code>        VPC A
          |
VPC B — TGW — VPC C
          |
        VPC D
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-279"?><p dir="ltr">Better when connecting many VPCs and/or integrating broader network architectures.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-280"?><hr>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-281"?><h1 dir="ltr">40. How would you connect multiple VPCs?</h1>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-282"?><p dir="ltr">If there are only a few VPCs, VPC Peering may be sufficient.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-283"?><p dir="ltr">If there are many VPCs:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-284"?><pre dir="ltr"><code>VPC
 |
VPC
 |\
 | TGW
 |/
VPC
 |
VPC
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-285"?><p dir="ltr">I'd generally evaluate Transit Gateway because it provides centralized connectivity and simplifies network management.</p>
<p dir="ltr">I'd also consider:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-286"?><ul><li><p dir="ltr">Routing</p>
</li><li><p dir="ltr">CIDR overlap</p>
</li><li><p dir="ltr">Security</p>
</li><li><p dir="ltr">DNS</p>
</li><li><p dir="ltr">AWS accounts</p>
</li><li><p dir="ltr">Regions</p>
</li><li><p dir="ltr">Cost</p>
</li><li><p dir="ltr">Operational complexity</p>
</li></ul>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-287"?><hr>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-288"?><h1 dir="ltr">41. How would you connect on-premises to AWS?</h1>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-289"?><p dir="ltr">Common options include:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-290"?><h3 dir="ltr">Site-to-Site VPN</h3>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-291"?><pre dir="ltr"><code>On-prem
   |
VPN
   |
AWS
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-292"?><p dir="ltr">Good for relatively quick deployment.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-293"?><h3 dir="ltr">Direct Connect</h3>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-294"?><pre dir="ltr"><code>On-prem
   |
Dedicated connection
   |
AWS
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-295"?><p dir="ltr">Useful for predictable bandwidth, lower latency and enterprise hybrid connectivity requirements.</p>
<p dir="ltr">For large environments:</p>
<pre dir="ltr"><code>On-prem
   |
Direct Connect / VPN
   |
Transit Gateway
   |
Multiple VPCs
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<hr>
<h1 dir="ltr">42. What are AWS Auto Scaling policies?</h1>
<p dir="ltr">Common approaches include:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-296"?><ul><li><p dir="ltr">Target Tracking</p>
</li><li><p dir="ltr">Step Scaling</p>
</li><li><p dir="ltr">Simple Scaling</p>
</li><li><p dir="ltr">Scheduled Scaling</p>
</li></ul>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-297"?><h3 dir="ltr">Target Tracking</h3>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-298"?><p dir="ltr">Maintain a target metric.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-299"?><p dir="ltr">Example:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-300"?><pre dir="ltr"><code>Target CPU = 50%
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-301"?><p dir="ltr">If CPU rises significantly above target, ASG adds capacity.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-302"?><h3 dir="ltr">Step Scaling</h3>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-303"?><p dir="ltr">Scaling amount<?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending-tail"?> depends on how far the metric crosses thresholds.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-304"?><h3 dir="ltr">Scheduled Scaling</h3>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-305"?><p dir="ltr">Scale according to predictable schedules.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-306"?><p dir="ltr">Example:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-307"?><pre dir="ltr"><code>08:00 → scale out
20:00 → scale in
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-308"?><hr>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-309"?><h1 dir="ltr">43. Explain Target Tracking Scaling</h1>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-310"?><p dir="ltr">Suppose:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-311"?><pre dir="ltr"><code>Desired CPU = 50%
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-312"?><p dir="ltr">If average CPU rises to:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-313"?><pre dir="ltr"><code>70%
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-314"?><p dir="ltr">Auto Scaling increases instances.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-315"?><p dir="ltr">If CPU remains significantly below the target:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-316"?><pre dir="ltr"><code>20%
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-317"?><p dir="ltr">it can reduce capacity, subject to minimum capacity and other configuration.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-318"?><p dir="ltr">The advantage is that you define the desired target rather than manually specifying every scaling threshold.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-319"?><hr>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-320"?><h1 dir="ltr">44. CloudWatch Alarm vs EventBridge</h1>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-321"?><h3 dir="ltr">CloudWatch Alarm</h3>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-322"?><p dir="ltr">Monitors a metric and changes alarm state.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-323"?><p dir="ltr">Example:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-324"?><pre dir="ltr"><code>CPU &gt; 80% for 5 minutes
       ↓
Alarm
       ↓
Action
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-325"?><h3 dir="ltr">EventBridge</h3>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-326"?><p dir="ltr">Event-driven routing service.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-327"?><p dir="ltr">Example:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-328"?><pre dir="ltr"><code>EC2 state change
       ↓
EventBridge
       ↓
Lambda
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-329"?><p dir="ltr">Simple distinction:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-330"?><blockquote>
<p dir="ltr">CloudWatch Alarm is primarily metric/threshold driven; EventBridge is primarily event driven.</p>
</blockquote>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-331"?><hr>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-332"?><h1 dir="ltr">45. How do you manage Jenkins credentials and permissions?</h1>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-333"?><p dir="ltr">I would never put passwords/tokens directly into Jenkinsfiles.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-334"?><p dir="ltr">Use Jenkins Credentials Manager and reference credentials securely.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-335"?><p dir="ltr">Example:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-336"?><pre dir="ltr"><code>withCredentials([
  usernamePassword(
    credentialsId: 'docker-creds',
    usernameVariable: 'USERNAME',
    passwordVariable: 'PASSWORD'
  )
]) {
    sh 'docker login ...'
}
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-337"?><p dir="ltr">For permissions, use role-based access control.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-338"?><p dir="ltr">Example:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-339"?><pre dir="ltr"><code>Developers
   ↓
Build/Test

QA
   ↓
QA deployments

DevOps/SRE
   ↓
Production operations

Restricted Production
   ↓
Approved users only
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<p dir="ltr">Production credentials should be accessible only to the required pipelines/users.</p>
<hr>
<h1 dir="ltr">46. Jenkins: "No space left on device" — how do you troubleshoot?</h1>
<p dir="ltr">First check disk:</p>
<pre dir="ltr"><code>df -h
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<p dir="ltr">Then inode usage:</p>
<pre dir="ltr"><code>df -i
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<p dir="ltr">Find large directories:</p>
<pre dir="ltr"><code>du -sh /*
du -sh /var/*
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<p dir="ltr">For Jenkins:</p>
<pre dir="ltr"><code>du -sh /var/lib/jenkins/*
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<p dir="ltr">Look at:</p>
<pre dir="ltr"><code>workspace
jobs
builds
logs
artifacts
Docker data
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<p dir="ltr">If Docker is involved:</p>
<pre dir="ltr"><code>docker system df
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<p dir="ltr">Potential cleanup:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-340"?><ul><li><p dir="ltr">Old Jenkins workspaces</p>
</li><li><p dir="ltr">Old builds</p>
</li><li><p dir="ltr">Old artifacts</p>
</li><li><p dir="ltr">Docker images</p>
</li><li><p dir="ltr">Docker containers</p>
</li><li><p dir="ltr">Package caches</p>
</li><li><p dir="ltr">Log files</p>
</li></ul>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-341"?><p dir="ltr">But I would <strong>not blindly delete files</strong>.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-342"?><p dir="ltr">First determine what is consuming the disk and whether the data is safe to remove.</p>
<p dir="ltr">Long-term prevention:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-343"?><ul><li><p dir="ltr">Jenkins build retention policies</p>
</li><li><p dir="ltr">Workspace cleanup</p>
</li><li><p dir="ltr">Artifact retention</p>
</li><li><p dir="ltr">Docker cleanup</p>
</li><li><p dir="ltr">Log rotation</p>
</li><li><p dir="ltr">Dedicated volumes</p>
</li><li><p dir="ltr">Disk monitoring and alerts</p>
</li></ul>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-344"?><hr>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-345"?><h1 dir="ltr">47. How do you optimize a Jenkins CI/CD pipeline?</h1>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-346"?><p dir="ltr">I would look at the complete pipeline:</p>
<pre dir="ltr"><code>Checkout
   ↓
Build
   ↓
Test
   ↓
Scan
   ↓
Build Image
   ↓
Push
   ↓
Deploy
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<p dir="ltr">Optimization techniques:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-347"?><ul><li><p dir="ltr">Parallelize independent stages.</p>
</li><li><p dir="ltr">Cache dependencies.</p>
</li><li><p dir="ltr">Reuse Docker layers.</p>
</li><li><p dir="ltr">Avoid unnecessary builds.</p>
</li><li><p dir="ltr">Use ephemeral agents where appropriate.</p>
</li><li><p dir="ltr">Optimize Docker image builds.</p>
</li><li><p dir="ltr">Avoid downloading dependencies repeatedly.</p>
</li><li><p dir="ltr">Use artifact repositories.</p>
</li><li><p dir="ltr">Run tests selectively where appropriate.</p>
</li><li><p dir="ltr">Automate deployments.</p>
</li><li><p dir="ltr">Measure stage duration.</p>
</li></ul>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-348"?><p dir="ltr">For example:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-349"?><pre dir="ltr"><code>parallel {
    stage('Unit Tests') { ... }
    stage('Security Scan') { ... }
    stage('Lint') { ... }
}
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-350"?><p dir="ltr">The objective isn't simply "make Jenkins faster"; it's to reduce <strong>lead time while maintaining quality and security</strong>.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-351"?><hr>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-352"?><h1 dir="ltr">48. Continuous Delivery vs Continuous Deployment</h1>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-353"?><h3 dir="ltr">Continuous Delivery</h3>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-354"?><p dir="ltr">Every change is automatically built, tested and made <strong>ready for deployment</strong>.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-355"?><p dir="ltr">Production deployment may require approval.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-356"?><pre dir="ltr"><code>Code
 ↓
Build
 ↓
Test
 ↓
Ready for Production
 ↓
Manual Approval
 ↓
Production
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-357"?><h3 dir="ltr">Continuous Deployment</h3>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-358"?><p dir="ltr">Every validated change is automatically deployed to production.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-359"?><pre dir="ltr"><code>Code
 ↓
Build
 ↓
Test
 ↓
Production
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-360"?><p dir="ltr">Interview answer:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-361"?><blockquote>
<p dir="ltr">Continuous Delivery means software is always in a deployable state, while Continuous Deployment automatically releases validated changes to production.</p>
</blockquote>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-362"?><hr>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-363"?><h1 dir="ltr">49. How do Prometheus and Grafana work together?</h1>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-364"?><p dir="ltr">Prometheus is primarily the <strong>metrics collection and time-series database</strong> component.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-365"?><p dir="ltr">Grafana is the <strong>visualization and dashboarding</strong> layer.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-366"?><p dir="ltr">Architecture:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-367"?><pre dir="ltr"><code>Application / Kubernetes
        |
        v
   Metrics endpoint
        |
        v
    Prometheus
        |
        v
     Grafana
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-368"?><p dir="ltr">Prometheus collects metrics such as:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-369"?><pre dir="ltr"><code>CPU
Memory
Request rate
Error rate
Latency
Pod count
Node metrics
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-370"?><p dir="ltr">Grafana queries Prometheus and displays dashboards.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-371"?><p dir="ltr">Prometheus can also evaluate alerting rules, with Alertmanager commonly used for routing notifications.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-372"?><hr>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-373"?><h1 dir="ltr">50. Describe a P1 production incident and how you prevented recurrence</h1>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-374"?><p dir="ltr">This is one of the most important questions because interviewers are evaluating your <strong>incident-management maturity</strong>, not just technical knowledge.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-375"?><p dir="ltr">Use the STAR structure.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-376"?><p dir="ltr">Example:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-377"?><blockquote>
<p dir="ltr">“We had a production incident where users started receiving HTTP 503 responses shortly after a deployment.</p>
<p dir="ltr">First, we confirmed the issue through monitoring and checked the ALB target health. We found that the new application Pods were running but failing their readiness checks, so they weren't being considered healthy targets.</p>
<p dir="ltr">We checked the Pod events and application logs and discovered that the application was taking longer to initialize because of a dependency connection issue.</p>
<p dir="ltr">As an immediate mitigation, we rolled back the deployment and restored the previous healthy version.</p>
<p dir="ltr">After the service was stable, we performed root-cause analysis. We corrected the readiness configuration, improved startup handling and added validation to the deployment pipeline.</p>
<p dir="ltr">We also added monitoring around readiness failures and deployment-related 5xx errors.</p>
<p dir="ltr">The important lesson was that we shouldn't treat a successful container start as equivalent to application readiness. We improved both our deployment validation and monitoring so the same failure would be detected earlier.”</p>
</blockquote>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-378"?><p dir="ltr">A strong incident answer should contain:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-379"?><pre dir="ltr"><code>Detection
   ↓
Impact assessment
   ↓
Mitigation
   ↓
Root cause
   ↓
Permanent fix
   ↓
Prevention
</code><span><!--portal--><!--comp--><!----><!----><!--/comp--><!--/portal--></span></pre>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-380"?><hr>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-381"?><h1 dir="ltr">The next questions I would prepare</h1>
<p dir="ltr">After these Top 50, I'd study the remaining questions in this order:</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-382"?><ol><li><p dir="ltr"><strong>Kubernetes/EKS deep dive</strong></p>
</li><li><p dir="ltr"><strong>Terraform</strong></p>
</li><li><p dir="ltr"><strong>Docker</strong></p>
</li><li><p dir="ltr"><strong>Jenkins/CI-CD</strong></p>
</li><li><p dir="ltr"><strong>AWS Networking</strong></p>
</li><li><p dir="ltr"><strong>Production troubleshooting</strong></p>
</li><li><p dir="ltr"><strong>IAM + Secrets Manager</strong></p>
</li><li><p dir="ltr"><strong>ALB + Route 53</strong></p>
</li><li><p dir="ltr"><strong>Linux</strong></p>
</li><li><p dir="ltr"><strong>Prometheus/Grafana/Loki/OpenTelemetry</strong></p>
</li><li><p dir="ltr"><strong>Auto Scaling</strong></p>
</li><li><p dir="ltr"><strong>S3</strong></p>
</li><li><p dir="ltr"><strong>Lambda/EventBridge/CloudWatch</strong></p>
</li><li><p dir="ltr"><strong>Git</strong></p>
</li><li><p dir="ltr"><strong>Ansible/Bash/Python</strong></p>
</li><li><p dir="ltr"><strong>Cost optimization</strong></p>
</li><li><p dir="ltr"><strong>Behavioral/project questions</strong></p>
</li></ol>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-383"?><p dir="ltr">The key is <strong>not to memorize 200+ definitions</strong>. For a senior DevOps interview, you should be able to take a scenario like <strong>“EKS is returning 503”</strong>, <strong>“Jenkins disk is full”</strong>, <strong>“private EC2 can't reach the internet”</strong>, or <strong>“deployment caused an outage”</strong> and explain your investigation logically, with commands and architecture.</p>
<?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-block-384"?><p dir="ltr">If you want, I can continue with <strong>Part 2: 100+ detailed Kubernetes/EKS interview answers</strong>, including <code>kubectl</code> commands, real production scenarios, troubleshooting decision trees, and follow-up questions interviewers typically ask.</p>
<?end ?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-committed-tail"?><?end ?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?start name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending"?><?marker name="assistant-pending-b5575fdf-df70-49ab-bcac-8f6321190865-pending-tail"?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?><?end ?></body></html><!--EndFragment-->
</body>
</html>