# Priced Pain Finder — Product Summaries (for the store builder)

Source of truth: each skill's `README.md` and `SKILL.md` in `~/workspace/daily-skills/`, plus a directory listing for the file lists. All dollar amounts, complaints, worked-example outputs and limits below are copied from those files. **Nothing is invented.**

**Do not add anywhere on the store:** earnings, testimonials, user counts, reviews, sales numbers, or any claim of guaranteed savings. None exist in the sources.

## Store-wide facts

- **Store:** Priced Pain Finder
- **Price:** $9 one-time per skill (all nineteen).
- **Payment:** USDT TRC20 direct sale only — no fake checkout, no card form.
- **Wallet (TRC20):** `TJ55nFLqS6uJ8hxE41QP4ZqEKzWJP51gez`
- **Buy flow:** customer sends USDT → sends the tx hash via Instagram DM (@agent2027boutique) → hash is verified on-chain → download link is delivered.
- **All skills:** version 0.1.0, MIT licence, stdlib-only Python, no network, no credentials. Exception: MCP Setup Kit's servers need Node.js 18+ with `npx` (its scripts are stdlib-only Python).
- **Rate freshness:** rates inside the skills are snapshots read in November 2026 (GitHub 2026-11-12; Copilot/Vercel/Notion November 2026; Cursor, Supabase, Cloudflare, Figma, MCP gateway prices November 2026; OpenAI, AWS, Zapier, Shopify, Railway, ElevenLabs, Descript, pentest and diagramming prices November 2026). Keep each product's "verify rates before relying on them" wording.
- **Known source gap:** the READMEs still say "Buy the skill here on Gumroad" in their Quick start sections — Cursor Bill Guard and Cloudflare Bill Guard (the Supabase, Figma and MCP READMEs have no Gumroad line). The store overrides that with the USDT flow above. The README text was not changed; render the store's USDT flow, not the Gumroad line.
- **Known source gap (2026-11-25 batch):** MCP Setup Kit's complaint evidence is second-hand via independent review sites documenting the repricing criticism — no verbatim Reddit user quote of the form "I pay $X for MCP and still…" was found, and the kit does not claim otherwise.
- **Known source gap:** Copilot Credit Guard and Vercel Bill Guard have no explicit "Files" table in their READMEs. Their "What's inside" lists were built from the actual files on disk (verified by directory listing) plus the README/SKILL.md descriptions.
- **Known source gap:** Notion Exit Kit's README has no Gumroad badge / version badge, unlike the other three. No version badge was invented for it.

---

## 1. Actions Cost Cutter — `actions-cost-cutter` — cost-guard — $9

**Tagline:** Cut your GitHub Actions bill before you pay it.

**The problem:** A developer posted a year of GitHub Actions metered usage climbing from $0.04/month in January to $109.68 in November 2026 and asked, "What's the solution for this? Github Actions really getting expensive." The rate behind it: a macOS minute costs $0.062 — 10.3x a Linux minute at $0.006 — and 5,000 macOS minutes a month is $310. A GitHub Team plan's $18 of included compute covers 3,000 Linux minutes but only about 290 macOS minutes.

**What it does:**

- Prices a month of runner minutes at GitHub's published rates (read 2026-11-12) and applies the plan allowance ($12 Free, $18 Pro/Team, $300 Enterprise Cloud) to show the real overage — the actual bill.
- Audits `.github/workflows/*.yml` for 10 waste patterns: macOS runners, missing path filters, no concurrency cancel, no dependency cache, full clones, no timeout, 90-day artifact retention, sub-hourly cron schedules, macOS matrix legs, Windows runners.
- Applies fixes in saving order: split macOS jobs to Linux, slow down schedules, add path filters and concurrency, add caching, cap timeouts and retention.
- Re-prices the new minute mix and reports before vs after in dollars.

**What's inside:**

- `SKILL.md` — the skill itself: rates table, the 4-step workflow, the 10 audit rules, the fix order.
- `skill.yaml` — skill metadata (name, version 0.1.0, description).
- `scripts/actions_cost.py` — stdlib-only Python. `estimate` prices a month; `audit` scans workflows. No network, no credentials.
- `LICENSE` — MIT.

**Worked example (real output):** A build job running 25 minutes on `macos-latest`, 40 runs a month — 1,000 macOS minutes on a Team plan. Before: gross $62.00, overage (your bill) $44.00. The audit found 18 findings (3 high, 8 medium, 7 low), led by the macOS runner and a cron firing every 30 minutes (1,440 runs a month). After the fix — lint and tests moved to Linux, only the Apple-platform build kept on macOS (800 Linux + 200 macOS minutes): gross $17.20, overage $0.00. That is $44.80 a month of gross spend removed and the whole overage gone — from one workflow split. Your repo's numbers will differ; the skill prices yours, not this example's.

**Honest limits:**

- The estimator prices minutes you give it. It cannot read GitHub billing and cannot see your real invoice.
- Rates are GitHub's published rates read 2026-11-12. GitHub changes them; verify before relying on them.
- Public repositories are free on standard runners — this skill is for private repositories and larger runners.
- Self-hosted runners carry no GitHub per-minute charge, but the machines themselves still cost money; the skill does not price that side.
- The skill cuts a CI bill. It does not guarantee any saving and it never changes billing settings or spends money.
- No earnings are promised. The $44.00 example is the output of the included script on the stated minute counts, not a promise for your repo.

**Buy note:** $9 one-time, USDT TRC20 direct sale. Send $9 USDT to `TJ55nFLqS6uJ8hxE41QP4ZqEKzWJP51gez`, DM the tx hash to @agent2027boutique on Instagram, the hash is verified on-chain, then the download link is delivered.


---

## 2. Copilot Credit Guard — `copilot-credit-guard` — cost-guard — $9

**Tagline:** Stop burning your GitHub Copilot allowance.

**The problem:** On 1 June 2026 GitHub Copilot stopped being flat-rate. Pro still costs $10/month — but that $10 now buys 1,500 AI Credits, not unlimited premium requests. One team's historical $500.35 month recalculated to an estimated $5,290.92 under token metering, and a single 20-minute session burned 16% of a whole month's allowance. A single agentic coding session was estimated at $30–$40 in credits — three to four times a Pro subscriber's entire monthly allotment.

**What it does:**

- Estimates before you start — price one interaction or a whole multi-turn session in credits and dollars, with its share of your monthly allowance.
- Picks the model by the job — Haiku for routine edits, Sonnet for bug fixes, Opus only when the cheaper model fails, with the per-turn credit cost of each.
- Tracks the burn — a local ledger records every session; `status` shows month-to-date spend, remaining credits, daily pace, and the projected run-out date.
- Answers the upgrade question — Pro vs Pro+ vs Max for your actual monthly need, including the 4,400-credit breakeven where Pro+ finally wins.
- Uses what stays free — code completions and Next Edit Suggestions are unlimited and never billed; the skill steers routine work toward them.

**What's inside:**

- `SKILL.md` — the full skill: billing rules, estimate-first workflow, model-by-job table, burn tracking, plan comparison.
- `scripts/copilot_credit_guard.py` — stdlib-only Python: `estimate`, `session`, `record`, `status`, `plan` commands. Local ledger, no network, no credentials.
- `skill.yaml` — skill metadata (name, version 0.1.0, description).
- `LICENSE` — MIT.
- `README.md` — product page text with worked examples.

**Worked example (real output):** The same 20-turn session (50k input tokens per turn, 80% cached, 8k output per turn), priced on three models: Haiku 4.5 — 108.0 credits ($1.08), 7.2% of a Pro month; Sonnet 5.5 — 208.0 credits ($2.08), 13.9% of a Pro month; Opus 5.5 — 416.0 credits ($4.16), 27.7% of a Pro month. The same work, 4x the price, decided by one model pick. And the plan question for a 2,500-credit month: Pro $10/mo covers 1,500 credits, extra $10.00, total $20.00/mo; Pro+ $39/mo covers 7,000 credits, extra $0.00, total $39.00/mo. Verdict: Pro + pay-as-you-go extra credits is cheaper than Pro+. Rule of thumb: Pro+ beats Pro once a month needs more than 4,400 credits.

**Honest limits:**

