# Hexaship

**Know what you're merging.**

A small delivery team for your coding agent. CLI and MCP server for Claude Code and Codex: plans, builds in a locked container, tests, reviews, and opens pull requests with a receipt of what was checked. Free and open source.

Hexaship works with the coding agent you already use. You ask for a feature or a fix. Hexaship builds it in a locked container, checks it, and opens a pull request. The pull request has a receipt: what passed, what failed, and what was not checked. Then it waits for your yes.

- Give it jobs from one or more projects. It runs two at a time by default and queues the rest.
- It can test and review your team's pull requests. It approves them only if you switch that on.
- Start jobs in the evening and leave your computer on. One agent builds, and a separate agent reviews.

## Install

```sh
curl -fsSL https://hexaship.dev/install.sh | bash
```

Hexaship runs on Linux and macOS.

You need a GitHub account, and Claude Code or Codex.

## How it works

1. You start a job: `hexaship build "add a page at /ping that shows pong"`.
2. An agent plans and builds the change in a box: a rootless container on your computer.
3. A second agent reviews it. Your build and tests run on that exact commit.
4. Hexaship opens a pull request with a receipt.
5. You read it and say yes. Your yes covers that one commit only.

Agents get no login. Your GitHub login and your AI login stay on your computer, outside the box. There is no Hexaship server, and Hexaship sends no usage data.

## Links

- Code: [hexaship/hexaship](https://github.com/hexaship/hexaship)
- Docs: [hexaship/hexaship/docs](https://github.com/hexaship/hexaship/tree/main/docs)
- Site: [hexaship.dev](https://hexaship.dev)
- Security reports: [SECURITY.md](https://github.com/hexaship/hexaship/blob/main/SECURITY.md)

Open source under the [Apache License 2.0](https://github.com/hexaship/hexaship/blob/main/LICENSE).
