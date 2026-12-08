# IAM Service Checks

Reference: service-screener-v2 `services/iam/`

Modification notice: This guide adapts and extends upstream assessment guidance
for an agent-led workflow. See [third-party notices](../../THIRD-PARTY-LICENSES)
for the source record and Apache 2.0 terms.

## Check: IAM_001 — Root Account MFA
- **API**: `aws iam get-account-summary` → `.SummaryMap.AccountMFAEnabled`
- **Pass**: `AccountMFAEnabled == 1`
- **Fail**: `AccountMFAEnabled == 0`
- **Severity**: 🔴 HIGH | **Pillar**: Security

## Check: IAM_002 — Root Account Access Keys
- **API**: `aws iam get-account-summary` → `.SummaryMap.AccountAccessKeysPresent`
- **Pass**: `AccountAccessKeysPresent == 0`
- **Fail**: `AccountAccessKeysPresent > 0`
- **Severity**: 🔴 HIGH | **Pillar**: Security

## Check: IAM_003 — Password Policy Strength
- **API**: `aws iam get-account-password-policy`
- **Pass**: For this sample's baseline, `MinimumPasswordLength >= 14`, all four character requirements are true, `ExpirePasswords == true`, and `MaxPasswordAge` is between 1 and 90 days.
- **Fail**: An applicable account password policy does not meet the sample baseline, including absent or disabled expiry, or there is no custom policy.
- **Not assessed**: The policy cannot be read, or applicability to the organization’s identity arrangements is unknown. Confirm the organization's requirements; this sample baseline is not a universal AWS mandate.
- **Severity**: 🔴 HIGH | **Pillar**: Security

## Check: IAM_004 — User MFA Enabled
- **API**: `aws iam list-users` + `list-mfa-devices`
- **Pass**: All console users have MFA enabled
- **Fail**: Console users without MFA
- **Severity**: 🔴 HIGH | **Pillar**: Security

## Check: IAM_005 — Access Key Rotation
- **API**: `aws iam list-access-keys` per in-scope IAM user. Select status and creation date. Use a local opaque alias when correlating with IAM_006 or IAM_011; do not expose full key IDs in tool output or reports.
- **Pass**: All active keys in scope meet the sample's 90-day age threshold.
- **Fail**: An active key is older than 90 days. Age does not establish use, exposure or compromise.
- **Not assessed**: User/key enumeration or required metadata is incomplete. **Not applicable**: Complete inventory confirms no active keys for the identity.
- **Severity**: 🟡 MEDIUM | **Pillar**: Security

## Check: IAM_006 — Unused Credentials
- **API**: For active IAM user access keys, prefer `aws iam get-access-key-last-used`. Resolve and pass the key ID inside an approved local tool that does not expose arguments or raw responses; publish only the alias and necessary usage metadata. For other credentials or as a fallback, use `aws iam get-credential-report`; decode the existing CSV locally and inspect generation time and applicable last-used fields. Do not assume that a CSV key slot maps to a particular key ID without independent evidence.
- **Pass**: Applicable active credentials were used within 90 days, based on a sufficiently recent report.
- **Fail**: Reliable evidence shows an active credential has been idle for more than 90 days. If reliably reported as never used, evaluate against the credential's known age; do not treat a blank or ambiguous usage field as proof.
- **Not assessed**: No sufficiently reliable usage evidence for the credential. Never call `generate-credential-report`.
- **Severity**: 🟡 MEDIUM | **Pillar**: Security

## Check: IAM_007 — Overly Permissive Policies
- **API**: `aws iam list-policies` + `get-policy-version`
- **Pass**: Do not report an account-wide pass based on this limited pattern check.
- **Fail**: An inspected policy contains an unconditional full-administrator allow statement; review attachment and effective permissions.
- **Not assessed**: Effective permissions when inline policies, permission boundaries, SCPs, conditions, or other relevant policy types have not been assessed.
- **Severity**: 🔴 HIGH | **Pillar**: Security

## Check: IAM_008 — IAM Users vs Roles
- **API**: `aws iam list-users`
- **Pass**: Minimal IAM users; workloads use IAM roles
- **Fail**: Many IAM users with programmatic access
- **Severity**: 🟡 MEDIUM | **Pillar**: Security

## Check: IAM_009 — Support Role
- **API**: `aws iam list-entities-for-policy` (AWSSupportAccess)
- **Pass**: Support access role/user configured
- **Fail**: No entity with AWSSupportAccess
- **Severity**: 🟢 IMPROVEMENT | **Pillar**: Operational Excellence

## Check: IAM_010 — Access Analyzer
- **API**: `aws accessanalyzer list-analyzers`
- **Pass**: IAM Access Analyzer enabled
- **Fail**: No analyzer configured
- **Severity**: 🟡 MEDIUM | **Pillar**: Security

## Check: IAM_011 — High-Impact Long-Term Credentials
- **Evidence**: Correlate active key metadata from IAM_005/006 with the owning IAM user's inline and attached policies, group policies and applicable constraints. Assess permissions such as EC2 instance launches, Bedrock model invocation and IAM privilege changes, including reachable role assumptions when supported by evidence. Account for explicit denies, resource scope, conditions, permissions boundaries and applicable SCPs. Confirm workload ownership and necessity with its owner; do not infer either from IAM names.
- **Pass**: Evidence shows no active long-term credential with unnecessary high-impact access in the reviewed scope. Document confirmed exceptions and whether short-lived alternatives were evaluated.
- **Fail**: Evidence establishes unnecessary high-impact permissions on an active long-term credential. Prioritize verified idle keys and unowned keys for follow-up; missing ownership evidence alone does not prove access is unnecessary.
- **Not assessed**: Required permission or workload evidence is missing. Report verified observations separately from possible grants.
- **Not applicable**: Complete inventory confirms there are no active long-term IAM user keys in scope.
- **Severity**: 🔴 HIGH | **Pillar**: Security
- **Recommendation**: Use workload roles or suitable federation for short-lived credentials, including for external workloads where supported. Remove unused credentials after confirming ownership and dependencies; restrict any remaining exception. For hardcoded credentials or non-IAM tokens, accept only sanitized results from a separately authorized scan or customer review. Never search for or validate secret values as part of this assessment.
