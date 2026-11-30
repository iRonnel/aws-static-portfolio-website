# Deployment evidence

The included images are cropped from actual project screenshots. Unnecessary account identifiers and console details have been omitted or masked. Review all images before publishing publicly.

| Evidence | File | Status |
| --- | --- | --- |
| S3 Block Public Access and bucket policy | [01-s3-permissions.png](01-s3-permissions.png) | Included; distribution ARN redacted |
| CloudFront default root object | [02-cloudfront-settings.png](02-cloudfront-settings.png) | Included |
| S3 origin and attached OAC | [03-origin-access-control.png](03-origin-access-control.png) | Included; OAC identifier redacted |
| CloudFront HTTPS and cache behavior | [04-cache-behavior.png](04-cache-behavior.png) | Included |
| Deployed website | [05-live-website.png](05-live-website.png) | Included |
| S3 objects and actual bucket region | `06-s3-objects.png` | Capture needed |
| HTTP-to-HTTPS redirect (PowerShell) | `07-https-redirect.png` | Test passed per author; capture needed |
| Direct anonymous S3 access denied | `08-s3-access-denied.png` | Test passed per author; capture needed |
| S3 bucket versioning | `09-s3-versioning.png` | Enabled per author; capture needed |
| Zero Spend Budget | `10-zero-spend-budget.png` | Configured per author; capture needed |
| Completed CloudFront invalidation | `11-cache-invalidation.png` | Capture after a completed update |

## Publication checklist

- Crop to the relevant setting or output, rather than publishing the full console window.
- Remove account IDs, IAM identities, resource ARNs where unnecessary, OAC/distribution IDs, email addresses, billing details, session URLs and unrelated browser tabs.
- Never publish credentials, access keys, session tokens, presigned URLs or recovery codes.
- Do not replace actual test evidence with an illustrative mockup.
- Confirm the bucket region from the S3 bucket list and correct the deployment guide before publication.
