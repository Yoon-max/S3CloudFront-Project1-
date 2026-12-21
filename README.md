# Secure Global Static Website Hosting with Amazon S3 and CloudFront

![AWS](https://img.shields.io/badge/Cloud-AWS-orange)
![Amazon S3](https://img.shields.io/badge/Storage-Amazon%20S3-green)
![CloudFront](https://img.shields.io/badge/CDN-CloudFront-blue)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen)

## 1. Project Overview

This project demonstrates the deployment of a secure, globally accessible static website using Amazon S3 and Amazon CloudFront.

The solution uses a private Amazon S3 bucket to store website files and Amazon CloudFront to distribute content through its global edge network. Origin Access Control (OAC) secures communication between CloudFront and S3, preventing users from accessing the S3 origin directly.

Additionally, CloudFront geographic restrictions are configured to demonstrate how website access can be controlled based on the geographic location of visitors.

**Project goal:** Implement a secure and globally distributed static website hosting architecture using AWS managed services.

## 2. Project Objectives

- Deploy a static website using Amazon S3.
- Configure Amazon CloudFront for global content delivery.
- Secure the S3 origin using Origin Access Control (OAC).
- Prevent direct public access to S3 objects.
- Implement geographic restrictions to block access from Russia.
- Validate website availability and security configurations through testing.

## 3. Architecture

The solution follows a private S3 origin and CloudFront distribution architecture.

![AWS Static Website Architecture](architecture/aws-static-website-architecture.png)

### Request Flow

1. A visitor requests the website using the CloudFront distribution URL.
2. CloudFront evaluates the visitor's geographic location against the configured restrictions.
3. If the request is permitted, CloudFront retrieves the requested content from the S3 origin when necessary.
4. Origin Access Control signs requests from CloudFront to Amazon S3.
5. S3 validates the request against its bucket policy and returns the requested object.
6. CloudFront delivers the content to the visitor.

## 4. AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon S3 | Stores static website files |
| Amazon CloudFront | Provides global content delivery and caching |
| Origin Access Control (OAC) | Secures access between CloudFront and S3 |
| CloudFront Geographic Restrictions | Controls content access based on viewer location |

## 5. Implementation

### 5.1 Amazon S3 Configuration

- Created an S3 bucket to store the static website files.
- Uploaded `index.html`, `chatbot.html`, and `staff.html` to the bucket.
- Stored the website files in the repository's `website/` directory.
- Kept Block Public Access enabled.
- Configured the bucket policy to allow CloudFront to retrieve objects.

### 5.2 CloudFront Distribution

- Created a CloudFront distribution using the S3 regional REST endpoint as its origin.
- Configured `index.html` as the default root object.
- Configured HTTPS redirection for viewer requests.
- Enabled caching to improve content delivery performance.

### 5.3 Origin Access Control (OAC)

Configured OAC to secure communication between CloudFront and the S3 bucket.

- Selected S3 as the origin type.
- Enabled request signing using Signature Version 4.
- Attached the OAC to the CloudFront distribution's S3 origin.
- Updated the S3 bucket policy to allow read access from the authorized CloudFront distribution.

This configuration ensures that website content is served through CloudFront rather than being publicly accessible through S3 object URLs.

### 5.4 Geographic Restrictions

Configured CloudFront geographic restrictions using a blocklist.

- Selected Russia as the restricted country.
- Configured CloudFront to deny requests originating from the restricted location.
- Tested access from an allowed location and a blocked geographic location.

### 5.5 Website Pages

The static website contains the following pages:

| Page | Repository File | Purpose |
|---|---|---|
| Home | `website/index.html` | Main website landing page |
| Chatbot | `website/chatbot.html` | Website chatbot interface |
| Staff | `website/staff.html` | Staff-facing website page |

## 6. Security Implementation

The project incorporates several security controls:

| Security Control | Implementation |
|---|---|
| Private S3 origin | Block Public Access enabled |
| Origin protection | CloudFront Origin Access Control |
| Request authorization | Signed requests using SigV4 |
| Least-privilege access | Bucket policy scoped to the CloudFront distribution |
| Secure transport | HTTPS for viewer connections |
| Geographic access control | CloudFront geographic restrictions |

### Credential Review

The uploaded website files were scanned for embedded API keys and secrets. No hard-coded API keys or secret credentials were found.

Authentication tokens are read from browser storage and submitted at runtime through the application's API requests. These tokens are not embedded in the repository's source files and should be issued and managed by the backend authentication service.

## 7. Testing and Validation

The following tests are used to validate the implementation.

| Test Case | Expected Result |
|---|---|
| Access website through CloudFront from an allowed location | Website loads successfully |
| Access S3 objects directly | Access denied |
| Access CloudFront from Russia | HTTP 403 Forbidden |
| Load website assets through CloudFront | CSS, images and other assets load successfully |

### Testing Evidence

**Website accessibility through CloudFront**

![Website Test](screenshots/Successful%20access%20through%20cloudfront.png)

**S3 bucket configuration**

![S3 Configuration](screenshots/S3%20Contents.png)

**CloudFront distribution**

![CloudFront Distribution](screenshots/CloudFront%20Overview.png)

**Origin and CDN configuration**

![CDN Configuration](screenshots/CDN%20Config%20details.png)

**S3 bucket policy**

![Bucket Policy](screenshots/Bucket%20policy%20config.png)

**Geographic restriction configuration**

![Geo Restriction](screenshots/Deny%20list.png)

**Direct S3 access restriction**

![S3 Access Denied](screenshots/Denied%20direct%20s3%20access.png)

**Geographic restriction test**

![Geo Restriction Test](screenshots/Error%20restriction.png)

## 8. Challenges and Lessons Learned

During implementation, the project provided practical experience in:

- Understanding the difference between S3 website endpoints and S3 REST endpoints.
- Configuring CloudFront Origin Access Control and the corresponding S3 bucket policy.
- Troubleshooting S3 Access Denied errors.
- Understanding how CloudFront caching supports content delivery.
- Implementing and validating geographic restrictions.
- Understanding the importance of keeping storage origins private when using a CDN.

## 9. Potential Improvements

Future enhancements could include:

- Integrating AWS WAF for additional web application protection.
- Configuring a custom domain using Amazon Route 53.
- Managing HTTPS certificates through AWS Certificate Manager.
- Enabling CloudFront access logging and monitoring.
- Automating deployment using AWS CLI and CI/CD.
- Managing infrastructure through Terraform or AWS CloudFormation.

## 10. Repository Structure

```text
.
├── README.md
├── architecture/
│   └── aws-static-website-architecture.png
├── screenshots/
│   ├── Successful access through cloudfront.png
│   ├── S3 Contents.png
│   ├── CloudFront Overview.png
│   ├── CDN Config details.png
│   ├── Bucket policy config.png
│   ├── Deny list.png
│   ├── Denied direct s3 access.png
│   └── Error restriction.png
└── website/
    ├── index.html
    ├── chatbot.html
    └── staff.html
```

## 11. Deployment Considerations

This project was implemented using AWS Management Console configurations.

To reproduce the project, an AWS account with permissions to configure Amazon S3 and CloudFront is required.

**Cost note:** Amazon CloudFront and S3 usage may incur charges depending on traffic, storage and data transfer. Review AWS pricing and remove unused resources after testing.

---

## Author

**Gloria Kiptalam**

Interested in Cloud Computing, Cloud Networking and Cloud Security.

This project is part of my ongoing hands-on learning journey in AWS and cloud infrastructure.
