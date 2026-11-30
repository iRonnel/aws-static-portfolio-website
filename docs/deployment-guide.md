# Deployment and Operations Guide

**Project:** Secure Static Portfolio Website on AWS  
**Deployment:** 30 November 2026  
**Status:** Website deployed; HTTP redirect and private S3 access tests documented; Zero Spend Budget configured. Navigation and external link tests are author-confirmed.

[Live portfolio](https://d258c3asuokc79.cloudfront.net) · [Architecture](architecture.png) · [Evidence checklist](screenshots/README.md)

## 1. Objective

Deploy a static personal portfolio using managed AWS services, without a dedicated web server. Keep the S3 origin private, serve the site over HTTPS through CloudFront, preserve object versions for recovery, and monitor account costs. This project supports my transition from building automation engineering to cloud engineering.

## 2. Architecture

![Logical architecture of the portfolio website](architecture.png)

A visitor requests the website through CloudFront. On a cache hit, CloudFront serves the cached response. On a cache miss, it retrieves objects from the private S3 origin using Origin Access Control (OAC). A bucket policy permits read access for the designated CloudFront distribution. AWS Budgets monitors spending separately; it does not handle website requests.

## 3. Prerequisites

- AWS account with permissions to manage S3, CloudFront and Budgets.
- Local portfolio files (`index.html`, `style.css` and any required assets).
- A web browser and optionally PowerShell for testing.
- GitHub account for publishing source code and documentation.

## 4. Deployed configuration

| Component | Setting |
| --- | --- |
| S3 bucket | `rmv-restart-b33-myportfolio` |
| Bucket region | Asia Pacific (Sydney) — `ap-southeast-2` ([verified in bucket properties](screenshots/09-s3-versioning.png)) |
| Block Public Access | On |
| Bucket Versioning | Enabled; previous object versions retained ([evidence](screenshots/09-s3-versioning.png)) |
| S3 origin | Regular S3 REST endpoint, not the static website endpoint |
| CloudFront distribution name | `RMVasquez-First-Portfolio` |
| CloudFront domain | `d258c3asuokc79.cloudfront.net` |
| Origin access | OAC attached |
| Default root object | `index.html` |
| Path pattern | Default (`*`) |
| Viewer protocol policy | Redirect HTTP to HTTPS |
| Allowed methods | GET, HEAD |
| Compression | Enabled |
| Cache policy | Managed-CachingOptimized |
| Restrict viewer access | No |
| Price class | Use all edge locations |
| Custom domain | Not configured |
| Cost monitoring | Zero Spend Budget; $1.00 monthly budget with actual-cost alert above $0.01 ([evidence](screenshots/10-zero-spend-budget.png)) |

## 5. Implementation procedure

### 5.1 Prepare the website

1. Create or update the portfolio source files locally.
2. Test the homepage, styles, navigation and external links in the browser.
3. Use absolute `https://` URLs for external destinations.
4. Keep the website assets together and preserve their relative paths.

### 5.2 Configure Amazon S3

1. Open S3 in the AWS console and create a general purpose bucket in the intended region.
2. Keep Block Public Access enabled; use Bucket owner enforced object ownership for the recommended OAC configuration.
3. Upload `index.html`, `style.css` and all necessary assets at their expected object keys.
4. Under Properties, enable bucket versioning if it is not already enabled. After first enabling versioning, AWS recommends waiting 15 minutes before writes or deletes.
5. Use the regular S3 bucket origin. S3 static website hosting is not required for OAC.

Evidence: [S3 permissions](screenshots/01-s3-permissions.png), [uploaded objects](screenshots/06-s3-objects.png), [bucket properties and version history](screenshots/09-s3-versioning.png).

### 5.3 Configure Amazon CloudFront

1. Create a CloudFront distribution and choose the S3 bucket as the origin.
2. Use the recommended OAC configuration. For a manually configured OAC, select the S3 origin type and sign requests (recommended).
3. Confirm that the bucket policy allows `s3:GetObject` to the CloudFront service principal only for the intended distribution.
4. Set `index.html` as the default root object, without a leading slash.
5. Configure the default behavior to redirect HTTP to HTTPS, allow GET and HEAD, and use optimized caching and compression.
6. Save and allow the distribution changes to deploy. Test its domain through HTTPS.

Evidence: [General settings](screenshots/02-cloudfront-settings.png), [Origin and OAC](screenshots/03-origin-access-control.png), [Cache behavior](screenshots/04-cache-behavior.png).

### 5.4 Verify the bucket policy

The policy below is a sanitized example of the permission pattern used in the project. The placeholders must be replaced with the real values if recreating this configuration; do not paste the placeholders into a live bucket. The existing working policy does not need modification.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCloudFrontServicePrincipal",
      "Effect": "Allow",
      "Principal": { "Service": "cloudfront.amazonaws.com" },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR_BUCKET_NAME/*",
      "Condition": {
        "StringEquals": {
          "AWS:SourceArn": "arn:aws:cloudfront::YOUR_ACCOUNT_ID:distribution/YOUR_DISTRIBUTION_ID"
        }
      }
    }
  ]
}
```

The permission is limited to reading objects in the bucket and is scoped to a specific distribution ARN. It does not grant anonymous S3 access or permission to upload or delete files. Other authorized IAM principals may have their own access permissions.

## 6. Acceptance testing

| Test | Expected result | Recorded outcome |
| --- | --- | --- |
| CloudFront HTTPS homepage | Website renders, including CSS | Passed; screenshot available |
| HTTP request | Redirect to HTTPS | Passed; [HTTP 301 and HTTPS Location header](screenshots/07-https-redirect.png) |
| Anonymous direct S3 object URL | HTTP 403 / AccessDenied | Passed; [AccessDenied response](screenshots/08-s3-access-denied.png) |
| Navigation and external links | Intended destinations open | Passed; author-confirmed as part of Phase 6 |
| Block Public Access / OAC / policy | Private origin access controls in place | Configuration screenshots available |

### Repeatable commands (Windows PowerShell)

```powershell
curl.exe -I https://d258c3asuokc79.cloudfront.net/
curl.exe -I http://d258c3asuokc79.cloudfront.net/
```

Expect a successful HTTPS response (normally HTTP 200) and a redirect from HTTP (normally HTTP 301 for HEAD). For the S3 test, copy the actual Object URL for `index.html` from the S3 console and open it without authentication in an incognito browser. A 403 is expected.

Evidence: [Live website](screenshots/05-live-website.png), [HTTP-to-HTTPS redirect](screenshots/07-https-redirect.png), and [anonymous S3 access denied](screenshots/08-s3-access-denied.png). The recorded screenshots support the observed test results; the commands above are provided for repeatable testing.

## 7. Website maintenance and recovery

### Deploy an update

1. Save and test the changed source files locally.
2. Upload the modified files to the same S3 keys; versioning retains older versions.
3. Open CloudFront > Invalidations > Create invalidation.
4. Enter `/*` to refresh all cached paths, or choose specific relevant paths where appropriate.
5. After completion, hard refresh the browser and test the live site.
6. Commit the corresponding source changes to GitHub so the repository matches the deployed site.

Evidence: [Completed CloudFront invalidation for `/*`](screenshots/11-cache-invalidation.png) and [S3 object version history](screenshots/09-s3-versioning.png).

### Rollback procedure (documented, not recorded as tested)

1. In S3 Objects, enable Show versions.
2. Select and download the known-good previous object version.
3. Upload the file again under its original key to create a new current version.
4. Restore other dependent assets if necessary, then invalidate the CloudFront cache.
5. Verify the restored website. Do not permanently delete existing versions just to perform a rollback.

## 8. Cost management

An AWS Zero Spend Budget was configured after deployment. The [captured budget dashboard](screenshots/10-zero-spend-budget.png) shows a $1.00 monthly budget, an actual-cost alert above $0.01, and $0.00 in recorded spending at the time of capture. This is historical evidence, not a current billing balance. Check its alert recipients and confirm the email subscription if required. Review billing, credits, plan eligibility and usage regularly. A budget is a notification mechanism, not a hard spending cap; costs and notifications may be delayed.

Potential charges include S3 storage (including old versions), requests, and CloudFront usage or invalidations depending on the account plan and allowances. The default CloudFront domain avoids a domain registration fee. No cost total has been independently verified.

A future improvement is an S3 Lifecycle rule for noncurrent versions. For example, retain three newer noncurrent versions and expire eligible older versions after 30 days, without expiring current files. This rule is proposed, not implemented.

## 9. Troubleshooting and lessons learned

| Issue | Investigation / response |
| --- | --- |
| Website changes not immediately visible | CloudFront caching can serve older content; upload the updated file and invalidate the relevant paths. |
| External LinkedIn button returned AccessDenied | A relative or malformed link was a suspected cause. Check the actual href and use a complete HTTPS URL. The original root cause was not independently verified. |
| Direct S3 URL returns AccessDenied | Expected for an anonymous request to the private origin. Do not disable Block Public Access to bypass it. |
| CloudFront itself returns 403 | Check deployment status, origin endpoint, OAC, bucket policy, object keys and default root object before changing permissions. |

The project provided practice with managed storage, CDN behavior, restricted origin access, HTTPS, cost awareness and version-based recovery planning.

## 10. Cleanup procedure (only if retiring the website)

1. Back up source files and any versions needed for future recovery.
2. Disable the CloudFront distribution, allow the change to deploy, and delete it when permitted.
3. Delete the dedicated OAC only if it is no longer attached elsewhere.
4. Empty the S3 bucket, including all object versions and delete markers, then delete the bucket.
5. Keep the account-wide budget if continuing to use AWS; otherwise review whether it is still needed.
6. Review the billing dashboard for remaining resources or charges.

**Do not perform these steps while the portfolio is intended to remain live.**

## 11. Future improvements

- GitHub Actions CI/CD with short-lived AWS authentication (OIDC).
- S3 lifecycle management for noncurrent object versions.
- Infrastructure as Code with CloudFormation or Terraform.
- Optional custom domain and ACM certificate.
- Additional monitoring and logging after reviewing cost implications.

## 12. Deployment and Operations Evidence

- [Successfully Deployed Website](screenshots/05-live-website.png)
- [HTTP-to-HTTPS Redirection](screenshots/07-https-redirect.png)
- [Direct S3 Access Denied](screenshots/08-s3-access-denied.png)
- [S3 Bucket Versioning](screenshots/09-s3-versioning.png)
- [AWS Zero Spend Budget](screenshots/10-zero-spend-budget.png)
- [Completed CloudFront Invalidation](screenshots/11-cache-invalidation.png)

## 13. References

- [AWS: Restrict access to an S3 origin with OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [AWS: Default root object](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DefaultRootObject.html)
- [AWS: CloudFront invalidation paths](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/invalidation-specifying-objects.html)
- [AWS: S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html)
- [AWS: Lifecycle configuration elements](https://docs.aws.amazon.com/AmazonS3/latest/userguide/intro-lifecycle-rules.html)
- [AWS: Budget templates](https://docs.aws.amazon.com/cost-management/latest/userguide/budget-templates.html)
