# File operation engine

The file engine lives in `drake-fsio`
([`crates/drake-fsio/src/ops/`](https://github.com/DrakeFM/drake/tree/main/crates/drake-fsio/src/ops)).
It executes copies, moves, renames, creations, trash and permanent deletion,
undoes and redoes them, and recovers from a crash in the middle of one. What the
user sees is on [[File Operations|File-Operations]]; this page explains how it
is done and what it guarantees.

Data integrity and recovery come before features. A guarantee on this page is
one the code gives; where an outcome is unknown, Drake says so rather than
guessing.

## Where each operation runs

Every mutation runs as a job, off the GTK main loop, mostly in a killable child
process (see [[Child Processes|Child-Processes]]):

| Operation | Runs in | Cancellation |
| --- | --- | --- |
| Copy, move | `--transfer-job` child, with a recovery journal | A cancel request stops it cooperatively and rolls back; a kill is the backstop; a death is reconciled by recovery |
| Undo, redo | `--reversal-job` child, with a reversal journal | Compensation under a stall deadline |
| Rename, new folder, new file, links, Edit link | `--mutate-one` child, one operation | A kill at the deadline does not prove that nothing committed |
| Trash | `--trash-batch` child, streamed, no journal | `[timeouts] mutate_ms` is a stall limit renewed by every finished file; one file is authorised at a time |
| Permanent delete | `--transfer-job` child, without journal or staging | Checked between entries; what is gone stays gone |
| Paste of raw bytes (an image from the clipboard) | in-process, into a hidden part file | Only before the write starts; the write itself is not interruptible |

Requesting cancellation is not completing it. The write lock and the
"Cancelling…" row stay until the child has actually exited, and a child stuck in
uninterruptible I/O is never reported as cleanly cancelled.

## Write coordination

A job registers the paths it will write before it starts:

- move and delete lock their sources; copy and move lock the destination
  children (a copy's sources stay readable);
- rename locks both names; a link locks its new name, not its target; creation
  locks its destination folder.

Overlap with an ancestor counts. A job whose scope is busy is refused with a
message naming it. Each job records its exact paths; release is idempotent, and
ownership can move to another owner (for example a reaper) wholly or for some
paths.

Cancellation does not release a scope while a helper might still write. After an
accepted kill without a timely exit, a detached reaper owns the scope until the
exit is confirmed. Trash authorises one operand at a time, so only that operand
stays locked.

These locks coordinate one process. Two separate Drake processes do not share a
write lock.

## Creating and staging

- **Exclusive creation** never overwrites or follows an existing destination.
  "Keep both" retries the next generated name while names are taken.
- **Byte writes** go to a hidden part file tagged with the job and are moved
  onto the requested name without replacing an occupant, so a death mid-write
  leaves at most the hidden part.
- **Moves** within one filesystem are a rename. Across filesystems they are a
  cancellable copy followed by deletion of the source.
- **Copies** count bytes, check cancellation between chunks, and sync data
  periodically. A finished part is renamed into place; partial data never
  appears under the requested name.
- **Replacing** an entry stages the displaced one, so undo can bring it back.
  Replacing a folder merges into the existing destination and keeps its
  top-level folder.

Durability:

- Before-images are written before the intent records that depend on them.
- A same-filesystem exclusive rename keeps the original inode as the only copy
  and needs no before-image.
- Syncs run in workers, never follow symlinks, and dirty victims are synced
  before their only copy is moved. Directory chains are synced component by
  component.
- Staged content that session undo still needs is kept even after the forward
  journal is retired. A failed restore leaves the staged copy in place.
- During a cross-filesystem move's source deletion, the destination may be the
  only copy left; it survives an incomplete rollback.
- Only additions this job can prove it made are cleaned up. A create record
  alone does not prove ownership of whatever now has that name; an occupied
  restore destination is a conflict, never overwritten.

## Undo history

Each window keeps its own session undo history as a **branching tree** with a
cursor, kept by the GUI crate in
[`crates/drake/src/ops/history.rs`](https://github.com/DrakeFM/drake/blob/main/crates/drake/src/ops/history.rs);
the edits it records and their reversal are the engine's. Recording
after an undo starts a newest branch without destroying its siblings. Undo walks
back along the spine; redo follows the newest branch forward.

- Workers do the I/O; recording and committing an undo or redo only fold
  already classified results into the tree.
- A missing precondition (`NotFound`) is a permanent failure; other I/O errors
  can be retried.
- A permanent undo failure seals that edge and keeps history on both sides. A
  permanent redo failure removes that branch and keeps its siblings.
- A running or unresolved failed reversal fences new file operations in that
  window (see [[Core]]).

Session history is not durable: it ends with the window. Crash safety comes from
the journals below.

## Journals and recovery

Running copy and move jobs keep a journal in `$XDG_DATA_HOME/drake/jobs/`
(`~/.local/share/drake/jobs/` by default), one file per job:

- Journals are append-only, and each record is synced before the mutation it
  describes.
- The format (version 3) is NUL-delimited, so raw path bytes survive, and
  records each committed leaf's provenance (created, replaced, merged,
  incomplete). Version 1 text journals remain readable.
- A final `done` record marks forward work that completed but whose parent
  never acknowledged it.
- Undo and redo keep their own versioned reversal journal with the complete edit
  and outcome. A journal in a format Drake does not understand stays on disk for
  manual resolution; it is never read as an empty job.

**Claiming.** Recovery claims a journal with a non-blocking exclusive `flock` on
its inode. A journal that is held belongs to a live job, another recovery or an
unreaped child; it is skipped, not offered. Before use, the path must still name
the locked inode, and reads go through the claimed descriptor.

**At start.** Drake scans for unclaimed journals once per process, off the main
loop, and keeps its claims through the prompt and the chosen action:

- completed work suggests **Keep**, incomplete work suggests **Revert**;
- dismissing the prompt defers the decision to the next start;
- Keep preserves what is on disk and retires the recovery data only once that
  state is durable;
- Revert uses the recorded provenance and the job's own before-images.

Unknown ownership, occupied restore destinations, non-empty pending folders and
unclaimed backups mean the data is kept. If a source survived an unfinished
unlink, recovery compares it with the destination before removing either copy;
a difference is left for the user. A failed or refused recovery keeps the
journal and staging.

## Handing over a result

A transfer child stops and rolls back at its first failed or cancelled source.
On success it records the committed leaves, attempts the `done` record, sends
`Done` and waits. The main thread records the undoable work, emits `FileOpDone`
before `JobFinished`, and then acknowledges, which permits the child to retire
its journal. A failure there can leave a journal behind; recovery handles it.

Journal absence, filesystem completion, an in-memory history fold and permission
to clean up are four different facts, and the code keeps them apart. A child can
report a failure on its wire and still exit successfully: the exit status alone
is not the result.

**Reversal** (undo and redo) sends the complete edit, its identity, direction and
an optional retry id. The child records a foldable outcome before it settles;
a retry appends a newer outcome. A death is resolved against the claimed
journal after the exit is confirmed; an unknown outcome without proof seals the
history edge instead of guessing.

**Cancellation semantics.** `Cancelled` means nothing changed, or a compensation
completed and settled. An incomplete compensation is reported as a failure with
its recovery data kept. After compensation starts, only measurable progress
(units completed, bytes restored) renews its stall deadline; repeated messages
are not heartbeats.

Only a reversal that succeeded as a whole emits path changes and updates the
staging shelf.

## Trash

Trash runs as its own batch protocol, job and undo entry:

- The child reads the whole request first, identifies operands and their
  parents, and re-checks identity before it begins.
- One `go` from the parent authorises one unfinished operand. A stop request,
  end of input or a read error halts later work.
- Accepted progress renews the watchdog. A batch ends **Complete**, **Stopped**,
  **Stalled** or **Broken**; Stalled does not prove the child exited.
- After a confirmed death, a read-only check classifies the operand in flight as
  still present, trashed or unknown. Orphan trash metadata is left alone: it
  could belong to another application.
- A partial trash records the subset that committed, in request order, as one
  undo entry.

Undo restores the exact payload and metadata pair, using same-filesystem moves
with sync barriers. Undoing a copy may move the copied tree to the trash, so
later additions inside it go with it; without a usable trash, a checked
deletion refuses when it detects changes (entry type, size, modification time,
link target). That check is not byte-for-byte equivalence.

## Permanent deletion

Permanent deletion has no journal and no staging: it cannot be undone. It works
relative to held directory descriptors without following links, checks identity
and cancellation between entries, and reports what it deleted. The GUI asks
before it starts.

## Single mutations

Rename, new folder, new file, links and Edit link each run as one request to a
`--mutate-one` child, which replies with what it actually committed.

- **Edit link** creates the new link under a hidden temporary name in the same
  folder and moves it into place with one rename. With the name kept, the new
  link is swapped in atomically and the old entry is removed only once it is
  proven to be the link that was checked; a changed entry is swapped back. With
  a new name, the old link is removed only after the new one is durable. A link
  that changed since the request was formed is refused.
- **Case-only renames** (`notes.md` to `Notes.md`) work on case-insensitive
  filesystems too.
- A timeout, a killed child, or an empty or malformed reply does not establish
  whether the operation committed. Drake then reports an error and records no
  undo entry.

## Wire framing

Transfer and reversal messages share one framing: a one-byte tag, a
little-endian `u32` length, then the payload. Readers never preallocate the
announced length; the buffer grows only with bytes that arrive, so a truncated
or desynchronised stream cannot make either side reserve up to 4 GiB. There is
deliberately no cap below `u32`: `Done` and `Start` carry whole leaf and edit
lists, and a lower limit would fail real large jobs, some after their work has
committed.

## Tests

`cargo xtask test-crash` runs the fault-injection suites against real helper
children; see [[Validation]]. Every crash or data-loss fix comes with a focused
regression test reproducing its cause.
