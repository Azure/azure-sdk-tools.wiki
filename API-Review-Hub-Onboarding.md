# Onboarding a Language to API Review Hub

Use this guide to connect an SDK language repository to API Review Hub (ARH), implement its artifact-generation templates, and test the integration.

## Prerequisites

You need:

- A fork or branch of the language repository.
- A branch of `Azure/azure-sdk-tools` when the shared dispatcher or base templates must change.
- Access to the `azure-sdk-engineering-system` GitHub organization.

## 1. Install the GitHub Apps

Open the [Azure SDK Engineering System GitHub App settings](https://github.com/organizations/azure-sdk-engineering-system/settings/apps) and install both apps in the repository:

- **API Review Hub** coordinates API reviews and approval labels.
- **Azure SDK Automation** performs repository actions for the review process.

For a Microsoft-owned repository, follow the [GitHub App approval process](https://docs.opensource.microsoft.com/github/apps/approvals/). A fork owner can normally approve installation under **Settings > GitHub Apps**.

Contact `trprescott@microsoft.com` if approval or installation is blocked.

## 2. Register the Repository

Ask the ARH maintainers to register the repository. Provide:

- Repository full name, such as `Azure/azure-sdk-for-python`.
- GitHub repository ID:

  ```shell
  gh api repos/{OWNER}/{REPO} --jq .id
  ```

- Approval inheritance policy:
  - Pre-release to pre-release (default: yes).
  - Patch update (default: yes).
  - Pre-release to stable (default: no).
  - Minor update (default: no).
  - Major update (default: no).
- Review policy:
  - Data-plane first beta release (default: no).
  - Data-plane subsequent beta release (default: no).
  - Data-plane stable release (default: yes).
  - Management-plane first beta release (default: no).
  - Management-plane subsequent beta release (default: no).
  - Management-plane stable release (default: no).

## 3. Add the ARCHITECTS File

ARH uses `.github/ARCHITECTS` to determine who may approve an API review. The file follows CODEOWNERS pattern syntax.

```text
# Catch all SDK packages
/sdk/ @your-github-team-or-user
```

Commit the file to the repository's default branch. See the [Python ARCHITECTS file](https://github.com/Azure/azure-sdk-for-python/blob/main/.github/ARCHITECTS) for a larger example.

## 4. Implement the Pipeline Templates

ARH queues `eng/pipelines/handle-apireview-hub-request.yml` from `Azure/azure-sdk-tools`. The dispatcher builds binary tooling once, then runs independent base and target artifact-generation jobs. Each generation job checks out the same requested tooling refs and downloads the same binary artifact.

The language repository owns:

1. One required artifact-generation wrapper.
2. One required build-tools wrapper. It may provide no build steps when checked-out tooling sources can be used directly.

The shared base templates own checkouts, artifact transfer, publishing, and ARH callbacks. Language templates must not duplicate that orchestration.

### Artifact-generation wrapper

Create:

```text
eng/pipelines/templates/jobs/apireview-hub-generate-artifact-{language}.yml
```

Declare and forward:

- `kind`
- `repositoryOwner`
- `ref`
- `packageName`
- `operationId`
- `toolsRef`
- `languageToolsRef`
- Any supported pool or image override

The wrapper must:

- Keep the language repository name fixed.
- Combine that name with `repositoryOwner` so the same template supports `Azure` and fork owners.
- Wrap `apireview-hub-generate-artifact-base.yml`.
- Forward `toolsRef` and `languageToolsRef` unchanged.
- Pass the language as a fixed value.
- Supply only the language-specific generation steps.

The shared base template provides:

- `$(Build.SourcesDirectory)`: language source repository at the requested base or target ref.
- `$(ToolsSourceDirectory)`: sparse checkout of shared `azure-sdk-tools` files at `toolsRef`.
- `$(LanguageToolsSourceDirectory)`: sparse checkout of language tooling at `languageToolsRef`.
- `$(BinDirectory)`: the only artifact downloaded from the build-tools job.
- `$(ArtifactOutputDirectory)`: destination for the generated review bundle.

Generation steps must:

1. Install or activate tooling from the checked-out sources and downloaded binaries.
2. Locate `packageName` under `$(Build.SourcesDirectory)`.
3. Build the package when required.
4. Generate the API review files.
5. Copy `api.md`, `api.metadata.yml`, and intentional supplemental files into `$(ArtifactOutputDirectory)`.

Do not clone repositories, switch refs, download or publish pipeline artifacts, call ARH, generate `artifact-metadata.json`, or fetch a different tooling revision. The shared base template performs those operations.

### Build-tools wrapper

Create:

```text
eng/pipelines/templates/jobs/apireview-hub-build-tools-{language}.yml
```

Declare and forward:

- `languageRepoResource`
- `toolsRef`
- `languageToolsRef`
- Any supported pool or image override

Wrap `apireview-hub-build-tools-base.yml` and provide only the language-specific build steps. The base template checks out `toolsRef` and `languageToolsRef` for those steps. The steps may install a runtime, restore dependencies, compile tools, or package tools, but every generated output needed by the generation jobs must be written under `$(BinOutputDirectory)`.

Do not publish artifacts or write generated output outside `$(BinOutputDirectory)`. The base template publishes only that directory as the `bin` artifact; checked-out sources are not included. If the language can use checked-out tooling sources directly, the wrapper must still delegate to the shared base template with an empty `stepList`.

### Register the language in the dispatcher

Update `eng/pipelines/handle-apireview-hub-request.yml` in `Azure/azure-sdk-tools` to:

- Add the language to the `language` parameter values, if not already done.
- Add the language repository resource.
- Dispatch to its required artifact-generation wrapper.
- Dispatch to its build-tools wrapper.
- Pass `toolsRef` and `languageToolsRef` to both wrappers.

The dispatcher should contain no language-specific build or generation commands.

## 5. Emit a Valid Review Bundle

Each base or target bundle must contain:

- `api.md`: the generated API surface.
- `api.metadata.yml`: metadata describing the package and API surface.

`api.metadata.yml` requires these non-empty fields:

```yaml
apiHash: 607621e4437753200b71dcdcddaddcabeaf41944273a4600713b004471117189
packageVersion: 1.2.0
packageRelativePath: sdk/example/example-package
```

- `apiHash` is the lowercase hexadecimal SHA-256 hash of the exact `api.md` bytes.
- `packageVersion` is the version read from the checked-out package source.
- `packageRelativePath` is the package path relative to `$(Build.SourcesDirectory)`, using `/` separators.

Additional language-specific metadata, such as runtime or generator versions, is allowed. Supplemental review files may also be included in the bundle.

The base template validates the required files and metadata, publishes the complete output directory as the canonical `base` or `target` artifact, and reports completion to ARH.

## 6. Test with Request-scoped Refs

Develop the dispatcher, shared templates, and language templates on branches.

Pass the development refs in the create-review request, most commonly using the AzSDK CLI:

- `pipelineRef`: `azure-sdk-tools` ref containing the dispatcher to queue. Set environment variable: `AZSDK_API_REVIEW_PIPELINE_REF`
- `toolsRef`: `azure-sdk-tools` ref containing shared tools and base templates. Set environment variable: `AZSDK_API_REVIEW_TOOLS_REF`
- `languageToolsRef`: language repository ref containing its tools and wrappers. Set environment variable: `AZSDK_API_REVIEW_LANGUAGE_TOOLS_REF`

Any omitted ref defaults to `main`.

These refs are independent of the package source refs. `baseTag` and `targetBranch.name` select the package revisions; the three tooling refs select the pipeline and tooling used to generate both bundles.

Example request body:

```json
{
  "language": "python",
  "packageName": "azure-keyvault-keys",
  "packageType": "client",
  "baseTag": "azure-keyvault-keys_4.10.0",
  "targetBranch": {
    "owner": "your-fork",
    "repo": "azure-sdk-for-python",
    "name": "feature/api-change"
  },
  "pipelineRef": "feature/arh-language-onboarding",
  "toolsRef": "feature/arh-language-onboarding",
  "languageToolsRef": "feature/arh-language-onboarding"
}
```

Use the equivalent options when invoking `azsdk api-review create` directly or through the Azure SDK CLI. Confirm that the proposed command includes the three development refs before approving it.

For an existing package, `packageType` may be omitted. A new package must provide it. If supplied for an existing package, it must match the registered value.

## 7. Verify the End-to-end Flow

Confirm that:

1. ARH queues the requested `pipelineRef`.
2. Tooling is built once from `toolsRef` and `languageToolsRef`, and only the `bin` directory is published.
3. Base and target generation download the same `bin` artifact and independently sparse-checkout the same `toolsRef` and `languageToolsRef`.
4. Base and target run independently.
5. Each generated artifact contains a valid bundle.
6. ARH creates the review pull request after all expected artifacts succeed.
7. An architect listed in `.github/ARCHITECTS` can apply the approval label through the supported review workflow.

Also verify GitHub App enforcement:

1. Create or open an issue in the repository.
2. Add `sdk-api-review-approved`.
3. Azure SDK Automation should remove the label and explain that ARH controls it.

If enforcement fails, verify both GitHub App installations, repository registration, and webhook delivery.

## 8. Merge and Retest from `main`

Merge the language-repository templates and any required `azure-sdk-tools` dispatcher or base-template changes. Then repeat the create-review test without `pipelineRef`, `toolsRef`, or `languageToolsRef`; all three default to `main`.

No shared configuration change or temporary dispatcher edit needs to be reverted.

## 9. Integrate the Release Gate

Update the language repository's release pipeline to submit the package name, version, and generated `apiHash` to the ARH release check before publishing a release that requires API approval. Coordinate this step with the ARH maintainers until the language-specific release integration is documented.
