---
title: "Week 11 Worklog"
date: 2024-01-01
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

* Build observability (CloudWatch dashboard) and CI for the team project.
* Write integration, security, and failure tests for the S3 Data Lifecycle Advisor.
* Prepare a safe clean-up procedure for all project resources.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | Build the CloudWatch dashboard `S3DataLifecycleAdvisor` (ObservabilityStack) and custom metrics for the Lambda functions | 12/07/2026 | 12/07/2026 | Team project (S3 Data Lifecycle Advisor) |
| 2 | Write `buildspec.yml` for AWS CodeBuild: compile check, JSON validation, `pytest`, `cdk synth` | 12/08/2026 | 12/08/2026 | Team project (S3 Data Lifecycle Advisor) |
| 3 | Write integration tests: fixture evidence → Rule Engine → Bedrock (mocked) → schema validator → report | 12/09/2026 | 12/09/2026 | Team project (S3 Data Lifecycle Advisor) |
| 4 | Write security tests (prompt injection, forbidden mutation calls) and failure tests (stale inventory, Athena timeout, Bedrock throttling) | 12/10/2026 | 12/10/2026 | Team project (S3 Data Lifecycle Advisor) |
| 5 | Write the clean-up script `cleanup.py` (dry-run by default) and test it | 12/11/2026 | 12/11/2026 | Team project (S3 Data Lifecycle Advisor) |

### Week 11 Achievements:

* Delivered a CloudWatch dashboard with custom metrics to monitor scans, stale inventory, and recommendations.
* Set up a CI pipeline definition (`buildspec.yml`) that validates code, schemas, and CDK templates automatically.
* Wrote integration, security, and failure tests covering prompt injection, stale data, and service errors.
* Created a dry-run-first clean-up script that removes project resources, including versioned objects.
