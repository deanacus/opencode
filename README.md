# OpenCode Configuration

Personal configuration for [OpenCode](https://opencode.ai), an AI-powered coding assistant.

## Structure

```
.
├── opencode.json      # Main configuration
├── agents/            # Custom agent definitions
├── commands/          # Slash command definitions
└── skills/            # Loadable skill modules
```

## Configuration

`opencode.json` contains:

- **MCP Servers**:
  - `aikido` - Security scanning of code changes
  - `amplitude` - Product analytics (remote)
  - `atlassian` - Jira and Confluence (remote)
  - `chrome-devtools` - Browser automation and debugging
  - `context7` - Documentation lookup (remote)
  - `coralogix` - Logs, metrics and traces (remote)
  - `figma` - Design context from the Figma desktop app (local server)
  - `helix` - Security guidance for coding sessions (remote)
  - `launchdarkly` - Feature flag management (remote)
  - `mongo` - MongoDB operations (read-only, disabled)
  - `playwright` - Browser automation

## Commands

Slash commands available via `/command`:

| Command           | Description                                                  |
| ----------------- | ------------------------------------------------------------ |
| `/commit`         | Create atomic git commits with conventional commit messages  |
| `/gather-context` | Gather repository state and recent changes                   |
| `/research`       | Research topics using codebase analysis and external docs    |
| `/review-pr`      | Review a GitHub PR against its Jira AC and publish to the PR |
| `/start-ticket`   | Gather Jira context, claim the ticket, branch, and plan      |
| `/test`           | Write tests for code using TDD or verification mode          |

## Agents

Custom subagents for specialized tasks:

| Agent               | Description                                                             |
| ------------------- | ----------------------------------------------------------------------- |
| `codebase-explorer` | Finds files, locates code patterns, and analyzes implementations        |
| `pr-feedback`       | Addresses feedback from GitHub pull request reviews                     |
| `prompt-generator`  | Transforms plans into sequential, self-contained implementation prompts |
| `researcher`        | Fetches and analyzes web content for documentation and best practices   |
| `reviewer`          | Reviews code for correctness, maintainability, and best practices       |
| `tester`            | Writes comprehensive test suites in TDD or verification mode            |

## Skills

Loadable instruction modules that provide domain-specific workflows:

| Skill                 | Description                                                          |
| --------------------- | -------------------------------------------------------------------- |
| `aikido`              | Enforce mandatory security scanning for all code changes             |
| `code-review`         | 4-layer review methodology                                           |
| `frontend-design`     | Guidelines for creating distinctive frontend interfaces              |
| `gh-cli`              | Guidelines for using the gh cli to interact with Github              |
| `jira-ticket-context` | Load a Jira ticket plus its epic, linked issues and Confluence pages |
| `jira-workflow`       | Claim, add to sprint, transition, and (sparingly) comment on tickets |
| `publish-review`      | Instructions on publishing code review findings to a PR              |
| `testing`             | Comprehensive testing methodology                                    |