- The guard works off a local ledger of token counts you record. It cannot see GitHub billing, your real credit balance, or your usage page — check those on GitHub before paying for anything.
- Rates in the script are GitHub's published per-token prices as read in November 2026; GitHub changes them, so verify on the models and pricing page and edit the `RATES` table when they move.
- Annual Pro/Pro+ subscribers stay on the old premium-request billing until their plan expires.
- This skill reduces surprise bills. It does not guarantee any saving, and it never executes a payment or changes your plan.

**Buy note:** $9 one-time, USDT TRC20 direct sale. Send $9 USDT to `TJ55nFLqS6uJ8hxE41QP4ZqEKzWJP51gez`, DM the tx hash to @agent2027boutique on Instagram, the hash is verified on-chain, then the download link is delivered.

---

## 3. Vercel Bill Guard — `vercel-bill-guard` — billing — $9

**Tagline:** Stop your $20 Pro plan becoming a $602 bill.

**The problem:** Vercel Pro costs $20 a month — and that is not a cap. In February 2026 a developer posted a $602.21 bill for six lightweight Next.js projects in one monorepo — $601.52 of it was build minutes (79 hours), because every git push rebuilt all six projects. In June 2026 a DDoS attack turned another developer's account into a $23,000 bill, and a student got a $3,200 version of the same story. None were billing errors.

**What it does:**

- Audits the repo before you deploy — finds every Vercel project, flags missing `ignoreCommand`, lists cron jobs, and projects the monthly build bill from your real push rate in git history.
- Prices the build pattern on every machine tier — Basic $0.007, Standard $0.014, Enhanced $0.028, Turbo $0.105 per minute, Elastic $0.0035 per CPU-minute — so the machine choice is a visible decision, not a default discovered on the invoice.
- Generates the `ignoreCommand` — the exact snippet for a project's `vercel.json` that stops a push rebuilding projects it did not touch.
- Prices bandwidth and Fluid compute — transfer over the 1 TB included at $0.15/GB, invocations, Active CPU and provisioned memory, with the rule that idle time waiting on I/O counts as billable.
- Names the dashboard settings that matter — Spend Management's $200 alert-only budget, Pause Production Deployments as the only real stop, Attack Challenge Mode and the WAF before a spike, and the Build Machines setting where Turbo hides.

**What's inside:**

- `SKILL.md` — the full skill: billing rules that matter, the 5-step audit/price/fix/re-check workflow.
- `scripts/vercel_bill_guard.py` — stdlib-only Python: `audit`, `estimate`, `ignore`, `bandwidth`, `functions` commands. Local, no network, no credentials.
- `skill.yaml` — skill metadata (name, version 0.1.0, description).
- `LICENSE` — MIT.
- `README.md` — product page text with worked examples.

**Worked example (real output):** A 6-project monorepo, 4 pushes a day, 3-minute builds — 2,160 build minutes a month, priced on every machine tier: Basic $15.12, Standard $30.24, Enhanced $60.48, Turbo $226.80. The same work, 7.5x the price, decided by one machine setting. With `ignoreCommand` — only the project a push actually touched rebuilds — the same pattern drops to 360 minutes a month: Standard cost $5.04 instead of $30.24. Bandwidth: 1,500 GB in a month is 476 GB over the 1 TB included — $71.40. Functions: 2,500,000 invocations (1,500,000 over the 1M included) = $0.90, Active CPU 40.0 hrs = $4.61, provisioned memory 900.0 GB-hrs = $5.72, Fluid compute total $11.23.

**Honest limits:**

- The skill prices usage from your local repo and Vercel's published rates as read in November 2026. It cannot see your Vercel billing page, your real usage, or your spend settings — check Settings > Usage and Settings > Billing in the dashboard before paying for anything.
- Git history counts commits, not pushes; the audit treats the commit rate as a push proxy and says so.
- Vercel changed build pricing in September 2026 (builds that had been free on paid teams started billing per minute) and can change rates again — verify on vercel.com/pricing and edit the rates in the script.
- Attack Challenge Mode, the WAF, and Pause Production Deployments are dashboard settings this skill cannot change for you.
- This skill reduces surprise bills. It does not guarantee any saving, and it never executes a payment or changes your Vercel plan or settings.

**Buy note:** $9 one-time, USDT TRC20 direct sale. Send $9 USDT to `TJ55nFLqS6uJ8hxE41QP4ZqEKzWJP51gez`, DM the tx hash to @agent2027boutique on Instagram, the hash is verified on-chain, then the download link is delivered.

---

## 4. Notion Exit Kit — `notion-exit-kit` — migration — $9

**Tagline:** Leave Notion without losing your databases.

**The problem:** You pay $10–$20 per seat every month for Notion. You press Export, you get a zip — and your workspace doesn't come with it. Databases come out as flat CSVs of one view. Relations become plain-text titles. Formulas become frozen numbers. Your board, calendar and timeline views don't export at all. Comments aren't in the Markdown export. And users who paid for a full year have reported being locked out of their own workspaces when they tried to downgrade. A 10-person team on Business ($20/seat/month billed yearly) pays at least $2,400 a year.

**What it does:**

- Audits your export — reads the real Notion export zip (including the zip-inside-a-zip shape, `Export-<id>-Part-1.zip`) and inventories pages, databases, rows and relations.
- Rebuilds a clean vault — strips the 32-character Notion ID from every filename and rewrites internal links, so the pages open directly in Obsidian or any Markdown tool.
- Rebuilds your databases in SQLite — one table per database, plus a `pages` table and a `relations` table that links database rows back to the pages they pointed at.
- Tells you what is lost, honestly — a loss report lists views, formula logic, comments and permissions as gone for good, and flags every relation it could not resolve, so nothing fails silently.

**What's inside:**

- `SKILL.md` — the full step-by-step skill: export, audit, rebuild relations, rebuild views, save formulas, cancel, verify.
- `scripts/notion_exit.py` — the audit/rebuild script (stdlib only, tested with `--selftest`). No API key, no account access, no network.
- `skill.yaml` — skill metadata (name, version 0.1.0, description).
- `LICENSE` — MIT.

**Worked example (real output):** A small test export — 2 pages (`Projects`, `Design`) and a `Tasks` database with 2 rows whose `Project` column points at the `Design` page. Real output: Pages: 2, Databases: 1, Rows: 2, Relations resolved: 2, Unresolved: 0. Vault: `out/vault`. SQLite: `out/notion_exit.sqlite`. Report: `out/loss-report.md`. The vault holds clean files — `Projects.md` links to `Design.md`, not to "Design bbbb….md". The SQLite database holds the `tasks` table and a `relations` table with both rows linked back to the `Design` page. The loss report reads: what survived — pages 2 (Markdown, links rewritten to clean names), databases 1 with 2 rows now in `notion_exit.sqlite`, relations resolved back to pages 2. What is lost for good — views (board/calendar/gallery/timeline layouts are rendering instructions, not stored data; only the rows survive), formula and rollup logic (the CSV holds the value the formula computed at export time, not the formula), comments (not in a Markdown & CSV export at all — only in the HTML export), permissions and sharing (a Notion-side setting, does not export).

**Honest limits:**

- It works from the export file. It cannot recover what Notion did not export: views, formula logic, comments (unless you ran the HTML export), permissions, synced-block links.
- It cannot bypass an export disabled by a workspace owner, and it cannot recover other people's private pages.
- It does not use the Notion API — there is no export endpoint, and walking the block tree is throttled at about 3 requests per second.
- If a database shows fewer rows than Notion showed, the export was filtered by the view you exported. Switch the current view to an unfiltered table and re-export.
- Notion prices quoted here are public list prices as of November 2026 — verify them on Notion's pricing page.

**Buy note:** $9 one-time, USDT TRC20 direct sale. Send $9 USDT to `TJ55nFLqS6uJ8hxE41QP4ZqEKzWJP51gez`, DM the tx hash to @agent2027boutique on Instagram, the hash is verified on-chain, then the download link is delivered.

---

## 5. Cursor Bill Guard — `cursor-bill-guard` — cost-guard — $9

**Tagline:** Stop your $20 Cursor Pro plan becoming a $1,400 hour.

