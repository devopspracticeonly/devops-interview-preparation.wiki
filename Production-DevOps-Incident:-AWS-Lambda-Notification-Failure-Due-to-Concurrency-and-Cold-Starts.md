<html>
<body>
<!--StartFragment--><html><head></head><body><div><div></div><div><div><h1><span>Production </span><span>DevOps </span><span>Incident: </span><span>AWS </span><span>Lambda </span><span>Notification </span><span>Failure </span><span>Due </span><span>to </span><span>Concurrency </span><span>and </span><span>Cold </span><span>Starts</span></h1><p><span>Let's </span><span>take </span><span>a </span><span>real-world </span><span>production </span><span>scenario </span><span>where </span><span>one </span><span>AWS </span><span>Lambda </span><span>function </span><span>sends </span><span>a </span><span>notification, </span><span>triggers </span><span>another </span><span>Lambda </span><span>function, </span><span>but </span><span>the </span><span>second </span><span>Lambda </span><span>does </span><span>not </span><span>generate </span><span>or </span><span>deliver </span><span>the </span><span>notification.</span></p><p><span>The </span><span>key </span><span>point </span><span>is </span><span>that </span><span><span>a </span><span>Lambda </span><span>cold </span><span>start </span><span>and </span><span>a </span><span>Lambda </span><span>concurrency </span><span>error </span><span>are </span><span>two </span><span>different </span><span>issues</span></span><span>. </span><span>A </span><span>cold </span><span>start </span><span>can </span><span>increase </span><span>latency, </span><span>while </span><span>concurrency </span><span>limits, </span><span>throttling, </span><span>asynchronous </span><span>delivery </span><span>failures, </span><span>or </span><span>application </span><span>errors </span><span>can </span><span>prevent </span><span>a </span><span>notification </span><span>from </span><span>being </span><span>generated.</span></p><h2><span>1. </span><span>Production </span><span>architecture</span></h2><div><div><p><span><span>Application </span><span>/ </span><span>CloudWatch </span><span>Event </span><span>/ </span><span>API</span></span></p><p><span>An </span><span>event </span><span>occurs </span><span>in </span><span>production</span></p></div><div></div><div><p><span><span>Lambda </span><span>A </span><span>— </span><span>Event </span><span>Processor</span></span></p><p><span>Processes </span><span>event </span><span>and </span><span>invokes </span><span>Lambda </span><span>B</span></p></div><div><p><span>Invoke </span><span>/ </span><span>asynchronous </span><span>event</span></p></div><div><p><span><span>Lambda </span><span>B </span><span>— </span><span>Notification </span><span>Service</span></span></p><p><span>Creates </span><span>and </span><span>sends </span><span>email, </span><span>SMS, </span><span>or </span><span>alert</span></p></div><div></div><div><p><span><span>Amazon </span><span>SNS </span><span>/ </span><span>SES </span><span>/ </span><span>External </span><span>Notification </span><span>API</span></span></p><p><span>Notification </span><span>delivered </span><span>to </span><span>the </span><span>destination</span></p></div></div><h3><span>What </span><span>went </span><span>wrong?</span></h3><p><span>For </span><span>example:</span></p><ul><li><div><div><p><span>Lambda </span><span>A </span><span>receives </span><span>1,000 </span><span>events </span><span>within </span><span>a </span><span>short </span><span>period.</span></p></div></div></li><li><div><div><p><span>Lambda </span><span>A </span><span>invokes </span><span>Lambda </span><span>B </span><span>for </span><span>each </span><span>event.</span></p></div></div></li><li><div><div><p><span>Lambda </span><span>B </span><span>has </span><span>a </span><span>reserved </span><span>concurrency </span><span>limit </span><span>of </span><span>10.</span></p></div></div></li><li><div><div><p><span>More </span><span>invocations </span><span>arrive </span><span>than </span><span>Lambda </span><span>B </span><span>can </span><span>execute </span><span>concurrently.</span></p></div></div></li><li><div><div><p><span>Lambda </span><span>B </span><span>gets </span><span>throttled, </span><span>or </span><span>its </span><span>asynchronous </span><span>event </span><span>queue </span><span>experiences </span><span>delays </span><span>and </span><span>retries.</span></p></div></div></li><li><div><div><p><span>The </span><span>notification </span><span>is </span><span>delayed </span><span>or </span><span>missing.</span></p></div></div></li></ul><p><span>A </span><span>different </span><span>possibility </span><span>is </span><span>that </span><span>Lambda </span><span>B </span><span>starts </span><span>successfully </span><span>but </span><span>spends </span><span>additional </span><span>time </span><span>initializing </span><span>its </span><span>runtime </span><span>or </span><span>dependencies </span><span>during </span><span>a </span><span>cold </span><span>start. </span><span>That </span><span>increases </span><span>latency </span><span>and </span><span>can </span><span>cause </span><span>a </span><span>timeout </span><span>if </span><span>the </span><span>function </span><span>has </span><span>insufficient </span><span>execution </span><span>time.</span></p><div></div><h2><span>2. </span><span>Understand </span><span>the </span><span>production </span><span>errors</span></h2><div>
Issue | What happens | Typical evidence
-- | -- | --
Cold start | Lambda takes extra time to initialize | High duration, especially on some invocations
Concurrency limit | Lambda cannot run more executions simultaneously | Throttles metric increases
Timeout | Execution exceeds configured timeout | Task timed out in logs
Async delivery failure | Lambda invocation event is not successfully processed | AsyncEventsDropped, retries, or destination failures
Permission issue | Lambda A cannot invoke Lambda B | AccessDeniedException
Application exception | Lambda B runs but fails before sending | Python/Node.js exception in logs
Downstream failure | Lambda runs, but SNS, SES, or an API fails | API errors, retries, or delivery failures
Duplicate event | Retries cause multiple notification attempts | Duplicate event IDs or messages

