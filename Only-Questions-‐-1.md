# Consolidated DevOps Interview Questions — Complete List

## General / Introduction

1. Can you introduce yourself?
2. How do you start your day as a DevOps engineer?
3. What are your day-to-day responsibilities as a DevOps engineer?
4. What major challenges have you faced while working as a DevOps engineer?
5. What have you learned from a major incident or mistake?
6. What kind of learning have you achieved during your DevOps experience?
7. Can you explain one major issue you faced in your project and how you resolved it?

## CI/CD

8. What do you understand by CI/CD?
9. What is Continuous Integration?
10. What is Continuous Delivery?
11. What is Continuous Deployment?
12. What is the difference between Continuous Delivery and Continuous Deployment?
13. Can you explain the complete CI/CD process from developer code commit to production deployment?
14. What kind of CI/CD tools have you worked with?
15. What kind of Jenkins pipelines have you developed?
16. What is a multi-stage Jenkins pipeline?
17. What is a scripted Jenkins pipeline?
18. What is a declarative Jenkins pipeline?
19. What different stages have you used in Jenkins pipelines?
20. What stages would you normally include in a CI/CD pipeline?
21. How do you perform source-code checkout in Jenkins?
22. How do you perform testing in Jenkins?
23. How do you perform static code analysis in Jenkins?
24. How do you perform security scanning in Jenkins?
25. How do you build artifacts in Jenkins?
26. How do you build Docker images from Jenkins?
27. How do you deploy an application to Kubernetes through Jenkins?
28. How do you implement DevSecOps in a Jenkins pipeline?
29. Which security tools have you used in your CI/CD pipeline?
30. How do you manage artifacts in a CI/CD pipeline?
31. How do you manage sensitive information in Jenkins?
32. How do you store credentials in Jenkins?
33. How do you call Jenkins credentials from a pipeline?
34. How do you use environment variables for Jenkins credentials?
35. How do you implement approval before production deployment?
36. How can you reduce deployment time?
37. How would you reduce deployment time by 20%?
38. How would you optimize a CI/CD pipeline?
39. What is GitOps?
40. What is Argo CD?
41. How does Argo CD work?
42. How does Argo CD implement Continuous Delivery?
43. How would you integrate Jenkins with Argo CD?

## Git / GitHub / Branching

44. What branching strategy do you follow?
45. What is a feature branch?
46. What is a development branch?
47. What is a main/master branch?
48. What is a hotfix branch?
49. How do you handle a production bug?
50. How do you perform a hotfix deployment?
51. Where should the hotfix code be merged?
52. How do you merge hotfix changes into the main branch?
53. How do you maintain different versions of your application?
54. Do you use Git tags?
55. What is Git tagging?
56. How do you differentiate between different versions of code?
57. How can you identify changes between two versions of code?
58. How do you check Git history?
59. How do you identify which code was present in an older version?
60. What happens when new code is merged into the main branch?
61. How do you manage releases using Git?
62. What is your Git branching and release strategy?

## AWS — General

63. What AWS services have you worked with?
64. Which AWS services have you used in your projects?
65. What AWS compute services have you worked with?
66. What AWS networking services have you worked with?
67. What AWS storage services have you worked with?
68. What AWS database services have you worked with?
69. What AWS messaging services have you worked with?
70. What AWS serverless services have you worked with?

## EC2

