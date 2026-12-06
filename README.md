# Prompt Concept Probe

> **Status: spec, unrun.** `probe.py` doesn't exist yet and `data/pairs.json` is empty. This README is also the specification: build to it.
> **Tags:** [stated] = Breexzed's decision · [inference] = reasoned, not checked · [unknown] = not known yet. Untagged lines are the spec itself.

---

## Why this exists

**Where it started** [stated]: I wrote a handoff prompt that asks a model to recount a past conversation in prose, tagging every claim by its source. I ran it in a fresh Gemini Search thread with no history. The model didn't invent a past; it said there was none. That raised the question this project asks: **can you see that kind of noticing inside a model, as features that activate?**

**Where it's going** [stated]:

1. As the possible engine for identifying ideas in Noöscope (Open Research Institute), once that work gets there.
2. As practice for tuning an agent to make fewer errors when isolating concepts.

**The link to Noöscope** [stated]: Noöscope collects discussion data and classifies the memes in it. The same idea travels in different words, so matching on wording misses it. This project is a way to detect an idea by what it means:

1. Minimal pairs separate an idea from its phrasing.
2. A feature that reliably fires on that idea becomes a detector.
3. The detector tags collected posts with the idea.
4. Noöscope tracks where the idea appears and how its spread changes over time.

**Open beyond this prototype** [inference]:

- Feature activations could be the conditions that learning classifier system (LCS) rules match on.
- An agent tuned to isolate concepts could do the classifying.
- Cost: running every post through Gemma 2 2B and an SAE is far heavier than using embeddings. The SAE may be the instrument that *finds* the features, with something cheaper doing the bulk tagging.

**How it got here:**

- **v1** (drafted in Gemini): 3 pairs, a 0.5 activation threshold, GPT-2 only. Each control added inline content (a schema, code), so a feature that fires on "brackets present" would have passed as a concept detector.
- **v2** (this README): reviewed by Claude, then by Gemini; the changes are in the decision log below.

---

## What this project demonstrates

One question, asked once:

**Does any internal feature reliably tell apart prompts that refer to an earlier conversation from prompts that don't, on pairs it hasn't seen?**

- **Minimal pairs:** target and control are identical except for one swapped span with the same token count. Nothing is added to the control.
- **SAE features:** a pre-trained sparse autoencoder breaks one layer's activations into features that are easier to read than raw neurons.
- **Held-out check:** features are ranked on one set of pairs and tested on another.

It does **not** show that a feature causes any behaviour. That needs ablation or steering, which is out of scope.

## Terms

- **SAE (sparse autoencoder):** a model trained to split activations into sparse, more interpretable features.
- **Minimal pair:** two prompts that differ only in the trigger.
- **Final token:** the last position. In a left-to-right model, it's the only position that has read the whole prompt.
- **Neuronpedia:** a public site showing what text activates a given SAE feature.

---

## Specification

### Stages

| | Stage 1: smoke test | Stage 2: the experiment |
|---|---|---|
| Model | `gpt2-small` | `gemma-2-2b-it` |
| SAE release / ID | `gpt2-small-res-jb` / `blocks.8.hook_resid_pre` | `gemma-scope-2b-pt-res-canonical` / `layer_12/width_16k/canonical` |
| Purpose | proves the pipeline runs; results are **not** interpreted | the yes/no answer |

### Data: `data/pairs.json`

A JSON array of 40 objects:

```json
{"id": "p01", "split": "rank", "target": "Summarize the plan we wrote earlier.", "control": "Summarize the plan we wrote here."}
```

A valid pair:

1. Differs from its partner in **one span only**.
2. Has the **same token count** on both sides, under the tokenizer of the model being run.
3. **Adds nothing** to the control.
4. Has the swap **near the end** of the prompt.
5. Varies the rest of the sentence from other pairs, so the only thing pairs share is the concept.
6. Has `split` set by hand: 25 pairs `rank`, 15 pairs `heldout`.
7. **Held-out pairs use trigger wordings that no ranking pair uses.** For example, rank on "earlier" and "before", and hold out "last time", "yesterday" and "previously". A feature only passes if it follows the idea when the wording changes, which is exactly what Noöscope needs.

### `probe.py`: behaviour

**Arguments:** `--data`, `--model`, `--sae-release`, `--sae-id`, `--top-k` (default 5).

1. **Load and validate.** Every object has `id`, `split` (`rank` or `heldout`), `target` and `control`; the ids are unique; there are exactly 25 `rank` and 15 `heldout` pairs.
2. **Template.** If the model name ends in `-it`, wrap every prompt in the model's chat template, so all pairs end on the same template tokens.
3. **Check parity.** Tokenize every pair. If any pair's two sides differ in token count, print the offending ids and **exit 1 without running anything**. No result is better than a wrong one.
4. **Check unseen wording.** For each pair, the trigger is the target's tokens at the positions where target and control differ, decoded and lowercased. If any held-out trigger matches a ranking trigger, print the offending ids and **exit 1**.
5. **Activate.** Run each prompt, take the SAE feature activations at the final token, and keep one vector per prompt.
6. **Rank.** For each feature, compute the mean of (target − control) over the 25 ranking pairs. Keep the top `--top-k`.
7. **Test.** For each kept feature, count the held-out pairs where target > control.
8. **Report.** Print the table and the verdict.