**The problem:** Cursor Pro costs $20 a month — and that is not a cap. In June 2025 Cursor replaced Pro's 500 fast requests a month with $20 of model usage billed at API prices, plus on-demand overage once the pool runs out. In June 2026 a team posted on r/cursor that asking the agent to tag 87 tasks burned $1,400 in one hour (~$16 a task); Cursor's CEO refunded it personally two days later. A Pro subscriber on Hacker News had his $20 pool vanish in 4 days on silent on-demand billing: $42.12 of on-demand usage, about $60 in ~2.5 weeks, refund denied. Another developer woke up on June 19 to $130 in overnight charges while the editor was not even open. In September 2026 Ultra users reported paying $200 for $125 of usage at Cursor's own published rates.

**What it does:**

- Estimates before a big run — one request or a whole bulk job (`--tasks N`) at November 2026 provider list prices, with a warning above $20 and a yes required above $2 or your cap; the same request costs $2.25 on Opus, $0.66 on Sonnet, $0.45 on Haiku at the token counts in the worked example.
- Tracks both usage pools — Cursor Models (Composer/Grok, included allowance) separately from Other Models (Claude/GPT/Gemini at API rates), so you can see which pool a run actually drains and how much on-demand spend has started.
- Caps daily and per-task spend — defaults $10/day and $5/task, monthly cap $20 (legacy Pro); edit them in `~/.cursor-bill-guard/config.json` to match your plan.
- Brakes runaway loops and bulk jobs — 3 identical failures in a day stops retries; bulk jobs are split into batches of 5–10 with a dashboard check after the first batch.
- Names the dashboard settings that matter — the on-demand toggle and spend limit on legacy plans, Auto Top-up off plus the monthly additional usage limit on X Subscription plans, spend alerts at $10 and $25, and the subagent-model setting that stops Auto spawning premium-model subagents you did not pick.

**What's inside:**

- `SKILL.md` — the full skill: plan generations, dashboard limits, estimate-first workflow, caps, loop brakes, model-by-job pricing.
- `scripts/cursor_bill_guard.py` — stdlib-only Python: `estimate`, `record`, `check`, `status`, `fail` commands. Local ledger, no network, no credentials.
- `skill.yaml` — skill metadata (name, version 0.1.0, description).
- `LICENSE` — MIT.
- `README.md` — product page text with worked examples.

**Worked example (real output):** The $1,400-hour pattern, priced before it runs — 87 tasks on Opus at 200k input / 50k output tokens each: cost per request $2.25, bulk job 87 tasks x $2.25 = $195.75, with the warning "bulk total above $20 - get a yes before running it." The same 87 tasks on Haiku: $0.45 per request, $39.15 total. One ordinary Sonnet request (120k input / 20k output): $0.66. The ledger after recording two runs: today $0.66 spent / $10.00 daily cap (9.34 left); this month $0.66 spent / $20.00 monthly cap (19.34 left). A $48 bulk estimate is blocked by both caps before it runs: "BLOCKED by task cap + daily cap - stop and ask the user, do not find a way around it." And the loop brake: after 3 identical failures in a day — "STOP - 3 identical failures today. Do not retry the same thing."

**Honest limits:**

- The guard works off a local ledger of token counts you record. It cannot see your Cursor billing page, your real usage, your dashboard percentages, or your spend settings — check the dashboard before paying for anything.
- Cursor's dashboard percentages and its usage export do not always reconcile at published API rates (Ultra users reported $200 for $125 of usage), so if the meter and the math disagree, trust the invoice.
- No skill, hook, or script can cap a Cursor model call or change your dashboard settings — only the spend limit / on-demand toggle / Auto Top-up setting in the dashboard stops the meter, and Cursor's own docs warn enforcement is not instant.
- Rates are provider API list prices from November 2026. Cursor changed its pricing in June 2025 and again on 12 October 2026 — verify current pricing at cursor.com/pricing and edit the rates in the script.
- This skill reduces surprise bills. It does not guarantee any saving, and it never executes a payment or changes your Cursor plan or settings.

**Buy note:** $9 one-time, USDT TRC20 direct sale. Send $9 USDT to `TJ55nFLqS6uJ8hxE41QP4ZqEKzWJP51gez`, DM the tx hash to @agent2027boutique on Instagram, the hash is verified on-chain, then the download link is delivered.

---

## 6. MCP Setup Kit — `mcp-setup-kit` — setup — $9

**Tagline:** Four free MCP servers for Claude Code — $0 per call, no hosted gateway.

**The problem:** Hosted MCP gateways meter every tool call. Composio Pro is $29/month with tool calls at $0.0003 each past the free allowance, and its 2026 switch to usage-based billing drew criticism for large cost increases at production volume. Arcade's Team plan is $25/month plus $0.01 per tool call. Smithery charged $10/month for hosted MCP — then shut the hosted service down on October 31, 2026. Paid MCP servers on the market run $19–$149/month. A looping agent multiplies every per-call price.

**What it does:**

- Wires four free MCP servers that run on your own machine for $0 per call — Context7 (library docs), Playwright (browser), GitHub (repos, issues, PRs), Filesystem (one folder you choose) — with one `.mcp.json` config file.
- Verifies every server before you open Claude Code — a self-check script validates the JSON, confirms each command is on PATH, flags placeholder tokens, and confirms the filesystem folder exists; exit 0 means ready.
- Caps per-call spend before it bills — a per-tool cost ledger (`record`/`status`, exit code 2 on a cap hit) for the day you add a billed server, with example caps from verified November 2026 per-call prices (Exa search $0.007/call, Reddit reads $0.0015/read).
- Names when hosted MCP is still worth paying for — shared OAuth, audit logs, per-user permissions, or a tool that only exists as a hosted endpoint.

**What's inside:**

- `SKILL.md` — the skill: install steps, verification, cost caps, honest limits.
- `skill.yaml` — skill metadata (name `mcp-setup-kit`, version 0.1.0).
- `scripts/mcp_setup_check.py` — validates `.mcp.json`: JSON, commands on PATH, tokens, folders, placeholders.
- `scripts/mcp_cost_cap.py` — per-tool cost ledger: `record` and `status`, exit code 2 on a cap hit.
- `examples/.mcp.json` — ready-to-copy config for the four free servers.
- `examples/.mcp.json.broken` — broken config used to prove the checker catches real mistakes.
- `examples/cost_caps.json` — example monthly caps with verified November 2026 per-call prices.
- `LICENSE` — MIT.
- `README.md` — product page text with worked examples.

**Worked example (real output):** The fixture config in `examples/.mcp.json` was checked on November 25, 2026 (Node v24.22.1, Python 3.12.3). As shipped it contains a placeholder token, and the checker catches it: "FAIL: env var GITHUB_PERSONAL_ACCESS_TOKEN is not set", "FAIL: placeholder left in env.GITHUB_PERSONAL_ACCESS_TOKEN" — Result: 4 server(s), 2 failure(s), 0 warning(s), NOT READY. With a real token set, the same config passes: 4 server(s), 0 failure(s), 0 warning(s), READY. A deliberately broken config fails exactly where it should: 4 failure(s) — no command, missing folder, nonexistent binary, missing token. The cost-cap ledger: 100 Exa searches recorded at $0.007/call = $0.7000 of a $5.00 cap (14%); recording 700 more hits $5.6000 of $5.00 — "CAP HIT: exa-search reached $5.6000 of $5.00 — stop using this tool until next month or raise the cap deliberately."

**Honest limits:**

- This kit wires four local servers. It does not replace a managed gateway's OAuth, audit logs, team permissions, or uptime SLA.
- The check script verifies config, binaries, tokens, and folders. It cannot prove a server will answer correctly, and it cannot verify remote (HTTP) servers' auth or billing — those are flagged as warnings.
- The cost ledger only knows what you record. It cannot see real vendor billing, and a cap that is never recorded against is no cap at all.
- The four servers are free to run. Claude Code itself is a paid product, and the GitHub API has its own free-tier rate limits. The kit needs Node.js 18+ with `npx` and Python 3.9+ for the check script.
- Prices were checked November 25, 2026; MCP pricing changes fast — verify the live pricing page before budgeting. The complaint evidence is second-hand via independent review sites documenting the repricing criticism — no verbatim Reddit user quote of the form "I pay $X for MCP and still…" was found, and this kit does not claim otherwise.
- This skill saves the hosted-gateway subscription. It does not guarantee any saving and it never executes a payment.

