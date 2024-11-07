This page is in progress. The following items are known and need to be expanded upon: 

## VS Code
Recommended Extensions:
- [GitHub Actions](https://marketplace.visualstudio.com/items?itemName=GitHub.vscode-github-actions)
- [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
- [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)
- [YAML](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml)

## Formatting
- [YAML syntax for Workflows](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions) - Files under `.github/workflows`
- [YAML syntax for Actions](https://docs.github.com/en/actions/sharing-automations/creating-actions/metadata-syntax-for-github-actions) - Files under `.github/actions`

### Guidelines
- Workflows and Actions should use the `.yaml` file extension (not `.yml`)
- Less is more, but make things nice
  - Don't set a property (like `id` or `shell`) unless it's useful
  - Do set a property (like `name`) if (and only if) it improves the log UI
- Sort properties approximately in the order listed in the documents above (and/or align with examples in GitHub docs)
- Before merging, run "Format Document With...Prettier" (will be enforced in the future)

## Naming jobs in a matrix 

Matrix UI improvements

## Use `workflow_dispatch` wherever you can

Manually triggering a pipeline can make testing/debugging easier. Beware the different context objects available to the pipeline and don't couple to a specific one. 

## Composite Actions behavior is different from DevOps templates

## Error logging in `pwsh` 

To `$ErrorActionPreference` and `Write-Error` or not to `$ErrorActionPreference` and `Write-Host`? 

