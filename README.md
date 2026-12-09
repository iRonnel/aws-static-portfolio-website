
# Secure Static Portfolio Website on AWS

![AWS](https://img.shields.io/badge/AWS-Cloud-FF9900?logo=amazonwebservices&logoColor=white)
![Amazon S3](https://img.shields.io/badge/Amazon-S3-569A31)
![CloudFront](https://img.shields.io/badge/Amazon-CloudFront-8C4FFF)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![Status](https://img.shields.io/badge/Deployment-Successful-success)

## Project Overview

This project demonstrates the deployment of a secure static personal portfolio website using Amazon Web Services (AWS).

The website is hosted in a private Amazon S3 bucket and delivered through Amazon CloudFront, providing secure HTTPS access, content caching, and controlled access to the origin.

I developed this project as part of my transition from Building Management Systems Engineering into Cloud Engineering, applying foundational knowledge of cloud infrastructure, security, networking, and cost management.

## Live Demo

[Visit my live portfolio website](https://d258c3asuokc79.cloudfront.net)

## Project Objectives

- Deploy a static website using AWS cloud infrastructure.
- Deliver website content securely through HTTPS.
- Prevent direct public access to the S3 bucket.
- Implement controlled access using Origin Access Control (OAC).
- Enable object versioning for website recovery and rollback.
- Manage website updates through CloudFront cache invalidation.
- Monitor AWS spending using AWS Budgets.


## Architecture

![AWS Architecture - S3 in Asia Pacific (Sydney), ap-southeast-2](https://raw.githubusercontent.com/iRonnel/aws-static-portfolio-website/910b1bc54ec108b531cc96fd520fea10baafce4b/docs/architecture.png)

The private S3 origin is located in **Asia Pacific (Sydney), `ap-southeast-2`**, as confirmed by the [S3 bucket properties and versioning screenshot](docs/screenshots/09-s3-versioning.png). CloudFront is a global service.

## Project Documentation

- [Deployment and Operations Guide](docs/deployment-guide.md)
- [Architecture Diagram](docs/architecture.png)
- [Deployment Screenshots](docs/screenshots/README.md)


### Architecture Workflow

1. Visitors access the website using the CloudFront distribution URL.
2. CloudFront redirects HTTP requests to HTTPS.
3. CloudFront serves cached website content when available.
4. On a cache miss, CloudFront retrieves content from S3 using OAC.
5. The S3 bucket policy authorizes read access from the designated CloudFront distribution.
6. Direct anonymous access to the S3 bucket remains blocked.
7. AWS Budgets independently monitors account spending.

## AWS Services Used

| AWS Service | Purpose |
|-------------|---------|
| Amazon S3 | Static website file storage |
| Amazon CloudFront | Secure content delivery and caching |
| Origin Access Control | Authenticated access to the private S3 origin |
| S3 Bucket Policy | Restricted permissions for CloudFront |
| S3 Versioning | File version history and recovery |
| AWS Budgets | Cost monitoring and spending notifications |

## Technologies Used

- HTML5
- CSS3
- JavaScript for website interactions
- Visual Studio Code
- Amazon Web Services
- GitHub

## Implementation

### 1. Website Development

- Developed a responsive personal portfolio website.
- Created HTML and CSS files.
- Tested the website locally before cloud deployment.

### 2. Amazon S3 Configuration

- Created an S3 bucket for website assets.
- Uploaded HTML and CSS files.
- Enabled Block Public Access.
- Enabled S3 Bucket Versioning.

### 3. Amazon CloudFront Configuration

- Created a CloudFront distribution.
- Configured the private S3 bucket as the origin.
- Attached Origin Access Control.
- Set index.html as the default root object.
- Enabled HTTP to HTTPS redirection.
- Configured GET and HEAD as allowed HTTP methods.
- Enabled automatic compression and optimized caching.

### 4. Security Configuration

- Restricted direct public access to S3.
- Configured a bucket policy granting CloudFront read access.
- Restricted the permission to the designated distribution ARN.
- Verified secure content delivery through HTTPS.

### 5. Cost Management

- Configured an AWS Zero Spend Budget.
- Enabled spending notifications to monitor unexpected charges.
- Avoided unnecessary infrastructure resources.

## Security Configuration Summary

| Security Feature | Status |
|------------------|--------|
| S3 Block Public Access | Enabled |
| Origin Access Control | Enabled |
| Restricted S3 Bucket Policy | Configured |
| HTTPS Redirection | Enabled |
| S3 Bucket Versioning | Enabled |
| Direct Anonymous S3 Access | Blocked |
| AWS Zero Spend Budget | Configured |

## Deployment and Security Testing

| Test | Expected Result | Status | Evidence |
|------|-----------------|--------|----------|
| CloudFront website access | Website loads successfully | Passed | [Live website](docs/screenshots/05-live-website.png) |
| HTTPS connection | Secure connection established | Passed (author-confirmed) | [HTTPS redirect](docs/screenshots/07-https-redirect.png) |
| HTTP redirection | HTTP 301 redirect to HTTPS | Passed | [Redirect output](docs/screenshots/07-https-redirect.png) |
| Direct S3 object access | AccessDenied | Passed | [S3 access test](docs/screenshots/08-s3-access-denied.png) |
| HTML and CSS rendering | Website displays correctly | Passed | [Live website](docs/screenshots/05-live-website.png) |

## Website Update Workflow

The deployed website can be updated without recreating the existing AWS infrastructure.

1. Modify the website files locally.
2. Test the updated website.
3. Upload the modified files to the existing S3 bucket.
4. Create a CloudFront cache invalidation using `/*`.
5. Verify the updated website through the CloudFront URL.

S3 Versioning retains previous object versions, allowing recovery if an update introduces an issue. The [version history](docs/screenshots/09-s3-versioning.png) and [completed cache invalidation](docs/screenshots/11-cache-invalidation.png) are documented. A rollback procedure is included in the deployment guide but has not been recorded as tested.

## Challenges and Troubleshooting

### CloudFront Cached Content

Updated website files may not immediately appear because CloudFront retains cached copies of the content.

The update process addresses this through CloudFront cache invalidation.

### External Website Links

An AccessDenied error was encountered when navigating through an external website button.

This highlighted the importance of verifying absolute URLs and understanding how browsers resolve relative paths in a static website hosted on AWS.

### Website Recovery

S3 Bucket Versioning was enabled to retain previous file versions and support recovery from incorrect website updates.

## Cost Optimization

The project was designed to minimize unnecessary AWS resource usage.

- Used static website hosting instead of a dedicated EC2 instance.
- Used CloudFront caching to reduce origin requests.
- Retained the default CloudFront domain instead of purchasing a custom domain.
- Configured an [AWS Zero Spend Budget](docs/screenshots/10-zero-spend-budget.png) with a $1.00 monthly budget and an actual-cost alert above $0.01.
- Avoided deploying unnecessary compute and database resources.

Budget alerts are notifications, not a hard spending cap. The captured dashboard reported $0.00 in recorded spending at the time of capture; future charges may still apply.

AWS usage charges may still apply depending on account eligibility, storage, requests, and data transfer.

## Repository Structure

```text
aws-static-portfolio-website/
├── docs/
│   ├── architecture.png
│   ├── architecture.svg
│   ├── deployment-guide.md
│   └── screenshots/
│       ├── 01-s3-permissions.png
│       ├── 02-cloudfront-settings.png
│       ├── 03-origin-access-control.png
│       ├── 04-cache-behavior.png
│       ├── 05-live-website.png
│       ├── 06-s3-objects.png
│       ├── 07-https-redirect.png
│       ├── 08-s3-access-denied.png
│       ├── 09-s3-versioning.png
│       ├── 10-zero-spend-budget.png
│       ├── 11-cache-invalidation.png
│       └── README.md
├── index.html
├── style.css
└── README.md
```

## Key Learnings

Through this project, I gained practical experience in:

- AWS cloud infrastructure deployment
- Amazon S3 object storage
- Content Delivery Networks (CDN)
- CloudFront origin configuration
- Cloud security and access management
- Resource-based bucket policies
- HTTPS and secure content delivery
- Object versioning and recovery
- Cache management and invalidation
- AWS cost monitoring
- Deployment testing and troubleshooting

## Future Improvements

- Implement CI/CD using GitHub Actions.
- Automate website deployment and cache invalidation.
- Configure S3 Lifecycle Rules for older object versions.
- Integrate a custom domain using Amazon Route 53.
- Configure a custom SSL/TLS certificate using AWS Certificate Manager.
- Provision infrastructure using Terraform or AWS CloudFormation.
- Expand monitoring and logging capabilities.

## Author

**Ronnel Vasquez, REE, RME**  
AWS re/Start | PHMAN33  
Transitioning from Building Management Systems engineering to cloud infrastructure engineering.

[Portfolio](https://d258c3asuokc79.cloudfront.net/) · [GitHub](https://github.com/iRonnel) · [LinkedIn](https://www.linkedin.com/in/ronnel-vasquez-ree-rme-b3500a182/)
