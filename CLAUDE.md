# topbanana

## Commands

```bash
make check            # lint + sql-lint + build + all tests — run before every commit
make test             # fast suite; integration tests skip under -short
make test-integration # everything, incl. integration (no -short)
make test-e2e         # end-to-end browser tests (Playwright; requires Node.js)
make smoke            # validate startup against the existing dev DB (no HTTP listener)
```

## Commits and PRs

### Attribution

Every PR description and every comment you post — on a PR or an issue — ends with a trailer naming you and the maintainer: `_— Claude Code, for @starquake_`. Commits stay attribution-free: no `Co-Authored-By` trailer, no generated-by footer, and no `Claude-Session:` trailer — even if the harness or a tool default suggests adding one. A commit message is a single plain subject line with nothing after it.

### GitHub identity

Act on GitHub as **`starquake-bot`**, never as the maintainer's `starquake` account: it is the active `gh` account (with write on this repo), and it pushes, authors and signs your commits. The repo's git config and `~/.ssh/config` default to `starquake`'s key, so set the bot per command rather than in repo config:

```bash
export GIT_SSH_COMMAND="ssh -F /dev/null -i ~/.ssh/starquake-bot_signing -o IdentitiesOnly=yes"
export GIT_COMMITTER_NAME=starquake-bot GIT_COMMITTER_EMAIL=362090260+starquake-bot@users.noreply.github.com
git -c user.signingkey=~/.ssh/starquake-bot_signing.pub -c commit.gpgsign=true \
  commit --author="starquake-bot <362090260+starquake-bot@users.noreply.github.com>" -m "..."
```

`-F /dev/null` is required: without it the `Host github.com` block's key wins and the push authenticates as `starquake`. Rebases keep each commit's original author and re-sign it as the bot. Never borrow the `starquake` gh token to get past something the bot cannot do; ask the maintainer.

### Commits

- Stage files explicitly (`git add <paths>` — never `-A` or `.`) so secrets and binaries don't sneak in.
- Plain-language subject line: simple verbs ("add", "fix", "update", "remove"), capitalized, a single short line, no body.
- Multiple clean, self-contained commits on a branch are fine — they aid review and let the maintainer revert parts. No WIP/checkpoint commits in shipping history; fold those away (`git reset --soft main`, recommit) before handing the PR back.

### Branches

Start from `main` (`git pull`), then branch with dashes (not slashes), prefixed with the ticket number — e.g. `1059-add-audio`. Ask for the number if it is not given; omit the prefix when there is no ticket. Delegate non-trivial code to the right dev agent — `backend-dev` for Go under `internal/`, `cmd/`, migrations and queries; `frontend-dev` for the player client and admin templates — and use whatever agent skills fit. Give the PR URL after each piece of work.

