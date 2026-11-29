---
title: "Blog 3 - Amazon Cognito"
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Application authentication and authorization on AWS with Amazon Cognito

**Original post:** [Read the article and view the architecture diagram on Facebook](https://www.facebook.com/photo/?fbid=2238787560388999&set=gm.2324981181600174&idorvanity=660548818043427).

Web and mobile applications often need more than registration and sign-in. When each user has private data, the application must identify the caller, decide which operations are allowed, and restrict access to files. MFA and sign-in through Google or Apple also need to fit into the authentication flow.

Amazon Cognito provides identity services for these requirements. It supports user management, token issuance, and federation with identity providers. The application still needs to configure permissions, protect tokens, and enforce data access rules in its backend.

## 1. Architecture components

| Component | Role |
| --- | --- |
| Amazon Cognito User Pool | Manages users, registration, sign-in, and MFA; issues ID, access, and refresh tokens according to the authentication flow. |
| Amazon Cognito Identity Pool | Associates authenticated identities with IAM roles so the client can obtain temporary AWS credentials. |
| Amazon API Gateway | Receives API requests and validates tokens through an authorizer before forwarding requests to the backend. |
| AWS Lambda | Executes business logic; Lambda triggers can customize supported stages of User Pool authentication. |
| Amazon DynamoDB | Stores detailed profiles and application data. |
| Amazon S3 | Stores documents and images; supports direct client access with appropriate permissions. |
| AWS STS and IAM | Provide temporary credentials and determine access to AWS resources. |

AWS WAF can also protect a User Pool by filtering requests using configured rules. It helps reduce unwanted traffic but does not replace MFA, password policies, or application authorization.

User Pools authenticate application users and issue tokens. Identity Pools provide temporary AWS credentials based on identity; effective permissions depend on the IAM role and applicable policies. An application that only calls its backend through API Gateway may not need an Identity Pool.

## 2. Request flow

### Sign in and receive tokens

The client signs in through a Cognito User Pool. After authentication and MFA, if configured, it receives the tokens supported by the sign-in flow. An ID token contains identity claims, an access token provides access to protected resources according to its scopes, and a refresh token allows the client to request new tokens while the session remains valid.

### Call application APIs

The client sends its access token in the `Authorization` header. For a REST API using a Cognito User Pool Authorizer, configure OAuth scopes on the method to validate access tokens. For an HTTP API, use a JWT authorizer with the appropriate issuer, audience, and scopes.

API Gateway validates the token before forwarding a valid request to Lambda. Lambda executes business logic and accesses DynamoDB. The backend must still enforce data ownership, such as checking whether the caller may view a particular order.

### Upload files directly to S3

The client can exchange a User Pool ID token through an Identity Pool for temporary AWS credentials associated with a configured IAM role. The AWS SDK uses these credentials to sign requests with SigV4 and upload files directly to S3.

This avoids routing file contents through API Gateway and Lambda. IAM policies must restrict access; separate prefixes only isolate data when the policies and object paths are configured consistently.

## 3. Deployment considerations

### Manage token lifetimes

ID and access token lifetimes of 15–60 minutes may suit an application's requirements. Refresh tokens usually last longer, but their storage, revocation, and rotation also need attention. Mobile applications should use secure operating-system storage. Web applications need an appropriate session design that avoids exposing tokens through client-side code or logs.

### Restrict S3 access by identity

A separate bucket for every user is not required. An IAM policy can restrict object access to an identity-specific prefix:

```text
arn:aws:s3:::my-bucket/users/${cognito-identity.amazonaws.com:sub}/*
```

Here, `${cognito-identity.amazonaws.com:sub}` is the Identity ID assigned by the Identity Pool, not the user's `sub` claim in the User Pool. The client must use that Identity ID in object paths.

Grant only required actions, such as `s3:GetObject` or `s3:PutObject`, on this prefix. Listing objects requires a separate `s3:ListBucket` permission on the bucket ARN with an appropriate `s3:prefix` condition. Browser-based direct uploads also require bucket CORS configuration.

### Choose an appropriate authorizer

Built-in authorizers reduce the amount of token-validation code to maintain. A Lambda authorizer can handle requirements the built-in mechanism does not support. Do not assume that validation always runs at the edge, takes less than 2 ms, or makes the entire API free to use.

## 4. Monitoring and costs

Use the Cognito metrics available in CloudWatch alongside Lambda trigger logs and API Gateway logs to investigate authentication and API failures. Avoid logging tokens, passwords, or other sensitive information.

Cognito threat protection features can help detect compromised credentials or risky sign-in behavior. Availability and pricing depend on the feature plan and configuration.

User Pool pricing depends on monthly active users (MAUs), sign-in methods, and the selected plan. Do not assume every account qualifies for 50,000 free MAUs; check the current pricing page and Free Tier eligibility before deployment. Identity Pools do not have a separate authentication or identity provisioning charge, but the AWS resources accessed with their credentials can still incur charges.

API Gateway, Lambda, S3, DynamoDB, and CloudWatch have their own pricing. AWS WAF charges include Web ACLs, rules, and processed requests, with additional charges for some features. For a lab, set up AWS Budgets, monitor Billing, and remove unused resources.

## 5. Conclusion

User Pools manage sign-in and tokens, while Identity Pools provide temporary AWS access. API Gateway validates tokens before invoking the backend, Lambda handles business logic, and S3 stores user files. Deployment checks need to cover API scopes, data ownership rules, and IAM permissions for each S3 prefix.

## References

- [Amazon Cognito Developer Guide](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html)
- [Amazon Cognito User Pools](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools.html)
- [Identity Pool IAM roles and permissions](https://docs.aws.amazon.com/cognito/latest/developerguide/iam-roles.html)
- [Cognito User Pool Authorizer for REST APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-integrate-with-cognito.html)
- [JWT authorizers for HTTP APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html)
- [Amazon Cognito pricing](https://aws.amazon.com/cognito/pricing/)
