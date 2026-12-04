# marceltov — Claude Code plugin marketplace

A curated marketplace of the Claude Code plugins I actually use every day.

Most entries point at their upstream repository — nothing is forked or vendored. The exceptions are `ccp`, `playwright`, `notefeed` and `3dbruckner`, developed here under `plugins/` and distributed from this repo.

## Install

```bash
/plugin marketplace add Marceltov/claude-marketplace
```

Then install what you want:

```bash
/plugin install ccp@marceltov
/plugin install engineering-conventions@marceltov
/plugin install superpowers@marceltov
/plugin install context7@marceltov
/plugin install frontend-design@marceltov
/plugin install playwright@marceltov
/plugin install notefeed@marceltov
/plugin install 3dbruckner@marceltov
/plugin install skill-creator@marceltov
/plugin install superdesign@marceltov
/plugin install trilium@marceltov
/plugin install paperless-ngx@marceltov
/plugin install passageway@marceltov
/plugin install ponytail@marceltov
/plugin install i-have-adhd@marceltov
/plugin install notfair@marceltov
/plugin install mattpocock-skills@marceltov
```

Or browse interactively with `/plugin`.

## Updates

Every entry that points at another repository is pinned to a commit (`source.sha`). An hourly workflow (`.github/workflows/pin-plugins.yml`, also runnable by hand) moves the pin when the plugin's `version` changed, so installs, including those made through claude.ai, see the update within the hour. Our own plugins (engineering-conventions, trilium, trilium-llm-wiki, paperless-ngx, passageway) also start that workflow themselves when their `version` changes on `main`, so their update is pinned within a minute. A plugin ships a change by bumping its `version`. Why: [ADR 0010](docs/adr/0010-pin-github-plugins-by-sha.md), [ADR 0011](docs/adr/0011-our-plugins-start-the-pin.md).

## Plugins

| Plugin | What it does | Upstream |
| --- | --- | --- |
| `ccp` | Code Collaboration Platform: `ship-pr`, `resolve-conflicts`, `triage-issues` skills plus `/issues`, `/actions`, `/prs`, `/pr`, `/repo`, `/project` GitHub/GitLab view commands. | [this repo](plugins/ccp) |
| `engineering-conventions` | Marcel's engineering conventions, and the working rules every session gets at its start: small tool output, narrow reads and searches, no unasked subagents, short replies. Replaces the former `rules` plugin. | [Marceltov/engineering-conventions](https://github.com/Marceltov/engineering-conventions) |
| `superpowers` | Brainstorming, subagent-driven development, systematic debugging, red/green TDD, and skill authoring. | [obra/superpowers](https://github.com/obra/superpowers) |
| `context7` | MCP server that pulls version-specific library docs straight from source repos into context. | [Upstash Context7](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/context7) |
| `frontend-design` | Production-grade frontend interfaces that avoid generic AI aesthetics. | [Anthropic](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/frontend-design) |
| `playwright` | MCP server for browser automation and end-to-end testing: navigate pages, fill forms, click, take screenshots. Registered as `playwright` (visible window) and `playwright-headless` (no window, does not take focus). | [this repo](plugins/playwright) |
| `notefeed` | MCP server for [notefeed](https://notefeed.me): markdown notes and RSS. | [this repo](plugins/notefeed) |
| `3dbruckner` | 3D Bruckner's orders through the NoticeBox and Invoice Ninja connectors: a request becomes a filled draft quote, its email is drafted from the Invoice Ninja template, an accepted order is closed, a finished print's invoice email drafted and the shop's mail answered as drafts. Nothing sent without a yes. | [this repo](plugins/3dbruckner) |
| `skill-creator` | Create new skills, improve existing ones, and measure skill performance with evals. | [Anthropic](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/skill-creator) |
| `superdesign` | Design or redesign UI and marketing graphics on the Superdesign infinite canvas. | [Superdesign](https://github.com/superdesigndev/superdesign-skill) |
| `trilium` | Skills for working with your notes in Trilium Notes, plus the MCP connection to a running Trilium Notes MCP server. | [Marceltov/trilium-plugin](https://github.com/Marceltov/trilium-plugin) |
| `trilium-llm-wiki` | Builds and maintains an LLM wiki in Trilium Notes (Karpathy's pattern): sources in, linked summary, concept, entity and hub pages out, with query, lint and review. | [Marceltov/trilium-llm-wiki](https://github.com/Marceltov/trilium-llm-wiki) |
| `paperless-ngx` | Skills for Paperless-ngx: clean up the inbox, remove duplicates, unlock encrypted PDFs, search and edit metadata, plus the MCP connection to a running Paperless-ngx MCP server. | [Marceltov/paperless-ngx-plugin](https://github.com/Marceltov/paperless-ngx-plugin) |
| `passageway` | Retrieval for Claude over MCP: connectors feed your sources' passages to a local index; skills install and run the server, connect Claude Code, add sources and check its status. | [getpassageway/passageway](https://github.com/getpassageway/passageway) |
| `ponytail` | Lazy senior dev mode: YAGNI, stdlib first, no unrequested abstractions. | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) |
| `i-have-adhd` | ADHD-friendly output: next action first, numbered steps, no tangents. | [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) |
| `notfair` | Ads, analytics, SEO and GEO workflows (Google/Meta/TikTok Ads, GA4, Search Console, WordPress). | [nowork-studio/notfair-plugin](https://github.com/nowork-studio/notfair-plugin) |
| `mattpocock-skills` | Matt Pocock's engineering skills: grilling, spec/ticket flows, TDD, code review, domain modelling, prototyping, research. | [mattpocock/skills](https://github.com/mattpocock/skills) |

> The plugin upstream calls itself `notfair`, not `not-fair` — plugin names must match the upstream `plugin.json`, so that is the name used here.

## Updating

Plugins hosted elsewhere track their upstream default branch, so they are not pinned to a commit. To pull the latest versions:

```bash
/plugin marketplace update marceltov
/plugin update
```

To freeze a plugin instead, add a 40-character `sha` (and optionally a `ref`) to its `source` object in `.claude-plugin/marketplace.json`.

## Adding a plugin

Append an entry to the `plugins` array in `.claude-plugin/marketplace.json`. The `name` must match the `name` in the upstream plugin's `.claude-plugin/plugin.json`.

Source shapes used here:

```jsonc
// plugin developed in this repo, under plugins/
{ "source": "./plugins/thing" }

// plugin at the root of its own repo
{ "source": "github", "repo": "owner/repo" }

// plugin in a subdirectory of a monorepo
{ "source": "git-subdir", "url": "https://github.com/owner/repo.git", "path": "plugins/thing", "ref": "main" }
```

Validate before committing:

```bash
claude plugin validate .
```

## License

MIT — see [LICENSE](LICENSE). The plugins themselves are licensed by their respective upstream authors.
