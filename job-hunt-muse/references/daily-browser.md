# Daily browser — reading job sites in Muse

> Muse adaptation note: this file replaces the upstream `daily-browser.md`. There is no
> CDP browser session, no `browser-session` command, and no OpenCLI in Muse. Muse reads
> job sites with its own browser and web search, and the user logs in in their own browser.

## How Muse reads a job site

- Use `browser.search` to find postings and `browser.open` to read a posting page.
- Use a live browser task when a page needs interaction: a search box, a filter, a
  consent banner, or a login the user completes themselves.
- Save every page you read verbatim under the run workspace `raw/` before extracting
  anything from it.

## Login

- Muse never logs in to a job site. When a site needs login, name the site and ask the
  user to log in in their own browser, then wait for their explicit reply that they
  have done so.
- If the user explicitly skips login, use sources that need no login and record which
  sites were missed in the report.
- A 403, a bot challenge, or a login wall is a **site refusal**: stop that site for the
  round and say so. It is never evidence that the market has no matching jobs, and it
  is never routed around through another tool.

## Consent

- If a browser task asks the user for consent, say so immediately in the user's
  language and wait for their reply before continuing.
