# Security policy

## Supported versions

Only the latest release gets security fixes.

## Reporting a vulnerability

- Report it privately [on GitHub](https://github.com/ivenos/compwire/security/advisories/new).
- Don't open a public issue for it.
- Include the version and the steps to reproduce it.
- You get an answer within a week.

## Verifying a release

Each image has a signed record of the commit and workflow that built it. Check an image with [GitHub CLI](https://cli.github.com/):

```sh
gh attestation verify oci://ghcr.io/ivenos/compwire:<version> -R ivenos/compwire
```
