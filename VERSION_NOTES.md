# BlockForge Solver — Version Notes
# LG CNS Optimization Grand Challenge 2026 | Team: One Man Runtime

---

## Protected Submission Files

| File | Location | SHA-256 | Status |
|------|----------|---------|--------|
| `blockforge_submission_v1_safe.zip` | Safety Folder | `3cd6144ece0fbb100de9b012785f4f4f3fe2ae1d83e914b20606302ab377c0da` | LOCKED |
| `blockforge_submission_v2_score_improved.zip` | Safety Folder | `94060c965137f08652538a72a1728ca6719763a57b297918ed21156637cb332d` | LOCKED |
| `blockforge_submission.zip` | Project root | `94060c965137f08652538a72a1728ca6719763a57b297918ed21156637cb332d` | CURRENT BEST = V2 |

**Rule:** Never overwrite files in the Safety Folder. Only overwrite `blockforge_submission.zip`
after passing all packaging gates in `SUBMISSION_CHECKLIST.md`.

---

## Hard Rules (never violate in any version)

- Do NOT modify `utils.py` or `baseline_greedy.py`
- `algorithm(prob_info, timelimit=60)` — exact signature, never change
- `myalgorithm.py` must be at root of ZIP (no subdirectory)
- No GPU, no internet access, no external files beyond the three ZIP files
- Every expensive loop must check the time guard before each iteration
- Always return a feasible solution; never return infeasible; never exceed timelimit
- If anything crashes, return the stored serial baseline — never raise an exception to the grader

---

## Version 1 — LOCKED BASELINE

**ZIP:** `blockforge_submission_v1_safe.zip`
**SHA-256:** `3cd6144ece0fbb100de9b012785f4f4f3fe2ae1d83e914b20606302ab377c0da`

### V1 Benchmark Results

| Instance | n | Timelimit | Objective | Feasible? |
|----------|---|-----------|-----------|-----------|
| small    | 50  | 60s  | 246.78        | YES |
| medium   | 100 | 120s | 76,638        | YES |
| large    | 250 | 120s | 36,982,051    | YES |

### V1 Architecture

- Wrapped `baseline_greedy.greedyalgorithm()` as safety net for all n
- Added enhanced candidate generation (`_candidates_enhanced`)
- Co-exit bug patch in `_search_bay` (Stage-4 edge case)
- Hybrid serial completion: when greedy times out, fill remaining blocks via `_find_earliest_slot`
- Min-tardiness bay selection in serial fallbacks
- Three-layer exception safety: baseline_sol → best_sol → emergency serial
- Phase 3 reloc/swap and Phase 4 LNS

### V1 Root-Cause Failure on n=250

V1's greedy placed 134/250 blocks concurrently; 116 required serial fallback. Serial blocks always
receive maximum tardiness (they wait for the full bay to empty), which dominated the objective.
Phase 3 and Phase 4 found 0 improvements because the serial-completion starting point was too poor
for local search to escape.

**Root cause:** `_candidates_enhanced` sorted candidate positions by x ascending (leftmost first).
Placing a new block at x=0 when existing concurrent blocks already occupy x=0..20 forces the crane
to sweep through those blocks → Stage-2 violation. All greedy concurrent placements were infeasible
for n=250.

---

## Version 2 — CURRENT BEST SUBMISSION

**ZIP:** `blockforge_submission.zip` (= `blockforge_submission_v2_score_improved.zip`)
**SHA-256:** `94060c965137f08652538a72a1728ca6719763a57b297918ed21156637cb332d`

### V2 Benchmark Results

| Instance | n | Timelimit | V1 Obj    | V2 Obj    | Improvement | Feasible? | Time   |
|----------|---|-----------|-----------|-----------|-------------|-----------|--------|
| small    | 50  | 60s  | 246.78    | 246.78    | — (tie)     | YES       | 55.6s  |
| medium   | 100 | 120s | 76,638    | 3,978     | 19×         | YES       | 112.2s |
| large    | 250 | 120s | 36,982,051 | ~11,000,000 | ~3.4×    | YES       | 112.2s |

**Note on n=250:** Result varies between ~10.8M and ~11.5M across runs due to timing sensitivity
in Phase 1 (greedy stops when the deadline fires; exact block count varies ±2). The 10,835,389
result recorded during initial packaging was a favorable timing outcome. The stable expected range
is ~10.9M–11.2M. The original V1 comparison (`128,383,856`) was a different run; the correct V1
baseline for n=250 is `36,982,051` (first packaged V1 test).

### V2 Changes (all in `myalgorithm.py` only)

**T2b — Rightmost-first candidate sort** ← PRIMARY DRIVER  
In `_candidates_enhanced`, when `_fast_place_mode[0]` is True (greedy mode), sorts candidate
positions by x descending instead of ascending. Rightmost positions are tried first. The crane's
path to the new block's destination is unobstructed because all existing concurrent blocks are
to the left of the destination. Eliminates the Stage-2 violations that made V1 infeasible for
n=250. Result: greedy now places ~171/250 blocks concurrently (was 134, all infeasible in V1).

**T1a — Multiple serial orderings in safety net**  
For n > 80, tries EDD + SPT + SLACK + WSPT block orderings for the serial baseline. Keeps the
best feasible serial schedule. O(n log n) per ordering, < 0.1s total. Widens the safety net's
objective quality when greedy fails.

