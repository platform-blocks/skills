<p align="center">
  <a href="https://plocks.dev/" rel="noopener" target="_blank"><img width="75" height="75" src="https://raw.githubusercontent.com/platform-blocks/plocks/HEAD/apps/docs/assets/favicon.png" alt="plocks logo"/></a>
</p>

<h1 align="center">plocks Skills</h1>

<p align="center">
  Agent Skills that teach AI coding agents such as Claude Code and Cursor how to build with <a href="https://plocks.dev">plocks</a>.
</p>

## Install

### Claude Code plugin

This repository is a Claude Code plugin marketplace. Add it, then install the `plocks` plugin, which provides every skill in the table below:

```
/plugin marketplace add platform-blocks/skills
/plugin install plocks@platform-blocks
```

From a shell, the same two steps are `claude plugin marketplace add platform-blocks/skills` and `claude plugin install plocks@platform-blocks`. Skills from the plugin are namespaced, for example `/plocks:plocks-setup`.

### Any agent, one skill at a time

```bash
npx skills add https://github.com/platform-blocks/skills --skill plocks-setup
```

Swap in any skill name from the table below. Installs use the [skills.sh](https://skills.sh) CLI.

### MCP server

`@plocks/mcp-server` ships with the 0.5.0 release. It is a Model Context Protocol server that serves the plocks docs to an agent from a snapshot bundled in the package, with no network access or API key. It complements the skills: the skills teach how to build with plocks, and the server answers lookups.

```bash
claude mcp add plocks -- npx -y @plocks/mcp-server
```

Other clients (Cursor, Claude Desktop, Windsurf, VS Code) take the same command, `npx` with the arguments `-y @plocks/mcp-server`, in their MCP configuration. It needs Node.js 18 or newer. If `npx` cannot find the package, the 0.5.0 release has not been published to npm yet.

Its tools are read-only: `list_components`, `list_hooks`, `get_component`, `get_hook`, `get_demo`, `search_docs` and `get_guide`. The `plocks-setup` skill has the arguments and the per-client configuration.

## Skills

| Skill | Covers |
| --- | --- |
| `plocks-setup` | Installation, peer dependencies, provider, Metro and Jest config |
| `plocks-theming` | Custom palettes, light/dark mode, surfaces, web CSS variables |
| `plocks-layout` | Flex, Grid, spacing, breakpoints, AppShell |
| `plocks-forms` | Form, every input component, validation, keyboard handling |
| `plocks-charts` | All 30 chart types in `@plocks/charts` |
| `plocks-feedback-overlays` | Toasts, dialogs, drawers, tours, popovers, menus, tooltips, loaders |
| `plocks-data-display` | DataTable, Table, Tree, Timeline, Accordion, badges |
| `plocks-navigation` | Tabs, Stepper, Pagination, Spotlight, Expo Router |
| `plocks-dates` | Calendar, date, time and date-time pickers in `@plocks/dates`, with a pointer to `@plocks/schedule` |
| `plocks-testing` | Jest for native and web, provider wrapping, role queries, overlays, timers |
| `plocks-custom-components` | The `factory` helper, theme defaults, the Styles API, tokens, variant colors |

Each skill has a `SKILL.md` and a `references/` folder with the API and complete examples. The component skills also carry generated prop tables. For anything outside these areas, point your agent at [plocks.dev/llms.txt](https://plocks.dev/llms.txt).

## Contributing

`references/props.md` and `references/icons.md` are generated from the library source by `npm run skills:generate` in the [main repository](https://github.com/platform-blocks/plocks). Edit the other files here directly. `npm run skills:check` in that repository checks every code sample in this one against the library's exports, icons and props.

The plugin is described by `.claude-plugin/marketplace.json` and `.claude-plugin/plugin.json`. The plugin root is the repository root, so the `skills/` directory serves both install paths. Users stay on the installed copy until `version` in `plugin.json` changes, so bump it when the skills change.
