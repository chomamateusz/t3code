# Project Icon Row & Multi-Machine Sidebar Filters

Designed for people running **20–30+ small projects across several machines**, where opening a dropdown to switch context dozens of times a day gets in the way and approvals outside the active filter are easy to miss.

Related upstream discussion: [pingdotgg/t3code#36370](https://github.com/pingdotgg/t3code/discussions/36370)

## Always-visible project icon row with status badges

<p align="center">
  <img src="https://github.com/user-attachments/assets/ee376cc1-2eb0-4680-ab61-14bf385c687c" width="760" alt="Three sidebars: all projects, working set with badges, and the same set narrowed to one machine" />
</p>

- **Always visible under Search:** Project icons sit directly below the machine selector and replace the hidden header dropdown, backed by the same stored project filter (no server or contract changes).
- **Status badges on every project — and on `+N`:** Each project icon shows live counts for threads waiting on you or actively running. Overflow projects roll into `+N`, which keeps its own aggregate status badge so you never miss an approval outside your active filter.
- **Flexible ordering:** Sort icons by pinned + name, latest activity, or custom manual order.

## Show mode vs. Hide mode ("everything except these")

<p align="center">
  <img src="https://github.com/user-attachments/assets/c107373b-58ed-44ec-ac01-70a1b75a8224" width="760" alt="All projects, single project click, multi-select Cmd-click, and Hide selected mode" />
</p>

- **Click** a project icon to focus on it (click again to clear).
- **⌘-click / Ctrl-click** to add or remove projects from your working set.
- **Hide mode (eye button):** Flip from *"show only selected"* to *"show everything except these"* to mute noisy long-running projects without archiving them. Show and Hide modes remember their own separate selections.

## Hover tooltips, `+N` search, and scoped New Thread

<p align="center">
  <img src="https://github.com/user-attachments/assets/9409f2df-8154-42cb-aa25-6aa26db7478d" width="760" alt="Hover tooltip with machines and counts, +N searchable list, eye menu, and filtered New Thread picker" />
</p>

- **Rich hover summary:** Shows which machines host the project, per-state thread counts, and the click legend.
- **Multi-machine filter:** Full-width machine selector directly below Search (visible when 2+ environments exist), with all machines checked when showing **All machines**.
- **Scoped New Thread:** Clicking **New thread** (`chat.new`) respects both the machine filter and Show/Hide project selection—starting immediately when one target matches or offering a narrowed picker with **All projects…** below.

## Patches on `local/stack`

- [`0005-Filter-the-sidebar-by-machine.patch`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0005-Filter-the-sidebar-by-machine.patch)
- [`0007-Filter-the-sidebar-with-a-project-row.patch`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0007-Filter-the-sidebar-with-a-project-row.patch)
- [`0008-Start-new-threads-inside-the-sidebar-filter.patch`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0008-Start-new-threads-inside-the-sidebar-filter.patch)
- [`0022-All-machines-in-the-sidebar-filter-shows-every-machi.patch`](https://github.com/chomamateusz/t3code/blob/local/stack/stack/patches/0022-All-machines-in-the-sidebar-filter-shows-every-machi.patch)
