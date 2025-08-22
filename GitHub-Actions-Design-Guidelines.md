# Folder Structure
```bash
# Dev Dependencies for VS Code intellisense in github-script JS files
.github/package.json
.github/package-lock.json (required for repeatable builds of check unit tests)

# Composite Actions
.github/actions/do-something/action.yaml
.github/actions/do-something/src/action.js
.github/actions/do-something/test/action.test.js
.github/actions/src/util.js (code shared between actions)
.github/actions/test/util.test.js (code shared between actions)

# Workflows
.github/workflows/test-something.yaml
.github/workflows/src/test-something.js
.github/workflows/test/test-something.test.js
.github/workflows/src/util.js (code shared between workflows)
.github/workflows/test/util.test.js (code shared between workflows)

# Shared JS Libraries
.github/src/util.js (code shared between action and workflows)
.github/test/util.test.js (code shared between action and workflows)
```

# VS Code
## Extensions
- [GitHub Actions](https://marketplace.visualstudio.com/items?itemName=GitHub.vscode-github-actions)
- [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
- [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)
- [YAML](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml)
- [vitest](https://marketplace.visualstudio.com/items?itemName=vitest.explorer)

## Install dev dependencies
For VS Code intellisense and tools:
1. cd `.github`
2. `npm i`

# YAML
## Docs
- [YAML syntax for Workflows](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions) - Files under `.github/workflows`
- [YAML syntax for Actions](https://docs.github.com/en/actions/sharing-automations/creating-actions/metadata-syntax-for-github-actions) - Files under `.github/actions`

### Guidelines
- Workflows and Actions should use the `.yaml` file extension (not `.yml`)
- Use pinned runner images like `ubuntu-24.04` rather than floated images like `ubuntu-latest`
  - Updating all pinned images is a single search/replace, while floating causes distracting warnings during updates
- Less is more, but make things nice
  - Don't set a property (like `id` or `shell`) unless it's useful
  - Do set a property (like `name`) if (and only if) it improves the log UI
- Sort properties approximately in the order listed in the documents above (and/or align with examples in GitHub docs)
- Log as much as you can, but within reason
  - Do log anything you think might be useful to debug a problem in the future
  - Don't log anything verbose, unless it's useful
  - Consider grouping log chunks to improve UI
  - Use `debug` when appropriate for verbose logs, but remember it's only useful for repros (not the original failure)
- Before merging, run "Format Document" (will be enforced in the future)
- Goal is 100% branch coverage of all actions, workflows, and shared code

## Triggers
- For efficiency, trigger on the minimal number of events necessary, and aggressively filter based on the event payload to avoid allocating an agent unless necessary.
```
on:
  issue_comment:
    types:
      - edited
  pull_request:
    types:
      # Depends on labels, so must re-evaluate whenever a relevant label is manually added or removed.
      - labeled
      - unlabeled
      # Depends on changed files and check_run status, so must re-evaluate whenever either could change
      - opened
      - reopened
      - synchronize

jobs:
  job:
    # pull_request:labeled - filter to only the input and output labels
    # issue_comment:edited - filter to only PR comments containing "next steps to merge",
    #   a signal that "Swagger LintDiff" status may have changed
    if: |
      (github.event_name == 'pull_request' &&
       ((github.event.action == 'opened' ||
         github.event.action == 'reopened' ||
         github.event.action == 'synchronize') ||
        ((github.event.action == 'labeled' ||
          github.event.action == 'unlabeled') &&
         (github.event.label.name == 'ARMReview' ||
          github.event.label.name == 'NotReadyForARMReview' ||
          github.event.label.name == 'SuppressionReviewRequired' ||
          github.event.label.name == 'Suppression-Approved' ||
          github.event.label.name == 'ARMAutoSignOffPreview')))) ||
      (github.event_name == 'issue_comment' &&
       github.event.issue.pull_request &&
       contains(github.event.comment.body, 'next steps to merge'))

    runs-on: ubuntu-24.04
```

## Security
- [Security hardening for GitHub Actions](https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions)
  - [Using CODEOWNERS to monitor changes](https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions#using-codeowners-to-monitor-changes) 
  - [Understanding the risk of script injections](https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions#understanding-the-risk-of-script-injections)
  - [Good practices for mitigating script injection attacks](https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions#good-practices-for-mitigating-script-injection-attacks)
- [Keeping your GitHub Actions and workflows secure: Preventing pwn requests](https://securitylab.github.com/resources/github-actions-preventing-pwn-requests/)
- Trigger `pull_request` has a read-only `GITHUB_TOKEN`
  - Should be used whenever possible, like to run a test and return pass/fail
- Triggers like `pull_request_target` and `workflow_completed` have read-write `GITHUB_TOKEN`
  - You must **never** do anything that could execute untrusted code from a fork PR
  - Safest option is to **never** clone the PR source branch at all
  - Perform most of the work in a safe `pull_request` trigger, then use a `workflow_completed` trigger to execute the privileged tasks (e.g. adding a label) based on artifacts published by the first workflow
  - If you **must** clone the PR source branch, it can only be treated as text, never executed
- Don't log anything that might leak secrets
  - GitHub has some built-in protections (e.g. masking secrets), but treat them as defense-in-depth

### Default Permissions
To follow the principle of least-privilege, all workflows should use the following top-level permissions by default:

```
permissions:
  contents: read
```

This allows the workflow to clone the repo (and upload artifacts, which appears to be always allowed).  Additional privileges should be granted as needed.  For example:

```
permissions:
  actions: read
  contents: read
  pull-requests: write
```

Most workflows either use a single job, or all jobs share the same permissions, and should **only** define permissions once at the top-level.  If a workflow has multiple jobs with different permissions, apply the common least privileges at the top-level, and the necessary permissions in each job which needs more (job permissions do **not** inherit from the top-level).

## Suggestions
- Use `workflow_dispatch` wherever you can
  - Manually triggering a pipeline can make testing/debugging easier
  - Beware the different context objects available to the pipeline and don't couple to a specific one
- Naming jobs in a matrix 
  - Matrix UI improvements
- Composite Actions behavior is different from DevOps templates

# JS

## Guidelines
- Code is written in JavaScript instead of TypeScript
  - Significantly improves startup time
  - Recommended by `github-script` action
  - Encourages us to keep our code simple
  - With type checking and intellisense, the editing experience is similar
- Before merging, run "Format Document" (will be enforced in the future)

## Type Checking
- All JS files should start with header `// @ts-check` to enable type checking
- Functions called from `github-script` should start with the following, to set the argument types:
```js
/**
 * @param {import('github-script').AsyncFunctionArguments} AsyncFunctionArguments
 */
module.exports = async ({ github, context, core }) => {
```
- Additional type declarations can be added via [JSDoc](https://jsdoc.app/tags-type) comments
```js
const payload =
  /** @type {import("@octokit/webhooks-types").WorkflowRunCompletedEvent} */ (
    context.payload
  );
```

# PowerShell
- Error logging in `pwsh` 
  - To `$ErrorActionPreference` and `Write-Error` or not to `$ErrorActionPreference` and `Write-Host`?

# Disabling Actions in Forks
## Disable all Actions
![image](https://github.com/user-attachments/assets/c6daa759-dea5-4d2f-9cd6-de7384a8e114)

## Disable individual workflows
![image](https://github.com/user-attachments/assets/85fb934d-617f-44d4-a6d0-b0f38f160f9c)

# APIs

## List pull requests

https://docs.github.com/en/rest/pulls/pulls?apiVersion=2022-11-28#list-pull-requests

### Public
- https://api.github.com/repos/mikeharder/azure-rest-api-specs/pulls
- Browser: Success
- API: Success

### Private
- https://api.github.com/repos/mikeharder/azure-rest-api-specs-pr/pulls
- Browser: Fail
- API: Success

## List pull requests associated with a commit

https://docs.github.com/en/rest/commits/commits?utm_source=chatgpt.com&apiVersion=2022-11-28#list-pull-requests-associated-with-a-commit

### Public
- Base Repo
  - https://api.github.com/repos/mikeharder/azure-rest-api-specs/commits/87fb5a3969825eeca0f513a25528e319b102d942/pulls
  - returns empty list
- Head Repo
  - https://api.github.com/repos/mikeharder-org/azure-rest-api-specs/commits/87fb5a3969825eeca0f513a25528e319b102d942/pulls
  - returns list of PRs in base repo

### Private
- Base Repo
  - https://api.github.com/repos/mikeharder/azure-rest-api-specs-pr/commits/2164ff4c31a121ec7be36c6f5750377df8530dc9/pulls
  - returns 404 (both browser and API)
- Head Repo
  - https://api.github.com/repos/mikeharder-org/azure-rest-api-specs-pr/commits/2164ff4c31a121ec7be36c6f5750377df8530dc9/pulls
  - returns 404 (both browser and API)
- Fallbacks
  - List all PRs sorted by updated desc, take top 100 (or all, but may use a lot of quota), client-side filtering for head SHA
  - Search API (limit 30 req/min)

## Search
- Head Repo
  - https://api.github.com/search/issues?q=repo:mikeharder/azure-rest-api-specs-pr+state:open+type:pr+sha:2164ff4c31a121ec7be36c6f5750377df8530dc9
  - Browser: Fail HTTP 422
  - API: Success