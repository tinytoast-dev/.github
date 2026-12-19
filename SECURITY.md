# Security Policy

## Reporting a Vulnerability

Please report security vulnerabilities privately to **security@tinytoast.dev**. Do not open public GitHub issues for undisclosed vulnerabilities. We acknowledge reports within 24 hours and coordinate remediation and disclosure.

## Two-Plane Zero-Trust Security Architecture

The `tinytoast-dev` GitHub App separates untrusted PR code execution from trusted contract verification:

1. **Minimal GitHub App Permissions:**
   - `Contents: Read-only` — reads `main` locked contracts and PR diffs; never pushes commits to your repository.
   - `Checks: Read & write` — publishes deterministic behavioral verification check runs.
   - `Pull requests: Read & write` — upserts the sticky `<!-- tinytoast-receipt -->` comment with a deterministic `SHA-256` audit digest.
2. **Out-of-Band Contract Vault:**
   - Contracts are evaluated against the locked `main` baseline rather than trusting unreviewed branch edits to `specs/**` or `.github/workflows/**`.
3. **Isolated Ephemeral Execution Sandboxes:**
   - Untrusted PR code executes inside short-lived, network-restricted sandboxes with zero access to repository secrets or persistent cross-tenant storage.
