# Agent setup — what Muse needs to run this skill

> Muse adaptation note: this file replaces the upstream `agent-setup.md`. There is no
> `scripts/setup_dependencies.py`, no `doctor.py`, and no local Python runtime to prepare.
> Muse runs this skill with its own tools.

## What Muse already has

- Web search and browser reading for finding and reading postings.
- The Gmail connector for reading employer replies and for the weekly digest email.
- The Google Calendar connector for putting interviews on the calendar.
- The GitHub connector for checking the candidate's public repositories and papers.
- Document tools for rendering and reviewing CVs, letters, and reports.
- `cron.add` for the weekly digest.
- Spaces, goals, and tracking for the application pipeline.

## What the user supplies

- A CV file or pasted CV text, or the answers to build one from scratch.
- Their target roles, markets, locations, and preferences, asked once and reused.
- Logins on job sites, completed by the user in their own browser when a site needs one.
- A Job Hunt space, built from this skill, to hold the pipeline.

## What is deliberately absent

- No executable scripts are shipped with this skill. Every check that upstream ran as
  a script is a manual check in `references/workflow-checklist.md` in this version.
- No browser automation runs against the user's daily browser. Muse reads pages with
  its own browser.
- No application is ever submitted and no message is ever sent for the user.
