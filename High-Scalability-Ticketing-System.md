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
* Event bus
* Twilio/Sendgrid Messaging system. 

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


![Untitled-2024-03-12-1219](https://github.com/peterhashair/ticketing/assets/3783072/b2be9f4d-4cc8-4c2b-ab94-739db1832e8c)

# High Scalability
1. Farget Auto Scale: We can setup a max and min desire containers can be deploy in the services at certain level of memory, my figure is max 50, dsire 5, at cpu 60%, cooldown 8 hrs.
2. Data scaling: RDS and redis allow single writer and mutiple reader. 
3. ECS cluster can be set in different zones for mutiple region. 
4. Load balance make sure the traffic is shift to the right ECS.

# Reliability 
1. Using cloudformation zero down time deploy, make sure every release has the correct image tag, easy to do a rollback if nessary. 
Here is an example of how I handle the deploy process. 
![image](https://github.com/peterhashair/ticketing/assets/3783072/f5b5d1d3-a624-4027-aed5-e1de6c42f400)
2. Data recovering, with RDS we can backup the data within period of time, to ensure that if anything happens we have a backup for it. 
3. Logging, with openTelemry and datadog we can easily monitor the performance and logging, setup alert, once the enemrcy happen make the right person knows. 

# Data Integrity
1. Transactional Database design (atomic transactions) ensure that database operations are either fully completed or fully rolled back in case of failure. 
2. Session based distribution lock with Redis will reduce the concurrency. 

# User Experience

1. AWS FIFO is design for this, every single request for ticketing can be push into a queue and FIFO ensure that into a order. 
2. We can also setup the queue with session based, it's based on session initiation time. 
3. Ticket Reservation Period, once a user reaches the front of the queue and is eligible to purchase tickets, implement a reservation period during which the tickets are reserved exclusively for that user. This prevents other users from overtaking the reservation and ensures that the user has a fair chance to complete the purchase.

4. Session Persistence, ensure session persistence across different instances of the application to maintain the fairness of the queuing system. This ensures that users remain in the same position in the queue even if they switch between devices or locations.

5. Logging, make sure we loggging what's happened, and prevent special cases. 

# Security
1. CDN can protect from DOS attack, and you block certian region, if the services is not available in that country.
2. WAF, we can filter the SQL inject, CRSF, XSS attack. 
3. Ratelimit, to protect us ratelimit is also nessary, we can configure though the API gateway. 
4. Token based auth, we can use JWT token provide by Cognito/Auth0 to prevent identity hacking.
