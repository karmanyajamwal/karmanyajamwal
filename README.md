![Karmanya Jamwal — SOC Analyst](banner.svg)

During my SOC internship at **5Tattva**, I rebuilt a Windows privilege detection in DNIF. Daily alerts from that rule fell from **about 70 to 12** after deployment.

I’m based in India and looking for a full-time SOC Analyst role. [Connect on LinkedIn](https://www.linkedin.com/in/karmanya-jamwal-0a5743249/)

## Detection and investigation work

**SOC Analyst Intern · 5Tattva · January–December 2026**

- **Windows privileges** — I correlated Event ID 4673 with identity logs so analysts could see who invoked a privilege and which account changed in the same alert.
- **AWS identity** — I built and tested a CloudTrail rule that looks for discovery calls by the same identity after access key creation. This gives analysts more context than a key creation alert alone.
- **Incident handling** — I investigated alerts in DNIF HyperCloud and Wazuh, raised and tracked about 85 tickets, and included remediation recommendations in client escalations.

## Projects

### [AWS CloudTrail threat detection](https://github.com/karmanyajamwal/aws-cloudtrail-threat-detection)

A Python project that uses EventBridge and Lambda to collect CloudTrail events. The detector compares event times and root account activity within each batch to flag unusual events.

[Ingestion code](https://github.com/karmanyajamwal/aws-cloudtrail-threat-detection/blob/main/lambdas/lambda_ingest.py) · [Detection logic](https://github.com/karmanyajamwal/aws-cloudtrail-threat-detection/blob/main/lambdas/lambda_detect.py) · [Test results and known limits](https://github.com/karmanyajamwal/aws-cloudtrail-threat-detection/blob/main/tests/PHASE_3A.md)

### DNIF AI SOC Copilot · Private project

I built a Python tool that turns an analyst’s question into a DNIF query. The analyst can inspect the query and, with a connected SIEM, review the matching events.

> Show failed logins in the last hour.

```text
stream=AUTHENTICATION where Status='FAILED' | duration 1h | limit 500
```

## Background

B.Tech in Computer Science and Engineering (AI/ML & Robotics), DIT University, 2026. I’m preparing for CompTIA Security+ and have practised Splunk searches, alert review and dashboard navigation in labs.
