# Child processes

A blocking `stat` or `open` on a hung mount sits inside the kernel, and a thread
parked in a blocking syscall cannot be stopped: abort, join and drop are
powerless. Drake therefore runs hang-prone filesystem work in **child processes
it can kill**. A hung mount then costs a killed process, not a frozen window or a
leaked worker. This is also the safe-Rust choice: the in-kernel alternative
(`io_uring` with a linked timeout) needs `unsafe` (see [[Threading]]).

## The helper binary

`drake-fsio` ([`crates/drake-fsio`](https://github.com/DrakeFM/drake/tree/main/crates/drake-fsio))
is a slim, GTK-free host of these children. It starts in a few milliseconds
with a fraction of the memory a re-exec of the full GUI binary needs, which
matters because a busy window starts many of them.

- It is built and installed with `drake`, into the same folder.
- It is locked to `drake` by an **ABI hash**: a fingerprint over the sources of
  `drake-fsio`, `drake-core`, the build scripts, `Cargo.lock`, `tuning.toml` and
  the enabled features. `drake-fsio --abi` prints it.
- The GUI probes the adjacent `drake-fsio` in the background (2 s limit),
  compares the hash and **pins the verified file** by keeping it open, so a later
  installation cannot swap what the children execute. The decision is made once
  per process.
- Until a pin exists, or when the check fails, `drake` starts the same children
  from its own executable. Nothing waits for the check, and nothing breaks
  without the helper; it is only slower.
- `cargo xtask install` installs `drake-fsio` first and by rename, so a newly
  started `drake` never finds a half-written helper.
- The build fails if `drake-fsio` links a GUI library.

Running `drake-fsio` by hand prints that it is an internal helper of `drake`.

## Helper modes

Each mode is one command-line flag. All of them run before GTK would be
initialised and never open a display; a GUI launch refuses a helper flag.

| Flag | Work | Notes |
| --- | --- | --- |
| `--probe-dir PATH` | Classify a path before navigation | A folder counts as readable only after a successful listing |
| `--read-dir PATH` | List names and entry types | No per-entry `stat`, no link following, so automounts are not triggered |
| `--read-link PATH` | Resolve a link's target kind | Separate from the listing |
| `--stat-batch` | Metadata for a batch of visible rows | Owner, group, mode and ACL lookups stay in the child because NSS and xattr queries can block too |
| `--walk-dir all\|visible PATH` | Breadth-first recursive walk | Serves both the flat view and the recursive search |
| `--mutate-one` | One rename, creation, link or link edit | Replies with what committed |
| `--trash-batch` | Move a batch to the trash, one authorised operand at a time | See [[File Operation Engine|File-Operation-Engine]] |
| `--trash-check`, `--trash-identities` | Read-only checks after a trash child died | Classify the operand in flight |
| `--transfer-job` | Copy, move, permanent delete | Journaled for copy and move |
| `--reversal-job` | Undo and redo | Own journal |
| `--bookmark-edit` | Change the bookmarks file | Under a file lock, replaced atomically |

The source is
[`crates/drake-fsio/src/headless/mode.rs`](https://github.com/DrakeFM/drake/blob/main/crates/drake-fsio/src/headless/mode.rs).

Children that need GUI libraries run from the `drake` executable itself, not
from `drake-fsio`: `--preview-session PATH` (media preview) and
`--pdf-session PATH` (PDF rendering).

## Framing

- **One-shot requests** use a little-endian `u64` length followed by exactly
  that many payload bytes. Inside, NUL-delimited fields preserve Unix path
  bytes. A truncated request is rejected, never executed with shortened
  operands.
- **Sessions** (transfer, reversal, preview) use tagged frames: a one-byte tag,
  a little-endian `u32` length and the payload.
- End of input at a frame boundary ends a stream; end of input inside a header
  or payload is an error. Whether a boundary end was expected is the client's
  decision.

Each protocol owns its schema; sharing the byte framing does not make the
protocols interchangeable.

## Signals and parent death

- **Mutating children** (transfer, reversal, single mutation, trash, bookmark
  edit) ignore `SIGTERM`, `SIGINT` and `SIGHUP`. Whether they stop is the
  parent's decision over their protocol; a closed stdin (the parent died) is the
  backstop where the protocol has one: a transfer rolls back, a reversal
  compensates, a trash stops before its next file.
- **Read-only children** keep the default signal action.
- Read children are spawned `kill_on_drop`: dropping the future that waits for
  one requests its termination.
- `SIGKILL` does not guarantee a prompt exit from kernel I/O either. A kill
  request is not proof of exit, and parent deadlines bound waiting, not the
  syscall.

## Probes and metadata

- Opening a folder (at start, or from inside a window) goes through the same
  deadline-bounded probe. A timeout and a failure to start the helper are
  distinct diagnostics; warnings include the reason and the count of open file
  descriptors.
- A cold start that cannot open the requested path still opens a window, at a
  fallback location, with a message. Navigation inside a window that fails keeps
  the window where it is.
- Listing publishes names and entry types first. Visible rows then request
  batched metadata from the stat child; a failed `lstat` leaves the fields empty
  and the row can be asked again.
- Path completion can publish ordinary folders first and a second,
  symlink-resolved result afterwards; a failed link resolution leaves the first
  result usable.

## Walking

The walk child streams relative paths, size, modification time and entry type
in breadth-first discovery order:

- It follows a symlinked root to its target but never follows links below it.
- It enters nested disks, network and FUSE mounts and automounts below the root,
  and skips pseudo filesystems and locations already walked. Unmounted nested
  subvolumes are skipped; a mounted `/.snapshots` is skipped unless hidden files
  are shown.
- The breadth-first queue is capped by folder count and by a computed byte
  budget; a configured record cap covers files and folders. A capped walk says
  so; it never looks like a complete one.
- Unreadable subfolders are counted in the end status. An unreadable root or an
  invalid stream fails explicitly.
- There is no walk deadline, since a large tree legitimately takes long;
  cancellation ends it. A hung mount can stall a walk until it is cancelled.

## Bookmarks

All windows share one serial bookmark queue. Paths are validated before the
file lock is taken, because a probe can block. The bookmarks file holds
byte-preserving file URIs with optional labels; entries Drake cannot decode are
preserved. An exclusive lock on a sibling file serialises even separate
processes. Each edit is a killable child that reads a complete request and
replaces the file atomically under the lock. A timeout leaves either the old or
the new file but cannot say which; the next edit waits until the previous child
has exited. Closing the window that asked drops only the presentation of the
result, not the edit.

## External tools

Drake runs other programs for previews and integrations (`git`, `ffprobe`,
`ffmpegthumbnailer`, `pandoc`, `soffice`, `zoxide`, …). Each is probed at runtime
and optional; see [[Install]] for what each enables.

- Tools that produce output for a deadline run through `output_unless`
  ([`crates/drake-core/src/process.rs`](https://github.com/DrakeFM/drake/blob/main/crates/drake-core/src/process.rs)):
  the tool gets its own process group with draining threads; cancellation kills
  the group, waits, and returns no output. A descendant that escapes the group
  is outside that guarantee.
- LibreOffice conversion uses a separate profile in the preview cache and runs
  one conversion at a time, so it never joins an office session the user has
  open.
- Git requests are killed when dropped; an expired deadline is not proof the
  process is gone.
- zoxide is only read (`zoxide query`) unless `[zoxide] add` is turned on; then
  Drake reports entered folders through `zoxide add`, never by writing zoxide's
  database.
