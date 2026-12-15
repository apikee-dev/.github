# Apikee

Apikee is an open-source platform for issuing, verifying and managing API keys. Run the server yourself, verify
keys in your services with an SDK, and manage them from the web, desktop or your phone.

<p>
  <img src="https://img.shields.io/badge/License-MIT-1677ff?style=for-the-badge" alt="MIT license" />
  <img src="https://img.shields.io/badge/SDKs-4%20packages-1677ff?style=for-the-badge" alt="4 SDKs" />
  <img src="https://img.shields.io/badge/Docs-apikee.com%2Fdocs-1677ff?style=for-the-badge" alt="Docs" />
</p>

## What's here

Everything below is open source under the MIT License.

| Repository | What it is | Published as |
| --- | --- | --- |
| [apikee](https://github.com/apikee-dev/apikee) | The server: API, console and key verification | [`ghcr.io/apikee-dev/apikee`](https://github.com/apikee-dev/apikee/pkgs/container/apikee), [`usmhic/apikee`](https://hub.docker.com/r/usmhic/apikee) |
| [platform](https://github.com/apikee-dev/platform) | Web dashboard and native apps for Windows, macOS, iOS and Android | [`ghcr.io/apikee-dev/apikee-web`](https://github.com/apikee-dev/platform/pkgs/container/apikee-web), [app releases](https://github.com/apikee-dev/platform/releases) |
| [node](https://github.com/apikee-dev/node) | Node.js SDK | [npm](https://www.npmjs.com/package/apikee) |
| [python](https://github.com/apikee-dev/python) | Python SDK | [PyPI](https://pypi.org/project/apikee/) |
| [java](https://github.com/apikee-dev/java) | Java / Spring SDK | [Maven Central](https://central.sonatype.com/artifact/dev.apikee/apikee-spring) |
| [dotnet](https://github.com/apikee-dev/dotnet) | .NET SDK | [NuGet](https://www.nuget.org/packages/Apikee/) |
| [docs](https://github.com/apikee-dev/docs) | The documentation site | [apikee.com/docs](https://apikee.com/docs) |

## Architecture

![Apikee architecture diagram](architecture.png)

The SDKs create and verify keys inside your services. The Apikee server runs in Docker with PostgreSQL, MongoDB
and MinIO, and holds clients, keys, usage and settings. The dashboard and apps talk to the server's HTTP API.

## Security

- [Security model](https://apikee.com/docs/security/overview): what Apikee protects, what it doesn't, and the
  known open items.
- [Security policy](https://github.com/apikee-dev/.github/blob/main/SECURITY.md): how to report a vulnerability
  privately. Please don't open a public issue.

Apikee manages the keys it issues. It does not revoke or rotate credentials from other providers.

## Contributing

Start with the [contribution guide](https://github.com/apikee-dev/.github/blob/main/CONTRIBUTING.md), then the
`CONTRIBUTING.md` in the repository you want to change. Pull requests go to `dev`. Everyone taking part follows
the [code of conduct](https://github.com/apikee-dev/.github/blob/main/CODE_OF_CONDUCT.md).

## Links

- [Apikee docs](https://apikee.com/docs)
- [AI Premium License](https://apikee.com/billing/upgrade?plan=premium): premium AI licensing and upgrade flow.

## Contact

Questions, ideas, or collaboration: [oussama@apikee.com](mailto:oussama@apikee.com)
