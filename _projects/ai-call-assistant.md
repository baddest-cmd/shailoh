---
layout: page
title: AI Call Assistant
description: Discovery research, an LLM-powered MVP and summary testing that gave sales, matching and account teams the right client information before every call.
importance: 4
category: work
---

## At a glance

|                  |                                                                                                                               |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| **Role**         | Lead researcher: discovery, build-or-buy review, pilot testing, and testing the LLM summaries with each team                  |
| **Organisation** | Toptal. Research from 2023; LLM build in late 2023 to early 2024                                                              |
| **Team**         | Platform squad designer, client squad designer, communications product manager, core staff tools product manager, engineering |
| **Users**        | Internal Sales Representatives (ISRs), Matchers, Account Managers                                                             |
| **Technology**   | OpenAI API, summarising calls, emails and documents                                                                           |
| **Result**       | **80%+ adoption** before production handoff                                                                                   |

**Key results**

- **18 sales calls** reviewed to find where clients lacked clarity and confidence.
- A working MVP that uses an LLM to **summarise calls, emails and documents**, from the first sales call to the account manager.
- **80%+ adoption**, with positive feedback from staff and clients.
- Improvement in three business measures: sales call to job posted, matching call to talent hire, and active engagements per client.

---

## 1. Problem

Ops teams had to collect a lot of client information by hand before every call. When preparation was weak, the client's onboarding experience suffered, and fewer clients went on to hire.

Looking at the whole call journey showed problems at every stage:

| Before the call                               | During the call                                                   | After the call                     |
| --------------------------------------------- | ----------------------------------------------------------------- | ---------------------------------- |
| Preparation was insufficient and inconsistent | Call scripts were static, not detailed or personal                | Little feedback was collected      |
| Preparation took a long time                  | Scripts were not connected to the platform, Salesforce or Topcall | No action items or follow-up tasks |

<figure>
<img src="{{ '/assets/img/call-assistant-pain-points.png' | relative_url }}" alt="Three stages of a client call, with the problems found at each stage" style="max-width:100%;">
<figcaption>The problems found before, during and after client calls.</figcaption>
</figure>

The question: **can we give each person the right information about a client, in the right place, before they speak to them?**

## 2. What I did

- Led the discovery research that defined the problem.
- Reviewed existing tools before we built our own.
- Worked with designers, product managers and engineers to turn findings into requirements and an MVP.
- Tested early designs, and then tested the LLM-written summaries with ISRs, Matchers and Account Managers, to check they were useful and accurate for each role.
- Piloted the tool with the teams before handoff to production.

## 3. Method

| Step | Method                           | What it told us                                                                                                                                                                                   |
| ---- | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | **Competitor analysis**          | Whether an existing product could do the job, and which features to build or leave out.                                                                                                           |
| 2    | **Call review (18 sales calls)** | What information clients already had, how they felt about the value of working with us, and where clarity and confidence were missing. Calls covered small and medium businesses and enterprises. |
| 3    | **User interviews**              | The motivations, pain points and needs of the ops teams, mapped across the pre-call, during-call and post-call stages.                                                                            |
| 4    | **Affinity mapping**             | Patterns across the interviews, grouped into takeaways and opportunities.                                                                                                                         |
| 5    | **Usability testing**            | Early designs were tested to check assumptions held by designers and stakeholders.                                                                                                                |
| 6    | **Summary testing**              | The LLM summaries were tested with each team, to see if they were useful for that role.                                                                                                           |

<figure>
<img src="{{ '/assets/img/call-assistant-competitor-read-ai.png' | relative_url }}" alt="Competitor analysis of Read AI, a meeting analysis product" style="max-width:100%;">
<figcaption>Competitor analysis: reviewing an existing meeting-analysis tool before building our own.</figcaption>
</figure>

<figure>
<img src="{{ '/assets/img/call-assistant-call-review.png' | relative_url }}" alt="Summary of the sales call review: 18 calls, goals and focus" style="max-width:100%;">
<figcaption>Call review: 18 sales calls with small business and enterprise clients.</figcaption>
</figure>

<figure>
<img src="{{ '/assets/img/call-assistant-interview-notes.png' | relative_url }}" alt="Interview notes organised by pre-call, during-call and post-call" style="max-width:100%;">
<figcaption>Interview notes, organised by stage of the call.</figcaption>
</figure>

<figure>
<img src="{{ '/assets/img/call-assistant-affinity-map.png' | relative_url }}" alt="Affinity map with takeaways, insights, script feedback and opportunities" style="max-width:100%;">
<figcaption>Affinity map built from the interviews.</figcaption>
</figure>

### What we built

The MVP used an LLM through the OpenAI API to turn calls, emails and documents into short summaries. It then put those summaries where staff already work. Three features came out of the research:

1. **AI-powered insights from the sales call.** The matcher sees what the client said in the sales call, without reading every note.
2. **An integrated call script and note-taking.** Guidance for the call sits inside the same screen.
3. **Job fields filled from the sales call insights.** Details the client already gave are not asked for twice.

<figure>
<img src="{{ '/assets/img/call-assistant-mvp-tailored-portal.png' | relative_url }}" alt="The tailored portal experience for a matching call, with three numbered features" style="max-width:100%;">
<figcaption>The three features of the MVP in a matching call.</figcaption>
</figure>

<figure>
<img src="{{ '/assets/img/call-assistant-mvp-insights.png' | relative_url }}" alt="Matching call screen with job summary, company summary, AI call summary and notes" style="max-width:100%;">
<figcaption>The insights screen used in usability testing.</figcaption>
</figure>

**One client, three teams**

| Team                | What the tool gave them                                |
| ------------------- | ------------------------------------------------------ |
| **ISR**             | A summary of the first sales call                      |
| **Matcher**         | The sales call summary, plus the client's requirements |
| **Account Manager** | The full client history, so nothing is asked twice     |

## 4. Result

**Adoption and feedback**

- **80%+ adoption** of the MVP.
- Positive feedback from staff about how useful the feature is.
- Positive feedback from clients who went through onboarding after launch.

<figure>
<img src="{{ '/assets/img/call-assistant-client-feedback.png' | relative_url }}" alt="Client feedback: the onboarding process and customer care have been excellent" style="max-width:100%;">
<figcaption>Client feedback received after the MVP launched.</figcaption>
</figure>

**Business measures we tracked, and saw improve**

| Team               | Measure                                 |
| ------------------ | --------------------------------------- |
| Inbound sales      | Sales call to job posted                |
| Matching           | Matching call to talent hire            |
| Account management | Number of active engagements per client |

## 5. What I learned and what is still open

**What worked**

- **Test early and often.** Early usability testing was the best way to shape the MVP around what people actually need.
- **Test the model's output with the people who use it.** Summaries are only useful if the team trusts them, so each team checked them for their own role.

**What I would do differently**

- **Add support resources.** A short guide or training would have helped more people get full value from the tool and could have raised adoption further.

**What I would build next**

- A roadmap for the tool: deeper CRM integration and more advanced AI-driven insights.

---

## Skills shown in this project

- Discovery research that leads directly to a working product
- Build-or-buy analysis
- Applying LLM APIs to a real business workflow
- Testing model output with real users
- Working with design, product and engineering from first question to production handoff

[Back to all projects]({{ '/projects/' | relative_url }})
