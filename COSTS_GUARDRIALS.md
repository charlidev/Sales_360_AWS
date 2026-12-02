# COST_GUARDRAILS.md — Sales 360 AWS

## 1. Cost Management Objectives

- Minimize AWS consumption throughout development.
- Prioritize local development and testing.
- Use AWS resources only when required.
- Preserve available promotional credits.
- Avoid unnecessary infrastructure and recurring charges.

## 2. AWS Budget Controls

- Review available AWS credits before major deployments.
- Monitor AWS Billing and Cost Explorer.
- Maintain AWS Budgets with billing alerts.
- Review estimated and actual costs regularly.
- Treat promotional credits as a limited resource.
- Never assume that a service is covered by promotional credits.

## 3. Development Rules

- Run Python scripts and unit tests locally whenever possible.
- Use local PySpark for initial data transformations.
- Validate SQL queries with local tools when possible.
- Avoid unnecessary AWS service executions.
- Use small representative datasets during development.
- Avoid continuous execution of cloud workloads.

## 4. AWS Resource Management

- Prefer serverless and pay-per-use services when appropriate.
- Use the smallest suitable resource configurations.
- Avoid unnecessary provisioned capacity.
- Avoid leaving temporary resources running.
- Delete temporary resources after testing.
- Review S3 storage and obsolete files.
- Review CloudWatch logs and retention settings.

## 5. Services Requiring Special Attention

The following services require explicit cost review before deployment:

- Amazon EC2
- Amazon Kinesis Data Streams
- Amazon Kinesis Data Firehose
- AWS Glue
- Amazon Redshift Serverless
- Amazon RDS / Aurora

## 6. Deployment Authorization

- Never deploy AWS infrastructure without explicit user approval.
- Review CloudFormation changes before execution.
- Identify potentially billable resources before deployment.
- Never delete CloudFormation stacks without approval.
- Never terminate or delete resources containing important data without approval.
- Confirm cleanup after temporary testing environments are used.

## 7. Security

- Never store AWS credentials in source code.
- Never commit secrets or `.env` files.
- Use IAM roles with least-privilege permissions.
- Protect access to AWS resources.
- Do not expose billing or account credentials in logs.

## 8. Cost Review Checklist

Before every AWS deployment:

- [ ] Identify the resources being created.
- [ ] Review their billing model.
- [ ] Estimate expected consumption.
- [ ] Verify available credits and eligibility.
- [ ] Confirm the deployment is authorized.
- [ ] Define a cleanup procedure.

After every AWS test:

- [ ] Stop or delete temporary resources when appropriate.
- [ ] Review remaining active resources.
- [ ] Check for recurring charges.
- [ ] Verify that important data has been preserved.

## 9. Fundamental Principle

Cost optimization is a project requirement.

All implementation decisions must consider cost, resource consumption and the available AWS credit balance.

No resource should remain active without a defined purpose.