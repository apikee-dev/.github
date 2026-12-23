# Security policy

This policy covers every repository in the [apikee-dev](https://github.com/apikee-dev) organization:
the server, the web dashboard and native apps, the Node.js, Python, Java and .NET SDKs, and the
documentation site.

## Supported versions

Security fixes go into the latest release of each package and app. Older `-dev` pre-release
builds were for testing and are not supported. Please upgrade to the latest release before
reporting, if you can.

| Component | Supported |
| --- | --- |
| Latest minor release of each SDK (npm `apikee`, PyPI `apikee`, Maven `dev.apikee:apikee-spring` once published, NuGet `Apikee`) | Yes |
| Latest release of the server image and the apps | Yes |
| Older releases and `-dev` pre-releases | No |

## Reporting a vulnerability

Please do not open a public issue, discussion or pull request for a security problem.

1. Open a private report on the affected repository: **Security** tab → **Report a vulnerability**
   (GitHub private vulnerability reporting). The
   [security reporting page](https://apikee.com/docs/security/reporting) lists the repository for
   each component.
2. If the **Report a vulnerability** button is missing, open a public issue titled
   "Security contact request", with no details, and a maintainer will reach out to take the
   report privately.

Include what you can: the component and version, steps to reproduce, the impact you see, and any
proof of concept. Never include real API keys or secrets; use synthetic values.

## What happens next

We confirm that we received the report, investigate, and keep you updated until it is resolved.
Once a fix is released we publish a GitHub security advisory and credit you, unless you ask us not to.

## Scope

Before reporting, read the [security model](https://apikee.com/docs/security/overview). It describes
what local key verification guarantees and its known limits (for example, a key revoked on the
server is still accepted by services that verify keys fully offline until it expires). Behaviour
described there as a known limitation is not a vulnerability, but we welcome ideas to improve it.