</div><p><span>These </span><span>are </span><span>starting </span><span>points; </span><span>actual </span><span>thresholds </span><span>should </span><span>match </span><span>your </span><span>application's </span><span>traffic, </span><span>latency </span><span>SLO, </span><span>and </span><span>severity </span><span>requirements.</span></p><p><span>For </span><span>end-to-end </span><span>tracing, </span><span>use </span><span>AWS </span><span>X-Ray </span><span>or </span><span>structured </span><span>logs </span><span>with </span><span>a </span><span>common </span><code><span>event_id</span></code> <span>across </span><span>Lambda </span><span>A, </span><span>Lambda </span><span>B, </span><span>and </span><span>the </span><span>notification </span><span>provider. </span><span>This </span><span>makes </span><span>it </span><span>easier </span><span>to </span><span>trace </span><span>one </span><span>missing </span><span>notification </span><span>through </span><span>the </span><span>complete </span><span>workflow.</span></p><h2><span>7. </span><span>Production </span><span>incident </span><span>timeline </span><span>— </span><span>example</span></h2><p><span>Suppose </span><span>the </span><span>notification </span><span>service </span><span>stops </span><span>generating </span><span>alerts </span><span>at </span><span>10:00 </span><span>AM.</span></p><ol><li><div><div><p><span><span>10:00 </span><span>AM </span><span>— </span><span>Alert </span><span>received</span></span></p><p><span>CloudWatch </span><span>alarm </span><span>reports </span><span>increased </span><span>Lambda </span><span>B </span><span>throttling </span><span>and </span><span>delayed </span><span>notifications.</span></p></div></div></li><li><div><div><p><span><span>10:05 </span><span>AM </span><span>— </span><span>Impact </span><span>confirmed</span></span></p><p><span>Lambda </span><span>A </span><span>is </span><span>processing </span><span>events, </span><span>but </span><span>Lambda </span><span>B </span><span>is </span><span>at </span><span>its </span><span>concurrency </span><span>limit.</span></p></div></div></li><li><div><div><p><span><span>10:10 </span><span>AM </span><span>— </span><span>Root </span><span>cause </span><span>identified</span></span></p><p><span>A </span><span>sudden </span><span>event </span><span>burst </span><span>has </span><span>exceeded </span><span>Lambda </span><span>B's </span><span>configured </span><span>capacity.</span></p></div></div></li><li><div><div><p><span><span>10:15 </span><span>AM </span><span>— </span><span>Mitigation</span></span></p><p><span>The </span><span>team </span><span>adjusts </span><span>safe </span><span>concurrency </span><span>capacity, </span><span>monitors </span><span>the </span><span>backlog, </span><span>and </span><span>ensures </span><span>the </span><span>downstream </span><span>provider </span><span>can </span><span>handle </span><span>the </span><span>additional </span><span>load.</span></p></div></div></li><li><div><div><p><span><span>10:25 </span><span>AM </span><span>— </span><span>Recovery </span><span>verified</span></span></p><p><span>Throttling </span><span>decreases, </span><span>queued </span><span>events </span><span>are </span><span>processed, </span><span>and </span><span>notifications </span><span>are </span><span>verified </span><span>using </span><span>event </span><span>IDs </span><span>and </span><span>delivery </span><span>evidence.</span></p></div></div></li><li><div><div><p><span><span>After </span><span>recovery </span><span>— </span><span>Prevention</span></span></p><p><span>The </span><span>team </span><span>adds </span><span>SQS </span><span>buffering </span><span>where </span><span>appropriate, </span><span>failure </span><span>handling, </span><span>concurrency </span><span>alarms, </span><span>idempotency, </span><span>and </span><span>a </span><span>runbook.</span></p></div></div></li></ol><p><span><span>This </span><span>is </span><span>an </span><span>illustrative </span><span>incident </span><span>timeline, </span><span>not </span><span>a </span><span>claim </span><span>about </span><span>an </span><span>actual </span><span>incident.</span></span></p><h2><span>8. </span><span>How </span><span>to </span><span>explain </span><span>this </span><span>in </span><span>a </span><span>DevOps </span><span>interview</span></h2><div><div><div><div><p><span>In one of our production scenarios, a Lambda function was responsible for processing an event and invoking another Lambda function to generate a notification. The notification was not generated, and we suspected a cold-start or concurrency issue.</span></p><p><span>As a DevOps engineer, I would first check CloudWatch metrics for both Lambda functions, especially Throttles, ConcurrentExecutions, Errors, and Duration. Then I would correlate CloudWatch logs using request IDs and event IDs to identify whether the second Lambda was throttled, timed out, failed during initialization, or encountered an issue with the notification provider.</span></p><p><span>If the root cause is concurrency exhaustion, I would review reserved and account-level concurrency, adjust capacity based on actual traffic, and consider SQS buffering to handle bursts. If cold-start latency is the issue, I would optimize initialization and evaluate provisioned concurrency.</span></p><p><span>For reliability, I would configure retries, a dead-letter queue or an on-failure destination, idempotent processing, and CloudWatch alarms. Finally, I would verify that the missing notification was generated and delivered, check for duplicate events, and document the root cause and preventive actions.</span></p></div></div></div></div><h2><span>9. </span><span>Quick </span><span>reference </span><span>commands</span></h2><div><div><pre dir="ltr"><code># Inspect Lambda configuration
aws lambda get-function-configuration \
  --function-name lambda-b-notification-service \
  --region ap-south-1

