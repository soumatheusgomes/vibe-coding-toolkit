# Floo MCP

Connect an agent to Floo to build and run a production web app without leaving the coding workflow. Floo is a platform agents plug into to ship and run applications: hosting, Postgres, auth, scheduled jobs, and storage, managed through MCP. This is an optional remote MCP integration. Use it only when the service is chosen and access is authorized.

## Requirements and configuration

Use an MCP client that supports remote Streamable HTTP servers and an authorized Floo account. The server is hosted at `https://api.getfloo.com/mcp`; there is nothing to install locally. Authenticate with OAuth where the client supports it, or with a Floo API key sent as a bearer token. Keep the key in the environment variable `FLOO_KEY`; store no API keys, bearer tokens, or account sessions in versioned files. See the [Floo MCP guide](https://getfloo.com/docs/guides/mcp) for the current endpoint, authentication options, and tool list.

For Claude Code, merge a JSON entry like this into `.mcp.json`, or use the supported project-scoped command:

```json
{
  "mcpServers": {
    "floo": {
      "type": "http",
      "url": "https://api.getfloo.com/mcp",
      "headers": {
        "Authorization": "Bearer ${FLOO_KEY}"
      }
    }
  }
}
```

```bash
claude mcp add --scope project --transport http floo https://api.getfloo.com/mcp --header "Authorization: Bearer $FLOO_KEY"
```

Check current help and approve the project's MCP configuration when the client requests it.

For Codex, merge a TOML entry like this into the project's `.codex/config.toml`. Follow the client's project trust rules. `bearer_token_env_var` keeps the key in the environment instead of the file:

```toml
[mcp_servers.floo]
url = "https://api.getfloo.com/mcp"
bearer_token_env_var = "FLOO_KEY"
```

Reuse an existing equivalent connection instead of adding another logical server.

## Use and validation

The server exposes 40 tools covering the work around an app rather than only its code: create and deploy applications, provision and query managed Postgres, configure sign-in for people and agents, set secrets and environment variables, schedule jobs, store files, and read logs. In a coding workflow, that closes the loop the other tools in this toolkit leave open: the agent writes the code, runs the checks, and then deploys and operates the result through the same session.

```text
Use the project's Floo connection to deploy this app.
Confirm the target app and environment, deploy the current checkout,
and report the resulting URL and the latest log lines.
```

Validate in stages: parse configuration, confirm discovery, authenticate, enumerate tools, then perform a read-only query, such as listing apps or reading logs, against the intended account. Record **configured without execution** or **pending authentication** until live checks succeed; an endpoint or file alone is insufficient.

Deployments, database changes, new accounts, paid features, and external messages need their own task authorization. The API key scopes what the agent can do in the account; inspect account permissions and returned app data rather than treating a configured connection as an authorization boundary.

## Maintenance

The hosted service updates independently of the repository. Review current Floo and client documentation, authentication options, endpoint, and available tools when adopting or troubleshooting it. Revalidate a read-only query after meaningful changes and record client version, evidence, and pending access in the machine inventory or `docs/setup.md`.
