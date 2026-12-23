---
name: plocks-setup
description: Install and configure @plocks/ui in an Expo or React Native app. Use for package setup, PlocksProvider, peer dependencies, Metro or Jest configuration, web color-scheme bootstrapping, built-in label translations, and connecting the @plocks/mcp-server docs server to a coding agent.
---

# plocks setup

Use the package manifest for the version being installed as the source of truth for peer dependencies. The library and its starter templates are pre-release; do not infer a package version or compatibility path from the prior brand.

## Choose a starting point

- For an Expo Router app on iOS, Android, and web, start from [expo-template](https://github.com/platform-blocks/expo-template).
- For one screen with minimal setup, start from [expo-min-template](https://github.com/platform-blocks/expo-min-template).
- For other targets, see the [template catalog](https://plocks.dev/getting-started/).

A template already wires the provider, native dependencies, Babel, and any platform-specific bootstrapping. For a hand-built app, follow the steps below.

## Manual setup

1. Install `@plocks/ui` and the required peers listed in [references/api.md](references/api.md). In Expo, use `npx expo install` for native dependencies so they match the SDK.
2. With Reanimated 4, install `react-native-worklets` and put `react-native-worklets/plugin` last in the Babel plugin list.
3. Wrap the app in `PlocksProvider`. It mounts the safe-area, overlay, toast, theme, and i18n services by default (`toast={false}` leaves toasts out). Mount `DialogProvider` inside it, with one `<DialogRenderer />` as its last child, only if `useDialog()` or `useSimpleDialog()` is used.
4. Render a `Text`, `Card`, and `Button` from `@plocks/ui` to verify the app and native dependencies resolve.
5. For Expo Router, bridge the plocks theme into React Navigation so navigator-owned headers and tab bars follow the same scheme. See [references/patterns.md](references/patterns.md).

Optional peers are installed when their corresponding feature needs them. Check the package manifest and the specific component before installing an extension. Other plocks packages (`@plocks/charts`, `@plocks/dates`, `@plocks/schedule`, `@plocks/code`, `@plocks/media`, `@plocks/carousel`, `@plocks/spotlight`, `@plocks/brands`, `@plocks/qrcode`, `@plocks/emoji-picker`) are separate imports.

## Dark mode

Pass `themeModeConfig={{ initialMode: 'auto' }}` to `PlocksProvider` to expose `useThemeMode()`. Its persistence adapter uses synchronous `get` and `set` methods. On statically rendered web pages, apply the stored mode in `app/+html.tsx` before hydration; use the web template's script as the reference. The default storage key and DOM classes are documented in [references/api.md](references/api.md).

## Testing

Use `jest-expo` for an Expo consumer app. Include `@plocks` in `transformIgnorePatterns` so Jest transforms package code, and use the worklets Jest resolver when Reanimated 4 is installed. Wrap rendered UI in `PlocksProvider`; it supplies zero safe-area insets in tests. See [references/patterns.md](references/patterns.md) for a minimal test, and the `plocks-testing` skill for web DOM tests, overlays and timers.

## When something fails

- `Unable to resolve module`: compare installed dependencies with `peerDependencies` and `peerDependenciesMeta` in the exact package version. A package marked optional may still be necessary for the component being rendered.
- Animation or worklet errors: check the installed Reanimated and Worklets versions and confirm the Worklets Babel plugin is last.
- Web light flash: check that the pre-hydration script reads the same storage key as `themeModeConfig` and stamps the color-scheme marker before React starts.

For a component outside this skill, use the [docs index](https://plocks.dev/llms.txt) and import it from its owning package.

## MCP server for coding agents

`@plocks/mcp-server` ships with the 0.5.0 release. It is a Model Context Protocol server that gives an agent the plocks documentation offline: the docs are bundled into the package as a snapshot of the release with the same version number, so it needs no network access, no API key and no copy of the library. It speaks MCP over stdio, is started by the MCP client, and needs Node.js 18 or newer.

```bash
claude mcp add plocks -- npx -y @plocks/mcp-server
```

Add `--scope project` to write it to the repository's `.mcp.json`. Cursor (`.cursor/mcp.json`), Claude Desktop (`claude_desktop_config.json`) and Windsurf read an `mcpServers` entry; VS Code (`.vscode/mcp.json`) uses a `servers` key with `"type": "stdio"`:

```json
{
  "mcpServers": {
    "plocks": { "command": "npx", "args": ["-y", "@plocks/mcp-server"] }
  }
}
```

Pin the snapshot to the version the app installs with `@plocks/mcp-server@0.5.0`. If `npx` cannot find the package, that release has not been published to npm yet; use the [docs index](https://plocks.dev/llms.txt) until it is.

All tools are read-only and return Markdown:

| Tool | Use it for |
| --- | --- |
| `list_components` (`package?`, `category?`) | Every component name, grouped by package |
| `list_hooks` (`category?`) | Every hook name, grouped by category |
| `get_component` (`name`, `include_inherited?`, `prop?`) | Description, import line, props with type and default, related hooks, demo ids |
| `get_hook` (`name`) | Import line and signature with its option and return types |
| `get_demo` (`id`, or `component` + `demo?`) | The source of one example, with the fixture files it imports |
| `search_docs` (`query`, `type?`, `limit?`) | Ranked components, hooks, demos and guides |
| `get_guide` (`topic?`) | `getting-started`, `theming`, `shared-props`, `icons`, `accessibility`, `localization`, `conventions`, `contributing`, `faq`, `changelog` |

`get_component` lists a component's own props in full and names the shared ones by interface; pass `include_inherited: true` for all of them. It also serves the resources `plocks://catalog`, `plocks://guides/{id}`, `plocks://components/{name}` and `plocks://hooks/{name}`. It covers `@plocks/ui` and the `charts`, `dates`, `schedule`, `code`, `media`, `carousel`, `spotlight`, `brands`, `qrcode` and `emoji-picker` packages.


## Built-in control translations

`DEFAULT_COMPONENT_MESSAGES` exports the English `plocks.*` catalog. Add
translated keys to PlocksProvider `i18nResources`; use `ComponentMessages` to
check key names. Explicit component labels override built-ins. Missing built-in
keys fall back to English. `createPseudoLocale()` expands and accents labels
without changing interpolation tokens. Set direction independently for RTL.

```tsx
import { PlocksProvider, type ComponentMessages } from '@plocks/ui';

const fr = {
  'plocks.next': 'Suivant',
  'plocks.step_of': '{{current}} sur {{total}}',
  'plocks.load_more': 'Charger plus',
  'plocks.countdown_days_one': '{{count}} jour',
  'plocks.countdown_days_other': '{{count}} jours',
} satisfies ComponentMessages;

<PlocksProvider locale="fr" i18nResources={{ fr: { translation: fr } }}>
  <App />
</PlocksProvider>
```

Labels that became translatable in 0.5.0:

| Component | Keys |
| --- | --- |
| `Tour` buttons and counter | `plocks.back`, `plocks.next`, `plocks.finish`, `plocks.skip`, `plocks.close`, `plocks.step_of` |
| `Menu.LoadMore` | `plocks.load_more` (and `plocks.loading` while loading) |
| `Stat` trend, for screen readers | `plocks.trend_up`, `plocks.trend_down` |
| `Stat.Countdown`, for screen readers | `plocks.countdown_days`, `plocks.countdown_hours`, `plocks.countdown_minutes` (plural keys), `plocks.countdown_less_than_minute`, `plocks.countdown_separator`, `plocks.countdown_labelled`, `plocks.countdown_complete` |
| Apply button of the `@plocks/dates` inputs | `plocks.apply` |

**Plural keys (0.5.0).** `t(key, { count })` looks for `key_<category>` first,
where the category is the locale's CLDR plural category for that count
(`zero`, `one`, `two`, `few`, `many`, `other`, from `Intl.PluralRules`), then
`key_other`, then the plain `key`. So a plural message is written as
`key_one` / `key_other` (plus `key_few`, `key_many` where the language needs
them) and read with the base key. On a runtime without `Intl.PluralRules`,
exactly 1 is `one` and everything else is `other`. `ComponentMessages` accepts
every category for the built-in plural keys.

The docs `/theming` designer exports a typed light/dark theme pair ready for
`<PlocksProvider theme={appTheme}>`.
