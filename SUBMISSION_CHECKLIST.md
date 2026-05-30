# BlockForge Solver — Submission Checklist
# LG CNS Optimization Grand Challenge 2026

Run through this checklist IN ORDER before submitting any ZIP. Do not skip steps.
Do not submit if any step fails. Restore V2 and investigate.

---

## Part A — ZIP Contents Verification

- [ ] **A1. ZIP contains exactly three files at root level:**
  ```
  blockforge_submission.zip
  ├── myalgorithm.py
  ├── baseline_greedy.py
  └── utils.py
  ```
  Check: `unzip -l blockforge_submission.zip`  
  Fail if: any subdirectory, any `.pyc`, any `.json`, any extra file.

- [ ] **A2. `myalgorithm.py` is at ZIP root (not in a subfolder):**
  ```bash
  unzip -l blockforge_submission.zip | grep myalgorithm
  # Must show: myalgorithm.py  (not src/myalgorithm.py or similar)
  ```

- [ ] **A3. `baseline_greedy.py` and `utils.py` are unmodified:**
  ```bash
  shasum -a 256 baseline_greedy.py utils.py
  # Compare against known-good SHA (run this on the original competition-provided files)
  ```

- [ ] **A4. No `.pyc` or `__pycache__` in the ZIP:**
  ```bash
  unzip -l blockforge_submission.zip | grep -E "\.pyc|__pycache__"
  # Must return no output
  ```

---

## Part B — Code Safety Checks

- [ ] **B1. Function signature is exactly correct (no change allowed):**
  ```bash
  grep "^def algorithm" myalgorithm.py
  # Must print: def algorithm(prob_info: dict, timelimit: float = 60) -> dict:
  ```

- [ ] **B2. No debug code executes on import:**
  ```bash
  python3.11 -c "import sys; sys.path.insert(0,'.'); import myalgorithm; print('import OK')"
  # Must print 'import OK' with no errors or stray output
  ```

- [ ] **B3. No internet calls, GPU calls, or external file reads:**
  ```bash
  grep -n "urllib\|requests\|http\|cuda\|open(" myalgorithm.py
  # Inspect any matches; all open() calls must be inside algorithm() or clearly safe
  ```

- [ ] **B4. Only allowed imports (stdlib + utils + baseline_greedy):**
  ```bash
  grep "^import\|^from" myalgorithm.py | grep -v "^# "
  # Allowed: math, random, time, utils, baseline_greedy (and their submodules)
  # Any other top-level import is a disqualification risk
  ```

- [ ] **B5. Time guard present on every phase loop:**
  ```bash
  grep -c "ok(p[1234]_end)\|safe_rem()" myalgorithm.py
  # Must be > 10 (many guards); zero means missing guards
  ```

---

## Part C — Correctness Tests (run from extracted ZIP)

```bash
mkdir -p /tmp/final_check && rm -rf /tmp/final_check/*
cp blockforge_submission.zip /tmp/final_check/
cd /tmp/final_check && unzip -q blockforge_submission.zip
```

- [ ] **C1. Smoke test (n=10, timelimit=20s):**
  ```bash
  python3.11 -c "
  import json,time,sys; sys.path.insert(0,'.')
  prob=json.load(open('/Users/jackgreenberg04/Desktop/LG CS Hackathon/example_B2_b10.json'))
  t0=time.time(); import myalgorithm; sol=myalgorithm.algorithm(prob,timelimit=20)
  elapsed=time.time()-t0
  sys.path.insert(0,'/Users/jackgreenberg04/Desktop/LG CS Hackathon')
  from utils import check_feasibility; res=check_feasibility(prob,sol)
  assert res['feasible'], f'FAIL infeasible'
  assert elapsed < 20, f'FAIL time {elapsed:.1f}s'
  print(f'C1 PASS: obj={res[\"objective\"]:.2f}  time={elapsed:.1f}s')
  " 2>&1 | grep -E "^C1|^FAIL|Error|Traceback"
  ```

- [ ] **C2. n=50 benchmark (timelimit=60s, must be ≤ 246.78):**
  ```bash
  python3.11 -c "
  import json,time,sys; sys.path.insert(0,'.')
  prob=json.load(open('/Users/jackgreenberg04/Desktop/LG CS Hackathon/synth_b50.json'))
  t0=time.time(); import myalgorithm; sol=myalgorithm.algorithm(prob,timelimit=60)
  elapsed=time.time()-t0
  sys.path.insert(0,'/Users/jackgreenberg04/Desktop/LG CS Hackathon')
  from utils import check_feasibility; res=check_feasibility(prob,sol)
  assert res['feasible'], 'FAIL infeasible'
  assert elapsed < 62, f'FAIL time {elapsed:.1f}s'
  assert res['objective'] <= 246.79, f'FAIL regression obj={res[\"objective\"]:.2f}'
  print(f'C2 PASS: obj={res[\"objective\"]:.2f}  time={elapsed:.1f}s')
  " 2>&1 | grep -E "^C2|^FAIL|Error|Traceback"
  ```