Rebasing/updating a branch: rebase **locally** onto main (`git rebase origin/main`; `git rebase -f origin/main` to re-create commits already on top) and `git push --force-with-lease` — never by merging, never via `gh pr update-branch` or auto-merge's implicit update. `main`'s ruleset requires **signed commits**; local git signs them (the bot's SSH key, see GitHub identity), but a server-side rebase re-creates them **unsigned**, leaving the PR `mergeStateStatus=BLOCKED` with every required check green. Don't `gh pr merge --admin` past it — the Claude Code classifier blocks bypassing the ruleset, and the signed local rebase is the fix.

### The board

**The ticket is canonical.** Every conversation about a piece of work happens in its GitHub issue; an answer given in chat is written back into the issue body before acting on it.

The board is the handoff baton: the Status field of the "Top Banana" user Project (https://github.com/users/starquake/projects/7). Read and move it with `.claude/scripts/board.sh`.

```
Backlog · Your input · Spec · Plan · Your sign-off · Build · Your review · Done
```

- **If a state says "your", it is the maintainer's gate** and work stops; `Spec`, `Plan` and `Build` are Claude's and proceed without re-asking. `Your input` (questions) can interrupt any stage. `Your sign-off` comes BEFORE a build (approve the spec or plan); `Your review` comes AFTER it (the PR is ready, awaiting `ready to merge`). Cards move both ways and stages can be skipped: a bug or tweak goes straight to `Build`.
- **A card dragged to `Spec` means "your call"**: first decide whether it needs a spec at all, and say so on the ticket. With no design question left it goes on to `Plan`; a bug or tweak needing no plan goes on to `Build`.
- **Approval** of a spec or plan is the maintainer dragging the card on, or a `go` / `approved` comment. Never proceed from plan to build without it. **A card dragged to `Build` is the go**, even when its plan is missing: the plan is written into the body before the first commit.
- **A build** happens on a ticket branch, into a draft PR with `Closes #N`; run **Self-review**, mark it ready, and move the card to `Your review`.
- **The `Backlog` column's order is the priority.** Nothing leaves `Backlog` without the maintainer; "pick up the next one" means its top card. A new issue goes on the board in `Backlog`.
- **A position in the flow is a Status; a property of a ticket is a label** (`hold` = skip entirely, `bug`, `security`). Never add a Status option to carry a property.
- **The body is the living spec; the comments are append-only history.** When a question is answered it moves into _Decisions_ and is deleted from _Open questions_. Every state change gets a NEW `**Next steps**` comment; never edit an old one.
- **Questions go in a copy-paste answer block**: a fenced block headed `# keep your pick, delete the rest`, one line per question, every line carrying a `(rec)`, ending with `notes =`. Posting one moves the ticket to `Your input` in the same step.
- **Fanning out**: when the maintainer asks you to work several `Build` tickets in parallel, bundle similar ones into one PR where it makes sense and run each through the same flow.

The procedure behind each step lives in the skills: `work-the-board` (and its `/board` loop alias), `design-slice`, `merge-pr`, `issue-comment-replies`, `review-diff`.

### Self-review

1. Run the full local suite (`make lint-fix`, `make check`, `make smoke`, `make test-e2e`), then run `/code-review`, `/go-style-review`, and — for any frontend change — `/frontend-style-review`, yourself on the diff (`git fetch origin && git diff origin/main...HEAD`). Clear the golangci cache first (`rm -rf ~/.cache/golangci-lint`) and run the reviews yourself — a warm-cache green or a dev-agent's self-reported "clean" can hide findings.
2. Fix every **critical** issue.
3. Post the **non-critical** issues on the PR. Fix the ones you would recommend that have one right answer and note what you did; anything that changes behaviour or the ticket's decisions goes through step 4 as a judgement call.
4. **Review the whole diff** against `origin/main` as a reviewer would, per the `review-diff` skill: fix defects in their own commits, post judgement calls as line comments (answered with fix / skip / ticket), and add a "Found in review" section to the PR description.
5. Mark the PR **ready for review** (clear its draft status) and wait for the maintainer.

### Merging

A board pass (`work-the-board`) watches your (`starquake-bot`) and the maintainer's (`starquake`) PRs and acts on a label:

- **`ready to merge`** → rebase onto `main` locally (signed) if behind, then squash-merge once required checks are green.
- **`changes requested`** → read the PR's review comments, make the fixes, then remove `changes requested` and hand it back for re-review. The maintainer adds this when leaving comments (GitHub won't let them formally request changes on their own PR).

Rules:

- Never merge a PR without `ready to merge`, and never add either label yourself — the maintainer applies them (CI passing is not approval; an earlier PR's merge does not carry to the next).
- A **conflict-free rebase keeps `ready to merge`** — no fresh sign-off needed.
- **Unresolved review threads block the merge.** Resolve a thread only once it is answered (a `fix` / `skip` / `ticket` reply acted on), never to get a PR past the rule; a thread you cannot close that way waits for the maintainer.
- Any **content change** removes `ready to merge` so the maintainer re-applies it: fixing a `changes requested` comment, new work, or a rebase where you had to **resolve conflicts**.
- Touch only `starquake-bot`'s and `starquake`'s PRs; for anyone else's, just flag that it needs the maintainer's review.

### Linking a PR to a ticket

- The commit subject and PR title stay **clean of `Closes #N` / `Fixes #N` keywords**. They describe what changed, not which ticket they reference.
- When a PR resolves a tracked ticket, put `Closes #N` in the **PR description**; GitHub auto-closes the issue on squash merge (it reads the keyword from the merged commit body, which is the PR description). A PR that **bundles several tickets** lists each one (`Closes #A`, `Closes #B`, ...).
- For a PR that only partially addresses a ticket, omit the keyword and close the ticket manually with a summary once all slices land.
- A PR with no associated ticket has no `Closes` line; its description is just the Attribution trailer (plus a short plan/summary where useful).

## Testing

Every change or new feature must have tests. The command sequence to run before marking work done is the per-change workflow at the top of this file; this section is only about *what* to test and *where* to put the test.

`make check` only exercises a fresh DB, so migration or startup issues that only surface against populated data otherwise slip through. `make smoke` runs `go run ./cmd/server/ -check` to parse config, open the dev DB, run migrations, and exit — no port juggling, no leftover process.

**Write a test instead of an ad-hoc check script.** When you need to verify something works — a new endpoint, a flow, a config side effect, an asset getting served — express it as a test, not as a one-off `curl`, `wget`, scripted Playwright session, or bash probe. A scripted check verifies behaviour once at implementation time and gets thrown away; a test catches regressions forever.

Pick the right layer:

- **Unit test** (`*_test.go` next to the code) — pure logic, no I/O.
- **Integration test** — anything touching real I/O (server, DB, HTTP routing, embedded assets). Gated by `testing.Short()`, **not** a build tag: they `t.Skip` under `-short` via a choke point — `dbtest.Open`/`OpenUnmigrated`/`SetupTestDB` for layer tests, `startServer` for full-stack. So `make test` (`-short`) skips them; `make check` / `make test-coverage` / CI run them. **Pair each test file with a same-named source file, stdlib-style** — `foo.go` is tested by `foo_test.go`, and that one `foo_test.go` holds both its unit and integration tests; never add a topic-named `bar_test.go` with no `bar.go` — split the oversized source to match, or name the test after its source. Exempt, exactly as in the stdlib: `export_test.go`, `testmain_test.go`, test-only doubles/helpers with no `Test` funcs, and `internal/migrations/*_test.go` (they exercise `.sql`, with no Go source to pair). Tracked by #1021; the advisory `make lint-test-pairing` flags any unit-test file lacking a same-named source file. Three homes:
  - **Full-stack / black-box** tests, driven through the running server (package `integration_test`), live in `test/integration/` and share its server + DB + cookie-jar harness.
  - **Layer tests** that exercise one store/service directly against a real DB (via `dbtest.Open`) live **beside the code they test** (e.g. `internal/store/`, `internal/game/`) — model: `internal/store/round_test.go`. Do not relocate these into `test/integration/`.
  - **Migration tests** live in `internal/migrations` (package `migrations_test`) — model: `internal/migrations/rounds_test.go`.
- **E2E test** (`test/e2e/`, Playwright) — behaviour that only makes sense in a real browser: clicks, navigation, form flows, JS-driven UI.

One-off scripts are reserved for genuinely interactive debugging that can't be expressed as a test (e.g. eyeballing a visual layout, attaching a debugger). If you find yourself writing the same `curl` twice, it's a test. The Playwright MCP (`browser_*` tools) falls under the same rule: use it to *look* at the live UI interactively, never as the way you assure a behaviour — anything worth guaranteeing goes into a `test/e2e/` spec that runs in CI.

**A flaky test is a bug to file, not to rerun past.** When a test fails then passes on a plain rerun, open a GitHub issue capturing it rather than retrying until green.

**The coverage gate is live.** CI enforces a total-coverage floor (currently 80); the authoritative `threshold-total` lives in the coverage step of `.github/workflows/ci.yml` — the action's default of `-1` overrides any value in `.testcoverage.yml`, so set it in the workflow.

**HTTP handler tests are integration tests, not stub-driven unit tests.** Pin a handler end-to-end (router -> middleware -> handler -> store -> DB) against a real store on a `dbtest` DB, not a stub that restates what the store should return — a stub passes even when the real wiring (routing, query, serialization) is broken. The old grandfathered stub-driven handler tests were converted in #638 (reversing #30).

Keep a purpose-built **fault-injection double** only where a real store genuinely cannot reproduce a case: a forced petname collision, the specific internal error string a leak test asserts is *not* exposed, a `GetX` failure on a path a real FK makes otherwise unreachable. Those are legitimate fakes (like a mailer spy or a closed DB), not tautological store stubs -- keep them, and keep their tests as untagged unit tests. For an ordinary "store errored" branch, prefer a closed DB over a double.

## CI required checks

The `main` branch is protected by a repository **ruleset** ("Default"), not classic branch protection (the `branches/main/protection` API 404s). It is **strict**, so a PR must be up to date with `main` and pass every required check to merge. Its `pull_request` rule also requires every review thread to be resolved (`required_review_thread_resolution`), with no approvals required. The required list lives in the ruleset, not this file, so it can drift silently. Current required contexts: `build`, `lint`, `e2e (chromium)`, `e2e (firefox)` — all jobs of the single `CI` workflow (`.github/workflows/ci.yml`), matched by job name.

**When you add or rename a workflow job**, update the ruleset's required checks in the same PR, or the job is only advisory. Edit via the rulesets API — GET the ruleset, modify `required_status_checks` (each entry needs `integration_id: 15368`, the Actions app), PUT it back:

```bash
RID=$(gh api repos/starquake/topbanana/rulesets --jq '.[] | select(.name=="Default").id')
gh api repos/starquake/topbanana/rulesets/$RID --jq '.rules[] | select(.type=="required_status_checks") | [.parameters.required_status_checks[].context]'
```

When removing a job, drop its context from the ruleset too — a stale required-context name blocks every PR indefinitely.

## Comments

Default to writing **no** comments. Code with well-named identifiers, small functions, and clear control flow explains *what* it does — that's not the comment's job. A comment earns its place only when the *why* is non-obvious: a hidden constraint, a subtle invariant, a workaround for a specific bug, behaviour that would surprise a reader.

If removing the comment wouldn't confuse a future reader, don't write it.

- Don't restate the code (`// increment i`, `// open the file`, `// the X package` above a `package x` declaration).
- Don't reference the current task, fix, or caller (`// used by X`, `// added for Y`, `// handles the case from issue #123`) — those belong in the PR description and rot as the codebase evolves.
- **Keep it to one short line.** A real `why` fits in a single sentence; if a comment runs to several sentences it is explaining too much — cut it to the one non-obvious point or delete it. No multi-paragraph rationale, no step-by-step narration, no restating the same reason on adjacent lines. Generated/agent-written comments over-explain by default — trim them hard.
- Issue links are fine when they're load-bearing: `// see #165` stays accurate because issues don't move.

When in doubt, leave the comment out. A reviewer who finds the code unclear will ask, and that's a better signal of what actually needs a comment.

## Comments that reach across files

WHY comments are encouraged when the rationale isn't obvious. But a WHY that explains *what the other side of the system expects* is fragile: if that side changes, the comment silently lies and misleads the reader.

Treat cross-file rationale by category:

1. **Server explains what the frontend will do with this** — high rot risk. **Rewrite as self-contained why**. Explain the local rationale only: "this column tracks whether the player explicitly chose their display name; defaults false so callers can tell auto-generated names apart from claimed ones." Lose the "the frontend gates X on this" framing.

2. **Test comment above an assertion that pins the invariant** — fine. The test fails loudly if the invariant breaks, so the comment can't drift far. Keep the cross-file wording if it adds context.

3. **Reference to a specific test that pins the invariant** — fine. Phrase as `// invariant pinned by TestFooBar` and let grep verify the test name still exists. Better than a prose ref because it's machine-checkable.

4. **Issue or PR link** — fine. Issues don't move. `// see #165` stays accurate.

Run `make lint-cross-refs` periodically to surface candidates. The target is advisory — it greps `internal/` for cross-file keywords and prints hits; treat each as a candidate to rewrite, not a hard CI fail.

## Design notes

A decision that outlives its ticket — a constraint every later change in one package has to respect — goes in a `CLAUDE.md` beside that package, added or updated in the PR that makes the decision. Model: `internal/mediahttp/CLAUDE.md`. Claude Code loads it when it works in that directory, so the rule meets the next change there.

- State the rule and its why, and link the ticket (`#988`) for the story. No history, no plan.
- Plans, specs and open questions stay on the ticket; plan files go stale once the work ships (see `docs/obsolete/`).
- A rule for the whole repo goes in this file or `.claude/rules/`, not in a package note.
- A change that moves the decision updates or deletes the note in the same PR.

## User-facing copy

Anything a player or quiz host will read — release notes, README, UI strings, error messages — is written in plain, factual language. There is nothing to sell.

- Describe what is there, not how exciting it is. "The leaderboard updates as new players finish" beats "Watch scores land on the leaderboard in real time."
- Cut framing words: "polished", "headline release", "the big one", "real multiplayer", "a moment to read", etc. They add length, not information.
- Drop intro paragraphs that summarise a release as a narrative arc. A one-line factual lead is enough.
- Use neutral verbs (added, now shows, accepts, rotates) instead of marketing ones (unleashes, lets you, gives you).
- Avoid PR/issue numbers and internal-infra mentions (Tailwind migration, sqlc, CI tweaks) in end-user copy. They belong in the per-release GitHub notes or commit history.
- When mentioning behaviour that could be misread as something it isn't — e.g. "multiplayer" — say what is actually true ("each player plays at their own pace; the leaderboard updates as they finish") instead of using the shorter label.
- Group by the reader's role only when it helps them find their entries (Players / Hosts). Drop role headers when one section would be empty.

The same voice applies to commit messages and PR descriptions: short, declarative, no salesy adjectives.

## Migrations

Table rebuilds (SQLite's idiom for `ALTER COLUMN` / FK changes) pick a pattern by whether the rebuilt table is FK-referenced:

- **Child** (nothing references it): `PRAGMA defer_foreign_keys = ON` inside goose's default transaction. Canonical: `20260520180000_unique_participant_per_player_quiz.sql`.
- **Parent** (others reference it, e.g. `players`): `defer_foreign_keys` does NOT work — use `-- +goose NO TRANSACTION`, `PRAGMA foreign_keys = OFF`, an explicit `BEGIN TRANSACTION ... COMMIT`, then `PRAGMA foreign_keys = ON`, and add the file to the `make lint-migrations` allowlist. Canonical: `20260529160000_roles_player_host_admin.sql`.

`PRAGMA foreign_key_check` is NOT a guard (goose discards its rows) — add the `_fk_guard` CHECK-constraint pattern before COMMIT to abort on a dangling reference. `make lint-migrations` flags new `foreign_keys = OFF` files outside the allowlist (advisory). **Full how-to — the guard SQL, the why, the canonical files — is in the `backend-dev` agent.**

## Tooling

- **Prefer modern CLI tools**: `rg` / `fd` / `sd` / `yq` / `ast-grep` over `grep` / `find` / `sed` / `wc`. Reach for `ast-grep` first when matching code structure (invoke it as `ast-grep`, not `sg`). Inspect files with the Read tool, not `sed` / `cat`.
  - **Gotcha: `-r` is `--replace <TEXT>`, NOT grep's "recursive".** Never bundle `-r` expecting recursion: `rg -rn 'pat'` parses as `--replace=n` and `rg -rln 'pat'` as `--replace=ln`, silently rewriting every match to that string in the output (e.g. `dist/cooldown.js` prints as `dist/lncooldown.js`).
- **`golangci-lint` lives at `build/bin/golangci-lint`** (not on `PATH`). To clear its cache use `rm -rf ~/.cache/golangci-lint` — `golangci-lint cache clean` is a silent no-op because the binary isn't on `PATH`. Bumping `GOLANGCI_VERSION` (or the `sqlc` / `mailpit` / Tailwind pins) re-downloads on the next `make` run: each download records its version beside the binary, and a mismatch deletes the stale one.
- **"main lint red but local clean" is usually a stale-cache phantom** — an unused-`nolint` flagged on a still-needed directive. `nolintlint.allow-unused: true` in `.golangci.yml` tolerates it; confirm via the failing check-run that only `lint` is red. `.golangci.yml` also excludes `.claude` — agents run in worktrees under `.claude/worktrees/`, and without the exclusion golangci scans those sibling checkouts and floods the run with phantom findings.
- **Don't install tooling that ships on the GitHub runner image** (e.g. `sqlite3`); lean on what's preinstalled.
- **One Make target per long-running dev process** (e.g. `tailwind-watch`, the server) — not a combined supervisor — so each is independently startable and killable.

## Hard rules

- **Do not edit `internal/db/`** — generated by `sqlc generate` from `internal/queries/*.sql`.
- **No SQL in Go files** — add queries to `internal/queries/` and regenerate.
- **No third-party HTTP framework or ORM.**
- **ASCII only in `.go` and `.sql` sources.** No em dash, en dash, or smart quotes. A Unicode em dash in a SQL comment silently breaks downstream queries in sqlc v1.31.1. `make lint-ascii` surfaces hits.
- **Never `kill` a process you didn't start.** If a leftover dev process (e.g. `make tailwind-watch`, `go run ./cmd/server/`, a port collision on :8080) is interfering, ask the user whether they're still running it before terminating. They may be debugging or have a separate terminal pinned to it.