71. What is Amazon EC2?
72. How do you differentiate between a public and private EC2 instance?
73. How do you determine whether an EC2 instance is in a public or private subnet?
74. How do you determine whether a subnet is public or private?
75. What does `0.0.0.0/0` mean in a route table?
76. What does `0.0.0.0/0` represent?
77. How does an Internet Gateway make a subnet public?
78. How can you automate software installation whenever an EC2 instance is launched?
79. How can you automatically install Git, Python, Jenkins, or other prerequisites when an EC2 instance starts?
80. What is EC2 User Data?
81. How would you use User Data for EC2 automation?
82. Suppose you launch an EC2 instance every day and need the same software installed every time. How would you automate it?
83. Can you make an EC2 instance private without modifying its route table?
84. How can you remove the public IP address from an EC2 instance?
85. How does an EC2 instance receive a public IP address?
86. What is an ENI in AWS?
87. What is an Elastic Network Interface?
88. What is the relationship between an EC2 instance and an ENI?
89. How are private and public IP addresses assigned to an EC2 instance?
90. Can an EC2 instance have multiple ENIs?
91. Can multiple EC2 instances share the same ENI?
92. How can you disable the public IP address associated with an EC2 instance?
93. What happens when an EC2 instance does not have a public IP address?
94. How would you make an EC2-based application highly available?
95. How would you scale an EC2-based application?

## VPC / Networking

96. What is a VPC?
97. How would you explain a VPC to a non-technical person?
98. What is a public subnet?
99. What is a private subnet?
100. What is the difference between a public and private subnet?
101. How do you identify a public subnet?
102. How do you identify a private subnet?
103. What is an Internet Gateway?
104. What is a NAT Gateway?
105. Where should a NAT Gateway be created?
106. Should a NAT Gateway be created in a public or private subnet?
107. Why is a NAT Gateway created in a public subnet?
108. How can a private subnet access the internet?
109. How can a private EC2 instance download data from the internet?
110. How can a database in a private subnet download data from the internet?
111. What route-table configuration is required for a private subnet to use a NAT Gateway?
112. What is a Network ACL?
113. What is a Security Group?
114. What is the difference between a Security Group and a Network ACL?
115. What is VPC Peering?
116. When would you use VPC Peering?
117. What is a Transit Gateway?
118. When would you use Transit Gateway?
119. What is the difference between VPC Peering and Transit Gateway?
120. When would you use VPC Peering instead of Transit Gateway?
121. How can two VPCs communicate with each other?
122. How can two VPCs in different AWS accounts communicate?
123. How can an application in one AWS account communicate with a database in another AWS account?
124. How can an application in one VPC communicate with a database in another VPC?
125. How would you connect AWS to an on-premises data center?
126. What is the purpose of a Transit Gateway in a hybrid architecture?
127. What is CIDR?
128. What is a subnet CIDR?
129. How do route tables work in AWS?
130. What is the difference between a route table and a subnet?
131. How does traffic flow from a private subnet to the internet?

## Route 53 / DNS

132. What is Amazon Route 53?
133. How does DNS resolution work?
134. How does a domain name reach an AWS Load Balancer?
135. If a user enters `example.com` in a browser, how does the request reach the application?
136. Where would you configure DNS resolution in AWS?
137. Which Route 53 record would you use to point a domain to a Load Balancer?
138. What is an A record?
139. What is a CNAME record?
140. What is the difference between an A record and a CNAME record?
141. How does Route 53 resolve a domain to an ALB?
142. What is Route 53 failover routing?
143. What is DNS failover?
144. How would you configure a primary and secondary server using Route 53?
145. What happens when the primary endpoint becomes unhealthy in Route 53 failover routing?

## S3

146. What is Amazon S3?
147. What are the different features of S3?
148. How do you secure an S3 bucket?
149. What is an S3 bucket policy?
150. What is an S3 object?
151. What is S3 CORS?
152. What is a pre-signed URL?
153. How can you provide temporary access to an S3 object?
154. How can you provide access to only one object in a private S3 bucket?
155. How can you provide access to an S3 object for only five minutes?
156. How can you provide access to one object without making the entire bucket public?
157. How can you trigger Lambda when an object is uploaded to S3?
158. What S3 events can trigger Lambda?
159. How would you implement an event-driven architecture using S3?
160. What is an S3 Lifecycle Rule?
161. How can you automatically delete objects after six months?
162. How can you delete only PDF files after six months?
163. How can you automatically archive old S3 data?
164. What is S3 Glacier?
165. What is S3 Glacier Deep Archive?
166. How can you move infrequently accessed data to Glacier?
167. What is S3 versioning?
168. What is S3 replication?
169. What is Cross-Region Replication?
170. What is cross-account S3 access?
171. How can you copy objects between S3 buckets in different AWS accounts?
172. How would you migrate customer data from one AWS account to another?
173. How would you handle S3 data when a customer's contract ends?
174. How would you store data for multiple customers securely in S3?
175. What is the difference between S3 Lifecycle Rules and S3 Replication?

