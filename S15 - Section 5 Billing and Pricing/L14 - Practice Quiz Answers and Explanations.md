**QUESTION 1**
1.    A company’s Finance department wants to see a single bill for all AWS accounts used at the company. How can they accomplish this?
A: By setting up an AWS Budget for each account and then using the Billing Dashboard to view all costs
B: By using the Consolidated Billing feature of AWS Organizations
C: By using AWS Cost Explorer and grouping by Accounts
D: By setting up Organizational Units, each with its own AWS Budget

Explanations:
A: By setting up an AWS Budget for each account and then using the Billing Dashboard to view all costs. To get a single bill for all accounts, you’ll need to use AWS Organizations. This will enable you to use Consolidated Billing, which gives you one bill across all AWS accounts. AWS Budgets allow you to set a budget and monitor/alert when costs (or forecasted costs) meet a certain threshold. Although you can use AWS Budgets within an AWS Organization, it is the Consolidated Billing feature that gives you the single bill that the question is asking for. [https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/consolidated-billing.html](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/consolidated-billing.html)
**B: By using the Consolidated Billing feature of AWS Organizations – CORRECT.** By using AWS Organizations, you can take advantage of Consolidated Billing, which gives you a single bill across all AWS accounts. [https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/consolidated-billing.html](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/consolidated-billing.html)
C: By using AWS Cost Explorer and grouping by Accounts. To get a single bill for all accounts, you’ll need to use AWS Organizations. This will enable you to use Consolidated Billing, which gives you one bill across all AWS accounts. AWS Cost Explorer lets you drill into costs using various groups and filters. Although you can use Cost Explorer with an AWS Organizations, it is the Consolidated Billing feature that gives you the single bill that the question is asking for. [https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/consolidated-billing.html](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/consolidated-billing.html)
D: By setting up Organizational Units, each with its own AWS Budget. By using AWS Organizations, you can take advantage of Consolidated Billing, which gives you a single bill across all AWS accounts. It is true that Organizational Units are part of an AWS Organization, but this answer is a distractor. The reference to AWS Budgets is also a distractor, as this is a way to set budgets and monitor/alert on costs, not to view a consolidated bill. [https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/consolidated-billing.html](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/consolidated-billing.html)

**QUESTION 2**
2.    Your company is currently operating on-premises, but you’re evaluating the cost-effectiveness of moving some workloads to AWS. Which tool should you use to get an estimate of AWS costs?
A: AWS Cost Explorer
B: Cost and Usage Report
C: AWS Pricing Calculator
D: AWS Budgets

Explanations:
A: AWS Cost Explorer. AWS Cost Explorer can be used by existing customers to drill into their costs (actual and forecasted) using groupings and filtering. This service would not be available to non-AWS customers. [https://aws.amazon.com/aws-cost-management/aws-cost-explorer](https://aws.amazon.com/aws-cost-management/aws-cost-explorer/)
B: Cost and Usage Report. The Cost and Usage report allows you to publish reports to an S3 bucket. These reports can break down costs by hour, day or month, and include other information such as services and tags. This service would not be available to non-AWS customers. [https://docs.aws.amazon.com/cur/latest/userguide/what-is-cur.html](https://docs.aws.amazon.com/cur/latest/userguide/what-is-cur.html)
**C: AWS Pricing Calculator – CORRECT.**The AWS Pricing Calculator enables you to create estimates for AWS services. You can also select discounted pricing options, such as reserved instances and up-front payment terms to come up with more accurate estimates for your specific needs. This calculator is a public tool available to anyone (i.e., you can use it even if you aren’t an AWS customer). [https://calculator.aws](https://calculator.aws)
D: AWS Budgets. AWS Budgets allow you to set a budget and monitor/alert when costs (or forecasted costs) meet a certain threshold. This is a service that would be used by existing AWS customers only. [https://aws.amazon.com/aws-cost-management/aws-budgets/](https://aws.amazon.com/aws-cost-management/aws-budgets/)

**QUESTION 3**
3.    Your Finance department needs more granularity with respect to AWS billing. They want to be able to see a breakdown of costs based on who created resources. How can they accomplish this?
A: By setting up an AWS Organization with multiple accounts under it
B: By using Cost Explorer and filtering by IAM users
C: By creating an AWS Budget and creating an alert for each IAM user
D: By activating a cost allocation tag for createdBy and then using it in Cost Explorer

Explanations:
A: By setting up an AWS Organization with multiple accounts under it. An AWS Organization is a collection of accounts, and enables consolidated billing (a single bill for all accounts). While it’s possible to drill into costs for a single account, you first need to activate a cost allocation tag for createdBy. Once it is activated, you can use it with tools such as Cost Explorer. [https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html)
B: By using Cost Explorer and filtering by IAM users. Cost Explorer does allow you to drill into costs and group/filter by various criteria. However, there is no filter/group for IAM users. In addition, there may be other identities creating resources, such as the root user or roles. To achieve what the question is asking, you’d want to activate a tag for createdBy, and then use it in Cost Explorer. [https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html)
C: By creating an AWS Budget and creating an alert for each IAM user. AWS Budgets allow you to set a budget and monitor/alert when costs (or forecasted costs) meet a certain threshold. However, alerts don’t really make sense in the context of this question. To achieve what the question is asking, you’d want to activate a tag for createdBy, and then use it in Cost Explorer. [https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html)
**D: By activating a cost allocation tag for createdBy and then using it in Cost Explorer - CORRECT.**Cost allocation tags enable an additional layer of detail when looking at AWS costs. There are user-defined tags, as well as AWS managed tags, including one for createdBy. It’s free to use these tags. Once they are activated, they can be used with tools such as Cost Explorer to group and filter by that tag. [https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html)

**QUESTION 4**
4.    Two of your team members are building a simple app to test out AWS functionality. They estimate the app will be running continuously for three months. Which EC2 pricing plan makes the most sense for this use case?
A: On-demand
B: Spot instances
C: Reserved instances
D: Savings plan

Explanations:
**A: On-demand – CORRECT.**On-demand instances are good for testing things out, especially if they won’t be in use for a long time. This option doesn’t offer any kind of discount pricing, but is the best option given the scenario. [https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html)
B: Spot instances. With a Spot Instance, you can bid (specify the price you want to pay) on unused EC2 capacity. The primary reason for using Spot is to save money. However, instances can be shut down at any point, and the app referenced in the question will need to run continuously so this would not be the best option. [https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html)
C: Reserved instances. Reserved instances can provide savings of up to 70%. This solution makes sense for long-running workloads, such as databases, and can be reserved for 1-3 years. Because the app referenced in the question only needs to run for three months, reserved instances would not be the best option. [https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html)
D: Savings plan. Savings plans combine benefits of on-demand and reserved instances. You receive savings on the commitment of 1-3 years and then get on-demand pricing after that. However, because the app referenced in the question only needs to run for three months, a savings plan would not be the best option.
