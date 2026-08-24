# Consolidated DevOps Interview Questions

## 1. Introduction & General

1. Can you introduce yourself?
2. How do you start your day as a DevOps engineer?
3. What are your day-to-day responsibilities as a DevOps engineer?
4. What major challenges have you faced while working as a DevOps engineer?
5. What have you learned from a major incident or mistake?

## 2. AWS & EC2

6. What AWS services have you worked with?
7. How do you differentiate between a public and private subnet?
8. What does `0.0.0.0/0` mean in an AWS route table?
9. How do you automate the installation of packages or prerequisites whenever an EC2 instance is launched?
10. How can you make an EC2 instance private if it is currently running in a public subnet without modifying the route table?
11. What is an ENI (Elastic Network Interface)?
12. How are private and public IP addresses associated with an EC2 instance?
13. How can you disable the public IP address associated with an EC2 instance?
14. Can multiple EC2 instances share the same ENI?
15. How would you make an application highly available and scalable on AWS?
16. What are the different scaling policies available in an Auto Scaling Group?
17. What is the difference between target tracking, step scaling, and scheduled scaling?
18. If a scheduled scaling policy says to scale down at 6 PM but CPU utilization is still high, what happens?
19. What is the purpose of a cooldown period in an Auto Scaling Group?

## 3. AWS Networking

20. What is a VPC?
21. How would you explain a VPC to a non-technical person?
22. What is the difference between a public subnet and a private subnet?
23. What is a NAT Gateway?
24. Where should a NAT Gateway be created—in a public subnet or a private subnet?
25. How can resources in a private subnet access the internet?
26. How can a database/application in a private subnet download data from the internet?
27. What is VPC Peering?
28. When would you use VPC Peering?
29. What is a Transit Gateway?
30. When would you use a Transit Gateway instead of VPC Peering?
31. How can an application in one AWS account communicate with a database in another AWS account and another VPC?
32. What is a Network ACL?
33. What is the difference between a Security Group and a Network ACL?

## 4. Route 53 & DNS

34. How does DNS resolution work when a user accesses `example.com`?
35. How would you configure Route 53 to route a domain to an AWS Load Balancer?
36. What is the difference between an A record and a CNAME record?
37. What is Route 53 DNS failover?
38. How would you configure a failover strategy using Route 53?

## 5. S3

39. How can you provide temporary access to only one object in a private S3 bucket?
40. How can you give a user temporary access to an S3 object for only five minutes?
41. What is an S3 pre-signed URL?
42. What is S3 CORS?
43. How can you trigger a Lambda function when an object is uploaded to S3?
44. What are different ways to implement event-driven processing with S3?
45. What is an S3 Lifecycle Rule?
46. How would you automatically delete PDF files after six months?
47. How would you automatically move infrequently accessed S3 data to Glacier or Deep Archive?
48. How can you copy data from an S3 bucket in one AWS account to a bucket in another AWS account?
49. What is S3 Cross-Region Replication?
50. What is the difference between S3 Cross-Region Replication and cross-account S3 access?
51. How would you securely store customer data in S3?
52. How would you handle the data of a customer whose contract has ended?

## 6. IAM & Security

53. What is an IAM Permission Boundary?
54. Why would you use a Permission Boundary?
55. What is the difference between IAM policies, roles, and Permission Boundaries?
56. How do you manage sensitive credentials in Jenkins?
57. How do you access Jenkins credentials securely inside a Jenkins pipeline?
58. What is AWS Secrets Manager?
59. When would you use Kubernetes Secrets, ConfigMaps, or AWS Secrets Manager?
60. How would you rotate a database password stored in AWS Secrets Manager?
61. How can you automate secret rotation?
62. How should TLS certificates and private keys be stored securely?

## 7. CI/CD & Jenkins

