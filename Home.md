Welcome to the py-infraflow-cdk wiki!

# Assumptions
- You are familiar with CDK and CDK concepts
- You are familiar with the basics Subnets, Security Groups, IAM Roles, NATs (if you want to dig into specifics at least)
- You are familiar with the common web, app, db split for security groups
- You know what a message queue, event bus, lambda, and container are and basically how they work

# Concepts
- Task: one running unit of compute such as a container/ECS task or lambda invocation
- Processor: potentially multiple tasks processing the same event where a given event goes to exactly one processor and all events in that stream go to the same processor. Usually an ECS Service/Task Definition or a Lambda and usually connected to a queue.
- Job: A collection of processors all processing the same event type with events having the same Schema. May include queues as part of job internals and pick events off of an event bus.
- Service: A collection of jobs sharing the same code base and security context and with related business purpose for example you might have a PDF service
- Stage: an environment like QA or Production that will have different VPC and may also be in a different account
- Express, Default, Retry: A pattern for queueing that effectively balances user responsiveness, cost, scalability. Each one has a queued processor that processes different levels of importance.
  - Express: usually user initiated messages, recommended to be lambda with decent capacity for most workloads
  - Default: usually items queued from other scheduled jobs. Usually a ECS service with limited autoscaling or a lambda with precisely tuned concurrency limit.
  - Retry: usually items queued from failed processing attempts. May not always be beneficial as it may just be better to not mark the workflow as complete and let the scheduling job reprocess. Usually low or 1 concurrency lambda
  - Dead Letter Queue: 


# Code Definitions
- ServiceStageStack: A CDK stack that represents a specific service in a specific stage/environment
- StandardServiceStage: A ServiceStageStack with the default InfraFlow architecture implemented
- LambdaContext: A set of common settings like runtime and code directory that are usually shared within a given service that can be used to quickly create lambdas
- Event: a set of event bus filters that can be used to subcribe some listener to an event bus and only process a certain category of messages
- EventBus: A quick way to subscribe to either an SNS or EventBridge Event Bus


# Standard Stack How To

In general there is a pattern in standard stack where you can explicitly declare you want to use a resource type such as events, lambda, ecs or you can just use the property and it will automatically start using it. There is also a different create pattern that just creates the things. Use would usually be called at beginning of process if you want to do it manually where as creates happen at end.

## Creating
```python
service = StandardServiceStack(...)
```

## Lambdas

```python
queued_lambda = service.lambdas.queued_lambda('lambda_handlers/hello_world.hello')
```

## Event subscription, individual processor

```python
service.events.event('added').express_only().subscribe(queued_lamda.queue)
```

## Event subscription express, default, retry

```python
event = service.events.event('updated')
service.handle(event, default=EcsProcessorConfig(...), express=LambdaProcessorConfig(...))
```






