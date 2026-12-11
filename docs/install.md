# Installation and updates

## Claude Code

From Claude Code:

```text
/plugin marketplace add antstudiocz/ant-marketplace
/plugin install ant@ant-marketplace
/reload-plugins
```

Or from a terminal:

```bash
claude plugin marketplace add antstudiocz/ant-marketplace --scope user
claude plugin install ant@ant-marketplace --scope user
```

Invoke SMART with `/ant:smart-prioritization` after installing the plugin.

### Standalone SMART for Claude

For local Claude Code, copy the [smart-prioritization folder](../plugins/ant/skills/smart-prioritization) to `~/.claude/skills/smart-prioritization/` and invoke `/smart-prioritization`. The folder contains everything SMART needs to work from the conversation alone. [Claude Code skills](https://code.claude.com/docs/en/skills)

For Claude chat with custom skills enabled, upload a skill ZIP rooted at `smart-prioritization/` containing `SKILL.md` and its complete `references/` folder. This includes the project context and personal journal instructions. [Claude custom skill installation](https://support.claude.com/en/articles/12512180-use-skills-in-claude)

SMART can use the agreed company goal you supply in the conversation. To verify the goal against company records, optionally [connect Ant Brain via MCP](../plugins/ant/skills/smart-prioritization/references/company-evidence.md#missing-evidence-or-connections).

## Codex

The current Codex CLI supports marketplace sources directly:

```bash
codex plugin marketplace add antstudiocz/ant-marketplace
codex plugin marketplace list
codex plugin add ant@ant-marketplace
```

Then install or enable `ant` from the configured marketplace using the CLI or Codex desktop Plugins Directory. For a repository-local marketplace, use the repo's `.agents/plugins/marketplace.json`; restart Codex or the desktop app after installing or updating. See the [official plugin packaging guide](https://developers.openai.com/plugins/build/plugins) for current CLI and desktop behavior.

Orchestrated implementation uses the repository's durable plan. Native Goal handling is optional unless explicitly requested or already established for the current task, so missing optional Goal support does not block otherwise-authorized work; an explicitly requested Goal remains pending until established and verified.

Cross-provider review requires an authenticated, verifiable route to the other model provider. The orchestrator checks provider/model identity and read-only capability for each review; it does not install another CLI, configure credentials, or change the route automatically. If no compliant route is available, the review gap remains visible and any required cross-provider review stays pending. A user-selected review workflow needs each of its named routes to be signed in and available on the host. The orchestrator verifies them and reports gaps rather than substituting another model.

If the installed CLI does not expose `codex plugin marketplace`, update it or use the desktop Plugins Directory. Do not edit `config.toml` by hand when the CLI can manage the source.

## Updates and verification

Claude Code:

```text
/plugin marketplace update ant-marketplace
/plugin update ant@ant-marketplace
/reload-plugins
```

Codex: refresh or upgrade the configured marketplace, then reinstall/enable the plugin and restart the host.

After a fresh session, verify that `implementation-orchestrator`, `deep-research`, `test-design`, `test-maintenance`, `merge-request`, `brand-design`, `ant-marketplace-release`, and `smart-prioritization` are exposed. Maintainers use the checks in [`AGENTS.md`](../AGENTS.md). The plugin is instruction-only and needs no runtime, migration, hook, or database setup.
