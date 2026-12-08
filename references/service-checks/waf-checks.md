# WAF (WAFv2) Service Checks

Reference: AWS WAF best practices; complements CloudFront CF_003 (WAF association) with account-wide coverage.

Note: WAF must be assessed in two scopes:
- `CLOUDFRONT` scope (query in us-east-1) — protects CloudFront distributions.
- `REGIONAL` scope (query per region) — protects ALB, API Gateway, AppSync, Cognito.

## Check: WAF_001 — Public Endpoints Protected by WAF
- **API**: Query `aws wafv2 list-web-acls --scope CLOUDFRONT` in `us-east-1` and `--scope REGIONAL` separately per region. Use `aws cloudfront list-distributions` and `list-distributions-by-web-acl-id` for CloudFront; use `aws wafv2 list-resources-for-web-acl` for supported regional resources, together with a separate inventory of those resources.
- **Pass**: Each in-scope public endpoint requiring WAF is associated with a Web ACL.
- **Fail**: An in-scope public endpoint requiring WAF has no Web ACL association.
- **Not assessed**: The resource inventory, association lookup, or the workload's protection requirement is incomplete. WAF's regional association API does not list CloudFront distributions.
- **Severity**: 🟡 MEDIUM | **Pillar**: Security
- **Note**: For public WordPress/e-commerce/login endpoints, treat as 🔴 HIGH.

## Check: WAF_002 — AWS Managed Rule Groups
- **API**: `aws wafv2 get-web-acl` → `.Rules[].Statement.ManagedRuleGroupStatement`
- **Pass**: Uses AWS Managed Rules (e.g., CommonRuleSet, KnownBadInputs, SQLi)
- **Fail**: Web ACL has no managed rule groups (only custom/empty rules)
- **Severity**: 🟡 MEDIUM | **Pillar**: Security

## Check: WAF_003 — Rate-Based Rule
- **API**: `aws wafv2 get-web-acl`; inspect referenced customer rule groups with `get-rule-group` as needed. Evaluate scope-down statements, aggregation keys, priority, actions and overrides against the approved endpoint inventory.
- **Pass**: Each required endpoint has an enforced rate-based rule with appropriate scope and aggregation. A terminating allow before the rule, a Count override or scope that excludes the endpoint does not satisfy enforcement.
- **Fail**: A required path such as login or payment has no effective rate limit in the reviewed WAF configuration.
- **Not assessed**: Path scope, control requirement or rule behavior cannot be established. Do not send test traffic as part of the assessment.
- **Severity**: 🟡 MEDIUM | **Pillar**: Security, Reliability

## Check: WAF_004 — Logging Enabled
- **API**: `aws wafv2 get-logging-configuration --resource-arn <webacl-arn>`
- **Pass**: Logging configured to CloudWatch Logs / S3 / Firehose
- **Fail**: `WAFNonexistentItemException` (no logging)
- **Severity**: 🟡 MEDIUM | **Pillar**: Security, Operational Excellence

## Check: WAF_005 — Default Action
- **API**: `aws wafv2 get-web-acl`; examine default action, rule priority and effective actions after overrides. Use WAF_004 to report logging coverage separately.
- **Pass**: The default action and effective rules implement the documented model (for example, default Allow with enforcing block rules, or default Block with scoped allows).
- **Fail**: The observed configuration contradicts the intended model, such as default Allow with monitor-only rules where enforcement is required.
- **Not assessed**: Intended access or effective actions cannot be determined.
- **Severity**: 🟢 IMPROVEMENT | **Pillar**: Security
