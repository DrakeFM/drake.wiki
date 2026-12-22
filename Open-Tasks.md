# Open tasks

Concrete open items: known gaps in what exists, and planned work small enough to
name. The larger direction is on [[Roadmap]]. Each item says what is missing;
none carries a date.

## Recovery and file operations

- **A crash in the middle of an "Edit link" undo or redo needs manual
  recovery.** If the reversal is killed after the link was swapped but before its
  outcome was recorded, the new link's identity is not in the journal, so
  recovery cannot tell it from a change made by someone else. Recovery then keeps
  the journal and the backups for manual resolution instead of compensating;
  no link is lost. Killed earlier or later, it recovers automatically.
- **Write locks are per process.** Two Drake processes do not share a write
  lock; the daemon's `Mutating` and `Done` requests are reserved and ignored.

## Testing and platforms

- **Wayland suites on more compositors than Sway.** The suites start a private
  headless Sway, so Sway is a test dependency. Running them on GNOME, Hyprland,
  niri and others needs a per-compositor way to size and place a floating
  window (`hyprctl`, `niri msg`, …); Mutter offers none.
- **Distribution, compositor and filesystem matrix in virtual machines**, so
  behaviour on other distributions, compositors and filesystems is tested,
  not assumed.

## Views and previews

- **Multi-folder view** (see [[Roadmap]]). Until it exists, the sidebar's Trash
  lists the home trash only; files trashed from another disk sit, intact, in
  that disk's own trash folder.
- **Markdown preview: link hover and Back/Forward history** for links followed
  inside a rendered document.

## Staging shelf

The shelf is pointer-only today. Planned next steps: folders as entries (after
a review of undo for nested folder transfers), more ways in (a key, a menu item,
adapters), dragging out, a third action, marking entries whose file has gone,
and keyboard access. See [[Staging Shelf|Staging-Shelf]].

## Input and dialogs

- **Dialog key hints are fixed strings.** The `Esc` and `Enter` chips do not
  read the keymap, so rebinding `confirm` or `cancel` makes them wrong, and an
  explicitly defaulted Cancel shows no `Enter` chip (see
  [[Dialog Keyboard Contract|Dialog-Keyboard-Contract]]).
- **Held Ctrl+Tab cycling.** Ctrl+Tab steps through regions like F6; a held,
  Alt+Tab-style cycle with a preview of every region is not built.
- **File-view rows claim clicks inconsistently**, so empty-space detection still
  needs a pick walk inside the file-view region.
- **A passive refresh can close a just-opened context menu** when the refresh's
  focus restore lands after the menu took focus.
- **Start mode validation.** `[drake] mode` accepts a deep mode name such as
  `search`; only unknown names are rejected.
- **No test asserts that every deep mode has a built-in exit key.**
- **Popup variants.** Only the Secure variant's badge exists; masking, clipboard
  and log exclusion and wiping on close, and the Wizard, Unavailable and Pending
  variants are not built. `Surface::anchored().present()` only logs a warning.

## Adapters

- **No MCP tool for named actions or job cancellation.** Any daemon client can
  send `Command::Action` and `cancel_job` (see
  [[Daemon Protocol|Daemon-Protocol]]); `drake-mcp` exposes neither.
- **No events over the daemon protocol.** Clients poll with `snapshot`; there are
  no notifications or MCP resources.
- **Window ids inside a process** come from a plain counter that would wrap after
  2³² windows; checked allocation is outstanding.

## Execution model

- Nothing produces the `Deferred` effect state yet.
- Mutation jobs run under the job manager with their own lifecycles, not under
  the read scheduler.
- There is no bounded quarantine for threads stuck past their deadline; the few
  reads on Tokio's blocking pool can leave a blocked thread behind after a
  timeout.

## Strings

- Not every user-visible literal is in the string catalogue yet, and there are no
  translations.

## Documentation

- **Generate [[Key Reference|Key-Reference]] from the binding catalogue**
  (`catalogue.rs`, `defaults.toml`, `modes/*.toml`), so the page always matches
  the shipped defaults.
