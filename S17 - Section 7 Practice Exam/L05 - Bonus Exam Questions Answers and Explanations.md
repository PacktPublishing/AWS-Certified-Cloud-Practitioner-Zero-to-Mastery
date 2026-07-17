**QUESTION 1**
Your company wants to add a generative-AI powered chatbot to your customer service website. They want to avoid managing machine learning infrastructure and prefer a simple API they can call from their application. Which AWS service should they use?
A: Amazon SageMaker
B: Amazon Polly
C: Amazon Bedrock
D: Amazon Lex

Explanation

A: Amazon SageMaker. SageMaker is used to build/train custom ML models, not needed here.
B: Amazon Polly. Polly converts text to speech.
**C: Amazon Bedrock - CORRECT.** Amazon Bedrock is a fully managed service that provides access to foundation models (FMs) from providers like Anthropic, Meta, and Amazon Titan without requiring ML infrastructure management. This is the right choice for building generative-AI applications.
D: Amazon Lex. Lex builds rule-based conversational chatbots, but not generative AI.

**QUESTION 2**
Your team wants to automatically flag inappropriate or unsafe images that users upload to your platform. What service should you use?
A: Amazon Comprehend
B: Amazon Rekognition
C: Amazon Lookout for Vision
D: Amazon Textract

Expanation
A: Amazon Comprehend. Comprehend analyzes text.
**B: Amazon Rekognition – CORRECT.** Rekognition analyzes images and videos, including unsafe or explicit content detection.
C: Amazon Lookout for Vision. Lookout for Vision detects industrial defects.
D: Amazon Textract. Textract extracts text from documents, such as paragraphs from a PDF document.

**QUESTION 3**
A startup wants to build, train, and deploy a custom machine learning model. They want managed notebooks, built-in algorithms, and automated model tuning. Which AWS service should they use?
A: Amazon Kendra
B: Amazon SageMaker
C: Amazon Bedrock
D: AWS Glue

Explanation:
A: Amazon Kendra. Kendra is fpr enterprise search.
**B: Amazon SageMaker – CORRECT.**SageMaker is AWS’s end-to-end machine learning platform used for building, training, and deploying custom ML models.
C: Amazon Bedrock. Bedrock is for consuming pre-trained foundation models, such as Titan, Claude, etc.
D: AWS Glue. Glue is for Extract, Transform, Load (ETL) and cleaning data so that it can be used by analytics tools. It’s unrelated to ML training.

**QUESTION 4**
Your organization uses AWS Organizations and wants to ensure all existing and future accounts automatically have a consistent set of AWS WAF rules applied. You want a central place to define and enforce these policies across accounts. Which service should you use?
A: AWS Shield
B: AWS Web Application Firewall (WAF)
C: AWS Firewall Manager
D: AWS Config

Exaplanation:
A: AWS Shield. Shield provides DDoS protection.
B: AWS Web Application Firewall (WAF). WAF applies rules to individual resources, not org-wide.
**C: AWS Firewall Manager – CORRECT.** Firewall Manager centrally manages and enforces security policies (WAF, Shield Advanced, security groups, Network Firewall) across multiple accounts in AWS Organizations. It can automatically apply policies to new accounts.
D: AWS Config. Config tracks resource configuration, not enforcement of firewall policies.

**QUESTION 5**
Your team wants an AI assistant that can answer questions about your AWS environment, summarize CloudWatch logs, and help troubleshoot issues directly from the console. Which AWS service should they use?
A: Amazon Q
B: Amazon Polly
C: Amazon Bedrock
D: AWS Glue

Explanation:
**A: Amazon Q – CORRECT.** Amazon Q is AWS’s generative AI assistant (or chatbot) for building, troubleshooting, and querying AWS environments.
B: Amazon Polly. Polly is used for text-to-speech.
C: Amazon Bedrock. Bedrock hosts foundation models but is not a console AI assistant.
D: AWS Glue. Glue is for Extract, Transform, Load (ETL) and cleaning data so that it can be used by analytics tools. It is not an AI assistant.