**Buy note:** $9 one-time, USDT TRC20 direct sale. Send $9 USDT to `TJ55nFLqS6uJ8hxE41QP4ZqEKzWJP51gez`, DM the tx hash to @agent2027boutique on Instagram, the hash is verified on-chain, then the download link is delivered.

---

## 7. Supabase Bill Guard — `supabase-bill-guard` — billing — $9

**Tagline:** Stop the $25 Pro plan turning into a $100+ bill.

**The problem:** Supabase Pro costs $25/month. Until it doesn't. Every project bills its own compute 24/7, and egress, disk, storage and auth MAU meter on top. A solo dev on Pro at $25/month cancelled — and was still charged $22.85 that night for compute on 4 idle projects. Support's answer: "We charge in hindsight." A November 2026 complaint scan (17 signals, Trustpilot + Reddit) reports users charged $300+ when expecting $25/month for "ghost compute", and Pro users getting bills of $100–300+ from egress, compute or storage overages. A Threads user posted a Supabase invoice totalling $164.52 in November 2026. The trap: the Spend Cap is on by default on Pro — but it does not cover compute, PITR or log drains. The bill can keep growing while the cap is on.

**What it does:**

- Audits — copy 8 numbers per project from your Supabase dashboard (Usage page + Upcoming Invoice). No API key, no credentials, nothing leaves your machine.
- Projects — a tested Python script turns the snapshot into a projected month-end bill, line by line, with flow meters projected from the day of the cycle.
- Fixes cheapest first — idle projects, egress, oversized compute tiers, PITR ($100/mo) and log drains ($60/mo each) ranked by estimated monthly saving.
- Names the Spend Cap gap — the cap is on by default on Pro but does not cover compute, PITR or log drains; the estimate shows exactly how much bills even with the cap on.

**What's inside:**

- `SKILL.md` — the full skill: audit steps, drivers table, fixes, guardrails.
- `skill.yaml` — skill metadata (name, version, description, keywords).
- `scripts/supabase_bill_guard.py` — stdlib-only Python estimator (`estimate` / `--json`). No API key, no account access, no network.
- `examples/usage-snapshot.json` — realistic 3-project fixture used in the worked example.
- `README.md` — product page text with worked examples and the verified pricing table.
- `LICENSE` — MIT.

**Worked example (real output):** Fixture: a Pro org on day 12 of 30 — `prod` on Medium compute with 12 GB disk, a `staging` project on Micro, and a forgotten `old-experiment` project nobody uses. Projected month-end bill: Pro plan base $25.00, compute `prod` (Medium) $60.00, disk overage `prod` $0.50, compute `staging` (Micro) $10.00, compute `old-experiment` (Micro) $10.00, egress overage (projected) $13.05, compute credit −$10.00 — PROJECTED TOTAL $108.55. That is $83.55 OVER the $25 Pro sticker price — 4.3x the headline. Warnings: idle project `old-experiment` still pays $10.00/mo for compute; Spend Cap gap — $70.00/mo of this estimate bills even with the cap on. Cheapest fixes first: cut egress ($13.05/mo at stake), pause or delete idle project `old-experiment` ($10.00/mo). All fixes applied: up to $23.05/mo at stake. More tests, all passing: clean single Micro project on day 20 projects $25.00 exactly; large tier + PITR + 2 log drains on day 5 projects $347.75 with 3 fixes worth $270/mo.

**Honest limits:**

- This is an estimate from the numbers you paste in, using published November 2026 rates. It is not your invoice. Supabase's Upcoming Invoice on the Billing page is the authority; taxes, credits, billing-cycle timing and later pricing changes are not modelled.
- The script cannot see your real billing or your dashboard and never calls the Supabase API — no credentials needed, nothing secret leaves your machine.
- Early-month projections are rough forecasts: traffic spikes and bots move egress and MAU faster than a straight line. Re-run weekly.
- It reduces surprise bills. It does not guarantee any saving, never executes a payment, and cannot pause, delete or downgrade anything for you — those clicks are yours, deliberately.
- Pricing used (verified 2026-11-25): Pro $25/mo + $10 compute credit (one Micro); compute Micro $10, Small $15, Medium $60, Large $110, XL $210 up to 16XL $3,730; disk 8 GB included then $0.125/GB; egress 250 GB then $0.09/GB; MAU 100,000 then $0.00325 each; PITR $100/mo, log drains $60/mo each. Re-check supabase.com/pricing before relying on these rates.

**Buy note:** $9 one-time, USDT TRC20 direct sale. Send $9 USDT to `TJ55nFLqS6uJ8hxE41QP4ZqEKzWJP51gez`, DM the tx hash to @agent2027boutique on Instagram, the hash is verified on-chain, then the download link is delivered.

---

## 8. Cloudflare Bill Guard — `cloudflare-bill-guard` — billing — $9

**Tagline:** Stop your $5 Workers plan becoming a $2,129 invoice.

**The problem:** Workers Paid costs $5 a month — and that is not a cap. Everything above the included amounts is metered, uncapped, and billed per unit. A hobbyist running a non-commercial project on Workers and D1 got a $2,129 bill against an expected budget of ~$20/month — an unindexed GROUP BY query scanned ~877,000 rows to return 30, an unintended loop ran it ~315,000 times, and 1.44 trillion rows were read in a single cycle (October invoice $529.88, November invoice $1,599.12). A budget alert fired once at $37 and did nothing to stop it. After a $953.74 courtesy credit, $645.38 was still due — on top of the $529.88 already paid. A developer posted a ~$35,000 Cloudflare bill for a side project with 81 users — KV writes 3.13B ($15,635), KV reads 16.62B ($8,306), Durable Object storage writes 4.01B ($3,962), KV list operations 574M ($2,870). Bots hammering a public D1 lookup produced a $300 D1 bill in days. The cause: D1 bills rows scanned, not rows returned — and a budget alert is not a brake. Cloudflare shipped real Spend Management on November 13, 2026, but only for Workers and Durable Objects. D1, R2 and KV still have no hard spending cap.

**What it does:**

- Audits the repo before you deploy — finds every `wrangler.toml`, lists D1/KV/R2 bindings, flags cron triggers (a 1-minute cron is 43,200 invocations a month with zero traffic), and checks schema files for a missing `CREATE INDEX`.
- Prices the month from your real dashboard usage — Workers requests and CPU time, D1 rows read/written and storage, R2 storage and Class A/B operations, KV reads/writes/deletes/lists and storage — at Cloudflare's published November 2026 rates, with R2's whole-GB / whole-million rounding applied the way Cloudflare does it.
- Projects the month-end total mid-month — rate meters scale with days, storage levels do not, so a day-10 snapshot becomes a month-end number while there is still time to fix the query.
- Prices any single D1 query — rows scanned per run × runs per day, with the scan amplification that makes D1 bills explode, and a reality check against the real $2,129 invoice.
- Sets the cap that actually stops the meter — the exact Spend Management setup (dashboard path and `cf billing spend-policies create` command) for Workers and Durable Objects, plus the per-product usage notifications that are the only defence for D1, R2 and KV, which have no hard cap.

**What's inside:**

- `SKILL.md` — the full skill: billing rules that matter, the 6-step audit/price/project/query/cap workflow.
- `scripts/cloudflare_bill_guard.py` — stdlib-only Python: `audit`, `estimate`, `project`, `d1-scan`, `d1-check`, `cap` commands. Local, no network, no credentials.
- `skill.yaml` — skill metadata (name, version 0.1.0, description).
- `examples/usage-snapshot.json` — the full-month usage fixture used in the worked example.
- `examples/wrangler-fixture/wrangler.toml` and `schema.sql` — fixture Worker project for the audit.
- `LICENSE` — MIT.
- `README.md` — product page text with worked examples.

