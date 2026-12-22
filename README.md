# Fluid Attacks MAST

Free, open-source action for mobile application security testing (MAST) of the Android apps in your GitHub repositories.
No account, API key, or registration required to run the scan. Authentication is optional; see [Authentication](#authentication).

## Quick Start (2 minutes)

> **Recommended:** scan the APK your pull request pipeline builds and fail the check on vulnerabilities. See [Recommended workflow: scan the built APK in pull requests](#recommended-workflow-scan-the-built-apk-in-pull-requests). The example below scans the `.apk` files committed to the repository.

### 1. Create the GitHub Actions workflow

Add the file `.github/workflows/fa-mast.yml` to your repository:

```yaml
name: MAST
on:
  push:
  pull_request:
    types: [opened, synchronize, reopened]

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: fluidattacks/mast-action@<version>
        id: scan
```

Replace `<version>` with the latest release tag. Without a configuration file, the action scans every `.apk` file in the repository and writes results to `.fluidattacks-mast-results.sarif`.

### 2. (Optional) Add a configuration file

To choose the apps to scan or customize the output, create a YAML file anywhere in your repository and pass its path to the action:

```yaml
- uses: fluidattacks/mast-action@<version>
  id: scan
  with:
    scan_config_path: .github/mast-config.yaml
```

See [Configuration](#configuration) for the full list of options.

Commit and push. The scan will run automatically on the next push or pull request.

## Recommended workflow: scan the built APK in pull requests

**This is the recommended way to run the action.** In your pull request pipeline, scan the APK right after the job that builds it, and fail the pipeline if the scan finds vulnerabilities. Mark the scan as a required check, so vulnerable code cannot be merged and never reaches your main or deploy pipeline.

```yaml
name: Build and scan
on:
  pull_request:
    types: [opened, synchronize, reopened]

permissions:
  contents: read
  id-token: write # OIDC authentication with the Fluid Attacks platform

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: ./gradlew assembleRelease
      - uses: actions/upload-artifact@v4
        with:
          name: apk
          path: app/build/outputs/apk/release/*.apk

  mast:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: apk
          path: build-output

      - uses: fluidattacks/mast-action@<version>
        id: scan
        with:
          group: my-group
          strict: true # or strictness_threshold: high

      - name: Fail if vulnerabilities were found
        if: steps.scan.outputs.vulnerabilities_found == 'true'
        run: exit 1
```

How it fits together:

1. **`build`** compiles the APK and uploads it as an artifact.
2. **`mast`** downloads the artifact into the workspace, where the action finds it. It does not need to check out the source code.
3. The last step **fails the job** when the scan breaks the build, so the pull request check turns red.

Then, in your repository settings, add the `mast` job as a required status check in the branch protection rule of your main branch. Your deploy pipeline needs no scan step, because only code that passed the scan can be merged.

Things to know:

- **The scan step does not fail by itself.** With `strict: true`, or when a finding reaches `strictness_threshold`, the scanner exits with code 1. The action reports it through `vulnerabilities_found` and the step still succeeds, which is why the last step above is needed. The step fails only on other errors, such as a missing configuration file or missing tools.
- **Scanner errors also set `vulnerabilities_found` to `true`.** The scanner exits with code 1 for both, so an invalid configuration also fails the check.

## Prerequisites

- A GitHub repository (public or private) that contains the `.apk` files to scan.
- GitHub Actions enabled on the repository.
- A **Linux (x86_64 or aarch64) or macOS (Apple Silicon) runner**. The action installs the `mast` binary; Windows and Intel Mac runners are not supported.
- No account, token, or API key is needed to run the scan. The action is 100% open source. Authentication is optional.

## How it works

The action always runs a **full scan**: every `.apk` file the configuration selects is analyzed on each run. There is no differential mode.

## Authentication

Authentication is optional. The scanner authenticates to the Fluid Attacks platform with the credentials the action provides.

- **OpenID Connect (recommended):** set `group` and grant the job `id-token: write`. No secret is stored.
- **Group token:** set `api_token`, for example `api_token: ${{ secrets.FLUIDATTACKS_TOKEN }}`. It takes precedence over OpenID Connect.
- **Unauthenticated:** with neither, the scan runs with a warning and applies only the local `strict` and `strictness_threshold`.

## Viewing results

After the workflow runs, results are written to the path configured in `output.file_path`, or to `.fluidattacks-mast-results.sarif` when no configuration file is provided.

### SARIF file

The raw SARIF file is always available in your workspace. You can download it as an artifact, process it with other tools, or upload it to a third-party platform.

### GitHub Security tab (optional)

You can upload the SARIF file to GitHub's Security tab so findings appear as **Code scanning alerts**:

```yaml
- name: Upload results to GitHub Security tab
  if: always()
  uses: github/codeql-action/upload-sarif@v4
  with:
    sarif_file: ${{ steps.scan.outputs.sarif_file }}
```

> **Restrictions:** SARIF upload to the Security tab requires **GitHub Advanced Security**, which is available on all public repositories and on private repositories under a GitHub Advanced Security license. On private repositories without that license, the upload step will fail. See [GitHub's documentation](https://docs.github.com/en/code-security/code-scanning/integrating-with-code-scanning/uploading-a-sarif-file-to-github) for details.

## Configuration

When `scan_config_path` is provided, the action uses that file exclusively. When omitted, the action runs with built-in defaults: scans every `.apk` in the repository and writes results to `.fluidattacks-mast-results.sarif`.

Only the `apk`, `output`, `strict` and `strictness_threshold` keys are used by this action.

```yaml
strict: false
strictness_threshold: high   # optional: low, medium, high or critical

apk:
  include:
    - .          # paths where .apk files are searched
  exclude:
    - tests/     # paths to skip
  use_sast_analysis: false   # true to also run SAST on the decompiled code

output:
  file_path: .fluidattacks-mast-results.sarif
  format: SARIF
```

### `apk.include` and `apk.exclude`

`include` lists the paths (files or directories) where `.apk` files are searched, `.` by default. `exclude` lists paths to skip.

Instead, `apk.environments` lists the apps to scan one by one:

```yaml
apk:
  environments:
    - apk_file_path: app/build/outputs/apk/release/app-release.apk
```

### `strict` and `strictness_threshold`

Control which vulnerabilities set the `vulnerabilities_found` output to `true`. See [Breaking the build](#breaking-the-build).

### `output`

| Field | Default | Description |
|---|---|---|
| `file_path` | `.fluidattacks-mast-results.sarif` | Path to the results file |
| `format` | `SARIF` | Output format (`SARIF`, `CSV` or `ALL`). The `sarif_file` output is set only for `SARIF` |

## Action inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `scan_config_path` | No | — | Path to the YAML configuration file, relative to the repository root. When omitted, the action runs with built-in defaults. The job fails if the file does not exist at the given path. |
| `strict` | No | — | `true` or `false`. Sets `vulnerabilities_found` to `true` when vulnerabilities are found. The scan step does not fail by itself. Overrides `strict` in the configuration file. See [Breaking the build](#breaking-the-build). |
| `strictness_threshold` | No | — | `low`, `medium`, `high` or `critical`. Sets `vulnerabilities_found` to `true` only for vulnerabilities at or above this severity. Overrides `strictness_threshold` in the configuration file. See [Breaking the build](#breaking-the-build). |
| `group` | No | — | Fluid Attacks group to authenticate as. Required only for OpenID Connect. See [Authentication](#authentication). |
| `api_token` | No | — | Group token, used when OpenID Connect is not an option. Takes precedence over OIDC. See [Authentication](#authentication). |

### Breaking the build

The action does **not** fail the scan step when it finds vulnerabilities. The step ends successfully and sets the `vulnerabilities_found` output, so the same job can post-process the SARIF results and break the build afterwards.

Any vulnerability:

```yaml
- uses: fluidattacks/mast-action@<version>
  id: scan
  with:
    strict: true
```

Only vulnerabilities at or above a severity (`low`, `medium`, `high` or `critical`):

```yaml
- uses: fluidattacks/mast-action@<version>
  id: scan
  with:
    strictness_threshold: high
```

`strictness_threshold` works by itself, with or without `strict`. The scan always reports every vulnerability, and `vulnerabilities_found` is `true` only for those that reach the threshold.

To break the build, add a step after the scan:

```yaml
- name: Break the build
  if: steps.scan.outputs.vulnerabilities_found == 'true'
  run: exit 1
```

- **Precedence:** the inputs override `strict` and `strictness_threshold` in the configuration file, including `strict: false` over a file that says `true`. When an input is omitted, the file decides.
- **Invalid values:** a value that is not `true`/`false` (for `strict`) or not one of `low`, `medium`, `high`, `critical` (for `strictness_threshold`, lowercase only) is ignored with a warning, so the configuration file decides.
- **Scanner errors:** the scanner also exits with code 1 when it cannot run the scan, for example with an invalid configuration. Check the step log if `vulnerabilities_found` is `true` unexpectedly.

### SAST on the decompiled code

With `apk.use_sast_analysis: true` in your configuration file, the action also decompiles each APK with [jadx](https://github.com/skylot/jadx) and runs the Fluid Attacks SAST scanner over the result. The SAST findings are added to the SARIF file in `sarif_file`, and the same `strict` and `strictness_threshold` apply to them.

```yaml
# .github/mast-config.yaml
apk:
  include:
    - .
  use_sast_analysis: true
output:
  format: SARIF
  file_path: .fluidattacks-mast-results.sarif
```

The configuration must set `output.format: SARIF` and an `output.file_path`, which is where the SAST results are merged.

```yaml
- uses: actions/setup-java@v4
  with:
    distribution: temurin
    java-version: '21'

- uses: fluidattacks/mast-action@<version>
  id: scan
  with:
    scan_config_path: .github/mast-config.yaml
```

This option needs a **Linux runner** with Java, Docker, `timeout` and `unzip` (GitHub-hosted `ubuntu-latest` has them, except that you may need `actions/setup-java` to pick the Java version). The action fails before scanning when something is missing. The decompiled sources are written next to each APK, in an `apk_files` folder.

## Action outputs

| Output | Description |
|---|---|
| `skip` | Always `false`: there is no differential mode, so a scan is never skipped |
| `sarif_file` | Path to the SARIF results file |
| `vulnerabilities_found` | `true` if any vulnerabilities were detected (at or above the threshold that applies), `false` otherwise |
