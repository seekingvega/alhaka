---
name: hackathon-submissions
description: Categorize every submission of a lablab.build hackathon from the teams' written summaries into the Quarto page pages/hackathon-submissions.qmd, organized by trading approach with a TOC, definitions and a one-line "notable idea" per project, using parallel subagents in two passes (propose categories, then assign). Use when the user asks to "categorize the hackathon submissions", "see what the other teams built", "learn from other teams' submissions", "pull the lablab submissions", or wants a hackathon post-mortem of the field.
---

# Hackathon submissions

Turn the public lablab.build submission summaries of one hackathon into a category map the team
can learn from. Data comes from lablab's JSON API through `submissions.py` (beside this file);
categorization is done by parallel subagents reading batch files; the Quarto page is rendered
deterministically. Test on the top 10 first, then run the full set on a separate go-ahead.

## Guardrails

- **Summaries only.** Subagents read the `description` field. Nobody opens repos, presentations
  or demo links. The prompt templates forbid WebFetch/WebSearch; keep it that way.
- **Read-only against lablab**, about 30 GET requests total. robots.txt disallows the ClaudeBot
  crawler and signals `ai-train=no`; this is personal research through a plain script, not a
  crawl. Do not add retries in a loop or parallel fetches.
- **Key on `uid` (`team_slug/slug`), never on `slug`.** In 2026 five slugs were reused by
  different teams (one by three). `build` refuses to write if any uid is missing, duplicated or
  in an unknown category; fix the assignment file, do not weaken the check.
- **Concurrency cap is 20 subagents.** A 22-batch run needs two waves; launching more returns an
  error, not a queue.
- **The taxonomy merge is a judgment step.** Show the user the proposals summary before
  finalizing `taxonomy.json`. "LLM proposes, deterministic Python gate disposes" is nearly
  universal and is **not** a category; categorize by primary trading approach.
- **Stop after the test run** and report; the full run is a separate go-ahead (CLAUDE.md,
  one task at a time). The skill commits at the very end and never pushes.
- Show the user the full output of every `submissions.py` command.

## Step 1 — Fetch

```bash
EVENT=alpaca-ai-trading-agents-hackathon      # the slug in the lablab.build URL
SKILL=.claude/skills/hackathon-submissions
SCRATCH=<scratchpad dir>/subs                  # batches, proposals, assignments live here
uv run python $SKILL/submissions.py fetch --event $EVENT 2>&1 | tail -3
```

It pages `/api/v4/submissions` newest-first, keeps only this event, and compares the count to
`/api/v4/<event>/live-stats`. A mismatch aborts; pass `--allow-mismatch` only after telling the
user. The cache is `logs/lablab_<event>.json` (gitignored). Find our own entry's uid for later:

```bash
uv run python - <<'EOF'
import json,glob; d=json.load(open(glob.glob('logs/lablab_*.json')[0]))
print([s['uid'] for s in d['submissions'] if 'paca' in s['title'].lower()])
EOF
```

## Step 2 — Test run on the top 10

```bash
uv run python $SKILL/submissions.py batch --event $EVENT --top 10 --size 5 --out $SCRATCH/batches
mkdir -p $SCRATCH/propose $SCRATCH/assign
```

**Pass 1 (propose).** One `general-purpose` subagent per batch file, all in one message. Each
prompt is exactly these lines, with paths filled in:

```
Read and follow exactly: <abs path>/.claude/skills/hackathon-submissions/pass1_propose.md
{TAXONOMY} = <abs path>/.claude/skills/hackathon-submissions/taxonomy_seed.json
{BATCH}    = $SCRATCH/batches/batch_NN.json
{OUTPUT}   = $SCRATCH/propose/propose_NN.json
```

Wait for all of them, then summarize the proposals (also used in Step 3):

