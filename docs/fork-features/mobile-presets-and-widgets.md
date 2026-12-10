# Mobile Workspace Presets, Configurable iOS Widget & Quick Actions

Brings synced multi-machine and Show/Hide multi-project workspace presets to `apps/mobile`—complete with searchable multi-select filter sheets, a configurable iOS Home Screen launcher widget, app-icon long-press Quick Actions, and deep links for Apple Shortcuts.

*(All screenshots below come from an iOS Simulator running neutral demo data across two machines and four projects.)*

## 1. Searchable multi-machine & Show/Hide multi-project filters on Home

- **Searchable native filter sheets:** Replaces plain native dropdowns for Environments and Projects with native sheets featuring instant search/autocomplete, multi-select rows that stay open across taps, and a **Show only / Hide selected** toggle matching Desktop 1:1.
- **Presets chip with clean drift behavior:** Changing filters manually immediately unselects the active preset chip (`Custom` / `Presets`) while keeping **Update "<preset>"** right at the top of the Presets menu.
- **Bidirectional Desktop ↔ Mobile sync:** Presets sync automatically across all connected writable T3 servers via `ServerSettings.workspacePresets` (with local SQLite caching for offline launch and widget publishing).

<p align="center">
  <img src="./assets/mobile-presets/03-home-preset-active.png" width="260" alt="Home filtered by the Full Stack preset (2 machines, 2 projects)" />
  &nbsp;&nbsp;
  <img src="./assets/mobile-presets/03b-home-presets-menu.png" width="260" alt="Home workspace presets dropdown menu" />
</p>

## 2. Create, edit, reorder & pin presets

Under **Settings → Workspace presets** (or **Presets → Manage presets…** on Home), you can save your current filter or create named presets spanning any combination of machines and projects, and toggle whether each preset appears in the app-icon long-press menu.

<p align="center">
  <img src="./assets/mobile-presets/01-preset-editor.png" width="260" alt="Workspace preset editor selecting multiple machines and projects" />
  &nbsp;&nbsp;
  <img src="./assets/mobile-presets/02-presets-list.png" width="260" alt="Saved workspace presets list" />
</p>

## 3. Configurable iOS Home Screen Widget (`Workspaces`)

Built on `expo-widgets` with dynamic WidgetKit configuration parameters (`Tile 1` through `Tile 6`, defaulting to `Auto`):

- **Small (2×2):** Dedicated single-preset launcher tile (place multiple side-by-side).
- **Medium (4×2):** 2×2 grid of independently clickable `<Link>` tiles.
- **Large (4×4):** 2×3 grid of up to 6 clickable tiles.
- **Dynamic Edit Widget picker:** Long-press the widget → **Edit Widget** to assign any saved preset, any paired machine, or **All workspaces** to each tile slot. Each tile also displays live active / needs-attention thread counts.

<p align="center">
  <img src="./assets/mobile-presets/05-home-widget.png" width="260" alt="Medium 2x2 Workspaces widget on iOS Home Screen" />
  &nbsp;&nbsp;
  <img src="./assets/mobile-presets/07-edit-widget-picker.png" width="260" alt="iOS Edit Widget dynamic tile picker listing saved presets and machines" />
</p>

## 4. App-icon long-press Quick Actions & Apple Shortcuts deep links

- **Long-press the app icon** on iOS or Android to jump straight into your top pinned workspace presets (includes a native `T3QuickActionLaunchSubscriber` to handle cold-start shortcuts reliably under Expo SDK 58's iOS scene lifecycle).
- **Deep links:** `<scheme>://home?preset=<id>`, `?envs=<id1,id2>&projects=<k1,k2>`, and `?all=1` work both from widgets/Quick Actions and from **Apple Shortcuts** (allowing arbitrary 1×1 Home Screen icons).

<p align="center">
  <img src="./assets/mobile-presets/04-quick-actions.png" width="260" alt="iOS Home Screen app-icon long-press Quick Actions showing pinned workspace presets" />
</p>

## Patches on `local/stack`

- [`0034-Sync-workspace-presets-across-servers-and-configure-.patch`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0034-Sync-workspace-presets-across-servers-and-configure-.patch) — shared `ServerSettings.workspacePresets` sync & Desktop iOS widget configuration.
- [`0035-Mobile-workspace-presets-searchable-filter-sheets-sy.patch`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0035-Mobile-workspace-presets-searchable-filter-sheets-sy.patch) — mobile presets, searchable multi-select filter sheets, Option A drift UX, configurable iOS `WorkspaceLauncher` widget & Quick Actions.