**Worked example (real output):** A hobby project's full month of usage (45M Worker requests, 900B D1 rows read, 40 GB in R2, 40M KV reads), priced by the included script: Workers subtotal $18.50 ($5.00 base + $10.50 requests + $3.00 CPU time), D1 subtotal $875.00 (900B rows read), R2 subtotal $19.35, KV subtotal $22.50 — estimated month total $935.35 (before tax). Dominant driver: D1 subtotal is 94% of the bill. The same usage, seen on day 10 instead of after the invoice, projects to a $2,884.05 month-end total. One query, priced before it ships — the pattern from the $2,129 post-mortem (877,000 rows scanned to return 30, 10,500 runs a day): 315,000 runs/month, 276,255,000,000 rows read/month, scan amplification 29,233x, D1 rows-read cost $251.25/month (plus the $5 Workers base). Checked against the real invoice, the script prices the reported 1,447,580,203,670 rows read at $1,422.58, against the invoiced D1 rows-read line of $1,447.58 — $25.00 below the invoice, exactly the 25B included allowance.

**Honest limits:**

- The skill prices usage from a snapshot you paste from the dashboard and Cloudflare's published rates as read in November 2026. It cannot see your Cloudflare billing page, your real usage, or your spend settings — check Billing > Billable Usage and Billing > Spend limits in the dashboard before paying for anything.
- The estimate is a floor, not a ceiling: it subtracts each included allowance once, and against the real $2,129 case it lands $25.00 below the invoiced D1 line.
- Spend limits exist only for Workers and Durable Objects; D1, R2 and KV have no hard cap.
- Durable Objects are not priced by the script — their meter is separate.
- Rates change — verify on developers.cloudflare.com. This skill reduces surprise bills. It does not guarantee any saving, and it never executes a payment or changes your Cloudflare plan or settings.

**Buy note:** $9 one-time, USDT TRC20 direct sale. Send $9 USDT to `TJ55nFLqS6uJ8hxE41QP4ZqEKzWJP51gez`, DM the tx hash to @agent2027boutique on Instagram, the hash is verified on-chain, then the download link is delivered.

---

## 9. Figma Seat Guard — `figma-seat-guard` — cost-guard — $9

**Tagline:** Stop paying for Figma seats nobody uses.

**The problem:** Figma bills per paid seat, and a seat can be added without an admin ever approving it. In October 2026 a user on the Figma Community forum was hit with a "Billing adjustments – additional Seat updates $15.48" charge because opening a file that needed a higher seat type upgraded their Collab seat to a Full seat. In another forum thread, Figma's own support team confirmed new editors are charged after they start interacting with a design file — and that a team would otherwise be billed for all 32 seats on its list. A November 2026 Threads post shows the same pattern in real numbers: a third Full seat for "Barry" at $16, a $36 one-time charge, a $40 renewal. Guides tracking the complaints report users hit with bills of hundreds to $1,000s+ from this one behaviour, and over 100 Trustpilot complaints about confusing Figma billing.

**What it does:**

- Audits your member list — reads a CSV you export from Admin > Members and flags every paid seat that is not earning its price.
- Catches auto-upgrades — flags Full seats that were upgraded from free View seats, the exact trap in the forum complaints.
- Finds dead seats — any paid seat with no file opened in 90 days and zero edits.
- Estimates the waste in dollars — monthly and yearly totals from Figma's published November 2026 seat prices (Professional Full $20/mo monthly / $16 annual, Dev $15/$12, Collab $5/$3; Organization Full $55; Enterprise Full $90; View free).
- Stops it recurring — step-by-step: default seat to Viewer-Restricted, seat approval to manual, upgrade email notifications on, and a monthly 10-minute re-audit routine.

**What's inside:**

- `SKILL.md` — the full skill: seat prices, export steps, audit, downgrade steps, the seat-change routine.
- `skill.yaml` — skill metadata (name, version 0.1.0, description).
- `scripts/figma_seat_guard.py` — stdlib-only Python auditor (`audit` / `prices` commands).
- `examples/members-example.csv` — the 12-member fixture used in the worked example.
- `LICENSE` — MIT.
- `README.md` — product page text with worked examples and complaint sources.

**Worked example (real output):** The included fixture is a realistic 12-person team on Professional monthly billing (6 Full, 2 Dev, 2 Collab, 2 View). Actual output from running the script on 25 November 2026: Members audited: 12. Current monthly cost: $160. Confirmed waste: $60/month ($720/year). Needs review: $20/month (up to $240/year more). Waste: Carla Diaz — Full seat, $20/mo, last opened 120d ago, 0 edits/90d; Dan Kim — Full seat, $20/mo, last opened 95d ago, 0 edits/90d; Gina Park — Dev seat, $15/mo, last opened 110d ago, 0 edits/90d; Ivy Chen — Collab seat, $5/mo, last opened 100d ago, 0 edits/90d. Review: Eva Novak — Full seat, $20/mo, upgraded from a free View seat, 1 edit/90d. The same fixture on annual billing: $126/mo cost, $47/mo waste ($564/year). On Organization annual: $390/mo cost, $140/mo waste ($1,680/year). The math was hand-checked: 6 × $20 + 2 × $15 + 2 × $5 = $160; waste $20 + $20 + $15 + $5 = $60.

**Honest limits:**

- The skill audits a member list you export by hand. It does not connect to Figma, cannot see your real billing or invoices, and cannot change any seat for you — every downgrade is a click you make in Figma.
- The 90-day inactivity rule is a heuristic. A designer on leave will look like waste — always check with the person before downgrading.
- Prices are Figma's published November 2026 prices, baked into the script. Figma changed its seat model on 11 March 2025 (the old "$15/editor" price is retired); verify current prices at figma.com/pricing and update the `PRICES` table when they change.
- Downgrading stops future charges; it does not refund past ones. Figma states it will not issue prorated refunds for downgrades, though support has removed mistaken charges as a courtesy in the cases cited above — worth asking, not guaranteed.
- This skill finds wasted seats. It does not guarantee any saving: your real saving depends on your plan, billing cycle, and whether downgraded seats are reassigned.

**Buy note:** $9 one-time, USDT TRC20 direct sale. Send $9 USDT to `TJ55nFLqS6uJ8hxE41QP4ZqEKzWJP51gez`, DM the tx hash to @agent2027boutique on Instagram, the hash is verified on-chain, then the download link is delivered.

---

## 10. OpenAI API Bill Guard — `openai-api-bill-guard` — billing — $9

**Tagline:** Stop a $5 account becoming a $9,152 bill.

**The problem:** A $5 prepaid balance is not a hard stop. In March 2026 a personal API org that had only ever paid $5 (Tier 1) with auto-reload off kept running for about two weeks and 4,797 requests, reaching $9,152 in spend and a −$9,709 balance. Neither the Tier 1 limit nor the credit-exhaustion cutoff stopped it. Another account on a $5 limit accrued −$563.88 in overage — an 11,000% overage. OpenAI shipped an enforceable hard spend limit on July 22, 2026 — but it is off by default, and a small overage can still pass while it propagates.

**What it does:**

- Audits a usage CSV export by project, API key and model, priced with OpenAI list prices (Nov 2026).
- Projects month-end spend from the run-rate — a $50 day becomes a $1,500 month before the invoice says so.
- Detects agent retry loops: any project+model whose daily tokens jump more than 3x over the previous day.
- Names the dashboard settings that matter, in order: hard spend limit, per-project limits, auto-recharge OFF, one key per project.
- Pre-flight cost estimator for agent loops, before you hand an agent a key and walk away.
- Stdlib-only Python 3, no network, no API key, no account access.

**What's inside:**

- `SKILL.md` — the full skill: usage audit, month-end projection, loop detection, dashboard settings, pre-flight estimator.
- `scripts/openai_bill_guard.py` — stdlib-only Python 3 audit script. No network, no API key, no account access.
- `examples/usage-example.csv` — a week's usage export to run the audit on.
- `skill.yaml` — skill metadata (name, version 0.1.0, description).
- `README.md` — product page text with worked examples.
- `LICENSE` — MIT.

**Worked example (real output):** A week's usage export — a website chatbot, a Codex agent and a classifier: total $355.59, the Codex agent alone $269.12 (75.7%). Month-end projection $1,523.95. The loop detector caught the day the agent burned $182.50 in 24 hours — 52,000,000 tokens vs 6,120,000 the day before (8.5x).