```bash
uv run python - <<EOF
import json,glob
from collections import Counter
ex=Counter(); new=[]; other=[]
for f in sorted(glob.glob("$SCRATCH/propose/propose_*.json")):
    d=json.load(open(f)); n=f[-7:-5]
    for k,v in d.get("existing",{}).items(): ex[k]+=len(v)
    for c in d.get("new",[]): new.append((n,c["name"],len(c["slugs"]),c["definition"]))
    for k,v in d.get("other",{}).items(): other.append((n,k,v))
print("existing:",dict(ex.most_common()))
print("\nNEW:"); [print(f" [{n}] {name} ({c}): {d}") for n,name,c,d in new]
print(f"\nOTHER ({len(other)}):"); [print(f" [{n}] {k}: {v}") for n,k,v in other]
EOF
```

**Merge.** Write `$SCRATCH/taxonomy.json`: start from `taxonomy_seed.json`, add a category
only when two or more batches proposed the same idea or one batch has 3+ projects for it, tighten
any definition the agents flagged as ambiguous, keep `other` last. Aim for 10–13 categories.
Show the user the resulting list.

**Pass 2 (assign).** One subagent per batch, same shape, template `pass2_assign.md`,
`{TAXONOMY}` = `$SCRATCH/taxonomy.json`, output `$SCRATCH/assign/assign_NN.json`.

**Build and check.**

```bash
uv run python $SKILL/submissions.py build --event $EVENT --top 10 --batch-size 5 \
  --taxonomy $SCRATCH/taxonomy.json --assignments $SCRATCH/assign --ours <team_slug/slug>
```

Read the generated `pages/hackathon-submissions.qmd` end to end. Report the taxonomy that
emerged, one borderline call you had to make, the cost per batch, and what to adjust. **Stop
here** and wait for the go-ahead.

## Step 3 — Full run

```bash
mkdir -p $SCRATCH/test_run && mv $SCRATCH/propose $SCRATCH/assign $SCRATCH/test_run/
mkdir -p $SCRATCH/propose $SCRATCH/assign
uv run python $SKILL/submissions.py batch --event $EVENT --size 20 --out $SCRATCH/batches
```

Pass 1 over all batches in waves of at most 20 agents; `{TAXONOMY}` is the test run's merged
`taxonomy.json` so agents propose only what is genuinely new. Run the proposals summary, merge
again (the test taxonomy is the seed; expect two to four additions), show the user, then pass 2
in waves. Build without `--top`:

```bash
uv run python $SKILL/submissions.py build --event $EVENT --batch-size 20 \
  --taxonomy $SCRATCH/taxonomy.json --assignments $SCRATCH/assign --ours <team_slug/slug>
```

Budget from 2026: about 50k subagent tokens and 90 s per 20-project batch per pass, so a
430-project run is roughly 44 agents and 2.5M tokens.

## Step 3b — Winners, once the organisers announce them

Winners are not an output of the passes: they are hand-transcribed from the organisers'
announcement into `winners.json` next to this file, and `build` picks it up by default
(`--winners ''` turns it off). One entry per award, so a project that wins twice appears
twice; `label` is the badge text, `citation` the organisers' own wording. `build` fails if a
uid is unknown or outside the `--top` scope, so transcribe uids, not titles.

If the scratchpad from the original run is gone (it usually is), recover equivalent inputs
from the page itself and prove the round-trip before changing anything:

```bash
uv run python $SKILL/submissions.py reverse --event $EVENT --out $SCRATCH
uv run python $SKILL/submissions.py build --event $EVENT --winners '' \
  --taxonomy $SCRATCH/taxonomy.json --assignments $SCRATCH/assign --out $SCRATCH/roundtrip.qmd
diff pages/hackathon-submissions.qmd $SCRATCH/roundtrip.qmd   # must be empty
```

Only then re-run `build` for real, with `--winners`. `reverse` skips the Winners section, so
it is safe to run against a page that already has one. Never hand-edit the generated page.

## Step 4 — Verify

`build` already guarantees every uid is assigned exactly once to a known category. Then:

