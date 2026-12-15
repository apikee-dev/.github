# Contributing to Apikee

Apikee is open source under the MIT License. Each repository has its own `CONTRIBUTING.md` with setup and test
commands; this page holds the rules they share.

| Repository | What it holds |
| --- | --- |
| [apikee](https://github.com/apikee-dev/apikee) | The server: API, console and Docker image |
| [platform](https://github.com/apikee-dev/platform) | Web dashboard and native Windows, macOS, iOS and Android apps |
| [node](https://github.com/apikee-dev/node), [python](https://github.com/apikee-dev/python), [java](https://github.com/apikee-dev/java), [dotnet](https://github.com/apikee-dev/dotnet) | SDKs |
| [docs](https://github.com/apikee-dev/docs) | The documentation site at apikee.com/docs |

## How changes flow

1. Open an issue first for anything larger than a small fix, so the approach can be agreed.
2. Branch from `dev` and open the pull request against `dev`.
3. Use [Conventional Commits](https://www.conventionalcommits.org/) for the pull request title (`feat: …`,
   `fix(sdk): …`, `docs: …`). Release notes are generated from them.
4. CI must pass. Pushes to `dev` publish pre-releases; `main` publishes stable releases.

## Rules for every change

- **No real credentials, ever.** Not in code, tests, fixtures, logs, screenshots, issues or commit messages. Use
  synthetic values and placeholders such as `<your-api-key>`.
- **Secrets stay secret at runtime.** Don't log, print, return in errors or send to analytics any key, signing
  secret, token or password. Log a fingerprint or prefix if you need to identify one.
- **Don't change key formats or public APIs silently.** If a change affects stored data, the key format, a
  public API or an SDK option, describe the migration in the pull request.
- **Tests for behaviour changes.** A security fix needs a test that fails without it.
- **Docs match the code.** Update the README and the docs site in the same change. Don't document features that
  aren't built; mark partial ones clearly.

## Security issues

Don't open a public issue. Follow the [security policy](SECURITY.md).

## Code of conduct

Everyone taking part follows the [code of conduct](CODE_OF_CONDUCT.md).