- [ ] **C3. n=100 benchmark (timelimit=120s, must be ≤ 3,978):**
  ```bash
  python3.11 -c "
  import json,time,sys; sys.path.insert(0,'.')
  prob=json.load(open('/Users/jackgreenberg04/Desktop/LG CS Hackathon/synth_b100.json'))
  t0=time.time(); import myalgorithm; sol=myalgorithm.algorithm(prob,timelimit=120)
  elapsed=time.time()-t0
  sys.path.insert(0,'/Users/jackgreenberg04/Desktop/LG CS Hackathon')
  from utils import check_feasibility; res=check_feasibility(prob,sol)
  assert res['feasible'], 'FAIL infeasible'
  assert elapsed < 122, f'FAIL time {elapsed:.1f}s'
  assert res['objective'] <= 4000, f'FAIL regression obj={res[\"objective\"]:.2f}'
  print(f'C3 PASS: obj={res[\"objective\"]:.2f}  time={elapsed:.1f}s')
  " 2>&1 | grep -E "^C3|^FAIL|Error|Traceback"
  ```

- [ ] **C4. n=250 benchmark (timelimit=120s, must be ≤ 12,000,000):**
  ```bash
  python3.11 -c "
  import json,time,sys; sys.path.insert(0,'.')
  prob=json.load(open('/Users/jackgreenberg04/Desktop/LG CS Hackathon/synth_b250.json'))
  t0=time.time(); import myalgorithm; sol=myalgorithm.algorithm(prob,timelimit=120)
  elapsed=time.time()-t0
  sys.path.insert(0,'/Users/jackgreenberg04/Desktop/LG CS Hackathon')
  from utils import check_feasibility; res=check_feasibility(prob,sol)
  assert res['feasible'], 'FAIL infeasible'
  assert elapsed < 122, f'FAIL time {elapsed:.1f}s'
  assert res['objective'] <= 12_000_000, f'FAIL regression obj={res[\"objective\"]:.2f}'
  print(f'C4 PASS: obj={res[\"objective\"]:.2f}  time={elapsed:.1f}s')
  " 2>&1 | grep -E "^C4|^FAIL|Error|Traceback"
  ```

```bash
# Return to project root after C tests
cd "/Users/jackgreenberg04/Desktop/LG CS Hackathon"
```

---

## Part D — Backup Integrity

- [ ] **D1. Protected V2 backup is intact:**
  ```bash
  shasum -a 256 "/Users/jackgreenberg04/Desktop/Safety Folder/blockforge_submission_v2_score_improved.zip"
  # Must be: 94060c965137f08652538a72a1728ca6719763a57b297918ed21156637cb332d
  ```

- [ ] **D2. Protected V1 backup is intact:**
  ```bash
  shasum -a 256 "/Users/jackgreenberg04/Desktop/Safety Folder/blockforge_submission_v1_safe.zip"
  # Must be: 3cd6144ece0fbb100de9b012785f4f4f3fe2ae1d83e914b20606302ab377c0da
  ```

- [ ] **D3. New version safe backup saved before overwriting official submission:**
  ```bash
  ls -lh "/Users/jackgreenberg04/Desktop/Safety Folder/"
  # Must see a new file named blockforge_submission_vN_score_improved.zip
  ```

---

## Part E — Pre-Send Final Review

- [ ] **E1. Submission file is the correct, tested ZIP:**
  ```bash
  shasum -a 256 blockforge_submission.zip
  # Record this hash in VERSION_NOTES.md
  ```

- [ ] **E2. VERSION_NOTES.md is updated with:**
  - New version number and status
  - Test results table (n=50, n=100, n=250) with objectives and times
  - SHA-256 of submitted ZIP
  - List of changes from previous version

- [ ] **E3. Email / upload checklist (fill in from official competition instructions):**
  - [ ] Correct ZIP filename as required by competition rules
  - [ ] Subject line format: _________________
  - [ ] Recipient address: _________________
  - [ ] Deadline: _________________
  - [ ] Required attachments (ZIP only, or also source + report?): _________________
  - [ ] Team name in email: One Man Runtime
  - [ ] Any required metadata in email body: _________________

- [ ] **E4. Sent confirmation received / upload confirmation saved.**

---

## Quick Pass/Fail Summary

```
A1 ✓  ZIP contents correct
A2 ✓  myalgorithm.py at root
A3 ✓  baseline/utils unmodified
A4 ✓  no .pyc files
B1 ✓  function signature correct
B2 ✓  no debug output on import
B3 ✓  no forbidden calls
B4 ✓  allowed imports only
B5 ✓  time guards present
C1 ✓  n=10  feasible  < 20s
C2 ✓  n=50  obj ≤ 246.78  < 62s
C3 ✓  n=100 obj ≤ 4000    < 122s
C4 ✓  n=250 obj ≤ 12M     < 122s
D1 ✓  V2 backup SHA intact
D2 ✓  V1 backup SHA intact
D3 ✓  new backup saved
E1 ✓  SHA recorded
E2 ✓  VERSION_NOTES updated
E3 ✓  email requirements confirmed
E4 ✓  submission confirmed
```

All 21 checks must pass before submitting.
