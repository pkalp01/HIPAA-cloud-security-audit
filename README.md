# AWS Healthcare Cloud Security Audit

A comprehensive HIPAA compliance security assessment of AWS cloud infrastructure for a healthcare organization, evaluating critical security controls and providing actionable remediation strategies.

## 🎯 Project Overview

This project demonstrates a thorough security audit of AWS CloudFormation infrastructure templates against HIPAA compliance requirements and CIS Benchmark controls. The assessment identifies security gaps, analyzes risks to Protected Health Information (PHI), and provides detailed remediation recommendations.

## 🔍 Scope of Assessment

### Infrastructure Components Analyzed
- **Amazon S3** - Storage bucket configurations and policies
- **Amazon RDS** - Database encryption and access controls
- **Amazon EFS** - File system encryption settings
- **AWS CloudTrail** - Logging and audit trail configurations
- **Amazon EC2** - Instance security and metadata service settings
- **AWS IAM** - Identity and access management policies
- **AWS KMS** - Key management and encryption controls

### Compliance Frameworks
- **HIPAA Security Rule** (45 CFR Parts 160, 162, and 164)
- **CIS Amazon Web Services Foundations Benchmark v4.0.1**

## 📊 Key Findings

**Compliance Status:** 1 out of 16 controls compliant

### Critical Vulnerabilities Identified

| Severity | Finding | Impact |
|----------|---------|--------|
| 🔴 Critical | S3 buckets publicly accessible | Direct PHI exposure risk |
| 🔴 Critical | RDS database publicly accessible | Unauthorized data access |
| 🔴 Critical | No encryption at rest (RDS, EFS, EBS) | Data breach vulnerability |
| 🟠 High | IAM policies grant full administrative privileges | Excessive permissions |
| 🟠 High | No secure transport enforcement (HTTPS) | Data interception risk |
| 🟠 High | CloudTrail logs unencrypted | Audit trail compromise |
| 🟡 Medium | Weak password policy (8 vs 14 char minimum) | Authentication weakness |
| 🟡 Medium | No password reuse prevention | Credential reuse risk |

## 🔐 CIS Benchmark Controls Evaluated

| Control | Description | Status |
|---------|-------------|--------|
| CIS 2.1.4 | S3 Block Public Access | ❌ Non-Compliant |
| CIS 2.1.5 | S3 Secure Transport (HTTPS) | ❌ Non-Compliant |
| CIS 2.2.1 | RDS Encryption at Rest | ❌ Non-Compliant |
| CIS 2.2.3 | RDS Public Accessibility | ❌ Non-Compliant |
| CIS 2.3.1 | EFS Encryption at Rest | ❌ Non-Compliant |
| CIS 3.5 | CloudTrail KMS Encryption | ❌ Non-Compliant |
| CIS 3.2 | CloudTrail Log Validation | ❌ Non-Compliant |
| CIS 5.1.1 | EC2 EBS Volume Encryption | ❌ Non-Compliant |
| CIS 5.7 | EC2 Metadata Service (IMDSv2) | ❌ Non-Compliant |
| CIS 1.16 | IAM Administrative Privileges | ❌ Non-Compliant |
| CIS 1.8/5.2 | IAM Password Length (14 chars) | ❌ Non-Compliant |
| CIS 1.9 | Password Reuse Prevention | ❌ Non-Compliant |
| CIS 1.18 | EC2 IAM Instance Profile | ✅ Compliant |
| CIS 3.6 | KMS Key Rotation | ❌ Non-Compliant |
| CIS 2.1.2 | S3 Versioning & MFA Delete | ❌ Non-Compliant |
| CIS 3.1 | CloudTrail Multi-Region Logging | ❌ Non-Compliant |

## 💡 Key Recommendations

### Immediate Actions Required

1. **Enable Encryption Everywhere**
   - Enable S3 bucket encryption with KMS CMK
   - Set `StorageEncrypted: true` for RDS instances
   - Enable EBS volume encryption for EC2 instances
   - Encrypt EFS file systems at rest

2. **Restrict Public Access**
   - Enable S3 Block Public Access (all settings to `true`)
   - Set RDS `PubliclyAccessible: false.`
   - Remove security group rules allowing `0.0.0.0/0` access
   - Move databases to private subnets

3. **Enforce Secure Transport**
   - Add S3 bucket policies denying non-HTTPS requests
   - Implement SSL/TLS for all data in transit

4. **Strengthen IAM Security**
   - Implement the principle of least privilege
   - Remove wildcard (`*`) permissions from IAM policies
   - Increase minimum password length to 14 characters
   - Enable password reuse prevention (remember 24 passwords)

5. **Enable Comprehensive Logging**
   - Enable CloudTrail in all regions
   - Enable log file validation
   - Encrypt CloudTrail logs with KMS CMK
   - Enable KMS key rotation

6. **Harden EC2 Security**
   - Enforce IMDSv2 only via MetadataOptions
   - Ensure all instances launch with IAM instance profiles

**Kalpesh Bharat Parmar**
- GitHub:(https://github.com/pkalp01/)
- LinkedIn: (https://www.linkedin.com/in/kaypiyt/)
