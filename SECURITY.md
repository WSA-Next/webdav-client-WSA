# Security Policy

## Scope

This policy covers the WebDAV FUSE client, native `webdavfs` binary, launcher, WSA boot-time reconciler, registry/host communication contract, build workflows, and release artifacts maintained in this repository.

## Reporting

Do not disclose vulnerabilities in public issues, pull requests, or discussions. Use GitHub's **Report a vulnerability** option in the Security tab, if enabled. If unavailable, contact maintainers privately through GitHub and request a secure reporting channel.

Include the affected version and architecture, WSA/Windows environment, impact, and minimal reproduction steps. Remove hostnames, IP addresses, credentials, private file paths, and user data from logs.

## High-Risk Areas

Please privately report path traversal, malformed WebDAV response handling, unsafe mount/unmount behavior, privilege boundary issues, shell injection, binary loading or update integrity failures, and unintended network exposure. Do not publish weaponized proof-of-concept code before coordinating disclosure.

## Response

Maintainers will acknowledge and assess reports as soon as practical and coordinate remediation and disclosure with the reporter. No fixed response-time guarantee is made.