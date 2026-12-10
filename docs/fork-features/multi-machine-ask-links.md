# Multi-Machine Ask-Only Links

When you connect multiple T3 Code servers across machines (for example a laptop, a build Mac, and a home Linux box), full remote execution access is often more privilege than you want just to let an agent ask another machine's thread a question.

## Key capabilities

- **Ask-only link access level:** Grant a linked environment read/ask access to opted-in threads without granting full command execution or project write access on the host.
- **Three-level opt-in hierarchy:** Control **Answer linked questions** per machine (**Settings → Environments**), per project (including per-machine controls for projects checked out on multiple hosts), or per individual thread—with clear machine names in every menu.
- **Auto-settle answered Q&A threads:** Single-question, tool-less question threads settle automatically once answered so they don't clutter active lists.
- **Quiet snoozed & settled threads:** Hold incoming agent messages targeting snoozed or settled threads instead of silently waking them up.
- **Stock upstream client compatibility:** Downgrades ask-link metadata cleanly on the wire so unmodified upstream mobile/web clients connect without schema errors.

## Patches on `local/stack`

- [`0020-Ask-only-links-a-linked-machine-may-ask-opted-in-thr.patch`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0020-Ask-only-links-a-linked-machine-may-ask-opted-in-thr.patch)
- [`0023-Answer-linked-questions-by-machine-project-or-thread.patch`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0023-Answer-linked-questions-by-machine-project-or-thread.patch)
- [`0024-Name-the-machine-in-Answer-linked-questions-menus.patch`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0024-Name-the-machine-in-Answer-linked-questions-menus.patch)
- [`0025-Settle-question-threads-when-their-answer-ends.patch`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0025-Settle-question-threads-when-their-answer-ends.patch)
- [`0026-Set-Answer-linked-questions-per-machine-from-the-pro.patch`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0026-Set-Answer-linked-questions-per-machine-from-the-pro.patch)
- [`0027-Hold-agent-messages-to-snoozed-or-settled-threads.patch`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0027-Hold-agent-messages-to-snoozed-or-settled-threads.patch)
- [`0029-Downgrade-ask-link-access-on-the-wire-for-stock-upst.patch`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0029-Downgrade-ask-link-access-on-the-wire-for-stock-upst.patch)
