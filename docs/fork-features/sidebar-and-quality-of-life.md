# Sidebar & Quality-of-Life Additions

Smaller daily-driver improvements kept as clean, single-purpose patches on top of upstream `main`.

## Sidebar ergonomics

- **Full thread cards inside grouped project folders** ([`0014`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0014-Show-full-thread-cards-in-the-grouped-sidebar.patch)) — consistent card layout and status detail in grouped mode.
- **One-click Pin on sidebar cards** ([`0019`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0019-Pin-a-thread-from-its-sidebar-card.patch)) — hover pin button right in the card's pin slot.
- **Snooze directly from grouped sidebar rows** ([`0009`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0009-Snooze-threads-from-grouped-sidebar-rows.patch)).
- **Mark threads read or unread from sidebar cards** ([`0015`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0015-Mark-threads-read-or-unread-from-sidebar-cards.patch)).
- **Drag-to-reorder threads inside project folders** ([`0016`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0016-Reorder-threads-inside-project-groups-by-dragging.patch)).

## Composer, queues & chat readability

- **Send every queued message at once** ([`0018`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0018-Send-every-queued-message-at-once.patch)) — flush a whole queue of follow-ups in one click.
- **Auto-release recovery-held queued messages** ([`0032`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0032-Auto-release-recovery-held-queued-user-messages-and-.patch)) — automatically resumes messages held across a server restart and surfaces a clear paused-queue banner when needed.
- **Keep assistant replies visible when tool work folds** ([`0012`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0012-Keep-assistant-replies-visible-when-tool-work-folds.patch)).
- **Resize large image attachments to 2000 px before upload** ([`0001`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0001-Resize-image-attachments-to-2000-px-before-upload.patch)) — prevents provider dimension rejections on retina screenshots.

## Desktop, remote & usage

- **Open a terminal on another connected machine** directly from a thread ([`0017`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0017-Open-a-terminal-on-another-connected-machine-from-th.patch)).
- **Disable two-finger trackpad swipe navigation in Settings** ([`0011`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0011-Turn-off-two-finger-swipe-navigation-in-Settings.patch)) — stops accidental back/forward jumps while scrolling horizontal diffs.
- **All-time usage history by default** ([`0004`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0004-Show-all-time-usage-without-age-based-pruning.patch)) — keeps scanned usage metrics without age-based pruning while still honoring explicit retention days.
- **Fork-locked updates & clean renderer caching** ([`0003`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0003-Accept-app-updates-only-from-the-configured-fork.patch), [`0006`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0006-Serve-the-desktop-renderer-without-stale-cached-bund.patch), [`0010`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0010-Load-a-newer-web-client-in-the-desktop-app-without-a.patch)).
