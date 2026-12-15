# Security policy

This policy covers every repository in the [apikee-dev](https://github.com/apikee-dev) organization: the Apikee
server, the web dashboard and native apps, the Node.js, Python, Java and .NET SDKs, and the documentation.

## Supported versions

| Version | Supported |
| --- | --- |
| Latest stable release (`main`, image tag `:latest`) | Yes |
| Latest pre-release (`dev`, image tag `:dev`) | Yes, fixes land here first |
| Older releases | No. Upgrade to the latest stable release |

## Reporting a vulnerability

**Do not open a public issue, discussion or pull request for a vulnerability.**

1. Open the affected repository on GitHub, go to **Security → Report a vulnerability**, and submit a private
   report. Only maintainers can see it.
2. If that button is not available, email the contact address on the
   [Apikee organization profile](https://github.com/apikee-dev) with the subject "Security report" and a
   one-line summary. Leave out the details; we will reply with a private channel.

Please include:

- the repository, version or commit, and how it is deployed (self-hosted image, SDK version, app version);
- steps to reproduce, and what an attacker gains;
- whether you believe it is already being exploited.

**Never include real credentials** in a report: no API keys, signing secrets, tokens, passwords or customer data.
Use synthetic values that look like the real format. If you came across a real credential, tell us where you saw
it, not what it is.

## What happens next

We will confirm we received the report, work out its severity with you, and fix it on `dev` first. Once a
release with the fix is out, we publish a GitHub security advisory and credit you if you want to be named.
Please give us a reasonable chance to release a fix before you disclose publicly.

## Known limitations

Some weaknesses are already known and documented, with their status, in the server's
[security audit](https://github.com/apikee-dev/apikee/blob/dev/docs/security/AUDIT.md) and on the
[security model](https://apikee.com/docs/security/overview) page. Reports that add new impact to those items
are welcome.

## Good-faith research

We will not pursue action against research that follows this policy: test only against your own installation or
accounts, don't access or change other people's data, don't degrade service for others, and stop and report as
soon as you find a problem.
