<div align="center">

# 🛡️ AWS Threat Detection with GuardDuty

### Cloud Threat Detection · IAM Credential Compromise · Incident Investigation · S3 Malware Protection

![AWS](https://img.shields.io/badge/AWS-GuardDuty-FF9900?logo=amazonaws&logoColor=white)
![Security](https://img.shields.io/badge/Security-Threat%20Detection-2563EB)
![IR](https://img.shields.io/badge/Incident%20Response-AWS-9333EA)
![Status](https://img.shields.io/badge/Lab-Completed-16A34A)

</div>

![Project cover](assets/project-cover.svg)

**Project outcome:** I deployed a controlled AWS security lab, investigated simulated EC2 instance-role credential compromise, and validated GuardDuty Malware Protection for S3 with a harmless EICAR test file. Both scenarios generated high-severity findings.

**Author:** Kelvin Westbrook II · **Region:** US West (N. California), `us-west-1` · **Completed:** December 2026

**Evidence:** [Architecture](architecture/aws-guardduty-architecture.svg) · [Screenshot index](screenshots/README.md)

> **Screenshot evidence:** 18 selected, redacted project screenshots are included inline below. Raw credentials, exploit payloads and live resource endpoints are excluded.

## Table of contents

- [Project overview](#project-overview)
- [Architecture](#architecture)
- [Results at a glance](#results-at-a-glance)
- [Implementation and evidence](#implementation-and-evidence)
- [Findings and incident response](#findings-and-incident-response)
- [Troubleshooting and lessons learned](#troubleshooting-and-lessons-learned)
- [Security improvements](#security-improvements)
- [Cleanup and cost management](#cleanup-and-cost-management)
- [Skills demonstrated](#skills-demonstrated)
- [References and attribution](#references-and-attribution)

## Project overview

I wanted to understand how a web application vulnerability can become a cloud identity incident, how GuardDuty surfaces suspicious AWS activity, and how an analyst investigates the evidence. I also wanted to validate a separate storage security control without introducing actual malware.

This guided NextWork lab uses OWASP Juice Shop, an intentionally vulnerable training application, and synthetic sensitive data. Testing was confined to my authorized, temporary lab.

## Architecture

![AWS lab architecture](architecture/aws-guardduty-architecture.svg)

| Component | Purpose |
| --- | --- |
| AWS CloudFormation | Infrastructure as Code deployment |
| CloudFront / Application Load Balancer | Application delivery and healthy-target routing |
| EC2 / Auto Scaling | Host Juice Shop |
| VPC / security groups / S3 gateway endpoint | Network boundaries and S3 connectivity |
| IAM instance role | Temporary workload credentials and bucket permissions |
| Amazon S3 | Synthetic sensitive data and EICAR test object |
| GuardDuty | Threat detection and finding investigation |
| EventBridge / Step Functions | Provisioned event-driven response workflow |
| CloudShell / AWS CLI | Controlled testing and troubleshooting |
| AWS Budgets | Cost monitoring |

## Results at a glance

| Observation | Result |
| --- | --- |
| CloudFormation resources listed | 27 |
| Load balancer target after troubleshooting | 1 healthy |
| Credential compromise scenario | HIGH severity |
| Observed API action | S3 GetObject |
| First seen to finding creation | Approximately 5 minutes, based on displayed timestamps |
| EICAR test upload | 1 file, 68 bytes, 100% successful |
| S3 malware finding | HIGH severity |
| S3 effective access / encryption | NOT_PUBLIC / AES256 |
| Budget | $1 monthly |
| Automated response | Workflow provisioned; execution not independently verified |

## Implementation and evidence

### 1. Prepare cost controls and IAM permissions

I configured a $1 monthly budget before deployment. Authorization failures revealed missing CloudFormation, S3 and Systems Manager permissions. I reviewed the error messages and adjusted the lab permissions. Some of the permissions used for troubleshooting were broader than production least privilege.

![Budget alert](screenshots/01-budget-alert.webp)

**Evidence:** Healthy budget status. A budget notification is not a spending cap.

![CloudFormation authorization error](screenshots/02-cloudformation-access-denied.webp)

![S3 template permission error](screenshots/03-s3-template-permission.webp)

![SSM parameter authorization error](screenshots/04-ssm-permission-denied.webp)

**Why it matters:** Deployment errors identify missing service permissions and dependencies.

### 2. Deploy the CloudFormation environment

An initial attempt failed with a GuardDuty subscription-related 403 response. After resolving account setup, I redeployed the environment.

![GuardDuty subscription error](screenshots/05-guardduty-subscription-error.webp)

![CloudFormation resources](screenshots/06-cloudformation-resources.webp)

![GuardDuty trial status](screenshots/07-guardduty-trial.webp)

**Evidence:** The stack resource list displays creation-complete statuses for the detector, CloudFront distribution, EventBridge resources and state machine. The usage screen confirms the displayed trial status.

### 3. Troubleshoot workload health and verify the web application

I investigated repeated EC2 replacements associated with load balancer health-check failures. I monitored Auto Scaling activity and eventually verified a healthy EC2 target and working Juice Shop application.

![Auto Scaling troubleshooting](screenshots/08-autoscaling-troubleshooting.webp)

![Healthy target](screenshots/09-healthy-target.webp)

![Juice Shop deployed](screenshots/10-juice-shop-deployed.webp)

**Why it matters:** Workload health and application availability must be established before evaluating security detections.

### 4. Simulate a cloud identity incident

In the authorized training environment I explored SQL injection and command injection risks, verified exposure of temporary workload credentials, and simulated unauthorized access to a synthetic S3 object. This demonstrated how an application weakness can affect cloud identity and data access, even when a bucket is not public.

I intentionally exclude credential values, tokens, exploit payloads, resource endpoints and procedural exploitation commands. The focus of this portfolio is defensive analysis.

**Evidence — credential exposure (redacted)**

![Redacted CloudShell evidence of temporary credential exposure](screenshots/17-credential-exposure-redacted.png)

The lab output shows successful retrieval of a credential response. All credential values and identifying connection details are withheld.

**Evidence — simulated S3 access (redacted)**

![Redacted CloudShell output confirming access to a synthetic S3 object](screenshots/18-s3-access-result-redacted.png)

The displayed synthetic file content confirms the simulated access result. The command history and bucket URI are withheld.

### 5. Investigate the GuardDuty credential finding

![High-severity credential finding](screenshots/11-credential-finding.webp)

![Finding API and actor details](screenshots/12-finding-api-action.webp)

| Finding attribute | Observed evidence |
| --- | --- |
| Finding type | `UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.InsideAWS` |
| Severity | HIGH |
| API | GetObject |
| Service | s3.amazonaws.com |
| Actor | Remote IP; unaffiliated AWS account |
| Identity | Temporary assumed-role credentials |
| Affected resource | S3 bucket |
| Region | us-west-1 |

GuardDuty identified use of instance-role credentials from a remote AWS account. I examined the severity, affected resource and API action. The controlled lab context explains this activity; it was not a real third-party breach.

### 6. Secret mission — validate Malware Protection for S3

The lab user initially lacked permission to create the required service role. I used elevated setup access to create the role and policy, selected the whole project bucket and object tagging, and then returned to the lab user.

![Malware Protection configuration](screenshots/13-malware-protection-role.webp)

I uploaded a 68-byte EICAR test file, a harmless standardized signature used to test malware detection.

![EICAR upload success](screenshots/14-eicar-upload.webp)

![High-severity malware finding](screenshots/15-malware-finding.webp)

![S3 object and bucket details](screenshots/16-malware-resource-details.webp)

**Evidence:** GuardDuty produced `Object:S3/MaliciousFile` with HIGH severity and identified the EICAR signature as a security risk (not a virus). The affected bucket displayed NOT_PUBLIC access and AES256 encryption. Detection was verified; automatic quarantine, deletion, or tag-based access enforcement was not demonstrated.

## Findings and incident response

| Scenario | Detection | Recommended response in a real incident |
| --- | --- | --- |
| Instance-role credential compromise | InstanceCredentialExfiltration.InsideAWS | Contain the workload, revoke affected sessions, review role permissions and audit API activity |
| S3 malware signature | Object:S3/MaliciousFile | Restrict object access, investigate provenance, preserve evidence and remove or quarantine safely |

The supplied CloudFormation template defines an EventBridge rule matching instance-credential-exfiltration findings. Its Step Functions target applies an IAM deny policy for sessions issued before the supplied finding timestamp. The workflow was provisioned, but the evidence does not establish a successful execution or a subsequent denied access attempt.

### Detection and response validation boundaries

| Stage | Verified in this lab | Proposed next step |
| --- | --- | --- |
| Infrastructure setup | Stack deployment and healthy target after troubleshooting | Validate required permissions and remove broad setup access |
| Identity incident | Synthetic object access and corresponding high-severity finding | Correlate API history and identity sessions; contain and revoke compromised credentials through approved procedures |
| Storage malware test | EICAR upload and high-severity malicious-file finding | Validate scan-status access policy or approved quarantine process |
| Event-driven response | Workflow provisioned by the supplied template | Verify execution, policy effects and recovery in a controlled test |

An EC2 workload role supplies temporary credentials for authorized application activity. Exposing those credentials can allow use of the role outside the intended workload context; the demonstrated impact here was access to synthetic data, not unrestricted access to AWS. A GuardDuty finding provides evidence of suspicious activity, not proof of every aspect of a compromise. An analyst would correlate the identity, API action, timestamp and affected resource with CloudTrail and workload logs. Detection generation is distinct from containment; automated remediation execution and quarantine were not verified.

## Troubleshooting and lessons learned

| Challenge | Investigation |
| --- | --- |
| CloudFormation ListStacks denied | Identified missing stack permissions |
| Template upload denied | Identified missing S3 permissions |
| SSM GetParameters denied | Identified the AMI parameter dependency |
| GuardDuty subscription error | Resolved account setup and redeployed |
| Repeated EC2 replacements | Investigated Auto Scaling and target health; verified healthy target |
| Malware service role creation denied | Used elevated setup access and returned to the ordinary lab user |

I learned to distinguish deployment failures, workload health issues and security findings. The lab reinforced the importance of least privilege, evidence-driven troubleshooting and separating administrative setup from analyst tasks.

## Security improvements

For a production environment I would prioritize parameterized queries, strict input validation, avoiding shell execution from untrusted input, IMDSv2, least-privilege roles, restrictive S3 access policies, centralized audit logging and explicit testing of automated remediation. If quarantine is required, I would enforce an appropriate scan-status access policy.

These are proposed improvements, not controls claimed to have been implemented.

## Cleanup and cost management

I removed the CloudFormation stack and template, deleted local and CloudShell lab files, disabled GuardDuty and S3 Malware Protection, and confirmed that the project S3 buckets, EC2 resources, load balancers, Auto Scaling groups, VPC and endpoint were gone.

The separately created malware service role and CloudFront distribution still need explicit final verification. I retained the $1 budget and checked my remaining credits. Delayed charges may still appear.

## Skills demonstrated

AWS cloud security · GuardDuty · SOC alert triage · IAM credential compromise investigation · S3 security · Malware detection validation · Incident response design · Infrastructure as Code · AWS CLI · CloudShell · Cloud infrastructure troubleshooting · Security documentation · Cost awareness

## Project reflection

The final hands-on session took approximately seven hours, with additional setup and troubleshooting in earlier sessions. The most rewarding outcomes were investigating a verified high-severity credential finding and validating the S3 malware detection control using EICAR.

## References and attribution

- [My NextWork project documentation — Threat Detection with GuardDuty](https://nextwork.ai/kelvin-wii/docs/d3694045-8dc9-5910-99bc-061c82f1bccd) — my completed project write-up.
- [NextWork — Threat Detection with GuardDuty](https://nextwork.ai/projects/d3694045-8dc9-5910-99bc-061c82f1bccd) — guided lab and supplied infrastructure template.
- [Amazon GuardDuty documentation](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html)
- [Malware Protection for S3](https://docs.aws.amazon.com/guardduty/latest/ug/malware-protection-s3.html)
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)
- [EICAR test file](https://www.eicar.org/download-anti-malware-testfile/)

This is an educational case study, not a production deployment or a real third-party compromise.
