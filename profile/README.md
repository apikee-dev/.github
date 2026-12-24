# Apikee

**API key management and developer SDKs.** Create, verify and rotate API keys in your own
service, with SDKs for Node.js, Python, Java and .NET, a web dashboard and native apps.

Every repository in this organization is open source under the [MIT licence](https://github.com/apikee-dev/node/blob/main/LICENSE).

<p>
  <img src="https://img.shields.io/badge/open%20source-MIT-1677ff?style=for-the-badge" alt="Open source, MIT licence" />
  <img src="https://img.shields.io/badge/SDKs-Node%20%C2%B7%20Python%20%C2%B7%20Java%20%C2%B7%20.NET-1677ff?style=for-the-badge" alt="SDKs for Node.js, Python, Java and .NET" />
  <img src="https://img.shields.io/badge/docs-apikee.com%2Fdocs-1677ff?style=for-the-badge" alt="Docs at apikee.com/docs" />
</p>

**[Documentation](https://apikee.com/docs)** · **[Quickstart](https://apikee.com/docs/getting-started/quickstart)** · **[Tutorial](https://apikee.com/docs/learn/space-cantina)** · **[Examples](https://apikee.com/docs/examples)** · **[Architecture](https://apikee.com/docs/architecture)** · **[Security](https://github.com/apikee-dev/.github/blob/main/SECURITY.md)**

## How it works

1. **Your service issues a key** with the SDK: a signed key that carries the tenant, scopes, expiry
   and environment.
2. **The SDK verifies each request locally**, with no network call: the key's signature and claims
   are checked against your secret. Several active secrets let you rotate without downtime.
3. **Your handlers read the claims** (tenant, scopes) and make authorization decisions.
4. **Optional server mode** connects the SDK to a self-hosted Apikee instance for server-side
   validation, policies, the dashboard and analytics.

Read [API keys](https://apikee.com/docs/concepts/keys) for what a key contains, and the
[security model](https://apikee.com/docs/security/overview) for what local verification guarantees
and its known limits.

## Get started

Generate a secret, install the SDK for your stack, and protect a route:

```bash
export APIKEE_SECRET=$(openssl rand -hex 32)
```

| Stack | Install | Frameworks | Guide |
| --- | --- | --- | --- |
| Node.js 22+ | `npm install apikee` | Express, Fastify, Hono | [Node.js SDK](https://apikee.com/docs/sdks/node) |
| Python | `pip install apikee` | FastAPI, Flask, Starlette | [Python SDK](https://apikee.com/docs/sdks/python) |
| Java | Build from source (not on Maven Central yet) | Spring Boot auto-configuration | [Java SDK](https://apikee.com/docs/sdks/java) |
| .NET 10 | `dotnet add package Apikee` | ASP.NET Core, Swashbuckle | [.NET SDK](https://apikee.com/docs/sdks/dotnet) |

The Node.js and Python SDKs read `APIKEE_SECRET` directly; in Java you map it under `apikee.secrets`
in `application.yml`, and .NET reads it as `Apikee__Secret`. Each SDK also adds the key scheme to Swagger or OpenAPI, so every protected route shows a lock. The
[quickstart](https://apikee.com/docs/getting-started/quickstart) shows the same flow in all four
languages.

## Repositories

| Repository | What it is | Get it |
| --- | --- | --- |
| [node](https://github.com/apikee-dev/node) | Node.js SDK for Express, Fastify and Hono, plus the `apikee scan` secret scanner | [npm](https://www.npmjs.com/package/apikee) |
| [python](https://github.com/apikee-dev/python) | Python SDK for FastAPI, Flask and Starlette | [PyPI](https://pypi.org/project/apikee/) |
| [java](https://github.com/apikee-dev/java) | Java SDK with Spring Boot auto-configuration | Build from source (not on Maven Central yet) |
| [dotnet](https://github.com/apikee-dev/dotnet) | .NET SDK for ASP.NET Core with Swagger support | [NuGet](https://www.nuget.org/packages/Apikee/) |
| [platform](https://github.com/apikee-dev/platform) | Web dashboard and Windows, macOS, iOS and Android apps | [Releases](https://github.com/apikee-dev/platform/releases) |
| [docs](https://github.com/apikee-dev/docs) | Source of the documentation site: a static Next.js site deployed to GitHub Pages | [apikee.com/docs](https://apikee.com/docs) |
| [apikee-dev](https://github.com/apikee-dev/apikee-dev) | The website: one interactive page that explains Apikee and mints a real key in your browser | GitHub Pages |
| [.github](https://github.com/apikee-dev/.github) | This profile and the default security policy, code of conduct and contributing guide | — |

Each repository has a README with a quick start, a `CONTRIBUTING.md`, an `AGENTS.md` for AI coding
assistants, and issue and pull request templates. `main` is the only long-lived branch everywhere.

## Documentation

The [documentation site](https://apikee.com/docs) covers:

| Section | What you'll find |
| --- | --- |
| [Getting started](https://apikee.com/docs/getting-started/quickstart) | Quickstart, configuration and self-hosting |
| [Learn](https://apikee.com/docs/learn/space-cantina) | The 20-minute Space Cantina tutorial |
| [Concepts](https://apikee.com/docs/concepts) | Keys, scopes, clients, endpoints and workspaces |
| [SDKs](https://apikee.com/docs/sdks) | Node.js, Python, Java and .NET reference |
| [Examples](https://apikee.com/docs/examples) | A runnable example API for every supported framework |
| [Platform](https://apikee.com/docs/platform/openapi) | OpenAPI, developer portal, analytics and AI features |
| [Apps](https://apikee.com/docs/apps) | Web dashboard, desktop and mobile apps |
| [Architecture](https://apikee.com/docs/architecture) | How Apikee is built, [where to host each part](https://apikee.com/docs/architecture/hosting) and [how it scales](https://apikee.com/docs/architecture/scaling) |
| [Security](https://apikee.com/docs/security/overview) | Security model, secret scanning and vulnerability reporting |
| [Administration](https://apikee.com/docs/administration/setup) | Setup, authentication and teams |
| [API](https://apikee.com/docs/api) | REST API for projects, clients, endpoints and validation |

Every page is also available as Markdown, and [`llms.txt`](https://apikee.com/docs/llms.txt) lists
them all for AI tools.

## Architecture

![Apikee architecture diagram](architecture.png)

The short version: the SDKs create and verify keys locally, the Apikee runtime lives in Docker, and the surrounding private services handle licensing, authentication, email, storage, logging, and database work.

## Links

- [Apikee docs](https://apikee.com/docs) - product documentation, including OAuth and OpenID integrations.
- [Docker image source](https://hub.docker.com/r/usmhic/apikee) - the container definition for the Apikee runtime.
- [AI Premium License](https://apikee.com/billing/upgrade?plan=premium) - premium AI licensing and upgrade flow.

## Contributing

Want to help? Start here:

- [Node.js contribution guide](https://github.com/apikee-dev/node/blob/main/CONTRIBUTING.md)
- [Python contribution guide](https://github.com/apikee-dev/python/blob/main/CONTRIBUTING.md)
- [.NET contribution guide](https://github.com/apikee-dev/dotnet/blob/main/CONTRIBUTING.md)
- [Java contribution guide](https://github.com/apikee-dev/java/blob/main/CONTRIBUTING.md)
- [Apps contribution guide](https://github.com/apikee-dev/platform/blob/main/CONTRIBUTING.md)
- [Docs contribution guide](https://github.com/apikee-dev/docs/blob/main/CONTRIBUTING.md)

Keep changes focused, add tests when behavior changes, and match the style already used in the target package.
AI coding assistants are welcome: every repository has an `AGENTS.md` (also read by Claude Code through `CLAUDE.md`) with its commands, layout and rules.
Report vulnerabilities privately as described in the [security policy](https://github.com/apikee-dev/.github/blob/main/SECURITY.md), and follow the [code of conduct](https://github.com/apikee-dev/.github/blob/main/CODE_OF_CONDUCT.md).

## Contact

Questions, ideas, or collaboration: [oussama@apikee.com](mailto:oussama@apikee.com)