# Inspect reserved concurrency
aws lambda get-function-concurrency \
  --function-name lambda-b-notification-service \
  --region ap-south-1

# Check recent logs
aws logs tail /aws/lambda/lambda-b-notification-service \
  --since 30m \
  --region ap-south-1

# Inspect asynchronous invocation configuration
aws lambda get-function-event-invoke-config \
  --function-name lambda-b-notification-service \
  --region ap-south-1</code></pre></div></div><p><span>For </span><span>the </span><span>next </span><span>step </span><span>in </span><span>your </span><span>troubleshooting </span><span>practice, </span><span>the </span><span>most </span><span>important </span><span>question </span><span>is: </span><span><span>Was </span><span>Lambda </span><span>B </span><span>invoked </span><span>asynchronously </span><span>by </span><span>Lambda </span><span>A, </span><span>or </span><span>was </span><span>Lambda </span><span>A </span><span>directly </span><span>invoking </span><span>Lambda </span><span>B </span><span>synchronously?</span></span> <span>That </span><span>determines </span><span>where </span><span>to </span><span>look </span><span>for </span><span>retries, </span><span>how </span><span>to </span><span>recover </span><span>failed </span><span>events, </span><span>and </span><span>whether </span><span>Lambda </span><span>A </span><span>should </span><span>handle </span><span>the </span><span>invocation </span><span>error </span><span>itself.</span></p></div></div></div></body></html><!--EndFragment-->
