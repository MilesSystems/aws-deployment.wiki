# Overview
Current architecture and recommendations for improving the AWS infrastructure.

# Architecture

![Architecture](../Diagrams/AWS_WordPress_Architecture_EFS.png)


This is the current architecture recommendation. The resources grayed out are recommended options for future improvement.

## Improvements:

- [Route 53](https://aws.amazon.com/route53/)
  - DNS.
- [CloudFront](https://aws.amazon.com/cloudfront/)
  - To deliver WordPress assets around the world quickly.
- [S3](https://aws.amazon.com/s3/)
  - For storing static WordPress assets.
- [ElastiCache](https://aws.amazon.com/elasticache/)
  - To speed up WordPress by caching locally.

## Tips:

- For Prod you can save money by not deploying an Aurora Database Read Replica in Availability Zone 3. A single Read Replica in Availability Zone 2 is sufficient for High Availability.

# Other Items
- [Reference Architecture](https://docs.aws.amazon.com/whitepapers/latest/best-practices-wordpress/reference-architecture.html)
- [Best Practices for WordPress on AWS](https://d1.awsstatic.com/whitepapers/wordpress-best-practices-on-aws.pdf)