**T1b — Serial relocation pass (`_serial_reloc_pass`)**  
In Phase 3 for n > 80: moves blocks serially between bays (enter only after target bay is empty),
rebuilding the source-bay schedule via `_rebuild_serial_bay`. Guaranteed Stage-2/3/4-feasible.
Runs before the standard `_reloc_sweep`. Not triggered in V2 for n=250 because the greedy now
succeeds.

**T2a — Serial-slot candidate in `_search_bay`**  
After the concurrent candidate loop, also tries entering after all current bay occupants exit
("serial slot"). Gives Phase 3/4 a guaranteed-feasible relocation candidate when concurrent
positions all fail Stage-2. Skipped in `fast_place_mode`.

### V2 Known Weaknesses

1. **n=250 timing variance:** Phase 1 result varies ±10% across runs. Cannot guarantee a specific
   objective value on the competition's hardware.

2. **Phase 4 LNS stalls on large n:** `_lns_repair_balanced` returns None when it cannot find
   a concurrent feasible slot for destroyed blocks. Phase 4 typically runs 5 iterations and accepts
   0 moves for n=250.

3. **Hybrid serial completion:** ~79/250 blocks are placed serially (high tardiness). These
   dominate o1 and are hard to relocate in Phase 3 because any concurrent relocation might
   introduce Stage-2 violations.

4. **Phase 3 is 2-opt only:** Converges after 15–16 relocations. No 3-opt, no ejection chains,
   no simulated-annealing acceptance.

5. **Fixed random seed (42):** LNS diversity is deterministic. Different seeds may find better
   solutions, but changing the seed changes all benchmark results.

6. **No instance-adaptive strategy:** Phase budgets and candidate caps are based on n_blocks
   tiers only. Instances with unusual weight distributions, tight schedules, or many orientations
   are handled by the same parameters as our synthetic benchmarks.

---

## Version 3 — IMPLEMENTED IN WORKING FILE, NOT PACKAGED

**Working file:** `myalgorithm.py` (project root, V3 code frozen during code freeze)
**Status:** Code complete, tested, ties V2 on all benchmarks — does not strictly beat V2.
V2 remains the official submission.

### V3 Benchmark Results (run 2026-05-29)

| Instance | n | Timelimit | V2 Obj (same-day retest) | V3 Obj    | Verdict | Feasible? |
|----------|---|-----------|--------------------------|-----------|---------|-----------|
| small    | 50  | 60s  | 246.78       | 246.78       | TIE     | YES       |
| medium   | 100 | 120s | 3,978.22     | 3,978.22     | TIE     | YES       |
| large    | 250 | 120s | 10,999,349   | 10,999,349   | TIE     | YES       |

**Why not packaged:** Packaging rule requires strictly beating V2 on at least one medium/large
instance. V3 ties V2 on all three. Keeping V2 as official submission is the safest choice.

### V3 Changes (all in `myalgorithm.py`, all preserved for V4 development)

**V3-A — Instance Profiler**  
Computes `avg_slack`, `tight_frac` (fraction of blocks with slack < processing_time),
`n_orient_avg`, and `dom_weight` at algorithm entry. Printed to stdout for diagnostics.
When `tight_frac > 60%`, increases `p3_block_cap` by 25% and `lns_K_base` by 25% (generic guard,
not tuned to specific instances). Adds < 1ms overhead.

**V3-B — More Serial Orderings**  
Adds ERD (earliest release date = FIFO) and WEDD (workload-weighted EDD) to the T1a ordering
loop. Now tries 6 orderings instead of 4 for n > 80. Adds ~0.1s to the serial safety net.
Benefit: better serial fallback on instances where EDD is not the optimal ordering (e.g.,
instances with staggered release times).

**V3-C — Workload-Aware Bay Selection in `_run_serial_order`**  
When `w2 / (w1+w2+w3) > 0.02`, uses composite score `w1·tard + w2·Δo2 + w3·pref_pen` for
bay selection instead of pure tardiness + preference. Tracks cumulative workload per bay.
Does NOT activate for standard instances (`w2/w_sum ≈ 0.26%`). Designed for hidden instances
where balance contributes meaningfully to the objective.

**V3-D — Orientation Loop `break` Removal**  
In `_greedy_pass` hybrid serial completion, removed the unconditional `break` after the first
valid orientation per bay. Now tries all valid orientations and keeps the best (tardiness,
preference). For n=250 (n_orient_avg=2), functionally equivalent to V2 (all orientations give
the same serial entry time when the bay is empty → same tardiness → no update). Benefits
instances with many orientations where different shapes give meaningfully different entry times.

**V3-E — Serial LNS Repair Fallback**  
Added `_lns_repair_serial` function. Called in Phase 4 when `_lns_repair_balanced` returns None
(no concurrent feasible slot found). Places destroyed blocks serially (EDD order, each after
target bay's latest exit). Always feasible by construction. Prevents Phase 4 from stalling at
0 accepted moves on instances where concurrent repair consistently fails.

### Recommendation for V4

- V3-A through V3-E are the correct base for V4. Do not revert to V2's code.
- See `TODO_V3_TUNING.md` for specific items to test once training instances release.
- V4 packaging gates: same as V3 (must strictly beat V2 on at least one medium/large instance,
  no regression on any instance).

---

## Official Training Instances — Results Log

*(Fill in this table as training instances are released)*

| Instance | n_bays | n_blocks | w1 | w2 | w3 | avg_slack | tight_frac | n_orient_avg | Obj | o1 | o2 | o3 | Time | Notes |
|----------|--------|----------|----|----|----|-----------|------------|-------------|-----|----|----|-----|------|-------|
| (pending) | | | | | | | | | | | | | | |