</body>
</html># Production DevOps Incident: AWS Lambda Notification Failure Due to Concurrency and Cold Starts

Let's take a real-world production scenario where one AWS Lambda function sends a notification, triggers another Lambda function, but the second Lambda does not generate or deliver the notification.

The key point is that a Lambda cold start and a Lambda concurrency error are two different issues. A cold start can increase latency, while concurrency limits, throttling, asynchronous delivery failures, or application errors can prevent a notification from being generated.

## 1. Production architecture

Application / CloudWatch Event / API

An event occurs in production

Lambda A — Event Processor

Processes event and invokes Lambda B

Invoke / asynchronous event

Lambda B — Notification Service

Creates and sends email, SMS, or alert

Amazon SNS / SES / External Notification API

Notification delivered to the destination

### What went wrong?

For example:

- Lambda A receives 1,000 events within a short period.
- Lambda A invokes Lambda B for each event.
- Lambda B has a reserved concurrency limit of 10.
- More invocations arrive than Lambda B can execute concurrently.
- Lambda B gets throttled, or its asynchronous event queue experiences delays and retries.
- The notification is delayed or missing.

A different possibility is that Lambda B starts successfully but spends additional time initializing its runtime or dependencies during a cold start. That increases latency and can cause a timeout if the function has insufficient execution time.

## 2. Understand the production errors

| Issue                  | What happens                                          | Typical evidence                                       |
| ---------------------- | ----------------------------------------------------- | ------------------------------------------------------ |
| Cold start             | Lambda takes extra time to initialize                 | High duration, especially on some invocations          |
| Concurrency limit      | Lambda cannot run more executions simultaneously      | `Throttles` metric increases                           |
| Timeout                | Execution exceeds configured timeout                  | `Task timed out` in logs                               |
| Async delivery failure | Lambda invocation event is not successfully processed | `AsyncEventsDropped`, retries, or destination failures |
| Permission issue       | Lambda A cannot invoke Lambda B                       | `AccessDeniedException`                                |
| Application exception  | Lambda B runs but fails before sending                | Python/Node.js exception in logs                       |
| Downstream failure     | Lambda runs, but SNS, SES, or an API fails            | API errors, retries, or delivery failures              |
| Duplicate event        | Retries cause multiple notification attempts          | Duplicate event IDs or messages                        |

Important: A cold start does not automatically mean a concurrency error. We need to establish whether the invocation was throttled, timed out, failed, or simply took longer than expected.

## 3. Step-by-step production troubleshooting

Assume the alert says:

> Production notification was not generated. Lambda A executed successfully, but Lambda B did not send the notification.

Follow this sequence as an on-call DevOps/SRE engineer.

