# BlockForge Solver — Testing Runbook
# LG CNS Optimization Grand Challenge 2026

Use this document whenever you receive a new instance (training or official) to test,
compare against V2, and decide whether to package an updated submission.

---

## 0. Prerequisites

### Python environment
```bash
# Verify Python 3.11 (required — baseline_greedy.py uses `int | None` syntax)
python3.11 --version

# Verify shapely is installed for python3.11
python3.11 -c "import shapely; print('shapely OK')"

# If shapely is missing:
pip3.11 install shapely
```

### Working directory
All commands below assume you are in the project root:
```bash
cd "/Users/jackgreenberg04/Desktop/LG CS Hackathon"
```

### Files that must be present
```
myalgorithm.py          ← V3 working code (frozen during code freeze)
baseline_greedy.py      ← DO NOT MODIFY
utils.py                ← DO NOT MODIFY
blockforge_submission.zip   ← V2 official submission
example_B2_b10.json    ← smoke-test instance (n=10)
synth_b50.json          ← benchmark (n=50,  60s)
synth_b100.json         ← benchmark (n=100, 120s)
synth_b250.json         ← benchmark (n=250, 120s)
```

---

## 1. Smoke Test (always run first — < 30s)

Run on the tiny instance to confirm the file imports and returns a feasible solution:

```bash
python3.11 -c "
import json, time, sys
with open('example_B2_b10.json') as f:
    prob = json.load(f)
t0 = time.time()
import myalgorithm
sol = myalgorithm.algorithm(prob, timelimit=20)
elapsed = time.time() - t0
from utils import check_feasibility
res = check_feasibility(prob, sol)
print()
print('=== SMOKE TEST ===')
print(f'  feasible : {res[\"feasible\"]}')
print(f'  objective: {res[\"objective\"]:.2f}')
print(f'  o1={res[\"obj1\"]:.2f}  o2={res[\"obj2\"]:.2f}  o3={res[\"obj3\"]:.2f}')
print(f'  time     : {elapsed:.1f}s  (limit: 20s)')
print()
assert res['feasible'], 'FAIL: infeasible solution'
assert elapsed < 20,    'FAIL: exceeded timelimit'
print('SMOKE TEST PASSED')
" 2>&1 | grep -v '^\[Greedy\]'
```

**Expected:** `feasible=True`, any positive objective, time < 20s.

---

## 2. Running a New Official Instance

### 2a. Single instance test

Replace `PATH_TO_INSTANCE.json` and `TIMELIMIT_SECONDS` as given by the competition:

```bash
python3.11 -c "
import json, time
INSTANCE = 'PATH_TO_INSTANCE.json'
TIMELIMIT = TIMELIMIT_SECONDS

with open(INSTANCE) as f:
    prob = json.load(f)

n_bays   = len(prob['bays'])
n_blocks = len(prob['blocks'])
w = prob.get('weights', {})
print(f'Instance: {prob.get(\"name\",\"?\")}  n_bays={n_bays}  n_blocks={n_blocks}')
print(f'Weights: w1={w.get(\"w1\")}  w2={w.get(\"w2\")}  w3={w.get(\"w3\")}')
print()

t0 = time.time()
import myalgorithm
sol = myalgorithm.algorithm(prob, timelimit=TIMELIMIT)
elapsed = time.time() - t0

from utils import check_feasibility
res = check_feasibility(prob, sol)
print()
print('=== RESULT ===')
print(f'  feasible : {res[\"feasible\"]}')
print(f'  objective: {res[\"objective\"]:.2f}')
print(f'  o1={res[\"obj1\"]:.2f}  o2={res[\"obj2\"]:.2f}  o3={res[\"obj3\"]:.2f}')
print(f'  time     : {elapsed:.1f}s  (limit: {TIMELIMIT}s)')
" 2>&1
```

### 2b. What to record for each new instance

For every official training or hidden instance, record ALL of the following:

| Metric | Where to find it | Notes |
|--------|-----------------|-------|
| Instance name/ID | `prob.get('name')` | e.g., `training_B3_n500` |
| n_bays | `len(prob['bays'])` | How many bays |
| n_blocks | `len(prob['blocks'])` | Problem scale |
| w1, w2, w3 | `prob['weights']` | Objective weights |
| tard_frac | `w1/(w1+w2+w3)` | % of obj from tardiness |
| avg_slack | Printed by V3 profiler (V3-A) | Scheduling tightness |
| tight_frac | Printed by V3 profiler | % of blocks with slack < proc |
| n_orient_avg | Printed by V3 profiler | Average orientations per block |
| feasible? | `res['feasible']` | Must be True |
| objective | `res['objective']` | Lower is better |
| o1 (tardiness) | `res['obj1']` | |
| o2 (imbalance) | `res['obj2']` | |
| o3 (preference) | `res['obj3']` | |
| wall time (s) | `elapsed` | Must be < timelimit |
| greedy blocks placed | Printed: `partial X/N` | How many placed concurrently |
| Phase 3 relocations | Printed: `reloc=N` | Phase 3 effectiveness |
| Phase 4 accepted | Printed: `accepted=N` | LNS effectiveness |