## IAM / Security

176. What is AWS IAM?
177. What is an IAM Role?
178. What is an IAM Policy?
179. What is an IAM Permission Boundary?
180. What is the purpose of a Permission Boundary?
181. How does a Permission Boundary work?
182. What is the difference between an IAM Policy and a Permission Boundary?
183. Why would you use a Permission Boundary?
184. How do you securely manage credentials in AWS?
185. How do you manage secrets in a DevOps environment?
186. What is AWS Secrets Manager?
187. What is the difference between Secrets Manager and Kubernetes Secrets?
188. What is the difference between Secrets Manager and ConfigMap?
189. Where would you store database passwords?
190. Where would you store TLS certificates and private keys?
191. How do you rotate secrets?
192. How do you rotate a database password stored in Secrets Manager?
193. How can secret rotation be automated?
194. How can AWS Lambda be used for secret rotation?
195. How do you securely provide secrets to an application?

## Auto Scaling

196. What is an Auto Scaling Group?
197. Why do we use Auto Scaling Groups?
198. What are the different scaling policies available in AWS Auto Scaling?
199. What is target tracking scaling?
200. What is step scaling?
201. What is scheduled scaling?
202. What is simple scaling?
203. What metrics can be used for Auto Scaling?
204. Can CPU utilization be used for Auto Scaling?
205. Can memory utilization be used for Auto Scaling?
206. Can network utilization be used for Auto Scaling?
207. What are custom metrics in Auto Scaling?
208. What is a cooldown period?
209. What is scaling out?
210. What is scaling in?
211. How does target tracking work?
212. How does step scaling work?
213. How does scheduled scaling work?
214. What happens if a scheduled scale-down occurs while CPU utilization is high?
215. If ten instances are running because of high CPU and a scheduled policy says to scale down to two, what happens?
216. Which Auto Scaling policy takes precedence when multiple scaling policies are active?
217. How would you design Auto Scaling for an application with predictable traffic during business hours?

## Load Balancer

218. What is an AWS Load Balancer?
219. What is an Application Load Balancer?
220. What is a Target Group?
221. What is a Load Balancer health check?
222. How does a Load Balancer distribute traffic?
223. What happens when a target becomes unhealthy?
224. How would you troubleshoot an unhealthy target group?
225. What would you check when a target in an ALB target group becomes unhealthy?
226. What health-check endpoint would you configure for an application?
227. How does an ALB route traffic to Kubernetes?
228. What is path-based routing?
229. How does an ALB perform path-based routing?
230. How do multiple target groups work with a Load Balancer?

## Kubernetes — Fundamentals

231. What is Kubernetes?
232. Why do we use Kubernetes?
233. What is Kubernetes orchestration?
234. What is a Kubernetes cluster?
235. What is a Kubernetes node?
236. What is a Kubernetes Pod?
237. What is a Kubernetes Deployment?
238. What is a Kubernetes Service?
239. What is a Kubernetes Namespace?
240. What is an Ingress?
241. What is an Ingress Controller?
242. How does Kubernetes manage the lifecycle of containers?
243. How does Kubernetes maintain the desired state?
244. What is the difference between a Pod and a container?
245. What is the difference between a Deployment and a Pod?
246. How does a Kubernetes Service route traffic to Pods?
247. How does an Ingress route traffic to a Service?

## Kubernetes Probes

248. What are Kubernetes probes?
249. What is a liveness probe?
250. What is a readiness probe?
251. What is the difference between liveness and readiness probes?
252. Why do we use liveness probes?
253. Why do we use readiness probes?
254. What happens when a liveness probe fails?
255. What happens when a readiness probe fails?
256. How would you configure health checks for a Kubernetes application?

