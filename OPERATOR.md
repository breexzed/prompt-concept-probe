# OPERATOR.md: running this project

README.md is the what and the why. This file is the **how**: what you supply, in what order, and what to do when something fails.

---

## What you supply

| You supply | When | Notes |
|---|---|---|
| A machine with Python and git | step 1 | stage 1 runs on a CPU |
| RAM for Gemma 2 2B | stage 2 | how much is [unknown]; check before stage 2 |
| 40 minimal pairs | step 2 | the core of the work; written by hand |
| A review of `probe.py` | step 4 | until you can explain it |
| The verdict | step 6 | from the thresholds in README; don't round up |
| The TIL | step 7 | your writing |

---

## Steps

### 1. Set up

```bash
python3 -m venv .venv && . .venv/bin/activate
# creates an isolated Python environment in .venv and switches this shell to it

pip install -r requirements.txt
# installs the four packages into .venv
```

### 2. Write the 40 pairs

1. **Choose the trigger wordings first**, about 6 phrases that mean "this refers to earlier conversation".
   - Ranking wordings (say 3): `earlier`, `before`, `above`.
   - Held-out wordings (the other 3): `last time`, `yesterday`, `previously`.
2. **For each trigger, pick a control span with the same token count** that drops the reference to the past, e.g. `earlier` → `here`.
3. **Write 25 `rank` pairs** using only ranking wordings, and **15 `heldout` pairs** using only held-out wordings.
4. **Vary everything else:** the verb, the object, the length.
5. Save them to `data/pairs.json`, in the shape shown in `data/pairs.example.json`.

Self-check before moving on:
- [ ] Each pair differs in one span only, near the end.
- [ ] Nothing is added to any control.
- [ ] No held-out wording appears in any ranking pair.
- [ ] Exactly 25 `rank` and 15 `heldout`.

### 3. Have Claude Code build the script

Open Claude Code in this folder and paste:

```
Read README.md and CLAUDE.md. Build probe.py to the Specification section only. Don't touch data/pairs.json. Ask before adding anything the spec doesn't name.
```

### 4. Review `probe.py` in your four fields

- **Interface:** what is this script, and what is it for?
- **Observability:** what does it print, and what does each column mean?
- **State:** what happens at each of the 8 steps in the spec? Point to the lines.
- **Semantics:** what are its arguments and exit codes?

If you can't answer one of these, ask Claude Code to explain that part. Don't move on until you can answer all four.

### 5. Stage 1: smoke test

```bash
mkdir -p results
# creates the results folder if it doesn't exist

python probe.py --data data/pairs.json --model gpt2-small --sae-release gpt2-small-res-jb --sae-id blocks.8.hook_resid_pre | tee results/stage1.txt
# runs stage 1, prints the output and saves a copy to results/stage1.txt
```

This only proves the pipeline runs. Don't interpret the verdict.

### 6. Stage 2: the experiment

First, tick off README's "Verify before stage 2" list. Then:

```bash
python probe.py --data data/pairs.json --model gemma-2-2b-it --sae-release gemma-scope-2b-pt-res-canonical --sae-id layer_12/width_16k/canonical | tee results/stage2.txt
# runs stage 2, prints the output and saves a copy to results/stage2.txt
```

Record the verdict (yes / weak / no) and the top feature's Neuronpedia link.

### 7. Write the TIL

Questions to answer in your own words:
- What did you test, and why does it matter for Noöscope?
- What was the verdict, and what does it actually mean?
- What surprised you while writing the pairs?
- What would you change in a second run?

Then stop. This is the done line.

---

## When something fails

| Exit | Meaning | What to do |
|---|---|---|
| 0 | the run finished | read the table |
| 1 | invalid pairs | read the ids it prints; fix the fields, split counts, token parity or repeated wording |
| 2 | the model or SAE didn't load | check the SAE IDs against your sae-lens version, your RAM, your network |

Token parity fails under one tokenizer but not the other: GPT-2 and Gemma split words differently. Change the control span until both pass.
