# AWS Portfolio CI/CD

A static portfolio website with automated deployment to Amazon S3 using GitHub Actions.

Originally built in June 2025 under my earlier account, hariharan861.

## Architecture
Git push → GitHub Actions → Amazon S3 → Website visitor

## Tools
- Amazon S3 (website hosting)
- AWS IAM (access control)
- GitHub Actions (CI/CD)
- HTML, CSS, JavaScript

## How it works
1. I push code to the `main` branch.
2. GitHub Actions starts automatically.
3. The workflow syncs the `website` folder to the S3 bucket.

## Security
AWS access keys are stored as GitHub secrets, not in the code.

## Status
The live demo is currently offline.
