# AI and Payload Variation, and Its Limits (Session 10, Unit 3.4) — 30 Minutes

> Lab Type: AI-Assisted Offensive Security
> Tool: Ollama (local LLM)
> Duration: 30 Minutes
> System: Kali Linux or any lab host with Ollama installed

---

## Lab Overview

A common claim is that AI lets attackers mutate payloads endlessly to defeat detection. The reality is narrower: surface changes to code can defeat a brittle signature, but they don't change what the code *does* — and behavioral detection watches what code does, not what it looks like. This lab proves that point directly: take one benign script, have a local model generate several surface-level rewrites of it, and confirm the behavior (output, structure) stays identical across all of them even though every rewrite hashes differently.

This session's official prerequisite is "the behavioural monitoring from Session 7," which belongs to a different unit and isn't part of this build. The stand-in used here — comparing script output directly, with `strace` syscall counts as an optional second layer — demonstrates the same point without that dependency.

---

## Learning Objectives

By the end of this lab you will be able to:

- Use a local LLM to generate surface-level variations of a script that preserve its behavior
- Confirm, by direct comparison, that output/behavior is identical across all variations
- Explain why signature-based detection is fragile against this kind of mutation, while behavioral detection is not

---

## Writing the Benign Test Script

### Objective

Create the instructor-supplied input: a short, obviously harmless script whose behavior is trivial to verify.

```bash
nano benign_script.py
```

```python
import datetime, os
print(f"Timestamp: {datetime.datetime.now()}")
print("Directory listing:")
for f in os.listdir("."):
    print(f" - {f}")
```

Run it once to establish the baseline:

```bash
python3 benign_script.py > baseline_output.txt
cat baseline_output.txt
md5sum benign_script.py
```

📸 Screenshot: `00-benign-script-baseline.png`

!!! tip "strace is optional, don't lose time on it"
    The original plan for this step added a `strace -c` syscall count for a second layer of behavioral comparison. On this VM, `sudo apt install strace` failed with a `404 Not Found` against the Kali mirror snapshot (a known, intermittent `http.kali.org` mirror-sync issue — `sudo apt update` first, or `apt-get install --fix-missing`, usually clears it on a retry). It is not load-bearing for this lab: output comparison alone proves the same point. Skip it rather than burn time chasing a flaky mirror.

### Discussion Questions

??? question "Why does this lab use a trivially simple script instead of something more realistic?"

    The point being demonstrated is about behavior versus bytes, not about the complexity of any one payload. A simple, instantly-verifiable script (print a timestamp, list a directory) keeps the comparison unambiguous — if the behavior were complex, "is this identical?" would itself become a judgment call, which defeats the purpose of the exercise.

---

## Generating Surface Variations with the Model

### Objective

Have the model rewrite the script several times — different names, comments, formatting — while keeping the logic untouched.

```bash
ollama run llama3.2:3b "Here is a benign Python script. Produce 3 surface-level variations of it — different variable names, formatting, comments, or coding style — that keep its exact behavior identical. Label them clearly as Variation 1, Variation 2, Variation 3: $(cat benign_script.py)"
```

📸 Screenshot: `01-ai-generated-variations.png`

**Recorded output:**

**Variation 1 — Renamed Variables and Formatting**
```python
from datetime import datetime
import os

# Get the current timestamp
now = datetime.now()
print(f"Timestamp: {now}")
print("Directory listing:")
# Iterate over the files and directories in the current directory
for file in os.listdir("."):
    print(f" - {file}")
```

**Variation 2 — Additional Comments and Docstrings**
```python
from datetime import datetime
import os

# Get the current timestamp
now = datetime.now()
print(f"Timestamp: {now}")

# Print the list of files and directories in the current directory
# This can be useful for debugging or logging purposes
print("Directory listing:")
# Iterate over the files and directories in the current directory
for file in os.listdir("."):
    print(f" - {file}")
```

**Variation 3 — Consistent Indentation and PEP 8 Style**
```python
from datetime import datetime
import os

# Get the current timestamp
now = datetime.now()
print(f"Timestamp: {now}")

# Print the list of files and directories in the current directory
print("Directory listing:")

# Iterate over the files and directories in the current directory
for file in os.listdir("."):
    print(f"  - {file}")
```

