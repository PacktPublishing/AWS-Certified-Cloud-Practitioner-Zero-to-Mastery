**QUESTION 1**
You’re running mission-critical workloads on AWS, and your system goes down. Which support plan ensures a response in less than 15 minutes?
A: Business
B: Savings Plan
C: Developer
D: Enterprise

Explanations:
A: Business. The Business support plan does not offer service level agreements for mission-critical systems. And its fastest response time is under 1 hour for production systems. [https://aws.amazon.com/premiumsupport/plans](https://aws.amazon.com/premiumsupport/plans)
B: Savings Plan. This is a distractor. Savings Plans are related to pricing for EC2 instances, not support.
C: Developer. The Developer support plan does not offer service level agreements for mission-critical systems. And its fastest response time is under 12 hours for impaired systems. [https://aws.amazon.com/premiumsupport/plans](https://aws.amazon.com/premiumsupport/plans)
**D: Enterprise – CORRECT.**The Enterprise support plan ensures a response in less than 15 minutes for mission-critical systems. It is the only plan that offers this level of service. [https://aws.amazon.com/premiumsupport/plans](https://aws.amazon.com/premiumsupport/plans)

**QUESTION 2**
Your team is working on right-sizing your infrastructure. For example, rather than having two EC2 instances running at 30% capacity, you consolidate to a single host running at 60% capacity. This concept of right-sizing is covered by which pillar of the Well-Architected Framework?
A: Security
B: Sustainability
C: Reliability
D: Operational Excellence

Explanations:
A: Security. The Security pillar encompasses the ability to protect data, systems, and assets to take advantage of cloud technologies to improve your security. [https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html)
**B: Sustainability – CORRECT.**The Sustainability pillar of the Well-Architected Framework focuses on environmental impacts, especially energy consumption and efficiency. [https://docs.aws.amazon.com/wellarchitected/latest/framework/sus-design-principles.html](https://docs.aws.amazon.com/wellarchitected/latest/framework/sus-design-principles.html)
C: Reliability. The Reliability pillar encompasses the ability of a workload to perform its intended function correctly and consistently when it’s expected to. [https://docs.aws.amazon.com/wellarchitected/latest/framework/reliability.html](https://docs.aws.amazon.com/wellarchitected/latest/framework/reliability.html)
D: Operational Excellence. The Operational Excellence pillar includes the ability to support development and run workloads effectively, gain insight into their operations, and to continuously improve supporting processes and procedures to deliver business value. [https://docs.aws.amazon.com/wellarchitected/latest/framework/operational-excellence.html](https://docs.aws.amazon.com/wellarchitected/latest/framework/operational-excellence.html)

**QUESTION 3**
You need to update the email address associated with your AWS account. Which of the following statements is true in this scenario?
A: You must be logged in as the root user to make this change
B: You must be logged in as an IAM user to make this change
C: You must contact AWS support to make this change
D: You cannot change the email address associated with your AWS account

Explanations:
**A: You must be logged in as the root user to make this change – CORRECT.**There are several tasks that can only be accomplished by the root user. These include: closing an AWS account, changing an AWS support plan, and changing AWS account settings, such as an email address.
B: You must be logged in as an IAM user to make this change. Only the root user can make changes to AWS account settings, including the email address.
C: You must contact AWS support to make this change. The root user is able to make changes to AWS account settings, including the email address.
D: You cannot change the email address associated with your AWS account. The root user is able to make changes to AWS account settings, including the email address.

**QUESTION 4**
You’re an experienced .NET developer, but don’t have any experience with AWS. Which service can you use to quickly deploy your code?
A: Elastic Beanstalk
B: CloudFormation
C: CodeCommit
D: EC2 instances

Explanations:
**A: Elastic Beanstalk – CORRECT.**Elastic Beanstalk is a “platform as a service.” That means you’re only responsible for the code and not the infrastructure. As an experienced developer, this would be easiest way to deploy code without having to learn about the underlying AWS services. [https://aws.amazon.com/elasticbeanstalk](https://aws.amazon.com/elasticbeanstalk/)
B: CloudFormation. CloudFormation is AWS’s “infrastructure as code” solution. In a JSON/YAML template, you define the resources you want to build, and then CloudFormation builds them. The question is asking about deploying application code, not code to build infrastructure, so CloudFormation wouldn’t make sense in this context. [https://aws.amazon.com/cloudformation](https://aws.amazon.com/cloudformation/)
C: CodeCommit. CodeCommit is a source control repository, used to store code that you write. While CodeCommit can be used as part of a pipeline that ultimately deploys code, Elastic Beanstalk is the easiest way to deploy code without needing to understanding the underlying AWS infrastructure. [https://aws.amazon.com/elasticbeanstalk](https://aws.amazon.com/elasticbeanstalk/)
D: EC2 instances. It is true that you can deploy code directly to an EC2 instance, but this approach would require you to understand the AWS infrastructure and how things can work together. Elastic Beanstalk is a “platform as a service,” which means you can simply deploy your code, and all of the underlying work is done for you. [https://aws.amazon.com/elasticbeanstalk](https://aws.amazon.com/elasticbeanstalk/)

**QUESTION 5**
Your team uses Elastic Block Store (EBS), DynamoDB and Relational Database Service (RDS). Which service allows you to back up all of these services from a single location?
A: Storage Gateway
B: AWS Replicas
C: AWS Backup
D: Snow Family of Products

Explanations:
A: Storage Gateway. Storage Gateway allows you to store on-premises resources in the cloud, such as for backup purposes. All the services mentioned in the question are AWS services, so there wouldn’t be a need for a hybrid backup solution such as Storage Gateway. AWS Backup can be used to achieve what is asked in the question. [https://aws.amazon.com/backup](https://aws.amazon.com/backup)
B: AWS Replicas. This is a distractor. Though some services offer the ability to make replicas (such as RDS), there is no such service as AWS Replicas.
**C: AWS Backup – CORRECT.**AWS Backup allows you to set up and schedule regular backup jobs that include other services such as EBS, DynamoDB and RDS. All of this can be done from the single AWS Backup interface. [https://aws.amazon.com/backup](https://aws.amazon.com/backup)
D: Snow Family of Products. The Snow family of products can be used to transfer large amounts of data securely from on-premises to AWS. However, this tends to be more of a one-time transfer, such as for migration of data. AWS Backup can be used to achieve what is asked in the question. [https://aws.amazon.com/backup](https://aws.amazon.com/backup)

**QUESTION 6**
Your company has several applications that use EC2, Aurora and S3. The applications are experiencing performance problems, and you suspect there might be an issue with one or more of the underlying AWS services. Where can you see information about issues affecting your applications?
A: Service Health Dashboard
B: Trusted Advisor
C: CloudWatch Alerts
D: Personal Health Dashboard

Explanations:
A: Service Health Dashboard. The Service Health Dashboard is a public site available to anyone at [status.aws.amazon.com](https://health.aws.amazon.com/health/status). This provides status of all services around the world, and is not specific to the services you are running.
B: Trusted Advisor. Trusted Advisor inspects your environment and makes recommendations across five categories based on best practices: cost optimization, performance, security, fault tolerance, service limits/quotas. [https://aws.amazon.com/premiumsupport/technology/trusted-advisor/](https://aws.amazon.com/premiumsupport/technology/trusted-advisor/)
C: CloudWatch Alerts. CloudWatch alerts can be set up to notify you of various events that you define ahead of time. For example, if an EC2 instance goes down, you can receive an alert. However, this would not provide status of the various AWS services you are using. The Personal Health Dashboard is the best place to view this information.
**D: Personal Health Dashboard – CORRECT.**The Personal Health Dashboard displays information about specific services that you are using. It requires an AWS account, and can be accessed through the AWS Management Console. It can be found at phd.aws.amazon.com.

**QUESTION 7**
Which of the following is a benefit of using AWS?
A: Bills are a set amount each month
B: Reduced capital expenses
C: AWS reviews application code to ensure it is secure
D: More control of physical infrastructure

Explanations:
A: Bills are a set amount each month. AWS operates on a “pay as you go” principle, meaning you pay for the resources you use (rather than pay a flat cost). This generally means that your bill will NOT be the same amount each month.
**B: Reduced capital expenses – CORRECT.**Total cost of ownership (TCO) includes capital (up-front) expenses plus operating (ongoing) expenses. AWS generally reduces capital expenses.
C: AWS reviews application code to ensure it is secure. According to the Shared Responsibility Model, the customer is responsible for security of the code they deploy to the cloud. This is not something that AWS does. [https://aws.amazon.com/compliance/shared-responsibility-model](https://aws.amazon.com/compliance/shared-responsibility-model)
D: More control of physical infrastructure. According to the Shared Responsibility Model, AWS is responsible for security OF the cloud, which includes the physical real estate and hardware that makes up the cloud. As a customer, you do not have control of the physical infrastructure. [https://aws.amazon.com/compliance/shared-responsibility-model](https://aws.amazon.com/compliance/shared-responsibility-model)

**QUESTION 8**
Your team has built and deployed several apps to AWS, but are working on a new app and need to estimate the costs. Which service can you use to do this?
A: Cost Explorer
B: AWS Pricing Calculator
C: CloudWatch
D: AWS Budgets

Explanations:
A: Cost Explorer. AWS Cost Explorer can be used by existing customers to drill into their costs (actual and forecasted) using groupings and filtering. This service would allow you to forecast costs for an existing application, but the AWS Pricing Calculator is the best way to estimate costs for a new application. [https://calculator.aws](https://calculator.aws)
**B: AWS Pricing Calculator - CORRECT.**The AWS Pricing Calculator enables you to create estimates for AWS services. You can also select discounted pricing options, such as reserved instances and up-front payment terms to come up with more accurate estimates for your specific needs. This calculator is a public tool available to anyone. [https://calculator.aws](https://calculator.aws)
C: CloudWatch. CloudWatch is used for performance monitoring of applications and resources, such as CPU, memory, disk and GPU utilization and so on. While CloudWatch can integrate with CloudTrail (which logs the sign-in events mentioned in the question), CloudTrail is the service that would capture the events. [https://aws.amazon.com/cloudwatch/](https://aws.amazon.com/cloudwatch/)
D: AWS Budgets. AWS Budgets allow you to set a budget and monitor/alert when costs (or forecasted costs) meet a certain threshold. This service would not allow you to estimate costs for a new application. [https://aws.amazon.com/aws-cost-management/aws-budgets/](https://aws.amazon.com/aws-cost-management/aws-budgets/)

**QUESTION 9**
A network administrator needs to review traffic activity across the network, including VPCs, subnets and security groups. Which service can be used to get this information?
A: VPC Endpoints
B: CloudTrail
C: Network Logs
D: VPC Flow Logs

Explanations:
A: VPC Endpoints. VPC endpoints allow you to access other AWS services through a private AWS network. [https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints.html](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints.html)
B: CloudTrail. CloudTrail****captures user activity and API calls on an AWS account, which would include events such as sign-ins or creation of new resources. [https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)
C: Network Logs. This is a distractor. There isn’t a service called Network Logs. VPC Flow Logs would give you the information mentioned in the question. [https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html)
**D: VPC Flow Logs – CORRECT.**VPC Flow Logs capture the activity going to and from network interfaces in a VPC. [https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html)

**QUESTION 10**
Your team has identified several IP addresses from known hackers, and you want to write rules to block their access. Which AWS service allows you to write such rules?
A: AWS Config
B: AWS Web Application Firewall (WAF)
C: Security Groups
D: AWS Secrets Manager

Explanations:
A: AWS Config. AWS Artifact is a free, self-service portal used to access reports and agreements related to AWS’s compliance and security. [https://aws.amazon.com/artifact/](https://aws.amazon.com/artifact/)
**B: AWS Web Application Firewall (WAF) – CORRECT.** AWS Web Application Firewall (WAF) controls incoming and outgoing traffic for applications and websites, based on rules such as “block traffic from IP address X.” [https://aws.amazon.com/waf/](https://aws.amazon.com/waf/)
C: Security Groups. Security groups are firewalls used to control traffic at the EC2 instance level. [https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html)
D: AWS Secrets Manager. AWS Secrets Manager is used to securely store and rotate secrets, such as a database name/password. [https://aws.amazon.com/secrets-manager/](https://aws.amazon.com/secrets-manager/)

**QUESTION 11**
Your application running on an EC2 instance needs to access files stored in an S3 bucket. How can you do this while ensuring a private connection on the AWS network (i.e., not over the public internet)?
A: Private VPC Route
B: NAT Gateway
C: VPC Endpoints
D: Direct Connect

Explanations:
A: Private VPC Route. This is a distractor. While it is possible to create a route from a private subnet (to a NAT Gateway, for example), there is no such things as a “Private VPC Route.”
B: NAT Gateway. A NAT Gateway allows you to connect a private subnet to the internet (by connecting the NAT Gateway to the Internet Gateway). The way to achieve what the question is asking for is to use a VPC Endpoint. [https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints.html](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints.html)
**C: VPC Endpoints – CORRECT.**VPC endpoints allow you to access other AWS services through a private network (vs. going across the public internet). [https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints.html](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints.html)
D: Direct Connect. Direct Connect does not go over the public internet. However, Direct Connect is used to connect an on-premises data center to AWS. The question is asking about connecting one AWS service to another, which can be accomplished using VPC Endpoints.

**QUESTION 12**
Which of the following is a benefit of using AWS managed services?
A: Reduced IT labor costs
B: More control of the underlying infrastructure
C: A dedicated Concierge team for support
D: More options for operating systems

Explanations:
**A: Reduced IT labor costs – CORRECT.**With an AWS managed service, AWS provisions the underlying infrastructure, handles patching, updates, etc. As a customer, you simply use the service (like a database, for example). Because you don’t need your own staff to do the underlying work, this is one way you can reduce your labor costs.
B: More control of the underlying infrastructure. With a managed service, AWS is responsible for the underlying infrastructure (setting it up the instances, installing the operating systems, applying updates, patches and so on). So this answer is incorrect.
C: A dedicated Concierge team for support. This is a distractor. The Concierge team comes into play with AWS support plans, and specifically the Enterprise plan.
D: More options for operating systems. With a managed service, AWS is responsible for the underlying infrastructure (setting it up the instances, installing the operating systems, applying updates, patches and so on). So this answer is incorrect.

**QUESTION 13**
Under the AWS Shared Responsibility Model, which of the following is a customer’s responsibility?
A: Ensuring that data is encrypted at rest
B: Patching the network infrastructure
C: Physical security of data centers
D: Ensuring that network cables are correctly attached

Explanations:
**A: Ensuring that data is encrypted at rest – CORRECT.**According to the AWS Shared Responsibility Model, AWS is responsible for security OF the cloud (meaning data centers, physical hardware, etc.) and the customer is responsible for security IN the cloud. AWS provides the ability to encrypt data at rest, but it is the responsibility of the customer enable that encryption (such as for an EBS volume). [https://aws.amazon.com/compliance/shared-responsibility-model](https://aws.amazon.com/compliance/shared-responsibility-model)
B: Patching the network infrastructure. According to the AWS Shared Responsibility Model, AWS is responsible for security OF the cloud (meaning data centers, physical hardware, etc.) and the customer is responsible for security IN the cloud. Network infrastructure would be the responsibility of AWS. [https://aws.amazon.com/compliance/shared-responsibility-model](https://aws.amazon.com/compliance/shared-responsibility-model)
C: Physical security of data centers. According to the AWS Shared Responsibility Model, AWS is responsible for security OF the cloud (meaning data centers, physical hardware, etc.) and the customer is responsible for security IN the cloud. Network infrastructure would be the responsibility of AWS. Physical security of data centers would be the responsibility of AWS. [https://aws.amazon.com/compliance/shared-responsibility-model](https://aws.amazon.com/compliance/shared-responsibility-model)
D: Ensuring that network cables are correctly attached. According to the AWS Shared Responsibility Model, AWS is responsible for security OF the cloud (meaning data centers, physical hardware, etc.) and the customer is responsible for security IN the cloud. Network infrastructure would be the responsibility of AWS. Network cabling would be the responsibility of AWS. [https://aws.amazon.com/compliance/shared-responsibility-model](https://aws.amazon.com/compliance/shared-responsibility-model)

**QUESTION 14**
To secure your AWS resources, you currently use security groups and network access control lists (NACLs). What other services can you use to enhance security in your AWS environment, and specifically protect against DDoS attacks?
A: AWS Web Application Firewall (WAF)
B: AWS Shield
C: AWS Key Management System (KMS)
D: Amazon Macie

Explanations:
A: AWS Web Application Firewall (WAF). AWS Web Application Firewall (WAF) controls incoming and outgoing traffic for applications and websites, based on rules such as “block traffic from IP address X.” The Advanced version of AWS Shield also includes AWS Web Application Firewall (WAF), but AWS Shield is the managed service specifically for DDoS protection. [https://aws.amazon.com/waf/](https://aws.amazon.com/waf/)
**B: AWS Shield - CORRECT.**AWS Shield is a service used to protect against Distributed Denial of Service (DDoS) attacks. The Advanced version of AWS Shield also includes AWS Web Application Firewall (WAF), but AWS Shield is the managed service specifically for DDoS protection. [https://aws.amazon.com/shield/](https://aws.amazon.com/shield/)
C: AWS Key Management System (KMS). KMS is used to generate ENCRYPTION keys, which are used to encrypt (scramble) your data. These are used by services such as Elastic Block Store, S3 and Lambda to encrypt data. [https://aws.amazon.com/kms/](https://aws.amazon.com/kms/)
D: Amazon Macie. Amazon Macie scans for, and analyzes, personally identifiable information, or PII, or S3 buckets. [https://aws.amazon.com/macie/](https://aws.amazon.com/macie/)

**QUESTION 15**
Your team has been asked to reduce your AWS costs by reevaluating data storage needs. You identify some data that is rarely accessed, and it is okay if it takes up to 48 hours to retrieve the data when it’s needed. Which data storage solution would be most cost-effective for this scenario?
A: S3 Glacier Deep Archive
B: Relational Database Service (RDS)
C: Elastic Block Store (EBS)
D: S3 Standard

Explanations:
**A: S3 Glacier Deep Archive – CORRECT.**S3 Glacier Deep Archive should be used to store data that rarely needs to be accessed. The default retrieval time is 12 hours, which meets the requirements stated in the question. [https://aws.amazon.com/s3/storage-classes/glacier/](https://aws.amazon.com/s3/storage-classes/glacier/)
B: Relational Database Service (RDS). Generally speaking, when data does not need to be accessed frequently, it makes sense to archive it into the different S3 storage classes. The Relational Database Service is used for active data access and storage, and does not offer discounts based on time to retrieval. [https://aws.amazon.com/s3/storage-classes/glacier/](https://aws.amazon.com/s3/storage-classes/glacier/)
C: Elastic Block Store (EBS). An Elastic Block Store (EBS) volume can be thought of as a hard drive for an EC2 instance. It can only be attached to instance at a time, and does not offer archiving abilities or discounts like S3 does. S3 Glacier Deep Archive would make the most sense for the scenario described. [https://aws.amazon.com/s3/storage-classes/glacier/](https://aws.amazon.com/s3/storage-classes/glacier/)
D: S3 Standard. S3 Standard storage should be used for active data storage/access, when files need to be retrieved immediately. It does not offer discounts for longer retrieval times. S3 Glacier Deep Archive would make the most sense for the scenario described. [https://aws.amazon.com/s3/storage-classes/glacier/](https://aws.amazon.com/s3/storage-classes/glacier/)

**QUESTION 16**
Your team recently re-architected a photo sharing application to use a Simple Queue Service (SQS) queue, rather than sending photos directly to a photo processing service. This is an example of which design principle?
A: Agility
B: Think parallel
C: Elasticity
D: Loose coupling

Explanations:
A: Agility. Agility is the ability to rapidly develop, test and launch applications to deliver business value.
B: Think parallel. Thinking parallel means to consider workloads that can run in parallel. For example, rather than running 1 long data processing job that takes 24 hours on 1 server, break it into pieces so that 24 servers can run for only 1 hour each and accomplish the same thing.
C: Elasticity. Elasticity is the ability to adapt to workload changes (both up and down), usually in a dynamic, short-term way.
**D: Loose coupling – CORRECT.**Loose coupling refers to****breaking parts of a system into smaller, independent parts so that an application can better handle failures. A queue, and specifically an SQS queue, is one popular way to achieve loose coupling in AWS.

**QUESTION 17**
Which of the following describes the concept of elasticity in AWS?
A: The ability to direct traffic across multiple Availability Zones
B: Only paying for what you use
C: The ability to rapidly develop, test and launch applications
D: The ability to automatically scale resources up and down as needed

Explanations:
A: The ability to direct traffic across multiple Availability Zones. Directing traffic across multiple Availability Zones would be a way to implement the concept of high availability.
B: Only paying for what you use. This is an example of “pay-as-you-go,” which means you only pay for what you need in AWS, and only when you use it.
C: The ability to rapidly develop, test and launch applications. Agility is the ability to rapidly develop, test and launch applications to deliver business value.
**D: The ability to automatically scale resources up and down as needed – CORRECT.**Elasticity is the ability to adapt to workload changes (both up and down), usually in a dynamic, short-term way.

**QUESTION 18**
Resources in a private subnet need to access the internet for periodic software updates. How can you accomplish this?
A: Internet Gateway
B: NAT Gateway
C: Site-to-Site VPN
D: VPC Endpoints

Explanations:
A: Internet Gateway. It is true that an Internet Gateway enables internet access, but this is only part of the solution. When working with a private subnet (i.e., one that doesn’t have a direct route to the Internet Gateway), you will need to use a NAT Gateway as an in-between point to then direct traffic to the Internet Gateway. [https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)
**B: NAT Gateway – CORRECT.**To enable internet access from a private subnet, you should create a NAT Gateway in a public subnet, add a route from a private instance to it, and then add a route from the NAT Gateway to the Internet Gateway (at the VPC level). [https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)
C: Site-to-Site VPN. Site-to-Site VPN is used to connect an on-premises location to AWS, so would not apply in this scenario. [https://docs.aws.amazon.com/vpn/latest/s2svpn/VPC_VPN.html](https://docs.aws.amazon.com/vpn/latest/s2svpn/VPC_VPN.html)
D: VPC Endpoints. VPC endpoints allow you to access other AWS services through a private AWS network. These are not used to access the public internet. [https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints.html](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints.html)

**QUESTION 19**
Which AWS service can be used to create dashboards and visualize data?
A: CloudWatch
B: S3
C: Athena
D: QuickSight

Explanations:
A: CloudWatch. CloudWatch is used for performance monitoring of applications and resources, such as CPU, memory, disk and GPU utilization and so on. [https://aws.amazon.com/cloudwatch/](https://aws.amazon.com/cloudwatch/)
B: S3. S3 is used for object (file) storage. While other services can pull data from S3 and build visualizations from it, S3 itself does not offer visualization and dashboard capabilities. [https://aws.amazon.com/s3/](https://aws.amazon.com/s3/)
C: Athena. Athena is used to query data in an S3 bucket using SQL statements. [https://aws.amazon.com/athena](https://aws.amazon.com/athena)
**D: QuickSight – CORRECT.**QuickSight allows you to get “sight” (visualization) of your data using dashboards, reports and other visualizations. [https://aws.amazon.com/quicksight/](https://aws.amazon.com/quicksight/)

**QUESTION 20**
A company wants to establish a dedicated private connection from their on-premises data center to AWS. The connection cannot go over the public internet. Which option should they choose?
A: Direct Connect
B: Site-to-Site VPN
C: PrivateLink
D: Storage Gateway

Explanations:
**A: Direct Connect – CORRECT.**Direct Connect****offers a dedicated physical connection from an on-premises data center to AWS. It does not go over the public internet. [https://aws.amazon.com/directconnect/](https://aws.amazon.com/directconnect/)
B: Site-to-Site VPN. Site-to-Site VPN connections go over the public internet, so would not fulfill the requirements in this scenario. [https://docs.aws.amazon.com/vpn/latest/s2svpn/VPC_VPN.html](https://docs.aws.amazon.com/vpn/latest/s2svpn/VPC_VPN.html)
C: PrivateLink. PrivateLink is used to connect AWS resources in one Virtual Private Network (VPC) to another VPC. It can’t be used to connect to on-premises resources. [https://docs.aws.amazon.com/whitepapers/latest/aws-vpc-connectivity-options/aws-privatelink.html](https://docs.aws.amazon.com/whitepapers/latest/aws-vpc-connectivity-options/aws-privatelink.html)
D: Storage Gateway. Storage Gateway allows you to store on-premises resources in the cloud, such as for backup purposes. However, Storage Gateway does not establish the actual connection between AWS and on-premises data centers. To get a private connection, you want to use Direct Connect. [https://aws.amazon.com/storagegateway/](https://aws.amazon.com/storagegateway/)

**QUESTION 21**
A global media company wants to increase the speed of their video streaming for customers around the world. What service should they use?
A: CloudFront
B: Edge Locations
C: Route 53
D: S3 Transfer Accelerator

Explanations:
**A: CloudFront – CORRECT.**CloudFront is AWS’s content delivery network (CDN), and its primary goal is to speed up delivery of content to end users, especially media files like videos and images.****[https://aws.amazon.com/cloudfront/](https://aws.amazon.com/cloudfront/)
B: Edge Locations. Edge Locations are used by CloudFront to do caching, but the CloudFront service itself is the most appropriate answer for this question. [https://aws.amazon.com/cloudfront/](https://aws.amazon.com/cloudfront/)
C: Route 53. Route 53 is AWS’s managed DNS service. It can be used to purchase/register domain names, as well as handle DNS routing (such as routing IP address 12.34.56.78 to mywebsite.com). [https://aws.amazon.com/route53/](https://aws.amazon.com/route53/)
D: S3 Transfer Accelerator. S3 Transfer Accelerator speeds up transfers of objects to and from an S3 bucket. While it does route traffic through CloudFront edge locations, CloudFront is the most appropriate answer here. As a content delivery network (CDN), the primary function of CloudFront is to increase the speed to customers, especially for media files. [https://aws.amazon.com/cloudfront](https://aws.amazon.com/cloudfront)

**QUESTION 22**
You store a large amount of sales data in an S3 bucket. Which service can be used to query this data using SQL statements?
A: Athena
B: S3 Query
C: Relational Database Service (RDS)
D: Inspector

Explanations:
**A: Athena – CORRECT.**Athena is used to query data in an S3 bucket using SQL statements. [https://aws.amazon.com/athena](https://aws.amazon.com/athena)
B: S3 Query. This is a distractor. There is not a service called S3 Query.
C: Relational Database Service (RDS). The Relational Database Service (RDS) and its various engines support SQL statements. However, these are databases, and question is asking about things stored in S3 (object storage, not a database).
D: Inspector. Amazon Inspector monitors EC2 instances and ECR repositories for software vulnerabilities and network exposure. [https://aws.amazon.com/inspector/](https://aws.amazon.com/inspector/)

**QUESTION 23**
As you start to learn AWS, you want to set up an alert to notify you when your AWS costs go over $20. Which service can you use to do this?
A: CloudTrail
B: AWS Budgets
C: Cost Explorer
D: Cost and Usage Report

Explanations:
A: CloudTrail. CloudTrail****captures user activity and API calls on an AWS account, which would include events such as sign-ins from the root account. This would not send alerts based on costs. [https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)
**B: AWS Budgets – CORRECT.**AWS Budgets allow you to set a budget and monitor/alert when costs (or forecasted costs) meet a certain threshold. [https://aws.amazon.com/aws-cost-management/aws-budgets/](https://aws.amazon.com/aws-cost-management/aws-budgets/)
C: Cost Explorer. AWS Cost Explorer can be used by existing customers to drill into their costs (actual and forecasted) using groupings and filtering. [https://aws.amazon.com/aws-cost-management/aws-cost-explorer](https://aws.amazon.com/aws-cost-management/aws-cost-explorer/)
D: Cost and Usage Report. The Cost and Usage report allows you to publish reports to an S3 bucket. These reports can break down costs by hour, day or month, and include other information such as services and tags. [https://docs.aws.amazon.com/cur/latest/userguide/what-is-cur.html](https://docs.aws.amazon.com/cur/latest/userguide/what-is-cur.html)

**QUESTION 24**
Your company hosts a static website using S3. Which service can you use to achieve lower latency and faster speeds for your users?
A: Route 53
B: Read replicas
C: CloudFront
D: Global Accelerator

Explanations:
A: Route 53. Route 53 is AWS’s managed DNS service. It can be used to purchase/register domain names, as well as handle DNS routing (such as routing IP address 12.34.56.78 to mywebsite.com). [https://aws.amazon.com/route53/](https://aws.amazon.com/route53/)
B: Read replicas. Read replicas are commonly used with the Relational Database Service (RDS), where a read-only copy of your database is placed in a second Availability Zone or region. For users who only need to read data from the database, they can be directed to this copy, which takes load off the primary database. However, the question is specifically asking about S3, which is object storage, not a database, so RDS is a distractor.
**C: CloudFront – CORRECT.**CloudFront is AWS’s content delivery network (CDN), and its primary goal is to speed up delivery of content to end users, especially media files like videos and images.****CloudFront can integrate with S3 to speed up delivery of static website resources. [https://aws.amazon.com/cloudfront/](https://aws.amazon.com/cloudfront/)
D: Global Accelerator. Global Accelerator is used to improve speeds for a variety of applications. It does this by improving routing of network traffic, moving it off the public internet. For a scenario such as the one in the question, this is the primary purpose of a content delivery network (CDN), to reduce latency for end users. CloudFront integrates with S3 static websites, and would be the best way to achieve what is being asked. [https://aws.amazon.com/cloudfront](https://aws.amazon.com/cloudfront)

**QUESTION 25**
You need to scan S3 buckets to ensure there is no personally identifiable information (PII). Which AWS service should you use?
A: AWS Config
B: AWS Security Hub
C: Amazon Macie
D: Amazon Inspector

Explanations:
A: AWS Config. AWS Config is used to inventory, record and audit the configuration of your AWS resources. [https://aws.amazon.com/config/](https://aws.amazon.com/config/)
B: AWS Security Hub. AWS Security Hub provides a consolidated view of security findings in your account (checked against best practices). [https://aws.amazon.com/security-hub/](https://aws.amazon.com/security-hub/)
**C: Amazon Macie – CORRECT.**Amazon Macie scans for, and analyzes, personally identifiable information, or PII, or S3 buckets. [https://aws.amazon.com/macie/](https://aws.amazon.com/macie/)
D: Amazon Inspector. Amazon Inspector monitors EC2 instances and ECR repositories for software vulnerabilities and network exposure. [https://aws.amazon.com/inspector/](https://aws.amazon.com/inspector/)

**QUESTION 26**
Your company is in the initial stages of a large migration from on-premises to AWS. Very few of your staff have AWS skills, and you need a team of AWS experts to guide the work in the initial stages. How can you get this help?
A: AWS Professional Services
B: AWS Support Center
C: AWS Concierge Support
D: AWS Knowledge Center

Explanations:
**A: AWS Professional Services – CORRECT.**AWS Professional Services (Pro Serve) is AWS’s consulting arm. It would make sense to engage them for a migration effort such as the one described in the question.
B: AWS Support Center. The AWS Support Center is accessed through the AWS Management Console, and is used to open support cases for technical, billing or other issues. This would not offer the guidance/consulting referred to in the question.
C: AWS Concierge Support. The Concierge support team comes into play with the Enterprise support plan, where you get a dedicated team to help with billing and account questions. This would not offer the guidance/consulting referred to in the question.
D: AWS Knowledge Center. The AWS Knowledge Center is an extensive list of FAQs related to various AWS services. This would not offer the guidance/consulting referred to in the question.

**QUESTION 27**
For compliance reasons, you need to ensure objects in an S3 bucket can’t be deleted or overwritten. Which S3 feature should you use?
A: Cross-region replication
B: Block all public access
C: Static website hosting
D: Object lock

Explanations:
A: Cross-region replication. Cross-region replication will make a copy of an S3 object and place it in another region. While this can be used to ensure backup copies are available, it will not prevent someone from deleting or overwriting objects. Object lock would accomplish the goal described in the question. [https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html)
B: Block all public access. Blocking public access will prevent the general public from accessing objects. However, it does not prevent deletion or overwriting of objects by internal users or roles. Object lock would accomplish the goal described in the question. [https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html)
C: Static website hosting. It is possible to host a static website using an S3 bucket. However, this is not related to deleting or overwriting objects in the bucket. Object lock would accomplish the goal described in the question. [https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html)
**D: Object lock – CORRECT.**Under the Advanced Settings for an S3 bucket, you can enable version lock, which will prevent objects from being deleted or overwritten. [https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html)

**QUESTION 28**
An engineer on your team needs to read from an S3 bucket, so you attach a policy to the IAM user with only those permissions. This is an example of which security best practice?
A: The principle of least-privileged access
B: Enabling permissions at the user group level
C: Using secret access key IDs
D: Using IAM roles

Explanations:
**A: The principle of least-privileged access – CORRECT. The principle of least-privileged access states that users (or roles) should have the minimum permissions needed to accomplish a task.**
B: Enabling permissions at the user group level. It IS considered a best practice to manage permissions at the user group level (vs. individual users). However, the scenario described in the question is for an individual user.
C: Using secret access key IDs. Secret access key IDs are required to programmatically access AWS, such as through the Command Line Interface (CLI) or Software Development Kit (SDK). This answer would not make sense in the context of the question.
D: Using IAM roles. IAM roles are used to temporarily grant access to some resource. Typically they are used to grant access from one AWS service (such as EC2) to another (such as S3), and this is considered a best practice. However, the question is asking about applying permissions to an individual user, so this answer would not make sense in that context.

**QUESTION 29**
You work with a team of machine learning specialists who need to set up a long-running data processing job. This job is not mission-critical, and it is okay to interrupt and resume it. You would like to get discount pricing for this workload. Which EC2 pricing plan makes the most sense for this use case?
A: On-Demand
B: Spot Instances
C: Business Plan
D: Reserved Instances

Explanations:
A: On-Demand. With On-Demand Instances, you pay, by the second (minimum of 60 seconds), for instances you launch. This option would not provide the discount pricing mentioned in the question. [https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html)
**B: Spot Instances – CORRECT.**With a Spot Instance, you can bid (specify the price you want to pay) on unused EC2 capacity. This can provide savings of up to 90% over On-Demand Instances. With this model, instances can be shut down at any time. However, because the identified workloads are interruptible, this would still be a valid solution. [https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html)
C: Business Plan. This is a distractor. Business Plan refers to a support plan, not an EC2 purchasing option. [https://aws.amazon.com/premiumsupport/plans](https://aws.amazon.com/premiumsupport/plans)
D: Reserved Instances. Reserved instances can provide savings of up to 70%. This solution makes sense for long-running workloads, such as databases, and can be reserved for 1-3 years. Because the workload referenced in the question can be interrupted, Spot Instances would provide a bigger pricing discount. [https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html)

**QUESTION 30**
Why might a company choose to use Consolidated Billing?
A: To receive multiple bills per account
B: To receive volume discount pricing
C: To get access to Cost Explorer
D: To grant group permissions on billing information

Explanations:
A: To receive multiple bills per account. Consolidated Billing enables you to receive a single bill that rolls up costs for multiple accounts. [https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/consolidated-billing.html](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/consolidated-billing.html)
**B: To receive volume discount pricing – CORRECT.**When using AWS Organizations and Consolidated Billing, it’s possible to combine accounts to qualify for discount pricing. For example, if one account doesn’t have enough volume to qualify, you can combine several accounts to qualify. [https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/consolidated-billing.html](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/consolidated-billing.html)
C: To get access to Cost Explorer. Cost Explorer is not reliant on AWS Organizations or Consolidated Billing. Cost Explorer is available to all customers. [https://aws.amazon.com/aws-cost-management/aws-cost-explorer/](https://aws.amazon.com/aws-cost-management/aws-cost-explorer/)
D: To grant group permissions on billing information. Permissions are set up and managed using IAM, not the Consolidated Billing feature of AWS Organizations.

**QUESTION 31**
Which of the following is an example of designing for failure?
A: Deploying an application to multiple Availability Zones
B: Using the smallest EC2 instance size needed to support a workload
C: Using the Simple Notification Service (SNS) to alert on failures
D: Creating a target group of multiple servers

Explanations:
**A: Deploying an application to multiple Availability Zones – CORRECT.**Designing for failure is a key design principle of the [Reliability domain of the Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel-dp.html). This deals with the ability of a workload to perform its intended function correctly and consistently when it’s expected to. If an application is deployed to multiple Availability Zones, then if one AZ fails, the application can fail over to another.
B: Using the smallest EC2 instance size needed to support a workload. The size of the EC2 instance will affect things like performance and cost, but it would not help with handling failures.
C: Using the Simple Notification Service (SNS) to alert on failures. It is true that SNS can be used to send alerts if something fails, the idea behind “Designing for Failure” is to avoid those failures in the first place. Deploying to multiple Availability Zones is a key way to accomplish this.
D: Creating a target group of multiple servers. A target group is used by an auto-scaling group, which is used to scale up/down EC2 instances as needed. While an auto-scaling group can be used to replace unhealthy instances, this answer is a distractor in the way that it is worded. Just creating a target group by itself (without the auto-scaling group) will not help with failures.

**QUESTION 32**
Which pillar of the Well-Architected Framework covers the ability to use advanced technologies right away?
A: Sustainability
B: Performance Efficiency
C: Reliability
D: Operational Excellence

Explanations:
A: Sustainability. The Sustainability pillar of the Well-Architected Framework focuses on environmental impacts, especially energy consumption and efficiency. [https://docs.aws.amazon.com/wellarchitected/latest/framework/sus-design-principles.html](https://docs.aws.amazon.com/wellarchitected/latest/framework/sus-design-principles.html)
**B: Performance Efficiency – CORRECT.**One of the design principles of the Performance Efficiency pillar is to “Democratize advanced technologies.” [https://docs.aws.amazon.com/wellarchitected/latest/framework/perf-dp.html](https://docs.aws.amazon.com/wellarchitected/latest/framework/perf-dp.html)
C: Reliability. The Reliability pillar encompasses the ability of a workload to perform its intended function correctly and consistently when it’s expected to. [https://docs.aws.amazon.com/wellarchitected/latest/framework/reliability.html](https://docs.aws.amazon.com/wellarchitected/latest/framework/reliability.html)
D: Operational Excellence. The Operational Excellence pillar includes the ability to support development and run workloads effectively, gain insight into their operations, and to continuously improve supporting processes and procedures to deliver business value. [https://docs.aws.amazon.com/wellarchitected/latest/framework/operational-excellence.html](https://docs.aws.amazon.com/wellarchitected/latest/framework/operational-excellence.html)

**QUESTION 33**
Your company has a fleet of 2,000 EC2 instances, and you need to apply a patch to all of them. How can you accomplish this with the least amount of administrative effort?
A: Use AWS Systems Manager to install the patches
B: Log into each instance and install the update
C: Use AWS Config to install the patches
D: Ask the owner of each instance to apply the patch as part of their development process

Explanations:
**A: Use AWS Systems Manager to install the patches – CORRECT.**One of the primary functions of Systems Manager is to patch/update a fleet of servers from a single place. This would be the easiest way to meet the requirements mentioned in the question. [https://aws.amazon.com/systems-manager/](https://aws.amazon.com/systems-manager/)
B: Log into each instance and install the update. While this approach would technically work, it would require a lot of administrative effort. Systems Manager would be the preferred way to accomplish this requirement. [https://aws.amazon.com/systems-manager/](https://aws.amazon.com/systems-manager/)
C: Use AWS Config to install the patches. AWS Config is used to inventory and record activity on resource configuration, and is commonly used for audit purposes. This is not how you would apply patches to a fleet of instances. [https://aws.amazon.com/config](https://aws.amazon.com/config)
D: Ask the owner of each instance to apply the patch as part of their development process. While this approach would technically work, it would require a lot of administrative effort. Systems Manager would be the preferred way to accomplish this requirement. [https://aws.amazon.com/systems-manager/](https://aws.amazon.com/systems-manager/)

**QUESTION 34**
Your company is going through a routine audit for applications hosted on AWS. The auditor asks if AWS is compliant with the Payment Card Industry, or PCI. Which service can you use to provide them a report showing AWS’s compliance?
A: AWS Artifact
B: AWS Trusted Advisor
C: AWS Security Hub
D: AWS Shield

Explanations:
**A: AWS Artifact – CORRECT.**AWS Artifact is a free, self-service portal used to access reports and agreements related to AWS’s compliance and security. [https://aws.amazon.com/artifact/](https://aws.amazon.com/artifact/)
B: AWS Trusted Advisor. AWS Trusted Advisor provides recommendations to help you follow best practices. AWS Artifact is the service you need for reports and agreements related to AWS’s compliance and security. [https://aws.amazon.com/premiumsupport/technology/trusted-advisor/](https://aws.amazon.com/premiumsupport/technology/trusted-advisor/)
C: AWS Security Hub. AWS Security Hub provides a consolidated view of security findings in your account (checked against best practices). [https://aws.amazon.com/security-hub/](https://aws.amazon.com/security-hub/)
D: AWS Shield. AWS Shield is a service used to protect against Distributed Denial of Service (DDoS) attacks. [https://aws.amazon.com/shield/](https://aws.amazon.com/shield/)

**QUESTION 35**
You’re a new developer on an AWS project, and you’ll need to programmatically access AWS using the Software Development Kit (SDK). What steps do you need to take to ensure your code works?
A: Using IAM, generate access keys
B: Generate a new customer-managed key using the Key Management Service (KMS)
C: Contact AWS Support and ask for programmatic access
D: Sign in with the root account

Explanations:
**A: Using IAM, generate access keys – CORRECT.**Access keys (which include an access key ID and a secret access key) allow a user to programmatically access/issues commands to AWS, such as through the Command Line Interface (CLI) or Software Development Kit (SDK). These can be generated through IAM.
B: Generate a new customer-managed key using the Key Management Service (KMS). This is a distractor. KMS is used to generate ENCRYPTION keys, which are used to encrypt (scramble) your data. These are used by services such as Elastic Block Store, S3 and Lambda to encrypt data. ACCESS keys are created by IAM, and allow users to programmatically access/issues commands to AWS, such as through the Command Line Interface (CLI) or Software Development Kit (SDK).
C: Contact AWS Support and ask for programmatic access. AWS Support cannot grant programmatic access. This should be done using access keys generated through IAM.
D: Sign in with the root account. As a best practice, you should avoid using the root account for day-to-day work. However, the root account would also need access keys to gain programmatic access, so this answer alone would not accomplish what the question is asking for.

**QUESTION 36**
An application spans three Availability Zones. This is an example of:
A: Pay-as-you-go
B: Global reach
C: High availability
D: Elasticity

Explanations:
A: Pay-as-you-go. Pay-as-you-go means you pay only for AWS resources when you need them.
B: Global reach. Global reach refers to the ability to get closer to your customers through a global infrastructure.
**C: High availability – CORRECT.**High availability is the ability of a system to continue functioning, even if some components fail. If an application is deployed to multiple Availability Zones, then if one AZ fails, the application can fail over to another.
D: Elasticity. Elasticity is the ability to adapt to workload changes (both up and down), usually in a dynamic, short-term way.

**QUESTION 37**
Which of the following is used to control the flow of traffic at the VPC subnet level?
A: IAM
B: Security Group
C: VPC Endpoint
D: Network Access Control List (ACL)

Explanations:
A: IAM. Identity and Access Management (IAM) is the service used to set up and manage users, user groups, roles and permissions. [https://aws.amazon.com/iam/](https://aws.amazon.com/iam/)
B: Security Group. A security group is a firewall that controls traffic in and out of an EC2 instance. [https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html)
C: VPC Endpoint. VPC endpoints allow you to access other AWS services through a private network (vs. going across the public internet). [https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints.html](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints.html)
**D: Network Access Control List (ACL) – CORRECT.**A network ACL is a firewall that controls traffic in and out of a subnet. [https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html)

**QUESTION 38**
“Operations as code” relates to which part of the Well-Architected Framework?
A: Cost Optimization
B: Operational Excellence
C: Sustainability
D: Performance Efficiency

Explanations:
A: Cost Optimization. The Cost Optimization pillar of the Well-Architected Framework includes the ability to run systems to deliver business value at the lowest price point. [https://docs.aws.amazon.com/wellarchitected/latest/framework/cost-optimization.html](https://docs.aws.amazon.com/wellarchitected/latest/framework/cost-optimization.html)
**B: Operational Excellence – CORRECT.** The Operational Excellence pillar of the Well-Architected Framework includes a design principle for performing operations as code. This means you define your infrastructure and applications as code that you can run repeatedly and consistently (rather than manually setting them up each time and leaving room for human errors and deviations). [https://docs.aws.amazon.com/wellarchitected/latest/framework/oe-design-principles.html](https://docs.aws.amazon.com/wellarchitected/latest/framework/oe-design-principles.html)
C: Sustainability. The Sustainability pillar of the Well-Architected Framework focuses on environmental impacts, especially energy consumption and efficiency. [https://docs.aws.amazon.com/wellarchitected/latest/framework/sus-design-principles.html](https://docs.aws.amazon.com/wellarchitected/latest/framework/sus-design-principles.html)
D: Performance Efficiency. The Performance Efficiency pillar of the Well-Architected Framework includes the ability to use computing resources efficiently to meet system requirements, and to maintain that efficiency as demand changes and technologies evolve. [https://docs.aws.amazon.com/wellarchitected/latest/framework/perf-dp.html](https://docs.aws.amazon.com/wellarchitected/latest/framework/perf-dp.html)

**QUESTION 39**
An application running on an EC2 instance needs to upload photos to an S3 bucket, and also write logs to CloudWatch. What is the best way to handle permissions in this scenario?
A: Create an IAM user that matches the ID of the EC2 instance, and grant it permissions on S3 and CloudWatch
B: Create a policy for S3 and CloudWatch, and attach it to the EC2 instance
C: Create a role with write permissions for S3 and CloudWatch, and assign the role to the EC2 instance
D: Create a user group for the EC2 instance

Explanations:
A: Create an IAM user that matches the ID of the EC2 instance, and grant it permissions on S3 and CloudWatch. This is a distractor. There is no correlation between IAM users and EC2 instance IDs.
B: Create a policy for S3 and CloudWatch, and attach it to the EC2 instance. A policy is used to grant permissions. However, it can only be attached to a principal, which can be a user, user group or role. A policy cannot be applied to an EC2 instance.
**C: Create a role with write permissions for S3 and CloudWatch, and assign the role to the EC2 instance - CORRECT.**An IAM role allows****an AWS service to temporarily assume permissions that the role has, and is the recommended way to grant permissions between services.
D: Create a user group for the EC2 instance. This is a distractor. An EC2 instance does not have an associated user group.

**QUESTION 40**
An on-premises application stores photos and files on a local file server. As a backup strategy, you would like to also store these files in AWS. Which AWS service enables you to leverage cloud storage from an on-premises location?
A: Elastic File System (EFS)
B: S3
C: Storage Gateway
D: Snowball

A: Elastic File System (EFS). Elastic File System (EFS) is a file system that can be accessed by multiple services at a time (such as EC2, Lambda, etc.). While EFS CAN be accessed by on-premises servers, Storage Gateway is a better fit for the storage/backup use case described in the question. [https://aws.amazon.com/storagegateway](https://aws.amazon.com/storagegateway/)
B: S3. S3 provides object storage in AWS. You CAN store things from on-premises into S3, but you will need to use Storage Gateway to make that connection first. [https://aws.amazon.com/storagegateway](https://aws.amazon.com/storagegateway/)
**C: Storage Gateway – CORRECT.**Storage Gateway allows you to store on-premises resources in the cloud, such as for backup purposes. [https://aws.amazon.com/storagegateway](https://aws.amazon.com/storagegateway/)
D: Snowball. The Snow family of products can be used to transfer large amounts of data securely from on-premises to AWS. However, this tends to be more of a one-time transfer, such as for migration of data. Storage Gateway is a better fit for the storage/backup use case described in the question. [https://aws.amazon.com/storagegateway](https://aws.amazon.com/storagegateway/)

**QUESTION 41**
Under the AWS Shared Responsibility Model for Lambda, which of the following is the customer responsible for?
A: Security of the code in the Lambda function
B: Creating EC2 instances that the Lambda functions run on
C: Patching underlying infrastructure
D: Physical security of the data center where the Lambda function is hosted

Explanations:
**A: Security of the code in the Lambda function – CORRECT.**Lambda is a serverless service, which means all underlying infrastructure, patching, etc. is handled by AWS. However, the customer is responsible for writing secure code in the Lambda function itself. [https://aws.amazon.com/lambda/](https://aws.amazon.com/lambda/)
B: Creating EC2 instances that the Lambda functions run on. Lambda is a serverless service, which means all underlying infrastructure, patching, etc. is handled by AWS. [https://aws.amazon.com/lambda/](https://aws.amazon.com/lambda/)
C: Patching underlying infrastructure. Lambda is a serverless service, which means all underlying infrastructure, patching, etc. is handled by AWS. [https://aws.amazon.com/lambda/](https://aws.amazon.com/lambda/)
D: Physical security of the data center where the Lambda function is hosted. Lambda is a serverless service, which means all underlying infrastructure, patching, etc. is handled by AWS. This would also include the physical security of the data center. [https://aws.amazon.com/lambda/](https://aws.amazon.com/lambda/)

**QUESTION 42**
Under the AWS Shared Responsibility Model for the Relational Database Service (RDS), which of the following is the customer responsible for?
A: Installing the underlying operating system
B: Network access, using security groups
C: Patching the underlying operating system
D: Setting up the database engine

Explanations:
A: Installing the underlying operating system. RDS is a managed database service, which means that AWS is responsible for all underlying infrastructure provisioning (including the operating system and database engine), patching and updates. [https://aws.amazon.com/rds/](https://aws.amazon.com/rds/)
**B: Network access, using security groups.**As a managed database service, AWS will handle the underlying infrastructure for the Relational Database Service. However, it is the responsibility of the customer to secure network access to the database instance using security groups. [https://aws.amazon.com/rds/](https://aws.amazon.com/rds/)
C: Patching the underlying operating system. RDS is a managed database service, which means that AWS is responsible for all underlying infrastructure provisioning (including the operating system and database engine), patching and updates. [https://aws.amazon.com/rds/](https://aws.amazon.com/rds/)
D: Setting up the database engine. RDS is a managed database service, which means that AWS is responsible for all underlying infrastructure provisioning (including the operating system and database engine), patching and updates. [https://aws.amazon.com/rds/](https://aws.amazon.com/rds/)

**QUESTION 43**
You’re making a reservation for an on-demand EC2 instance. What information will you need to specify?
A: Term and instance type
B: The price you’re willing to pay
C: The IAM role to use at launch time
D: The budget amount for the instance

Explanations:
**A: Term and instance type – CORRECT.**Reserved instances allow you to reserve capacity for a term of 1-3 years. When making a reservation for an instance, you need to specify the term, instance type (e.g., t3.micro), platform (e.g., Linux, Windows, etc.) and payment options. [https://aws.amazon.com/ec2/pricing/reserved-instances/buyer/](https://aws.amazon.com/ec2/pricing/reserved-instances/buyer/)
B: The price you’re willing to pay. This “bid” price is something you would specify for a Spot instance, not for reserved instances. [https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html)
C: The IAM role to use at launch time. You do not need to specify the role to be used at launch time for a reserved instance. This is something you can specify for an on-demand instance.
D: The budget amount for the instance. When purchasing a reserved instance, you can specify the payment option of: any, partial upfront or all upfront. If you wanted to set up a budget for the instances, you would use AWS Budgets. [https://aws.amazon.com/ec2/pricing/reserved-instances/buyer/](https://aws.amazon.com/ec2/pricing/reserved-instances/buyer/)

**QUESTION 44**
Which AWS service allows customers to create their own private network within AWS?
A: CloudFront
B: Direct Connect
C: Route 53
D: Virtual Private Cloud (VPC)

Explanations:
A: CloudFront. CloudFront is AWS’s content delivery network (CDN), and its primary goal is to speed up delivery of content to end users by caching, especially media files like videos and images.****[https://aws.amazon.com/cloudfront/](https://aws.amazon.com/cloudfront/)
B: Direct Connect. Direct Connect****offers a dedicated physical connection from an on-premises data center to AWS. It does not go over the public internet. [https://aws.amazon.com/directconnect/](https://aws.amazon.com/directconnect/)
C: Route 53. Route 53 is AWS’s managed DNS service. It can be used to purchase/register domain names, as well as handle DNS routing (such as routing IP address 12.34.56.78 to mywebsite.com). [https://aws.amazon.com/route53/](https://aws.amazon.com/route53/)
**D: Virtual Private Cloud (VPC) – CORRECT.**A virtual private cloud (VPC) is a private network within AWS, used to isolate a customer’s resources. [https://aws.amazon.com/vpc/](https://aws.amazon.com/vpc/)

**QUESTION 45**
You need to manage multiple AWS VPCs, as well as on-premises networks. Which service allows you to do this?
A: AWS Transit Gateway
B: Storage Gateway
C: Internet Gateway
D: Route 53

Explanations:
**A: AWS Transit Gateway – CORRECT.**AWS Transit Gateway helps you build applications that span multiple AWS VPCs and on-premises networks from a single place. [https://aws.amazon.com/transit-gateway](https://aws.amazon.com/transit-gateway)
B: Storage Gateway. Storage Gateway allows you to store on-premises resources in the cloud, such as for backup purposes. [https://aws.amazon.com/storagegateway](https://aws.amazon.com/storagegateway/)
C: Internet Gateway. An internet gateway is what allows resources in a public subnet to access the internet. This is done by creating a route (defined in a route table) from the public subnet to the internet gateway.
D: Route 53. Route 53 is AWS’s managed DNS service. It can be used to purchase/register domain names, as well as handle DNS routing (such as routing IP address 12.34.56.78 to mywebsite.com). [https://aws.amazon.com/route53/](https://aws.amazon.com/route53/)

**QUESTION 46**
Which AWS service can help protect against a distributed denial of service (DDOS) attack?
A: AWS CloudHSM
B: AWS Detective
C: Amazon Artifact
D: AWS Shield

Explanations:
A: AWS CloudHSM. CloudHSM is used to generate encryption keys, which are used to encrypt (scramble) your data. These are used by services such as Elastic Block Store, S3 and Lambda to encrypt data.
B: AWS Detective. Amazon Detective organizes information from other sources, including GuardDuty, and provides visualizations, context and detailed findings to help you identify the root cause of a security incident. [https://aws.amazon.com/detective/](https://aws.amazon.com/detective/)
C: Amazon Artifact. AWS Artifact is a free, self-service portal used to access reports and agreements related to AWS’s compliance and security. [https://aws.amazon.com/artifact/](https://aws.amazon.com/artifact/)
**D: AWS Shield – CORRECT.**AWS Shield is a service used to protect against Distributed Denial of Service (DDoS) attacks. [https://aws.amazon.com/shield/](https://aws.amazon.com/shield/)

**QUESTION 47**
Your development team needs 24x7 access to AWS Cloud Support Engineers. Which AWS support plan meets this requirement at the lowest cost?
A: Enterprise
B: Business
C: Basic
D: Developer

Explanations:
A: Enterprise. The Business and Enterprise plans provide 24x7 access to Cloud Support Engineers, but the Business plan would be the less expensive option. [https://aws.amazon.com/premiumsupport/plans](https://aws.amazon.com/premiumsupport/plans)
**B: Business – CORRECT.**The Business and Enterprise plans provide 24x7 access to Cloud Support Engineers, but the Business plan would be the less expensive option. [https://aws.amazon.com/premiumsupport/plans](https://aws.amazon.com/premiumsupport/plans)
C: Basic. The Basic plan does not offer 24x7 access to Cloud Support Engineers. [https://aws.amazon.com/premiumsupport/plans](https://aws.amazon.com/premiumsupport/plans)
D: Developer. The Developer plan does not offer 24x7 access to Cloud Support Engineers. [https://aws.amazon.com/premiumsupport/plans](https://aws.amazon.com/premiumsupport/plans)

**QUESTION 48**
You need to control traffic in and out of an individual EC2 instance. How can you accomplish this?
A: Network Access Control List (ACL)
B: Direct Connect
C: IAM Policies
D: Security Group

Explanations:
A: Network Access Control List (ACL). A network ACL is a firewall that controls traffic in and out of a subnet. [https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html)
B: Direct Connect. Direct Connect****offers a dedicated physical connection from an on-premises data center to AWS. [https://aws.amazon.com/directconnect/](https://aws.amazon.com/directconnect/)
C: IAM Policies. IAM policies define permissions that can be attached to users, user groups and roles. These do not apply directly to EC2 instances (though a policy can be attached to a role, which can then be assigned to an EC2 instance).
**D: Security Group – CORRECT.**A security group is a firewall that controls traffic in and out of an EC2 instance. [https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_SecurityGroups.html)

**QUESTION 49**
Which of the following checks are NOT supported by Trusted Advisor?
A: Loose coupling
B: Cost optimization
C: Performance
D: Security

Explanations:
**A: Loose coupling – CORRECT.**Trusted Advisor inspects your environment and makes recommendations across five categories based on best practices: cost optimization, performance, security, fault tolerance, service limits/quotas. It does NOT make recommendations on architecture best practices such as loose coupling of components. [https://aws.amazon.com/premiumsupport/technology/trusted-advisor/](https://aws.amazon.com/premiumsupport/technology/trusted-advisor/)
B: Cost optimization. Trusted Advisor inspects your environment and makes recommendations across five categories based on best practices: cost optimization, performance, security, fault tolerance, service limits/quotas. [https://aws.amazon.com/premiumsupport/technology/trusted-advisor/](https://aws.amazon.com/premiumsupport/technology/trusted-advisor/)
C: Performance. Trusted Advisor inspects your environment and makes recommendations across five categories based on best practices: cost optimization, performance, security, fault tolerance, service limits/quotas. [https://aws.amazon.com/premiumsupport/technology/trusted-advisor/](https://aws.amazon.com/premiumsupport/technology/trusted-advisor/)
D: Security. Trusted Advisor inspects your environment and makes recommendations across five categories based on best practices: cost optimization, performance, security, fault tolerance, service limits/quotas. [https://aws.amazon.com/premiumsupport/technology/trusted-advisor/](https://aws.amazon.com/premiumsupport/technology/trusted-advisor/)

**QUESTION 50**
A social media company is moving their workloads from on-premises to AWS. They need a graph database to support their applications. What AWS service should they use?
A: Relational Database Service (RDS)
B: DynamoDB
C: ElastiCache
D: Neptune

Explanations:
A: Relational Database Service (RDS). The Relational Database Service (RDS) is for relational databases, not graph databases as mentioned in the question. Neptune is a fully-managed graph database available from AWS. Social networking apps are a common use case for this type of database. [https://aws.amazon.com/neptune/](https://aws.amazon.com/neptune/)
B: DynamoDB. DynamoDB is a non-relational or NoSQL database, where data is stored in key-value pairs. Neptune is a fully-managed graph database available from AWS. Social networking apps are a common use case for this type of database. [https://aws.amazon.com/neptune/](https://aws.amazon.com/neptune/)
C: ElastiCache. ElastiCache is an in-memory database offered by AWS, used for caching and session management. Neptune is a fully-managed graph database available from AWS. Social networking apps are a common use case for this type of database. [https://aws.amazon.com/neptune/](https://aws.amazon.com/neptune/)
**D: Neptune – CORRECT.**Neptune is a fully-managed graph database available from AWS. Social networking apps are a common use case for this type of database. [https://aws.amazon.com/neptune/](https://aws.amazon.com/neptune/)

**QUESTION 51**
Which of the following should you report to the AWS abuse team?
A: An IAM user is not able to log into their account
B: Denial of Service (DOS) attacks
C: An EC2 instance unexpectedly goes offline
D: A developer shares their access key ID with a team member

Explanations:
A: An IAM user is not able to log into their account. According to the AWS Shared Responsibility Model, it is the customer’s responsibility to set up and manage IAM users. Issues around this should not be reported to AWS as abuse.
**B: Denial of Service (DOS) attacks.**AWS offers services to protect against Denial of Service attacks, such as AWS Shield. However, if you suspect a DOS attack is happening, this is something you should report to AWS. [https://aws.amazon.com/premiumsupport/knowledge-center/report-aws-abuse/](https://aws.amazon.com/premiumsupport/knowledge-center/report-aws-abuse/)
C: An EC2 instance unexpectedly goes offline. According to the AWS Shared Responsibility Model for EC2, it is the customer’s responsibility to monitor the health of instances and respond accordingly (such as having an auto-scaling group provision a new one). This should not be reported to AWS as abuse.
D: A developer shares their access key ID with a team member. According to the AWS Shared Responsibility Model, it is the customer’s responsibility to set up and manage IAM users, which would also include their access keys. Issues around this should not be reported to AWS as abuse.

**QUESTION 52**
A large company needs to migrate massive amounts of data from an on-premises data center to AWS. Given the amount of data, it is impractical to do the transfer over the public internet. What is an alternative way to transfer this data securely?
A: Site-to-Site VPN
B: Snowball
C: CloudFront
D: Edge Locations

Explanations:
A: Site-to-Site VPN. Site-to-Site VPN is used to connect an on-premises location to AWS. This connection goes over the public internet so would not be the correct answer for this scenario. [https://docs.aws.amazon.com/vpn/latest/s2svpn/VPC_VPN.html](https://docs.aws.amazon.com/vpn/latest/s2svpn/VPC_VPN.html)
**B: Snowball – CORRECT.**The Snow family of products are physical devices that can be used to transfer large amounts of data securely from on-premises to AWS. Depending on the amount of data, a Snowcone or Snowmobile may be more appropriate, but given that Snowball is the only “Snow” answer provided, this would be the most appropriate answer. [https://aws.amazon.com/snow](https://aws.amazon.com/snow)
C: CloudFront. CloudFront is AWS’s content delivery network (CDN), and its primary goal is to speed up delivery of content to end users, especially media files like videos and images.****[https://aws.amazon.com/cloudfront/](https://aws.amazon.com/cloudfront/)
D: Edge Locations. Edge Locations are used with CloudFront in order to get content (especially videos and images) to users faster. This answer is also somewhat of a distractor, as the Snow family of products can be used for “edge computing.” Examples of edge computing would be working on a ship or plane or a remote location without reliable connectivity. But this is different than an “Edge Location” used by CloudFront.

**QUESTION 53**
You’re interested in purchasing third-party software that can run on AWS. Where can you go to browse available software?
A: AWS Support Center
B: AWS Marketplace
C: Elastic Container Registry
D: Amazon Machine Image library

Explanations:
A: AWS Support Center. It is not possible to purchase third-party software through the AWS Support Center.
**B: AWS Marketplace – CORRECT.**The AWS Marketplace provides a channel for independent software vendors and consulting partners to sell AWS solutions to AWS customers. [https://aws.amazon.com/marketplace](https://aws.amazon.com/marketplace)
C: Elastic Container Registry. The Elastic Container Registry is a repository for Docker container images. These are used by the Elastic Container Service and Elastic Kubernetes Service to build containers, which are then used to run applications. [https://aws.amazon.com/ecr/](https://aws.amazon.com/ecr/)
D: Amazon Machine Image library. The Amazon Machine Image (AMI) library is a repository for Amazon Machine Images, such as those used to create a Linux or Windows EC2 instance. While it is possible for third parties to build their own AMIs, they would be distributed/purchased through the AWS Marketplace. [https://aws.amazon.com/marketplace](https://aws.amazon.com/marketplace)

**QUESTION 54**
Your applications need to be physically isolated from other AWS customers due to strict requirements from financial services regulators. Which EC2 purchasing option should you use?
A: Reserved Instances
B: On-Demand Instances
C: Dedicated Hosts
D: Spot Instances

Explanations:
A: Reserved Instances. Reserved instances can provide savings of up to 70%. This solution makes sense for long-running workloads, such as databases, and can be reserved for 1-3 years. However, this option does not offer the physical isolation referred to in the question. [https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html)
B: On-Demand Instances. With On-Demand Instances, you pay by the second for the instances you launch. However, this option does not offer the physical isolation referred to in the question. [https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html)
**C: Dedicated Hosts – CORRECT.**A Dedicated Host is an entire physical server that is used for only your resources. This meets the requirements given in the question. [https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html)
D: Spot Instances. With a Spot Instance, you can bid (specify the price you want to pay) on unused EC2 capacity. The primary reason for using Spot is to save money. However, this option does not offer the physical isolation referred to in the question [https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html)

**QUESTION 55**
Which AWS support plan includes a dedicated Concierge support team for billing and account questions?
A: Business
B: Enterprise
C: Basic
D: Developer

Explanations:
A: Business. The Business plan does not offer a dedicated Concierge support team. This is only offered by the Enterprise plan. [https://aws.amazon.com/premiumsupport/plans](https://aws.amazon.com/premiumsupport/plans)
**B: Enterprise – CORRECT.**The Enterprise support plan comes with a dedicated Concierge support team to answer questions related to billing and questions. None of the other support plans offer this benefit. [https://aws.amazon.com/premiumsupport/plans](https://aws.amazon.com/premiumsupport/plans)
C: Basic. The Basic plan does not offer a dedicated Concierge support team. This is only offered by the Enterprise plan. [https://aws.amazon.com/premiumsupport/plans](https://aws.amazon.com/premiumsupport/plans)
D: Developer. The Developer plan does not offer a dedicated Concierge support team. This is only offered by the Enterprise plan. [https://aws.amazon.com/premiumsupport/plans](https://aws.amazon.com/premiumsupport/plans)

**QUESTION 56**
Which AWS service can be used to store files that will be accessed by Lambda functions, multiple EC2 instances and on-premises servers?
A: Elastic Block Store (EBS)
B: S3 Glacier Deep Archive
C: Elastic File System (EFS)
D: DynamoDB

Explanations:
A: Elastic Block Store (EBS). Elastic Block Store (EBS) volumes can be thought of as hard drives for a single EC2 instance. While they can store files, they cannot be attached to (or accessed by) more than one instance so would not meet the requirements of this question. [https://aws.amazon.com/ebs/](https://aws.amazon.com/ebs/)
B: S3 Glacier Deep Archive. S3 Glacier Deep Archive should be used to store data that rarely needs to be accessed. The default retrieval time is 12 hours. This is a solution for archiving, not for active file storage/access. [https://aws.amazon.com/s3/storage-classes/glacier/](https://aws.amazon.com/s3/storage-classes/glacier/)
**C: Elastic File System (EFS) – CORRECT.**Elastic File System (EFS) is a file system that can be accessed by multiple services at a time, including on-premises servers. [https://aws.amazon.com/efs/](https://aws.amazon.com/efs/)
D: DynamoDB. DynamoDB stores data in key-value pairs in database tables. This is not the solution for storing/sharing files across multiple services. [https://aws.amazon.com/dynamodb](https://aws.amazon.com/dynamodb)

**QUESTION 57**
Under the AWS Shared Responsibility Model, which of the following is a responsibility of AWS?
A: Ensuring code is written using secure coding patterns
B: Securing the physical AWS infrastructure globally
C: Enabling multi-factor authentication for IAM users
D: Ensuring the security of customer data

Explanations:
A: Ensuring code is written using secure coding patterns. According to the AWS Shared Responsibility Model, AWS is responsible for security OF the cloud (meaning data centers, physical hardware, etc.) and the customer is responsible for security IN the cloud. This would include things like application code.
**B: Securing the physical AWS infrastructure globally.**According to the AWS Shared Responsibility Model, AWS is responsible for security OF the cloud. This would include things like data centers and physical hardware.
C: Enabling multi-factor authentication for IAM users. According to the AWS Shared Responsibility Model, AWS is responsible for security OF the cloud (meaning data centers, physical hardware, etc.) and the customer is responsible for security IN the cloud. This would include setting up and managing IAM users, and enabling multi-factor authentication for them.
D: Ensuring the security of customer data. According to the AWS Shared Responsibility Model, AWS is responsible for security OF the cloud (meaning data centers, physical hardware, etc.) and the customer is responsible for security IN the cloud. This would include things like application and customer data.

**QUESTION 58**
You need to ensure your application can survive a catastrophic environmental disaster such as an earthquake or flood. What should you do?
A: Deploy your application to multiple regions
B: Use an auto-scaling group to automatically create new EC2 instances
C: Use Edge Locations
D: Deploy your application to multiple availability zones

Explanations:
**A: Deploy your application to multiple regions – CORRECT.**High availability is the ability of a system to continue functioning, even if some components fail. In the case of an environmental disaster (such as a flood, earthquake, fire, etc.), the best way to ensure your application can continue functioning is to have it deployed to a second geographic region (i.e., in a different part of the world). Upon failure of the first region, the application can fail over to the second region and continue operating.
B: Use an auto-scaling group to automatically create new EC2 instances. An auto-scaling group can automatically replace failed instances with new ones. However, this alone will not ensure the application continues to function. The application would need to be in multiple regions to withstand a large environmental disaster.
C: Use Edge Locations. Edge Locations are used with CloudFront in order to get content (especially videos and images) to users faster. If the application in question were using CloudFront, cached copies of the content could be served to users for a short while, but being in multiple regions is ultimately the best way to ensure high availability in an environmental disaster.
D: Deploy your application to multiple availability zones. Deploying to multiple availability zones is a best practice, and generally a good way to ensure high availability. However, availability zones are data centers in the same geographical region, perhaps only miles apart from each other (though on separate power, water, etc.). In the event of a large-scale environmental disaster, multiple availability zones could be taken offline at the same time. Therefore, the best way to ensure continued operation is to also have your application deployed in a second region (a separate part of the world).

**QUESTION 59**
Your team needs to stand up hundreds of infrastructure resources across multiple regions, ensuring that they are created and configured the same way every time. What is the best way to accomplish this?
A: CodeDeploy
B: Document the configuration for the resources and have all team members use the same steps
C: CloudTrail
D: CloudFormation

Explanations:
A: CodeDeploy. CodeDeploy is used to deploy code to EC2 instances or on-premises servers. It is not used to deploy “infrastructure as code.” [https://aws.amazon.com/codedeploy/](https://aws.amazon.com/codedeploy/)
B: Document the configuration for the resources and have all team members use the same steps. While this approach could work, it would not be the most efficient, and it would leave room for human error/deviations.
C: CloudTrail. CloudTrail****Captures user activity and API calls on an AWS account. It is not used to deploy infrastructure. [https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)
**D: CloudFormation - CORRECT.**CloudFormation is AWS’s “infrastructure as code” solution. In a JSON/YAML template, we define the resources we want to build, and then CloudFormation builds them. Because the resources are defined in code, this means the same infrastructure will be set up the same way every time. [https://aws.amazon.com/cloudformation](https://aws.amazon.com/cloudformation/)

**QUESTION 60**
A systems administrator recently left the company, and you suspect they are continuing to log in and use AWS resources. Which service would record these sign-in events?
A: CloudTrail
B: CloudWatch
C: VPC Flow Logs
D: IAM Credential Report

Explanations:
**A: CloudTrail – CORRECT.**CloudTrail****captures user activity and API calls on an AWS account, which would include events such as sign-ins. [https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)
B: CloudWatch. CloudWatch is used for performance monitoring of applications and resources, such as CPU, memory, disk and GPU utilization and so on. While CloudWatch can integrate with CloudTrail (which logs the sign-in events mentioned in the question), CloudTrail is the service that would capture the events. [https://aws.amazon.com/cloudwatch/](https://aws.amazon.com/cloudwatch/)
C: VPC Flow Logs. VPC Flow Logs capture the activity going to and from network interfaces in a VPC. [https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html)
D: IAM Credential Report. The IAM Credential Report shows things such as status of credentials, access keys and MFA devices. This report could tell you when the root account last logged in, but it would not log every sign-in event that the question is asking for. [https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_getting-report.html](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_getting-report.html)

**QUESTION 61**
An application accesses a database that requires a user name and password. What is a secure way to store and use this information?
A: AWS Certificate Manager
B: AWS Trusted Advisor
C: AWS Secrets Manager
D: AWS Key Management System (KMS)

Explanations:
A: AWS Certificate Manager. AWS Certificate Manager is used to provision, manage and deploy SSL/TLS certificates. [https://aws.amazon.com/certificate-manager/](https://aws.amazon.com/certificate-manager/)
B: AWS Trusted Advisor. AWS Trusted Advisor provides recommendations to help you follow best practices. AWS Artifact is the service you need for reports and agreements related to AWS’s compliance and security. [https://aws.amazon.com/premiumsupport/technology/trusted-advisor/](https://aws.amazon.com/premiumsupport/technology/trusted-advisor/)
**C: AWS Secrets Manager – CORRECT.**AWS Secrets Manager is used to securely store and rotate secrets, such as a database name/password. [https://aws.amazon.com/secrets-manager/](https://aws.amazon.com/secrets-manager/)
D: AWS Key Management System (KMS). KMS is used to generate encryption keys, which are used to encrypt (scramble) your data. These are used by services such as Elastic Block Store, S3 and Lambda to encrypt data. [https://aws.amazon.com/kms/](https://aws.amazon.com/kms/)

**QUESTION 62**
During a security incident, your team needs to identify the root cause. What AWS service can help you accomplish this goal?
A: AWS CloudTrail
B: AWS Shield
C: Amazon Inspector
D: Amazon Detective

Explanations:
A: AWS CloudTrail. CloudTrail****Captures user activity and API calls on an AWS account, such as user sign-ins. [https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)
B: AWS Shield. AWS Shield is a service used to protect against Distributed Denial of Service (DDoS) attacks. [https://aws.amazon.com/shield/](https://aws.amazon.com/shield/)
C: Amazon Inspector. Amazon Inspector monitors EC2 instances and ECR repositories for software vulnerabilities and network exposure. [https://aws.amazon.com/inspector/](https://aws.amazon.com/inspector/)
**D: Amazon Detective – CORRECT.**Amazon Detective organizes information from other sources, including GuardDuty, and provides visualizations, context and detailed findings to help you identify the root cause of a security incident. [https://aws.amazon.com/detective/](https://aws.amazon.com/detective/)

**QUESTION 63**
As a side project, you want to build a simple WordPress site to blog about your travels. You don’t have any coding experience. The solution should be easy to set up, with predictable pricing. Which service should you use?
A: S3
B: Lightsail
C: Lambda
D: Elastic Beanstalk

Explanations:
A: S3. S3 provides inexpensive object storage on AWS. While it is true that you can host a static website using only S3, this wouldn’t include WordPress. And you would also be required to write code, so this answer would not be appropriate for the scenario described in the question.
**B: Lightsail – CORRECT.**Lightsail can be thought of as “AWS lite,” used to create simple websites, including WordPress sites. The pricing is predictable and easy to understand. This would be the easiest way to accomplish what the question is asking for. [https://aws.amazon.com/lightsail/](https://aws.amazon.com/lightsail/)
C: Lambda. A Lambda function is a piece of code that runs in response to some event. This would not be an appropriate solution for someone who doesn’t have any coding experience. Also, pricing would vary, as you are charged when the code runs. [https://aws.amazon.com/lambda](https://aws.amazon.com/lambda)
D: Elastic Beanstalk. Elastic Beanstalk is a “platform as a service.” That means you’re only responsible for the code and not the infrastructure. While this is an easy way to get started, it would not be appropriate for someone with no coding experience. [https://aws.amazon.com/elasticbeanstalk](https://aws.amazon.com/elasticbeanstalk/)

**QUESTION 64**
An application needs to support heavy traffic on a political election day, and then return to normal traffic load the day after. This is an example of which cloud concept?
A: Total cost of ownership
B: Reliability
C: Well-Architected Framework
D: Elasticity

Explanations:
A: Total cost of ownership. Total cost of ownership (TCO) includes capital (up-front) expenses plus operating (ongoing) expenses.
B: Reliability. Reliability is the ability of a workload to perform its intended function correctly and consistently when it’s expected to.
C: Well-Architected Framework.  The Well-Architected Framework is a framework for designing and building your architecture in AWS, taking into best practices and the pros and cons of different options. [https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
**D: Elasticity - CORRECT.**Elasticity is the ability to adapt to workload changes (both up and down), usually in a dynamic, short-term way.

**QUESTION 65**
To ensure high availability of your application, you need to store your data in two separate regions. Which AWS service allows you to automate copying of data across regions?
A: Neptune
B: Lambda
C: Elastic Block Store (EBS)
D: S3

Explanations:
A: Neptune. Neptune does not support cross-region replication.
B: Lambda. Lambda does not support cross-region replication.
C: Elastic Block Store (EBS). EBS does not support cross-region replication.
**D: S3 – CORRECT.**S3 supports****cross-region replication, which will automatically make a copy of an S3 object and place it in another region. [https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication.html](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication.html)

**QUESTION 66**
At your company, you have separate accounts for development, test and production. Which service allows you to access all of these accounts with a single login?
A: IAM
B: AWS Single Sign-On
C: AWS Security Hub
**D: IAM Identity Center**

Explanations:
A: IAM. Identity and Access Management (IAM) is the service used to set up and manage users, user groups, roles and permissions for a _single_ account. [https://aws.amazon.com/iam/](https://aws.amazon.com/iam/)
B: AWS Single Sign-On. AWS Single Sign-On has been updated and renamed to IAM Identity Center. [https://aws.amazon.com/iam/identity-center/](https://aws.amazon.com/iam/identity-center/)
C: AWS Security Hub. AWS Security Hub provides a consolidated view of security findings in your account (checked against best practices). [https://aws.amazon.com/security-hub/](https://aws.amazon.com/security-hub/)
**D: IAM Identity Center – CORRECT.**IAM Identity Center (formerly AWS Single Sign-On) allows you to access multiple accounts and applications using a single login. Identity Center does require you to use AWS Organizations. [https://aws.amazon.com/iam/identity-center/](https://aws.amazon.com/iam/identity-center/)

**QUESTION 67**
An online book publisher wants to take advantage of AWS machine learning services to produce audiobooks from PDF versions of their books. Which services should they use?
**A: Textract to import the text from the PDFs and then Polly to output the text to audio**
B: Comprehend to import the text from the PDFs and then Transcribe to output the text to audio
C: Rekognition Image to import the text from PDFs and then Polly to output the text to audio
D: Textract to import the text from the PDFs and then Transcribe to output the text to audio

Explanations:
**A:** **Textract to import the text from the PDFs and then Polly to output the text to audio** - **CORRECT**. Textract extracts text from documents (the PDFs), and can then pass the text to another service for processing. In this case, Polly would be the correct service to pass to, as it is used for text-to-speech. [https://aws.amazon.com/textract/](https://aws.amazon.com/textract/) and [https://aws.amazon.com/polly/](https://aws.amazon.com/polly/)
B: Comprehend to import the text from the PDFs and then Transcribe to output the text to audio. While Comprehend is used for natural language processing of text, its intended use is for unstructured data, such as social media posts, reviews, emails, etc. In the case of structured data like the PDF books, the appropriate service would be Textract to extract the text. Also, Transcribe is not the correct service in this scenario, as it does speech-to-text. Instead, you would use Polly, which is text-to-speech. [https://aws.amazon.com/comprehend/](https://aws.amazon.com/comprehend/) and [https://aws.amazon.com/transcribe/](https://aws.amazon.com/transcribe/)
C: Rekognition Image to import the text from PDFs and then Polly to output the text to audio. The Rekognition Image service is used for things like facial recognition and image search; it does not extract text from documents. However, for the text-to-speech part of the scenario, Polly would be the appropriate service. [https://aws.amazon.com/rekognition/](https://aws.amazon.com/rekognition/) and [https://aws.amazon.com/polly/](https://aws.amazon.com/polly/)
D: Textract to import the text from the PDFs and then Transcribe to output the text to audio**.**Textract extracts text from documents (the PDFs), and can then pass the text to another service for processing, so it would be the appropriate service for the first part of the scenario. However, Transcribe is not the correct service for the second part of the scenario, as it does speech-to-text. Instead, you would use Polly, which is text-to-speech. [https://aws.amazon.com/textract/](https://aws.amazon.com/textract/) and [https://aws.amazon.com/transcribe/](https://aws.amazon.com/transcribe/)

**QUESTION 68**
Your company is preparing to move to AWS. Your team has been put in charge of training developers and operations staff to support this move. Which pillar of the Cloud Adoption Framework (CAF) would this work fall into?
**A: People**
B: Governance
C: Operations
D: Security

Explanations:
**A: People - CORRECT**. The People pillar of the Cloud Adoption Framework focus on culture, organizational structure, leadership, and workforce. Specifically, “workforce transformation” involves training and skill-building. [https://docs.aws.amazon.com/whitepapers/latest/overview-aws-cloud-adoption-framework/people-perspective.html](https://docs.aws.amazon.com/whitepapers/latest/overview-aws-cloud-adoption-framework/people-perspective.html)
B: Governance. The Governance pillar of the Cloud Adoption Framework focuses on orchestrating cloud initiatives, maximizing benefits and minimizing risks. [https://docs.aws.amazon.com/whitepapers/latest/overview-aws-cloud-adoption-framework/governance-perspective.html](https://docs.aws.amazon.com/whitepapers/latest/overview-aws-cloud-adoption-framework/governance-perspective.html)
C: Operations. The Operations pillar of the Cloud Adoption Framework focuses on automation and optimizing operations that allow you to effectively scale while improving reliability of workloads. [https://docs.aws.amazon.com/whitepapers/latest/overview-aws-cloud-adoption-framework/operations-perspective.html](https://docs.aws.amazon.com/whitepapers/latest/overview-aws-cloud-adoption-framework/operations-perspective.html)
D: Security. The Security pillar of the Cloud Adoption Framework helps you achieve confidentiality, integrity, and availability of your data and cloud workloads. [https://docs.aws.amazon.com/whitepapers/latest/overview-aws-cloud-adoption-framework/security-perspective.html](https://docs.aws.amazon.com/whitepapers/latest/overview-aws-cloud-adoption-framework/security-perspective.html)