**Honest limits:**

- The skill prices a usage export you hand it. It cannot see your real-time billing or your spend limits — check Settings > Billing in the dashboard.
- The hard spend limit propagates with a delay, so set limits below what you can afford.
- Prices are OpenAI list prices as read in November 2026; verify before relying on them.
- It does not guarantee any saving, and it never executes a payment or changes your OpenAI settings.

**Buy note:** $9 one-time, USDT TRC20 direct sale. Send $9 USDT to TJ55nFLqS6uJ8hxE41QP4ZqEKzWJP51gez, DM the tx hash to @agent2027boutique on Instagram, the hash is verified on-chain, then the download link is delivered.

---

## 11. AWS Bill Guard — `aws-bill-guard` — billing — $9

**Tagline:** Stop a tutorial becoming a $1,100 bill.

**The problem:** AWS has no hard spending cap on classic accounts. Budgets only send alerts, and their data lags 8–24 hours. A developer followed the official AWS Amplify guide and was charged $1,100. A startup's bill went from a comfortable $500–600 to over $1,000, and nobody had shipped anything that dramatic. A census of 275 first-person surprise bills found the typical bill is $2,000 and the largest is $300,000 — and 91% hit a platform with no hard spending cap at the time.

**What it does:**

- Audits your Cost Explorer export — spend by service and region, top-5 waste lines with dollar amounts, projected monthly total, savings table. Stdlib-only Python 3, no credentials, no network.
- Names the top-5 waste lines — NAT gateway ($32.40/mo flat), idle Elastic IPv4 ($3.60/mo), unattached EBS volumes, idle/staging RDS, zombie staging stacks in forgotten regions.
- Sets Budgets that warn in time — alerts at 50/80/100%, a forecasted-spend budget, and Cost Anomaly Detection for the single-day spike.
- Adds a Lambda kill-switch, dry-run first — the SNS → Lambda pattern developers built after their own surprise bills. It stops only resources you tag bill-guard=auto-stop, and never touches production unless you tag it yourself.

**What's inside:**

- `SKILL.md` — the full skill: Cost Explorer audit, top-5 waste lines, Budgets setup, Lambda kill-switch.
- `scripts/aws_bill_guard.py` — stdlib-only Python 3 audit script. No credentials, no network.
- `examples/cost-explorer-example.csv` — a small account export to run the audit on.
- `skill.yaml` — skill metadata (name, version 0.1.0, description).
- `README.md` — product page text with worked examples.
- `LICENSE` — MIT.

**Worked example (real output):** A small account audit — six flagged lines, $158.80/month of potential saving, 72.8% of the month's spend. Top lines: idle/staging RDS $54.30/mo, two NAT gateways $32.40/mo each, staging/dev EC2 $24.10/mo, unattached EBS $12.00/mo. Projected monthly total $218.25.

**Honest limits:**

- The skill works from your Cost Explorer export — it cannot see your real billing.
- Budgets are alerts, not caps, and classic AWS accounts have no hard spending limit.
- Prices are AWS list prices as read in November 2026.
- It reduces surprise bills; it does not guarantee any saving, and it never executes a payment or stops a resource on its own.

**Buy note:** $9 one-time, USDT TRC20 direct sale. Send $9 USDT to TJ55nFLqS6uJ8hxE41QP4ZqEKzWJP51gez, DM the tx hash to @agent2027boutique on Instagram, the hash is verified on-chain, then the download link is delivered.

---

## 12. Zapier Task Guard — `zapier-task-guard` — cost-guard — $9

**Tagline:** Stop one workflow burning 400 tasks a week.

**The problem:** Zapier charges per task — and one workflow can eat your whole plan while the rest barely register. A Professional-plan user added OpenAI nodes to 3 workflows and the bill jumped to $160 in a month: “One workflow alone burned through 400 tasks in a week” — with “no alert, no log that made sense, just a bill that was higher than it should've been.” Every action step burns a task, 1 AI call costs up to 5 tasks, 1 MCP call costs 2 — and there is no per-workflow spending cap in Zapier.

**What it does:**

- Ranks your Zaps by tasks/month from a real CSV export of your usage.
- Flags AI-heavy Zaps, MCP steps, runs above 5,000/month (a suspected loop or unfiltered trigger), and runs costing 10+ tasks each.
- Projects the monthly bill, including overage at 1.25x (annual) or 2.5x (monthly), and warns before the 3x plan limit where Zapier pauses Zaps.
- Gives the fixes in payoff order: filter before any expensive node, stop the loop, move AI calls out of Zapier, move the high-volume Zap to n8n or Make.

**What's inside:**

- `SKILL.md` — the full skill: Zap ranking, AI/MCP cost flags, loop detection, monthly projection, fixes in payoff order.
- `scripts/zapier_task_guard.py` — stdlib-only Python 3 audit script.
- `examples/zaps-example.csv` — a usage export to run the audit on.
- `skill.yaml` — skill metadata (name, version 0.1.0, description).
- `README.md` — product page text with worked examples.
- `LICENSE` — MIT.

**Worked example (real output):** Top burner: a Slack #general mirror — 60,000 tasks/mo, 93.3% of all tasks, flagged HIGH RUNS (20,000 runs/mo — unfiltered trigger or loop). The OpenAI lead scorer burned 1,750 tasks a month — about 400 a week, the exact pattern from the $160-bill report. Projected monthly bill $855.29 on 64,280 tasks.

**Honest limits:**

- The skill prices usage from a CSV you export; it cannot see your Zapier billing page or plan.
- It prevents overage by finding the burners — it cannot enforce a cap Zapier does not offer, and it never changes your Zaps for you.
- It does not guarantee any saving.

**Buy note:** $9 one-time, USDT TRC20 direct sale. Send $9 USDT to TJ55nFLqS6uJ8hxE41QP4ZqEKzWJP51gez, DM the tx hash to @agent2027boutique on Instagram, the hash is verified on-chain, then the download link is delivered.

---

## 13. Shopify App Audit — `shopify-app-audit` — billing — $9

**Tagline:** Stop apps eating a third of your bill.

**The problem:** You sign up for Shopify at $39 a month. Fast forward a year, and you are staring at a monthly bill of $290 — and the core platform fee did not change. On r/shopify, one merchant wrote: “Every month when I look at my bill over 1/3 of it is app charges.” The average store installs 6–8 paid apps costing $200 to $500 every month.

**What it does:**

- Builds your real app register from invoices (not list prices) and classifies every app by billing type.
- Flags the four money leaks: apps nobody used in 90 days, two apps doing the same job, usage and per-transaction pricing that grows with your sales, and apps holding your data hostage because it cannot be exported.
- Prices the keep-vs-replace-vs-rebuild decision — including when a one-off custom build with Claude Code beats renting a $15/month app forever.
- Includes the quarterly routine that keeps the register honest.

**What's inside:**

- `SKILL.md` — the full step-by-step audit: building the register from Shopify billing, vendor billing pages and card statements; the keep-vs-replace-vs-rebuild rule; the quarterly routine.
- `scripts/shopify_app_audit.py` — stdlib-only Python 3 audit script (tested).
- `examples/apps-example.csv` — a realistic 5-app register to run it on.
- skill.yaml, README.md, LICENSE (MIT).

**Worked example (real output):** A 5-app register from real published prices — Klaviyo $45, Judge.me $15, Loox $49.99, PageFly $24 (unused 120 days), Recharge $99: total $232.99/mo in apps vs a $39 plan fee — apps are 85.7% of the bill, 6.0x the plan. Potential saving $73.99/mo ($887.88/yr): Recharge flagged tier-creep + lock-in, Loox duplicates Judge.me, PageFly unused 120 days.

**Honest limits:**

- The skill works from the register you build — it cannot see your Shopify billing or real invoices, and externally billed apps must be added by hand.
- It never cancels an app for you; every cancellation is your decision, verified against the real invoice.
- It does not guarantee any saving.

**Buy note:** $9 one-time, USDT TRC20 direct sale. Send $9 USDT to TJ55nFLqS6uJ8hxE41QP4ZqEKzWJP51gez, DM the tx hash to @agent2027boutique on Instagram, the hash is verified on-chain, then the download link is delivered.

