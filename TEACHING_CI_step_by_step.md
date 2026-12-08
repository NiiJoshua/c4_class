# Teaching CI with `c4_demo`: Break It, Watch It, Fix It

**Repo:** `https://github.com/NiiJoshua/c4_demo`
**Time:** about 60–75 minutes in class, 20 minutes to rehearse the night before
**What students should be able to say at the end:**
> "CI is a robot that checks every change the same way, every time. Lint checks how the code
> *reads*, tests check what the code *does*, and the data gate checks what the data *contains*.
> A gate means a red check stops the change from reaching `main`."

---

## Part 0: Why CI was red (read this first)

### What happened

The first push ran two workflows:

| Workflow | Result | Why |
|---|---|---|
| **CD** | ✅ green | It only runs `pytest`, and all 10 tests pass. |
| **CI** | ❌ red | The **`lint`** job failed at the **"Ruff lint"** step. Because of `needs:`, `unit-tests` and `integration` were **skipped**. |

Ruff reported **15 errors**, none of them bugs. Examples:

```
I001   Import block is un-sorted or un-formatted     (src/etl/extract.py, load.py, ...)
RUF046 Value being cast to `int` is already an integer   (int(len(df)) in validate.py)
RUF059 Unpacked variable `rejects` is never used      (pipeline.py)
```

### The root cause: an unpinned tool

