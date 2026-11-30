---
layout: about
title: about
permalink: /
subtitle: Independent Researcher

profile: false

news: false
selected_papers: false
social: false
---

<div class="contact-icons mb-4 fs-3">
  <a href="mailto:shailohpeterson@gmail.com" title="email" class="text-reset me-3"><i class="fa-solid fa-envelope"></i></a>
  <a href="https://github.com/baddest-cmd" target="_blank" title="GitHub" class="text-reset"><i class="fa-brands fa-github"></i></a>
</div>

I find where AI systems behave differently from what people intend, measure it with careful evidence, and turn the findings into tools, products and decisions.

I am an independent researcher working on AI safety. My background combines behavioural economics, statistics and applied machine learning, with eight years across banking, mining, telecoms and technology. I have worked as a researcher, an engineer, an advisor and a founder. I am open to roles across AI safety, including research engineering, governance, product, UX research and generalist roles.

### Key results

| Result                          | What it means                                                                                                    | Where to read more                                                                         |
| ------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| **MSR > 0.96, F1 = 1.00**       | Single neurons in Gemma 4 detect Python code structure on unseen test code. A random neuron scores MSR 0.50.     | [Gemma Clean Code](https://baddest-cmd.github.io/shailoh/projects/gemma-clean-code/)       |
| **>54% drop, >50× specificity** | Switching one neuron off removes the matching code keyword far more than anything else.                          | [Gemma Clean Code](https://baddest-cmd.github.io/shailoh/projects/gemma-clean-code/)       |
| **N = 152**                     | Mixed-methods audit indicating that recommender models confuse where a song is shown with what listeners prefer. | [For the Kulture](https://baddest-cmd.github.io/shailoh/projects/for-the-kulture/)         |
| **$2 million**                  | Annualised value proven in live A/B tests for a recommendation engine, before production handoff.                | [Talent Availability](https://baddest-cmd.github.io/shailoh/projects/talent-availability/) |
| **80%+ adoption**               | Adoption of an AI tool I led discovery research and piloting for.                                                | [AI Call Assistant](https://baddest-cmd.github.io/shailoh/projects/ai-call-assistant/)     |

### How my skills transfer to AI safety work

AI safety needs people with different strengths. Below, each type of role has what it needs and my evidence for it.

| Type of role                            | What it needs                                                                 | My evidence                                                                                                                                                                                                                                                                                                                             | Read more                                                                                                                                                                           |
| --------------------------------------- | ----------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Research engineering**                | Run clean experiments, build tools, work inside models                        | Gemma 4 interpretability study with a held-out test set, random baseline and keyword controls. A JAX/Flax two-tower model. Google Cloud Professional Machine Learning Engineer certification.                                                                                                                                           | [Gemma Clean Code](https://baddest-cmd.github.io/shailoh/projects/gemma-clean-code/)                                                                                                |
| **AI governance and policy**            | Judge technical risk, set standards, explain risk to decision makers          | Founded an advisory practice on AI governance and deployment standards for telecom and financial services clients. Evaluated feasibility, delivery risk and algorithmic compliance. Added transparency checks and user controls to a live payments platform. Studied AI safety and AI strategy through BlueDot Impact and Lens Academy. | [Experience](https://baddest-cmd.github.io/shailoh/experience/)                                                                                                                     |
| **Product and programme management**    | Turn goals into roadmaps, test before scaling, work with engineers            | Turned executive goals into technical roadmaps. Led discovery and piloting of the AI Call Assistant (80%+ adoption) and the Talent Availability engine ($2 million annualised value).                                                                                                                                                   | [AI Call Assistant](https://baddest-cmd.github.io/shailoh/projects/ai-call-assistant/) · [Talent Availability](https://baddest-cmd.github.io/shailoh/projects/talent-availability/) |
| **UX research**                         | Understand what people need, test designs early, turn findings into decisions | Led discovery research at Toptal using user interviews, thematic analysis, affinity mapping, call review (18 sales calls) and usability testing. Ran a survey of 152 fans. Validated findings with live A/B tests.                                                                                                                      | [AI Call Assistant](https://baddest-cmd.github.io/shailoh/projects/ai-call-assistant/) · [Talent Availability](https://baddest-cmd.github.io/shailoh/projects/talent-availability/) |
| **Generalist, strategy and operations** | Move between research, engineering and decision makers, and learn fast        | Worked across banking, mining, telecoms and technology. Learned a lot on the job. Presented findings to senior leadership. Secured Google Cloud Partner funding. Self-funded two independent research projects.                                                                                                                         | [Experience](https://baddest-cmd.github.io/shailoh/experience/)                                                                                                                     |

**Skills that appear in every role above**

- **Measuring carefully:** experiment design, A/B tests, baselines and controls.
- **Framing problems clearly:** defining what is going wrong before building a fix.
- **Moving from idea to deployment:** prototypes that reach production with product and engineering teams.
- **Explaining to different people:** engineers, executives and the public.

### Foundations in behaviour and drift

At the University of Pretoria, I photographed music and art events for the student newspaper _Perdeby_ while studying two related problems: statistical concept drift in machine learning and moral hazard in economics. The overlap shaped my focus. Statistical models degrade as real-world distributions shift, and textbook economic models fail to predict human behaviour in complex environments. Linking behavioural incentives with dynamic system architecture became the centre of my work.

### Industry deployment and distribution shift

Over the following years, I applied this approach across industry: building data pipelines for behavioural models at Standard Bank, engineering machine learning optimisation models at Skycode, leading discovery research and piloting ML products at Toptal, and designing cloud personalisation architecture at Vodacom Financial Services (VodaPay). In each role, production models optimised toward centralised baselines. Without active intervention, these systems diluted local languages, regional culture, and user context. These alignment risks were neglected at the deployment level, where models interact with the public.

You can see every role, with dates, on my [experience page](https://baddest-cmd.github.io/shailoh/experience/).

### Transition to independent safety research

In July 2026, I left my roles at Vodacom Financial Services and Axiom Research Lab to focus on these deployment-level safety gaps. Industry incentives do not prioritise auditing unmonitored drift after launch, making independent technical evaluation necessary.

To measure this drift directly, I self-funded an empirical audit using music recommendation engines as a bounded testbed. This project tracked algorithmic flattening and unmonitored policy drift in a controlled setting. The feedback loops that erode cultural representation in consumer apps stem from the same control failures that threaten autonomous agentic systems, automated governance, and public infrastructure. If we cannot measure and correct objective drift in low-stakes systems today, we cannot govern frontier models deployed at scale.

I then turned to the inside of the model. My Gemma 4 study shows that single neurons can detect code structure and can be read while a model runs. That is a first step toward monitoring models directly, not only through their outputs.

Today, I work full-time as an independent researcher developing technical evaluation infrastructure. In collaboration with local research labs, my work supports emerging safety organisations, national deployment observatories, and public-interest evaluation pipelines. I am looking for roles in AI safety where I can combine technical evaluation, governance and delivery experience.