### Step 1 — Acknowledge the alert and assess impact

First, I would check:

- Is this affecting all notifications or only a subset?
- Is Lambda A receiving events successfully?
- Does Lambda B have invocations, errors, throttles, or delays?
- Are events accumulating in SQS, an asynchronous Lambda queue, or another event source?
- Is the notification service itself healthy?

I would check the AWS region, affected function names, event IDs, timestamps, and recent deployments.

Production priority: If the missing notification is related to security, payments, certificates, or a critical business transaction, I would use the incident escalation procedure immediately rather than waiting for the investigation to finish.

### Step 2 — Check CloudWatch metrics

Open AWS Console → Lambda → select Lambda B → Monitor → View CloudWatch metrics.

### Metrics to investigate

Throttles

If greater than zero, check reserved concurrency, account concurrency, and scaling limits.

ConcurrentExecutions

Use the maximum statistic to see whether executions are approaching the function or account limit.

Duration

Check average, maximum, and p95/p99 where useful. High duration can indicate slow initialization or downstream dependencies, but Duration excludes cold-start initialization time.

Errors

Look for exceptions, timeouts, runtime failures, and failed notification API calls.

AsyncEventAge / AsyncEventsDropped

If Lambda B is asynchronously invoked, check for old queued events and events dropped after exhausting retry or age limits.

These are AWS-provided metrics; use the [[official Lambda metrics guide](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html)](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-types.html) to interpret them.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

AWS Lambda

+1



### Step 3 — Inspect the logs

Use CloudWatch → Logs → Log groups. The log group names usually look like:

- `/aws/lambda/lambda-a-event-processor`
- `/aws/lambda/lambda-b-notification-service`

Search around the exact incident timestamp.

Example commands using AWS CLI:

```
aws logs tail /aws/lambda/lambda-b-notification-service \
  --since 30m \
  --follow \
  --region ap-south-1
```

Example errors you might find:

```
START RequestId: abc-123
REPORT RequestId: abc-123 Duration: 3000 ms
```

This alone does not indicate failure. Inspect the entire log stream and correlate the request ID with the event ID.

A concurrency issue might show:

```
TooManyRequestsException
Rate exceeded
429
```

A timeout might show:

```
Task timed out after 3.00 seconds
```

An application failure might show:

```
ERROR: Failed to publish notification
```

For a cold start, inspect the `INIT_START` and initialization-related logs, runtime initialization, imported libraries, and the time between invocation and successful processing. A `REPORT` line's Duration alone will not measure initialization time.

### Step 4 — Check the concurrency configuration

Use:

```
aws lambda get-function-concurrency \
  --function-name lambda-b-notification-service \
  --region ap-south-1
```

Check the Regional account quota and current usage too:

```
aws lambda get-account-settings \
  --region ap-south-1
```

Then inspect:

- Function reserved concurrency.
- Account-level concurrency quota and available capacity.
- Provisioned concurrency, if configured.
- Whether other functions are consuming the shared concurrency pool.
- Whether the workload has a sudden burst of events.

Suppose the function's reserved concurrency is 10 and all 10 execution environments are busy. Additional requests may be throttled. Reserved concurrency is a limit and capacity reservation; it does not pre-initialize execution environments. Provisioned concurrency is the feature that pre-initializes environments for reduced startup latency.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

AWS Lambda

+1



## 4. Root causes and permanent resolutions

Choose the fix based on the evidence, not just because the function had a cold start.

Scenario A — Concurrency limit reached

Symptoms

- `Throttles` increases.
- `ConcurrentExecutions` reaches the function limit or Regional capacity is exhausted.
- Notifications arrive late or are missed.

Resolution

1. Determine actual peak concurrent executions.
2. Review execution duration and request arrival rate.
3. Adjust reserved concurrency if the function has an unnecessarily low limit and Regional capacity is available.
4. Request a Regional quota increase if account capacity is insufficient.
5. Buffer burst traffic using SQS and configure controlled consumption.
6. Configure retries and an on-failure destination for asynchronous invocations.

