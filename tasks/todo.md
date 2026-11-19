# Current: Completion Performance

> Project: p (project directory jumper and scaffolder)
> Full plan: tasks/roadmap.md

**Goal**: Reduce tab-completion latency for `p` and make future performance regressions measurable.

---

### Implementation
- [x] Add `scripts/time-p.sh` timing diagnostic for completion phases
- [x] Prune `node_modules` and `.git` traversal in project discovery
- [x] Rebuild `p_completion` and `sp_completion` from one shared cache builder
- [x] Serve stale caches immediately and refresh them in the background
- [x] Add explicit cache refresh commands: `p --warm-cache` and `pconfig rebuild-cache`
- [x] Document completion cache behavior and refresh commands
- [x] Preserve existing mobile category default/config example update

### Verification
- [x] `shellcheck -s bash p.bash`
- [x] `shellcheck -s bash -e SC2168,SC2296,SC2299,SC2300,SC2312 p.zsh`
- [x] `shellcheck scripts/time-p.sh`
- [x] `bats tests/p.bats`
- [x] `TEST_SHELL=zsh bats tests/p.bats`
- [x] `scripts/time-p.sh --shell zsh --query p --prefix p`
- [x] `scripts/time-p.sh --shell bash --query p --prefix p`
- [x] Stale-cache completion smoke test for bash and zsh

### Results
- Cold zsh `_p_completion`: reduced from about 500 ms to about 140 ms in the timing diagnostic.
- Warm zsh `_p_completion`: about 10 ms.
- Stale-cache completion: about 8-12 ms while refresh runs in the background.
- Follow-up after user report: missing-cache completion no longer blocks on rebuild; it returns in about 14-18 ms and refreshes in the background. Warm completion is about 5-7 ms.

### Outstanding
- [ ] Manual smoke test in an interactive shell after re-sourcing `p.zsh` or `p.bash`: press Tab for `p <prefix>` and confirm suggestions appear without visible lag.

## T9 canonical checkout routing — 2026-09-15

User approved consolidating Chromux under GBlockParty Redux and repairing p routing.
- [x] Recognize .git files and nested client repositories in discovery.
- [x] Match product names with omitted hyphens/underscores.
- [x] Verify Bash/Zsh tests, lint, real T9 routes, and completion refresh.

Verification: Bash Bats 158 passed; Zsh Bats 148 passed / 10 Bash-only skips.
Bash ShellCheck, native Zsh syntax, and diff checks passed. ShellCheck's Bash
parser rejects the pre-existing Zsh `&!` operator, so Zsh validation uses the
native parser and suite. Live `p chromux` and `p gblockparty` resolved uniquely
to the retained T9 submodule and Redux parent. Completion caches rebuilt;
`rp --prune` removed seven stale history entries.

## FormSeed project jump freeze — 2026-11-11

- [x] Trace stalled discovery: find traverses generated `.formseed3d/review-artifacts`.
- [x] Prune FormSeed runtime metadata in Bash and Zsh without pruning nested repositories.
- [x] Add an exact-name lookup for root, flat-category, and lifecycle-category layouts before recursive discovery.
- [x] Run regression suites and verify the real `p formseed-game-assets` jump.

Results: 160 tests in each shell suite passed (Zsh includes Bash-only skips),
Bash ShellCheck and native syntax checks passed. Actual jump: 0.02–0.38 seconds;
a fresh interactive login including startup: 2.75 seconds. Existing terminals
must re-source p.zsh to replace their already-loaded function. Full recursive
search for partial/ambiguous names can still be slow on large research trees.
