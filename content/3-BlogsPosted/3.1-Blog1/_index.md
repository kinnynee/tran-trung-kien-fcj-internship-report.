---
title: "Blog 1 - IAM Policy Simulator"
date: 2026-11-09
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# AWS IAM: What happens when an action is both allowed and denied?

**Original post:** [Read the Vietnamese article and view the diagram on Facebook](https://www.facebook.com/photo/?fbid=2341619799938675&set=gm.2319024858862473&idorvanity=660548818043427).

## Goal

This article explores IAM access evaluation using IAM Policy Simulator in Custom mode. The hypothetical scenario uses the `fcaj-iam-demo` bucket and an object under `uploads/`. This is a simulation, not evidence of access to a real S3 bucket.

## Test cases

| Case | Scenario | Expected result |
| --- | --- | --- |
| 1 | Read an object within the allowed resource scope | Allowed |
| 2 | Write an object without a matching Allow statement | Implicit Deny |
| 3 | Delete an object covered by an explicit Deny | Explicit Deny |
| 4 | Read an object outside the allowed resource scope | Implicit Deny |
| 5 | Add Allow while an applicable Deny remains | Explicit Deny |

## Lessons learned

Effective permissions must be evaluated against `Action`, `Resource` and `Effect` together. Adding an `Allow` statement cannot override an applicable `Explicit Deny`. When access is denied, check both missing permissions and matching Deny statements.

Policy Simulator evaluates policy logic within the supplied inputs. Simulation results can differ from a real AWS environment when other permission layers apply, such as bucket policies, permissions boundaries or SCPs. The current report contains screenshots for the initial policy and cases 1-4; screenshot evidence for case 5 still needs to be added.

Reference: [IAM policy testing with the IAM policy simulator](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html).