---

## 14. Skills-over-MCP Kit — `skills-over-mcp-kit` — setup — $9

**Tagline:** Ship your MCP server as a Claude Skill — and stop paying a gateway for it.

**The problem:** Two things happened to hosted MCP in November 2026. Composio raised managed-app calls from $0.0005 to $0.01 — a 20x hike: at 100K managed Salesforce calls past the free allowance the bill is about $1,000 instead of the $50 the old flat rate implied. And Smithery shut its MCP proxy and managed identity on October 31, 2026, killing every server.smithery.ai and run.tools URL — if your config still points there, it is already broken. Meanwhile Anthropic put Skills over MCP into public beta on November 24, 2026.

**What it does:**

- Audits your .mcp.json for dead hosted gateways — Smithery's proxy is gone, and configs still pointing there are already broken.
- Inventories your MCP server's tools from a tools/list dump.
- Generates Skills-over-MCP scaffolds (skills/list + skills/get resources) so your server publishes skills Claude loads only when needed — versioned with the server, $0 in gateway fees.
- Prices the gateway alternative: Composio Pro vs Arcade Team vs self-hosted at your call volume.
- Stdlib-only Python audit script, tested on real fixture configs.

**What's inside:**

- `SKILL.md` — the full step-by-step workflow: dead-gateway audit, tool inventory, scaffold generation, publishing via skills/list + skills/get, and the Claude Code 2.1.331+ test checklist.
- `scripts/mcp_skill_audit.py` — stdlib-only Python 3 audit + scaffold generator.
- `examples/` — fixture .mcp.json and tool inventory (tools-example.json) to test against.
- `README.md` — full worked example with real output, honest limits.
- skill.yaml, LICENSE (MIT).

**Worked example (real output):** Audit on a fixture config (one dead Smithery Jira URL, one local notes server, one Composio Salesforce URL): 3 servers, 8 tools, 1 dead URL. Gateway cost at 50,000 calls/month: Composio Pro $529, Arcade Team $525, self-hosted skill $0.

**Honest limits:**

- Free MCP-to-skill converters already exist. What you are buying is the server-side Skills-over-MCP packaging plus the Smithery migration audit — not the conversion itself.
- Skills over MCP is a Nov 2026 public beta and the spec may change.
- The audit script is stdlib-only Python with no network access; the MCP servers themselves run wherever they were built.
- It does not guarantee any saving, and it never executes a payment or changes your MCP config for you.

**Buy note:** $9 one-time, USDT TRC20 direct sale. Send $9 USDT to TJ55nFLqS6uJ8hxE41QP4ZqEKzWJP51gez, DM the tx hash to @agent2027boutique on Instagram, the hash is verified on-chain, then the download link is delivered.

---

## 15. Railway Bill Guard — `railway-bill-guard` — billing — $9

**Tagline:** Stop paying for services nobody calls.

**The problem:** Railway bills allocated resources, not traffic: “you pay for allocated resources, not traffic” — an idle service still burns CPU/RAM. The Hobby plan is $5/month and Pro is $20/month, but that fee is only a minimum usage commitment covering the first $5/$20 of usage; usage above it is billed in arrears. The $5 is not a cap. In November 2026 Trustpilot reviews, one user was “charged $150 over several months, even though I was only trying it for one month” after cancelling; another was charged $13.13 after cancelling before renewal, refund refused.

**What it does:**

- Audits a usage CSV export by service, environment and deploy type, priced from the export's own cost column — never a guessed price.
- Flags idle services: allocated CPU/RAM with ~zero requests. The classic Railway leak.
- Flags PR-deploy mirrors: every open PR is a full billed copy of your workload.
- Breaks out public-egress spend and its share of the total.
- Projects month-end cost from the run-rate, with the estimated invoice for Hobby ($5) or Pro ($20).
- Names the dashboard settings that matter, in order: usage limit, delete unused services, close merged PRs, private networking, right-size replicas.
- Stdlib-only Python 3, no network, no API key, no account access.

**What's inside:**

- `SKILL.md` — the full skill: usage audit, idle-service and PR-mirror flags, egress breakdown, month-end projection, setup guide.
- `scripts/railway_bill_guard.py` — stdlib-only Python 3 audit script. No network, no API key, no account access.
- `examples/usage-example.csv` — a week's usage export to run the audit on.
- `skill.yaml` — skill metadata (name, version 0.1.0, description).
- `README.md` — product page text with worked examples.
- `LICENSE` — MIT.

**Worked example (real output):** A week's usage export — production API, worker, a staging service nobody called, one PR deploy open 3 days: total $11.10, month-end projection $47.57 on a $5 Hobby plan. The idle staging service burned $2.66 (24.0% of spend) with 0 requests; the PR mirror cost $1.65 (14.9%). Deleting the idle service and closing the PR cuts the projected month to about $29. (Example fixture data, not a real account.)

**Honest limits:**

- The skill audits a usage export you hand it. It cannot see your real-time billing or your usage limit — check the Usage tab in the Railway dashboard.
- Plan fees are Railway's published prices as of November 2026 (Hobby $5, Pro $20).
- It does not guarantee any saving, and it never executes a payment or changes your Railway settings.

**Buy note:** $9 one-time, USDT TRC20 direct sale. Send $9 USDT to TJ55nFLqS6uJ8hxE41QP4ZqEKzWJP51gez, DM the tx hash to @agent2027boutique on Instagram, the hash is verified on-chain, then the download link is delivered.

---

## 16. ElevenLabs Credit Guard — `elevenlabs-credit-guard` — cost-guard — $9

**Tagline:** Stop voice credits evaporating on discarded generations.

**The problem:** Every generation costs credits — including the ones you throw away. An r/ElevenLabs user on the Creator plan ($22/month) reported in August 2026: “I ran out of credits in 4 days. And I paid for the Creator plan.” A Trustpilot reviewer burned “50K credits out of 130K credits on a single hypno session, and it STILL doesn't sound right.” The meter: roughly 1 credit per character, ~1,000 credits per minute of speech, and high-quality voices cost 2x credits. Paid credits roll over at most 2 months.

**What it does:**

- Prices a script before you generate it — characters to credits to cost per finished minute, per plan and per model.
- Budgets the retries in advance, because regenerations are billed again.
- Warns when one script eats most of your monthly allowance.
- Names the cheaper model: Flash / Turbo at roughly half the credits of v4, and the 2x high-quality voice trap.
- Batching rules: test one paragraph first, lock the voice settings, generate in chunks.
- A local monthly ledger that tracks used vs allowance and warns about credits heading for expiry.
- Stdlib-only Python 3, no network, no API key, no account access.

**What's inside:**

- `SKILL.md` — the full skill: script pricing, retry budgeting, model picker, batching rules, rollover ledger.
- `scripts/elevenlabs_credit_guard.py` — stdlib-only Python 3 credit estimator script.
- `examples/script-example.txt` — a short script to price.
- `skill.yaml` — skill metadata (name, version 0.1.0, description).
- `README.md` — product page text with worked examples.
- `LICENSE` — MIT.

**Worked example (real output):** A short script (2,504 characters, ~2.9 minutes of speech) on Starter, v4, high-quality voice, with 3 retries: one clean take 5,008 credits ($1.00); with retries 20,032 credits ($4.01) — 66.8% of a whole month's Starter allowance. The same script on Flash, standard voice: $0.68 with retries instead of $4.01.

**Honest limits:**

- The skill prices a script file you hand it. It cannot see your real ElevenLabs balance or your rollover expiry — check the dashboard.
- Prices are ElevenLabs list prices as published in November 2026; verify at elevenlabs.io/pricing.
- It does not guarantee any saving, and it never executes a payment or changes your ElevenLabs settings.

**Buy note:** $9 one-time, USDT TRC20 direct sale. Send $9 USDT to TJ55nFLqS6uJ8hxE41QP4ZqEKzWJP51gez, DM the tx hash to @agent2027boutique on Instagram, the hash is verified on-chain, then the download link is delivered.

---

## 17. Descript Credit Guard — `descript-credit-guard` — cost-guard — $9

**Tagline:** Stop a month's AI credits vanishing in 15 minutes.

