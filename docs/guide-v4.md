# vBookmarks 4.0 Feature Guide

> [中文版](guide-v4.zh.md) | Applies to 4.x (Chrome 114+).
> Covers: the view system, the full keyboard model, a per-view walkthrough, the command palette, **how to get the classic look back**, and settings backup.

## Contents

1. [The view system](#1-the-view-system)
2. [Full keyboard reference](#2-full-keyboard-reference)
3. [The views, one by one](#3-the-views-one-by-one)
4. [Command palette](#4-command-palette)
5. [Getting the classic look and feel back](#5-getting-the-classic-look-and-feel-back)
6. [Settings backup & migration](#6-settings-backup--migration)
7. [Privacy notes](#7-privacy-notes)

---

## 1. The view system

4.0 grows the popup from "one tree" into **seven views** behind an icon tab strip (4.1.0 added Tab groups):

![View tab strip across themes](images/guide/tabs-themes.png)

| View | What it does | Jump key |
|---|---|---|
| Tree | The classic hierarchical bookmark tree (startup view) | `Alt+1` |
| Search | Dual-zone search: history on top, results below | `Alt+2` |
| Tab groups | Every window's tabs and Chrome tab groups, next to your bookmarks | `Alt+3` |
| Staging / Recent | The staging workbench (inbox + your groups) over the recently-added list | `Alt+4` |
| Stats | Local visit statistics + a recently-visited section | `Alt+5` |
| Dead links | Dual-channel dead-link scanner with pause/resume | `Alt+6` |
| Duplicates | Duplicate cleaner with six keeper strategies | `Alt+7` |

(Jump keys are `Alt+1…7` over the visible views. `Ctrl/Cmd+1…7` is the legacy twin and still works where the browser lets it through — Chrome's popup/side panel — but Edge reserves `Ctrl+1…8` for its own tab switching, so `Alt` is the portable form.)

(Tabs carry one 16px line icon per view plus a localized label; on narrow widths the label hides and the icon stays.)

(**Availability is graded by display area**: the popup and the side panel show all seven views on the tab strip by default, with an opt-in option `tuckViewTabs` (off by default) to tuck the three cleanup views — Stats / Dead / Duplicates — behind a trailing `⋯` overflow whose badge aggregates their danger counts. `Alt+number` and the command palette work unchanged. The standalone workbench's left rail lists all seven with labels.)

- **Badges**: the count on a tab tracks that view's pressing items (dead marks, dupe groups, tracked pages), refreshed live; turn them off with *Show count badges on the view tabs* (`showTabBadges`).
- **Visibility**: Settings → the *Views* group hides (or fully disables) each feature view — Tab groups/Staging/Stats/Dead/Duplicates — individually, or the whole strip — see [§5](#5-getting-the-classic-look-and-feel-back).
- **Popup vs side panel**: both reopen on the view you left — the popup because *Remember the last active view* (`rememberView`) is on by default (turn it off to always boot on the tree), the side panel (opt-in via `openInSidePanel`, `Alt+Shift+B`) always, ready to be an always-on workspace. Closing the side panel via the toolbar toggle hands control straight back to the popup — the service worker learns of the close instantly (Chrome 142+) or probes with an alarm (114–141). Reopening also restores **where the focus was** — the search box, a header button, a view tab, a toolbar control or the exact list row (gated by *Remember previous state*: with that option off every open starts completely fresh).

## 2. Full keyboard reference

4.0 uses **one keyboard model everywhere**: the muscle memory from the tree works identically in the six other views, and the model re-flows itself over your settings — hide the tab strip, disable views or header buttons, and every key keeps working on what remains, nothing to relearn. The complete design (laws, Esc layering, the option-combination matrix) lives in [keyboard-model.md](keyboard-model.md); this section is the practical manual.

### 2.1 Focus zones

Arrow keys walk the popup exactly the way the eye scans it — `↓`/`↑` move between visual layers, `←`/`→` move along the current one:

```
┌ Header: search box → ☆ quick-add → ⚙ tools ┐  ←/→ walk the row · ↓ to the tabs
├ (banner, only while shown — Tab reaches it) ┤
├ Tab strip: seven view tabs                    ┤  ←/→ switch · ↑ box · ↓ next rung
├ Toolbar: atop Stats/Dead/Duplicates         ┤  ←/→ walk controls · ↑ tabs · ↓ list
├ List: the active view's rows                ┤  ↑ past the top → toolbar (or tab)
└─────────────────────────────────────────────┘
```

- **`↓` in the search box** lands on the current tab; **`↓` again** enters the next rung down: Stats/Dead/Duplicates stop at the **in-list toolbar's** first control first, and only a further `↓` enters the list (at its remembered row); the tree/search/recent views have no toolbar and go straight to the list.
- **`↑` past the first row** crosses to the toolbar (to the current tab when there is none); **`↑` on the toolbar** reaches the tab; **`↑` again** the search box. (Hiding the tab strip flows the chain through the remaining rungs directly.)
- **`←`/`→` on the toolbar** walk every usable control in reading order and wrap around at the edges (RTL mirrors); the header row stays non-cycling because the search box's caret editing takes priority. **Dropdowns** (the Duplicates strategy/scope) follow their own protocol: on the closed trigger `↓` (`Enter` or `Space`) opens the list and focus moves to the current option, while `↑` leaves the toolbar upward; inside the list `↑`/`↓` move between options (`Home`/`End` jump to the first/last usable one), `→` (`Enter` or `Space`) applies and closes, `←` (or `Esc`) cancels — closes, keeps the current choice and returns focus to the trigger — and `Tab` applies and moves on to the next control. On buttons and checkboxes `↑`/`↓` leave the rung.
- The toolbar re-renders together with the list (sort toggles, scan progress, regrouping) — **focus is restored in place**, never lost.
- **`→` on the header row** — once the caret is at the end of the text — leaves the box for the quick-add star, then the tools button; **`←`** walks back and parks the caret at the end, ready to type. RTL locales mirror both.
- **`Tab` works too**: `Tab` / `Shift+Tab` cycle the same regions — header controls → the banner's buttons (only while it is up) → tab strip → the active view's in-list toolbar (Stats sort, Dead scan controls, Duplicates strategy) → the list rows — then wrap around. Menus, dialogs and the palette keep their own local `Tab`.
- **Focus memory**: leaving a list for the tab strip or header and coming back lands on the row you left, not the top.
- **Search view focus**: on the popup and side panel, `↓` from the search box stops on the active view tab before entering the tag rail / history / results (and `↑` returns through it); the standalone workbench jumps straight from the search box into results/history.

### 2.2 Universal keys (tree + every list view)

| Key | Action |
|---|---|
| `↑` `↓` | Move the selection (past the first row, `↑` crosses to the view's toolbar, or the tab strip) |
| `Home` / `End` | First / last row (Mac: `Cmd+↑` / `Cmd+↓`) |
| `PageUp` / `PageDown` | Scroll one viewport |
| `Enter` / `Space` | Open (`Ctrl/Cmd+Enter` new tab; `Shift+Enter` new window) |
| `→` | Open the row's context menu (on a tree folder: expand first) |
| `←` | Close the context menu (on a tree folder: collapse / go to parent) |
| `F2` | Rename / edit |
| `Delete` (Mac: `Cmd+Backspace`) | Delete — **undoable** (toast → Undo; non-empty folders ask first) |
| Letters/digits | Tree & search views: type-ahead filtering (500 ms rolling buffer) |
| `Ctrl+F` | Focus the search box |
| `Esc` | Layered exit, see §2.4 |

Inside every context menu (all menus are keyboard-bound — including the separator menu's "remove separator" entry): `↑`/`↓` cycle through the items, `Home`/`End` jump to the first/last usable one, `→`/`Enter`/`Space` execute and close — focus returns to the owning row — and `←`/`Esc` cancel and close the same way (RTL mirrors the arrows).

### 2.3 View-specific and jump keys

| Key | Where | Action |
|---|---|---|
| `R` | Search/Staging/Dead/Duplicates | **Reveal in tree** |
| `K` | Duplicates | Pin the focused row as the group's **keeper** |
| `M` | Dead links | Toggle a **dead mark** (the red ✕ syncs across all views) |
| `M` | Search (a row focused) | Toggle the focused row's **tag mark** — the mark-visibility hover button's keyboard twin |
| `Alt+1…7` | Anywhere outside open dialogs/palette | Jump to the Nth visible view (`Ctrl/Cmd+1…7` is the legacy twin — works on Chrome's popup/panel, but Edge reserves `Ctrl+1…8` for browser-tab switching) |
| `Delete` / `Cmd+Backspace` (Mac) | Tab groups | Close the focused tab (or the selection) — confirm-gated, a tab close has no undo |
| `Ctrl/Cmd+K` | In the popup | Command palette |
| `Ctrl/Cmd+Shift+K` | Global (any page) | Raise the popup with the palette open |
| `Ctrl/Cmd+D` | In the popup | Quick-add the current page (opens the edit dialog if already bookmarked) |
| `Alt+Shift+S` | Global (any page) | Quick-add the current tab straight into the quick-add folder |
| `Alt+Shift+B` | Global | Open the side panel |

On the tab strip itself: `←` `→` switch and activate (mirrored automatically in RTL locales), `Home`/`End` focus the current view's first/last row — they no longer jump between tabs, and with no rows focus stays on the tab — `↑` to the search box, `↓` into the view's toolbar (or the list when there is none).

View switches work even while the search/filter box has focus — only a modal dialog or the open command palette intercepts `Ctrl/Alt+digit`.

### 2.4 The Esc layer cake

`Esc` always peels exactly one layer, never everything:

```
open dropdown / tag suggest panel → dialogs → context menu → command palette
             → passive banner (dismiss = "Later" / session ×)
             → floating inspector card (narrow standalone)
             → view-level transient (cut clipboard; Tab groups/Dead/Duplicates/Stats:
             clear instant filter, then exit selection mode; Dead: proxy panel /
             marked banner / pause-resume scan; Search: selection / tag rail;
             Staging: selection / guide banner) → expanded `+n` chips
             → clear the search query → back to the tree → close the popup
```

Example: one `Esc` during a dead-link scan pauses it (press again to resume) — your search query is untouched.

### 2.5 Palette keyboard

`↑↓` select; `Enter` executes; `→` opens the context menu on bookmark rows (on a custom command row it opens the command's own edit/delete menu); keep typing to narrow; `Esc` closes. Clicking elsewhere closes it automatically. Closing that menu (`←`/`Esc`) returns focus to the input. `Tab` is trapped inside the panel as a **two-stop cycle** — input box ⇄ the bottom close bar — so focus can't wander out and dismiss the panel; result rows carry `tabindex="-1"` and never join the `Tab` order.

## 3. The views, one by one

### 3.0 Tree — the home view

The classic hierarchical tree (startup view). It is where most organizing happens, and its folder/bookmark context menus (right-click or `→`) carry three mechanism groups worth knowing about:

- **Folder sorting** — *Sort by name* / *Sort by date added* sort instantly (recursive folders append "(recursive)"; the persisted `sortOptions` apply), while *Sort options…* fine-tunes; the same settings live on the options page → **Sorting** group. Sorting **physically reorders** the bookmarks, so it survives restarts — and every sort is undoable via a toast.
- **Tab groups** — *Open all as a tab group* creates/joins the group **in the service worker**, so closing the popup can't abort it; **…and set name/color** opens a new-group dialog (title + nine Chrome-style colors), and *open into an existing group* picks one of your current tab groups. Old Chrome or a vanished group degrades to a plain open.
- **Root folders** — the actions Chrome refuses on a root (rename, delete, add before/after, separator) are disabled in the menu instead of erroring; adding *inside* the folder and opening stay enabled.

### 3.1 Search — the dual zone

![Search dual zone: history above, results below](images/guide/search-dualzone.png)

- **Top zone · recent searches** (MRU 10): each row shows the query, its result count and a relative timestamp.
  - Recorded only at meaningful moments (no prefix spam): pressing `Enter` to search, opening a result, or leaving the view.
  - **Re-run**: click, press `Enter` on a selected row, or `→` / right-click → *Search again*.
  - **Remove**: the row's trash button (the same line-art icon as dead-link deletes, revealed on hover/focus), the `Delete` key (Mac: `Cmd+Backspace`), or the `→` context menu; the header's *Clear* wipes all.
- **Bottom zone · results**: leave the view and come back — the query, the results and the scroll position are **all still there**.
- Related settings: `searchAfterEnter` (search on Enter instead of live), `searchHistoryEnabled` (off = stop recording **and wipe the stored history**).

### 3.2 Tags — labels that cut across folders

Tags are colored labels a bookmark can wear several of, independent of which folder it lives in — for "belongs to *work*" across folders, project slices, reading states. The nine colors are Chrome's own tab-group palette, so "the blue tag" means the same thing here as it does in the browser.

- **Tagging**: right-click a bookmark → *Add tags inside…* (the flyout lists every tag, uncapped); the hover ✚ on search/staging rows; or batch-tag a multi-selection. The picker creates new tags in place — type a name, the create row appears, auto-colored.
- **On rows**: tagged bookmarks show their tags as chips in your pick of six styles — soft pill, solid pill, outlined pill, `#`-text, plain dots, or off (Settings → *Tags*). A `+n` chip expands the overflow in place; hovering a row always lists all its tags in the tooltip. Click any chip to filter.
- **Search grammar**: type `#` for the suggestion panel — an autocomplete over your tags feeding member lists. `#a #b` intersects, `-#a` excludes, `#!` lists the untagged, and tag queries AND with the field tokens (`#work site:github.com`). A co-tag strip above the results suggests what the hits share.
- **Visibility is yours**: by default only rows you've marked-to-show wear chips; the tag flyout, the picker's checkbox and the toast's *Show now* are the explicit switches (a per-bookmark hide mask can quiet a single row too).
- **The manager**: `/tags` in the palette (or Settings → *Tags* → *Manage*) opens a master–detail page — WYSIWYG pills, member panel with bulk moves, rename with merge-on-conflict, folder pours, import/export.
- **Across devices**: tags ride bookmark guids through Chrome sync. On Chrome < 138 they stay strictly local and promote automatically once the browser upgrades — nothing is lost either way.

### 3.3 Tab groups

Your whole browser session next to your bookmarks: every window's tabs in real order, grouped tabs nested under their Chrome tab group (color dot/band/line per the *group color style* option), ungrouped tabs as plain rows, the current tab flagged.

- **Row actions**: activate, pin/unpin, sleep/wake, close — from hover buttons, the `→` context menu, or the keyboard. Group heads add rename, move-to-new-window, ungroup, and *save as bookmark folder* (the folder remembers the group's color and title; *open as tab group* restores the look).
- **Instant filter**: the toolbar's filter box narrows the list by title/URL as you type — folds stay open while filtering so no hit hides, `Esc` clears the box.
- **Selection mode** batches group-new / open-into-existing / close / sleep over any mix of tabs; selecting already-grouped tabs asks **copy or move** first.
- **Recently closed groups** sit at the bottom (depth configurable 5–50 in Settings → *Tab groups*): reopen a whole group, or restore / bookmark / forget individual tabs.
- **Collapse sync**: with the toolbar's sync switch on, folding a group here folds the browser's group too.
- **Bookmarks bridge**: a tab row's ★ files it into your quick-add folder; selected tabs can be bookmarked into any folder via the folder-picker dialog.

### 3.4 Staging

![Staging workbench](images/guide/view-recent.png)

The former *Recent* tab is now the **staging workbench**: a scratch desk for links you're not sure about yet, with the recently-added list folded in below. The top is your staging list — an *inbox* bucket of unstaged/unbookmarked items plus the groups you build yourself. Rows are dual-state: a solid ★ means the item is bookmarked, an outline ☆ means it's merely parked in staging. Below sits the foldable recent-adds section, still grouped **Today / This week (7 d) / This month (30 d) / Older** with the same tail labels as before.

- **Groups are yours to build**: collapsible group heads, drag rows between groups, drag group heads to reorder. A group head's menu offers select-all-in-group, save-to-folder, copy the list, dissolve, and delete.
- **Selection mode**: `Space` on a row (or the toolbar button) starts multi-select; batch actions cover open, favorite, group, move/copy-to, copy-links, tag, delete and remove-from-staging.
- **Shortcut bar**: a strip of favorite move-to-folder chips (editable) across the views for one-click filing.
- **Send to staging** from the context menus, tab-groups rows, and the stats view drops anything onto the desk.
- **Keyboard**: the same arrow / `Space` / `Esc` grammar as every other view (standalone grid cards support 2D `↑↓←→` navigation); `Delete` (Mac: `Cmd+Backspace`) removes a row from staging — with undo. Most destructive actions leave a toast with undo.

### 3.5 Stats

![Stats view](images/guide/view-stats.png)

- **Where counts come from**: ① bookmarks you open from this extension (popup/panel/search/any view); ② a background collector that notices navigations to bookmarked URLs from anywhere else — deduplicated, so one open never counts twice.
- Rows show a count pill, foreground **dwell time** pill, and a relative "last visited"; sort by **count**, **recency**, or **dwell time** (persisted).
- **Instant filter**: the filter box narrows stats rows by title/URL as you type in both idle and selection modes; `Esc` clears it.
- **Selection mode**: multi-select rows for batch open, favorite/unfavorite, staging, copy links, **batch tagging** (on bookmarked rows; history-only selections keep the tag button disabled), and delete.
- **Recent visits merge into one list**: with history on, bookmarked history rows merge into the main list wearing a solid ★ and their visit count in the pill; the toolbar's **Show unbookmarked** checkbox (`statsShowUnbookmarked`) brings in the rest — one-click ☆ files them, counts come from live visit stats. The row end reads right-to-left: star → count/dwell pills → time. First use requests the optional `history` permission — decline and history rows simply never appear.
- **Privacy switches**: turning off *visit statistics* stops all recording instantly; both the view footer and the options page have a confirm-gated *Clear statistics* button.

### 3.6 Dead links

![Dead-link view](images/guide/view-dead.png)

- **Start**: the empty state tells you how many bookmarks will be scanned. Results **stream in row by row**.
- **Runs in the background**: the scan lives in the service worker, not the page — close the popup or side panel mid-scan and it keeps going; reopen to a live mirror of the progress (an interrupted run even resumes itself after a browser restart). Canceling restores the last completed snapshot, and a finished scan paints instantly on the next open.
- **Control**: `Esc` pauses/resumes without losing progress; the **Rescan** button stays on the toolbar even after a clean scan (zero dead rows).
- **Live but quiet**: progress ticks repaint the list **without touching your scroll position or focus** — scrolling deep into the results mid-scan no longer snaps back to the top.
- **Backup first**: the first visit shows a risk banner (bulk changes ahead) with a link to Chrome's own backup & restore guide; *Don't show again* silences it until the next major or minor version (patch updates stay silent), the × for the session.
- **Dual channel**: direct fetch first; on failure your own **proxy server** (http/https/socks5) gets the final say — add it from the proxy strip above the list or in the options page's *Dead scan* group (the address is saved only after a reachability probe passes; unreachable servers are rejected). With no proxy set, the strip's hint can be dismissed with × and brought back from the options page. **Dead** (red) and **Blocked** (amber) are different badges — "down for everyone" vs "just blocked here".
- **Filter**: All / Dead only / Blocked only, each segment with its live count (e.g. All 2 · Dead 1 · Blocked 1), plus an **instant filter** box that narrows rows by title/URL in both idle and selection modes (`Esc` clears it).
- **Marks**: `M` or the row button flags a link; the red ✕ follows it into the tree, search, recent and stats views. Bulk mark/unmark lives in the toolbar (confirm-gated).
- **Selection mode**: the toolbar's *Select* swaps the idle controls for a batch bar — *All / Invert / Clear* over the filtered rows, then *Mark selected* / *Unmark selected* in one shot (no extra confirm: the explicit selection is the confirmation), **batch tagging** (*Tag selected*), staging, or copying the selection's titles + URLs to the clipboard. `Esc` exits the mode.

![Dead-link selection mode](images/guide/dead-select.png)
- **Batch delete**: the toolbar's red *Delete all* removes every row in the current filter — the confirm shows the exact count, and under *All* that includes blocked rows (reachable through your proxy, likely still alive); Undo restores only the most recent deletion. In selection mode *Delete selected* removes just the chosen rows — both run serially through the undo chain and end in one summary toast.
- **Tuning** (options page → *Dead scan* group): concurrency 1–16 (default 4), timeout 2–30 s (default 8).

### 3.7 Duplicates

![Duplicates view](images/guide/view-dupes.png)

- **What counts as a duplicate**: URLs are normalized before grouping — tracking parameters (`utm_*`/`fbclid`/`gclid`) stripped, `#hash` dropped, root trailing slash folded; the toolbar's *Ignore http/https differences* checkbox merges scheme variants.
- **Backup first**: the same risk banner as the dead-link view shows before your first cleanup — *Don't show again* silences it until the next major or minor version (patch updates stay silent).
- **Keeper strategies** (toolbar select, six): oldest / newest / bookmark-bar / shortest title / shallowest / most-visited (live counts from the Stats view; greyed out while stats are off).
- **Manual pinning**: the row radio or `K` — manual picks survive strategy changes.
- **Inside an expanded group**: `Enter`/`Space` opens that copy, `←` jumps back to the group head. The group head's own context menu (right-click or `→`) offers *Clean this group* and expand/collapse.
- **Instant filter**: the filter box narrows duplicate groups by title/URL as you type in both idle and selection modes (matching groups expand automatically; `Esc` clears it).
- **Selection mode**: the toolbar's *Select* switches to a two-rung batch bar over whole groups (*All / Invert / Clear* above; *Dedup selected*, **batch tagging** (*Tag selected*), staging, and copy-links below); *Dedup selected* cleans every chosen group after a single confirmation. `Esc` exits the mode.

![Duplicates selection mode](images/guide/dupes-select.png)
- **Preview first, execute after**: everything but the keeper renders struck-through; the group head's `✓` (*apply this group's dedup* — its tooltip names the keeper and the doomed count) or *Apply all* commits. Batch deletion runs through the **undo chain** and ends in a single summary toast.
- Scope can be limited to the bookmarks bar; the last result set is snapshotted — reopening paints instantly and re-validates in the background.
- Long group URLs are **mid-truncated** (both ends stay visible); the full URL lives in the tooltip.

## 4. Command palette

![Command palette](images/guide/palette.png)

- **Open**: `Ctrl/Cmd+K` in the popup; `Ctrl/Cmd+Shift+K` from any page (raises the popup with the palette pre-opened).
- **Three modes in one box**: plain text fuzzy-searches bookmarks *and* folders (Enter on a bookmark opens it, Enter on a folder **jumps to it in the tree**); a leading `/` lists slash commands (prefix-matched — `/d` shows `/dead` and `/dupes`); an empty query shows the full command table.
- **Command table** (aliases in parentheses): `/add` (`/star`) quick-add the current page · `/new` bookmark the current tab · `/folder` (`/mkdir`) new folder · `/session` (`/save`) save the window's tabs as a folder · `/tree` (`/home`) · `/search` (`/find`) · `/recent` (`/latest`) · `/stats` (`/visits`) · `/dead` (`/broken`) · `/dupes` (`/dedup`) — one Go command per view · `/theme` + a theme name (`/theme dark`; a unique prefix like `/theme d` works, an exact name beats a shared prefix, bare `/theme` lists all thirteen: auto / light / dark / ink / paper / classic / classic-dark / dracula / solarized-light / monokai-pro / dracula-remake / quiet-light / github-light-hc) — or the direct switches `/dark` `/light` `/ink` `/paper` · `/tabs` toggles the tab strip · `/version` opens a dialog with extension/browser/OS metadata (one-click JSON copy for bug reports) · `/lang` + a locale code switches the UI language (`/lang zh_CN`; `/lang auto` follows the browser — the same switch lives as a language dropdown in the options page's General group) · `/options` (`/settings`).
- **Custom commands**: define your own in the options page's *Commands* group — open a URL, fill a **URL template** from the rest words (`/g kimi code` → `…q=kimi%20code`), open a whole bookmark **folder as tabs**, or jump to a **view with a preset** (e.g. Duplicates pinned to keep-newest, or a dead-link scan started on entry). The fastest way to start one: type a fresh `/name` the table doesn't know and use the *Save as a command* row — the editor opens with the slash prefilled. Custom rows join slash matching (most-used first, aliases included), wear a *custom* tag, sync across devices, and `→` on one opens its edit/delete menu.
- **Bridge row**: a plain query offers "Search in the search view for …" at the bottom — Enter runs it in the full search view.
- **Chrome around the box**: a × button inside the field clears the query (mouse-only, like the search box); a full-width close bar sits at the bottom center — no longer mouse-only: `Tab` cycles between the input and the close bar (§2.5), and `Esc` still closes from anywhere.
- The palette closes itself when it loses focus; `Esc` peels layers as usual.

## 5. Getting the classic look and feel back

Every new surface in 4.0 can be switched off. **The fastest route**: the *Restore the classic header* button in the options page's *Views* group — one click turns off the quick-add star, its page right-click entry, the tool button, the pop-out view button, the view-tab strip, the tree-row hover actions and the search-history area, and each piece can be re-enabled individually right above it. The command palette is not in the off-bundle — it is force-enabled instead (2026-09: `Ctrl/Cmd+K` stays your way back to every v4 feature); turning it off by hand below remains possible. For finer control, use this recipe:

| You want | Setting (options page → *Views* group, unless noted) |
|---|---|
| No tab strip — one tree + `Ctrl+F` search (the 3.x layout) | Turn off **Show view tabs** (`showViewTabs`). Tree and search remain the only views, shortcuts unchanged; jumping into a non-tree view then shows a toast with the Esc / command-palette way back to the tree |
| An even quieter strip | Individually hide Stats/Dead/Duplicates (`showStatsView`/`showDeadView`/`showDupesView`) or Staging/Recent (`showRecentBookmarks`) — the tab and its `Alt+number` jump disappear; the palette command stays, so the view is still one `/stats` away |
| Hide one view on the fly | Right-click a feature-view tab → **Hide** (or press **ContextMenu** / **Shift+F10** on the tab) — same as unchecking that view's *Show …* option. The tab and its `Alt+number` jump disappear; the palette command remains and entering that way shows the return-path toast. Tree and Search tabs are fixed — hiding one of them hides the whole strip instead (same as turning off *Show view tabs*) |
| Disable a view entirely | Right-click a feature-view tab → **Disable**, or use the options page: each *Show … view* row has an **Enabled/Disabled** state and an **Enable/Disable** button. Disabled greys out that show option and removes every entry point and function of the view until re-enabled |
| No command palette | Turn off **Enable the command palette** (`paletteEnabled`) — `Ctrl/Cmd+K` and the global wake-up both stand down |
| No quick-add star or tool button | Turn off `quickAddEnabled` / `showToolButton` in the Views group |
| No pop-out view button | Turn off `showStandaloneButton` in the Views group — the header button that opens the current view in a standalone window |
| No "Bookmark this page" in the page's right-click menu | Turn off **Page context-menu quick-add** (`quickAddContextMenu`) — the entry disappears from every page on the fly |
| Always open on the tree | Turn off **Remember the last active view** (`rememberView`) |
| No count badges on the tabs | Turn off **Show count badges on the view tabs** (`showTabBadges`) |
| Classic colors | General → theme: **Light**, **Dark**, **Classic (v3)** or **Classic (v3) Dark** (Ink/Paper are the 4.0 faces; Dracula (@Andrew), Solarized Light, Monokai Pro and the remade Dracula are the flavored built-ins; Auto follows the OS) |
| No favicon auto-inversion | Turn off **Invert low-contrast favicons** (`faviconContrast`, on by default) — a monochrome favicon that would vanish on the theme's background (white glyph on a light theme, black on dark) is lightness-flipped so it stays visible |
| No search history | Turn off **Search history** (`searchHistoryEnabled`) — recording stops and stored entries are **wiped** |
| No visit statistics | Turn off **Visit statistics** (`statsEnabled`) — recording stops; *Clear statistics* erases what's stored |
| No path labels on rows | Turn off **Show item path** (`showItemPath`) |
| Search on Enter only (a 3.3-era habit) | General → `searchAfterEnter` |
| Don't remember popup state | General → uncheck *Remember previous state* (`dontRememberState`) |
| Fixed popup height | General → turn off auto-resize (`autoResizePopup`) |

Want it even closer? The options page's **Custom Styles** group gives you full CSS control (e.g. `* { font-family: Consolas; }`), and the *Custom Icon* group replaces the toolbar icon with your own. Every setting applies instantly — no restart needed.

![The options page's Views group](images/guide/options-views.png)

## 6. Settings backup & migration

The **Backup** group at the bottom of the options page:

- **Export**: downloads every setting (including the sync-area sync preferences and your custom palette commands) as a date-stamped JSON file.
- **Import**: pick a previously exported file; after confirmation it merges — keys present in the file are overwritten, everything else is kept. Export once before switching machines or reinstalling the browser.

## 7. Privacy notes

- Everything (bookmark caches, visit statistics, search history, dead/dupe snapshots) lives in the browser's local storage. Nothing is sent anywhere.
- Visit statistics can be paused (`statsEnabled`) and erased at any time; search history can be disabled and wiped.
- The `history` permission is **optional** and only requested when you enable the recently-visited section / history import; declining simply hides that section.
- The dead-link scanner only fetches your bookmarked URLs (through your own proxy server, if configured).
