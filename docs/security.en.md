# Security design and threat model

English | [日本語](security.md)

## Assets

- Article confidentiality (`readScope`) and integrity (`writeScope`, history)
- Accounts (MFA, tokens)
- The platform: AWS resources, the deployment path, and everything else in the shared account

## Authentication

- **Cognito user pool**
  - MFA is mandatory. The methods are TOTP and passkeys (WebAuthn).
  - Passkeys require user verification (biometrics, device password or PIN) and then satisfy MFA on their own (`MULTI_FACTOR_WITH_USER_VERIFICATION`).
  - The relying party ID is the login host (`auth.<host>`), so a passkey can't be used on a look-alike domain (phishing resistance).
  - Users add passkeys themselves under Account in the web UI: they sign in again through managed login (the registration page needs Cognito's own session and otherwise bounces back with `result=invalid_session`), register on the managed-login page, and when they come back the app turns on passkey MFA for them (`AdminSetUserMFAPreference`). Cognito refuses this before a passkey exists, and unless another MFA method is enabled in the same request, so TOTP is enabled in that same call; it stays as the fallback.
  - Adding a passkey is audited and e-mailed, because it is how a stolen session would be turned into lasting access.
  - Sign-up is by invitation only.
  - Passwords need 12+ characters drawn from 4 character classes.
  - An e-mail change takes effect only after the new address is verified (`keepOriginal`).
  - Users cannot write their own attributes.
- **Managed login with PKCE**
  - Both the web and CLI clients are public clients.
  - The enabled auth flows are `ALLOW_USER_AUTH` (needed for choice-based sign-in with passkeys in managed login) and `ALLOW_REFRESH_TOKEN_AUTH`. SRP and the plain password flows are disabled.
  - `ALLOW_USER_AUTH` also lets scripts call Cognito's sign-in API (`InitiateAuth`) directly. That still needs MFA, and the resulting tokens carry the `aws.cognito.signin.user.admin` scope, which the MCPWiki API rejects; managed login never requests it.
  - Access tokens last 1 h. Refresh tokens last 12 h for the web client and 7 days for the CLI.
- **Token verification** happens in the Lambda (`src/backend/auth.ts`). It checks:
  - the RS256 signature against the JWKS
  - `iss`
  - `token_use=access`
  - `exp` / `iat`
  - that `client_id` is on the allowlist
- **Revocation:** a role change or disable writes `minIat = now + 1` both before and after the Cognito calls. Tokens issued earlier are rejected immediately.
- **Browser storage:** web tokens are kept in `sessionStorage`. lint forbids `localStorage`.

## Authorization

- All checks live in `src/shared/permissions.ts`, and tests cover the full permission matrix.
- **Articles you can't read are indistinguishable from missing ones:**
  - Requests for them return 404.
  - Search ranks only candidates you can read, so scores can't act as an oracle.
  - List cursors are AES-GCM encrypted.
  - An id collision returns a generic message and writes nothing to S3.
- Past revisions are also checked against the `readScope` they were written with.
- These operations require the web client token:
  - delete and restore
  - user administration
  - import
  - reindex
- Marking an article as reviewed requires write permission on it.
- **Permissions can only be widened from the web UI.** CLI, MCP and API tokens can only narrow them.
- **Bulk actions on articles** (mark as reviewed, change scopes) are limited to admins in the web UI. A request covers at most 100 articles; each article gets the normal checks, history entry and audit record, and the request as a whole is audited too (`bulk`).
- **Downloading every article** is limited to admins in the web UI. The ZIP is stored under an unguessable name in `exports/`, handed out as a presigned URL valid for 5 minutes and deleted by a lifecycle rule after one day. The Lambda only has Put and Get on `exports/*`, and each export is audited.
- **Input validation** happens in `src/shared/validate.ts`:
  - size limits
  - no C0, C1 or bidi control characters
  - reserved extension keys, and `__proto__` and similar keys at any depth, are rejected
  - every document is serialized and parsed back before it is stored, and must round-trip

## Attachments

| Threat | Mitigation |
|---|---|
| Unauthorized viewing | Attachments follow the article's `readScope`; attachments of unreadable articles return 404. No cookies are used: the SPA fetches a presigned URL (valid for 5 minutes) with its token and shows the file through a `blob:` URL. |
| XSS through script-bearing files (SVG, HTML) | Only PNG, JPEG, GIF, WebP and PDF are allowed. After upload, magic bytes are checked against the declared type and mismatches are discarded. The presigned upload stays usable until it expires, so downloads and MCP reads are pinned to the checked S3 version. Downloads have a fixed `Content-Type`, and PDFs are always served as `attachment`. |
| Oversized files / overwriting other objects | The presigned POST policy pins the key, the `Content-Type` and the declared size (up to 10 MB). There is a limit of 100 files per article, and write rate limits apply. |
| Hijacking someone else's upload | Only the user who started an upload can complete it. |
| Malicious file names | Paths, control characters, bidi characters and quotes are stripped from display names. The CLI never uses a server-provided name as a path. |
| Abuse through MCP | MCP cannot upload. It can read only images up to 3 MB. |
| Data loss | The Lambda's only delete permission is `DeleteObject` on `attachments/*`; it has no version-deletion permission, so deleted or rejected files remain recoverable from S3 object versions. |

## Web (XSS / clickjacking)

- **Rendering:** marked converts Markdown, DOMPurify sanitizes the result, and CSP restricts the page:
  - `script-src 'self'`
  - `img-src 'self' data:`
  - `object-src 'none'`
  - `frame-ancestors 'none'`
  - `base-uri 'none'`
- The DOM is built with `textContent` only, and lint forbids `innerHTML`.
- **Links and images** are classified by the origin the browser actually resolves, which defeats tricks such as `/\evil.com`.
- **External images** are blocked by the CSP, so they can't be used to track readers.
- **Security headers:** HSTS, `X-Content-Type-Options`, `X-Frame-Options: DENY`, `Referrer-Policy`, `Permissions-Policy` and COOP.

## Extensions

Extension bundles ([docs/extensions.en.md](extensions.en.md)) run in the wiki's origin. They can read the user's token and do anything the user (admins included) can do. Extensions are off by default.

- **Only approved versions run:** the browser runs a bundle only if it matches the SRI hash in `config.json`, which comes from this wiki's secret `MCPWIKI_EXTENSIONS`. A compromised extension pipeline that rewrites the bundle in its bucket gets nothing to run. CloudFront serves only the configured `script` file from the extension's bucket (other objects in the bucket are not reachable through the wiki's origin), with a `default-src 'none'; sandbox` CSP, so it cannot run as a page even if opened as HTML. A new version needs a deployment of this wiki (two approvals for prod).
- **Only endpoints are widened:** the CSP keeps `script-src 'self'`; `connect-src` gains the configured host names only. Values are validated at synthesis: paths, wildcards, IP addresses and CSP separators are rejected.
- **Bucket:** the extension's stack owns its bucket and grants read access to this wiki's distribution ARN only. CloudFront accepts GET and HEAD only.
- **Failure isolation:** an extension that fails to load, targets another contract version or throws does not stop the wiki.
- **Logs:** bucket domains and endpoints are masked / redacted in CI logs.
- **Removal:** delete the entry and redeploy; the templates return to what they were (checked by tests).

## MCP / LLM-specific threats

| Threat | Mitigation |
|---|---|
| Prompt injection in article content | Content is wrapped in a randomly named boundary tag in every response, so the body can't forge the end of the untrusted region. Server instructions say to treat content as data. |
| Injected permission widening | Only the web UI can widen permissions; this covers CLI tokens too, not just MCP. |
| Injected deletion | There is no delete tool, and the server rejects deletes from any non-web token. |
| LLM overwriting others' edits | Optimistic locking, S3 version history, `draft` as the default status for MCP-created articles, and `generated.by` provenance |
| Abuse / DoS | Per-user rate limits (MCP writes count as writes), bounded graph traversal, linear-time Markdown helpers (ReDoS-safe), reserved Lambda concurrency |
| DNS rebinding | `Origin` is validated on `/mcp`. |

## Infrastructure

- **S3:** public access is blocked, SSL is enforced and data is encrypted. The web bucket is reachable only through OAC, and the Lambda has no delete permission.
- **Direct execute-api access is blocked.** CloudFront adds an origin secret header that the Lambda verifies. The Lambda reads the secret from Secrets Manager at runtime, so it never appears in the function configuration.
- **Lambda:** the IAM role is least-privilege. Reserved concurrency (dev 20 / prod 100) keeps a flood from exhausting the shared account pool.
- **TLS and DNS:**
  - TLS 1.2 or higher
  - the ACM certificate renews automatically (DNS validation)
  - an alarm warns before the certificate expires
  - CAA records allow only Amazon to issue certificates
- **Detection and alerts** (SNS e-mail to the secret `MCPWIKI_ALARM_EMAIL`):
  - These actions are e-mailed with details as they happen: user invitations, role changes, disabling and re-enabling users, bulk permission changes, full exports, imports and site settings changes.
  - Cognito user administration that bypasses the app (console, CLI, `scripts/create-admin.sh`) is detected through the account's CloudTrail and EventBridge.
  - The error / 4xx spike alarms (scanning, brute force) go to the same address.
  - This covers the signs that the October 2026 advisories (JPCERT/CC and others) called easy to miss: unexpected accounts, accounts re-enabled after being disabled, and bulk data access.
- **When an advisory is published:** `node scripts/ioc-check.mjs` matches the request logs against published IP addresses and User-Agents, and lists the top 4xx sources, probed paths and recent security-relevant admin actions (see [docs/deploy.en.md](deploy.en.md#9-operations)).
- **Vulnerability reports:** `/.well-known/security.txt` (RFC 9116) points to GitHub's private reporting form.
- **Logs:**
  - Structured Lambda logs record the real client IP from a header set by a CloudFront Function, and the User-Agent (up to 200 characters). They never include tokens or request bodies.
  - Audit events are also written to the function log, so they can be searched together with the requests.
  - API, CloudFront and S3 access logs.
  - WAF logs, with `authorization` and `cookie` redacted.
  - The audit log is kept for 400 days.
  - The account's existing multi-region CloudTrail.
- **prod data:**
  - AWS Backup runs daily, keeps 35 days and uses a locked vault.
  - DynamoDB PITR.
  - Deletion protection and RETAIN on the data resources.

## dev / prod isolation (shared account)

The default CDK bootstrap is unsafe when dev and prod share one account. Its execution role has AdministratorAccess, and its deploy role can update or delete any stack. Taking over the dev pipeline would therefore mean taking over the whole account. MCPWiki prevents this as follows.

1. **A dev-only bootstrap** (qualifier `mwdev`, created by `scripts/bootstrap-dev.mjs`). Every bootstrap role carries the `MCPWikiDevBoundary` permissions boundary: deploy, publishing, lookup and execution.
2. **Every role created by a dev stack also carries the boundary.**
   - The stack's `permissionsBoundary` covers ordinary roles.
   - CDK-internal provider roles get it from a post-synth patch.
   - The boundary itself denies creating roles without it, so anything missed fails the deploy instead of weakening the boundary.
3. **What `MCPWikiDevBoundary` allows and denies** (`src/infra/guard-stack.ts`, deployed by an administrator):
   - Only the services this system uses are allowed. EC2, for example, is denied.
   - IAM changes and PassRole are allowed only for `MCPWiki-dev*` roles, and only when the boundary is attached. Removing the boundary is denied.
   - AssumeRole is allowed only for dev roles and `cdk-mwdev-*`. This blocks escalation through the default bootstrap roles, which trust the account root.
   - Resources that belong to other CloudFormation stacks, or that are tagged `mcpwiki:env=prod`, are denied.
   - prod data (S3, DynamoDB, Lambda, SSM, logs, Backup) and the default CDK asset bucket are also denied by name.
   - CloudFront functions and policies cannot be tagged, so the tag denies above never match them. Function changes are allowed only for dev's names (`*MCPWikidev*`), and in-place updates of policies (response headers, cache, OAC, ...) are denied outright. The wiki puts a content hash into the logical id of its response headers policies, so a change is a replacement (create + delete; CloudFormation updates a merely renamed policy in place); CloudFront refuses to delete a policy still attached to prod's distribution.
   - Route 53 changes are allowed only for the dev host and names under it. This protects the other sites that share the hosted zone.
4. **GitHub OIDC trust:**
   - The dev role requires `environment:dev` and `ref:refs/heads/main`, and it can assume only `cdk-mwdev-*`.
   - The prod role requires `environment:prod` and `ref:refs/tags/v*`, plus approval from a GitHub reviewer.

Verified with the IAM policy simulator. A role under the boundary is denied when it tries to:

- update a prod stack
- assume a default bootstrap role
- create an IAM user
- attach a policy to an unrelated role
- read prod data
- touch resources owned by another stack
- change DNS records outside the dev host

Operations on dev's own resources are allowed. The CloudFront function and policy denies (added in the second 2026-10 review) are checked against the synthesized templates by `test/guard.test.ts`; verify them on the deployed boundary with the IAM policy simulator as well.

**Residual risk:** resources that weren't created by CloudFormation and that match no naming or tag rule (for example, resources created by hand) aren't covered by the deny statements. Use separate accounts for complete isolation.

## Compromised dependencies (supply chain)

The threat is a public package that gets compromised and ships malicious code. No tool can detect this reliably, so several layers each lower the likelihood or the impact:

| Layer | Mechanism |
|---|---|
| Don't adopt new releases immediately | A Dependabot cooldown of 7 days (14 for majors). CI also rejects any version published less than 7 days ago (`scripts/supply-chain/review-lockfile.mjs`). |
| Detect suspicious signals | On every dependency PR, the npm registry is queried for each new version. **Blocked:** new install scripts, dropped provenance (signed build attestation), non-registry sources, integrity hashes other than sha512. **Warned:** a different publisher, newly introduced transitive packages. `npm audit signatures` also verifies registry signatures. |
| Known malicious packages | OSV-Scanner, which includes the OpenSSF malicious-packages feed, runs on every PR and weekly, so merged dependencies keep being re-checked. Exceptions live in `osv-scanner.toml`, each with a reason and an expiry (`effectiveUntil`). When an exception expires, the check fails again. |
| Humans read runtime dependency changes | When a dependency shipped to the browser changes (`marked` / `DOMPurify`), its source diff against the previous version is saved as an artifact, and the PR is blocked until the `runtime-deps-reviewed` label is added. |
| Infrastructure impact | Base and PR are both synthesized and compared. If a dependency-only PR changes IAM, policies, CloudFront, Cognito and similar resources, it is blocked until the `infra-diff-reviewed` label is added. Prod releases show the diff against the previous tag before approval (`scripts/supply-chain/template-diff.mjs`). |
| Privilege separation | Jobs that execute dependency code (tests, build, synth, the checks above) have no credentials. The AWS-credentialed deploy job installs only the `aws-cdk` CLI from `tools/deploy` (one package, no dependencies) with `--ignore-scripts`, and deploys the pre-synthesized assembly. lint enforces this. |

Labels record that a human reviewed the finding. `supply-chain-reviewed` accepts registry-metadata findings.

The initial backfill found 12 packages published less than 7 days earlier. They were replaced with older versions using `npm install --before`.

**Residual risk:**
- A compromise that stays unnoticed for more than 7 days may not be detected.
- Malicious changes by a legitimate publisher may not be detected.
- The container image used inside the OSV-Scanner action is referenced by tag, not by digest.

## CI/CD and continuous security review

| Layer | Mechanism |
|---|---|
| Code | CodeQL (security-extended; only the two file↔HTTP rules that describe the CLI's intended behavior are excluded, with reasons, in `.github/codeql/codeql-config.yml`, and a single reviewed finding — starting a `.cmd` editor on Windows — is accepted by rule + file + finding fingerprint, with a reason, in the gate in `codeql.yml`. Reviewed findings are still printed as notices on every run, so a stale exception is visible); custom lint for XSS sinks, token storage, the dependency allowlist, no deletion via MCP/CLI, no secrets in logs, no literal bidi control characters in code (Trojan Source), and no `EmailSubscription` (it builds ids from e-mail addresses); security regression tests (`test/security.test.ts`) |
| Dependencies | `npm audit` (runtime), `npm audit signatures`, Dependency Review (PRs), Dependabot (npm and Actions) |
| Secrets | gitleaks over the full history; GitHub secret scanning with push protection |
| IaC | cdk-nag AwsSolutions (every acknowledgement has a reason); checkov on the synthesized templates (every skip in `.checkov.yaml` has a reason) |
| Pipeline | zizmor; lint requiring SHA-pinned actions, explicit `permissions`, `id-token` only in deploy jobs, and no `pull_request_target`; OpenSSF Scorecard |
| Runtime | Post-deploy smoke tests (headers, authentication, redirects); weekly OWASP ZAP baseline against dev; optional AI security review on PRs |
| Public-repository hygiene | Logs, job summaries and artifacts of a public repository are readable by anyone. Environment-specific values (account id, hosted zone, host names, user pool ids and similar) are masked and redacted (`scripts/ci/mask.sh`, `scripts/ci/redact.mjs`). The synthesized assembly is encrypted and integrity-protected (encrypt-then-MAC) with an environment secret (`scripts/ci/seal.sh`). lint enforces both. The alarm address (`MCPWIKI_ALARM_EMAIL`) is masked as written and with punctuation dropped, and public output has every e-mail address redacted. CI synthesizes with a probe address and checks that it appears nowhere but the subscription endpoint: not in logical ids, construct paths, the manifest or anywhere else (`scripts/ci/check-email-exposure.mjs`). |
| Deployment | Build and synth run without credentials. Only the deploy job uses OIDC, with `--ignore-scripts`, no cache, and the pre-synthesized assembly. |

## 2026-10 security review: status

| Severity | Finding | Status |
|---|---|---|
| High | The dev CI role could control the whole account through the CDK bootstrap roles | Fixed (dev / prod isolation) |
| High | Supply chain: tag-pinned actions, install scripts, workflow-wide id-token | Fixed |
| Medium | ReDoS in the Markdown helpers | Fixed (linear patterns, input caps) |
| Medium | Frontmatter that doesn't round-trip could break an article | Fixed (validation, pre-store round-trip check, tolerant reader) |
| Medium | Permissions could be widened with a CLI token | Fixed (non-web channels can only narrow) |
| Medium | Search acted as an oracle for unreadable content | Fixed |
| Medium | CI deploys dropped alarm subscriptions; logging gaps; plaintext secret in env; shared concurrency pool | Fixed |
| Low | Revision scope, id collisions, boundary spoofing, revocation race, verify rights, MCP write limits, cursors, reindex, link classification, attribute writes, external images, backups, CAA and others | Fixed |
| Medium | No way to notice signs of compromise such as unexpected accounts, re-enabled accounts or bulk data access (review after the October 2026 advisories by JPCERT/CC and others) | Fixed: notifications for security-relevant actions and for Cognito administration outside the app, User-Agent logging, `scripts/ioc-check.mjs`. None of the published IPs appeared in the logs since launch. |
| Medium | TOTP was the only MFA method, which a look-alike login page can phish | Fixed: passkeys, with user verification required, satisfy MFA |
| Medium | The alarm address appeared, with punctuation dropped, in a public dev deploy log. CDK's `EmailSubscription` builds the logical id from the address, and GitHub masks only the literal value. | Fixed: the run's logs were deleted, ids are fixed, lint and a CI check prevent a repeat, and the punctuation-free form is masked too. prod was not affected. |
| Low | Test code contained literal bidi control characters | Fixed: replaced with escapes; lint rejects them |
| Medium | The dev boundary did not cover CloudFront functions and policies (they cannot be tagged), so dev could rewrite prod's viewer-request functions and security headers | Fixed: functions limited to dev's names, policy updates denied, headers policies replaced by content hash |
| Medium | Any object in an extension's bucket was served from the wiki's origin and could run scripts without the SRI check | Fixed: only the configured `script` is served, with a sandbox CSP |
| Low | Re-using an attachment's presigned upload could replace the bytes after the type check | Fixed: reads are pinned to the checked version |
| Low (accepted) | Some WAF body rules stay in count mode | Article bodies legitimately contain HTML and code samples. Mitigated by sanitized rendering and the CSP. |

## Known limitations

- Cognito Plus (threat protection) is not used, for cost reasons.
- dev has no WAF, for cost reasons. Throttling, reserved concurrency and per-user rate limits partly make up for it.
- Rotating the origin secret is manual: update the value, then redeploy. Expect a few 403s during the cutover.
- Password + TOTP sign-in stays available for situations where a passkey can't be used. TOTP can be phished, so consider removing it once everyone uses passkeys.
- MCPWiki can't list a user's registered passkeys: that needs a token with the `aws.cognito.signin.user.admin` scope, which the API rejects. Registering again on a device that already has a passkey makes the login page say "Passkey is not supported".
- Detecting Cognito administration outside the app relies on the account's multi-region CloudTrail. It covers user-level administration only; user pool configuration changes, which CloudFormation deploys also make, are not reported.
