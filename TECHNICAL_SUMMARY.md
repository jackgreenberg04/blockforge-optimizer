# BlockForge Solver — Technical Summary
# LG CNS Optimization Grand Challenge 2026 | Team: One Man Runtime

---

## 1. Problem Definition

**Block Spatial Scheduling (BSS):** Assign each block to a bay and a time window such that:

- **Stage 1:** Every block fits within its assigned bay's spatial bounds.
- **Stage 2:** The crane path to place a block is unobstructed by other blocks that are concurrently present in the bay (no block lies between the crane entry and the new block's destination x-position during its entry window).
- **Stage 3:** Blocks placed concurrently in the same bay do not spatially overlap.
- **Stage 4:** Blocks released later than their assigned entry time are not placed early.

**Objective** (minimize):

```
f = w1·o1 + w2·o2 + w3·o3
```

| Term | Meaning |
|------|---------|
| `o1` | Total tardiness: sum of `max(0, exit_i - due_date_i)` over all blocks |
| `o2` | Load imbalance: max pairwise difference in normalized bay workloads |
| `o3` | Preference penalty: sum of `max_pref_i - pref[bay_i]` over all blocks |

**Standard test instance weights:** `w1=2667, w2=7, w3=20` → tardiness accounts for ~99% of the objective. Every second of avoidable tardiness costs ~2667 units.

---

## 2. Algorithm Architecture (V2)

### Entry Point

```python
algorithm(prob_info: dict, timelimit: float = 60) -> dict
```

Returns a `{"operations": [...]}` dict. Always returns a feasible solution even if all phases fail. Never exceeds `timelimit`.

### Safety Layer (always runs before optimization)

For `n ≤ 80`: calls `baseline_greedy.greedyalgorithm()` and stores the result as the guaranteed-feasible fallback.

For `n > 80`: runs a serial safety net — each block is assigned to its best bay and enters only after the bay is completely empty. Tries four block orderings (EDD, SPT, SLACK, WSPT in V2; six in V3) and keeps the best feasible result. Guaranteed Stage-2/3/4-feasible by construction (no concurrent blocks → no crane conflicts possible). Runs in `O(n log n)`, < 0.2s for any n.

Phase deadlines are computed **after** the safety net completes, so the improved solver always receives its full time budget.

### Phase 1 — Multi-start Greedy (35–45% of remaining budget)

For `n > 80` (the primary path for competition instances):

Uses `_fast_place_own`, a time-guarded greedy placer that runs multiple block orderings (EDD, SPT, SLACK, WSPT, PREF, LPT, and random shuffles). For each block in order, calls `_search_bay` across all bays and commits the best-scoring placement.

**Key innovation — T2b (rightmost-first candidate sort):** In greedy mode, `_candidates_enhanced` sorts candidate positions by x descending. Rightmost positions are tried first, meaning the crane's travel path to the new block is to the right of all currently-placed concurrent blocks. This eliminates Stage-2 violations that plagued V1 (where x-ascending sort caused the crane to sweep through existing blocks).

**Hybrid serial completion:** If Phase 1's time deadline fires before all blocks are placed, the remaining blocks are placed serially (entering after all existing bay blocks exit). This guarantees a complete feasible solution even when greedy partially times out. For `n=250`, the greedy typically places ~171/250 blocks concurrently before the deadline; the remaining ~79 are completed serially.

### Phase 2 — Orientation Sweep (0–5% of budget, skipped for n > 80)

For small instances only: tries rotating each block to a different orientation and commits if it improves the objective.

### Phase 3 — Relocation + Pair-Swap (35–42% of budget)

Iteratively applies two local-search moves:

- **Relocation sweep (`_reloc_sweep`):** For each of the top-K highest-marginal-cost blocks, calls `_search_all` to find its best placement across all bays (using `_search_bay` with the T2a serial-slot candidate). Accepts if `check_feasibility` confirms improvement.
- **Pair-swap sweep (`_swap_sweep`):** For pairs of high-cost blocks in different bays, swaps their bay assignments and accepts if it improves.
- **Serial relocation pass (`_serial_reloc_pass`, T1b):** For `n > 80`, also tries moving blocks serially (empty-bay entry) across bays, using `_rebuild_serial_bay` to propagate timing changes. Runs before the standard sweeps.

`p3_block_cap` limits how many blocks are considered per sweep (50 for `n=250`) to stay within the time budget.

### Phase 4 — Large Neighborhood Search / LNS (15–25% of budget)

Destroys K blocks and repairs:

- **Destroy strategy A:** Top-K/3 highest-cost blocks + random fill.
- **Destroy strategy B:** Proportional-to-cost sampling (diversity).
- **Destroy strategy C (n > 80):** Remove heavy blocks from the most overloaded bay.

Repair via `_lns_repair_balanced`: sorts destroyed blocks by descending workload, then for each, tries bays in order of increasing composite score `w2·Δo2 + w3·pref_pen`, calling `_search_bay` until a feasible placement is found. Accepts the repaired solution only if `_fast_obj` < current best (pre-filtering) AND `check_feasibility` confirms improvement.

### Final Safety Check

If `best_sol` is still infeasible after all phases (can happen on very tight instances), a final serial fallback re-schedules all blocks serially using EDD ordering. Always returns a feasible solution.

---

## 3. Key Technical Decisions

### Why rightmost-first (T2b) fixed V1

V1 used `_candidates_enhanced` with x-ascending sort (leftmost positions first). Placing a new block at `x=0` when existing concurrent blocks occupy `x=0..20` forces the crane to sweep through those blocks to reach `x=0` → Stage-2 violation. T2b places new blocks at the rightmost available position, behind all current concurrent blocks. Crane path is unobstructed → Stage-2 trivially satisfied for greedy placements.

### Why skip baseline for n > 80

`baseline_greedy._place_blocks` is `O(n³)` with no internal time guard. For `n=100` it runs ~91s; for `n=250` it would run ~1300s — far exceeding any time limit. The serial safety net (`O(n log n)`) replaces it for large instances.

### Why `_SKIP_BASELINE_N = 80`

Empirically, `baseline_greedy.greedyalgorithm()` completes within ~30s for `n ≤ 80` (within the 40% baseline budget for 60s timelimit). For `n > 80`, the fast greedy is strictly better.

### Candidate position generation

`_candidates_enhanced` generates corner positions (bottom-left of each placed block's right/top edge) plus origin. Capped to `cand_max_coords` unique x- and y-values to prevent `O(n²)` candidate explosion. In greedy mode, midpoint candidates are skipped (they cause crane path conflicts between existing concurrent blocks).

### Time guards

Every expensive loop checks `ok(deadline)` or `safe_rem() > 0.1` before each iteration. `SAFETY = 2.0s` is held back from the full timelimit as a wall-clock buffer. Phase deadlines are fractions of the remaining budget computed after the safety net.

---

## 4. Known Weaknesses of V2

### n=250 timing sensitivity
The greedy stops when `p1_end` fires, placing ~171/250 blocks concurrently. The exact count varies ±2 across runs depending on machine load, which changes the hybrid completion output and the Phase 3 local optimum. Reported n=250 results vary between ~10.8M and ~11.5M across runs. **Not a bug — inherent to time-bounded search.**

### Phase 4 LNS stalls on large n
For n=250, `_lns_repair_balanced` frequently returns None (no concurrent placement found for a destroyed block in the 4s LNS budget). This means Phase 4 runs 5 iterations and accepts 0 moves. The V3-E serial repair fallback addresses this but does not yet show strict improvement.

### Concurrent placement limited to ~70% of blocks
For n=250, ~79 blocks are placed serially (hybrid completion). Serial blocks always have tardiness ≥ concurrent tardiness (they enter later). With w1=2667, each serial block's tardiness dominates the objective.

### Phase 3 gets stuck in local optima
Standard `_reloc_sweep` and `_swap_sweep` are 2-opt moves. For n=250, after 15–16 relocations the sweeps converge. No 3-opt, no ejection chains, no time-window widening.

### No instance-adaptive strategy
V2 uses a fixed n-based tier table for phase budgets and candidate caps. The tier table was tuned to our three synthetic instances and may not be optimal for hidden instances with different geometric density, weight distributions, or scheduling tightness.

### Single random seed
`RANDOM_SEED = 42` is fixed. Different seeds might discover better LNS solutions; but changing it would affect reproducibility of benchmark results.

---

## 5. File Structure (V2 Submission ZIP)

```
blockforge_submission.zip
├── myalgorithm.py          ← Only file we write; all optimization logic here
├── baseline_greedy.py      ← DO NOT MODIFY (competition-provided)
└── utils.py                ← DO NOT MODIFY (competition-provided)
```

**Hard rules (never break):**
- `algorithm(prob_info, timelimit=60)` — exact signature
- No GPU, no internet, no external files, no imports beyond stdlib + utils + baseline_greedy
- Every loop checks time guard; never exceed timelimit
- Never return infeasible; always return best_sol or serial fallback

---

## 6. Objective Decomposition (Diagnostic)

When analyzing a result, look at `o1`, `o2`, `o3` separately:

| Component | What drives it | How to reduce |
|-----------|---------------|---------------|
| `o1` (tardiness) | Blocks placed late (serial completion) | Place more blocks concurrently; improve greedy speed |
| `o2` (imbalance) | Unequal workload across bays | Bay-selection scoring with w2 term; better LNS destroy (Strategy C) |
| `o3` (preference) | Blocks assigned to non-preferred bays | Higher w3 weight in `_score`; prefer-first bay ordering in `_search_all` |

For standard instances (w1=2667): o1 dominates. Target: o1 = 0 (all blocks on time). o2 and o3 are secondary.
