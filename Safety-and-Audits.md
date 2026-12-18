> Mirrored from [the book](https://terramike369.gitbook.io/xahau-hooks) (repo: terramike/xahau-docs).

# Safety and Audits

## The boundaries we publish

- The **agent skill never signs and never installs Hooks.** Its
  security boundary is the user's own Xaman phone tap.
- The **hooks skill never installs on mainnet.** Its installer
  refuses any network but Xahau testnet in code, before it loads
  a signing library or reads a key.
- **No hook of ours goes to mainnet without an audit first.** Our
  auditor of record is SOL; his verdicts are filed verbatim, and a
  clearance for one thing is never read as clearance for another.

## Evidence classes

The registry's labels — VERIFIED-SOURCE, OBSERVED, UNKNOWN — are
defined on the [registry page](registry.md). They never promote:
a familiar-looking hash, or source that compiles to a *different*
hash, stays OBSERVED.

## Maintainer profiles

The sibling XRPL skill carries a HOL Guard maintainer profile:
https://hol.org/guard/extensions/command.xrpl-muse-skill — a
maintainer profile is **not** a security certification or an
official endorsement, and we say so wherever we link it. Listings
for the two Xahau skills are in progress.

## Reporting

Corrections are welcome and wanted: open an issue in the relevant
repo with a transaction hash or a reproducible build — evidence,
not opinion, is how pages here change.
