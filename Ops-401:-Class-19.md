What are some of the IoCs that GuardDuty can detect?
Some IoCs that GuardDuty detect are reconnaissance activity, instance compromise, unauthorized access and credential misuse, and malicious IP addresses and domains. 

What are some of the data sources which GuardDuty can use?
GuardDuty uses AWS CloudTrail logs, Amazon VPC Flow Logs, DNS logs, AWS CloudWatch Events, and AWS CloudFormation. 

How does GuardDuty use access behavior to spot potential malicious activity?
Anomalous IAM user activity: It detects unusual patterns, such as a sudden increase in API calls, API calls from unusual geographic locations, or API calls with different patterns than the baseline.
Privilege escalation: GuardDuty can identify cases where an IAM user or role gains excessive permissions, indicating potential privilege escalation.
Account compromise: It analyzes login activity, failed authentication attempts, and user behavior to identify signs of account compromise, such as unauthorized access or brute force attacks.
Unusual instance behavior: GuardDuty monitors network traffic and system logs to identify instances that exhibit abnormal behavior, such as communicating with known malicious entities or engaging in suspicious activities.