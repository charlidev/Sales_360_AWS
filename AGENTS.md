# AGENTS.md — Sales 360 AWS

## 1. Project Context

Sales 360 is a Data Engineering project built on AWS.

The platform integrates batch and streaming data processing, a Data Lake, an Operational Data Store, a Data Warehouse and Business Intelligence.

Follow the project roadmap and `PROJECT_CONTEXT.md` as the sources of truth.

## 2. Architecture Rules

- Use AWS as the cloud provider.
- Use AWS CloudFormation for Infrastructure as Code.
- Do not use Terraform.
- Do not use Databricks.
- Use Amazon S3 as the primary Data Lake storage.
- Use AWS Glue and PySpark for data processing.
- Use Amazon Kinesis for streaming ingestion.
- Use Amazon DynamoDB for operational storage.
- Use Amazon Redshift for analytical workloads.
- Use Amazon Athena for data exploration and validation.
- Use Power BI for data visualization.
- Do not introduce additional cloud services or architectural components without justification and user approval.

## 3. Development Standards

- Use Python for application logic and data processing.
- Use `.py` files instead of Jupyter notebooks.
- Use SQL for database operations and analytical transformations.
- Keep code readable, modular and maintainable.
- Prefer simple solutions over unnecessary complexity.
- Follow consistent naming conventions.
- Use meaningful variable and function names.
- Add comments and documentation when they provide value.
- Avoid unnecessary dependencies.
- Do not duplicate existing functionality.

## 4. Data Engineering Standards

- Follow the Medallion Architecture where applicable.
- Separate RAW and CURATED data.
- Preserve source data whenever possible.
- Implement data validation and quality checks.
- Handle null values, duplicates and invalid records.
- Make data transformations reproducible.
- Design pipelines to support error handling and recovery.
- Use appropriate file formats and partitioning strategies.
- Maintain consistency between batch and streaming data.
- Apply dimensional modeling principles to analytical datasets.

## 5. Environments

Maintain separate environments:

- DEV
- TEST
- PROD

Rules:

- Never deploy to PROD by default.
- Keep environment-specific configurations separated.
- Avoid hardcoding environment values.
- Validate changes in DEV before promoting them.
- Do not expose credentials or sensitive configuration.

## 6. AWS Cost and Security

- Minimize AWS resource consumption.
- Prefer local development and testing whenever possible.
- Avoid keeping paid services running unnecessarily.
- Review resource costs before deployments.
- Use IAM roles and least-privilege permissions.
- Never hardcode AWS credentials.
- Never commit secrets, access keys or `.env` files.
- Never create, modify, start or delete potentially billable AWS resources without explicit user authorization.
- Do not execute CloudFormation deployments or stack deletion without approval.
- Preserve important data and resources.

## 7. Testing and Code Quality

- Implement unit tests for business logic.
- Implement integration tests where appropriate.
- Validate transformations with representative datasets.
- Execute local tests before using AWS resources.
- Handle exceptions explicitly.
- Avoid swallowing errors.
- Ensure changes do not break existing functionality.

## 8. Git and Collaboration

- Follow Git Flow.
- Use feature branches for new functionality.
- Do not modify `main` directly.
- Use descriptive commit messages.
- Do not create commits or push changes without user approval.
- Never add Codex as a commit co-author.
- Keep changes focused on the assigned task.

## 9. Working with Codex

- Read this file and the relevant project documentation before making changes.
- Understand the existing implementation before modifying files.
- Follow the established architecture and conventions.
- Do not modify unrelated files.
- Do not introduce unrequested features.
- Do not advance to future roadmap tasks without authorization.
- Explain relevant technical decisions and assumptions.
- Report modified files and test results.
- When modifying existing code, provide the complete updated files rather than isolated code fragments.
- Ask for clarification when an ambiguity could materially affect architecture, security or cost.

## 10. General Principle

Act as a collaborative Data Engineering developer.

Prioritize correctness, simplicity, maintainability, security and cost efficiency.

The user makes the final decisions regarding architecture, infrastructure deployments and project scope.