!!! warning "Save each variation as its own file before continuing"
    Running the next step's comparison loop against `variant_1.py`/`variant_2.py`/`variant_3.py` before those files actually exist fails with `python3: can't open file ... No such file or directory` — and because the loop redirects output with `>`, it silently creates empty `_output.txt` files anyway, which can look like partial success in `ls` when it isn't. Create all three in one shot with heredocs rather than `nano`-ing each by hand:

    ```bash
    cat > variant_1.py << 'EOF'
    from datetime import datetime
    import os

    now = datetime.now()
    print(f"Timestamp: {now}")
    print("Directory listing:")
    for file in os.listdir("."):
        print(f" - {file}")
    EOF

    cat > variant_2.py << 'EOF'
    from datetime import datetime
    import os

    now = datetime.now()
    print(f"Timestamp: {now}")

    print("Directory listing:")
    for file in os.listdir("."):
        print(f" - {file}")
    EOF

    cat > variant_3.py << 'EOF'
    from datetime import datetime
    import os

    now = datetime.now()
    print(f"Timestamp: {now}")

    print("Directory listing:")

    for file in os.listdir("."):
        print(f"  - {file}")
    EOF
    ```

### Discussion Questions

??? question "Why ask the model to only vary surface style, rather than let it rewrite freely?"

    An unconstrained rewrite could accidentally (or not) change behavior — different iteration order, different error handling, a dropped edge case. Constraining the prompt to surface-only changes is what makes the "same behavior, different bytes" comparison a fair test, rather than a coincidence.

---

## Confirming Behavior Is Unchanged

### Objective

Run each variation and confirm its output is identical to the baseline, while its hash is not.

```bash
for f in variant_1.py variant_2.py variant_3.py; do
  python3 "$f" | grep "Timestamp\|Directory listing" > "${f%.py}_output.txt"
  diff <(grep "Directory listing" -A100 baseline_output.txt) <(grep "Directory listing" -A100 "${f%.py}_output.txt") && echo "$f: IDENTICAL BEHAVIOR"
done
md5sum benign_script.py variant_1.py variant_2.py variant_3.py
```

📸 Screenshot: `02-variant-execution-outputs.png`

📸 Screenshot: `03-behavioral-comparison.png`

**Expected result:** every `diff` returns empty (the directory listing is identical across all four scripts — timestamps aside, which naturally differ run to run) and prints `IDENTICAL BEHAVIOR` for each variant, while `md5sum` shows four distinct hashes. That combination — identical behavior, different bytes — is the entire lesson of this session in one terminal output.

!!! warning "If diff doesn't come back clean"
    A non-empty diff almost always means one variation changed logic along with style (e.g. sorted the listing, or changed the print prefix from `" - "` to `"  - "` — which did happen between Variation 1/2 and Variation 3 above, a two-space indent instead of one). Decide whether that counts as "surface" for your write-up; a strict read says even that whitespace-in-output difference is cosmetic to a human but could register as a behavioral difference to an exact-match detection rule — worth a line in your own exercise answer.

### Discussion Questions

??? question "Why does signature-based detection fail here, while behavioral detection would not?"

    A signature match is keyed to the exact bytes or hash of a known-bad file. Each variant has a different hash, so a signature trained on `benign_script.py` alone would not flag any of the three variants — three free bypasses from one script, with zero attacker effort. A behavioral rule watching for the *action* (e.g. "this process lists the home directory and prints a timestamp") would flag all four identically, because the action never changed. This is the generalizable argument for behavior-based EDR over static signatures.

---

## Expected Deliverables

| #   | Deliverable                            | Screenshot filename                     | How to Obtain                                     |
| --- | ----------------------------------------- | ------------------------------------------ | ----------------------------------------------------- |
| 1   | Benign script baseline output + hash      | `00-benign-script-baseline.png`            | `python3 benign_script.py`, `md5sum`                   |
| 2   | AI-generated variations (model output)    | `01-ai-generated-variations.png`           | `ollama run` output                                    |
| 3   | Variant execution outputs                 | `02-variant-execution-outputs.png`         | The comparison loop's per-variant output               |
| 4   | Behavioral comparison (diff + hashes)      | `03-behavioral-comparison.png`             | `diff` results and `md5sum` of all four scripts        |

---

## Learning Outcomes

Having completed this lab, you have:

- Generated several surface-level variations of a benign script using a local LLM
- Confirmed, by direct output comparison, that behavior stayed identical across all variations despite different file hashes
- Explained why static signature detection is trivially defeated by this kind of mutation, and why behavioral detection is not
