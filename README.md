# Host a Static Website in the Cloud (EdVyro Task 1)

## Live Website
- **CloudFront URL (HTTPS):** https://dz006ow10k30v.cloudfront.net
- **Direct S3 URL:** Returns `AccessDenied` (as expected, bucket is private)

## What Was Set Up
| Setting | Value | Why |
| :--- | :--- | :--- |
| Two-step sign-in (MFA) | Enabled (WebAuthn + TOTP) | Protects the AWS account even if a password is stolen |
| Billing alert | My Zero-Spend Budget ($1.00) | Warns by email before any unexpected charge grows |
| S3 Bucket | `shubham-edvyro-site-2026` (Private) | Stores the static website files safely |
| Block all public access | On | Visitors should not open the S3 bucket directly |
| CloudFront CDN + OAC | Enabled (`E2XSO54WJIGMTT`) | Serves the site securely over HTTPS and caches it closer to visitors |

## Permission Policy Explained in Plain Words
I attached an S3 bucket policy generated for CloudFront Origin Access Control (OAC):
- **Who?** Only the AWS CloudFront service (`cloudfront.amazonaws.com`), not the public.
- **What?** Read-only access (`s3:GetObject`). It cannot edit, upload, or delete files.
- **Which files?** Only objects inside my `shubham-edvyro-site-2026` bucket.
- **When?** Only when the request comes from my specific CloudFront distribution (`AWS:SourceArn`).

## Cleanup Plan
After this task is reviewed, I will disable and delete the CloudFront distribution and empty/delete the S3 bucket so no resources remain active or incur future charges.
