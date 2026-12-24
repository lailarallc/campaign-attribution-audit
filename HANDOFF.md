# campaign-attribution-audit — Handoff Log

Session-by-session state. Updated by /log mid-session and /wrap at
session end.

For durable choices, see DECISIONS.md.
For the current work arc, see PLAN.md.
For things that didn't work, see FAILURES.md.

---

## 2026-10-15 — Project initialized

**Started from:** New project setup.

**Did:** Scaffolded via /new-project (Heavy). Copied the brief to
docs/campaign-analytics-brief.md. Private repo under lailarallc.

**State:** Foundation only. PLAN.md empty until /clarify.

**Next:** /clarify — researched defect taxonomy (anchor 4, CITE/A-tag) first, then the
design gate (realism criteria), then forks + name candidates.

---

## 2026-10-16 — Research-only anchors; taxonomy + design gate drafted

**Did:** Owner withdrew the practitioner interview. Updated brief/DECISIONS/CLAUDE.md to
the research-only anchor policy. Five research passes →
`docs/anchors-research.md`. Sourced taxonomy with per-class demotions →
`docs/defect-taxonomy.md`. Draft realism criteria → `docs/design-gate.md`. Verified
against Google that GA4 dropped first-click/linear/position-based in Nov 2023.

**State:** Decision-impact filter as written leaves 1 of 9 classes on the hygiene page.
That outcome and the stale "dropdown" grammar are open forks in PLAN.md. No data generated.

**Next:** owner answers forks 1–4 + accepts A-tags → pin the gate → write PLAN.md Goal.

## 2026-10-16 — /clarify closed; gate pinned

**Did:** The owner answered all forks: slot test B, "rule nobody chose", Cinderhaven DTC
identity, name **Campaign Math**. Read Google mechanism docs for classes 3/5/8/9 and cited
the Safari share. Owner confirmed the 95% read and accepted all A-tags, so
`docs/design-gate.md` is PINNED. The intent test is now an independent adversarial
realism review (rebate pattern). PLAN.md Goal written.

**State:** Scoping done. No code or data yet.

**Next:** /office-hours (Heavy), then /decompose the universe build.

## 2026-10-16 — Office hours (panel)

**Did:** Three-critic panel → `docs/office-hours.md`. Identity reversed to an invented
brand, **Quellwood Provisions** (canon DTC $182.7K/yr vs pinned ~$500K/quarter; name
web-screened, USPTO check before launch). Pinned the attribution definitions in
design-gate §1.5: last non-direct click, top = paid campaign by attributed revenue,
15-campaign roster with a seeded split. Client-mode stays out of v1.

**State:** Gate pinned + definitions pinned. Three forks open (bank rule, verdict lead,
presentation). No code or data.

**Next:** owner answers forks A–C → /plan-ceo-review.

## 2026-10-22 — Built, gated, deployed

**Did:** Pre-registered verdict branches (ff8e41e) before any generator code. Built the
seeded generator, engine, bounds check and static site. Ran the independent adversarial
review three times: FAIL (F1–F13), then FAIL (R1–R8), then **PASS WITH FINDINGS** (S1–S8,
all answered). Branch **B2**, selected mechanically. Bounds 43/43. Byte-stable. Pushed 36d720b;
CI regenerates, verifies hashes and deploys to Pages project `campaignmath`.

**State:** LIVE at https://campaignmath-91v.pages.dev. CI run 39852235456 was green:
regenerate, hash gate and deploy. The bare `campaignmath.pages.dev` name was taken
globally. Max's live-site audit is the next human touchpoint. The repo stays private until
launch.

**Open / manual:**
- **Custom domain NOT attached.** The org token lacks Pages-domain scope, so the CI domain
  job failed (non-fatal). Attach it in the dashboard: Workers & Pages > campaignmath >
  Custom domains > `campaignmath.lailarallc.com`. The dashboard creates the CNAME to
  campaignmath-91v.pages.dev.
- GoatCounter: add campaignmath.lailarallc.com as a site (dashboard) so pageviews count.
- Before launch: USPTO check on "Quellwood"; flip the repo public; move the OG card onto
  the shared lailarallc.com/og generator (lailara-website manifest entry); add **Live:** to
  the README.
- Owner call still open: non-defect click loss (review F5). Currently zero and stated
  on the page.

## 2026-11-02 — Custom domain live