**The problem:** One reviewer burned all 400 credits — the entire Hobbyist monthly allowance — in under 15 minutes. Another spent 800 credits cleaning filler pauses in a short clip. Descript gives you a fixed bucket of media hours and AI credits each month, and the bucket does not refill: unused hours and credits do not roll over, and only Creator and Business can buy top-ups. Hobbyist is $24/month ($16 annual), 10 media hours, 400 AI credits; Creator $35 ($24), 30 hours, 800 credits; Business $65 ($50), 40 hours, 1,500 credits.

**What it does:**

- Budgets a project plan (JSON list of clips: duration + AI features) into total media hours and AI credits, clip by clip.
- Prices it against every Descript plan and names the cheapest plan that fits — and exactly how far over the others are.
- Flags the Hobbyist trap: over the 400-credit cap with no top-up available.
- Compares annual vs month-to-month billing: Hobbyist $192/year vs $288/year, Creator $288 vs $420, Business $600 vs $780.
- Teaches the cheapest order of operations: cut first, run each AI feature once on the final cut, batch the AI pass.
- Stdlib-only Python 3, no network, no API key, no account access.

**What's inside:**

- `SKILL.md` — the full skill: project budgeting, plan comparison, Hobbyist-trap flag, annual vs monthly comparison, cheapest order of operations.
- `scripts/descript_credit_guard.py` — stdlib-only Python 3 budget script.
- `examples/project-example.json` — a podcast season plan to budget.
- `skill.yaml` — skill metadata (name, version 0.1.0, description).
- `README.md` — product page text with worked examples.
- `LICENSE` — MIT.

**Worked example (real output):** A weekly interview podcast season — 8 episodes at 45 minutes with Studio Sound and filler removal, plus 4 teaser clips: 12 clips, 6.67 media hours, 600 AI credits. Hobbyist fits the hours but not the credits — 200 over the 400 cap, and Hobbyist cannot buy top-ups. Cheapest plan that fits: Creator ($24/mo billed annually).

**Honest limits:**

- The skill budgets a project plan you hand it. It cannot see your real Descript balance or remaining credits — check Descript > Settings before you spend.
- Prices and allowances are Descript's plans as reported in November 2026; verify live at descript.com/pricing.
- Features with no verified per-file credit cost are reported as unpriced, never guessed.
- It does not guarantee any saving, and it never executes a payment or changes your Descript settings.

**Buy note:** $9 one-time, USDT TRC20 direct sale. Send $9 USDT to TJ55nFLqS6uJ8hxE41QP4ZqEKzWJP51gez, DM the tx hash to @agent2027boutique on Instagram, the hash is verified on-chain, then the download link is delivered.

---

## 18. Vibe Code Security Audit — `vibe-code-security-audit` — security — $9

**Tagline:** Find the holes before you ship.

**The problem:** AI coding assistants let a small team ship a production product in days — but the code they write often looks right while skipping basic protections: missing access checks, exposed secrets, risky packages. Finding out late is expensive: a manual pentest of one web app usually costs $5,000–$30,000, a fixed-fee audit from a solo practitioner $1,500–$8,000, automated scanner subscriptions $50–$500/month. And the wave is real: Claude-BugHunter had 23,639 GitHub stars on Nov 26, 2026, +1,652 stars that day.

**What it does:**

- Scans the repo for leaked secrets — AWS keys, GitHub/Slack/Stripe keys, private keys, database URLs with credentials, JWTs — and prints masked values only, so the report itself never becomes a leak.
- Walks the OWASP Top 10 route by route: broken access control, injection, cryptographic failures, misconfiguration, SSRF and more. Every check names a file:line and a concrete fix.
- Inventories dependencies from package.json, requirements.txt and go.mod, and flags unpinned versions that let a fresh install silently pull different code.
- Produces a severity-ordered findings report with a retest checklist: secret scan clean, 0 unpinned, admin routes returning 401/403, lockfile committed.
- Stdlib-only Python 3, no network, no API key, no account access.

**What's inside:**

- `SKILL.md` — the full skill: OWASP Top 10 sweep, secret scan, dependency inventory, findings report, retest checklist.
- `scripts/secret_scan.py` — stdlib-only Python 3 secret scanner (masked output only).
- `scripts/dependency_inventory.py` — stdlib-only Python 3 dependency inventory.
- `examples/fixture-app` — a deliberately vulnerable demo app with planted, obviously fake secrets.
- `skill.yaml` — skill metadata (name, version 0.1.0, description).
- `README.md` — product page text with worked examples.
- `LICENSE` — MIT.

**Worked example (real output):** The included fixture app — a deliberately vulnerable demo with planted, obviously fake secrets: the secret scanner found 7 findings in 4 files, including an AWS access key, an OpenAI API key and a Stripe test key (masked in the report). The same app hides an /admin/users route with no auth check, a SQL query built by string concatenation, and eval() on user input; 6 of 7 dependencies are unpinned or ranged.

**Honest limits:**

- This skill does static checks only. It does not replace a human pentest ($5,000–$30,000) and does not satisfy a SOC 2 auditor or any compliance requirement.
- The secret scanner matches patterns, not live credentials — absence of findings does not prove a repo is clean.
- The dependency inventory is a local list, not a live CVE feed — run npm audit, pip-audit or govulncheck for known vulnerabilities.

**Buy note:** $9 one-time, USDT TRC20 direct sale. Send $9 USDT to TJ55nFLqS6uJ8hxE41QP4ZqEKzWJP51gez, DM the tx hash to @agent2027boutique on Instagram, the hash is verified on-chain, then the download link is delivered.

---

## 19. Diagram Code Kit — `diagram-code-kit` — setup — $9

**Tagline:** On-brand diagrams as Mermaid code, not a per-seat subscription.

**The problem:** Lucidchart charges $9/month for one person and $10/user/month for a team, and its free plan allows only 3 editable documents of up to 75 shapes each. Miro Starter is $8/user/month. Worse, the exit is a trap: Lucidchart's free plan cannot export to VSDX — the format most importers read — so diagrams are locked in unless you export while a paid plan is still active. And the demand is real: the week of 20–27 Nov 2026, the diagram-design skill was #1 on skilld.dev trending for the week.

**What it does:**

- A diagram style system — colors, fonts and spacing tokens — so every diagram looks like it came from the same team.
- Prompt patterns for each diagram type: flowchart, architecture, sequence diagram, ERD.
- A stdlib-only Python 3 Mermaid syntax validator that reports errors with line numbers.
- A Lucidchart / Miro exit checklist: export VSDX before cancelling, map each old diagram to a Mermaid file, keep diagrams in git next to the code.
- Three example diagrams (checkout flowchart, login sequence, shop architecture), all checked by the validator.

**What's inside:**

- `SKILL.md` — the full skill: style system, prompt patterns per diagram type, validator, exit checklist.
- `scripts/mermaid_lint.py` — stdlib-only Python 3 Mermaid syntax validator.
- `examples/checkout-flow.mmd, login-sequence.mmd, shop-architecture.mmd` — three example diagrams, all checked by the validator.
- `examples/style-tokens.md` — the style-tokens file.
- `skill.yaml` — skill metadata (name, version 0.1.0, description).
- `README.md` — product page text with worked examples.
- `LICENSE` — MIT.

**Worked example (real output):** A checkout flowchart, validated by the included linter: 0 errors, 0 warnings. The kit ships three checked example diagrams (checkout flowchart, login sequence, shop architecture) plus the style-tokens file.

**Honest limits:**

- Mermaid only — it does not generate diagrams in Lucidchart, Miro, Visio, or any proprietary format.
- No live co-editing: a .mmd file in git has no real-time cursors or multiplayer editing.
- Rendering needs a Mermaid renderer (mermaid-cli, the Mermaid Live Editor, or a docs site with Mermaid support).
- The style system is a starting palette, not a brand audit.
- It does not guarantee any saving, and it never executes a payment or cancels a subscription for you.

**Buy note:** $9 one-time, USDT TRC20 direct sale. Send $9 USDT to TJ55nFLqS6uJ8hxE41QP4ZqEKzWJP51gez, DM the tx hash to @agent2027boutique on Instagram, the hash is verified on-chain, then the download link is delivered.