63. What is CI/CD?
64. What is the difference between Continuous Delivery and Continuous Deployment?
65. What types of Jenkins pipelines have you worked with?
66. What stages would you typically include in a Jenkins pipeline?
67. Can you explain the complete CI/CD process from developer code commit to production deployment?
68. How do you implement static code analysis in a CI/CD pipeline?
69. How do you perform security scanning in a CI/CD pipeline?
70. How do you build and publish Docker images from Jenkins?
71. How do you deploy an application to Kubernetes through Jenkins?
72. How do you manage artifacts in a CI/CD pipeline?
73. How do you implement approvals before production deployment?
74. What is a multi-stage Jenkins pipeline?
75. How would you optimize a CI/CD pipeline to reduce deployment time?

## 8. Git & Branching

76. What branching strategy do you follow?
77. What is a feature branch?
78. What is a hotfix branch?
79. How would you handle a production bug after version 1.0 has already been deployed?
80. How would you perform a hotfix deployment?
81. After fixing a production issue, which branches should receive the hotfix?
82. How do you maintain and identify different versions of your application?
83. What is Git tagging?
84. How can you determine what changes were introduced between two versions?
85. How do you view the Git history?

## 9. Kubernetes

86. What is Kubernetes?
87. Why do we use Kubernetes?
88. What is a Kubernetes Pod?
89. What is a Kubernetes Namespace?
90. How can you prevent Pods in one namespace from communicating with Pods in another namespace?
91. What are Kubernetes Network Policies?
92. What are liveness and readiness probes?
93. What is the difference between a liveness probe and a readiness probe?
94. What are Kubernetes Secrets and ConfigMaps?
95. What is the difference between Kubernetes Secrets and ConfigMaps?
96. How would you troubleshoot an `ImagePullBackOff` error?
97. What commands would you use to troubleshoot an `ImagePullBackOff` error?
98. What is RBAC in Kubernetes?
99. What are Role, RoleBinding, and ServiceAccount in Kubernetes?
100. How do you implement zero-downtime deployments in Kubernetes?
101. What is a Rolling Update?
102. How does a Kubernetes Rolling Update work?
103. What is Blue-Green Deployment?
104. What is Canary Deployment?
105. What is the difference between Rolling, Blue-Green, and Canary deployments?
106. How would you schedule specific Pods on specific worker nodes?
107. What is Node Affinity?
108. What is the difference between `requiredDuringSchedulingIgnoredDuringExecution` and `preferredDuringSchedulingIgnoredDuringExecution`?
109. How would you ensure critical application Pods always run on high-capacity nodes?

## 10. Kubernetes Application Traffic Flow

110. How does a request flow from a user's browser to a Pod running inside an EKS cluster?
111. How does Route 53 resolve a domain name to an AWS Load Balancer?
112. What role does an Ingress Controller play in Kubernetes?
113. How does an AWS Application Load Balancer route traffic to Kubernetes Pods?
114. What is path-based routing?
115. What is the role of a Kubernetes Service in routing traffic to Pods?
116. How would you troubleshoot an unhealthy target in an AWS Load Balancer target group?

## 11. Docker

117. What is Docker?
118. Why are containers considered lightweight?
119. How is containerization different from traditional virtualization?
120. What is a Docker image?
121. What is a Docker container?
122. What happens if you try to delete a Docker image that is being used by a running container?
123. Can you delete a Docker image while its container is running?
124. What are the different types of Docker networking?
125. What is the default Docker network?
126. What is the difference between Bridge, Host, None, and Overlay networks?
127. What is a multi-stage Dockerfile?
128. Why would you use a multi-stage Docker build?
129. How can you optimize a Docker image?
130. What problems can occur when using Alpine or Slim base images?

## 12. Terraform

