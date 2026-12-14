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

- **Signed Commits:** Commits to the main branch must be signed
- **Code Review:** Changes go through a pull request (see the branch rules)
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

The `main` branch has these rules:

- Changes go through a pull request. No approving review is required, because
  the project has a single maintainer.
- Commits must have verified signatures.
- These checks must pass on a branch that is up to date with `main`:
  - `Analyze (javascript)`: CodeQL security analysis
  - `Lint Code Base`: code quality and style checks
  - `CI Tests Complete`: build and test across Node.js versions
- Code quality errors block merging.

Administrators can bypass these rules, including by pushing directly to
`main`, force pushing, or deleting the branch.

## Repository Security Features

The following GitHub security features are enabled:

- **Dependabot:** alerts and security update pull requests
- **Secret scanning:** with push protection
- **Private vulnerability reporting:** via GitHub Security Advisories
- **Immutable releases:** published release assets and tags cannot be changed
- **Tag rules:** version tags cannot be moved or deleted, with no bypass
- **Actions:** only selected actions, pinned to full commit SHAs
- **Actions token:** read-only by default, and cannot approve pull requests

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
- Signed commits
- npm provenance attestation for build transparency
- **Zero production dependencies** (no supply chain to audit)
- Security audit results from CI pipeline
