# gentesty-evaluation-action

[![GitHub Marketplace](https://img.shields.io/badge/GitHub%20Marketplace-gentesty%20Evaluation%20Action-blue?logo=github)](https://github.com/marketplace/actions/gentesty-evaluation-action)

Starts a [gentesty](https://gentesty.com) workflow from a GitHub Actions job, streams its logs into the job and fails
the step when a test case fails.

The action signs in with GitHub's own OIDC token. You store no gentesty secret in GitHub.

## Before you start

- Your gentesty workspace is on the **Business** or **Enterprise** plan.
- In gentesty, **Tasks › Webhooks › Create webhook configuration** names this repository as `<owner>/<repository>`.
  A workspace has one webhook configuration.
- **Tasks › Workflows › Add Workflow** selects the webhook and the test cases to run. **Copy URL** gives the workflow
  URL.
- gentesty support gives you the audience value of your workspace.

## Inputs

| Name          | Required | Description                                                             |
| ------------- | -------- | ----------------------------------------------------------------------- |
| `webhook_url` | Yes      | The workflow URL from gentesty, `https://<host>/inbound?id=<workflow>`. |
| `audience`    | Yes      | The OIDC audience your gentesty workspace expects.                      |

## Example

```yaml
name: gentesty evaluation

on:
    workflow_dispatch:

permissions:
    contents: read
    id-token: write # lets the action request a GitHub OIDC token

jobs:
    evaluate:
        runs-on: ubuntu-latest
        steps:
            - name: Run gentesty evaluation
              uses: gentesty/gentesty-eval-action@1.1.85
              with:
                  webhook_url: ${{ vars.GENTESTY_WORKFLOW_URL }}
                  audience: ${{ vars.GENTESTY_AUDIENCE }}
```

Pin a release tag; the [releases](https://github.com/gentesty/gentesty-eval-action/releases) list the current one.

## How it works

1. The action requests a GitHub OIDC token for the audience.
2. It connects to the workflow URL with that token. gentesty accepts the call only if the token comes from GitHub
   Actions, carries your workspace's audience and was issued for the repository named in the webhook configuration.
3. gentesty starts the workflow's test cases. Their logs appear in the job.
4. At the end gentesty sends a summary. If a test case failed, the step fails and lists the errors per run.

The runs also appear in gentesty's Run Overview and count towards your plan's usage like any other run.

## Troubleshooting

| What you see                                            | Cause                                                                                  | Fix                                                                                   |
| ------------------------------------------------------- | -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `OIDC environment variables are missing`                | The job may not request an OIDC token.                                                 | Add `id-token: write` under `permissions`.                                            |
| The connection is refused with `401`                    | The token is invalid, for example because the audience is wrong.                       | Check `audience` with gentesty support.                                               |
| The connection is refused with `403`                    | The repository differs from the webhook configuration, or the workflow does not exist. | Compare `<owner>/<repository>` with the webhook configuration and copy the URL again. |
| `Connection closed before summary message was received` | The connection ended before the runs finished.                                         | Check the runs in gentesty's Run Overview and start the job again.                    |
