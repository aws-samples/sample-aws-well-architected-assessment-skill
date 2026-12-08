# GuardDuty Service Checks

Reference: service-screener-v2 `services/guardduty/`

Modification notice: This guide adapts and extends upstream assessment guidance
for an agent-led workflow. See [third-party notices](../../THIRD-PARTY-LICENSES)
for the source record and Apache 2.0 terms.

## Check: GD_001 — Detector Enabled
- **API**: `aws guardduty list-detectors` + `get-detector`
- **Pass**: At least one detector enabled with `Status == "ENABLED"`
- **Fail**: No detector or detector disabled
- **Severity**: 🔴 HIGH | **Pillar**: Security

## Check: GD_002 — S3 Protection
- **API**: `aws guardduty get-detector` → `.DataSources.S3Logs.Status`
- **Pass**: `Status == "ENABLED"`
- **Fail**: S3 protection not enabled
- **Severity**: 🟡 MEDIUM | **Pillar**: Security

## Check: GD_003 — EKS Protection
- **API**: `aws guardduty get-detector` → `.Features` (EKS_AUDIT_LOGS)
- **Pass**: EKS audit log monitoring enabled
- **Fail**: EKS protection not enabled
- **Severity**: 🟡 MEDIUM | **Pillar**: Security

## Check: GD_004 — Malware Protection
- **API**: `aws guardduty get-detector` → `.Features` (EBS_MALWARE_PROTECTION)
- **Pass**: Malware protection enabled
- **Fail**: Malware protection not enabled
- **Severity**: 🟡 MEDIUM | **Pillar**: Security

## Check: GD_005 — Lambda Protection
- **API**: `aws guardduty get-detector` → `.Features` (LAMBDA_NETWORK_LOGS)
- **Pass**: Lambda network activity monitoring enabled
- **Fail**: Lambda protection not enabled
- **Severity**: 🟡 MEDIUM | **Pillar**: Security

## Check: GD_006 — RDS Protection
- **API**: `aws guardduty get-detector` → `.Features` (RDS_LOGIN_EVENTS)
- **Pass**: RDS login activity monitoring enabled
- **Fail**: RDS protection not enabled
- **Severity**: 🟡 MEDIUM | **Pillar**: Security

## Check: GD_007 — Unarchived Findings
- **API**: In each authorized, supported Region with an active detector, use `aws guardduty list-findings` with `service.archived=false` and numeric `severity >= 7`. Use `get-findings` only with local filtering to a finding reference, type, severity and update time; omit resource details and descriptions.
- **Pass**: No matching HIGH/CRITICAL findings in the complete reviewed scope. This is evidence about the detector's results, not proof that no compromise occurred.
- **Fail**: At least one matching HIGH/CRITICAL finding. Report it for triage without declaring compromise solely from the alert.
- **Not assessed**: Detector coverage, access or pagination is incomplete; link GD_001 if monitoring is missing.
- **Severity**: 🔴 HIGH | **Pillar**: Security

## Check: GD_008 — Finding Export
- **API**: `aws guardduty list-publishing-destinations` for the detector, followed by `describe-publishing-destination` with the detector and destination IDs when needed. Select only destination type and status.
- **Pass**: An applicable S3 destination is in `PUBLISHING` status.
- **Fail**: Where long-term export is required, complete evidence shows no destination or only failed or stopped exports.
- **Not assessed**: Destination inventory or access is incomplete, or a newly configured export has not reached a conclusive status. **Not applicable**: Long-term export is confirmed out of scope.
- **Severity**: 🟢 IMPROVEMENT | **Pillar**: Security, Operational Excellence
- **Note**: Export is retention evidence. Use [SEC_001](../security-evidence.md#check-sec_001--security-alert-routing) to assess notifications and ownership.
