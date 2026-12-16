# agy opener — make.fun spec-jq (desk-spec-jq-20261127)

先读这段，再动手。工作目录是本仓库 `~/makefun-jq`（已 clone https://github.com/makedotfun/spec-jq，当前 head 见 `git rev-parse HEAD`）。

**Critical first step — do this before writing any code.** As of 2026-11-30 20:30 Asia/Dubai, every design finding was already credited: 86 leaves in 75 findings, all settled on the desk, total weight 226. The last credit was L84-literal-parse at 2026-11-29 18:18 Asia/Dubai. The perf lane is not open in this round. Re-check the live desk before you assume a leaf is still open:

1. Read DESIGN.md and design/dag.json (leaves, groups, parents, owned files, waves).
2. Fetch `https://make.fun/api/desk/campaigns/spec-jq` (current `head`) and paginate `https://make.fun/api/desk/campaigns/spec-jq/units` until `next_cursor` is null.
3. A credited finding has `status=settled` and `landed=true`. The unit with `key=open` is only the submission door, not a leaf.
4. If every finding in dag.json (each ungrouped leaf, plus each group G01–G07 as one finding) is still credited: **stop**. Do not implement, refactor, or "improve" a landed leaf. A later valid build is a duplicate (0 points). A behaviour change is `wrong_output` (a refused check, the tie-break). Write a short report that nothing is open and end.

If and only if a finding is newly open (a credit was removed on re-check, or the house posted a new leaf) continue below.

## What to build (only for an actually open finding)

This is a clone of jq 1.8.2 in plain JavaScript: ES modules, Node 22, **no dependencies**. Public API: `jq(filter, input)` in `src/index.js`. Hidden cases are checked against the official jq 1.8.2 binary, not against examples alone.

- Pick the **highest-weight open** finding whose parents have all landed and whose wave is posted (waves 1–4 are all posted). A group (G01–G07) is one finding: build its leaves together. A weight-1 leaf is only built inside its group. Value threshold is 2.
- Implement **one finding at a time**. Touch only that finding's owned files (`owns` in dag.json) and, if truly needed, `src/core/**`. Never touch another leaf's files. At most 24 files, each at most 64 KiB, only under `src/**/*.js`, `test/**/*.js`, `docs/leaves/*.md`. No renames, deletions, or symlinks.
- Plain JS only: no npm dependencies, no `process`, `globalThis`, `eval`, `Function`, dynamic `import()`, `Worker`, `WebAssembly`, `atob`, or `Buffer` in `src/`. Only relative imports inside `src/`. No string literal over 1 KiB. ESLint complexity ≤ 20, file ≤ 300 lines, no inline eslint/`@ts-` comments, no import cycles, every module reachable from `src/index.js`, duplication ≤ 3% of new code once you add 20+ lines.
- Do not special-case tests or hidden-case inputs. Compute jq's answer.
- On this Mac, **do not use the system `jq`** (it is 1.7.1). The reference binary is `.tools/jq-1.8.2` (jq-1.8.2). Compare error messages letter-for-letter as `try (<filter>) catch .` would see them.

Local checks (free, not the official check):

```sh
node tools/run.mjs --cases examples --out /tmp/spec-jq-result.json
(cd tools/gate && npm ci)
tools/gate/node_modules/.bin/eslint -c tools/gate/eslint.config.mjs --max-warnings 0 <files you will send>
```

Also compare your leaf against `.tools/jq-1.8.2` itself. `tools/run.mjs` does not compare records; examples are unscored. macOS math last-digits can differ from the Linux/glibc hidden cases for some math builtins — still implement jq 1.8.2 behaviour.

When a finding looks solid: commit it locally (one finding per commit) and report the leaf/group id, weight, files changed, and test result. Then move to the next highest-weight open finding, always rebasing onto the latest head if it moved. Do not reduce the quality of a previous commit.

## Hard bans — never do these

- NEVER run `makefun submit`, `makefun desk join`, `makefun desk submit`, or any other upload / publish / check-start command.
- NEVER run `makefun desk next` without `--no-join` (without that flag, `next` auto-joins the prize round). Prefer not to run `makefun` at all; the API reads above are enough.
- NEVER touch keys, keypairs, credentials, wallets, claim codes, or `~/.makefun/`.
- NEVER `git push`, never open a GitHub pull request, never fork, never use Glenn's GitHub or X.
- Do not edit `DESK.json`. Do not commit `DESK.json`, `kit/`, `STATUS.md`, `AGY-OPENER.md`, or `.tools/`.

After each finding (or immediately if none are open), stop and report: open/credited counts, the finding id you built if any, files, and what you verified locally.
