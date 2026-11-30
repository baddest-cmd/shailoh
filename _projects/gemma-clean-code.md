---
layout: page
title: Gemma Clean Code
description: Single neurons in Gemma 4 that detect Python code structure, found without sparse autoencoders and tested by switching them off.
importance: 1
category: research
---

## At a glance

|                    |                                                                                                                                                                   |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Role**           | Sole researcher and engineer: corpus, experiments, analysis, tooling, write-up                                                                                    |
| **When**           | October 2026                                                                                                                                                      |
| **Models**         | Gemma 4 12B and Gemma 4 31B (instruction-tuned)                                                                                                                   |
| **Submitted to**   | Gemma 4 Developer Agent Paper, Kaggle 2026                                                                                                                        |
| **Code and paper** | [Repository](https://github.com/baddest-cmd/gemma-clean-code) · [Full write-up](https://github.com/baddest-cmd/gemma-clean-code/blob/main/docs/GemmaCleanCode.md) |

**Key results**

- Single neurons detect Python code structures with **MSR above 0.96 and F1 = 1.00** on unseen test code.
- Switching one neuron off cuts the model's chance of writing the matching code keyword by **more than 54%** (12B) and **more than 57%** (31B).
- The effect is **more than 50 times larger** on the target than on near-miss code.
- A random neuron scores MSR 0.50 and F1 0.00, so the result is not chance.

---

## 1. Problem

A common view in interpretability research is that language models pack many ideas into each neuron, so single neurons are hard to read. Researchers therefore use sparse autoencoders (SAEs) to split activations into cleaner features. That adds cost and complexity.

An essay by Nick Cammarata (Goodfire, 2026) argues that some structure in neural networks is already clean. I tested that claim on code.

**Research questions**

1. Do single, undecomposed neurons in Gemma 4 detect Python code structures?
2. If you switch one off, does the model stop writing that structure, without breaking unrelated code?
3. Does this still hold in the larger model?

## 2. What I did

I did all of the work myself:

- Built a test dataset of 600 Python snippets.
- Recorded neuron activations inside both Gemma 4 models using TransformerLens.
- Chose candidate neurons on one half of the data and scored them on the other half.
- Ran causal experiments: switch a neuron off, then measure what the model writes.
- Wrote a small tool that reads these neurons while the model is generating.

## 3. Method

**The data**

- 300 snippets contain a target code structure, such as `try`/`except`, `with`, `async`/`await`, `class` or nested loops.
- 300 matching "near-miss" snippets do not contain it.
- Every snippet was checked with Python's own parser, so all of it is valid code.
- The near-misses still contain the keyword in other places, for example `try_count = 3`, the string `"try"`, or a comment. This tests whether a neuron reads code structure or only the word.

**The checks against fooling myself**

| Risk                                               | What I did about it                                                                                                     |
| -------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Choosing neurons and scoring them on the same data | A discovery half (30 pairs per category) picks neurons. A separate test half (30 other pairs per category) scores them. |
| A neuron that only reacts to a word                | Near-miss controls put the keyword in names, strings and comments.                                                      |
| Getting a good score by luck                       | 1,000 random neurons were scored the same way as a baseline.                                                            |
| Results that cannot be repeated                    | Fixed random seed, identical data on every run (checked with file hashes), no hidden error handling.                    |

**The scores**

- **MSR (Monosemantic Selectivity Ratio):** how much more a neuron fires on the target than on the near-miss. 0.5 means no difference. 1.0 means perfect selectivity.
- **Zero-ablation:** set one neuron's value to zero while the model runs, and measure the change in the chance of the next code keyword.

## 4. Result

**Neurons detect code structure (question 1)**

On unseen test code, one neuron per code structure reached MSR between 0.96 and 0.98 with F1 = 1.00. They stayed quiet when the keyword appeared as a variable name, a string or a comment. The random-neuron baseline scored MSR 0.50 ± 0.005 and F1 = 0.00.

**Switching them off breaks the right thing (question 2)**

| Model       | Drop in chance of the target keyword | Shift on near-miss code | Specificity |
| ----------- | ------------------------------------ | ----------------------- | ----------- |
| Gemma 4 12B | 54.71%                               | under 1.03%             | 54.27×      |
| Gemma 4 31B | 57.10%                               | under 1.03%             | 59.89×      |

**It holds at larger scale (question 3)**

Mean test MSR was 0.9706 in the 12B model and 0.9755 in the 31B model. Selectivity was kept, not lost, at the larger size.

**A working tool**

I built `ASTDiagnosticHook`, which reads these neurons during generation. On the test data it identified the right code category with 0% false positives and 0% false negatives. It adds about 0.62 ms per generation step, measured on an NVIDIA A100.

## 5. What I learned and what is still open

**Limits, stated plainly**

- The same generator made both the discovery data and the test data. Real-world code may behave differently.
- I covered five code structures, two model sizes and three layers per model.
- I measured the neuron outputs, not the internal gating steps inside each neuron.
- Switching a syntax neuron off breaks the code. It does not steer the model toward something safe, so this is not yet a steering method.

**What I would do next**

Test whether risky code constructs, such as `eval`, `subprocess`, file access and credential strings, also have clean single-neuron detectors. If they do, a model could be monitored for them while it runs. If they do not, the "neurons are already clean" idea has a limit.

**Why this matters to me**

My other work is about measuring when deployed AI systems drift from what people intend. This project is a first step toward reading a model's internal state directly, instead of judging it only from its outputs.

---

## Skills shown in this project

- Experiment design with discovery and test splits, random baselines and controls
- Causal testing through activation interventions
- Working inside large open-weight models (hooks, caching, GPU runs)
- Reproducible research engineering (seeds, hashes, a clean codebase)
- Turning a result into a usable tool

[Back to all projects]({{ '/projects/' | relative_url }})
