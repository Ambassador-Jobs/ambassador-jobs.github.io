# Ambassador Personnel Jobs

Public job board for Ambassador Personnel at **https://ambassador-jobs.github.io/**

Every job, branch office, state and city has its own static HTML page so Google (and Google for Jobs) can crawl it without running JavaScript.

| Page | Example |
|---|---|
| All jobs, grouped by branch, with search | `/` (also `/?q=forklift&state=GA`) |
| Branch office | `/branches/pooler/` |
| State | `/locations/ga/` |
| City | `/locations/ga/savannah/` |
| Job (JobPosting structured data) | `/jobs/<id>-<title-city-st>.html` |
| Sitemap / XML job feed | `/sitemap.xml`, `/feed.xml` |

## How it works
- **Ambassador Desk** publishes jobs: Relay -> Orders -> **Job site** -> Check changes -> Publish. It builds the public job list from the latest eEmpACT Orders report, shows what will be added, removed or changed, and on OK commits `jobs.tsv` here.
- That commit starts the build right away (about 1-2 minutes to live). **Actions -> Build and publish job site -> Run workflow** rebuilds by hand.
- `sync_feed.py --check` validates every line of `jobs.tsv`; `site_gen.py` turns it into the full site, and GitHub Pages publishes it.
- (`sync_feed.py` without `--check` can still pull the old Job Site Feed sheet if that is ever brought back.)

## Security
- The Order Board is never published or connected. Only public job-ad fields (title, city, state, ZIP, pay, type, shift, openings, office, date) ever reach this repo.
- The Desk uses one fine-grained GitHub token, limited to this repository with Contents read/write only. It is stored only in the Desk's browser storage, never in its code, backups or this repo.
- `sync_feed.py` only reads whitelisted columns, checks every field against a strict pattern, rejects HTML/script characters, and drops any row that looks like it contains an email, phone number, SSN or link.
- If `jobs.tsv` is broken, empty or rejected, nothing is deployed: the live site stays exactly as it was.
- Pages have a Content-Security-Policy (no inline or outside scripts), and the hidden Google job data is escaped so it can't inject code.
- The workflow has no default permissions, uses only GitHub's own actions pinned to exact commit SHAs, and doesn't keep repository credentials.
- Repository settings: only GitHub-created actions allowed, SHA pinning required, default workflow token read-only.
- Turn on two-factor authentication for the account that owns this repo.

To change where **Apply now** goes, edit `APPLY_URL` at the top of `site_gen.py`.
