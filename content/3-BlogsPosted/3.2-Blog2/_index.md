---
title: "Blog 2 - AWS CloudFormation"
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Automating infrastructure deployment with AWS CloudFormation: Is it really necessary when AWS Console already exists?

**Original post:** [Read the Vietnamese article on Facebook](https://www.facebook.com/share/p/1E9qifHNmv/).

While learning AWS, I wondered: if the AWS Console already makes creating and configuring resources intuitive, why learn Infrastructure as Code (IaC)?

For a few resources, using the Console can seem much easier than writing YAML. But what happens when several team members deploy AWS environments? How can we ensure everyone uses the same configuration?

This is the problem I want to explore through AWS CloudFormation.

## 1. What problem does AWS CloudFormation solve?

Suppose a development team needs an Amazon S3 bucket to store data. One person might enable Block Public Access, while another forgets to configure encryption or uses inconsistent tags. When recreating the environment, the team must remember its previous settings.

AWS CloudFormation lets us describe resources in a YAML or JSON template. We declare what to create, and CloudFormation uses AWS service APIs to deploy those resources. A collection of resources managed by CloudFormation is called a **Stack**.

Templates can be stored in Git so team members can review configuration changes before deployment.

## 2. How does CloudFormation work?

For a private S3 bucket, a template can declare:

- `AWS::S3::Bucket`: The resource to create.
- `PublicAccessBlockConfiguration`: Settings that block public access.
- `BucketEncryption`: Encryption settings for stored data.
- `Outputs`: The bucket name and ARN returned after deployment.

When a Stack creation request is submitted, CloudFormation processes the template and calls the relevant APIs. Progress is recorded in **Stack Events**.

A successful deployment can reach `CREATE_COMPLETE`. If an error occurs, administrators can examine Events to identify the cause.

For template updates, **Change Sets** let us preview proposed changes before execution. However, a Change Set does not guarantee a successful update, and some changes may require resource replacement.

## 3. A practical example with Amazon S3

I am building a lab to illustrate managing an S3 bucket with CloudFormation in `ap-southeast-1` (Singapore).

![S3 deployment through AWS CloudFormation, showing CLI or Console requests, IAM permissions, and Stack Events, Resources, Outputs. Diagram labels are in Vietnamese.](/images/3-BlogsPosted/cloudformation-s3.jpg)

*Proposed design and deployment control flow; this diagram is not evidence of an actual deployment.*

The planned workflow is:

1. Write a YAML template declaring a private S3 bucket.
2. Validate the template with the AWS CLI.
3. Create a CloudFormation Stack.
4. Monitor Stack Events and inspect the S3 configuration.
5. Change a tag, create a Change Set, and review its impact before updating.
6. Delete the Stack and check for remaining resources.

The example configures Block Public Access and SSE-S3. The template does not specify a fixed bucket name, allowing AWS to generate one.

## 4. Is CloudFormation always better?

CloudFormation is useful for reusable configurations, tracking changes, and deploying infrastructure through a team workflow. There are still several considerations:

- **IAM permissions:** CloudFormation needs sufficient permissions to create or modify the declared resources. A valid template does not guarantee successful deployment.
- **Resource lifecycle:** If an S3 bucket still contains objects, CloudFormation may be unable to delete it when deleting the Stack.
- **Configuration drift:** Editing resources directly in the Console can make their actual configuration differ from the template.
- **Costs:** Resources created by CloudFormation still incur the applicable AWS charges. After deleting a Stack, check for remaining resources or unused data.

## What I learned

What makes CloudFormation worth learning is the ability to put infrastructure configuration into a file that can be managed and reviewed.

For small personal projects, the AWS Console remains useful for exploring services. For repeated deployments or teamwork, Infrastructure as Code makes configuration management more systematic.

I am exploring CloudFormation through a simple Amazon S3 lab before applying it to architectures involving more services.

When working on AWS projects, do you usually create resources directly in the Console, or use CloudFormation, Terraform, or AWS CDK?

## References

- [AWS CloudFormation User Guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)
- [Managing CloudFormation Stacks](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/stacks.html)
- [CloudFormation Change Sets](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-changesets.html)
- [AWS::S3::Bucket](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-s3-bucket.html)
- [CloudFormation DeletionPolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-attribute-deletionpolicy.html)

\#AWS #CloudFormation #InfrastructureAsCode #DevOps #AmazonS3 #FCAJ

