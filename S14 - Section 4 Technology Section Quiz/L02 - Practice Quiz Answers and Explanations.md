**QUESTION 1**
1.    Due to strict regulatory requirements, a company needs their resources to be physically isolated from other AWS customers. Which EC2 purchasing option should they use?
A: Capacity Reservations
B: Dedicated Hosts
C: Spot Instances
D: On-Demand Instances

Explanations:
A: Capacity Reservations. Capacity reservations allow you to reserve capacity for instances in a specific availability zone. However, this option does not physically isolate your resources from other AWS customers. [https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html)
**B: Dedicated Hosts - CORRECT.**A Dedicated Host is an entire physical server that is used for only your resources. This meets the requirements given in the question. [https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html)
C: Spot Instances. With a Spot Instance, you can bid (specify the price you want to pay) on unused EC2 capacity. The primary reason for using Spot is to save money. However, this option does not physically isolate your resources from other AWS customers. [https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html)
D: On-Demand Instances. With On-Demand Instances, you pay by the second for the instances you launch. This pricing model does not offer the physical isolation specified in the question. [https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html)

**QUESTION 2**
2.    Under the AWS Shared Responsibility Model, which of the following is a responsibility of AWS?
A: Securing the physical data center where resources are hosted
B: Patching the guest operating system of an EC2 instance you created
C: Ensuring the code in a Lambda function follows security best practices
D: Managing users, user groups and roles in IAM

