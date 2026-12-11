# Discovery sources — the Muse source catalogue

> Muse adaptation note: this file replaces the upstream OpenCLI adapter catalogue. The
> adapter commands, identity-field checks, and `check_opencli_result.py` do not exist in
> Muse. Sources below are read with Muse's browser and web search. The measured facts
> about each source (login needs, empty fields, bot blocks) are kept from upstream
> measurements dated 2026-08-09 to 2026-10-07; they are not a current access guarantee.

**Read this in discover mode before choosing sources.** The region table in
`modes/discover.md` routes among these sources; this catalogue holds their metadata.
You cannot fill in `shortlist.yaml`'s `sources:` entry for a source without the
identity field and detail route below.

## Sources

### 51job — China, no login

- Domain: `jobs.51job.com`.
- Login: none needed.
- Identity field: `title`.
- Measured: the best no-login source of those measured, and the only one measured to
  return every documented column non-empty. Salary minimum and maximum are plain
  integers.
- Route in Muse: read `jobs.51job.com` search results through the browser, then read
  the detail page for each retained row.

### Indeed — United States site, and country sites

- Domain: `www.indeed.com` for the US; country sites `nl.indeed.com`,
  `de.indeed.com`, `uk.indeed.com`, `cn.indeed.com`.
- Login: none needed for search.
- Identity field: `title`.
- **Measured defect:** search can return rows with EMPTY title, salary, and tags while
  id, company, location, and URL are populated. The rows exist — recover each row by
  reading its detail page before judging it.
- **US-only behaviour:** a search that resolves locations against a US gazetteer returns
  US rows for a European city. Outside the US, read the country site through the
  browser route, never a US-site search. Expect a bot block there: a Cloudflare
  challenge was observed on 2026-09-08 and an HTTP 403 on 2026-09-20.
- Route in Muse: search the country site in the browser, then read each detail page.

### LinkedIn — needs a login

- Domain: `www.linkedin.com`.
- Login: required. The user logs in in their own browser; Muse never logs in.
- Identity field: `title`.
- Measured (Netherlands round, 2026-09-20, logged in): search returned 18 rows with
  title, company, location, and URL non-empty on all of them; salary was EMPTY on 17
  of 18, so a round that filters LinkedIn cards on pay discards almost everything and
  must recover pay from the detail read or leave the field empty. Detail reads returned
  title, company, location, workplace type, job type, listed date, applicants, apply
  URL, and description. Take the posting link from the search row (a `/jobs/view/<id>`
  link), not from the detail capture.
- Use country-qualified locations: a bare city name can resolve to a US location.
- Intermittent navigation failures were observed and recovered by one bounded retry.
  Treat them under `references/network-recovery.md`; if they persist, record the row
  as detail-unavailable with the captured failure rather than stopping the site.

### BOSS Zhipin — China, needs a login

- Domain: `www.zhipin.com`.
- Login: required.
- Identity field: `name`, NOT `title`. Asserting non-empty `title` here would fire on
  every healthy row.
- The city must be set explicitly for any geography other than Beijing.
- The keyword query is optional; omitting it returns recommended roles rather than a
  keyword search, which is a different thing and must not be reported as a keyword result.

### Upwork — freelance, needs a login

- Domain: `www.upwork.com`.
- Login: required.
- Freelance and contract work, not salaried postings. A row carries budget and type
  instead of a salary band, so a fit verdict built on salary constraints does not apply.

### Nowcoder — interview experience, not a job source

- Domain: `www.nowcoder.com`.
- Search returns interview-experience posts (面经), not postings with a source id a row
  can be traced to. Use it for interview preparation shape in `interview` mode, never
  as a shortlist source. For a Chinese campus round, point to its interview-experience
  and referral threads in the report — a pointer, not a row.

### Maimai — no job-search capability

- Domain: `maimai.cn`.
- Its only read path is recruiter-side candidate sourcing; every output column describes
  a person, not a posting. If the goal is finding jobs, Maimai is the wrong source.
  Say so plainly rather than running it and reporting zero jobs.

### Academic Transfer — research and academic roles, Netherlands

- Domain: `www.academictransfer.com`.
- Login: none needed for search.
- The canonical board for research and academic roles in the Netherlands. It was not
  measured as an adapter upstream, so treat it as a place to look rather than a verified
  source, and record what was actually read.

## Platform stop-signals

These patterns, when they appear in a failed read, stop the site for that round:

| Signal | Pattern |
|---|---|
| Indeed Cloudflare challenge | `Indeed served a Cloudflare challenge page` (observed 2026-09-08) |
| HTTP 429 rate limited | `HTTP 429` |
| Human verification | `verify you are human`, `captcha`, `滑块`, `安全验证`, `风控`, `操作过于频繁`, `访问受限` |
| Guest-group denial | `抱歉，您所在的用户组(游客)无法进行此操作` — a login request, not a CAPTCHA |

**When one fires: stop that site for that round.** Do not retry. Do not change
parameters and retry. Do not route around it. Hand the page to the user and follow
`references/user-recovery.md`. Resume in a new bounded round only after explicit
confirmation. If access remains unavailable, offer the partial results or the degraded
output below.

## Degraded fallback — the direction-level shortlist

When no real postings can be retrieved, the output is a direction-level shortlist
with these six fields per direction (3–5 directions), plus the disclosure block
defined in `modes/discover.md`:

1. **Direction** — the role family, not a job title copied from a JD you could not fetch
2. **Search terms** — the exact keywords to search, in both languages of the market
3. **Suggested filters** — seniority, work model, language, employment type filters
4. **Why it is steadier than the original JD** — the visible, checkable reason, not
   "similar title"
5. **Titles and signals to avoid** — the titles and phrases that indicate a worse fit
6. **Manual-collection priority** — which source the user should open first, and why

A direction-level shortlist has no posting entries. Use `rows: []` in both
`shortlist.yaml` and `candidate-match.yaml`; the directions belong in the Markdown
document. Empty lists satisfy the checks without claiming a posting exists. That is the
whole point: the failure mode being defended against is a model filling an empty result
with plausible-looking jobs.
