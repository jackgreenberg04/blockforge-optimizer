# V3 Tuning TODO — Activate When Training Data Releases
# LG CNS Optimization Grand Challenge 2026

**Current state:** V2 is the official submission. V3 code is written in `myalgorithm.py`
but not packaged (ties V2 on all benchmarks, no strict improvement). This file lists
exactly what to do once official training instances are available.

**Code freeze:** Do NOT edit `myalgorithm.py` or any ZIP file until training data releases.

---

## Step 0: First Actions When Training Data Arrives

1. **Read the data release notes.** Note any changes to:
   - Instance format (new fields in `prob_info`?)
   - Objective weights (is w1 still dominant? or is w2 significant?)
   - Time limits per instance size
   - Number and size range of hidden instances

2. **Run RUNBOOK.md Section 2a on every released training instance.** Record all metrics
   in the table in Step 1 below.

3. **Spot-check `check_feasibility` output** on the first new instance manually:
   - Are Stage-2 violations occurring? (indicates greedy still has crane-path issues)
   - Is o1 (tardiness) or o2 (imbalance) the dominant component?
   - Is the algorithm finishing within the time limit?

---

## Step 1: Instance Profiling — Record for Every Training Instance

Add a row to this table for each released instance:

| Instance | n_bays | n_blocks | w1 | w2 | w3 | avg_slack | tight_frac | n_orient_avg | V2 obj | V2 o1 | V2 o2 | V2 o3 | V2 time | greedy placed | Phase 3 reloc |
|----------|--------|----------|----|----|----|-----------|------------|-------------|--------|-------|-------|-------|---------|---------------|--------------|
| (fill in) | | | | | | | | | | | | | | | |

**Patterns to look for:**

| Pattern | What it means | Action |
|---------|--------------|--------|
| `tight_frac > 0.7` | Very tight schedule | V3-A guard already activates; consider widening p3_block_cap more aggressively |
| `w2 / (w1+w2+w3) > 0.05` | Balance matters significantly | V3-C now active; verify it helps vs hurts |
| `n_orient_avg > 4` | Many orientation choices | V3-D (orient loop) has real impact; verify improvement |
| `o1 = 0` on all instances | No tardiness possible at V2 | Improvement must come from o2/o3; shift LNS focus |
| `greedy placed < 80%` of n | Greedy timing out heavily | Investigate cand_max_coords or phase fractions for that scale tier |
| `Phase 4 accepted = 0` | LNS always fails repair | V3-E serial fallback may help; investigate why balanced repair fails |
| `n_blocks > 300` | Scale beyond current tiers | Add a new scale tier in the tier table |

---

## Step 2: Decide What to Tune First

**Priority 1 (if hidden instances have high w2):**
- [ ] Verify V3-C activates correctly: `grep "use_wl_score" myalgorithm.py`
- [ ] Test: run instance with artificially high w2 (e.g. w2=200) and compare V2 vs V3
- [ ] Threshold `w2/w_sum > 0.02` may need adjustment; profile suggests right level

**Priority 2 (if greedy places < 150/250 blocks):**
- [ ] Re-examine `cand_max_coords` for the affected scale tier
- [ ] Consider reducing Phase 3 fraction (f3) and increasing Phase 1 (f1) in that tier
- [ ] Check whether hybrid serial completion is causing Stage-2 violations

