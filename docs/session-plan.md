# Session plan: Agentic AI for Research Data Management

A hands-on workshop for data stewards and researchers, first run by the
Data Stewards Network (DSN) at the University of Sheffield on 24 November 2026.

## At a glance

| | |
|---|---|
| Format | 3-hour hybrid workshop (in person, with an online option) |
| Audience | Digital Research Technical Professionals (including data stewards of all kinds) and researchers |
| Group size | About 25 people, working in groups of 3–5 |
| Prerequisites | None. Familiarity with research data management (RDM) and the FAIR principles helps. No coding. |
| Tool under test | A prototype of the [Data Director](https://data-director-agent.github.io/data-director/docs/blueprint/) agentic AI assistant, or any tool built to the Blueprint |
| Data | Dummy datasets and imaginary projects only: [sample-data](https://github.com/data-director-agent/sample-data) |
| Licence | CC BY 4.0 (see `LICENSE`) |

## Vision

Give data stewards and researchers a hands-on understanding of where agentic AI
helps RDM (and where it does not), while producing practical outputs and shared
positions the community can act on.

Good practice for AI in RDM is not yet established. The workshop therefore
treats participants as expert evaluators: their judgement of what is correct,
what is plausible but unverifiable, and what is simply invented is what tool
designers lack.

## Learning outcomes

By the end of the session, participants can:

1. Explain the difference between a chatbot and an AI agent, and give examples of agentic workflows in RDM.
2. Judge whether an agent's output (a data management plan, requirements summary, repository recommendation, README, metadata record) is good enough to act on.
3. Classify claims in AI-drafted documentation as correct, plausible but unverifiable, wrong, or invented, and trace an error back to the stage that caused it.
4. Identify the decisions that must stay with a person because they have ethical, legal or policy consequences.
5. Say what a tool would need to show (sources, provenance, confidence) before they would delegate more to it.

## What the Data Director is

The Data Director is a proposed AI assistant that helps researchers prepare,
document and deposit research data in line with the FAIR principles. The
**Blueprint** is not software: it is an open, technology-agnostic specification
of what such a tool should do and how it should behave. It was developed in 2026
by an open international Research Data Alliance (RDA) working group and
published as [doi:10.15497/RDA00157](https://doi.org/10.15497/RDA00157).
A central principle is that **a human remains in control**: the tool pauses or
refers to a person when a decision has ethical, legal or policy consequences.

The Blueprint describes a six-phase "data journey":

1. Plan ahead (pre-collection setup)
2. Check the rules (governance and constraints)
3. Choose where to share (repository selection)
4. Get your data ready (data preparation and metadata)
5. Deposit your data (validate, licence, upload, submit)
6. After publication (monitor, release, re-assess FAIRness; loops back to 1)

## Programme

Times are indicative. Activity 1 holds the most content; if it overruns, give
every group the fall-back DMP to review instead of drafting one.

| Time | Item | Notes |
|---|---|---|
| 0:00 | Welcome, programme, resources | Share the links to the app, sample data and a shared notes document |
| 0:10 | Introduction talk (≤ 30 min) | Why RDM matters; why it is hard; what agentic AI is; limitations and security; the Data Director blueprint; live demo. See [`slides/slides.md`](../slides/slides.md) |
| 0:45 | Poll | Anonymous polls (any tool); results summarised and anonymised |
| 0:50 | [Activity 1: Plan ahead](activities/01-plan-ahead.md) | 30 min |
| 1:20 | Break | |
| 1:30 | [Activity 2: Check the rules](activities/02-check-the-rules.md) | 30 min |
| 2:00 | [Activity 3: Choose where to share](activities/03-choose-where-to-share.md) | 15–30 min |
| 2:20 | Break | |
| 2:30 | [Activity 4: Get your data ready](activities/04-get-your-data-ready.md) | 30 min |
| 3:00 | [Activity 5: Ready to deposit](activities/05-ready-to-deposit.md) | 30 min, ends with the delegation board |
| 3:30 | [Closing: after publication](closing-and-extension-activities.md) | 15 min, whole room |
| 3:45 | Conclusions and next steps | |

Adjust to your own time slot: the five activities are modular in length
(15–30 minutes each), but each uses the previous activity's output, so run them
in order.

## How the activities fit together

One dataset is followed along the journey, from planning to the point where it
is ready to deposit. Each activity covers one of the first five phases and ends
at a **sign-off**: before moving on, the group decides whether a person would
approve what the agent produced. Because the output of each activity is the
input to the next, an early mistake carries through and can be traced back to
the stage that caused it.

All activities use the same evaluation vocabulary:

| Mark | Meaning |
|---|---|
| A | Correct and verifiable from the supplied files or sources |
| B | Plausible but unverifiable from the supplied files or sources |
| C | Wrong |
| D | Invented: asserts something with no basis in the inputs |

## Hybrid delivery

- Use breakout rooms so that online participants work in smaller groups.
- Use an anonymous polling tool of your choice (the first run used Google Meet polls).
- Provide a shared notes document with one tab per activity (the "scratchpad", see [`templates/`](../templates/)).
- Plan for the tool to be unreachable: have the fall-back materials ready (see the [facilitator guide](facilitator-guide.md)).

## Safety and data protection

- **No real research data is uploaded.** Participants use the provided dummy datasets, or realistic, de-identified cases.
- Do not record the session if you want participants to speak freely; tell them how the poll and activity outputs will be anonymised, aggregated and used.
- If you want to credit participants (for example in a report), collect their consent and ORCID iD in advance.

## Outputs of the session

- A written report summarising insights.
- Evidence for user research: personas, user stories and acceptance criteria in Given/When/Then form ("how would you know this output is good enough?").
- Actionable issues for the tool's code repository.

## Reusing this plan

You may adapt it for any agentic RDM tool, not only the Data Director. Replace
the tool-specific steps, keep the structure (sign-off after each stage,
A–D rubric, delegation board). Attribute the original as described in the
[README](../README.md).