Log this in a new section of VERSION_NOTES.md.

---

## 3. Benchmark Tests (V2 baseline validation)

Run the three standard benchmarks to confirm the working myalgorithm.py is not worse than V2:

```bash
# n=50 — 60s timelimit
python3.11 -c "
import json, time
with open('synth_b50.json') as f: prob = json.load(f)
t0 = time.time()
import myalgorithm; sol = myalgorithm.algorithm(prob, timelimit=60)
elapsed = time.time()-t0
from utils import check_feasibility; res = check_feasibility(prob, sol)
print(f'n=50:  feasible={res[\"feasible\"]}  obj={res[\"objective\"]:.2f}  time={elapsed:.1f}s')
print(f'       V2 baseline: 246.78  |  Delta: {res[\"objective\"]-246.78:+.2f}')
" 2>&1 | grep -E "^n=50|^     "
```

```bash
# n=100 — 120s timelimit
python3.11 -c "
import json, time
with open('synth_b100.json') as f: prob = json.load(f)
t0 = time.time()
import myalgorithm; sol = myalgorithm.algorithm(prob, timelimit=120)
elapsed = time.time()-t0
from utils import check_feasibility; res = check_feasibility(prob, sol)
print(f'n=100: feasible={res[\"feasible\"]}  obj={res[\"objective\"]:.2f}  time={elapsed:.1f}s')
print(f'       V2 baseline: 3978    |  Delta: {res[\"objective\"]-3978:+.2f}')
" 2>&1 | grep -E "^n=100|^     "
```

```bash
# n=250 — 120s timelimit
python3.11 -c "
import json, time
with open('synth_b250.json') as f: prob = json.load(f)
t0 = time.time()
import myalgorithm; sol = myalgorithm.algorithm(prob, timelimit=120)
elapsed = time.time()-t0
from utils import check_feasibility; res = check_feasibility(prob, sol)
print(f'n=250: feasible={res[\"feasible\"]}  obj={res[\"objective\"]:.2f}  time={elapsed:.1f}s')
print(f'       V2 baseline: ~11,000,000  (timing-variable)')
" 2>&1 | grep -E "^n=250|^     "
```

**Pass criteria:**
- `feasible=True` on all three
- n=50: obj ≤ 246.78
- n=100: obj ≤ 3,978
- n=250: obj ≤ 12,000,000 (note: 10.8M–11.5M is normal variance; flag if > 12M)
- time ≤ timelimit on all three

---

## 4. Testing from the Submission ZIP (pre-submission check)

Always run the final test from the actual ZIP file, not from the working directory.
This catches missing imports, path issues, or accidentally committed debug code.

```bash
# Step 1: Extract the submission ZIP to a clean temp directory
mkdir -p /tmp/zip_test && rm -rf /tmp/zip_test/*
cp blockforge_submission.zip /tmp/zip_test/
cd /tmp/zip_test && unzip -o blockforge_submission.zip > /dev/null

# Step 2: Run smoke test from inside the extracted directory
cd /tmp/zip_test && python3.11 -c "
import json, time, sys
sys.path.insert(0, '.')
with open('/Users/jackgreenberg04/Desktop/LG CS Hackathon/example_B2_b10.json') as f:
    prob = json.load(f)
t0 = time.time()
import myalgorithm
sol = myalgorithm.algorithm(prob, timelimit=20)
elapsed = time.time() - t0
sys.path.insert(0, '/Users/jackgreenberg04/Desktop/LG CS Hackathon')
from utils import check_feasibility
res = check_feasibility(prob, sol)
print(f'ZIP smoke: feasible={res[\"feasible\"]}  obj={res[\"objective\"]:.2f}  time={elapsed:.1f}s')
assert res['feasible']
assert elapsed < 20
print('ZIP SMOKE TEST PASSED')
" 2>&1 | grep -v '^\[Greedy\]'

# Step 3: Return to project root
cd "/Users/jackgreenberg04/Desktop/LG CS Hackathon"
```

