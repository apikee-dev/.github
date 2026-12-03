# Repository maintenance review

Reviewed 2026-10-11 across platform, docs, .github, and all four SDK repositories.
All work is on local `dev` branches, unstaged. This maintenance work did not create
commits or push source. Existing source edits and the user's docs commit were retained.

## Branch organization and recovery

| Repository | Local dev HEAD | Source organization |
| --- | --- | --- |
| platform | `2b8a367` | UI modernization branch and existing UI edits carried onto dev |
| docs | `192e07c` | User's GHCR workflow commit retained; subsequent user edits preserved |
| dotnet | `2685c44` | Dev created from main |
| java | `94ba2f3` | Existing dev retained; stashed metadata changes reconciled |
| node | `d093c56` | Newer main source, examples, and tests incorporated as worktree changes |
| python | `cde6fc0` | Existing dev and core/server edits retained |
| .github | `41371bb` | Dev created from main |

Deleted 18 archived remote bot branches: six in dotnet, seven in node, five in
python. Deletions used the reviewed branch SHAs as leases. Final read-only checks
found no Dependabot, Renovate, or Release Please branches locally or remotely in
any of the seven repositories. Dependency changes supersede the old update PRs;
Release Please's proposed version/changelog changes remain archived for recovery.
Human branches and Java's existing stash were retained.

Recovery directory:
`C:\Users\usmhi\AppData\Local\Temp\apikee-reorganization-1791637575154`.
It contains Git bundles, original refs, source patches, original dirty files,
index snapshots, the deletion results, and final remote branch verification.

Dependabot remains enabled against dev. Weekly minor/patch updates are grouped;
major upgrades remain separate. Stable releases continue to originate from main.

## Dependencies and compatibility

Versions were checked against the official package registries and action
repositories on October 10–11, 2026. Lockfiles were regenerated where applicable.

| Area | Updated baseline |
| --- | --- |
| JavaScript runtime/tooling | Node 24 LTS in CI/images; pnpm 12.11.2; publishing npm 12.2.0 |
| Platform and docs | Next 16.4.0, React 19.3.0, ESLint 10.12.0 |
| Platform authentication | Better Auth and companion plugins 1.7.7 |
| Platform UI/docs APIs | TanStack Table 9.2.8, Fumadocs OpenAPI 12.4.1, Lucide 1.55.0 |
| Node examples | Express 5.3.0, Fastify 5.12.5, Hono 4.13.13 |
| .NET | .NET/ASP.NET Core 10, Microsoft packages 10.0.12, Swashbuckle 10.3.0 |
| Java | Spring Boot 4.1.1, SpringDoc 3.1.1, Jackson 3; Java 17 target, Java 25 CI |
| Python | Python 3.14 CI, cryptography 50.0.2, msgpack 1.2.3, FastAPI 0.143.0, Starlette 1.7.0 |

TypeScript intentionally remains at 6.0.3: the installed TypeScript ESLint
tooling requires TypeScript below 6.1 and tsup depends on compatible compiler APIs.
ESLint's official compatibility utilities adapt the Next presets; some upstream
plugins still advertise peer support only through ESLint 9. Standard installation,
lint, and builds were checked with this configuration.

The .NET 10 and Spring Boot 4 baselines change consumer requirements. Release
metadata/version ownership remains with Release Please; choose an appropriate
breaking-change release when these changes are eventually committed.

Platform changes include API migrations for Table, Fumadocs, chart/calendar,
Lucide brand icons, YAML imports, and generic OAuth. MinIO 8.0.7 uses a checked-in
patch for updated query-string and stream-json APIs; the Docker dependency stage
copies that patch before its frozen install. Regression tests cover both module
formats, version query encoding, and chunked notification parsing.

The Better Auth forward migration adds team counters/membership keys and
two-factor verification/lockout fields. It initializes counters from existing
memberships, preserves completed enrollment, and keeps pending enrollment
unverified. Existing memberships retain nullable keys supported by the adapter.
Startup applies the migration through the existing migration runner.