```bash
uv run python - <<'EOF'
import re
md=open('pages/hackathon-submissions.qmd').read()
heads={'-'.join(re.sub(r'[^\w\s.-]','',h.strip().lower()).split()) for h in re.findall(r'^## (.+)$',md,re.M)}
links=set(re.findall(r'\]\(#([^)]+)\)',md))
print('unresolved anchors:', links-heads or 'none')
print('table sum:', sum(int(x) for x in re.findall(r'\| \[(\d+)\]\{\.count\} \|',md)), '| entries:', md.count('\n- **['))
w=[len(n.split()) for n in re.findall(r'\*Notable:\* (.+?)\]\{\.notable\}',md)]; print('notables:',len(w),'max words',max(w))
print('ours marked:', '{.ours}' in md)
import json,pathlib
w=pathlib.Path('.claude/skills/hackathon-submissions/winners.json')
if w.exists():
    a=[x for t in json.loads(w.read_text())['tracks'] for x in t['awards']]
    print('badges:',md.count('{.winner}'),'expected',1+len(a)+len({x['uid'] for x in a}))
    print('winners missing:',[x['uid'] for x in a if x['uid'] not in md] or 'none')
EOF
quarto render pages/hackathon-submissions.qmd 2>&1 | tail -3
```

Spot-check three project URLs return HTTP 200 (`curl -sL -o /dev/null -w '%{http_code}'`).
Anchors follow pandoc's rule, which Quarto uses for heading ids: punctuation dropped and
whitespace runs collapsed to one hyphen, so "a / b" becomes `a-b`; the script's `anchor()`
matches that rule (GitHub's `a--b` rule does not apply to the rendered site). The render
must finish without unresolved-link warnings.

## Step 5 — Link and commit

Add or refresh the sentence in `README.md` pointing at the live page,
`https://seekingvega.github.io/alhaka/pages/hackathon-submissions.html`. Then commit only the
generated qmd and README, message naming the event, project count and category count. Do not
push. The skill folder itself is committed separately by the user when it changes.

## Step 6 — Report

End with: the category table with counts, where our entry landed and how crowded that bucket
is, the categories that emerged beyond the seed, cost per batch, caveats (LLM-drawn
boundaries from 2,000-character marketing summaries; votes are community likes, not judging),
and the commit hash.

## Lessons from 2026

- The API ignores every event-filter parameter; `/apps?event=` is not filtered either, and
  the live page's "Load more" is client-side over a preloaded top 50. Paging newest-first and
  filtering on `event.slug` is the only complete route; the sitemap
  (`/server-sitemap/submission/N`) confirms the count.
- The site moved from `lablab.ai` to `lablab.build` in late 2026. The old host does not
  redirect: `lablab.ai/` 301s to `starfieldlabs.ai`, and every `/ai-hackathons/...` path
  returns 410 Gone. The new host serves the same paths and the same `/api/v4` JSON schema, so
  only the hostname changed. Check this before blaming the pipeline for empty results.
- `live-stats` is live, not a snapshot: it reported 427 submissions on 2026-09-04 and 425 on
  2026-11-27, so a re-`fetch` of a finished event returns fewer projects than the page holds.
  That is teams deleting submissions, not a paging bug; `--allow-mismatch` is not the fix.
- Descriptions are capped at 2,000 characters. Track tags are useless (all "Agent Builder /
  App Builder / Finance"). Winners are announced after the results page goes up; `position`
  is null until then.
- 267 of 427 projects had zero votes; the top two had more than 120 each.
- Categories that emerged and were not in the first seed: volatility relative value and
  regime-routed structures (proposed independently by 12 of 22 batches), LLM-discretionary
  agents whose whole pitch is the governance layer, and arbitrage / pairs / market making.
- Agents disagreed most on direction-chosen credit spreads (income vs directional) and on
  whether a bull/bear council makes a project "multi-agent". The tie-break rules in
  `pass2_assign.md` exist for that reason; tighten them rather than adding categories.
