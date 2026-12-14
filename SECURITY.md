# Security Policy

## Supported Versions

The following versions of js2uri are currently supported with security
updates:

| Version | Supported          |
| ------- | ------------------ |
| 1.19.x  | :white_check_mark: |

## Reporting a Vulnerability

**For security vulnerabilities, please use private disclosure:**

1. **Preferred:** Report via [GitHub Security Advisories](https://github.com/mobilemind/js2uri/security/advisories/new)
   - Enables confidential, coordinated disclosure
   - Reporter receives recognition for discovery
   - Allows collaborative fix development before public announcement

2. **Alternative:** If you cannot use GitHub Security Advisories, create a
private issue or contact the maintainer directly (see package.json for contact
info)

**Please do not report security vulnerabilities via public GitHub issues** as
this may put users at risk before a fix is available.

### What to Include

When reporting a vulnerability, please include:

- Description of the vulnerability
- Steps to reproduce
- Potential impact
- Suggested fix (if you have one)

### Response Timeline

- **Initial Response:** Within 48 hours
- **Status Update:** Within 7 days
- **Fix Timeline:** Typically within 30 days for high/critical severity issues

## Maintainer Security Practices

### Access & Publishing

- **2FA Required:** All package maintainers must enable two-factor
  authentication on their npm accounts
- **Automated Publishing:** Packages are published from GitHub Actions using
  OIDC trusted publishing
  - Publishing triggered via GitHub Releases (on: release)
  - Uses OpenID Connect (OIDC) authentication - no long-lived tokens required
  - Provenance attestation provides cryptographic proof of build origin
  - Published packages can be verified at: `npm view js2uri@<version> --json`
  - **Zero Dependencies:** No supply chain to audit - eliminates transitive
    dependency vulnerabilities

### Releases

Published releases are immutable, and version tags cannot be moved or deleted.
To correct a bad release, publish a new patch version.

### Code Integrity

- **Signed Commits:** All commits to the main branch must be GPG signed
- **Code Review:** All changes require review and approval before merging (via CODEOWNERS)
- **Dependencies:** Zero production dependencies eliminate dependency
  vulnerabilities
- **Dependency Monitoring:** Dependabot monitors for future dependency issues
- **Lockfile Protection:** `npm ci` validates package-lock.json integrity
  (fails if corrupted or mismatched)

### Supply Chain Hardening

- **Lifecycle Scripts Disabled:** `.npmrc` configured with `ignore-scripts=true`
  to block malicious postinstall/preinstall scripts from dependencies
- **Engine Enforcement:** `engine-strict=true` ensures consistent Node.js
  versions across environments
- **Registry Security:** HTTPS registry enforced via `.npmrc`, no fallback to
  insecure HTTP

## Branch Protection Rules

The main branch has the following protections enabled:

### Required Checks

- **Pull Request Reviews:** One CODEOWNERS approval required
- **Dismiss Stale Reviews:** Approvals dismissed on new commits
- **Status Checks Must Pass:**
  - CodeQL security analysis
  - Node.js 22.x build
  - Code linting

### Commit Requirements

- **GPG-Signed Commits:** Mandatory for all commits
- **Linear History:** Merge commits prevented to maintain clean history

### Branch Restrictions

- **Admin Enforcement:** Branch protection rules apply equally to admins
- **Force Push Protection:** Force pushes disabled
- **Deletion Protection:** Branch deletions disabled

## Repository Security Features

The following GitHub security features are enabled:

- **Vulnerability Alerts:** Dependabot alerts for known vulnerabilities
- **Automated Security Updates:** Dependabot automatically creates PRs for
  security fixes
- **Secret Scanning:** Detects exposed credentials and tokens
- **Push Protection:** Blocks commits containing secrets
- **Private Vulnerability Reporting:** Via GitHub Security Advisories

### Workflow Permissions

- **Least Privilege:** CI workflows use minimal permissions (read)
- **Scoped Publishing:** Publish workflow only grants `contents: write` and
  `id-token: write`
- **Repository Restriction:** Publishing only runs from `mobilemind/js2uri`,
  preventing fork-based attacks

## Verification

Users and consumers can verify the integrity of published packages:

```bash
# View provenance attestation and verify zero dependencies
npm view js2uri@<version> --json

# Verify zero production dependencies
npm view js2uri@<version> dependencies
```

Each release includes:
- GPG-signed commits and tags
- npm provenance attestation for build transparency
- **Zero production dependencies** (no supply chain to audit)
- Security audit results from CI pipeline
