# Publication rules

The Drake repository and this wiki are public. These rules come from the
repository's [`AGENTS.md`](https://github.com/DrakeFM/drake/blob/main/AGENTS.md)
(section "Publication"); if the two disagree, `AGENTS.md` wins.

## Identity

Commit only as:

```text
HollowPhobos <269428148+HollowPhobos@users.noreply.github.com>
```

## No personal data

No personal data in code, docs, fixtures, screenshots, logs or commit messages:

- no real names,
- no email addresses,
- no employers,
- no host names,
- no home paths.

Test fixtures and examples use neutral names such as `/home/user` or `~/`.
Before attaching a log or a screenshot, look for paths, host names and file
names that say more than the problem needs.

## Decisions as rules

State decisions as plain rules, never as who decided when. Write "a permanent
delete asks first", not who chose it or on which date.

## History belongs in commits

A comment explains why the code is the way it is now. Never narrate development
history in code: no "renamed from", "used to", "after the refactor". History
belongs in commit messages. The same holds for this wiki: pages describe Drake
as it is, and planned work is marked as planned (on [[Roadmap]] and
[[Open Tasks|Open-Tasks]], or in an explicit "Not yet" note).

## The repository's contents

The repository holds Rust and Markdown only, plus the TOML data Cargo and Drake
read. Build steps, test harnesses and tools are written in Rust (see
[[Building]]). External corpora used for testing record their provenance and
licence, pin a version and verify checksums; large files stay out of git.

## Licence

Drake is licensed under either of the MIT licence or the Apache License 2.0, at
your option. A binary built with the default `preview-rich` feature links
poppler, which is licensed under the GPL, so such a binary is distributed under
the GPL's terms.
