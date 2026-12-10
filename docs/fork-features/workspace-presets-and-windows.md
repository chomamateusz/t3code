# Desktop Workspace Presets & Multi-Window Layouts

When you switch between unrelated contexts throughout the day (e.g., *Frontend + Mobile*, *Infra & Servers*, *Personal Apps*), re-picking machines, project filters, and secondary desktop windows every time is tedious.

## Named workspace presets

- **Save the whole working context:** A preset captures your selected machines, Show/Hide project filters, sidebar open/collapsed state, and optionally your full multi-window desktop layout (main window + every secondary thread window with its bounds, maximized state, route, and independent per-window filters).
- **One-click switching from the sidebar or Window menu:** Switch presets directly from the sidebar preset bar or the native macOS **Window** menu.
- **Apply filters only:** Each preset can also be applied in *filters-only* mode without touching your open windows, or configured per-preset with an **Include window layout** toggle.
- **Isolated secondary windows:** Secondary windows keep their own independent machine/project filters and sidebar state without overwriting the main window's defaults.
- **Persistent & cross-machine synced presets:** Preset definitions (name, machines, Show/Hide project filters, and mobile widget/Quick Action pins) sync across all connected writable T3 servers via `ServerSettings.workspacePresets` (LWW merge by `updatedAt` with deletion tombstones) so Desktop, Web, and Mobile share the same presets even when one machine is asleep. Multi-window bounds stay local per Mac keyed by preset ID.
- **Unambiguous filter drift:** Changing machine or project filters immediately clears the active preset name to neutral `Custom` / `Workspace presets` instead of looking like the old preset still applies, while keeping **Update "<preset>"** at the top of the preset menu.
- **Configure iOS widgets straight from Desktop:** In **Save workspace preset** and **Manage presets → Edit preset…**, assign any preset to **iOS Widget (`Auto` / `Tile 1`..`Tile 6` / `Hidden`)** and toggle **Pin to iOS Quick Actions** directly from your Mac.

## Independent thread windows & restart restore

- **Open any thread in its own window:** Pop out a conversation from the sidebar context menu, thread header, command palette, or `Cmd/Ctrl+Alt+O`.
- **Restore windows on restart:** Quitting and reopening the desktop app restores both the main window and secondary thread windows with their routes, screen positions, sizes, and filters.

## Patches on `local/stack`

- [`0028-Open-a-thread-in-its-own-window.patch`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0028-Open-a-thread-in-its-own-window.patch)
- [`0030-Restore-open-windows-on-desktop-restart.patch`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0030-Restore-open-windows-on-desktop-restart.patch)
- [`0031-Save-and-switch-named-workspace-presets.patch`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0031-Save-and-switch-named-workspace-presets.patch)
- [`0033-Unselect-workspace-preset-on-filter-drift-while-keep.patch`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0033-Unselect-workspace-preset-on-filter-drift-while-keep.patch)
- [`0034-Sync-workspace-presets-across-servers-and-configure-.patch`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0034-Sync-workspace-presets-across-servers-and-configure-.patch)
