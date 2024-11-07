## Folder Structure
```bash
# Dev Dependencies for VS Code intellisense in github-script JS files
.github/package[-lock].json

# Composite Actions (preferred option for code reuse)
.github/actions/do-something/action.yaml
.github/actions/do-something/action.js (if using `github-script`, but prefer declarative YAML when possible)
.github/actions/util.js (code shared between actions)

# Workflows
.github/workflows/test-something.yaml
.github/workflows/test-something.js (if using `github-script`, but prefer declarative YAML or composite actions)
.github/workflows/util.js (code shared between workflows)

# Shared JS Libraries
.github/scripts/util.js (code shared between actions and workflows)
```

## VS Code Extensions
- [GitHub Actions](https://marketplace.visualstudio.com/items?itemName=GitHub.vscode-github-actions)
- [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
- [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)
- [YAML](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml)

## YAML
### Docs
- [YAML syntax for Workflows](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions) - Files under `.github/workflows`
- [YAML syntax for Actions](https://docs.github.com/en/actions/sharing-automations/creating-actions/metadata-syntax-for-github-actions) - Files under `.github/actions`

### Guidelines
- Workflows and Actions should use the `.yaml` file extension (not `.yml`)
- Less is more, but make things nice
  - Don't set a property (like `id` or `shell`) unless it's useful
  - Do set a property (like `name`) if (and only if) it improves the log UI
- Sort properties approximately in the order listed in the documents above (and/or align with examples in GitHub docs)
- Log as much as you can, but within reason
  - Do log anything you think might be useful to debug a problem in the future
  - Don't log anything verbose, unless it's useful
  - Don't log anything that might leak secrets
    - GitHub has some built-in protections (e.g. masking secrets), but treat them as defense-in-depth
  - Consider grouping log chunks to improve UI
  - Use `debug` when appropriate for verbose logs, but remember it's only useful for repros (not the original failure)
- Before merging, run "Format Document With...Prettier" (will be enforced in the future)

### Suggestions
- Use `workflow_dispatch` wherever you can
  - Manually triggering a pipeline can make testing/debugging easier
  - Beware the different context objects available to the pipeline and don't couple to a specific one
- Naming jobs in a matrix 
  - Matrix UI improvements
- Composite Actions behavior is different from DevOps templates

## JS

### Guidelines
- Code is written in JavaScript instead of TypeScript, which significantly improves the performance of small workflows

### Type Checking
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

## PowerShell
- Error logging in `pwsh` 
  - To `$ErrorActionPreference` and `Write-Error` or not to `$ErrorActionPreference` and `Write-Host`?