Production caution: Increasing concurrency alone may overload the email provider, database, or external API. Check downstream capacity first.

Scenario B — Cold-start latency

Symptoms

- First invocation after a period of inactivity is slower.
- Initialization or dependency loading takes significant time.
- No corresponding throttling evidence.

Resolution

1. Measure initialization latency before changing settings.
2. Reduce unnecessary dependencies and expensive initialization work.
3. Initialize reusable SDK clients outside the handler where appropriate.
4. Increase the function timeout only if processing legitimately needs more time.
5. Configure provisioned concurrency on the production version or alias if predictable low latency is required.
6. Load-test startup and burst behavior.

Important: Provisioned concurrency reduces cold-start latency for the configured capacity, but it does not remove every possible downstream failure or guarantee that all traffic will fit within that capacity.

Scenario C — Lambda B failed but Lambda A succeeded

Symptoms

- Lambda A logs indicate a successful invocation request.
- Lambda B has an exception, timeout, or asynchronous processing failure.
- The notification never reaches the provider.

Resolution

1. Determine whether Lambda A uses synchronous (`RequestResponse`) or asynchronous (`Event`) invocation.
2. Check the invocation API response and function logs.
3. Verify Lambda A's permission to invoke Lambda B.
4. Check Lambda B's permission to publish to SNS, send through SES, or access the downstream API.
5. Add appropriate retries, an SQS dead-letter queue or an asynchronous on-failure destination.
6. Make processing idempotent to prevent duplicate notifications during retries.

Scenario D — Notification provider or dependency failed

Symptoms

- Lambda B executes successfully until it calls SNS, SES, a database, or an external service.
- API errors, network timeouts, throttling, or provider delivery failures appear.

Resolution

1. Check the downstream service's metrics and response codes.
2. Verify IAM policies, resource policies, VPC routing, DNS, and security groups as applicable.
3. Add bounded exponential backoff for retryable errors.
4. Set connection and request timeouts.
5. Use a durable queue and a failure destination to preserve failed work.
6. Verify actual notification delivery rather than assuming that a successful Lambda invocation means the message reached the recipient.

AWS documents the asynchronous retry behavior and failure-handling options in its [[Lambda invocation error guide](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async-error-handling.html)](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async-error-handling.html).&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

AWS Lambda

+1



## 5. Why notification events can be lost or delayed

The invocation type matters.

| Invocation type          | If Lambda B fails                                                                                                        |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| Synchronous              | Lambda A receives a response or error; retry behavior must be handled by the caller or upstream workflow.                |
| Asynchronous             | Lambda queues the event and retries certain failures according to its retry configuration.                               |
| SQS event source mapping | Messages remain in the queue and are retried according to visibility timeout, batch behavior, and redrive configuration. |

For asynchronous Lambda invocation, function errors are retried twice by default. Throttling and certain system errors can be retried for longer while the event remains in Lambda's queue. Events can eventually expire or be dropped, so retries alone are not a complete reliability strategy.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.aws.amazon.com\&sz=32)

AWS Lambda

+1



### Recommended production architecture

Event source

Application / EventBridge

Lambda A — Validate and create event

Amazon SQS — Durable buffer

Absorbs bursts and holds work for processing

Lambda B — Notification worker

Controlled concurrency, retryable processing

SNS / SES / Notification API

Repeated failures

SQS dead-letter queue

Failed messages retained for investigation and controlled redrive

This design separates event ingestion from notification processing. It helps absorb traffic spikes and gives operations a way to inspect and replay failed messages. It still requires correct retry settings, idempotency, queue monitoring, and downstream capacity planning.

## 6. Production monitoring and alerting

I would configure CloudWatch alarms for Lambda B and the event pipeline.

