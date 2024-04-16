# Tech stacks
* User Interface: React and NodeJS
* Server language and Framework: Nodejs, Nestjs
* Design principles and patterns: SOLID, strangler fig pattern, Domain-Driven Design (DDD), Test-Driven Development (TDD)
* API: GraphQL
* Database: AWS RDS 
* Caching: Redis
* Deployment: Docker & cloudformation (CDK/Terraform)
* Code repository: Git
* Logging: Datadog
* Load balancer: ALB
* Auth: AWS Cognito

# Infrastructure Components

* Application Load Balancer (ALB): There are two kind of load balancer in AWS, ALB and NLB. ALB is HTTP level load balancer consider it's cost is lower than NLB proxy based, and it helps scaling the app server horizontally and highly concurrent in mutiple zone. 
* ECS: Allows you to easily run and manage containers at scale in a highly available and secure environment.You can deploy and manage Docker containers on a cluster of EC2 instances or by utilizing AWS Fargate, a serverless compute engine for containers.
* CDN: Now the CDN not just for content delievery, you can use it as WAF to filer unessary traffic. 
* AWS RDS: fully managed database service provided by Amazon Web Services. It simplifies the setup, operation, and scaling of relational databases PostgreSQL
* Redis Cache: cluster group Redis will help reduce the time of accessing database and latency. 
* Cognito: Easy auth provider for the token based auth. 
* Logging: using datadog, with container side agent and openTelemry will help reduce cost of the logging and easy to implement with slack and other notfiication system. Also I found it's easy to monitor mutiple microservices under the same services.   
* Queue: AWS SQS FIFO queues, first-in-first-out queue is made for ticketing.


# Overall AWS design

![Untitled-2024-03-12-1219](https://github.com/peterhashair/ticketing/assets/3783072/5240a7b9-332d-4d05-9491-48a37d92622f)

