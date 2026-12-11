# Weekly digest and proactive pipeline — new roles once a week, replies as they land

> Muse adaptation note: this file replaces the upstream `weekly-digest.md`. There is no
> `digest.py` or email script in Muse. The digest runs as a Muse scheduled job and is
> delivered in chat.

## Setup

- Ask the user once whether they want a weekly digest of new roles, and on which day.
- Record the standing brief: target titles, markets, locations, seniority, work models,
  languages, salary floor, and what to avoid. Reuse the search-preferences file from
  `discover` mode; do not ask the brief again each week.
- Create the digest with `cron.add`, once a week, running `discover` mode from the
  standing brief with the user present in the sense that results arrive in chat for
  them to choose from.

## Each run

- Run one bounded `discover` round from the standing brief, with the same source caps
  and disclosure rules as a normal round.
- Deduplicate against roles already shown in earlier digests; only new roles are
  reported as new.
- Deliver a shortlist in chat with the same provisional stamps as `discover` mode.
- Never chain into `assess` or `apply` from a digest run; offer them as the next step.

## Change or stop

- Change the brief, the day, or stop the digest whenever the user asks, by updating or
  removing the scheduled job. Say which job changed so the user can see it.

## Proactive pipeline (v0.2)

- Weekly discovery stays dormant until the user's stated search start. State the first
  run date plainly when setting it up, and never start early because a profile exists.
- Each run reads the saved profile and pipeline with `getstate` first, deduplicates
  against roles already in the space, and writes new finds back as unverified.
- With the user's agreement, watch Gmail for employer replies about tracked roles,
  remind before recorded deadlines, and put confirmed interviews on Google Calendar
  with a prep brief prepared the day before. See `references/muse-native.md`.
- Surface each finding once, as one substantive message with a clear next choice.
  Draft follow-ups only. Never submit, send, or message an employer unapproved.
- Record outcomes from replies and interviews with `updaterole` so the learning loop
  in `references/muse-native.md` has evidence to work from.