| Metric                              | Example alert condition                 | Action                                          |
| ----------------------------------- | --------------------------------------- | ----------------------------------------------- |
| `Throttles`                         | Greater than 0 for a critical function  | Investigate concurrency and capacity            |
| `Errors`                            | Above the application's error threshold | Inspect logs and trace failures                 |
| `Duration`                          | Approaching configured timeout          | Investigate slow initialization or dependencies |
| `AsyncEventAge`                     | Above the notification latency SLO      | Investigate queue backlog and retries           |
| `AsyncEventsDropped`                | Greater than 0                          | Investigate failed or expired events            |
| SQS `ApproximateAgeOfOldestMessage` | Above the allowed processing delay      | Investigate consumer capacity                   |
| DLQ message count                   | Greater than 0                          | Notify on-call and investigate failed events    |

These are starting points; actual thresholds should match your application's traffic, latency SLO, and severity requirements.

For end-to-end tracing, use AWS X-Ray or structured logs with a common `event_id` across Lambda A, Lambda B, and the notification provider. This makes it easier to trace one missing notification through the complete workflow.

## 7. Production incident timeline — example

Suppose the notification service stops generating alerts at 10:00 AM.

1. 10:00 AM — Alert received

   CloudWatch alarm reports increased Lambda B throttling and delayed notifications.
2. 10:05 AM — Impact confirmed

   Lambda A is processing events, but Lambda B is at its concurrency limit.
3. 10:10 AM — Root cause identified

   A sudden event burst has exceeded Lambda B's configured capacity.
4. 10:15 AM — Mitigation

   The team adjusts safe concurrency capacity, monitors the backlog, and ensures the downstream provider can handle the additional load.
5. 10:25 AM — Recovery verified

   Throttling decreases, queued events are processed, and notifications are verified using event IDs and delivery evidence.
6. After recovery — Prevention

   The team adds SQS buffering where appropriate, failure handling, concurrency alarms, idempotency, and a runbook.

This is an illustrative incident timeline, not a claim about an actual incident.

## 8. How to explain this in a DevOps interview

In one of our production scenarios, a Lambda function was responsible for processing an event and invoking another Lambda function to generate a notification. The notification was not generated, and we suspected a cold-start or concurrency issue.

As a DevOps engineer, I would first check CloudWatch metrics for both Lambda functions, especially Throttles, ConcurrentExecutions, Errors, and Duration. Then I would correlate CloudWatch logs using request IDs and event IDs to identify whether the second Lambda was throttled, timed out, failed during initialization, or encountered an issue with the notification provider.

If the root cause is concurrency exhaustion, I would review reserved and account-level concurrency, adjust capacity based on actual traffic, and consider SQS buffering to handle bursts. If cold-start latency is the issue, I would optimize initialization and evaluate provisioned concurrency.

For reliability, I would configure retries, a dead-letter queue or an on-failure destination, idempotent processing, and CloudWatch alarms. Finally, I would verify that the missing notification was generated and delivered, check for duplicate events, and document the root cause and preventive actions.

## 9. Quick reference commands

```
# Inspect Lambda configuration
aws lambda get-function-configuration \
  --function-name lambda-b-notification-service \
  --region ap-south-1

# Inspect reserved concurrency
aws lambda get-function-concurrency \
  --function-name lambda-b-notification-service \
  --region ap-south-1

# Check recent logs
aws logs tail /aws/lambda/lambda-b-notification-service \
  --since 30m \
  --region ap-south-1

# Inspect asynchronous invocation configuration
aws lambda get-function-event-invoke-config \
  --function-name lambda-b-notification-service \
  --region ap-south-1
```

For the next step in your troubleshooting practice, the most important question is: Was Lambda B invoked asynchronously by Lambda A, or was Lambda A directly invoking Lambda B synchronously? That determines where to look for retries, how to recover failed events, and whether Lambda A should handle the invocation error itself.