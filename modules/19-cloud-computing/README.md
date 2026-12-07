# Module 19: Cloud Computing

**Course:** CYB410 Ethical Hacking II, ECPI University  
**Lab platform:** EC-Council CEH v13 iLabs  
**Completed:** October 2026

Scanned a container image for vulnerabilities. The Azure and AWS exercises could not be completed in the lab environment.

## What I did

| Lab | Task | Tools | Evidence |
|---|---|---|---|
| 1.1 | Azure reconnaissance | AADInternals | Blocked by lab |
| 2.1 | Exploit open S3 buckets | AWS CLI | Blocked by lab |
| 3.1 | Escalate IAM privileges through a misconfigured policy | AWS CLI | Not documented |
| 4.1 | Scan a Docker image for vulnerabilities | Trivy | Screenshot |

## Results

- Trivy found 402 vulnerabilities in the nginx:1.19.6 image (50 critical, 149 high), built on an unsupported Debian 10.8 base.
- Azure recon needed tenant admin approval and the S3 lab needed a billing link, so neither could run. I am listing them for completeness, not as completed work.

## Skills demonstrated

Container image scanning

## Defender's takeaway

Scan images in the build pipeline, rebuild on supported base images and block images with critical findings.

## Related write-ups

- [AWS security labs](https://github.com/DrBarber13/aws-security-labs)

## Screenshots

From my own lab sessions. Browser tabs, lab URLs and identifying details are cropped out.

<details>
<summary>Show 1 screenshot</summary>

**Lab 4.1:** Scan a Docker image for vulnerabilities

![Lab 4.1: Scan a Docker image for vulnerabilities](images/lab4-task1.webp)

</details>

[Back to all modules](../../README.md)