## Kubernetes Secrets / ConfigMaps

257. What is a Kubernetes Secret?
258. What is a ConfigMap?
259. What is the difference between a Secret and ConfigMap?
260. When should you use Secrets?
261. When should you use ConfigMaps?
262. Can sensitive information be stored in ConfigMaps?
263. Why should sensitive information not be stored in ConfigMaps?
264. How are Kubernetes Secrets encoded?
265. Is Base64 encryption?
266. How would you securely store certificates in Kubernetes?
267. Would you use Kubernetes Secrets, ConfigMaps, or AWS Secrets Manager for certificates?
268. How would you integrate AWS Secrets Manager with Kubernetes?

## Kubernetes Troubleshooting

269. Have you faced an `ImagePullBackOff` error?
270. What causes an `ImagePullBackOff` error?
271. How would you troubleshoot an `ImagePullBackOff` error?
272. What commands would you use to troubleshoot an `ImagePullBackOff` error?
273. How would you check Pod logs?
274. How would you describe a Kubernetes Pod?
275. What information does `kubectl describe pod` provide?
276. How would you troubleshoot a Pod that is not starting?
277. How would you troubleshoot a Pod stuck in `Pending` state?
278. How would you troubleshoot a Pod stuck in `CrashLoopBackOff`?
279. How would you troubleshoot a Kubernetes application that is not reachable?

## Kubernetes RBAC

280. What is Kubernetes RBAC?
281. What is Role-Based Access Control?
282. What is a Kubernetes Role?
283. What is a RoleBinding?
284. What is a ServiceAccount?
285. How do Role, RoleBinding, and ServiceAccount work together?
286. How would you give a user read-only access to Kubernetes resources?
287. How would you give a Pod permission to access a Kubernetes resource?

## Kubernetes Deployment Strategies

288. How do you achieve zero-downtime deployment?
289. What is a Rolling Update?
290. How does a Rolling Update work?
291. What is Blue-Green Deployment?
292. How does Blue-Green Deployment work?
293. What is Canary Deployment?
294. How does Canary Deployment work?
295. What is the difference between Rolling, Blue-Green, and Canary deployment?
296. Which deployment strategy have you implemented in your project?
297. How would you roll back a Kubernetes deployment?
298. How does Kubernetes maintain zero downtime during a Rolling Update?

## Kubernetes Networking

299. What are Kubernetes Network Policies?
300. How do Kubernetes Network Policies work?
301. How can you prevent Pods in one namespace from communicating with Pods in another namespace?
302. How can you restrict ingress traffic between namespaces?
303. How can you restrict egress traffic between namespaces?
304. What is the default network communication behavior between Kubernetes Pods?
305. How would you isolate two namespaces from each other?

## Kubernetes Scheduling

306. What is Kubernetes scheduling?
307. What is Node Affinity?
308. What is Node Selector?
309. What is Taints and Tolerations?
310. What is the difference between Node Affinity and Node Selector?
311. How would you schedule specific Pods onto specific worker nodes?
312. How would you ensure critical Pods run only on high-capacity nodes?
313. How would you make sure login, profile, and home-page Pods run on specific nodes?
314. What is `requiredDuringSchedulingIgnoredDuringExecution`?
315. What is `preferredDuringSchedulingIgnoredDuringExecution`?
316. What is the difference between required and preferred node affinity?
317. How would you ensure critical workloads remain available?

## EKS

318. What is Amazon EKS?
319. Why would you use EKS?
320. How do you deploy applications to EKS?
321. How does AWS Load Balancer integrate with EKS?
322. How do you monitor an EKS cluster?
323. What is EKS Container Insights?
324. How would you troubleshoot an application running on EKS?

## Docker

