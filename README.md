# Cloud-Native Profile Platform

A cloud-native professional portfolio demonstrating
AWS architecture, Infrastructure as Code, serverless
application design, DevOps automation, and cloud operations.

## Live Website

https://awsbenshehab.net

## Architecture

![AWS Architecture](frontend/assets/architecture/portfolio-aws-architecture.png)

## Technical Stack

| Layer | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Content Delivery | Amazon CloudFront |
| Hosting | Private Amazon S3 Bucket |
| DNS | Amazon Route 53 |
| TLS | AWS Certificate Manager |
| API | Amazon API Gateway |
| Compute | AWS Lambda, Python |
| Database | Amazon DynamoDB |
| Infrastructure as Code | Terraform |
| CI/CD | GitHub Actions |
| Authentication | GitHub OIDC, AWS IAM |

## Architecture Highlights

- Private S3 origin protected by CloudFront OAC.
- Custom domain with HTTPS.
- Serverless visitor counter API.
- DynamoDB-backed visitor tracking.
- Infrastructure provisioned using Terraform.
- Automated frontend deployment using GitHub Actions.
- Short-lived AWS deployment credentials through OIDC.

## CI/CD Workflow

1. Create a feature branch.
2. Implement and validate changes locally.
3. Create a pull request.
4. Review and merge into main.
5. GitHub Actions synchronizes frontend files to S3.
6. CloudFront cache is invalidated.
7. A website smoke test validates availability.

## Repository Structure

    frontend/           Portfolio website and assets
    infra/              Terraform infrastructure
    .github/workflows/  CI/CD and Terraform plan workflows

## Local Development

Run the following command from the repository root:

    python3 -m http.server 8080 --directory frontend

Open http://localhost:8080

## Security Design

- S3 public access blocked.
- CloudFront Origin Access Control.
- HTTPS using ACM certificates.
- IAM-based deployment authentication.
- API CORS configuration for the portfolio domain.

## Infrastructure Management

Terraform configuration is maintained in the infra directory.

Infrastructure changes should be reviewed through a
Terraform plan before being applied.

Production state files and credentials must not be
committed to the repository.

## Engineering Lessons

- Managing custom domains and TLS certificates.
- Troubleshooting API Gateway CORS configuration.
- Managing CDN caching during frontend deployments.
- Separating infrastructure changes from application releases.
- Using version-controlled infrastructure and deployment workflows.

## Author

Ahmed Hussein Bin Shehab

Senior Cloud & Infrastructure Engineer

AWS Community Builder | AWS User Group Leader – Abu Dhabi

- Website: https://awsbenshehab.net
- GitHub: https://github.com/abinshihab
- AWS Community: https://builder.aws.com/community/@binshehab?tab=badges

