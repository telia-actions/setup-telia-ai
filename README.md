# setup-telia-ai

Use the Telia AI Gateway from GitHub Actions without a secret. The action
installs `telia-ai` from your Telia AI portal, signs in as one of your services
with the job's OIDC token, and can point Claude Code, Codex or Copilot CLI at
the gateway.

Requests are charged to the service's billing code and count against its
budget.

## Before you start

1. In the Telia AI portal, create a service with a Managed Entra app.
2. On the service, open **Edit → Auth**, turn on **Allow GitHub Actions to sign
   in**, and enter the repository and the exact branch or environment the
   workflow runs from.
3. Copy the client ID from **Connect service**.

Use a runner that can reach the portal and the gateway. Telia's gateways are on
private addresses, so GitHub-hosted runners cannot.

## Usage

```yaml
permissions:
  id-token: write
  contents: read

jobs:
  review:
    runs-on: [telia-managed-small]
    steps:
      - uses: actions/checkout@v7
      - uses: telia-actions/setup-telia-ai@v1
        with:
          nexus-url: https://<your Telia AI portal>
          client-id: <the service's client ID>
          clients: claude
      - run: claude -p "Summarise the last commit"
```

The agent fetches its own tokens through `telia-ai token`, which exchanges a
fresh OIDC token each time, so jobs longer than an hour keep working.

Codex is set up as a profile of its own: run `codex --profile telia`. Claude
Code and Copilot CLI need nothing extra. Install the agent itself as usual,
for example `npm install -g @anthropic-ai/claude-code` after
`actions/setup-node`.

To call the gateway directly:

```yaml
      - id: telia-ai
        uses: telia-actions/setup-telia-ai@v1
        with:
          nexus-url: https://<your Telia AI portal>
          client-id: <the service's client ID>
      - run: |
          curl -fsS "${{ steps.telia-ai.outputs.gateway-url }}/v1/models" \
            -H "Authorization: Bearer ${{ steps.telia-ai.outputs.token }}"
```

## Inputs

| Input       | Required | Description                                                                 |
| ----------- | -------- | --------------------------------------------------------------------------- |
| `nexus-url` | yes      | The Telia AI portal the service lives on.                                   |
| `client-id` | yes      | The service's client ID, from Connect service.                              |
| `clients`   | no       | Agents to set up, separated by commas or spaces: `claude`, `codex`, `copilot`. |

## Outputs

| Output        | Description                                                                 |
| ------------- | --------------------------------------------------------------------------- |
| `gateway-url` | The gateway the service calls.                                              |
| `token`       | A gateway access token, masked in logs. Lasts about an hour; for longer jobs run `telia-ai token`. |

## When it fails

- **"The job has no OIDC token"**: add `permissions: id-token: write`.
- **"has no GitHub Actions access for this run"**: the service's GitHub access
  names another repository, branch or environment. The error quotes the
  subject this run presented; fix it under Edit → Auth. A job with
  `environment:` presents the environment, not the branch.
- **"serves a telia-ai without GitHub Actions sign-in yet"**: the portal's
  `telia-ai` is older than this action needs. Ask the Telia AI Platform team.

Nothing is stored except which app to sign in as, and `telia-ai` is installed
under the runner's temporary directory. Agent settings go where each agent
keeps them, in the runner user's home.
