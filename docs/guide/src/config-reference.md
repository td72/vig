# Config Reference

The complete reference for vig's KDL configuration: every node the config
file accepts, with its form, default, merge rule and errors. It is organized
for lookup — one section per top-level node, then the `page` block elements,
then every page with its panes and actions.

If you are reading about the config for the first time, start with
[Configuration Basics](configuration-basics.md) (locations, layers, merge
model) and [Config Recipes](config-recipes.md) (worked examples). This
chapter assumes those and aims for completeness.

Conventions used below:

- **Form** — what the node looks like. All values are quoted strings unless
  noted; the one exception is `projects-board 2` (a bare integer).
- **Default** — the built-in value, as shipped in
  [assets/default.kdl](https://github.com/td72/vig/blob/main/assets/default.kdl)
  (`vig config dump` prints it).
- **Merge** — what happens when your config states the node.
- Complete, loadable examples are shown as `kdl` blocks — vig's test suite
  loads each one exactly the way a user config is loaded. Fragments and
  error demonstrations are marked as ignored and annotated with the error
  they produce.

## Top level at a glance

| Node | Default | Merge rule |
|---|---|---|
| [`theme`](#theme) | `"base16-eighties.dark"` | replaced |
| [`icons`](#icons) | `"nerd"` | replaced |
| [`image-preview`](#image-preview) | `"auto"` | replaced |
| [`markdown-preview`](#markdown-preview) | `"render"` | replaced |
| [`procs-refresh-interval`](#procs-refresh-interval) | `"2s"` | replaced |
| [`procs-history`](#procs-history) | `"120"` | replaced |
| [`github-poll-interval`](#github-poll-interval) | `"5s"` | replaced |
| [`github-auto-refresh`](#github-auto-refresh) | `"on"` | replaced |
| [`github-show-closed`](#github-show-closed) | `"off"` | replaced |
| [`github-mine-only`](#github-mine-only) | `"off"` | replaced |
| [`github-login`](#github-login) | absent (asked of `gh`) | replaced |
| [`projects-poll-interval`](#projects-poll-interval) | `"30s"` | replaced |
| [`projects-board`](#projects-board) | absent (all linked boards) | replaced |
| [`projects-view`](#projects-view) | none | replaced by name, else appended |
| [`projects-filter`](#projects-filter) | absent | replaced |
| [`projects-hide-closed`](#projects-hide-closed) | `"off"` | replaced |
| [`projects-roadmap`](#projects-roadmap) | absent (earliest item, week) | replaced |
| [`worktree-dir`](#worktree-dir) | `"../"` | replaced |
| [`worktree-name`](#worktree-name) | `"{repo}-pr-{n}"` | replaced |
| [`worktree-branch`](#worktree-branch) | `"pr/{n}"` | replaced |
| [`claude-text`](#claude-text) | `"summary"` | replaced |
| [`claude-projects-dir`](#claude-projects-dir) | absent (Claude Code's own) | replaced |
| [`claude-live`](#claude-live) | `"on"` | replaced |
| [`pages`](#pages) | all eight pages | replaced wholesale |
| [`repo-config`](#repo-config) | `"on"` | replaced (user config only) |
| [`app`](#app) | `Ctrl+c` quit, `1`…`9` / `0` slot switch | merged per key |
| [`page`](#the-page-block) | see [Pages and panes](#pages-and-panes) | per element, see below |
| [`window`](#window-diff) | the diff window `d` opens on a PR | per element, like `page` |

A config stating every top-level node (each at its default here, so this
loads and changes nothing):

```kdl
theme "base16-eighties.dark"
icons "nerd"
image-preview "auto"
markdown-preview "render"
procs-refresh-interval "2s"
procs-history "120"
github-poll-interval "5s"
github-auto-refresh "on"
github-show-closed "off"
github-mine-only "off"
projects-poll-interval "30s"
projects-hide-closed "off"
worktree-dir "../"
worktree-name "{repo}-pr-{n}"
worktree-branch "pr/{n}"
claude-text "summary"
claude-live "on"
pages "git" "github" "files" "docker" "procs" "worktrees" "projects" "claude"
repo-config "on"
app {
    "Ctrl+c" "Quit"
}
```

Anything else at the top level is an error:

```kdl,ignore
colors "red"
// → unknown top-level block "colors" (expected `theme`, `icons`,
//   `image-preview`, `markdown-preview`, `procs-refresh-interval`,
//   `procs-history`, `github-poll-interval`, `github-auto-refresh`,
//   `github-show-closed`, `github-mine-only`, `github-login`, `projects-poll-interval`, `projects-board`, `projects-view`,
//   `projects-filter`, `projects-hide-closed`, `projects-roadmap`,
//   `worktree-dir`, `worktree-name`, `worktree-branch`, `claude-text`,
//   `claude-projects-dir`, `claude-live`, `pages`,
//   `repo-config`, `app`, `page`, or `window`)
```

## Top-level nodes

### `theme`

The syntax highlighting theme used by the diff views (Git and Worktrees) and
the Files preview.

- **Form** — `theme "<name>"`
- **Default** — `"base16-eighties.dark"`
- **Merge** — replaces the default.

Only the themes bundled with
[syntect](https://github.com/trishume/syntect) are available; run
`vig config themes` to list them (`*` marks the active one):
`InspiredGitHub`, `Solarized (dark)`, `Solarized (light)`,
`base16-eighties.dark`, `base16-mocha.dark`, `base16-ocean.dark`,
`base16-ocean.light`. Only foreground colors are taken from the theme, so
the light themes are readable mainly on a light terminal background.

```kdl
theme "Solarized (dark)"
```

```kdl,ignore
theme "Solarised (dark)"
// → unknown theme "Solarised (dark)"; available: InspiredGitHub, ...
```

### `icons`

File-type icons in the Files view.

- **Form** — `icons "<mode>"` — `"nerd"` or `"none"`
- **Default** — `"nerd"`
- **Merge** — replaces the default.

`"nerd"` shows Nerd Font glyphs by file type and needs a
[Nerd Font](https://www.nerdfonts.com/) in your terminal; `"none"` shows
plain names ([recipe](config-recipes.md#turn-off-file-icons)).

```kdl
icons "none"
```

### `image-preview`

How the Files view renders image previews (PNG / JPEG / GIF / WebP).

- **Form** — `image-preview "<mode>"` — `"auto"`, `"halfblocks"` or `"none"`
- **Default** — `"auto"`
- **Merge** — replaces the default.

`"auto"` probes the terminal for a graphics protocol (Kitty, iTerm2, Sixel)
and falls back to unicode halfblocks; `"halfblocks"` skips the detection and
always uses halfblocks; `"none"` renders no image at all (the preview still
shows the image's metadata line).

```kdl
image-preview "halfblocks"
```

### `markdown-preview`

How the Files view previews Markdown files (`.md` / `.markdown`).

- **Form** — `markdown-preview "<mode>"` — `"render"` or `"raw"`
- **Default** — `"render"`
- **Merge** — replaces the default.

`"render"` shows the rendered form (headings, emphasis, lists, code, GFM
tables fitted to the pane width); `"raw"` shows the plain
syntax-highlighted text. `m` toggles between the two for the session either
way.

```kdl
markdown-preview "raw"
```

### `procs-refresh-interval`

How often the Procs view re-reads the process list and the listening ports
while it is shown. Sampling pauses on the other views.

- **Form** — `procs-refresh-interval "<duration>"` — a number with `s` or
  `ms` (`"2s"`, `"1.5s"`, `"500ms"`), quoted; at least `"250ms"`
- **Default** — `"2s"`
- **Merge** — replaces the default.

```kdl
procs-refresh-interval "5s"
```

```kdl,ignore
procs-refresh-interval "100ms"
// → bad procs-refresh-interval "100ms"; expected a duration such as
//   "2s" or "500ms" (at least 250ms)
```

### `procs-history`

How many samples the Procs view's history graphs keep — the system CPU /
memory area charts in the `graphs` pane and the per-process history charts
in the detail pane. One sample is taken per refresh interval, so this and
[`procs-refresh-interval`](#procs-refresh-interval) multiply into a time
span.

- **Form** — `procs-history "<n>"` — a quoted number between `"10"` and
  `"10000"`
- **Default** — `"120"` (4 minutes of history at the default `"2s"`)
- **Merge** — replaces the default.

```kdl
procs-history "300"
```

```kdl,ignore
procs-history "5"
// → bad procs-history "5"; expected a sample count between 10 and 10000
```

### `github-poll-interval`

How often the GitHub page polls while something is active — the Workflow
Runs column while a run is queued or in progress, a PR's checks in watch
mode (`w`), and the log of a running job — and how often it checks the
issue / PR lists, and the runs list while no run is active, for changes
(one conditional request each, whose `304` answer costs no API points; a
list is re-fetched only when its answer changes). Polling pauses while
another page is shown.

- **Form** — `github-poll-interval "<duration>"` — a number with `s` or
  `ms`, quoted; at least `"2s"`, so a config cannot burn through the API
  quota
- **Default** — `"5s"`
- **Merge** — replaces the default.

Rate-limit handling is built in on top of this setting: when GitHub rejects
a request as rate-limited, the page suspends all its polling with an
exponential backoff (30s, 60s, … capped at 10 minutes) and shows
`⚠ GitHub rate limited (resets in Nm)` in the status bar. The reset time
comes from one `gh api rate_limit` call (that endpoint is not
rate-limited). `r` retries immediately; a successful fetch clears the
backoff. See [Troubleshooting](troubleshooting.md#-github-rate-limited)
for the full story.

```kdl
github-poll-interval "10s"
```

### `projects-poll-interval`

How often the Projects page asks GitHub whether the shown board changed
while the page is displayed. Each probe reads only the project's
`updatedAt` (one GraphQL point — item moves and field edits bump it) and
the board is re-fetched only when it moved. Probing pauses while another
page is shown.

- **Form** — `projects-poll-interval "<duration>"` — a number with `s` or
  `ms`, quoted; at least `"5s"`, since every probe costs a point
- **Default** — `"30s"` (120 points an hour with the page open, 20 when
  idle)
- **Merge** — replaces the default.

The probe follows [`github-auto-refresh`](#github-auto-refresh) and its
idle / low-quota scaling; a rate-limited answer pauses it with the same
backoff as the GitHub page.

```kdl
projects-poll-interval "60s"
```

```kdl,ignore
projects-poll-interval "2s"
// → bad projects-poll-interval "2s"; expected a duration such as "30s" or "60s" (at least 5000ms)
```

### `github-auto-refresh`

Whether vig refreshes GitHub data on its own: the GitHub page's polling
(runs, watch mode, a running job's log, the issue / PR list change check)
and the Projects page's stale re-fetch when the page is shown again plus
its board change probe.

- **Form** — `github-auto-refresh "<mode>"` — `"on"` or `"off"`
- **Default** — `"on"`
- **Merge** — replaces the default.

`"off"` leaves only the manual `r` refresh — for shared tokens, CI terminals
or a machine running many vig instances. Even when on, automatic refreshes
back off by themselves: after 10 minutes without a key press every interval
is ×6 (`idle` in the header), under 20 % of the hourly GraphQL quota ×2, and
under 5 % they stop (`refresh stopped`). The header also shows `⚠ api N
left` below 1,500 points.

```kdl
github-auto-refresh "off"
```

### `github-show-closed`

Whether the GitHub page's issue and PR lists start with closed issues and
merged / closed pull requests included. `x` on either list toggles it
while vig runs; the header reads `GitHub · closed` while they are in.
Either way the lists are plain `gh` calls that cost no GraphQL points; the
disk cache keeps only the open lists.

- **Form** — `github-show-closed "<mode>"` — `"on"` or `"off"`
- **Default** — `"off"`
- **Merge** — replaces the default.

```kdl
github-show-closed "on"
```

### `github-mine-only`

Whether the GitHub page's issue and PR lists start with only the items for
you — assigned to you, or waiting for your review. `m` on either list
toggles it while vig runs; the header reads `GitHub · mine` while the
filter is on. It is a local filter over the fetched lists, applied once
the signed-in login is known (see [`github-login`](#github-login)).

- **Form** — `github-mine-only "<mode>"` — `"on"` or `"off"`
- **Default** — `"off"`
- **Merge** — replaces the default.

```kdl
github-mine-only "on"
```

### `github-login`

Who "me" is: the login the GitHub and Projects pages treat as the viewer
(the highlighted items and `m` on the GitHub page, `assignee:@me` in a
Projects filter and the highlighted cards). Absent, vig reads the account `gh
auth login` stored — `gh config get -h github.com user`, a local lookup
that costs no request and follows `gh auth switch` — and only when `gh`
has no `user` entry for the host (a token signed in without one) falls
back to `gh api user`, remembering that answer in `vig/viewer.json` under
the cache directory so later starts do not ask again. Set it to skip the
lookup, or to look at a repository as a different account than the one
`gh` is signed in as.

- **Form** — `github-login "<login>"` — one GitHub login, no `@`
- **Default** — absent
- **Merge** — replaces the default.

```kdl
github-login "alice"
```

### `projects-board`

Pins the Projects page to one board. The single argument is either a board
title (a string, matched case-insensitively against the projects linked to
the repository) or a project number — the config's one bare integer:

- **Form** — `projects-board "<title>"` or `projects-board <number>`
- **Default** — absent: every linked project is available and `p` / `P`
  cycle through them
- **Merge** — replaces the default.

```kdl
projects-board "Roadmap"
```

```kdl
projects-board 2
```

When set, the page shows only that board: `p` / `P` no longer cycle
(pressing them shows `board pinned by config (projects-board)` in the
status bar) and the header shows the title without the `(i/n)` counter.
When no linked project matches the pin, the board pane shows a notice
naming it.

```kdl,ignore
projects-board "Roadmap" 2
// → bad projects-board (one argument required); expected exactly one
//   argument, a board title (`projects-board "Roadmap"`) or a project
//   number (`projects-board 2`)
```

### `projects-view`

A view of a Projects board defined here rather than saved on GitHub: a
filter, grouping, sort and layout of your own, with no write access to the
project needed. Local views follow the project's saved views in the `v` /
`V` cycle and the header marks them `(local)`.

- **Form** — `projects-view "<name>" { … }`, repeatable, one per view; an
  optional `default=#true` property makes the board open on that view
  (at most one). Children, all optional:
  - `layout "board" | "table" | "roadmap"` — default `"board"`
  - `filter "<expression>"` — the saved-view filter syntax (see the
    [Projects view](views-projects.md#saved-views)), evaluated locally
  - `columns "<field>"` — the single-select field whose options become the
    board columns (default `Status`)
  - `group-by "<field>"` — swimlanes on the board, group heading rows in the table and the roadmap
  - `sort "<field>" "asc" | "desc"` — repeatable; the first is the board's
    card order and the table's initial sort
  - `fields "<field>" …` — the table columns, in order
  - `board "<title>"` or `board <number>` — apply to that linked project
    only (absent: every board)
  - `roadmap { start "<offset>"; zoom "<level>" }` — where this view's
    roadmap opens, overriding [`projects-roadmap`](#projects-roadmap)
- **Default** — none
- **Merge** — a view with the same name replaces it; other names are
  appended.

Field names are the project's field names as GitHub shows them (`Status`,
`Priority`, `Target date`, …). A name the board does not have is not an
error: the status bar says `⚠ view "Mine": no field "…"` and that setting
is ignored for the board.

```kdl
projects-view "Mine" default=#true {
    filter "assignee:@me -status:Done"
    group-by "Status"
    sort "Target date" "asc"
}

projects-view "Backlog" {
    layout "table"
    filter "status:Todo is:issue"
    fields "Title" "Priority" "Assignees"
    sort "Priority" "desc"
    board "Roadmap"
}
```

```kdl,ignore
projects-view "Mine" {
    layout "kanban"
}
// → bad projects-view "Mine" (layout: unknown layout "kanban"; expected
//   "board", "table" or "roadmap")
```

### `projects-filter`

A filter expression stacked on **every** view of the Projects page, saved
or local, on top of the view's own filter (both must match). The syntax is
the saved-view filter syntax, evaluated locally (see the
[Projects view](views-projects.md#saved-views)).

- **Form** — `projects-filter "<expression>"`
- **Default** — absent (no extra filter)
- **Merge** — replaces the default.

```kdl
projects-filter "-status:Done"
```

```kdl,ignore
projects-filter "-status:Done" "is:issue"
// → bad projects-filter (one argument required); expected one filter
//   expression, e.g. `projects-filter "-status:Done"`
```

### `projects-hide-closed`

Whether the Projects page starts with closed items — closed issues,
merged / closed pull requests — hidden from every view. `x` toggles it
while vig runs; the header says `· closed hidden`. Drafts have no state and
always show.

- **Form** — `projects-hide-closed "<mode>"` — `"on"` or `"off"`
- **Default** — `"off"`
- **Merge** — replaces the default.

```kdl
projects-hide-closed "on"
```

### `projects-roadmap`

Where a Roadmap view opens and at which scale. Without it the timeline
starts two days before the earliest span of any item — one old item then
stretches the visible range far into the past — at the week scale.

- **Form** — `projects-roadmap { start "<offset>"; zoom "<level>" }`, both
  children optional:
  - `start` — the first visible day as an offset from today: a number with
    `d` (days), `w` (weeks) or `m` (months, 30 days), e.g. `"-7d"`,
    `"-2w"`, `"0d"`. Items that start earlier are clipped on the left and
    reachable with `h`; `+` / `-` return to this start.
  - `zoom` — the initial scale: `"month"`, `"week"` or `"day"`
- **Default** — absent (earliest item, week scale)
- **Merge** — replaces the default.

A local view can override either setting with its own `roadmap { … }`
child (see [`projects-view`](#projects-view)).

```kdl
projects-roadmap {
    start "-7d"
    zoom "week"
}
```

```kdl,ignore
projects-roadmap {
    start "yesterday"
}
// → bad projects-roadmap (start: bad offset "yesterday"; expected days,
//   weeks or months from today such as "-7d", "-2w" or "-1m")
```

### `worktree-dir`

Where `W` on a pull request creates its worktree (see the
[GitHub view](views-github.md#issues-and-pull-requests)): a directory
relative to the main worktree. The default `"../"` puts it next to the
repository.

```kdl
worktree-dir ".worktrees"
```

- **Default** — `"../"`.
- **Merge** — replaced.
- **Errors** — missing or empty string, more than one argument.

### `worktree-name`

The directory name of a PR's worktree inside `worktree-dir`. `{repo}` is
the main worktree's directory name and `{n}` the PR number; `{n}` is
mandatory so two PRs never share a directory.

```kdl
worktree-name "pr-{n}"
```

- **Default** — `"{repo}-pr-{n}"` (`../vig-pr-123` for PR 123 of `vig`).
- **Merge** — replaced.
- **Errors** — missing or empty string, more than one argument, no `{n}`.

### `worktree-branch`

The branch `git worktree add -b` creates for the PR's head; the same
placeholders as `worktree-name`, `{n}` mandatory. A PR whose branch is
already checked out in a worktree is shown there instead of being
fetched again.

```kdl
worktree-branch "review/{n}"
```

- **Default** — `"pr/{n}"`.
- **Merge** — replaced.
- **Errors** — missing or empty string, more than one argument, no `{n}`.

### `claude-text`

How much text the [Claude view](views-claude.md) shows.

- **Form** — `claude-text "<level>"` — `"title"`, `"summary"` or `"full"`
- **Default** — `"summary"`: the session title, the first line of each
  prompt, what each tool call ran (its command, path or pattern, one line),
  file paths and each subagent's task.
- **Merge** — replaced.

`"title"` leaves only the session title, tool names and file paths — for a
shared screen. `"full"` also shows the first line of each response and the
start of what each tool call returned (up to 4000 characters), and lets `o`
read all of either from the transcript. Below `"full"` responses and tool
outputs are not read at all. A tool's output is shown as it was printed:
whatever a command wrote, secrets included, is on screen at `"full"`.

```kdl
claude-text "title"
```

```kdl,ignore
claude-text "everything"
// → unknown claude-text level "everything"; expected one of: title,
//   summary, full
```

### `claude-projects-dir`

Where the [Claude view](views-claude.md) reads Claude Code's transcripts
from: an absolute path, or one under `~/`.

- **Default** — absent: Claude Code's own location,
  `$CLAUDE_CONFIG_DIR/projects` when that variable is set, else
  `~/.claude/projects`.
- **Merge** — replaced.
- **Errors** — missing or empty string, more than one argument, a relative
  path.

```kdl
claude-projects-dir "~/.config/claude/projects"
```

### `claude-live`

Whether the [Claude view](views-claude.md#live-events) listens for live events
from the `iktinos-bridge` Claude Code mod.

- **Form** — `claude-live "on"` or `claude-live "off"`
- **Default** — `"on"`: once the view has been opened, vig listens on a Unix
  socket of its own under `~/.local/state/iktinos/sockets/` (removed on
  exit). It only receives.
- **Merge** — replaced.
- **Errors** — anything but `"on"` / `"off"`.

`"off"` opens no socket; the view then works from the transcripts alone.

```kdl
claude-live "off"
```

### `pages`

Which pages are enabled, in tab order. The position in the list is the
page's *slot* — the number shown in the header (`1:Git`, `2:GitHub`, …) and
the position `Tab` cycling reaches.

- **Form** — `pages "<name>" "<name>" ...` — names from `git`, `github`,
  `files`, `docker`, `procs`, `worktrees`, `projects`, `claude`; at least
  one, no
  repeats
- **Default** — all eight, in that order
- **Merge** — replaces the default list **wholesale**.

Pages you leave out are disabled — not started, no tab, no background
polling:

```kdl
pages "git" "files" "worktrees"
```

gives a three-tab vig with `1:Git 2:Files 3:Worktrees`.

The built-in number keys are bound to slots (`"1" "slot:1"` … `"9" "slot:9"`,
`"0" "slot:10"`), so they follow the header after reordering: `2` above is
Files. To pin a key to a page wherever it sits, bind it by name with
`app { "<key>" "page:<name>" }`; such a binding in *your* `app { }` block to
a page that is not listed in `pages` is an error (see [`app`](#app)).

```kdl,ignore
pages "git" "filez"
// → pages: unknown page "filez"; expected one of: git, github, files,
//   docker, procs, worktrees, projects, claude

pages "git" "git"
// → pages: page "git" listed twice

pages
// → pages must list at least one page
```

The `actions` page of v0.7.0 was folded into the `github` page (its
Workflow Runs column) in v0.8.0. A config that still lists it is rejected
with a message saying so:

```kdl,ignore
pages "git" "actions"
// → pages: page "actions" was folded into the "github" page (v0.8.0);
//   remove it from pages / app bindings
```

### `repo-config`

Whether the repository-local `.vig.kdl` layer
([Configuration Basics](configuration-basics.md#3--repo-local-vigkdl)) is
read at all.

- **Form** — `repo-config "on"` or `repo-config "off"`
- **Default** — `"on"`
- **Merge** — replaces the default; **only the user config's value
  counts**.

With `"off"` the `.vig.kdl` file is never loaded and the trust dialog never
appears. The switch is read before the repo layer is merged, so a
`.vig.kdl` cannot turn itself on or off — a `.vig.kdl` that contains
`repo-config` at all (even `"on"`) is rejected:
`repo-config can only be set in the user config, not in .vig.kdl`.

```kdl
repo-config "off"
```

### `app`

Global key bindings that work on every page.

- **Form** — `app { "<key>" "<action>" ... }`
- **Default** — `"Ctrl+c" "Quit"`, `"1"` … `"9"` bound to `slot:1` …
  `slot:9` and `"0"` to `slot:10`
- **Merge** — merged per key: a key you set replaces the default binding
  for that key; keys you do not mention keep theirs.

| Action | Meaning |
|---|---|
| `"Quit"` | Quit vig |
| `"slot:<n>"` | Switch to the page in the n-th slot (`1` is the first), the number the header shows. A slot with no page binds nothing: the key reaches the active page. |
| `"page:<name>"` | Switch to that page — `page:git`, `page:github`, `page:files`, `page:docker`, `page:procs`, `page:worktrees`, `page:projects`, `page:claude`. The page must be listed in [`pages`](#pages). |
| `"None"` | Remove the binding for that key |

```kdl
app {
    "q" "Quit"            // quit from anywhere, not only from a pane
    "Ctrl+g" "page:git"   // jump to the Git view
    "7" "None"            // unbind the built-in slot 7 switch
}
```

A `page:` binding of your own naming a page that exists but is not enabled
is an error:

```kdl,ignore
pages "git" "files"
app {
    "d" "page:docker"
    // → app block: "d" "page:docker": page "docker" is not listed in
    //   `pages` (git, files)
}
```

## Keys

A key is written as a string, in one of three forms:

- **A single character** — `"j"`, `"G"`, `"/"`, `"]"`. Case matters:
  `"g"` and `"G"` are different keys.
- **A named key** — `"Enter"`, `"Esc"`, `"Tab"`, `"BackTab"`, `"Space"`,
  `"Backspace"`, `"Delete"`, `"Up"`, `"Down"`, `"Left"`, `"Right"`,
  `"Home"`, `"End"`, `"PageUp"`, `"PageDown"`. A few aliases are accepted:
  `"Return"` / `"CR"` for Enter, `"Escape"` for Esc, `"S-Tab"` for BackTab,
  `"BS"` for Backspace, `"Del"` for Delete.
- **A `Ctrl+` combination** — `"Ctrl+d"`, `"Ctrl+u"`, `"Ctrl+c"`. `Ctrl` is
  the only supported modifier; there are no `Alt+` or function keys.

Binding a key to the reserved action `"None"` removes it — in `app { }` and
in any pane's `keys { }` block alike.

## Presets

A preset is a named bundle of standard bindings, expanded in place inside a
pane's `keys { }` block. Two exist:

| Preset | Expands to |
|---|---|
| `nav` | `j`/`Down` → `Nav.MoveDown`, `k`/`Up` → `Nav.MoveUp`, `Ctrl+d` → `Nav.HalfPageDown`, `Ctrl+u` → `Nav.HalfPageUp`, `g` → `Nav.JumpTop`, `G` → `Nav.JumpBottom` |
| `search` | `/` → `Search.Start`, `n` → `Search.Next`, `N` → `Search.Prev` |

The `Nav.*` and `Search.*` actions can also be bound individually, in any
pane that has the corresponding preset in its defaults. Two rules govern
presets ([why](config-recipes.md#what-presets-are)): presets expand first
and explicit bindings in the same pane win for the same key; and when your
keys merge into a pane, `preset` lines are appended, never replaced.

```kdl
page "git" {
    pane "diff_view" {
        keys {
            "J" "Nav.HalfPageDown"   // bind a preset action explicitly
            "n" "None"               // remove a preset-provided binding
        }
    }
}
```

## The `page` block

```kdl,ignore
page "<name>" {
    layout { <split | place | slot> }     // replaced wholesale
    tabs "<pane>" "<pane>" ...            // replaced wholesale
    bind select="<pane>" detail="<pane>"  // all bind lines replaced together
    pane "<name>" { keys { ... } }        // keys merged per key
}
```

Page names and pane names are fixed — you can rearrange, resize and rebind
them, but not add new ones. Every block is optional; a `page` block only
changes what it states.

### `layout`

Exactly one root element, of three kinds, nested to any depth:

- `split direction="horizontal" { <children> }` — lays its children side by
  side; `direction="vertical"` stacks them. Each child may take
  `size="..."`.
- `place "<pane>"` — shows a pane.
- `slot "<name>" ...` — one area that shows different panes depending on
  focus; see [Slots](#slots) below.

**Sizes** — `"30"` (exactly 30 cells), `"40%"` (percentage), `"min:20"` (at
least 20 cells, take the leftovers). Omitted means `"min:0"`.

**Merge** — a `layout` you write replaces the page's **whole** layout;
there is no partial layout merge. Start from the page's block in
`vig config dump` and edit
([recipes](config-recipes.md#reading-a-layout-tree)).

**Rules**, both checked at startup:

- Each pane may be placed **at most once** — counting `place` lines and,
  for a slot, each distinct pane the slot can show.
- At least one pane must be placed.
- A pane the layout leaves out is **inactive**: it gets no area, `Tab`
  cycling and focus skip it, and `bind` lines naming it are ignored. The
  built-in Projects page ships this way — see
  [Page `projects`](#page-projects).

```kdl,ignore
page "git" {
    layout {
        split direction="vertical" {
            place "diff_view"
            place "diff_view"
        }
    }
}
// → page "git": layout places pane "diff_view" more than once

page "git" { layout { } }
// → page "git" layout is empty
```

#### Slots

A `slot` is a layout area that shows different panes at different times:
whichever case matches the currently focused pane wins. Two forms, which
can be combined in one slot:

- **Single case** — `then=` on the slot plus a `triggers` child:

  ```kdl,ignore
  slot "main" size="min:3" then="git_log" default="diff_view" {
      triggers "branch_list" "reflog" "git_log"
  }
  ```

  Shows `git_log` while `branch_list`, `reflog` or `git_log` has focus,
  and `diff_view` otherwise (the Git view's bottom area).

- **Multi case** — `when` children, each listing trigger panes and naming
  the pane to show; the first `when` whose triggers include the focused
  pane wins, `default=` shows when none does:

  ```kdl,ignore
  slot "detail" size="min:3" default="issue_detail" {
      when "pr_list" "pr_detail" then="pr_detail"
      when "run_list" "run_detail" then="run_detail"
  }
  ```

  The GitHub view's detail area. Note each `when` names its `then` pane
  among its own triggers, so moving focus *into* the detail does not
  switch the area away from it.

The slot's name (`"main"`, `"detail"`) is just a label. For the
at-most-once placement rule, a slot counts each distinct pane it can show
as placed once. A worked walk-through is in the
[slot recipes](config-recipes.md#slots-one-area-several-panes).

### `tabs`

The panes cycled by `Tab` / `BackTab`, in order.

- **Form** — `tabs "<pane>" "<pane>" ...`
- **Merge** — replaced wholesale when present.

Panes the layout does not place are skipped, so the default `tabs` stays
valid under your layout — you only need to restate `tabs` to change the
cycle order or to include a pane the default order lacks.

### `bind`

Which detail pane a selection pane drives — e.g. selecting a file in
`file_tree` loads it into `diff_view`.

- **Form** — `bind select="<pane>" detail="<pane>"`, repeatable
- **Merge** — one user `bind` line replaces **all** of the page's default
  `bind` lines.

A `bind` naming an unplaced pane is ignored — and starts applying on its
own once a layout places the pane (this is how the Projects page's list
pane comes alive; see [Page `projects`](#page-projects)).

### `pane` and `keys`

```kdl
page "git" {
    pane "file_tree" {
        keys {
            "o" "ExpandOrOpen"   // add or override a binding
            "Space" "None"       // remove one
        }
    }
}
```

- **Merge** — per key, on top of the pane's default keys (including
  expanded presets). `preset` lines are appended.

Each pane accepts its own set of actions, listed per page below. The pane
named `view` is special: it is not a real pane but the holder of the
page-wide keys (quit, help, refresh, tab and pane cycling), and it can
never be placed in a layout. The help overlay (`?`) is generated from the
merged keymap, so it always reflects your bindings.

## Pages and panes

For each page: its panes, each pane's bindable actions, and the built-in
key for each action. `Nav.*` and `Search.*` (see [Presets](#presets)) are
additionally available in every pane whose defaults include the
corresponding preset — below, panes with `nav` and `search` presets are
marked. `Esc` is an action of every interactive pane (leave the pane /
clear the search). Run `vig config dump` to see every default binding in
its KDL form.

### Page `git`

Panes: `file_tree`, `branch_list`, `git_log`, `reflog`, `diff_view` — all
placed by the default layout (`git_log` and `diff_view` share the `main`
slot).

| Pane | Action | Default key | Meaning |
|---|---|---|---|
| `view` | `Quit` / `Help` / `Refresh` | `q` / `?` / `r` | page-wide |
| | `PrevTab` / `NextTab` | `h` / `l` | move between the sidebar panes |
| | `CyclePaneForward` / `CyclePaneBackward` | `Tab` / `BackTab` | cycle the `tabs` panes |
| | `OpenEditor` | `e` | open the selected file in `$EDITOR` |
| | `OpenDefault` / `OpenWith` | `o` / `O` | open the selected file with the default app / an app you name (as in the Files view) |
| `file_tree` (nav, search) | `ToggleDir` | `Space` | expand / collapse a directory |
| | `ExpandOrOpen` | `Enter`, `Right` | expand a directory / open a file's diff |
| | `FocusDiff` | `i` | focus the diff view |
| `branch_list` (nav, search) | `OpenActionMenu` | `Enter` | switch / safe-delete / set as diff base |
| | `FocusLog` | `i` | focus the git log |
| `git_log` (nav, search) | `YankHash` | `y` | copy the commit hash |
| | `YankUrl` | `Y` | copy the commit URL |
| | `OpenGitHub` | `o` | open the commit on GitHub |
| | `FocusReflog` | `h` | focus the reflog |
| `reflog` (nav, search) | `SetDiffBase` | `Enter` | diff the working tree against this entry |
| | `FocusLog` | `i` | focus the git log |
| `diff_view` (nav, search) | `ScrollLeft` / `ScrollRight` | `h`, `Left` / `l`, `Right` | horizontal scroll |
| | `EnterNormalMode` | `i` | vim-style Normal mode (cursor, yank, visual) |

### Page `github`

Panes: `issue_list`, `pr_list`, `run_list` (the three columns) and
`issue_detail`, `pr_detail`, `run_detail` (sharing the `detail` slot).

| Pane | Action | Default key | Meaning |
|---|---|---|---|
| `view` | `Quit` / `Help` / `Refresh` | `q` / `?` / `r` | page-wide |
| | `PrevTab` / `NextTab` | `h` / `l` | move between the columns |
| | `CyclePaneForward` / `CyclePaneBackward` | `Tab` / `BackTab` | cycle columns and detail |
| `issue_list`, `pr_list`, `run_list` (nav, search) | `OpenDetail` | `i`, `Enter` | open the detail view |
| | `SwitchTab` | `Tab` (issues) / `BackTab` (PRs, runs) | column-local tab switch |
| | `OpenBrowser` | `o` | open the item in the browser |
| | `CopyUrl` | `y` | copy the item URL |
| `pr_list` | `ShowDiff` | `d` | the PR's diff window (see [Window `diff`](#window-diff)) |
| | `OpenWorktree` | `W` | fetch the PR into a worktree, after a confirmation |
| `issue_detail`, `pr_detail` (nav) | `FocusBody` / `FocusRight` | `h` / `l` | body ↔ right-hand sub-panes |
| | `CycleForward` / `CycleBackward` | `Tab` / `BackTab` | cycle the sub-panes |
| | `ToggleWatch` | `w` | watch mode: auto-refresh the open item |
| | `OpenItem` | `o` | open in the browser |
| | `CopyUrl` | `y` | copy the item URL |
| `pr_detail` | `ShowDiff` / `OpenWorktree` | `d` / `W` | as in `pr_list` |
| `run_detail` (nav, search) | `FocusBody` / `FocusRight` | `h` / `l` | Jobs ↔ Log sub-panes |
| | `CycleForward` / `CycleBackward` | `Tab` / `BackTab` | cycle the sub-panes |
| | `OpenLog` | `i`, `Enter` | show the selected job's log |
| | `NextFailed` / `PrevFailed` | `]` / `[` | jump between failed steps |
| | `OpenItem` | `o` | open the run / job in the browser |
| | `CopyUrl` | `y` | copy the run URL |

In `run_detail`, `Nav.JumpBottom` (`G`) also resumes following a running
job's log.

### Window `diff`

The window `d` opens on top of the GitHub page with a pull request's
changed files and side-by-side diff. It is not a page: it has no slot in
`pages` and no `app` key, so it is configured in its own `window "diff"`
block, with the same `layout` / `tabs` / `bind` / `pane` elements and
merge rules as a `page`. Its panes are the Git page's `file_tree` and
`diff_view`, with the same actions (and the same cursor / visual mode
keys in the diff view).

```kdl
window "diff" {
    layout {
        split direction="horizontal" {
            place "file_tree" size="40"
            place "diff_view" size="min:20"
        }
    }
    pane "view" {
        keys {
            "Backspace" "Close"
        }
    }
}
```

| Pane | Action | Default key | Meaning |
|---|---|---|---|
| `view` | `Close` | `q`, `Esc` | close the window (`Esc` first clears a search, then steps diff → tree → close; `q` closes outright) |
| | `Help` / `Refresh` | `?` / `r` | help overlay / fetch the diff again |
| | `OpenEditor` | `e` | open the selected file in `$EDITOR` (when the working tree or the PR's worktree has it) |
| | `OpenDefault` / `OpenWith` | `o` / `O` | open that file with the default app / an app you name |
| | `OpenBrowser` / `CopyUrl` | `b` / `y` | the PR's Files tab in the browser / its URL |
| | `CyclePaneForward` / `CyclePaneBackward` | `Tab` / `BackTab` | tree ↔ diff |
| `file_tree` (nav, search) | `ToggleDir` / `ExpandOrOpen` / `FocusDiff` | `Space` / `Enter`, `Right`, `l` / `i` | as on the Git page |
| `diff_view` (nav, search) | `ScrollLeft` / `ScrollRight` / `EnterNormalMode` | `h`, `Left` / `l`, `Right` / `i` | as on the Git page |

### Page `files`

Panes: `parent_dir`, `dir_list`, `preview` — all placed. `parent_dir` is
**display-only**: it has a `pane` block with no keys and accepts none.

| Pane | Action | Default key | Meaning |
|---|---|---|---|
| `view` | `Quit` / `Help` / `Refresh` | `q` / `?` / `r` | page-wide |
| | `CyclePaneForward` / `CyclePaneBackward` | `Tab` / `BackTab` | cycle `dir_list` and `preview` |
| | `OpenEditor` | `e` | open the selected file in `$EDITOR` |
| | `OpenDefault` | `o` | open the marked entries (or the selected one) with the OS default app |
| | `OpenWith` | `O` | open them with an app you name |
| `dir_list` (nav, search) | `Enter` | `l`, `Right`, `Enter` | enter directory / focus preview |
| | `Parent` | `h`, `Left`, `Backspace` | go to the parent directory |
| | `FocusPreview` | `i` | focus the preview |
| | `ToggleMark` | `Space` | mark / unmark the selected entry and move down (`Esc` clears the marks) |
| | `CopyPath` / `CopyAbsPath` | `y` / `Y` | copy the paths of the marked entries (or the selected one), relative to the repository root / absolute |
| `preview` (nav, search) | `ScrollLeft` / `ScrollRight` | `h`, `Left` / `l`, `Right` | scroll long lines horizontally |
| | `Back` | — | back to the file list (unbound by default: `Esc` / `Tab` get there) |

### Page `docker`

Panes: `containers`, `images`, `detail`, `logs` — all placed.

| Pane | Action | Default key | Meaning |
|---|---|---|---|
| `view` | `Quit` / `Help` / `Refresh` | `q` / `?` / `r` | page-wide |
| | `CyclePaneForward` / `CyclePaneBackward` | `Tab` / `BackTab` | cycle the panes |
| `containers` (nav, search) | `OpenDetail` | `i`, `Enter` | focus the inspect summary |
| | `FocusLogs` | `l` | focus the log tail |
| `images` (nav, search) | `OpenDetail` | `i`, `Enter` | focus the inspect summary |
| `detail` (nav) | `Back` | `h` | back to the list |
| `logs` (nav, search) | `Back` | `h` | back to the list |

In `logs`, `Nav.JumpBottom` (`G`) also resumes following the tail.

### Page `procs`

Panes: `processes`, `ports`, `detail`, `graphs` — all placed.

| Pane | Action | Default key | Meaning |
|---|---|---|---|
| `view` | `Quit` / `Help` / `Refresh` | `q` / `?` / `r` | page-wide |
| | `CyclePaneForward` / `CyclePaneBackward` | `Tab` / `BackTab` | cycle the panes |
| `processes` (nav, search) | `FocusDetail` | `i`, `l`, `Enter` | focus the process detail |
| | `CycleSort` | `s` | sort by CPU → MEM → PID |
| | `TogglePerCore` | `c` | CPU graph: history ⇄ per-core bars |
| `ports` (nav, search) | `JumpToProcess` | `Enter` | jump to the owning process |
| `detail` (nav) | `Back` | `h`, `Left` | back to the process list |
| `graphs` | `TogglePerCore` | `c` | CPU graph: history ⇄ per-core bars |

### Page `worktrees`

Panes: `worktrees`, `stashes`, `preview` — all placed.

| Pane | Action | Default key | Meaning |
|---|---|---|---|
| `view` | `Quit` / `Help` / `Refresh` | `q` / `?` / `r` | page-wide |
| | `CyclePaneForward` / `CyclePaneBackward` | `Tab` / `BackTab` | cycle the panes |
| `worktrees`, `stashes` (nav, search) | `FocusPreview` | `i`, `l`, `Enter` | focus the preview |
| `preview` (nav, search) | `ScrollLeft` / `ScrollRight` | `h`, `Left` / `l`, `Right` | horizontal scroll |
| | `EnterNormalMode` | `i` | Normal mode in the stash diff |
| | `NextFile` / `PrevFile` | `]` / `[` | next / previous file in a stash |
| | `Back` | `Backspace` | back to the list |

### Page `projects`

Panes: `projects`, `board`, `detail`. The built-in layout places only
`board` and `detail`; the `projects` list pane is defined but **not
placed** — `p` / `P` cycle the linked projects instead, and a top-level
[`projects-board`](#projects-board) pins one board and disables them. To
get the list back, place it — the built-in
`bind select="projects" detail="board"` then applies on its own
([recipe](config-recipes.md#bring-the-projects-list-pane-back)):

```kdl
page "projects" {
    layout {
        split direction="horizontal" {
            place "projects" size="22%"
            split direction="vertical" size="min:30" {
                place "board" size="60%"
                place "detail" size="min:5"
            }
        }
    }
    tabs "projects" "board" "detail"
}
```

| Pane | Action | Default key | Meaning |
|---|---|---|---|
| `view` | `Quit` / `Help` / `Refresh` | `q` / `?` / `r` | page-wide |
| | `NextProject` / `PrevProject` | `p` / `P` | cycle the linked projects |
| | `CyclePaneForward` / `CyclePaneBackward` | `Tab` / `BackTab` | cycle the panes |
| `projects` (nav, search) | `OpenBoard` | `i`, `l`, `Enter` | show the selected project's board |
| | `OpenBrowser` | `o` | open the project in the browser |
| | `CopyUrl` | `y` | copy the project URL |
| `board` (nav, search) | `PrevColumn` / `NextColumn` | `h`, `Left` / `l`, `Right` | move between columns (table mode: sort column) |
| | `ToggleTable` | `t` | board ⇄ table mode |
| | `CycleSort` | `s` | cycle the sort column (table mode) |
| | `NextView` / `PrevView` | `v` / `V` | cycle the project's saved views |
| | `ToggleLane` | `Space` | collapse / expand the selected swimlane |
| | `ZoomIn` / `ZoomOut` | `+` / `-` | zoom the roadmap time scale |
| | `OpenDetail` | `i`, `Enter` | focus the item detail |
| | `OpenBrowser` | `o` | open the item in the browser |
| | `CopyUrl` | `y` | copy the item URL |
| `detail` (nav) | `Back` | `h`, `Left` | back to the board |
| | `OpenBrowser` | `o` | open the item in the browser |

On the board, `Esc` returns to the project list when it is placed.

### Page `claude`

Panes: `interactions`, `trace`, `detail`, `files` — all placed. The line
describing the session sits above the layout and is not a pane.

| Pane | Action | Default key | Meaning |
|---|---|---|---|
| `view` | `Quit` / `Help` / `Refresh` | `q` / `?` / `r` | page-wide; `Refresh` re-lists the sessions and re-reads the transcripts |
| | `CyclePaneForward` / `CyclePaneBackward` | `Tab` / `BackTab` | cycle the panes |
| `interactions` (nav, search) | `Open` | `Enter`, `i` | on an interaction: into its tree; on a session: read it, fold / unfold it |
| | `ToggleFold` | `Space` | fold / unfold the session the selection is in |
| | `ToggleFlat` | `t` | list the interactions by session / all together |
| `trace` (nav, search) | `ToggleFold` | `Space` | show / hide a subagent's spans |
| | `Open` | `Enter`, `i`, `l` | into the detail |
| | `Back` | `h` | back to the interactions (`Esc` too, once the search is cleared) |
| | `ReadWhole` | `o` | read the whole output / response of the row; again, back to its start |
| `detail` (nav scrolls) | `ReadWhole` | `o` | the same, for what the pane shows |
| | `Back` | `h`, `Esc` | back to the pane it was entered from |
| `files` (nav, search) | `CopyPath` | `y` | copy the file's path |

## Startup errors

Any problem in the user config stops vig from starting and prints a message
naming the file — vig never silently falls back to the defaults when a
config file is present. The categories:

- **Syntax errors** — reported with `file:line:column` and the parser's
  message, e.g. for a `page "git" {` left unclosed:

  ```text
  Error: failed to parse config file /home/you/.config/vig/config.kdl
    /home/you/.config/vig/config.kdl:1:12: No closing '}' for child block
  ```

- **Unknown names** — top-level blocks, pages, panes, themes, icon /
  image-preview modes, preset names, keys and actions are all validated;
  each error lists what was expected. Typos cannot go unnoticed.
- **Structural errors** — a layout that places a pane twice or places
  nothing, a slot without `then=` / `when` cases, a `bind` without
  `select=` / `detail=`.
- **Value errors** — an interval below its minimum or without a unit, a
  `procs-history` out of range, a `projects-board` with the wrong argument
  shape, a `repo-config` other than `"on"` / `"off"`.
- **Cross-references** — your `app` binding to a page not listed in
  `pages`, or to the removed `actions` page.

The repository-local `.vig.kdl` layer is the one exception: it degrades
instead of aborting (`ignored .vig.kdl: <reason>` in the status bar). See
[Troubleshooting](troubleshooting.md#vig-refuses-to-start-config-error)
for reading the messages in practice.