131. What is Terraform?
132. What is a Terraform data block?
133. How can Terraform retrieve information about existing AWS infrastructure?
134. If a VPC already exists and you only know its name, how can Terraform retrieve its VPC ID?
135. What is the difference between a Terraform resource block and a data block?
136. What is `terraform import`?
137. When would you use `terraform import`?
138. How do you pass the output of one Terraform module to another module?
139. What is a Terraform output?
140. What are Terraform variables?
141. What is the difference between `count` and `for_each`?
142. When would you use `for_each` instead of `count`?
143. How would you create multiple EC2 instances with the same configuration using Terraform?
144. How would you manage Terraform state for development, staging, and production environments?
145. What are Terraform workspaces?
146. What are the advantages and disadvantages of using Terraform workspaces?
147. How would you structure Terraform code for multiple environments?
148. How would you store Terraform state remotely?
149. Why should Terraform state not be overwritten or shared incorrectly between environments?

## 13. Linux

150. How do you check CPU utilization on a Linux server?
151. How do you check memory utilization on a Linux server?
152. How do you check disk usage on a Linux server?
153. What is the difference between `df -h` and `du -h`?
154. What is the `top` command used for?
155. What is the `htop` command used for?
156. How would you troubleshoot a slow-performing Linux server?
157. How do you identify which process is consuming the most CPU?
158. How do you identify which process is consuming the most memory?
159. What is load average in Linux?
160. How do you determine whether high load average is caused by CPU or I/O?
161. What is the `ps aux` command?
162. What is the `chown` command?
163. What is the difference between file ownership and file permissions?
164. What happens technically when you execute an SSH command to connect to a Linux server?
165. How does SSH authentication work using a private key?

## 14. Monitoring & Observability

166. What is Prometheus?
167. What is Grafana?
168. How have you implemented Prometheus and Grafana in Kubernetes?
169. How does Prometheus collect metrics from a Kubernetes cluster?
170. What is Node Exporter?
171. How does Grafana receive data from Prometheus?
172. What is Loki?
173. What is Promtail?
174. What is a Prometheus Operator?
175. Why would you use an Operator in Kubernetes?
176. What is OpenTelemetry?
177. Have you used an OpenTelemetry Collector?
178. What is the difference between Prometheus monitoring and OpenTelemetry?
179. What is AWS Container Insights?
180. How would you monitor an EKS cluster?

## 15. AWS CloudWatch

181. What is a CloudWatch Alarm?
182. What is a CloudWatch Event?
183. What is Amazon EventBridge?
184. What is the difference between CloudWatch Alarms and EventBridge?
185. How can EventBridge trigger a Lambda function?
186. How would you design an event-driven architecture using S3, SQS, SNS, Lambda, and ECS?

## 16. AWS Lambda

187. What is AWS Lambda?
188. How can you trigger a Lambda function from S3?
189. What backend services have you used with Lambda?
190. How can SNS, SQS, and Lambda work together?
191. How would you design a serverless event-driven workflow?

## 17. Scenario-Based Questions

192. A private application needs to download images from the internet. How would you design the network?
193. An application and database are located in different AWS accounts and VPCs. How would you enable communication?
194. A private S3 bucket contains thousands of objects, but you need to provide temporary access to only one object. How would you implement it?
195. You need to automatically delete specific S3 objects after six months. How would you implement it?
196. A production application has a bug immediately after deployment. How would you safely roll back?
197. A Kubernetes Pod is stuck in `ImagePullBackOff`. How would you troubleshoot it?
198. An AWS Load Balancer target is unhealthy. What would you check?
199. A Linux server suddenly becomes slow. What troubleshooting steps would you follow?
200. You accidentally execute `kubectl apply` against the wrong environment and cause downtime. How would you prevent this from happening again?
201. How would you reduce deployment time by 20%?
202. How would you design a highly available and scalable application using AWS and Kubernetes?
203. How would you ensure critical Pods remain available even when other workloads experience heavy traffic?
204. How would you securely manage secrets across AWS, Jenkins, and Kubernetes?
205. How would you design a complete production-grade DevOps architecture from source code to monitoring?
