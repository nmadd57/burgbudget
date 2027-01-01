# Security log

Dated findings from the monthly security review, newest first.

## 2027-01-01

**Access limits:** the review had no GitHub API or push access, and the Outline document was not reachable. PRs, alerts and workflow run results were not checked, nothing was merged, and this entry still needs copying to the Outline findings log.

**Checked:** data pipeline, templates, workflows, Dependabot branches, `npm audit`, tracked data files, a pattern search for secrets, and the live site.

**Found**
- Live site is stale: it serves data generated 2026-08-03 while the repo has 2026-12-28 data (FY2027 missing). Likely cause: pushes made with `GITHUB_TOKEN` do not trigger the deploy workflow.
- Script injection: chart JSON used `dump | safe`, so a `</script>` in a label parsed from a city PDF would run on the site. Reproduced in a local build.
- Redirects from the source site were followed to any host and the final URL was published as a document link.
- `npm audit` before the fix: 18 high, 2 moderate, so the `npm audit --audit-level=high` job should be failing.
- `http://burgbudget.com/` answers 200 with no redirect to HTTPS.
- FY2016 is low confidence and its revenue table is incomplete.
- `security.yml` and `dependabot.yml` are present. No secrets matched. Data files have no errors, unexpected hosts or markup; `npm run validate` passes.

**Changed**
- Added a `jsonScript` filter that escapes `<` in chart data.
- Fetches now reject a final URL outside `https://www.fitchburgma.gov`.
- Deploy workflow also runs after a successful data refresh.
- Updated the lockfile (and the `cheerio` and `markdown-it` ranges).

**Open**
- Remaining audit findings come through `cheerio` (`domutils`, `parse5`); clearing them needs major-version overrides or an upstream release. These are denial-of-service issues in the parser of pages from the city site.
- Review the open Dependabot PRs; several npm bumps may be superseded by the lockfile update.
- `update-data.yml` gives `contents: write` to the same job that installs packages and parses PDFs. Splitting it into a read-only fetch job and a commit job would narrow this.
- No size or time limits on downloads, and `validate.mjs` would not catch a document catalog that came back empty.
- Enable "Enforce HTTPS" or the equivalent Cloudflare redirect.
