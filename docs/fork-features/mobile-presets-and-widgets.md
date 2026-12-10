# Mobile Workspace Presets, Configurable iOS Widget & Quick Actions

Brings multi-machine and multi-project workspace presets to `apps/mobile`—complete with a configurable iOS Home Screen launcher widget, app-icon long-press Quick Actions, and deep links for Apple Shortcuts—scoped entirely inside `apps/mobile` with zero server or contract changes.

*(All screenshots below come from an iOS Simulator running neutral demo data across two machines and four projects.)*

## 1. Multi-machine & multi-project filters on Home

Home filters expand from a single machine/project to **0..N machines and 0..N projects**, with a quick **Presets** switcher chip right in the filter bar.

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

## Source patch

- [`coderoad-ios/widgets-patch`](https://github.com/chomamateusz/t3code/tree/coderoad-ios/widgets-patch) (clean single commit on `apps/mobile`, 285 test files / 2330 tests passing).
