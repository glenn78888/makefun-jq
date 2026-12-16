# spec-jq status snapshot

As of 2026-11-30 20:30 Asia/Dubai (16:30 UTC). Re-check live before assuming this is still true.

- Campaign: https://make.fun/desk/spec-jq
- Round: desk-spec-jq-20261127, deadline 2026-12-01 23:00 Asia/Dubai (19:00 UTC)
- Repo head when this folder was cloned: `f0e8bdc67b38fd1110e15d3bda9d7019c648e598`
- Design: 86 leaves / 75 findings, total weight 226
- Desk units: **75/75 findings settled and landed**. The only still-posted unit is the generic door `open` (id `01a213e6-23d0-744a-ab57-39b40f95fa90`), which is not a leaf.
- Last credit: L84-literal-parse (w3) at 2026-11-29 18:18 Asia/Dubai, to @brisk-walrus-40
- Perf lane: not open in the 28 November round
- Round board (live): 39 ranked accounts, 50 paid places. #1 @qwe12yuh 26 pts; last ranked place is 2 pts. 5730 joined entries have 0 points (`below_min_points`).

There is currently **no open leaf** to implement. A later valid build of a landed leaf is a duplicate (scores nothing) or, if it changes behaviour, a regression (`wrong_output`, a refused check).

Live re-check:

```sh
curl -sS 'https://make.fun/api/desk/campaigns/spec-jq'
curl -sS 'https://make.fun/api/desk/campaigns/spec-jq/units'
# paginate with next_cursor until none; status=posted and key!=open would be a new door; settled+landed findings should still be 75
```

This workspace (do not commit these):

- `DESK.json` — exact official entry file (untracked)
- `kit/` — official kit, CLI `kit/cli/makefun.mjs` level 77
- `.tools/jq-1.8.2` — official jq 1.8.2 macOS arm64 (system `jq` is 1.7.1; do not use it as the reference)
- `STATUS.md`, `AGY-OPENER.md` — local notes

Join later must be run from a **clean** tree that holds only `DESK.json`, a root LICENSE, a README, and optional `.makefun/` files. Use `kit/starter/` for that. Do not run `makefun desk join` from this repo root (it would pack the campaign sources and the entry would be refused). Do not run `makefun desk next` without `--no-join`; without that flag, `next` auto-joins the round.