325. What is Docker?
326. Why do we use Docker?
327. What is a Docker image?
328. What is a Docker container?
329. Why are Docker containers lightweight?
330. Why is containerization called OS-level virtualization?
331. How is Docker different from a virtual machine?
332. What are the advantages of containers?
333. What is a Dockerfile?
334. What is a multi-stage Dockerfile?
335. Why do we use multi-stage Docker builds?
336. How does a multi-stage Docker build work?
337. How do you optimize a Docker image?
338. What is the difference between Alpine, Slim, and full-size images?
339. What problems can occur when using Alpine images?
340. How do you handle missing dependencies in Alpine or Slim images?
341. What are Docker layers?
342. How does Docker layer caching work?
343. What is Docker networking?
344. What are the different types of Docker networks?
345. What is the default Docker network?
346. What is a Bridge network?
347. What is a Host network?
348. What is a None network?
349. What is an Overlay network?
350. What is the difference between Bridge, Host, None, and Overlay networks?
351. When would you use the Host network?
352. When would you use the None network?
353. When would you use the Overlay network?
354. Can you delete a Docker image while its container is running?
355. What happens if you delete an image used by a running container?
356. Can a running container continue after its image is deleted?
357. How would you remove a Docker image that is being used by a container?

## Terraform

358. What is Terraform?
359. Why do we use Terraform?
360. What is Infrastructure as Code?
361. What is a Terraform resource?
362. What is a Terraform data block?
363. What is the difference between a resource and a data block?
364. How can Terraform fetch details of existing AWS infrastructure?
365. If a VPC already exists in AWS, how can Terraform retrieve its details?
366. If you know only the VPC name, how can Terraform retrieve the VPC ID?
367. How can Terraform retrieve an existing subnet ID?
368. How can Terraform retrieve existing AWS resources without importing them?
369. What is Terraform import?
370. When would you use Terraform import?
371. Do you need to import an existing VPC if you only want to reference it?
372. How do Terraform data sources work?
373. How do you pass a VPC ID to an EC2 resource using a data block?
374. How do you pass the output of one Terraform module to another?
375. What are Terraform variables?
376. What are Terraform outputs?
377. How do you use Terraform module outputs?
378. What is `count` in Terraform?
379. What is `for_each` in Terraform?
380. What is the difference between `count` and `for_each`?
381. When would you use `for_each`?
382. When would you use `count`?
383. How would you create multiple EC2 instances using `for_each`?
384. How would you create multiple EC2 instances using `count`?
385. How do you manage multiple environments using Terraform?
386. How do you manage Terraform state for development, staging, and production?
387. What is Terraform state?
388. Why is Terraform state important?
389. Why should different environments not use the same state file?
390. What are Terraform workspaces?
391. How do Terraform workspaces help manage multiple environments?
392. What are the alternatives to Terraform workspaces for environment management?
393. How would you structure Terraform directories for multiple environments?
394. How would you store Terraform state remotely?
395. How would you secure a Terraform state file?

## Linux

396. How do you check CPU utilization on a Linux server?
397. How do you check memory utilization on a Linux server?
398. How do you check disk utilization on a Linux server?
399. What command do you use to check memory usage?
400. What command do you use to check disk space?
401. What command do you use to check directory size?
402. What is the difference between `df -h` and `du -h`?
403. What is the `free -h` command?
404. What is the `top` command?
405. What is the `htop` command?
406. How do you identify processes consuming high CPU?
407. How do you identify processes consuming high memory?
408. What is `ps aux`?
409. How would you sort processes by CPU usage?
410. How would you sort processes by memory usage?
411. What is Linux load average?
412. How do you interpret load average?
413. How do you determine whether high load is caused by CPU or I/O?
414. How would you troubleshoot a slow Linux server?
415. What steps would you follow when a Linux server becomes slow?
416. How would you troubleshoot high CPU utilization?
417. How would you troubleshoot high memory utilization?
418. How would you troubleshoot high disk utilization?
419. What is the `chown` command?
420. What is the purpose of `chown`?
421. How do you change file ownership?
422. How do you change group ownership?
423. What is the difference between ownership and permissions in Linux?
424. What happens when you execute an SSH command?
425. How does SSH work?
426. How does SSH authentication work?
427. How does SSH key-based authentication work?
428. What is a private key?
429. What is a public key?
430. Where is the public key stored on a Linux server?
431. What happens if the SSH private key is missing?