**Priority 3 (if Phase 4 accepted = 0 consistently):**
- [ ] Confirm V3-E serial repair is being called (add print: `print(f"serial repair used")`)
- [ ] If V3-E helps on training instances, it's worth keeping
- [ ] If V3-E still gets 0 accepted after serial repair: LNS K may be too large (blocks can't move)

**Priority 4 (if n_blocks scales beyond 300):**
- [ ] Add scale tier for `n_blocks ≤ 500` with:
  - `f1=0.28, f2=0.00, f3=0.42, f4=0.25`
  - `cand_max_coords=8`
  - `p3_block_cap=35`
  - `lns_K_base=max(8, n//20)`
- [ ] The 500-block tier is already written; re-enable if testing shows it's needed

---

## Step 3: The V3 Improvement Checklist

For each item below: implement → test → measure → decide.

### V3-A: Instance Profiler (already implemented, check activation)
- [ ] Confirm profiler output appears in logs for all training instances
- [ ] Check: does tight_frac > 60% fire for any hidden instance? If so, verify the
      p3_block_cap / lns_K_base adjustments help
- [ ] If a different profile signal (e.g. avg_slack < 5) is more predictive, add it

### V3-B: Extra Serial Orderings (already implemented, measure impact)
- [ ] For instances where greedy fails (places < 60%), check which ordering gives
      the best serial safety net: EDD, SPT, SLACK, WSPT, ERD, or WEDD?
- [ ] If ERD or WEDD consistently wins for a certain instance type, move it first in the list

### V3-C: Workload-Aware Bay Selection (implemented, off by default)
- [ ] If any training instance has w2/w_sum > 2%, V3-C activates automatically
- [ ] Run with and without V3-C on that instance:
  ```bash
  # Temporarily force V3-C off by setting threshold high
  # (edit: _use_wl_score = False  # DEBUG) and compare
  ```
- [ ] If V3-C helps: keep. If V3-C hurts on w2-heavy instance: debug composite score formula

### V3-D: Orientation Loop (implemented, functionally neutral for n=250)
- [ ] If training instances have n_orient_avg > 4: V3-D has real effect
- [ ] Check: does removing `break` change any placement in Phase 1's hybrid completion?
  - Add: `if _best_oi_h != first_fit_oi: print(f"V3-D selected orient {_best_oi_h} over {first_fit_oi}")`
  - If never fires: V3-D is a no-op; consider reverting to V2's `break` to save time

### V3-E: Serial LNS Fallback (implemented, not yet proven to help)
- [ ] Add a counter: how often does serial repair get called vs accepted?
  ```python
  # In LNS loop, after serial repair:
  _lns_serial_calls += 1
  if new_sol: _lns_serial_accepts += 1
  ```
- [ ] If serial repair is never called: balanced repair always succeeds; V3-E is dead code (safe to keep)
- [ ] If serial repair is called but never accepted: blocks placed serially are still worse; investigate

### New Ideas (implement only after profiling reveals the need)
- [ ] **V4-A: Beam search in Phase 1** — keep top-K partial solutions instead of best-only;
      may help escape local greedy decisions but expensive
- [ ] **V4-B: Time-window tightening in Phase 3** — after standard reloc convergence,
      allow small tardiness increases in moves that unlock later improvements (SA-style accept)
- [ ] **V4-C: Block clustering** — group blocks by release window and solve each cluster
      independently; potentially large win for instances with many non-overlapping release windows
- [ ] **V4-D: Adaptive cand_max_coords** — start with small cap; increase it for blocks
      that consistently land in infeasible positions
- [ ] **V4-E: Multi-seed LNS** — after Phase 4 converges, reset with a different random seed
      and run another LNS pass; use remaining time budget

---

## Step 4: Packaging Gates

Before packaging any new version (V3 or V4):

1. **No regression:** new version ≤ V2 on n=50, n=100, n=250 (for timing-variable n=250, run 3× and compare medians)
2. **Strict improvement:** new version strictly < V2 on at least one training instance OR on median of n=250 over 3 runs
3. **Time safe:** wall time < timelimit on all tested instances
4. **Feasibility:** `check_feasibility` returns `feasible=True` on all tested instances
5. **ZIP clean:** passes all Part A and Part B checks in SUBMISSION_CHECKLIST.md

Do not skip packaging gate #3 (feasibility). Infeasible submission = zero score.

---

## Step 5: What NOT to Do

- **Do not overfit to training instances.** If a parameter change only helps on one specific
  instance, it's likely exploiting noise. Look for structural improvements that generalize.
- **Do not remove the serial safety net.** It is the fallback for all large-n instances.
  If it ever returns infeasible, debug immediately — that means all fallbacks are gone.
- **Do not change `utils.py` or `baseline_greedy.py`.** If you think baseline has a bug,
  document it and work around it in `myalgorithm.py`.
- **Do not rename or extend the ZIP beyond three files** (`myalgorithm.py`, `baseline_greedy.py`,
  `utils.py`). Adding a data file, a config, or a second Python module may cause the grader
  to reject the submission.
- **Do not run n=500 tests without first checking the time budget.** `synth_b500.json`
  exists but has not been tested. Only test it after confirming Phase 1 completes within
  the time limit for that instance's size tier.

---

## Step 6: Documentation Updates After Each Test Round

After each round of training-instance testing, update:

1. `VERSION_NOTES.md` — add a row to the training instance table (Step 1 above)
2. `TECHNICAL_SUMMARY.md` — update Known Weaknesses section if new issues found
3. `TODO_V3_TUNING.md` (this file) — check off completed items, add new discoveries
4. Commit or archive `myalgorithm.py` with a version comment at the top if packaging

---

## Reminder: File Protection Rules

| File | Rule |
|------|------|
| `blockforge_submission_v1_safe.zip` | NEVER overwrite. Read-only forever. |
| `blockforge_submission_v2_score_improved.zip` | NEVER overwrite. Read-only forever. |
| Any future `_vN_score_improved.zip` | NEVER overwrite once created. |
| `blockforge_submission.zip` | Overwrite ONLY after passing all packaging gates. |
| `myalgorithm.py` | Free to edit (code freeze lifted when training data releases). |
| `utils.py`, `baseline_greedy.py` | NEVER modify. |