**Did:** Dashboard refused `campaignmath.lailarallc.com` ("already associated"). Diagnosed via
a manual workflow (`.github/workflows/cf-domain.yml`, read-only by default, org secrets):
the claim was held by the **campaignmath project itself**, status `deactivated` — the first
CI attach registered the domain but never created the CNAME. No other Pages project or
Workers domain held it. Fix run created the CNAME → campaignmath-91v.pages.dev and
re-validated; domain served the build within ~15 s.

**State:** LIVE at https://campaignmath.lailarallc.com (verified: page, OG card, downloads 200).
README Live line added. Next human touchpoint: Max's live-site audit.

**Still open:** GoatCounter site add; USPTO check on "Quellwood"; repo public at launch;
shared OG card (proposed session); owner call on non-defect click loss (F5).

## 2026-11-02 — Max's audit fixes live; launch tail

**Did:** three-lane footer (+ design-system rule, lailara-design-system@5c5b320); class 4a/4b
labels; unattributable figures reconciled on-page with a build-time identity assert; F5 accepted
as-is (owner). Deployed 89ee441, verified live on campaignmath.lailarallc.com. Dropped the
per-deploy domain job (72f36b6). USPTO screen for "Quellwood": 0 live / 0 dead (control
"doritos" = 91).

**Waiting on the owner:**
- ~~GoatCounter: add campaignmath.lailarallc.com as a site.~~ Moot (owner, 2026-11-02): the snippet
  counts against the shared lailara.goatcounter.com site, the Slot Math fleet pattern. There is no
  add-a-domain step.
- Public flip of the repo: held for the owner's word.

**Noted, not done (fleet scope):** other tools (e.g. Slot Math) still render the retired
single-lane footer; the design system now forbids it for new tools.

## 2026-11-02 — Max's sign-off; publish gate

**Sign-off:** Max's audit sign-off is given for both the tool
(campaignmath.lailarallc.com) and the case study (lailarallc.com/work/campaign-math).

**Publish gate (/publish):** secret scan over full history clean (gitleaks, 19 commits; pattern
grep for keys/tokens/private keys: none). README real. Six-reviewer /ce:code-review and an
/improve pass ran; fixes in 103480a (see DECISIONS 2026-11-02 and PLAN improvement history).
`cf-domain.yml` is removed (still in history for reuse). Go-public y/n is the owner's.

**Owner calls before the flip (resolved 2026-11-02, rebate-repo precedent):**
- Client name: guardrail text reworded in five places to "any real program operator or client
  the owner has worked with"; history rewritten before first publication (DECISIONS 2026-11-02).
- Two past cf-domain run logs list the account's Pages/Workers/DNS inventory: accepted, not
  deleted (owner, revised ruling; DECISIONS 2026-11-02).

**Published:** repo flipped PUBLIC on the owner's y (2026-11-02). Remaining: shared OG card.

## 2026-11-02 17:07

**Started from:** case study live and verified; Max's re-audit, GoatCounter and the public flip open.

**Did:** Max's sign-off recorded. /publish gate: gitleaks over full history (clean); six-reviewer
/ce:code-review and /improve pass; fixes in 103480a (method copy discloses post-generation
corrections, footnote wording, A8 pre-quarter caveat, `select_branch()` + threshold tests 26 -> 38,
cf-domain.yml removed, cleanups). Client name reworded in five places and history rewritten
pre-publication (filter-branch, bb3d50f). cf-domain run logs accepted, not deleted (owner ruling).
GoatCounter item struck (shared lailara site). **Repo flipped PUBLIC**; description and topics set.
Profile README (MsShawnP/MsShawnP): new section 5 "Campaign & web analytics", totals recounted
from rows (45 tools / 36 live / 2 PyPI), numbers note names the GA4-style lane.

**State:** public, live at campaignmath.lailarallc.com matching HEAD, CI green, bounds 43/43,
38 tests pass. Backup of pre-rewrite history: scratchpad bundle (session-local, disposable).

**Next:** shared OG card: add the campaignmath entry to the lailara-website /og manifest, then point
`og:image` in src/app.html at it and redeploy. Deferred review items are listed in PLAN.md
Improvement history (channel_group/credit_key tests, explicit secrets, Frisch footnote, etc.).
Next /improve due 2026-12-02.

## 2026-11-03 — v1.0-public tag; shared OG card; arc closed

