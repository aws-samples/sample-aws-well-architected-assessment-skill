# CloudTrail Service Checks

Reference: service-screener-v2 `services/cloudtrail/`

Modification notice: This guide adapts and extends upstream assessment guidance
for an agent-led workflow. See [third-party notices](../../THIRD-PARTY-LICENSES)
for the source record and Apache 2.0 terms.

## Check: CT_001 — Trail Enabled
- **API**: `aws cloudtrail describe-trails` + `get-trail-status`
- **Pass**: At least one trail enabled and logging
- **Fail**: No trail or trail not logging
- **Severity**: 🔴 HIGH | **Pillar**: Security

## Check: CT_002 — Multi-Region Trail
- **API**: `aws cloudtrail describe-trails` and `get-trail-status`. Identify the trail's home Region, whether it is a multi-Region or organization trail, and whether logging is active. Inspect available delivery status for the destination in use.
- **Pass**: An actively logging multi-Region trail covers the account in the assessed partition, with no known delivery gap. An organization trail can satisfy the check when its coverage can be confirmed.
- **Fail**: Complete evidence shows no active multi-Region trail covering the account or shows a delivery failure affecting required coverage.
- **Not assessed**: Trail ownership, coverage or delivery cannot be verified from the authorized scope. Coverage in one AWS partition does not establish coverage in another.
- **Severity**: 🔴 HIGH | **Pillar**: Security

## Check: CT_003 — Log File Validation
- **API**: `aws cloudtrail describe-trails` → `.LogFileValidationEnabled`
- **Pass**: `LogFileValidationEnabled == true`
- **Fail**: `LogFileValidationEnabled == false`
- **Severity**: 🟡 MEDIUM | **Pillar**: Security

## Check: CT_004 — S3 Bucket Encryption
- **API**: Check S3 bucket used by trail for encryption
- **Pass**: Trail S3 bucket has SSE-KMS encryption
- **Fail**: No encryption or SSE-S3 only
- **Severity**: 🟡 MEDIUM | **Pillar**: Security

## Check: CT_005 — CloudWatch Logs Integration
- **API**: `aws cloudtrail describe-trails` → `.CloudWatchLogsLogGroupArn`
- **Pass**: CloudWatch Logs integration configured
- **Fail**: No CloudWatch Logs delivery
- **Severity**: 🟡 MEDIUM | **Pillar**: Operational Excellence, Security

## Check: CT_006 — Management Events
- **API**: `aws cloudtrail get-event-selectors`
- **Pass**: Standard or advanced event selectors on active trails collectively cover required read and write management events, including EC2 launches, IAM changes and applicable global-service events.
- **Fail**: Required events are excluded or no active trail captures them.
- **Not assessed**: Required coverage or selector access is incomplete. Confirm the event category for each API; management event coverage does not establish model invocation coverage. Use [SEC_001](../security-evidence.md#check-sec_001--security-alert-routing) for alert delivery.
- **Severity**: 🟡 MEDIUM | **Pillar**: Security

## Check: CT_007 — Data Events
- **API**: `aws cloudtrail get-event-selectors` → data event selectors
- **Pass**: Data events enabled for critical resources (S3, Lambda)
- **Fail**: No data events configured
- **Severity**: 🟢 IMPROVEMENT | **Pillar**: Security