## Monitoring / Prometheus / Grafana

432. What is Prometheus?
433. What is Grafana?
434. How have you implemented Grafana?
435. How have you implemented Prometheus?
436. How do you collect Kubernetes metrics?
437. How does Prometheus collect metrics from Kubernetes?
438. What is Node Exporter?
439. What is a Prometheus Operator?
440. Why would you use a Prometheus Operator?
441. How does Prometheus send data to Grafana?
442. How do you configure Prometheus as a Grafana data source?
443. What is Loki?
444. What is Promtail?
445. How do Loki and Promtail work together?
446. What is OpenTelemetry?
447. What is an OpenTelemetry Collector?
448. Have you used OpenTelemetry Collector?
449. What is the difference between Prometheus and OpenTelemetry?
450. What is AWS Container Insights?
451. How would you monitor an EKS cluster?
452. How would you monitor application logs and metrics in Kubernetes?

## CloudWatch / EventBridge

453. What is Amazon CloudWatch?
454. What is a CloudWatch Alarm?
455. What is a CloudWatch Event?
456. What is Amazon EventBridge?
457. What is the difference between CloudWatch Alarm and CloudWatch Events?
458. What is the difference between CloudWatch Events and EventBridge?
459. How do you create a CloudWatch Alarm?
460. What is a CloudWatch threshold?
461. What happens when a CloudWatch Alarm threshold is breached?
462. How can EventBridge trigger Lambda?
463. How can EventBridge be used in an event-driven architecture?

## Lambda

464. What is AWS Lambda?
465. How can Lambda be triggered by S3?
466. How can Lambda be triggered by EventBridge?
467. How can Lambda work with SNS?
468. How can Lambda work with SQS?
469. What backend services have you used with Lambda?
470. How would you design an event-driven architecture using Lambda?
471. How can S3, SQS, SNS, Lambda, Step Functions, and ECS work together?
472. How would you process an S3 upload using Lambda?

## Architecture / Scenario-Based

473. How would you design a highly available application on AWS?
474. How would you design a scalable application on AWS?
475. How would you design a highly available and scalable application using EC2?
476. How would you design a highly available and scalable application using EKS?
477. When would you choose EC2 instead of Kubernetes?
478. When would you choose Kubernetes instead of EC2?
479. When should an application be deployed on EC2?
480. When should an application be deployed on Kubernetes?
481. How do you decide between a monolithic application and microservices?
482. What is a monolithic application?
483. What is a microservices architecture?
484. How would you containerize a microservices application?
485. Why would you use Kubernetes for microservices?
486. How would you design a production-grade DevOps architecture?
487. How would you design a complete architecture from source code to production monitoring?
488. How would you design an event-driven architecture on AWS?
489. How would you design a multi-account AWS architecture?
490. How would you securely manage multiple customers in AWS?
491. How would you migrate data when a customer leaves the platform?
492. How would you handle a production deployment failure?
493. How would you handle an accidental deployment to the wrong environment?
494. How would you prevent engineers from accidentally deploying to production?
495. How would you implement deployment approvals?
496. How would you implement zero-downtime deployment?
497. How would you implement automatic rollback?
498. How would you troubleshoot an application that is unavailable after deployment?
499. How would you troubleshoot an application that is slow in production?
500. How would you troubleshoot an application that cannot connect to its database?
501. How would you troubleshoot an application that cannot access the internet from a private subnet?
502. How would you troubleshoot an application that cannot pull a Docker image?
503. How would you troubleshoot an unhealthy Load Balancer target?
504. How would you troubleshoot a Kubernetes Pod that is not receiving traffic?
505. How would you design disaster recovery and failover for an AWS application?