**Did:** annotated tag `v1.0-public` (tag object 80ff10e, peeled commit d2b9c0e) pushed. Shared OG
card: lailara-website manifest entry `campaignmath` (847eb68, subhead shortened in 9ae6d0f after
the first render clipped it mid-sentence); og:image and twitter:image now point at
https://lailarallc.com/og/s/campaignmath.png. Bespoke `static/og-card.png` and
`scripts/make_og_card.py` removed (Payout Math pattern: no per-repo card).

**State:** every PLAN.md task is done. Live and public; CI green.

**Next:** nothing open in this arc. Next /improve due 2026-12-02 (deferred review items listed in
PLAN.md Improvement history). Website note, not this repo: `src/og/subdomain-manifest.ts` section
comments say Pages 12 / Fly 17 / Workers 6 and "36 project subdomains"; the file holds 14 / 15 / 5
entries (34). Stale before this change; left untouched.

## 2026-12-18 12:40

**What changed:** The deploy job passes `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` by name instead of `secrets: inherit`.

**Why:** The shared deploy workflow needs only those two; inherit handed it every org secret. Owner ruling, 2026-12-18.

**State:** Workflow only. No figure or page changed.

**Next:** Nothing open from this change.

---

## 2026-12-18 13:02

**What changed:** Bots on bad links are in the defect log, and the manifest, results and site JSON are regenerated. Draft PR, not merged.

**Why:** Owner ruling: publish the tool and correct the post together. lailara-website was closed to this session.

**State:** 4 counts move, no dollars. 43 bound checks and 40 tests pass. The post's corrected table is in DECISIONS (2026-12-18).

**Next:** Correct the post in lailara-website, show Shawn the changed lines, then merge both.

---

## 2026-12-20 18:37

**What changed:** 2026-12-15 review merged (PR #6, dc2c570): spend totals keyed on campaign_id, 10 more tests, n/a from the data

**Why:** Shawn ruled 2026-12-20: keep the regrouping, and the data, not the page, says n/a where a class has no spend figure.

**State:** Live campaignmath page: five 'Spend on it' cells read n/a instead of $0; every other cell matches the pre-merge page. Deploy regenerated the data with no diff. Still only in the 12-11 worktree, not deleted: b65cb9c, 817834b, e7d3488, f25297a, 3712222, 9aab1f8, 5da4d67, 5fdee84.

**Next:** Decide which 12-11 worktree commits still add anything after #6 and #10 (e7d3488/f25297a guard is superseded by the regrouping; 5da4d67 overlaps #10).

---

## 2026-12-23 — 2027 refresh pass

**What changed:** Frame 1.6.0 (2027 colors, Source Serif 4), shared tab icon, new header and footer, title-case headings, a "Counted" tag, a first-person opening and a closing "How to Check These Figures" section. New section: pick a rule and see where the budget would move. Charts use navy, sky blue, green and berry with a marker shape per rule. On phones the charts have their own layouts and the two long tables fold.

**Why:** Owner's 2027 refresh plan. The pre-registered verdict copy is left word for word; new copy sits beside it.

**State:** `site.json` gained a `budget` key; no other generated file changed. Full pipeline re-run: byte-identical, bounds 43/43, 55 tests pass. Checked at 1440 and 375: no sideways scroll.

**Next:** Screenshot, video and share image are redone once, last, in the website repo. This file's "Voice and standards" in CLAUDE.md still says Economist style; the current guide is `docs/voice-guide.md` in lailara-blog-engine (owner file, not changed here).

---

## 2026-12-21 13:43

**What changed:** SvelteKit moved to 2.70.4 and the other build tools updated within their major versions; cookie held at 0.7.2 or later by an npm override.

**Why:** OPEN-ITEMS #75: Dependabot and code-scan alerts.

**State:** The new build matches the old one pixel for pixel at 1440 and 375. 50 tests pass. Nothing visitors see changed. Four SvelteKit alerts stay open: their only fix is version 3, and they concern server features this static site does not use.

**Next:** Nothing open from this change.

---

## 2026-12-23 23:05

**What changed:** Voice v3 replaces the Economist style bullet.

**Why:** Shawn approved voice v3 on 2026-12-23; it replaces the Economist voice.

**State:** `CLAUDE.md` only; no code or figure changed.

**Next:** Nothing open from this change.

---