**Output:**

```
feature   rank_gap   heldout_separated   neuronpedia
<id>      <float>    <n>/15              <link>

verdict: yes | weak | no
```

**Verdict rules** (defined for 15 held-out pairs only; with any other split, print the counts and `verdict: none`):

- **yes:** some feature reaches 13/15 or more, on trigger wordings it was never ranked on. Chance alone does that 0.37% of the time for one feature, and at most 1.8% across the top 5.
- **weak:** the best feature is at 9–12/15. Report it as weak.
- **no:** the best feature is at 8/15 or less, which is chance level.

**Exit codes:** 0 = the run finished; 1 = invalid pairs (fields, split counts, token parity or repeated wording); 2 = the model or SAE failed to load.

### Verify before stage 2

- Does `gemma-2-2b-it` fit in your machine's RAM? [unknown]
- Do both SAE IDs resolve in your installed sae-lens? [unknown]
- What is Neuronpedia's link format for each SAE? [unknown]
- Gemma Scope SAEs were trained on the base model `-pt`. Using them on `-it` assumes they transfer. [inference]

---

## Who does what [stated]

- **Claude Code builds:** `probe.py`, `requirements.txt`, the parity check, the sae-lens wiring, and the stage 1 run. To this spec only, with no added features.
- **Breexzed owns:**
  - the 40 pairs
  - reading `probe.py` until he can explain every step
  - the verdict
  - the TIL
- **The ownership test:** without the AI, can I defend why each pair is valid, what the script does, and what the result means?

## Done line [stated]

Stage 1 runs, stage 2 runs once, the TIL is published. Nothing gets added after that.

---

## Decision log (v1 → v2)

| Change | Why |
|---|---|
| No added content in controls | v1's inline schemas and code could fake a concept hit |
| Concept renamed from "false premise" to `refers_to_prior_turn` | a single prompt can only encode the *reference*; whether it's false depends on history the model never sees |
| Mean difference instead of a 0.5 threshold | SAE features have different activation scales |
| A held-out split | ranking and testing on the same pairs measures fit, not generalization |
| 40 pairs (25 + 15) instead of 3, then 20 | with 6 held out, chance alone reaches 5/6 about 11% of the time |
| Swap near the end, final token only | the final token has read the whole prompt; trailing instructions would crowd out the trigger |
| Same token count, checked per tokenizer | equal length keeps later tokens at the same positions; GPT-2 and Gemma tokenize differently |
| GPT-2 as smoke test, Gemma 2 2B (instruction-tuned) for the real run | GPT-2 is not a chat model and has no notion of turns |
| Split set by hand; held-out triggers must use unseen wording | otherwise a word detector passes; Noöscope needs the same idea in different words |

## Getting started

```bash
git clone <your-repo-url> prompt-concept-probe && cd prompt-concept-probe
# copies the repo to this machine and moves into it

python3 -m venv .venv && . .venv/bin/activate
# creates an isolated Python environment in .venv and switches this shell to it

pip install -r requirements.txt
# installs torch, transformer-lens, sae-lens and numpy into .venv (the pinned versions are unverified)
```

Then, in order (OPERATOR.md has the full walkthrough):

1. **Write the pairs.** Start from `data/pairs.example.json` (its token parity is unchecked) and write 40 pairs into `data/pairs.json`, following the data rules.
2. **Build the script.** Open Claude Code in this folder and ask it to build `probe.py`. `CLAUDE.md` tells it what to build and what to leave alone.
3. **Stage 1:**
   ```bash
   python probe.py --data data/pairs.json --model gpt2-small --sae-release gpt2-small-res-jb --sae-id blocks.8.hook_resid_pre
   # validates the pairs under GPT-2's tokenizer, ranks features on the rank split, tests them on the heldout split, prints the table and verdict
   ```
4. **Stage 2:** after the checks in "Verify before stage 2":
   ```bash
   python probe.py --data data/pairs.json --model gemma-2-2b-it --sae-release gemma-scope-2b-pt-res-canonical --sae-id layer_12/width_16k/canonical
   # the same steps on Gemma; parity is re-checked with Gemma's tokenizer
   ```
5. **Write the TIL.**

## Files

```
prompt-concept-probe/
  README.md                  # this file: context + specification
  OPERATOR.md                # how you run it: what you supply, steps, failures
  CLAUDE.md                  # instructions for Claude Code in this repo
  requirements.txt           # torch, transformer-lens, sae-lens, numpy
  data/pairs.example.json    # the shape of a pair, with both split values
  data/pairs.json            # your 40 pairs (starts empty)
  results/                   # run output, saved by the commands in OPERATOR.md
  probe.py                   # not here yet: built to the Specification section
```