Node examples now share one workspace lockfile. Three obsolete example lockfiles
were removed. The Hono example passes explicit middleware options for compatibility
with the currently published SDK. Ten tracked .NET obj cache files were removed;
their existing ignore rules prevent future additions. Java target directories are
ignored at every depth; local verification regenerated build outputs.

## Publishing workflows

All seven workflow files pass actionlint 1.7.12. External actions are pinned to
verified commit SHAs with stable version comments. Checkouts do not persist
credentials. Validation gates publishing; default permissions are read-only,
with write/OIDC permissions limited to the jobs that need them.

| Repository | Publishing method |
| --- | --- |
| docs | GHCR Docker image using GITHUB_TOKEN; main latest, dev prereleases |
| platform | Docker Hub; dev images and exact Release Please tag for stable images |
| node | npm trusted publishing/OIDC with provenance; dev dist-tag and stable releases |
| python | PyPI trusted publishing/OIDC; PEP 440 dev versions and stable releases |
| dotnet | NuGet trusted publishing/OIDC and duplicate-safe pushes |
| java | Central Publisher Portal plugin, signed binary/source/Javadoc artifacts |

Docker publishing targets amd64/arm64 and includes SBOM/provenance. Docs uses the
normal standalone Next server image, replacing Pages deployment. SDK dev versions
are set only in the CI build workspace; no automatic dev version commits or
source pushes remain. Release Please owns stable release metadata on main.

Registry-side trusted-publisher policies must match each repository and
`.github/workflows/release.yml`. NuGet also needs `NUGET_USER`; Java needs
`MAVEN_CENTRAL_USERNAME`, `MAVEN_CENTRAL_TOKEN`, `GPG_PRIVATE_KEY`, and
`GPG_PASSPHRASE`; platform retains `DOCKERHUB_USERNAME`/`DOCKERHUB_TOKEN`.
Registry policies and secrets were not changed or exercised by a live publication.

Official publishing references: [npm](https://docs.npmjs.com/trusted-publishers/),
[PyPI](https://docs.pypi.org/trusted-publishers/security-model/),
[NuGet](https://learn.microsoft.com/en-us/nuget/nuget-org/trusted-publishing), and
[Maven Central](https://central.sonatype.org/publish/publish-portal-maven/).

## Validation and remaining security blockers

| Area | Local result |
| --- | --- |
| Platform | 33 tests, type check, lint, production build passed; 53 lint warnings |
| Docs | Lint/type checks, 91-page production build, 28-page SEO/link/asset verification passed; standard npm ci dry run passed |
| Node | Frozen workspace install, 13 tests, ESM/CJS/declaration build, built SDK smoke test, and all three example startup/docs checks passed |
| .NET | Locked restore, 19 tests, NuGet package, and example build passed |
| Java | 16 tests, release-profile binary/source/Javadoc packaging, and Spring Boot example build passed |
| Python | 18 tests, wheel/sdist, and Twine artifact checks passed |
| Dependency audits | Node workspace, Python environment, and NuGet scan found no known vulnerabilities |

The latest available dependencies still have two unique unfixed advisories:

- **High: braces <=3.0.3**, through Next ESLint tooling in docs/platform and
  shadcn in platform. No fixed release is published.
  [GHSA-vfj7-8cjw-p6xm](https://github.com/advisories/GHSA-vfj7-8cjw-p6xm).
- **Moderate: sprintf-js <=1.1.3**, through platform Markdown/Swagger dependencies.
  No fixed release is published.
  [GHSA-hp3w-g68c-fv3c](https://github.com/advisories/GHSA-hp3w-g68c-fv3c).

Platform audit reports two advisories; npm reports five high findings in docs
because it also counts dependent packages affected by the same braces advisory.
The sharp vulnerability in docs and the fixable platform/Node findings were fixed.
Audit gates remain enabled and block docs/platform publishing on the high finding.
No advisory was suppressed. These repositories cannot yet be described as having
a clean security audit.

Docker was unavailable locally, so full container builds and multiarchitecture
runtime checks remain for GitHub Actions. Java's private-key signing, registry
authentication, live publishing, and CI Trivy scans were not run locally.
