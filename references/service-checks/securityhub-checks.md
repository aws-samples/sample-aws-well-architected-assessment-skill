# Security Hub Service Checks

Reference: AWS Foundational Security Best Practices; extends service-screener-v2 security posture coverage.

Modification notice: This guide extends upstream assessment guidance for an
agent-led workflow. See [third-party notices](../../THIRD-PARTY-LICENSES)
for the source record and Apache 2.0 terms.

Note: Security Hub is a Cloud Security Posture Management (CSPM) aggregation layer. These checks
assess whether the account has centralized, continuous security posture monitoring — a gap that a
one-time assessment cannot fill on its own.

## Check: SH_001 — Security Hub Enabled
- **API**: `aws securityhub describe-hub` (per region)
- **Pass**: Returns a Hub ARN (subscribed)
- **Fail**: `InvalidAccessException: Account ... is not subscribed to AWS Security Hub`
- **Severity**: 🟡 MEDIUM | **Pillar**: Security, Operational Excellence
- **Note**: For accounts with public-facing production workloads, treat as 🔴 HIGH.

## Check: SH_002 — Foundational Security Best Practices Standard
- **API**: `aws securityhub get-enabled-standards` → `.StandardsSubscriptions[].StandardsArn`
- **Pass**: AWS Foundational Security Best Practices (FSBP) standard subscribed
- **Fail**: FSBP not enabled
- **Severity**: 🟡 MEDIUM | **Pillar**: Security

## Check: SH_003 — CIS AWS Benchmark Standard
- **API**: `aws securityhub get-enabled-standards` → `.StandardsSubscriptions[].StandardsArn`
- **Pass**: CIS AWS Foundations Benchmark subscribed
- **Fail**: CIS benchmark not enabled
- **Severity**: 🟡 MEDIUM | **Pillar**: Security
- **Note**: Match either ARN form. CIS v1.2.0 uses
  `arn:aws:securityhub:::ruleset/cis-aws-foundations-benchmark/v/1.2.0`;
  later versions use `arn:<partition>:securityhub:<region>::standards/cis-aws-foundations-benchmark/v/<version>`.
  Any subscribed version passes; recommend the latest version supported in the
  partition when an older one is in use. FSBP and CIS together form the
  baseline posture monitoring set; treat a missing CIS subscription as the same
  severity as a missing FSBP subscription (SH_002).

## Check: SH_004 — Finding Integrations (GuardDuty / Inspector / Access Analyzer)
- **API**: `aws securityhub list-enabled-products-for-import`
- **Pass**: GuardDuty (and where used, Inspector, IAM Access Analyzer, Macie) findings imported
- **Fail**: Enabled detectors/analyzers exist but are not integrated into Security Hub
- **Severity**: 🟡 MEDIUM | **Pillar**: Security, Operational Excellence

## Check: SH_005 — Cross-Region Finding Aggregation
- **API**: `aws securityhub list-finding-aggregators` + `get-finding-aggregator`
- **Pass**: A finding aggregator is configured to consolidate findings across regions
- **Fail**: No aggregator; findings siloed per region
- **Severity**: 🟢 IMPROVEMENT | **Pillar**: Operational Excellence

## Check: SH_006 — Unresolved Critical/High Findings
- **API**: `aws securityhub get-findings` filtered on `SeverityLabel = CRITICAL/HIGH` and `RecordState = ACTIVE`
- **Pass**: No unresolved CRITICAL/HIGH findings
- **Fail**: Active CRITICAL/HIGH findings present
- **Severity**: 🔴 HIGH | **Pillar**: Security
- **Note**: Only applicable when SH_001 passes.

## Check: SH_007 — AI Security Best Practices Standard
- **API**: `aws securityhub get-enabled-standards` → `.StandardsSubscriptions[].StandardsArn`;
  `aws securityhub describe-standards` to confirm availability in the region
- **Applicability**: Only when the account runs AI workloads in scope, for
  example Amazon Bedrock (including Agents, Knowledge Bases, Guardrails),
  Amazon SageMaker (notebooks, endpoints, domains), or Amazon Q. Use the
  resource discovery results and the workload owner's confirmation; do not
  infer AI usage from a service being merely available.
- **Pass**: `arn:<partition>:securityhub:<region>::standards/ai-security-best-practices/v/1.0.0`
  is subscribed in each region where in-scope AI resources are deployed
- **Fail**: In-scope AI resources exist in a region and the standard is not
  subscribed there
- **Not applicable**: No in-scope AI resources in the region
- **Not assessed**: `describe-standards` does not list the standard in the
  region or partition, or AI resource inventory could not be completed
- **Severity**: 🟡 MEDIUM | **Pillar**: Security
- **Note**: The standard evaluates deployed AI resources for network
  isolation, encryption at rest and in transit, VPC placement, KMS key usage
  and private registry requirements. It complements FSBP (SH_002); FSBP alone
  does not cover these AI-specific controls. Standards are enabled per
  region: a subscription in one region does not cover AI resources in another.
  Reference: https://docs.aws.amazon.com/securityhub/latest/userguide/standards-ai-security.html
