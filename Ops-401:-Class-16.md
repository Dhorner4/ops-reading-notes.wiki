What were the three commands used for the attack?
Get credentials, List Buckets, and Download files. 

What misconfiguration of AWS components allowed the attacker to access sensitive data?
The attack occurred due to a misconfiguration error at the application layer of a firewall installed by Financial Institution, exacerbated by permissions set by Financial Institution that were likely broader than intended. 

What are two of the AWS Governance practices that could have prevented such attack?    
Review all access paths and permissions from human identities or non-human identities (e.g., ec2 machine) to data storages (e.g., S3 buckets). Use Cloud Infrastructure Entitlement Management (CIEM) solutions to automate the detection of over-privileged identities and over-exposed data.
Scope the permissions of each role to enable access only to the AWS resources required. The "WAF" role described above did not require access to list S3 buckets "in the normal course of business" (according to the indictment).