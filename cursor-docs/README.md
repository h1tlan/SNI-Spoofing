# Cursor-generated documentation

This directory contains documentation generated from direct inspection of the
current repository contents.

## Document map

- `project-overview.md` - what the project is, what problem it appears to solve,
  and the major design ideas.
- `architecture-and-flow.md` - a source-driven walkthrough of how the runtime
  starts, how a connection is handled, and how packet interception is used.
- `configuration-and-environment.md` - configuration keys, dependencies,
  platform assumptions, and important caveats.
- `how-it-works-in-plain-english.md` - a plain-language walkthrough of the
  packet, TLS, and proxy behavior for readers who want a less source-oriented
  explanation.
- `source-code-map.md` - file-by-file responsibilities and guidance for reading
  the codebase quickly.

## Scope of these docs

These docs describe the repository as it exists today:

- a small Python codebase
- no automated tests in the repository
- very little original documentation
- behavior inferred from the actual implementation, not from external claims

Where intent is not fully documented in the code, the docs say "appears" or
"likely" rather than overstating certainty.
