# Philosophy

Drake is named after Frank Drake and the Drake equation: searching through vast
unknown space for something. Its reference for interaction quality is Windows
Explorer, for its clarity, forgiveness and directness, rather than feature parity
with another file manager. This page describes what Drake's behaviour is meant to
achieve and why. [[Pillars]] applies these principles to individual capabilities,
and the [[Design System|Design-System]] to the visual surface.

## Drake explains itself

Every decision Drake makes (where a file lives, which tool it uses, why a setting
exists) should be explainable to anyone, from a first-time Linux user to an expert.
This is the Pioneer Plaque principle: built to be understood by whoever is looking.
Drake does not assume the user is an expert, and it does not condescend to one.

In practice this means messages that say what happened and what Drake did about it:

- A start path that cannot be opened names the reason and where Drake opened
  instead: "~/Projects does not exist; opened ~ instead".
- A cursor whose file is hidden by a filter is told where it went, instead of
  silently jumping to a neighbour.
- A preview that needs a missing tool or GStreamer plugin names it.
- The configuration template explains every option next to its default.

Not yet: inline explanations (why `.Trash` lives where it does, what XDG means),
descriptions of the external tools Drake uses, and a `drake --explain` option that
narrates what Drake is doing.

## Every failure has a place

Drake never silently swallows an error, and it never sends you elsewhere (a
terminal, a journal, another window) to learn what happened. Every failure you can
cause has a definite place where the answer appears.

The strip below the file view is that place. It carries, in this priority:

1. **Errors and warnings:** what you just did failed. Warnings are drawn in the
   theme's warning colour, errors in its danger colour. A newer message replaces the
   older one. A message stays `[status] message_secs` and waits while the pointer
   is on it; it can carry one action button.
2. **Job progress:** one row per running file operation, with what it does, the
   current file, progress and a cancel button. The rows float over the end of the
   file list instead of pushing it up.
3. **Context:** the cursor's file with nothing marked, otherwise the marks and a
   cursor outside them.

Nothing the bar shows should vanish without a record: it is meant to be in the log
too, so you can reconstruct what happened later. Warnings and errors reach the bar
through Drake's log, which writes them to the log file and routes them to the
status bar of the window they concern.

Not yet: some messages are put on the bar directly and are not logged.

The status bar is one line; long messages are shortened in the middle
(`/very/long/.../filename`) by GTK, never cut in the code, and the full text stays in
the tooltip and the log.

Every running file operation stays visible: the job rows are not paginated, scrolled
away or truncated. If a hundred jobs run, you see a hundred rows, and you probably
want to know that.

## Forgiving by default

- Copies, moves, renames, creations, links and moves to the trash can be undone.
  Permanent deletion is a separate, explicit action that asks first.
- Cancelling a copy or move rolls back what it had done. An operation interrupted by
  a crash is offered for recovery on the next start.
- Delete never silently turns into permanent deletion when the trash fails.
- Selection is forgiving: the cursor and the marks are separate, so looking at
  another file does not lose a collected selection.

## A bad path never gives a blank window

A new Drake window always opens. If the requested path is unusable, it falls back to
Home and says what happened. The check runs in a helper process under a deadline
while the window is already on screen, so a start path on an offline network mount
cannot freeze the launch.

Drake deliberately does **not** walk up to the nearest existing parent when a path
does not exist. That would silently open a guessed folder and break the user's
model of where they are, and an automated caller's model of what it asked for. On a
hostile filesystem it would also widen the gap between checking a path and using
it. Drake opens exactly the path given, the folder of a file given, or Home.

The fallback is only for opening a new window, where the alternative is no window at
all. Inside an open window, navigation is strict: a bad path reports an error and the
window stays where it is.

## The window never waits on the disk

A file manager's worst moment is a frozen window over a hung mount. In Drake, every
filesystem access runs off the GTK main loop, in background tasks or in killable
helper processes with deadlines. The window keeps responding; a slow answer becomes
a status message, not a hang.

## Drake does not change other programs' settings

Drake writes only its own files. It reads MIME associations and other desktop
configuration but never changes them as a side effect of an ordinary action, and its
Git integration never writes to a repository. The one exception is opt-in
(`[zoxide] add`) and goes through zoxide's own command. Changing such configuration,
if it is ever wanted, gets a dedicated menu built for that purpose.

## Two ways to work, one set of tasks

Shallow mode works like the file managers people know; deep mode is built for the
keyboard. The goal is that every task can be completed in either style: a deep user
never needs the mouse, and a shallow user never needs to learn deep's syntax.

Not yet: this parity is incomplete. Filename search through the search line, for
example, is part of deep mode only.
