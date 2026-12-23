# apikee-dev/.github

Organization-wide files for [apikee-dev](https://github.com/apikee-dev). GitHub reads this
repository specially: nothing here is built or deployed.

| File | What GitHub does with it |
| --- | --- |
| [`profile/README.md`](profile/README.md) | Shown on the [organization page](https://github.com/apikee-dev). Images it uses, such as [`profile/architecture.png`](profile/architecture.png), live next to it. |
| [`SECURITY.md`](SECURITY.md) | Default security policy, linked from the **Security** tab of every repository that has none of its own. |
| [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) | Default code of conduct for every repository without one. |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Default contributing guide, linked when people open issues and pull requests. |

A repository's own copy of a file always wins over the default here. The SDK and docs repositories
have their own `CONTRIBUTING.md`, issue templates and pull request templates.

## Editing

- The profile README is public. Check links and badges after a change, and use relative paths
  (`architecture.png`) for images in `profile/`.
- Changes to `SECURITY.md` or `CODE_OF_CONDUCT.md` apply to every repository at once. Keep them in
  line with the [security reporting page](https://apikee.com/docs/security/reporting) in the docs.
- `main` is the only long-lived branch. Branch from it, open a pull request against it, and use
  [Conventional Commits](https://www.conventionalcommits.org/) such as `docs(profile): …`.

## Related

- Documentation site: [apikee.com/docs](https://apikee.com/docs), source in
  [apikee-dev/docs](https://github.com/apikee-dev/docs), a static site deployed to GitHub Pages.
- Report vulnerabilities privately, as described in the [security policy](SECURITY.md).
