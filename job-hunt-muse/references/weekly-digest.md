# Weekly digest — new roles once a week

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
