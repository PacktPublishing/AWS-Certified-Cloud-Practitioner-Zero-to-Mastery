**QUESTION 1** 
1.    Under the AWS Shared Responsibility Model, which of the following is a responsibility of AWS?
A: Architecting an eCommerce application to handle failures
B: Securing the physical data center
C: Setting up IAM users for all developers on the team
D: Ensuring customer data is secure

Explanations:
A: Architecting an eCommerce application to handle failures. While AWS offers many services to help ensure applications can handle failovers (such as multiple regions around the world, load balancers, etc.), it is the customer’s (your) responsibility to architect your application to take advantage of these features. [https://aws.amazon.com/compliance/shared-responsibility-model](https://aws.amazon.com/compliance/shared-responsibility-model)
**B: Securing the physical data center – CORRECT.**Amazon is responsible for the physical security of their data centers. They accomplish this through physical barriers/fences around the buildings, by employing security guards, surveillance equipment and so on. [https://aws.amazon.com/compliance/shared-responsibility-model](https://aws.amazon.com/compliance/shared-responsibility-model)
C: Setting up IAM users for all developers on the team. It is the customer’s (your) responsibility to set up and maintain IAM users for your organization. [https://aws.amazon.com/compliance/shared-responsibility-model](https://aws.amazon.com/compliance/shared-responsibility-model)
D: Ensuring customer data is secure. Amazon offers services that can help protect customer’s data (such as Amazon Macie, which scans for personally identifiable information, or PII, or S3 buckets). But it is ultimately your responsibility to ensure that the data you collect about your customers is secure. [https://aws.amazon.com/compliance/shared-responsibility-model](https://aws.amazon.com/compliance/shared-responsibility-model)

**QUESTION 2**
2.    Which of the following is considered a security best practice when using Identity and Access Management (IAM)?
A: Hard-code credentials into your applications
B: Generate a secret key ID for every IAM user
C: Grant the least number of permissions required for a user to do their job
D: Enable single-factor authentication for the root account

Explanations:
A: Hard-code credentials inside your applications. Hard-coding credentials is never a good idea. If you need to grant a service (such as EC2) access to another service (such as S3), you can use a role. Or if you need to store a user name and password for a service (such as to a database), Secrets Manager is the best option.
B: Generate a secret key ID for every IAM user. Secret keys enable a user to programmatically access/issues commands to AWS, such as through the Command Line Interface (CLI) or Software Development Kit (SDK). You should only generate keys for users who need this ability (commonly administrators and software developers).
**C: Grant the least number of permissions required for a user to do their job – CORRECT.** The principle of least privilege says that users should only be granted the minimum permissions they need to accomplish a task. IAM allows you to be very granular with permissions. So rather than making everyone an administrator, for example, determine what exactly they need to do, and then only grant those permissions.
D: Enable single-factor authentication for the root account. This is a distractor. It is a best practice to enable MULTI-factor authentication (MFA) for the root account.

**QUESTION 3**
3.    You’re creating a web application that runs on an EC2 instance. The application needs to upload photos to an S3 bucket. What’s the best way to handle permissions in this scenario?
A: Create a role with permissions on the S3 bucket, and then assign the role to the EC2 instance
B: Create an IAM user for the application and store the credentials in the application’s code
C: Attach a policy to the EC2 instance that grants permissions to S3
D: Create a user group that includes the EC2 instance

Explanations:
**A: Create a role with permissions on the S3 bucket, and then assign the role to the EC2 instance. – CORRECT.**An IAM role allows****an AWS service to temporarily assume permissions that the role has, and is the recommended way to grant permissions between services.
B: Create an IAM user for the application and store the credentials in the application’s code. IAM users should generally only be created for humans that need to work with AWS. And storing credentials in application code is not a good idea. An IAM role is the preferred way to handle this scenario.
C: Attach a policy to the EC2 instance that grants permissions to S3. Policies DO grant permissions, but in this case, the policy should be attached to the role (which is then assumed by the EC2 instance) and not the EC2 instance.
D: Create a user group that includes the EC2 instance. This is a distractor. User groups are a collection of users, so this answer would not make sense in this context. An IAM role is the preferred way to handle this scenario.

**QUESTION 4**
4.    You’re part of the Information Security team at your company, and hackers have just breached your systems. Which AWS service can you use to help you identify the root cause of the incident?
A: Amazon Macie
B: Amazon Inspector
C: AWS Security Hub
D: Amazon Detective

Explanations:
A: Amazon Macie. Amazon Macie scans for, and analyzes, personally identifiable information, or PII, or S3 buckets. [https://aws.amazon.com/macie/](https://aws.amazon.com/macie/)
B: Amazon Inspector. Amazon Inspector monitors EC2 instances and ECR repositories for software vulnerabilities and network exposure. [https://aws.amazon.com/inspector/](https://aws.amazon.com/inspector/)
C: AWS Security Hub. Although AWS Security Hub can be used to view visualizations and findings of Amazon Detective, it is Detective that is primarily used to identify the root cause of the security incident. [https://aws.amazon.com/security-hub/](https://aws.amazon.com/security-hub/)
**D: Amazon Detective – CORRECT.** Amazon Detective organizes information from other sources, including GuardDuty, and provides visualizations, context and detailed findings to help you identify the root cause of a security incident. [https://aws.amazon.com/detective/](https://aws.amazon.com/detective/)

**QUESTION 5**
5.    Your boss has asked you to help with a Compliance audit. The auditors want to know that AWS is compliant with respect to the Payment Card Industry, or PCI. How should you go about accessing this information?
A: AWS Artifact
B: AWS Compliance
C: AWS Security Hub
D: AWS Trusted Advisor

Explanations:
**A: AWS Artifact – CORRECT.**AWS Artifact is a free, self-service portal used to access reports and agreements related to AWS’s compliance and security. [https://aws.amazon.com/artifact/](https://aws.amazon.com/artifact/)
B: AWS Compliance. This is a distractor. AWS Systems Manager DOES contain a feature called Compliance, but it is not related to Compliance reports or agreements that the question asks for.
C: AWS Security Hub. AWS Security Hub provides a consolidated view of security findings in your account (checked against best practices). AWS Artifact is the service you need for reports and agreements related to AWS’s compliance and security. [https://aws.amazon.com/security-hub/](https://aws.amazon.com/security-hub/)
D: AWS Trusted Advisor. [AWS Trusted Advisor](https://aws.amazon.com/premiumsupport/technology/trusted-advisor/) provides recommendations to help you follow best practices. AWS Artifact is the service you need for reports and agreements related to AWS’s compliance and security.

**QUESTION 6**
6.    Two people on your team need to programmatically access AWS from the CLI. You are using AWS Organizations and managing access with IAM Identity Center. How should they obtain the credentials they need?
A: Create a new IAM user and grant them access to the Console
**B: Have them authenticate through IAM Identity Center using “aws sso login” to obtain temporary CLI credentials**
C: Create a customer-managed key using the Key Management Service (KMS)
D: Submit a request to have AWS generate keys through CloudHSM

Explanations:
A: Create a new IAM user and grant them access to the Console. It is true that you will need to create IAM users for these folks. However, simply having an IAM user login will not allow them to programmatically access AWS. They will also need access keys, which can be generated through IAM.
**B: Have them authenticate through IAM Identity Center using “aws sso login” to obtain temporary CLI credentials – CORRECT.** IAM Identity Center doesn’t generate long-term IAM access keys. Instead, users authenticate through IAM Identity Center using the AWS CLI (aws sso login), which issues short-lived, automatically rotated credentials for programmatic access. This is the recommended modern approach for human users who need CLI access (not IAM users, and not long-term access keys).
C: Create a customer-managed key using the Key Management Service (KMS). This is a distractor. KMS is used to generate ENCRYPTION keys, which are used to encrypt (scramble) your data. These are used by services such as Elastic Block Store, S3 and Lambda to encrypt data. ACCESS keys are created by IAM, and allow users to programmatically access/issues commands to AWS, such as through the Command Line Interface (CLI) or Software Development Kit (SDK).
D: Submit a request to have AWS generate keys through CloudHSM. This is a distractor. CloudHSM is used to generate ENCRYPTION keys, which are used to encrypt (scramble) your data. These are used by services such as Elastic Block Store, S3 and Lambda to encrypt data. Further, CloudHSM keys are managed by the customer (not AWS), so submitting a request to AWS to generate the keys doesn’t make sense in this context. ACCESS keys are created by IAM, and allow users to programmatically access/issues commands to AWS, such as through the Command Line Interface (CLI) or Software Development Kit (SDK).

**QUESTION 7**
Your company uses AWS Organizations and has 20 AWS accounts. The security team needs to ensure that all accounts automatically apply the same AWS WAF rules to any new Application Load Balancer (ALB) that gets created. They also want a central place to manage and audit these protections.
Which AWS service should they use?
A: AWS Web Application Firewall (WAF)
**B: AWS Firewall Manager**
C: AWS Security Hub
D: Amazon GuardDuty

Explanations:
A: AWS Web Application Firewall (WAF). WAF protects individual applications (e.g., a specific ALB or API Gateway). It does not manage rules across multiple accounts or auto-apply them to new resources.
**B: AWS Firewall Manager – CORRECT.**AWS Firewall Manager lets you create and centrally manage organization-wide security policies. This includes applying WAF rules, Shield Advanced protections, Security Group policies, and VPC Network Firewall rules.
C: AWS Security Hub. Security Hub aggregates and analyzes findings but does not enforce or apply firewall policies.
D: Amazon GuardDuty. GuardDuty detects threats (like suspicious API calls or malware). It does not manage WAF rules or apply security policies to resources.
