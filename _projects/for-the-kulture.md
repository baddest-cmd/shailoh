---
layout: page
title: Algorithmic Misalignment Proving Ground
description: Empirical audit of geo-cultural flattening, unmonitored policy drift, and RecSys world models.
importance: 2
category: research
---

## At a glance

|              |                                                                                                                               |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------- |
| **Role**     | Sole researcher and engineer: survey, interventions, deployment                                                               |
| **When**     | July 2026 – August 2026                                                                                                       |
| **Funding**  | Self-funded independent research pilot                                                                                        |
| **Question** | Are music streaming apps flattening geo-cultural taste and artistic expression?                                               |
| **Code**     | [for-the-kulture](https://github.com/baddest-cmd/for-the-kulture) · [kulture-rwm](https://github.com/baddest-cmd/kulture-rwm) |

**Key results**

- A survey of **152 fans** pointed to a pattern: fans find authentic local music through friends and social media, not through the recommendation system.
- I built **two alignment interventions**: a social-choice committee (post-processing) and a hyperspherical neural network (in-processing).
- I deployed the work as a **background agent** on Google ADK and Cloud Run, with human-in-the-loop controls.

---

## 1. Problem

Music streaming apps are built to help listeners discover music and to introduce artists to new fans. In South Africa, this does not work well for local music. Fans find it hard to discover the local subgenres that match their real taste. The apps keep recommending generic songs that do not fit the context.

This creates a loop:

1. Fans have to flatten their taste to fit what the app shows them.
2. Independent artists then flatten their expression to fit what the algorithm rewards.

I call the underlying issue **the Inversion Problem**. What the platform shows (the delivery constraints, C) changes the behaviour we observe (B). So observed behaviour no longer tells us what listeners truly prefer (M):

$$P(B \mid M, C) \ne P(B \mid M)$$

In plain words: when a recommendation model learns from clicks, it can confuse "what the app put in front of people" with "what people actually want".

## 2. What I did

I ran the project alone, from the first survey to a deployed prototype:

- Designed and ran a **survey of 152 fans** about discovering local music on streaming platforms.
- Built **two counter-alignment interventions** (see Method).
- Connected the interventions to an **open-source production pipeline**, to check they can work under real-world constraints.
- Set up **kulture-rwm**, a workspace for training recommender world models and running simulation benchmarks.
- Deployed the work as a **background agent** on Google ADK and Cloud Run, with human-in-the-loop controls.

## 3. Method

| Step | What I did                                         | Why                                                                                                                                                                                                          |
| ---- | -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1    | **Survey (N = 152)**                               | To learn how fans actually find local music, and where the platforms fail them.                                                                                                                              |
| 2    | **Paradigm A: SCRUF-D committee**                  | A committee of 3 agents that balances engagement against representation. It works after the model has scored (post-processing).                                                                              |
| 3    | **Paradigm B: Spherical representation alignment** | A two-tower neural network in JAX/Flax. It places embeddings on the surface of a sphere so that popular items cannot win just by having larger vector magnitudes. It works inside the model (in-processing). |
| 4    | **Production integration**                         | Link the interventions to the open-source `tidal-algorithmic-mixes` pipeline, which uses SASRec sequence transformers with PySpark filtering and clustering.                                                 |
| 5    | **Simulation workspace**                           | `kulture-rwm` is set up to simulate long-running listener feedback loops, so interventions can be tested over time and not only on a static snapshot.                                                        |

## 4. Result

**What the survey showed**

- Fans use **several platforms** to work around the local-discovery problem.
- Fans find music that fits their real taste mostly through **peer recommendations and social media**.
- The large recommendation systems recycle popular, out-of-context music. They do not work at the level of local subgenres.

**What I built**

- Two interventions, one at each stage of the recommendation pipeline.
- A connection to a real production-style pipeline.
- A deployed agent with a human in the loop.

**How far to trust this**

The survey sample was small and lacked statistical power. I treat the findings as strong signals worth testing at scale, not as proof. This is why the next steps below focus on stronger evaluation.

## 5. What I learned and what is still open

**What I learned**

- A recommender can look successful on engagement numbers while it slowly removes the variety it was meant to support.
- Top-k ranking metrics cannot see this problem. You need metrics for local discovery and for fairness to artists.

**Next steps**

1. **Closed-loop simulation.** Simulate listener feedback loops over several days, using synthetic listeners.
2. **Ablation studies.** Switch off each stage (representation, sequence prediction, post-processing committee) to see which one matters.
3. **Better metrics.** Use local discovery shift and artist-level distribution equity, not only ranking scores.
4. **More regions.** The pilot covered South African subgenres (Barcadi, Motswako and Gqom). Test whether the approach holds elsewhere in Africa (YuroPop and Gengetone) and worldwide.

**Why this matters to me**

This is a small, bounded test of a large problem. The same kind of feedback loop that erodes cultural variety in a music app can affect automated decisions in public services and in AI agents. If we cannot measure and correct drift in a low-stakes system, we cannot expect to do it for powerful ones.

---

## Code

- **[for-the-kulture](https://github.com/baddest-cmd/for-the-kulture):** SCRUF-D committees, JAX/Flax hyperspherical networks, and the survey dataset (N = 152).
- **[kulture-rwm](https://github.com/baddest-cmd/kulture-rwm):** workspace for training recommender world models and running simulation benchmarks.
- **[tidal-algorithmic-mixes](https://github.com/tidal-music/tidal-algorithmic-mixes):** the open-source PySpark production pipeline (SASRec and post-processing) used for integration.

## Skills shown in this project

- Mixed-methods research: survey design and analysis
- Formal problem framing (the Inversion Problem)
- Building recommender interventions in JAX/Flax and a social-choice committee
- Cloud deployment on Google ADK and Cloud Run with human oversight
- Honest reporting of limits
