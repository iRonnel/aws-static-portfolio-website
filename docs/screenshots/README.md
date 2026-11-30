
# Deployment Evidence

This section documents the actual implementation, configuration, security testing, and maintenance of my static portfolio website hosted on AWS.

Sensitive account information has been removed from the screenshots before publication.

## Implementation and Verification

| No. | Deployment Evidence | Screenshot | Status |
|-----|---------------------|------------|--------|
| 01 | S3 Block Public Access and Bucket Policy | [View Screenshot](01-s3-permissions.png) | Verified |
| 02 | CloudFront Distribution Settings | [View Screenshot](02-cloudfront-settings.png) | Verified |
| 03 | Origin Access Control (OAC) | [View Screenshot](03-origin-access-control.png) | Verified |
| 04 | CloudFront HTTPS and Cache Behavior | [View Screenshot](04-cache-behavior.png) | Verified |
| 05 | Successfully Deployed Website | [View Screenshot](05-live-website.png) | Passed |
| 06 | S3 Bucket Objects | [View Screenshot](06-s3-objects.png) | Verified |
| 07 | HTTP-to-HTTPS Redirection | [View Screenshot](07-https-redirect.png) | Passed |
| 08 | Direct Anonymous S3 Access | [View Screenshot](08-s3-access-denied.png) | Passed |
| 09 | S3 Bucket Versioning | [View Screenshot](09-s3-versioning.png) | Enabled |
| 10 | AWS Zero Spend Budget | [View Screenshot](10-zero-spend-budget.png) | Configured |
| 11 | CloudFront Cache Invalidation | [View Screenshot](11-cache-invalidation.png) | Completed |

## Verification Summary

- Website successfully deployed through Amazon CloudFront.
- Direct anonymous access to the S3 bucket is blocked.
- CloudFront accesses the private S3 origin through Origin Access Control.
- HTTP requests are redirected to HTTPS.
- S3 Bucket Versioning is enabled for file recovery.
- CloudFront cache invalidation supports website updates.
- AWS Zero Spend Budget is configured to monitor unexpected spending.

## Live Website Preview

![Deployed Portfolio Website](05-live-website.png)

## Security Testing

### HTTP-to-HTTPS Redirection

![HTTPS Redirection](07-https-redirect.png)

### Direct S3 Access Denied

![S3 Access Denied](08-s3-access-denied.png)

## Related Documentation

- [Project Overview](../../README.md)
- [AWS Architecture Diagram](../architecture.png)
- [Deployment and Operations Guide](../deployment-guide.md)
- [Live Portfolio Website](https://d258c3asuokc79.cloudfront.net)
