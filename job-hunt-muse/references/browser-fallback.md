# Browser fallback — when a job site will not read

> Muse adaptation note: this file replaces the upstream `browser-fallback.md`. There is
> no OpenCLI adapter and no CDP fallback in Muse. The fallback is Muse's own browser
> task, then the user.

- If a posting page will not read through `browser.open`, try a live browser task on
  the same page.
- If the page still will not read, ask the user to paste the full posting text.
- A 403, a bot challenge, or a login wall is a site refusal: stop that site for the
  round and say so. Never try another route around it.
- A page that cannot be read is recorded as an access failure with the exact reason
  shown beside the job. It is never treated as "no jobs in this market".