---

## 5. Comparing Two Versions

To compare a new version against V2, run both on the same instance back-to-back:

```bash
# Test current working myalgorithm.py (new version)
python3.11 -c "
import json,time; prob=json.load(open('synth_b250.json'))
t0=time.time()
import myalgorithm; sol=myalgorithm.algorithm(prob,timelimit=120)
elapsed=time.time()-t0
from utils import check_feasibility; res=check_feasibility(prob,sol)
print(f'NEW: feasible={res[\"feasible\"]}  obj={res[\"objective\"]:.2f}  time={elapsed:.1f}s')
" 2>&1 | grep "^NEW:"

# Test V2 from its zip
mkdir -p /tmp/v2_cmp && cd /tmp/v2_cmp
cp "/Users/jackgreenberg04/Desktop/LG CS Hackathon/blockforge_submission.zip" .
unzip -o blockforge_submission.zip > /dev/null
python3.11 -c "
import json,time,sys; sys.path.insert(0,'.')
prob=json.load(open('/Users/jackgreenberg04/Desktop/LG CS Hackathon/synth_b250.json'))
t0=time.time()
import myalgorithm; sol=myalgorithm.algorithm(prob,timelimit=120)
elapsed=time.time()-t0
sys.path.insert(0,'/Users/jackgreenberg04/Desktop/LG CS Hackathon')
from utils import check_feasibility; res=check_feasibility(prob,sol)
print(f'V2:  feasible={res[\"feasible\"]}  obj={res[\"objective\"]:.2f}  time={elapsed:.1f}s')
" 2>&1 | grep "^V2:"
cd "/Users/jackgreenberg04/Desktop/LG CS Hackathon"
```

**Interpretation:**
- n=50 / n=100: results are deterministic; even a 1-unit improvement is real.
- n=250: results vary ±10% across runs due to timing. Run **3 times each** and compare medians.
- Declare improvement only if median(new) < median(V2) AND min(new) ≤ min(V2).

---

## 6. Packaging a New Submission

Only do this after passing ALL tests in SUBMISSION_CHECKLIST.md.

```bash
# Step 1: Verify you are in the project root with the correct working file
cd "/Users/jackgreenberg04/Desktop/LG CS Hackathon"
ls myalgorithm.py baseline_greedy.py utils.py

# Step 2: Create the ZIP (myalgorithm.py MUST be at root, not in a subdirectory)
zip blockforge_submission_CANDIDATE.zip myalgorithm.py baseline_greedy.py utils.py

# Step 3: SHA-check the candidate against the current best
shasum -a 256 blockforge_submission_CANDIDATE.zip blockforge_submission.zip

# Step 4: Run smoke test from the CANDIDATE zip (see Section 4 above)
# ...must pass...

# Step 5: Only if all tests pass — overwrite official submission
cp blockforge_submission.zip "~/Desktop/Safety Folder/blockforge_submission_PREV_BACKUP.zip"
mv blockforge_submission_CANDIDATE.zip blockforge_submission.zip

# Step 6: Save a dated safe backup (use the version tag, not a date)
cp blockforge_submission.zip "/Users/jackgreenberg04/Desktop/Safety Folder/blockforge_submission_vN_score_improved.zip"

# Step 7: SHA-verify the backup matches the submission
shasum -a 256 blockforge_submission.zip \
       "/Users/jackgreenberg04/Desktop/Safety Folder/blockforge_submission_vN_score_improved.zip"
# Both hashes must be identical.
```

---

## 7. Emergency: Restore a Protected Backup

If the working submission is corrupted or shows regression:

```bash
# Restore V2
cp "/Users/jackgreenberg04/Desktop/Safety Folder/blockforge_submission_v2_score_improved.zip" \
   "/Users/jackgreenberg04/Desktop/LG CS Hackathon/blockforge_submission.zip"

# Verify SHA
shasum -a 256 "/Users/jackgreenberg04/Desktop/LG CS Hackathon/blockforge_submission.zip"
# Expected: 94060c965137f08652538a72a1728ca6719763a57b297918ed21156637cb332d

# Restore V1 (last resort)
cp "/Users/jackgreenberg04/Desktop/Safety Folder/blockforge_submission_v1_safe.zip" \
   "/Users/jackgreenberg04/Desktop/LG CS Hackathon/blockforge_submission.zip"

# Expected V1 SHA: 3cd6144ece0fbb100de9b012785f4f4f3fe2ae1d83e914b20606302ab377c0da
```

**NEVER overwrite the files in the Safety Folder. They are append-only.**