`requirements.txt` said `ruff>=0.6`, so GitHub installed **the newest Ruff that day**.
The project didn't say *which rules* to check either, so Ruff used its **default rule set**.
Newer Ruff releases have stricter defaults (they now include import sorting `I` and Ruff's own `RUF` rules).

So **the code didn't change, the tool did.**

| Ruff version | Same code | Result |
|---|---|---|
| 0.6.9 (when the demo was written) | unchanged | ✅ All checks passed |
| 0.17.6 (what CI installed) | unchanged | ❌ 15 errors |

> 💡 **This is a great story to tell the class.** "Our CI broke overnight and nobody touched
> the code. Why?" Answer: *unpinned dependencies*. That's exactly why CI pipelines pin versions.

### The fix (already applied in this folder, not yet committed)

1. **`pyproject.toml`**: the rules are now listed explicitly:
   ```toml
   [tool.ruff.lint]
   select = ["E4", "E7", "E9", "F"]
   ```
2. **`requirements.txt`**: Ruff is pinned to one version:
   ```
   ruff==0.17.6
   ```

All the checks pass locally: lint ✅, 10/10 tests ✅, data gate ✅. Push the fix:

```powershell
cd "C:\Users\user\Documents\amalitech\Training center\Rwanda\technical lessons\module_10\c4_demo"
git add pyproject.toml requirements.txt TEACHING_CI_step_by_step.md
git commit -m "Pin Ruff and its rule set so lint is reproducible"
git push
```

Open **Actions** and you should see **CI green: lint → unit-tests (3.11, 3.12) → integration**.

> Alternative fix, also worth showing: keep the stricter rules and let Ruff fix the code with
> `ruff check . --fix`. That fixes 12 of the 15 errors. The other 3 (`RUF059`) need a human
> to rename `rejects` → `_rejects`. Either way, the lesson is the same: **decide your rules on purpose.**

---

## Part 1: Explain the ideas (10 min, no code yet)

### 1.1 What is "lint"?

Start with the dryer. 🧺
> "When you take clothes out of a tumble dryer, there's a little screen full of **lint**: fluff,
> threads, bits that shouldn't be there. Your clothes still *work* with lint on them, but it's messy,
> and sometimes there's a coin or a pen in there that would wreck the machine."

A **linter** is the lint screen for code. It **reads** your code *without running it* and picks
out the fluff:

| What it catches | Example | Is it a bug? |
|---|---|---|
| Imported something you never use | `import os` (unused) | Mess, not a crash |
| Variable that doesn't exist (typo) | `return outt` instead of `return out` | **Real bug**: it would crash at runtime |
| Syntax errors | missing `:` or bracket | **Real bug**: won't even start |
| Style rules | line too long, imports out of order | Readability |

**Analogy two: the spell-checker.** Word underlines a misspelling before you print the letter.
A linter underlines problems before you run the code.

**Ruff** is the linter we use. It's very fast (written in Rust), and each rule has a code:
- `F401`: imported but unused
- `F821`: undefined name (typo)
- `E9xx`: syntax errors

### 1.2 What is a "test"?

A linter checks how code **looks**. A test checks what code **does**.
> "Lint is checking that the recipe is written properly. A test is actually cooking the dish
> and tasting it."

Example from this repo, `tests/test_transform.py`:
```python
assert row["email"] == "a@b.com"   # " A@B.COM " must become "a@b.com"
```

### 1.3 What is a "data-quality gate"?

Data engineers have a third kind of check: is the **data** OK?
`src/etl/validate.py` is a *data contract*: valid email, a country in `{GH, RW, SN, NG, CI}`,
an integer `customer_id`, and a real date. In CI we run the pipeline with `--fail-on-reject`:
**if a single row breaks the contract, the build goes red.**

### 1.4 What is CI, and what is a "gate"?

**CI (Continuous Integration)** is a robot that runs all those checks on *every push*, the same way,
on a clean machine, so "it works on my laptop" stops being an excuse.

A **gate** is a check that **blocks** progress when it's red. Draw this on the board:

```
 push ──► [ lint ] ──► [ unit-tests 3.11 ] ──► [ integration + data gate ] ──► ✅ allowed into main
              │         [ unit-tests 3.12 ]
              ▼                 ▼                        ▼
           ❌ stop            ❌ stop                   ❌ stop
```

Airport security analogy ✈️:
- **Lint** = the check-in desk ("is your ticket filled in properly?"). Fast and cheap, so it goes first.
- **Unit tests** = the bag scanner ("does anything inside behave dangerously?")
- **Integration + data gate** = the final boarding check ("is the whole passenger + bag + ticket valid together?")
- If you fail check-in, you **never reach** the scanner. In the YAML that's `needs: lint`.

Point at `.github/workflows/ci.yml` and show the `needs:` lines.

---

## Part 2: Run CI on your own laptop first (5 min)

> "The robot only runs commands. You can run the same commands yourself before you push."

```powershell
cd "C:\Users\user\Documents\amalitech\Training center\Rwanda\technical lessons\module_10\c4_demo"
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt

ruff check .                          # Stage 1: lint
pytest -m "not integration"           # Stage 2: fast unit tests
pytest                                # Stage 3a: full suite
python -m src.etl.pipeline --input data/raw/customers_raw.csv --output data/out/customers_clean.csv --fail-on-reject   # Stage 3b: data gate
```

Expected: `All checks passed!`, `8 passed, 2 deselected`, `10 passed`, `rows_rejected: 0`.

---

## Part 3: Turn on the gate (branch protection) ⛔ GO TO GITHUB

> **Do this only after Part 0's green CI run.** GitHub only lets you pick status checks that have
> run in the last 7 days.

Right now anyone can push straight to `main`. Let's make CI a **real gate**.

1. Repo → **Settings** → **Branches** → **Add classic branch protection rule**
2. **Branch name pattern:** `main`
3. ✅ **Require a pull request before merging**
   - Set **Required approvals** to **0** (you're working alone, so you can't approve your own PR)
4. ✅ **Require status checks to pass before merging**
   - In the search box, add each of these:
     `lint`, `unit-tests (3.11)`, `unit-tests (3.12)`, `integration`
5. ✅ **Do not allow bypassing the above settings** (otherwise you, as admin, get an override button)
6. **Create**

Now the rule is: **nothing reaches `main` unless all four checks are green.**

Quick proof for the class: try a direct push to `main`:
```powershell
git commit --allow-empty -m "sneaky direct push"
git push
```
GitHub rejects it (`protected branch` / `Changes must be made through a pull request`).
Clean up with `git reset --hard origin/main`.

---

## Part 4: Break it on purpose 💥 (the fun part)

Each break uses the same loop. Learn it once:

```powershell
git switch main
git pull
git switch -c break/<name>          # 1. new branch
# ... make the change ...
git add .
git commit -m "<message>"
git push -u origin break/<name>     # 2. push the branch
```
3. ⛔ On GitHub, click **Compare & pull request** → **Create pull request**.
4. Watch the checks on the PR page. **Ask the class to predict which stage goes red before you scroll.**
5. Reset afterwards: **Close pull request** (don't merge), then
   ```powershell
   git switch main
   git branch -D break/<name>
   ```

---

### 💥 Break 1: Lint fails (the fastest gate)

**Change:** in `src/etl/transform.py`, add an import that's never used:

```python
from __future__ import annotations
import os              # <-- ADD THIS LINE
import pandas as pd
```

Branch name: `break/lint`. Commit message: `"add unused import"`.

**Predict → Result:**

| Stage | Result |
|---|---|
| lint | ❌ `F401 [*] 'os' imported but unused` (`src/etl/transform.py:7:8`) |
| unit-tests (3.11/3.12) | ⏭️ skipped |
| integration | ⏭️ skipped |
| **Merge button** | 🔒 **blocked** ("Required statuses must pass before merging") |

**Talking point:** "The code would actually *run* fine. But CI refuses messy code, and it found
that in about 10 seconds, so we didn't waste minutes running tests."

**Bonus (lint catching a real bug):** instead, change the *last* line of `transform()` from
`return out` to `return outt`. Ruff reports `F821 Undefined name 'outt'`. That's a crash
caught **without running a single line of code**.

**Show the fix locally:**
```powershell
ruff check .          # see the error
ruff check . --fix    # Ruff removes the unused import for you
```

---

### 💥 Break 2: Lint passes, a unit test fails

**Change:** in `src/etl/transform.py`, stop lower-casing emails:

```python
# before
out["email"] = out["email"].str.strip().str.lower()
# after
out["email"] = out["email"].str.strip()
```

Branch name: `break/test`. Commit message: `"stop lowercasing emails"`.

**Predict → Result:**

| Stage | Result |
|---|---|
| lint | ✅ (the code is perfectly tidy) |
| unit-tests (3.11) | ❌ `FAILED tests/test_transform.py::test_transform_normalises_email_and_country` |
| unit-tests (3.12) | ❌ same (both run because of `fail-fast: false`) |
| integration | ⏭️ skipped |
| **Merge button** | 🔒 blocked |

**Talking point:** "Lint can't know that emails *should* be lower-case. That's a business rule,
so only a **test** catches it. This is why we need both." Open the failed job log and show the
`assert` line with the actual value vs. the expected value.

---

### 💥 Break 3: Code and tests pass, but the DATA is bad

**Change:** add a customer from a country that isn't in the contract. At the end of
`data/raw/customers_raw.csv`, add:

```
1011,john.smith@example.com,US,2025-06-15
```

Branch name: `break/data`. Commit message: `"add US customer"`.

**Predict → Result:** *(most students get this wrong, which is the point)*

| Stage | Result |
|---|---|
| lint | ✅ |
| unit-tests (3.11/3.12) | ✅ (they don't read this file) |
| integration → "Full test suite" step | ✅ 10 passed |
| integration → **"Data-quality gate"** step | ❌ `rows_rejected: 1` / `::error::Validation found rejected rows and --fail-on-reject is set.` |
| Upload artifact | ⏭️ skipped |
| **Merge button** | 🔒 blocked |

**Talking point:** "The code is perfect and the tests are green, but we were about to ship bad
data downstream. For a data engineer, **data is part of the release**, so it gets its own gate."
Open `src/etl/validate.py` and point at `ALLOWED_COUNTRIES`.

**Discussion question:** "What if the business *really* expanded to the US?" → You change the
contract (`ALLOWED_COUNTRIES`), add a test for it, and the PR goes green. The gate doesn't say
"no forever". It says "not without a deliberate decision."

---

### 💥 Break 4: The "aha" moment (why the gate matters)

Do this **before** Part 3 (branch protection), or temporarily disable the rule.

Push Break 3 (bad data) **straight to `main`**, with no PR.

**Result:** CI ❌ goes red… but **CD ✅ deploys anyway!**

Why? CI and CD are **separate workflows that start at the same time**. CD's own `test-gate`
only runs `pytest`, which passes. Nothing makes CD wait for CI.

**Talking point:** "A red X on its own is just a warning light. Without branch protection,
nothing actually stops bad code reaching `main` and being deployed. **Branch protection is what
turns a warning light into a locked door.**" That's the difference between *manual/ad-hoc* and
*automated gating*, one of the module's focus areas.

You saw this already in Part 0: CI was red and CD was green on the same push.

Revert afterwards:
```powershell
git revert HEAD --no-edit
git push
```

---

### 💥 Break 5 (optional): The happy path, merge → deploy

Make a harmless change on a branch (for example, bump `VERSION` from `1.0.0` to `1.1.0`), open
a PR, wait for 4 green checks, and click **Merge**. Now watch the **CD** workflow run on `main` →
`deploy` job → `Version: v1.1.0`.

---

## Part 5: Wrap-up questions for students

1. Why does lint run **before** tests? *(It's the fastest and cheapest, so fail fast.)*
2. Lint was green but a test was red. Give an example. *(Break 2: business rule.)*
3. Everything code-related was green but the build was red. Why? *(Break 3: the data gate.)*
4. Our CI broke even though nobody changed the code. Why, and how did we stop it happening again? *(Part 0: unpinned Ruff.)*
5. CI was red but CD deployed anyway. What was missing? *(Break 4: branch protection.)*

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| Can't find `lint` / `unit-tests (3.11)` in the status-check search box | They must have run in the last 7 days. Push the Part 0 fix first, wait for green, then try again. |
| PR says "Merge without waiting for requirements to be met (bypass rules)" | You're an admin and "Do not allow bypassing" isn't ticked. Tick it in the branch rule. |
| `git push` to main is rejected | Expected once branch protection is on. Use a branch + PR. |
| `ruff` not found locally | Activate the venv: `.venv\Scripts\activate`, then `pip install -r requirements.txt`. |
| CI suddenly fails on lint with codes like `I001` or `RUF046` again | Someone removed `[tool.ruff.lint] select` or un-pinned Ruff. See Part 0. |
