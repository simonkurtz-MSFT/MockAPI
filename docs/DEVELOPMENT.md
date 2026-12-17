# Codespaces and Development Containers

Use [Create a codespace](https://codespaces.new/simonkurtz-MSFT/MockAPI) for a browser-based workspace,
or install VS Code's Dev Containers extension and choose **Dev Containers: Reopen in Container**
from a local checkout. Local Dev Containers require a supported Docker engine; Codespaces does not
require Docker on your machine. Repository access, Codespaces availability, and usage charges depend
on your GitHub account or organization.

## First run

Wait for the post-create setup to finish. It uses the digest-pinned development image, installs
the stable .NET 11.0.100 SDK required by `global.json` and exact Node.js `26.9.0` through the
image's nvm, installs the pnpm version declared in
`package.json`, and restores the frozen JavaScript lockfile and .NET solution.
The setup does not install Playwright browsers or require a container engine inside the workspace.

```powershell
.\start.ps1 -Action run-tutorial
```

```bash
./start.sh --action run-tutorial
```

Open **port 5080** in the VS Code **Ports** panel. In Codespaces, use the forwarded HTTPS address,
not `localhost` on your own computer. Keep port visibility **Private**; Codespaces private port
forwarding is the access boundary. The `devcontainer.json` port configuration only controls
forwarding and notification; GitHub's private default and your visibility settings control access.
Do not change it to Public without intentionally configuring application authentication and HTTPS.

Select **Load examples**, configure administrator credentials, and generate a key in **Settings > Mock API
security** before testing `/inventory/items`. Dashboard tests attach the memory-only key automatically; external
requests require `X-MockAPI-Key`. Edit a response; changes are saved automatically. Use **Retry save**
if persistence fails. See
[Mock API keys](OPERATIONS.md#mock-api-keys) for bootstrap and persistence.
Saves go to the ignored `artifacts/local-data/mockapi.json` inside the workspace.
Rebuilding the development container does not overwrite that file.
Deleting the codespace deletes workspace-local data: export anything you need to keep first.
Stop MockAPI with `Ctrl+C`.

## Validation

The image includes PowerShell, so both developer entry points work.

The developer `build` and managed `publish` actions, browser-test CI builds, and Native AOT
container publication opt into MSBuild's experimental multithreaded mode with `-mt`. Compatible
tasks can run on threads instead of separate processes; build-time improvements depend on the workload.

The application opts into .NET 11's preview Runtime Async compiler feature for its own async methods.
The separate test project uses the default compiler behavior. Validate changes on both CoreCLR and
the Native AOT container; do not assume lower memory use or faster requests without measurement.

```powershell
.\start.ps1 -Action build
.\start.ps1 -Action test
.\start.ps1 -Action lint
```

```bash
./start.sh --action build
./start.sh --action test
./start.sh --action lint
```

The composed Azure pathways (`pathway-azure-initial` and `pathway-azure-update`) run backend and
frontend application tests before building and deploying, but exclude Developer CLI regressions.
The normal `test`, `validate`, and `all` actions retain the CLI tests. Direct `azure-up`
and `azure-deploy` actions do not run the application test gate. CLI tests must remain unattended even when
started from an interactive terminal: menu scenarios supply queued lines, key-input scenarios
supply synthetic keys, and child processes receive closed standard input.

The API-key allocation regression test covers 32-, 43-, and 256-character keys. After warmup,
it measures five synchronous batches of 1,000 authorizations on the current thread and requires
the lowest batch to stay within 1,024 allocated bytes. This measures steady-state allocation
without treating a one-off runtime initialization cost as a per-request regression; recurring
encoding, hashing, or stored-hash decoding allocations still exceed the unchanged limit.

For dashboard or site browser tests, install the browser matching the repository's pinned Playwright:

```text
pnpm exec playwright install --with-deps chromium
pnpm run test:site
pnpm run test:browser:smoke
```

The complete dashboard suite keeps one worker because its tests share configuration, statistics,
and persistence. CI runs the desktop, mobile, and accessibility-preferences profiles in parallel
on separate runners, each with its own backend and profile-specific diagnostic artifacts.
Local `pnpm run test:browser` still runs all profiles serially; select one with
`pnpm run test:browser --project chromium-desktop`.
Ordinary dashboard tests block service workers so network routing and request observation remain
deterministic. Installation and offline/reconnect scenarios explicitly enable real service workers.
Cancellation tests wait until the route is actually held, and import/save assertions wait for the
import response and command completion before checking persistence.
Focused statistics scenarios import only the built-in endpoints they exercise, avoiding unrelated
table rendering and accessibility-scan work. They retain real mock requests, live statistics updates,
reload/persistence checks, and accessibility assertions; full-example coverage stays in the example
and endpoint-information suites.

The site tests check that common-use card headings, descriptions, and links align across desktop
widths and enlarged text, while narrow viewports retain naturally sized, stacked cards.
The hero's Docker Hub version badge uses the same Shields.io source as the README and links to the
published image. Browser tests stub the badge service and verify keyboard access and an accessible
link name even when the image cannot load.

`pnpm run validate:dependency-security` audits pnpm and direct and transitive NuGet
dependencies. Dependency findings are warning-only: the reports remain visible,
but builds and validation continue even when vulnerabilities are found.
Scanner execution failures and invalid reports still fail validation.
This policy does not remediate vulnerabilities or change container-image scanning.

The [development-container workflow](../.github/workflows/devcontainer.yml) exercises the exact image,
non-root setup, tooling, and application readiness. The readiness probe retries transient connection
resets and unavailable responses during startup, with a five-second per-attempt timeout and a
two-minute retry window. A real Codespaces launch still needs account-level validation.
No production credentials, Docker socket, or Azure login is needed for ordinary development.

## Maintenance and boundaries

- Prefer upstream dependency ranges over pnpm overrides so compatible transitive updates remain
  available after the eight-day cooldown. Use an override only for a specific security or
  compatibility requirement, and document its reason and `YYYY-MM-DD` review date beside the entry
  in `pnpm-workspace.yaml`. If a CVE applies, include its ID and a link to its CVE record.
  Recheck overrides during dependency updates and remove obsolete ones.
- The development image is deliberately separate from the small Native AOT runtime image.
- Keep the image digest and exact Node version age-verified with `pnpm run validate:dependency-age`.
  Node `26.10.0` had not completed the eight-day cooldown when this setup was introduced.
- The image supports Linux AMD64 and ARM64. Setup installs the stable .NET 11.0.100 SDK selected by `global.json`; the base image's .NET 10 SDK remains available but is not selected by this repository.
- Setup uses `pnpm install --frozen-lockfile` and the CLI's `restore` action rather than the full
  `setup` action, which also checks for a local container engine.
- Keep `start.sh` tracked with Git mode `100755` (executable). Post-create setup and the smoke
  workflow invoke it directly; mode `100644` causes `Permission denied` in Linux checkouts.
- A local Dev Containers forwarded port binds locally; Codespaces is private by default. Neither
  replaces the application's authentication requirements for a shared deployment.
- Container release builds remain on matching native CI runners. This workspace does not prove
  either release architecture, read-only operation, SBOM cleanliness, or release readiness.

If setup reports an npm TLS handshake failure, check the container's registry connectivity and
your organization's proxy/CA requirements. Host connectivity alone does not prove the container
can reach the registry. Do not disable TLS certificate verification or commit proxy credentials;
correct the environment, then rerun `bash .devcontainer/setup.sh`.
