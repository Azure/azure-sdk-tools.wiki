# Onboarding a New Language to API Review Hub

Follow these steps to enable API Review Hub for a new language in your fork or repository.

## Prerequisites

You'll need access to:
- Your GitHub repository fork or the target repository
- The `azure-sdk-engineering-system` organization

## Onboarding Steps

### 1. Install GitHub Apps

Navigate to the Azure SDK Engineering System app settings:
https://github.com/organizations/azure-sdk-engineering-system/settings/apps

Install both apps in your repository:
- **API Review Hub** — Coordinates API review workflows and manages approval labels
- **Azure SDK Automation** — Performs repository actions on behalf of the review process

If the apps need to be installed in a Microsoft-owned repository (for example, under `Azure/`), follow the GitHub App approval process documented at:
https://docs.opensource.microsoft.com/github/apps/approvals/

If you are installing in your fork, you should be able to approve via the UI by going to your repo Settings > Github Apps.

If you need help or are unsure whether approval is required, contact trpresco@microsoft.com.

### 2. Register Your Repository with API Review Hub

Contact the API Review Hub maintainers to register your repository in the ARH database. Provide:
- Repository full name (e.g., `tjprescott/azure-sdk-for-python`)
- GitHub repository ID (`gh api repos/{OWNER}/{REPO} --jq .id`)
- Approval inheritance policy. This is used when two SDKs have the same API surface area but different by version.
   - Pre-release to pre-release: Does approval for `1.2.0-beta.1` satisfy release gate for `1.2.0-beta.2`? (Default: YES)
   - Patch update: Does approval for `1.2.0` satisfy release gate for `1.2.1`? (Default: YES)
   - Pre-release to stable: Does approval for `1.2.0-beta.3` satisfy release gate for `1.2.0`? (Default: NO)
   - Minor update: Does approval for `1.2.x` satisfy release gate for `1.3.0`? (Default: NO)
   - Major update: Does approval for `1.x` satisfy release gate for `2.0.0`? (Default: NO)

### 3. Verify Setup

Test that the workflow is active:

1. Create or open an issue in your repository
2. Add the `api-approved` label to the issue
3. The `azure-sdk-automation` app should:
   - Remove the label immediately
   - Post a comment indicating that the label is controlled by API Review Hub and cannot be set manually

If this happens, your setup is complete. If not, check that:
- Both apps are installed and authorized
- Your repository is registered in the ARH database
- The webhook is receiving events (check application logs)

Contact trpresco@microsoft.com for assistance.

### 4. Add ARCHITECTS file to your repo

API Review Hub uses an ARCHITECTS file to decide who is authorized to approve an API review. It uses the same format as a CODEOWNERS file.

Create the file at `.github/ARCHITECTS` in your repository.

Example from `azure-sdk-for-python`:
https://github.com/Azure/azure-sdk-for-python/blob/main/.github/ARCHITECTS

```text
# Instructions for ARCHITECTS file format:
# This file follows the CODEOWNERS pattern style. Each non-comment line maps a
# repository path pattern to the GitHub user or team responsible for API
# architecture review.

###########
# SDK
###########

# Catch all
/sdk/ @kashifkhan
```

You will need to commit this file to your repos main branch.

### 5. Create Pipeline Templates for your language

API Review Hub triggers an Azure DevOps pipeline when it needs to generate API review artifacts for your language. That pipeline dispatches to two language-specific templates that you must contribute to your language-specific repository (ex: `azure-sdk-for-python`).

