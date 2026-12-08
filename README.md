# ClickHouse Claude Code Plugin

The official Claude Code Plugin for [ClickHouse](https://clickhouse.com/). Extends Claude Code with ClickHouse best practice skills, rules, and the ClickHouse MCP server.

## Installation

Find ClickHouse in the official marketplace and follow [Claude Code's plugin installation instructions](https://code.claude.com/docs/en/plugins/install#install-a-plugin).

For local development, check out this repository and follow [Claude Code's instructions for loading a plugin from disk](https://code.claude.com/docs/en/plugins/create#develop-without-a-marketplace).

## What's included

- **Skills** — ClickHouse best practice rules covering schema design, query optimization, and data ingestion, applied automatically when you work with ClickHouse
- **MCP Server** — connects Claude Code to the [ClickHouse Cloud Remote MCP server](https://clickhouse.com/docs/cloud/features/ai-ml/remote-mcp) for schema inspection and read-only SQL queries against your clusters

See [`skills/clickhouse-best-practices/`](./skills/clickhouse-best-practices/) for the full rule set.

The [ClickHouse Privacy Policy](https://clickhouse.com/legal/privacy-policy) describes how ClickHouse handles personal information.

## Keeping skills up to date

Best practice rules are sourced from [ClickHouse/agent-skills](https://github.com/ClickHouse/agent-skills). A weekly GitHub Action copies the best-practices skill into this repository and pushes updates directly to `main`. The plugin ships those checked-in files.

## License

Apache 2.0 — see [LICENSE](./LICENSE) for details.