Explanations:
**A:** **Securing the physical data center where resources are hosted - CORRECT**. Amazon is responsible for physical security of the data center. This includes things like barriers around the building, surveillance systems, security guards and so on. [https://aws.amazon.com/compliance/shared-responsibility-model](https://aws.amazon.com/compliance/shared-responsibility-model/)
B: Patching the guest operating system of an EC2 instance you created. An EC2 instance is considered “infrastructure as a service,” and in this model, you are responsible for the operating system patching and updates. [https://aws.amazon.com/compliance/shared-responsibility-model](https://aws.amazon.com/compliance/shared-responsibility-model/)
C: Ensuring the code in a Lambda function follows security best practices. Lambda is a serverless technology, which means all underlying compute and infrastructure is handled for you. However, you ARE responsible for ensuring the security of the Lambda function code itself. [https://aws.amazon.com/compliance/shared-responsibility-model](https://aws.amazon.com/compliance/shared-responsibility-model/)
D: Managing users, user groups and roles in IAM. AWS provides the Identity and Access (IAM) service, but it is your responsibility to set up and manage users, user groups and roles. [https://aws.amazon.com/compliance/shared-responsibility-model](https://aws.amazon.com/compliance/shared-responsibility-model/)

**QUESTION 3**
3.    You want to connect your on-premises data center to AWS, without going over the public internet. Which connection option should you use?
A: PrivateLink
B: Site-to-Site VPN
C: Storage Gateway
D: Direct Connect

Explanations:
A: PrivateLink. PrivateLink is used to connect AWS resources in one Virtual Private Network (VPC) to another VPC. It can’t be used to connect to on-premises resources. [https://docs.aws.amazon.com/whitepapers/latest/aws-vpc-connectivity-options/aws-privatelink.html](https://docs.aws.amazon.com/whitepapers/latest/aws-vpc-connectivity-options/aws-privatelink.html)
B: Site-to-Site VPN. Site-to-Site VPN connections go over the public internet, so would not fulfill the requirements in this scenario. [https://docs.aws.amazon.com/vpn/latest/s2svpn/VPC_VPN.html](https://docs.aws.amazon.com/vpn/latest/s2svpn/VPC_VPN.html)
C: Storage Gateway. Storage Gateway allows you to store on-premises resources in the cloud, such as for backup purposes. However, Storage Gateway does not establish the actual connection between AWS and on-premises data centers. To get a private connection, you want to use Direct Connect. [https://aws.amazon.com/storagegateway/](https://aws.amazon.com/storagegateway/)
**D:** **Direct Connect – CORRECT.**Direct Connect****offers a dedicated physical connection from an on-premises data center to AWS. It does not go over the public internet. [https://aws.amazon.com/directconnect/](https://aws.amazon.com/directconnect/)

**QUESTION 4**
4.    You work for a media company that allows users to upload and share videos. What AWS service can you use to speed up delivery of this content to end users?
A: S3
B: Direct Connect
C: CloudFront
D: Multiple Availability Zones

Explanations:
A: S3. S3 is used to store objects/files. S3 does have a feature called S3 Transfer Acceleration that speeds up transfer of large S3 objects. However, CloudFront is AWS’s content delivery network (CDN), and its primary goal is to speed up delivery of content to end users.
B: Direct Connect. Direct Connect comes into play with a hybrid architecture. It offers a dedicated physical connection from an on-premises data center to AWS. [https://aws.amazon.com/directconnect/](https://aws.amazon.com/directconnect/)
**C: CloudFront - CORRECT. CloudFront is AWS’s content delivery network (CDN), and its primary goal is to speed up delivery of content to end users, especially media files like videos and images.**[https://aws.amazon.com/cloudfront/](https://aws.amazon.com/cloudfront/)
D: Multiple Availability Zones. While it’s important to use multiple Availability Zones to ensure applications are highly available, this does not speed up delivery of content to users.

**QUESTION 5**
5.    You have a large number of files that need to be accessed by multiple EC2 instances, Lambda functions and on-premises servers. What AWS service should you use to meet this requirement?
A: Elastic Block Store (EBS)
B: Elastic File System (EFS)
C: S3 Glacier Deep Archive
D: Relational Database Service (RDS)

Explanations:
A: Elastic Block Store (EBS). Elastic Block Store (EBS) volumes can be thought of as hard drives for a single EC2 instance. While they can store files, they cannot be attached to (or accessed by) more than one instance so would not meet the requirements of this question. [https://aws.amazon.com/ebs/](https://aws.amazon.com/ebs/)
**B: Elastic File System (EFS) - CORRECT.** Elastic File System (EFS) is a file system that can be accessed by multiple services at a time, including on-premises servers. [https://aws.amazon.com/efs/](https://aws.amazon.com/efs/)
C: S3 Glacier Deep Archive. S3 Glacier Deep Archive should be used to store data that rarely needs to be accessed. The default retrieval time is 12 hours. This is a solution for archiving, not for active file storage/access. [https://aws.amazon.com/s3/storage-classes/glacier/](https://aws.amazon.com/s3/storage-classes/glacier/)
D: Relational Database Service (RDS). The Relational Database Service stores data in structured tables, with relationships between them. This is not a solution for storing/sharing files across multiple services. [https://aws.amazon.com/rds/](https://aws.amazon.com/rds/)

**QUESTION 6**
6.    Your team has been tasked with reducing your AWS spend on compute resources. You’ve identified several interruptible workloads that are good candidates for cost savings. What EC2 pricing model would make the most sense in this scenario?
A: Spot Instances
B: Reserved Instances
C: On-Demand Instances
D: Dedicated Hosts

Explanations:
**A: Spot Instances – CORRECT.**With a Spot Instance, you can bid (specify the price you want to pay) on unused EC2 capacity. This can provide savings of up to 90% over On-Demand Instances. With this model, instances can be shut down at any time. However, because the identified workloads are interruptible, this would still be a valid solution. [https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html)
B: Reserved Instances. Reserved instances can provide savings of up to 70%. This solution makes sense for long-running workloads, such as databases, and can be reserved for 1-3 years. While this option does provide cost savings, Spot Instances will save even more, and can be used with the interruptible workloads mentioned in the question. [https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html)
C: On-Demand Instances. With On-Demand Instances, you pay, by the second, for instances you launch. This option would not provide the cost savings mentioned in the question. [https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html)
D: Dedicated Hosts. A Dedicated Host is an entire physical server that is used for only your resources. This option would not provide the cost savings mentioned in the question. [https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html)

**QUESTION 7**
7.    You are building a simple website for a friend to showcase their hobbies. It has three webpages with text and pictures that will rarely change. You want to minimize the amount of effort and cost required to host this website. Which solution should you choose?
A: Create an EC2 instance for the web pages, and store the pictures in S3
B: Create an application using Elastic Beanstalk and then upload the webpages and pictures
C: Create a CloudFront distribution to host the files
D: Use the static website features of S3, and upload the webpages and pictures to an S3 bucket

Explanations:
A: Create an EC2 instance for the web pages, and store the pictures in S3. While this option would work, it would require more effort and cost than simply using S3’s static website features. Also, because the content of the site rarely changes, this is an ideal candidate to host in S3 as a static website. [https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html)
B: Create an application using Elastic Beanstalk and then upload the webpages and pictures. While it is true that deploying an application in Elastic Beanstalk requires little effort (because underlying infrastructure work is done for you), this would not be the most cost-effective option. In this scenario, you would have to pay for an EC2 instance that underlies the application. Because the website content rarely changes, this is an idea candidate to host in S3 as a static website. S3 provides inexpensive, reliable storage. [https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html)
C: Create a CloudFront distribution to host the files. This is a distractor. While you could set up a CloudFront distribution to pull from S3 (or another origin source), this would require more effort than simply uploading the files to S3 and using the static website features. [https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html)
**D: Use the static website features of S3, and upload the webpages and pictures to an S3 bucket - CORRECT.**Because you are building a simple website with content that rarely changes, this is an ideal candidate to host in S3 as a static website. Also, S3 will be less expensive than the other options mentioned. [https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html)

**QUESTION 8**
8.    Due to regulatory requirements, your application needs to replicate data into a second AWS region. Which service supports this scenario?
A: Direct Connect
B: Elastic Block Store (EBS)
C: Relational Database Service (RDS)
D: Storage Gateway

Explanations:
A: Direct Connect. Direct Connect****offers a dedicated physical connection from an on-premises data center to AWS. You can create a Direct Connect connection in any region, but Direct Connect is not used to replicate data across regions. [https://aws.amazon.com/directconnect](https://aws.amazon.com/directconnect/)
B: Elastic Block Store (EBS). EBS replicates data across Availability Zones in a single region, but does not support replication across regions. [https://aws.amazon.com/ebs](https://aws.amazon.com/ebs/)
**C: Relational Database Service (RDS) – CORRECT.**RDS supports read replicas, where a copy of your database is used for read requests. This functionality is supported across regions so this would fulfill the requirements in the question. [https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.XRgn.html](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.XRgn.html)
D: Storage Gateway. Storage Gateway allows you to store on-premises resources in the cloud, such as for backup purposes. However, Storage Gateway does not directly support cross-region replication. [https://aws.amazon.com/storagegateway](https://aws.amazon.com/storagegateway/)

**QUESTION 9**
9.    Which of the following is used to control the flow of traffic for an EC2 instance?
A: Network Access Control List (ACL)
B: Security Group
C: VPC Endpoint
D: User Group

Explanations:
A: Network Access Control List (ACL). A Network Access Control List (ACL) is used to control traffic at the VPC subnet level. [https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html)
**B: Security Group – CORRECT.**A Security Group operates at the EC2 instance level, and is used to control traffic in and out of the system. [https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html)
C: VPC Endpoint. VPC endpoints allow you to access other AWS services through a private network (vs. going across the public internet). [https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints.html](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints.html)
D: User Group. A User Group is a group of users created through the Identity and Access Management (IAM) service. [https://docs.aws.amazon.com/IAM/latest/UserGuide/id_groups.html](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_groups.html)

**QUESTION 10**
10. Your company is undergoing an audit as a result of a recent security breach. The auditor has asked for logs that show sign-ins of the root account to the AWS Management Console. Which service would capture these events?
A: CloudWatch
B: CloudTrail
C: VPC Flow Logs
D: IAM Credential Report

Explanations:
A: CloudWatch. CloudWatch is used for performance monitoring of applications and resources, such as CPU, memory, disk and GPU utilization and so on. While CloudWatch can integrate with CloudTrail (which logs the sign-in events mentioned in the question), CloudTrail is the service that would capture the events. [https://aws.amazon.com/cloudwatch/](https://aws.amazon.com/cloudwatch/)
**B: CloudTrail – CORRECT.**CloudTrail****Captures user activity and API calls on an AWS account, which would include events such as sign-ins from the root account. [https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)
C: VPC Flow Logs. VPC Flow Logs capture the activity going to and from network interfaces in a VPC. [https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html)
D: IAM Credential Report. The IAM Credential Report shows things such as status of credentials, access keys and MFA devices. This report could tell you when the root account last logged in, but it would not log every sign-in event that the question is asking for. [https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_getting-report.html](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_getting-report.html)

**QUESTION 11**
11. As your team is migrating legacy applications to AWS, you’re also re-architecting them to align to architecture best practices. Specifically, you’re looking to decouple application components. What is a key AWS service used to achieve loose coupling?
A: Simple Queue Service (SQS)
B: Simple Notification Service (SNS)
C: Lambda
D: CloudFormation

Explanations:
**A: Simple Queue Service (SQS) – CORRECT.**Using****a queue in your application’s architecture is a primary way to decouple components. With a queue, producers send messages to the queue and then consumers poll the queue for new messages to process. If a consumer goes down for some reason, messages will remain in the queue, and work can be resumed at a later point. [https://aws.amazon.com/sqs](https://aws.amazon.com/sqs/)
B: Simple Notification Service (SNS). SNS is used to send notifications via email, Lambda, HTTP, SMS and other protocols. [https://aws.amazon.com/sns](https://aws.amazon.com/sns/)
C: Lambda. A Lambda function is a piece of code that runs in response to some event. While it’s common that Lambda functions are used along with queues in modern applications, the SQS queue is the primary way of decoupling components in the architecture. [https://aws.amazon.com/lambda](https://aws.amazon.com/lambda)
D: CloudFormation. CloudFormation is AWS’s “infrastructure as code” solution. In a JSON/YAML template, we define the resources we want to build, and then CloudFormation builds them. [https://aws.amazon.com/cloudformation](https://aws.amazon.com/cloudformation/)

**QUESTION 12**
12. Your company is using AWS for mission-critical workloads. When something goes wrong with one of these workloads, you need a response from AWS support in less than 15 minutes. Which support plan guarantees this?
A: Business
B: Developer
C: Trusted Advisor
D: Enterprise

Explanations:
A: Business. The Business plan is not recommended for mission-critical workloads, and does not support response times of less than 15 minutes. [https://aws.amazon.com/premiumsupport/plans](https://aws.amazon.com/premiumsupport/plans).
B: Developer. The Developer plan is not recommended for mission-critical workloads, and does not support response times of less than 15 minutes. [https://aws.amazon.com/premiumsupport/plans](https://aws.amazon.com/premiumsupport/plans).
C: Trusted Advisor. Trusted Advisor is a service available across the different support plans, though with limited checks for the Basic and Developer plans. It inspects your environment and makes recommendations across five categories based on best practices: cost optimization, performance, security, fault tolerance, service limits/quotas. However, it is not a support plan itself, and would not meet the requirements listed in the question. [https://aws.amazon.com/premiumsupport/technology/trusted-advisor](https://aws.amazon.com/premiumsupport/technology/trusted-advisor/)
**D: Enterprise – CORRECT.**The Enterprise plan is recommended for mission-critical workloads, and it has an SLA of less than 15 minutes for mission-critical systems down. [https://aws.amazon.com/premiumsupport/plans](https://aws.amazon.com/premiumsupport/plans)

**QUESTION 13**
13. You work on a global team of 30 people responsible for the AWS infrastructure that runs critical applications for the company. The team needs to ensure that AWS resources are provisioned and configured the same way, regardless of which team member is doing the work. Which service will help you accomplish this goal?
A: Elastic Beanstalk
B: EC2
C: Service Catalog
D: CloudFormation

Explanations:
A: Elastic Beanstalk. Elastic Beanstalk is a “platform as a service.” That means you’re only responsible for the code and not the infrastructure. Thus, this answer would not make sense because the question asks about how to provision infrastructure. [https://aws.amazon.com/elasticbeanstalk](https://aws.amazon.com/elasticbeanstalk/)
B: EC2. EC2 is part of the infrastructure you would set up in this scenario. However, manually setting up an EC2 instance leaves a lot of room for error and misconfiguration, especially if done by multiple people. CloudFormation lets you define resources in code, which means you’ll get the same resources and same configuration every time. [https://aws.amazon.com/ec2](https://aws.amazon.com/ec2/)
C: Service Catalog. Service Catalog allows developers to choose from a portfolio of curated products, such as “web development” or “data analysis.” This does not actually provision or configure the infrastructure for you. [https://aws.amazon.com/servicecatalog](https://aws.amazon.com/servicecatalog)
**D: CloudFormation – CORRECT.**CloudFormation is AWS’s “infrastructure as code” solution. In a JSON/YAML template, we define the resources we want to build, and then CloudFormation builds them. Because the resources are defined in code, this means the same infrastructure will be set up the same way every time. [https://aws.amazon.com/cloudformation](https://aws.amazon.com/cloudformation/)

**QUESTION 14**
14.    A bank is experimenting with machine learning as a way to improve customer service. Rather than customers inserting their debit card at the bank’s ATM, they would like to give customers the option to do a facial scan instead. What AWS service would enable them to do this?
**A: Rekognition Image**
B: Comprehend
C: SageMaker Image
D: Personalize

Explanations:
A: **Rekognition Image** - **CORRECT**. Rekognition Image can be used for facial recognition. [https://aws.amazon.com/rekognition/image-features/](https://aws.amazon.com/rekognition/image-features/)
B: Comprehend. Comprehend is used for natural language processing of text. Its use case is to make sense of unstructured data, such as social media posts, reviews, emails, etc. [https://aws.amazon.com/comprehend/](https://aws.amazon.com/comprehend/)
C: SageMaker Image. This is a distractor. There is no service called SageMaker Image.
D: Personalize. Personalize is used for doing real-time personalization and making recommendations (such as content recommendations or recommending similar items to purchase). [https://aws.amazon.com/personalize/](https://aws.amazon.com/personalize/)

**QUESTION 15**
16.	Your company wants to add a chatbot to its website that can answer customer questions using generative AI. They want to avoid managing machine learning infrastructure and prefer a fully managed service with access to multiple foundation models (FMs). Which AWS service should you use?
A: SageMaker
**B: Amazon Bedrock**
C: Comprehend
D: Lex

Explanations:
A: SageMaker. SageMaker is used for building, training, and deploying custom ML models (not needed here).
**B: Amazon Bedrock – CORRECT**. Amazon Bedrock is AWS’s fully managed generative AI service. It provides access to multiple foundation models (FMs) such as Anthropic Claude, Amazon Titan, and others—without requiring ML infrastructure or model training.
It is the correct choice for building chatbots, text generation, image generation, and other gen-AI workloads.
C: Comprehend. Comprehend is used for NLP tasks like sentiment analysis, not generative AI.
D: Lex. Lex builds conversational chatbots, but not generative AI chatbots powered by foundation models.

**QUESTION 16**
2.	Your security team wants to automatically detect whether uploaded user profile photos contain inappropriate or unsafe content. Which AWS service would you use?
**A: Amazon Rekognition**
B: Amazon Comprehend
C: Amazon Polly
D: Amazon Lookout for Vision

Explanations:
**A: Amazon Rekognition – CORRECT.** Amazon Rekognition analyzes images and videos, including detecting unsafe or inappropriate content such as nudity, violence, or explicit imagery.
It is the correct service for analyzing photos uploaded by users.
B: Amazon Comprehend. Comprehend analyzes text, not images.
C: Amazon Polly. Polly converts text to speech.
D: Amazon Lookout for Vision. Lookout for Vision is used for industrial defect detection, not content moderation.
