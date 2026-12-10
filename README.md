# T3 Code — Multi-Project & Multi-Machine Fork

A clean, continuously rebased fork of [`pingdotgg/t3code`](https://github.com/pingdotgg/t3code) built for developers who run **dozens of small projects across multiple machines** rather than one large monorepo.

Upstream T3 Code moves fast and intentionally keeps its core surface minimal (and mostly does not accept large external feature PRs). This fork carries a curated set of multi-project, multi-machine, and desktop/mobile workflow additions on top of upstream `main`, kept as **one atomic, reviewable patch per feature** on [`local/stack`](https://github.com/chomamateusz/t3code/tree/local/stack/stack/patches) and automatically built by GitHub Actions into ready-to-install releases.

<p align="center">
  <img src="https://github.com/user-attachments/assets/ee376cc1-2eb0-4680-ab61-14bf385c687c" width="760" alt="Sidebar with always-visible project icon row, status badges, and machine filter" />
</p>

## Why a clean patch-stack fork?

- **Always rebased on upstream `main`:** Every addition lives as a single commit/patch in [`local/stack/stack/patches`](https://github.com/chomamateusz/t3code/tree/local/stack/stack/patches), applied cleanly onto fresh upstream `main` during CI builds — never a diverged long-lived fork.
- **Retired when upstream ships it:** Whenever upstream adds equivalent functionality, our patch is verified for parity and dropped.
- **Ready-to-install builds:** GitHub Actions publishes tested **macOS (Apple Silicon `.dmg`/`.zip`)** and **Linux (`x64` `.tar.gz`)** releases on [GitHub Releases](https://github.com/chomamateusz/t3code/releases/latest), with in-app updates pinned strictly to this fork.

---

## Feature Catalog

| Area | Highlights | Docs & Screenshots | Patches |
| --- | --- | --- | --- |
| **Project & Machine Filters** | Always-visible project icon row with live status badges, Show/Hide ("everything except these") mode, `+N` overflow badge, multi-machine filter, and new threads scoped to the active filter | [Read guide →](./docs/fork-features/project-and-machine-filters.md) | [`0005`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0005-Filter-the-sidebar-by-machine.patch), [`0007`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0007-Filter-the-sidebar-with-a-project-row.patch), [`0008`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0008-Start-new-threads-inside-the-sidebar-filter.patch), [`0022`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0022-All-machines-in-the-sidebar-filter-shows-every-machi.patch) |
| **Desktop Workspace Presets & Multi-Window** | Save & switch named presets (machines + Show/Hide project filters + multi-window layout), sync presets across all connected servers & mobile, configure iOS widget tiles & Quick Actions straight from Desktop, open any thread in its own window (`Cmd/Ctrl+Alt+O`), and restore open windows on restart | [Read guide →](./docs/fork-features/workspace-presets-and-windows.md) | [`0028`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0028-Open-a-thread-in-its-own-window.patch), [`0030`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0030-Restore-open-windows-on-desktop-restart.patch), [`0031`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0031-Save-and-switch-named-workspace-presets.patch), [`0033`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0033-Unselect-workspace-preset-on-filter-drift-while-keep.patch), [`0034`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0034-Sync-workspace-presets-across-servers-and-configure-.patch) |
| **Mobile Presets, Searchable Filters, iOS Widget & Quick Actions** | Synced multi-machine & Show/Hide multi-project presets on mobile, searchable multi-select filter sheets (replacing plain native dropdowns), configurable iOS Home Screen `Workspaces` widget (Small/Medium/Large with dynamic `Tile 1..6` picker + Desktop tile assignments), app-icon long-press Quick Actions, and deep links for Apple Shortcuts | [Read guide →](./docs/fork-features/mobile-presets-and-widgets.md) | [`0034`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0034-Sync-workspace-presets-across-servers-and-configure-.patch), [`0035`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0035-Mobile-workspace-presets-searchable-filter-sheets-sy.patch) |
| **Multi-Machine Ask-Only Links** | Let linked machines ask opted-in threads without granting full execution access: machine/project/thread opt-in levels, auto-settling answered Q&A threads, holding agent messages to snoozed/settled threads, and stock-client compatibility | [Read guide →](./docs/fork-features/multi-machine-ask-links.md) | [`0020`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0020-Ask-only-links-a-linked-machine-may-ask-opted-in-thr.patch), [`0023`–`0027`](https://github.com/chomamateusz/t3code/tree/local/stack/stack/patches), [`0029`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0029-Downgrade-ask-link-access-on-the-wire-for-stock-upst.patch) |
| **Sidebar & Quality-of-Life** | Full thread cards in grouped folders, pin/snooze/mark-unread/drag-reorder on sidebar cards, open remote terminal on another machine, send all queued messages at once, auto-release recovery-held queues, automatic image resize (2000 px), disable trackpad swipe navigation, all-time usage history | [Read guide →](./docs/fork-features/sidebar-and-quality-of-life.md) | [`0001`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0001-Resize-image-attachments-to-2000-px-before-upload.patch), [`0004`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0004-Show-all-time-usage-without-age-based-pruning.patch), [`0009`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0009-Snooze-threads-from-grouped-sidebar-rows.patch), [`0011`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0011-Turn-off-two-finger-swipe-navigation-in-Settings.patch), [`0012`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0012-Keep-assistant-replies-visible-when-tool-work-folds.patch), [`0014`–`0019`](https://github.com/chomamateusz/t3code/tree/local/stack/stack/patches), [`0032`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0032-Auto-release-recovery-held-queued-user-messages-and-.patch) |

---

## Install This Fork

Prebuilt artifacts are published automatically on [**GitHub Releases**](https://github.com/chomamateusz/t3code/releases/latest) (built by [`stack-build.yml`](.github/workflows/stack-build.yml) with GitHub build provenance attestations and `SHA256SUMS`).

### macOS (Apple Silicon)

1. Download `T3-Code-*-arm64.dmg` from the [latest release](https://github.com/chomamateusz/t3code/releases/latest).
2. Drag the app to `/Applications`.
3. Because fork builds use a self-signed certificate rather than Apple notarization, on first launch right-click → **Open** (or allow it in **System Settings → Privacy & Security**). Subsequent in-app updates come exclusively from `chomamateusz/t3code`.

### Linux (`x64` headless server / CLI)

Download `t3-*-linux-x64.tar.gz` and `SHA256SUMS` from the [latest release](https://github.com/chomamateusz/t3code/releases/latest), verify the checksum, unpack, and run `./t3 serve` (or `./t3 service install`).

### Building from source with the patch stack

The [`local/stack`](https://github.com/chomamateusz/t3code/tree/local/stack) branch holds the complete patch series and build scripts (see [`stack/README.md`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/README.md) for applying patches onto any upstream `pingdotgg/t3code` checkout).

---

## Upstream T3 Code

This repository is a fork of **[pingdotgg/t3code](https://github.com/pingdotgg/t3code)** (MIT license). For official releases, installation via Homebrew/winget/AUR/Nix, and upstream documentation, see the upstream repository:

- Official website & web app: [t3.codes](https://t3.codes) · [app.t3.codes](https://app.t3.codes)
- Official apps: [iOS App Store](https://apps.apple.com/us/app/t3-code-remote-claude-more/id6787819824) · [Google Play](https://play.google.com/store/apps/details?id=com.t3tools.t3code)
- Upstream Ideas & Discord: [Discussions](https://github.com/pingdotgg/t3code/discussions/categories/ideas) · [Discord](https://discord.gg/jn4EGJjrvv)
- Local upstream documentation in this repo: [docs/](./docs)
