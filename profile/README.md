# Apikee

Apikee is an API key platform for building and securing products across multiple runtimes.

<p>
  <img src="https://img.shields.io/badge/Open%20Source-5%20codebases-1677ff?style=for-the-badge" alt="5 codebases" />
  <img src="https://img.shields.io/badge/SDKs-4%20packages-1677ff?style=for-the-badge" alt="4 SDKs" />
  <img src="https://img.shields.io/badge/Docs-apikee.com%2Fdocs-1677ff?style=for-the-badge" alt="Docs" />
</p>

## What’s here

- [Apikee codebase](https://github.com/apikee-dev/apikee) | [docs](https://apikee.com/docs)
- [Node.js SDK](https://github.com/apikee-dev/node) | [npm](https://www.npmjs.com/package/apikee) | [contributing](https://github.com/apikee-dev/node/blob/main/CONTRIBUTING.md)
- [Python SDK](https://github.com/apikee-dev/python) | [PyPI](https://pypi.org/project/apikee/) | [contributing](https://github.com/apikee-dev/python/blob/main/CONTRIBUTING.md)
- [.NET SDK](https://github.com/apikee-dev/dotnet) | [NuGet](https://www.nuget.org/packages/Apikee/) | [contributing](https://github.com/apikee-dev/dotnet/blob/main/CONTRIBUTING.md)
- [Java SDK](https://github.com/apikee-dev/java) | [Maven Central](https://central.sonatype.com/artifact/dev.apikee/apikee-spring) | [contributing](https://github.com/apikee-dev/java/blob/main/CONTRIBUTING.md)
- [Apps and web dashboard](https://github.com/apikee-dev/platform) | [releases](https://github.com/apikee-dev/platform/releases) | [contributing](https://github.com/apikee-dev/platform/blob/main/CONTRIBUTING.md)
- [Documentation site](https://github.com/apikee-dev/docs) | [apikee.com/docs](https://apikee.com/docs) | [contributing](https://github.com/apikee-dev/docs/blob/main/CONTRIBUTING.md)

The other workspace projects support the broader Apikee product and infrastructure, but they are not open source.

## Quick Stats

<p align="left">
	<img src="https://img.shields.io/badge/core%20codebases-1-1677ff?style=for-the-badge" alt="1 core codebase" />
	<img src="https://img.shields.io/badge/public%20SDKs-4-1677ff?style=for-the-badge" alt="4 public SDKs" />
	<img src="https://img.shields.io/badge/private%20systems-4%2B-1677ff?style=for-the-badge" alt="private systems" />
</p>

- 1 core Apikee web codebase.
- 4 public SDKs: Node.js, Python, .NET, and Java.
- 1 architecture image showing the public platform and internal services.

## Architecture

New here? Start with the [20-minute Space Cantina tutorial](https://apikee.com/docs/learn/space-cantina), then read [how Apikee is built](https://apikee.com/docs/architecture), [where to host each part](https://apikee.com/docs/architecture/hosting) and [how it scales](https://apikee.com/docs/architecture/scaling).

![Apikee architecture diagram](architecture.png)

The short version: the SDKs create and verify keys locally, the Apikee runtime lives in Docker, and the surrounding private services handle licensing, authentication, email, storage, logging, and database work.

## Links

- [Apikee docs](https://apikee.com/docs) - product documentation, including OAuth and OpenID integrations.
- [Docker image source](https://hub.docker.com/r/usmhic/apikee) - the container definition for the Apikee runtime.
- [AI Premium License](https://apikee.com/billing/upgrade?plan=premium) - premium AI licensing and upgrade flow.

## Contributing

Want to help? Start here:

- [Apikee contribution guide](https://github.com/apikee-dev/apikee/blob/dev/CONTRIBUTING.md)
- [Node.js contribution guide](https://github.com/apikee-dev/node/blob/main/CONTRIBUTING.md)
- [Python contribution guide](https://github.com/apikee-dev/python/blob/main/CONTRIBUTING.md)
- [.NET contribution guide](https://github.com/apikee-dev/dotnet/blob/main/CONTRIBUTING.md)
- [Java contribution guide](https://github.com/apikee-dev/java/blob/main/CONTRIBUTING.md)

Keep changes focused, add tests when behavior changes, and match the style already used in the target package.
AI coding assistants are welcome: every repository has an `AGENTS.md` (also read by Claude Code through `CLAUDE.md`) with its commands, layout and rules.
Report vulnerabilities privately as described in the [security policy](https://github.com/apikee-dev/.github/blob/main/SECURITY.md), and follow the [code of conduct](https://github.com/apikee-dev/.github/blob/main/CODE_OF_CONDUCT.md).

## Contact

Questions, ideas, or collaboration: [oussama@apikee.com](mailto:oussama@apikee.com)