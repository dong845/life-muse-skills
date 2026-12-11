# Network recovery — when a read fails

> Muse adaptation note: this file replaces the upstream `network-recovery.md`. There is
> no CDP connection or offline routing diagnostic in Muse.

- Distinguish a failed page from a failed search: a search that returns no rows is not
  the same as a search that never ran.
- A timeout alone is not evidence of a cause. Say what actually happened: timed out,
  refused, login wall, or unparsable.
- Retry a failed read once, on the same route. If it fails again, record the failure
  and move on to the next source; do not keep retrying.
- A site that refuses twice in one round is stopped for that round. Report it and
  continue with the sources that work.
