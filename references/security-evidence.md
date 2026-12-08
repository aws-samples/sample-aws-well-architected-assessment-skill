# Cross-service security checks

Review these controls for in-scope workloads with the workload owner. Reuse
service findings as evidence. Confirm requirements, accounts, partition and
Regions before reading configuration. Verify support in each partition and
Region; use **not assessed** with the reason for unsupported or inaccessible
evidence. Use **not applicable** only when the workload or requirement does
not apply. Collect configuration and approved summaries; do not fetch raw
logs, workload payloads, secret values or backup contents.

## Check: SEC_001 — Security Alert Routing

- **Evidence**: Agree which signals require alerting, such as suspected credential abuse, unusual EC2 launches, unexpected IAM changes or audit logging changes. Use the CloudTrail and GuardDuty checks to establish signal coverage. Inspect existing EventBridge rules and targets (`list-rules`, `describe-rule`, `list-targets-by-rule`), or CloudWatch alarms (`describe-alarms`), including enabled state, filters, target scope and action state. For SNS targets, inspect subscription status locally without exposing endpoints. For centralized routing, confirm downstream ownership and ask for sanitized evidence of a recent successful delivery or exercise. Match the evidence to the signal and route under review.
- **Pass**: The required signals have enabled routes to an assigned responder, with recent delivery evidence.
- **Fail**: Evidence shows a required signal has no enabled route, a filter excludes its intended scope, delivery is broken, or no team is assigned to respond.
- **Not assessed**: A configured route exists but delivery or ownership is unverified, or relevant accounts, Regions or configuration cannot be inspected. Report configuration and verification separately. Do not generate an alert or a test event.
- **Severity**: 🔴 HIGH for critical signals; otherwise 🟡 MEDIUM | **Pillars**: Security, Operational Excellence

## Check: SEC_002 — Rapid Usage and Cost Anomaly Coverage

- **Evidence**: For AI and other workloads that can incur charges rapidly, inspect existing CloudWatch alarm configuration and an approved usage baseline. For Bedrock, verify the metric and dimensions cover the invocation endpoints, models, accounts and Regions actually used. For compute, assess the agreed launch or usage signal and link SEC_001 for its route. Separately inspect AWS Budgets (`describe-budgets`, `describe-notifications-for-budget`) and Cost Anomaly Detection (`get-anomaly-monitors`, `get-anomaly-subscriptions`) where supported and authorized. Collect only scope, thresholds and status; never collect prompt or response content or subscriber addresses.
- **Pass**: The required usage and cost signals have applicable coverage and thresholds; link the delivery assessment under SEC_001 without rescoring it.
- **Fail**: Evidence shows a required signal is missing, disabled, or excludes the workload. Cost alerts can lag and do not satisfy a near-real-time usage alert requirement.
- **Not assessed**: The baseline, billing coverage or thresholds cannot be verified. Multiple source IPs, a single usage spike or a billing anomaly alone do not establish unauthorized activity.
- **Severity**: 🟡 MEDIUM | **Pillars**: Security, Cost Optimization, Operational Excellence

## Check: SEC_003 — Production Boundary and Origin Access

- **Evidence**: Confirm the development/test and production ownership and allowed paths. Review approved account and network inventories, IAM role trust and caller authorization, and relevant routing and origin access policies. For public applications requiring edge protection, correlate CloudFront/WAF associations with origins, such as load balancers or APIs. Check whether an alternate DNS name, public address or API endpoint admits direct traffic around the required controls. Use configuration only; do not probe endpoints. For shared configuration or third-party credentials, accept a sanitized owner attestation and never request the values.
- **Pass**: Evidence supports the required isolation and only approved production access paths. Separate accounts are a useful control but do not establish isolation by themselves.
- **Fail**: Evidence shows a prohibited test-to-production access path, inappropriate sharing of production credentials, or a direct origin path that bypasses required edge controls.
- **Not assessed**: The origin or environment inventory, effective cross-account access, or credential separation cannot be verified. Report which boundary remains unknown.
- **Severity**: 🔴 HIGH | **Pillar**: Security

## Check: SEC_004 — Recovery After Administrative Compromise

- **Evidence**: For critical workloads, confirm recovery targets and whether production administrators can remove all required recovery copies. Review in-scope backup metadata, applicable vault access and lock configuration, and existing restore test or restore job summaries. For AWS Backup, use read-only operations such as `describe-backup-vault`, `get-backup-vault-access-policy` and `list-restore-jobs` as applicable. Check whether recent successful recovery evidence covers the required resources and objectives, including time and data loss. For on-premises or externally managed assets, use approved owner evidence and note the scope.
- **Pass**: The required recovery copies are isolated from the assessed administrative compromise scenario and a recent exercise demonstrates the required recovery objectives.
- **Fail**: Evidence shows required copies can all be deleted through the affected access, or a restore exercise failed the required objectives.
- **Not assessed**: Recovery objectives, isolation or restore evidence cannot be verified. Backup job success alone does not demonstrate recovery. Do not run a restore.
- **Severity**: 🔴 HIGH for critical workloads | **Pillars**: Security, Reliability

AWS references: [GuardDuty notifications](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_findings_eventbridge.html),
[Bedrock monitoring](https://docs.aws.amazon.com/bedrock/latest/userguide/monitoring.html),
[AWS Backup restore testing](https://docs.aws.amazon.com/aws-backup/latest/devguide/restore-testing.html).