See the Python examples for reference:
- [`eng/pipelines/templates/jobs/apireview-hub-job-python.yml`](https://github.com/Azure/azure-sdk-for-python/blob/main/eng/pipelines/templates/jobs/apireview-hub-job-python.yml)
- [`eng/pipelines/templates/steps/create-apireview-hub-artifacts-python.yml`](https://github.com/Azure/azure-sdk-for-python/blob/main/eng/pipelines/templates/steps/create-apireview-hub-artifacts-python.yml)

#### `eng/pipelines/templates/jobs/apireview-hub-job-{lang}.yml`

This is the job-level template for your language. It wraps `apireview-hub-job-base.yml` and is responsible for:

- Declaring any language-specific parameters (e.g., runtime version, tool ref).
- Passing `sourceRepositoryFullName` and `sourceCheckoutDir` to the base job template (and optionally `toolingDir` to override the default). The base template automatically exposes these as `ApiReviewRepositoryFullName`, `ApiReviewSourceDir`, and `ApiReviewToolingDir` pipeline variables that your `setupSteps` and `generationSteps` can reference.
- Providing `setupSteps` that run once per job before artifact generation begins:
  - Installing the language runtime (e.g., `UsePythonVersion@0`, `UseNode@1`).
   - Checking out the tooling ref from the language-specific repository and installing any tools or dependencies needed for API artifact generation. These steps prepare a shared tooling directory that the artifact-generation steps can reuse for both the base and target bundles.
- Passing `steps` (supplied by the caller) through to the base job template unchanged. Do not add or modify these steps here.

#### `eng/pipelines/templates/steps/create-apireview-hub-artifacts-{lang}.yml`

This is the steps-level template for your language. It is called once per artifact bundle (once for `base`, once for `target` in create mode; once for `target` only in update mode). It wraps `create-apireview-hub-artifacts-base.yml` and is responsible for supplying `generationSteps` that:

1. **Locate the package directory** within the checked-out SDK source tree using the `packageName` parameter.
2. **Run any language-specific tooling** to produce two required output files in `outputDir`:
   - `api.md` — the API surface in markdown format.
   - `api.metadata.yml` — metadata emitted by the stub generator (see [api.metadata.yml Format](#apimdataml-format) below).
   - Any other files you want to include in your review bundle (docs, dependencies, etc.)
3. **Write two required state files** to `workingDir/state/`:
   - `package-relative-path.txt` — the repository-relative path to the package directory (e.g., `sdk/storage/azure-storage-blob`).
   - `version.txt` — the package version extracted from source (e.g., `1.2.0`).

The base template handles source checkout, directory creation, output file validation, and writing `artifact-metadata.json`. Your generation steps run between checkout and validation.

#### Adding your language to the dispatcher

Add your language to the `language` parameter enum in `eng/pipelines/handle-apireview-hub-request.yml`. The language needs to match the suffix in your templates.

### 6. Request Review Creation

Once Step 5 is merged, you can use the Azure SDK MCP to request a review. Example query:

"Create an API review in my fork tjprescott/azure-sdk-for-python between azure-keyvault-keys version 4.10.0 and my branch KeyVaultUpdate"

When testing for the first time, you should ask it to explain what it wants to do. If it does not respond with a command like `azsdk api-review create ...` then you don't have the updated Azure SDK MCP!

If it does come back with the right command line, confirm the command and after a few minutes your Review PR should be created.

## api.metadata.yml Format

The `api.metadata.yml` file is a critical artifact. It contains metadata about how the API surface was generated, including version information and a cryptographic hash of the generated `api.md` file. This metadata is essential for API Review Hub to validate artifact integrity and track tooling/runtime versioning.

### Required Fields

#### `apiMdSha256` (**REQUIRED**)

A SHA-256 hash (as a hex string) of the `api.md` file content and anything you also want to ensure has not changed between approval and release (for example: dependencies). This field is **crucially important** for API Review Hub because:
- It ensures the metadata and API surface are bound together and have not been tampered with or corrupted.
- It allows the system to detect when the same API surface has been re-generated by different tooling or runtime versions.
- It is used as part of release approval validation to ensure the API hasn't changed since approval.

#### Language Runtime Version

Include the version of the language runtime used to generate the stub.

- **Python:** `pythonVersion` (e.g., `3.13.14`)
- **JavaScript/TypeScript:** `nodeVersion` (e.g., `20.11.0`)
- **Java:** `javaVersion` (e.g., `11.0.21`)
- **C#:** `dotnetVersion` (e.g., `8.0.0`)
- **Go:** `goVersion` (e.g., `1.21.5`)
- **Rust:** `rustVersion` (e.g. `1.98.0`)

#### Tool/Generator Version

Include the version of any tooling that generated the API surface.

- **Python:** `parserVersion` (e.g., `0.3.28`)

### Example: Python

```yaml
apiMdSha256: 607621e4437753200b71dcdcddaddcabeaf41944273a4600713b004471117189
parserVersion: 0.3.28
pythonVersion: 3.13.14
```
