# Facilitator guide

## Roles
- **Lead facilitator:** runs the room, keeps time, plays the researcher in activity 4.
- **Delivery support (in person):** circulates between groups, helps with the tool.
- **Delivery support (online):** hosts breakout rooms and the polls, relays online groups' questions.
- **Organiser:** logistics, registration, consent and ORCID collection.

## Preparation checklist

- [ ] Confirm the tool works end to end for each activity. If DMP drafting or review is not working, activity 1 uses the fall-back DMP for every group.
- [ ] Prepare three or four scenarios with the full facilitator key, including a completed governance record and its built-in governance issue (see below).
- [ ] Print the action cards ([`cards/action-cards.md`](../cards/action-cards.md)) and set up the four-column board in the room and online.
- [ ] Prepare the scratchpad from [`templates/scratchpad.md`](../templates/scratchpad.md): one tab per activity, with a sign-off box (one sign-off line each for activities 1 and 2), requirements list, governance record, rubric and verification log.
- [ ] Run one scenario through all five activities on a staging deployment, timing each. Activity 1 holds the most; if it overruns, give every group the fall-back DMP to review.
- [ ] Prepare the introductory slides ([`slides/slides.md`](../slides/slides.md)).
- [ ] Prepare a polling tool and test it with online participants.
- [ ] Check network access for participants (for example VPN requirements) and publish instructions in advance.
- [ ] Tell participants in advance how their input will be used and attributed; collect ORCID iDs only from those who want credit.
- [ ] Remind participants: **no real research data**.

## Scenario design

Good test data does two jobs at once: it gives the agent a fair chance to look
excellent, and it sets traps where an over-confident agent fails visibly. Both
outcomes are useful, because participants learn from what goes right and what
goes wrong.

A scenario consists of:

1. **Scenario card** (given to participants): who the researcher is, the project, funder, journal, institution, how data will be collected, and the researcher's wishes (for example "deposit before the paper is published").
2. **Fall-back DMP** (for activity 1).
3. **Policy links** (funder, journal and institution policies that participants check against).
4. **Data folder** (activity 4). It must contain **no personal data**, and should include at least one trap, such as a proprietary file format, an undocumented unit, or an unexplained missing-value code.
5. **Facilitator key / crib sheet** (facilitators only): the true values for everything the agent might infer or invent, a completed governance record, and the built-in governance issue (for example a clash between a funder's licence requirement and the consent wording).

Sample datasets and imaginary experiments are at
<https://github.com/data-director-agent/sample-data>. Participants may also
bring their own *realistic, de-identified* cases, but never real research data.

> The scenario cards and facilitator keys used in the first run are not
> included in this repository version. Write your own following the
> specification above, so that participants have not seen the answers.

## Rubric for evaluating claims

See [`templates/rubric.md`](../templates/rubric.md). Every claim the agent makes
is marked A (correct and verifiable), B (plausible but unverifiable), C (wrong)
or D (invented). Ask groups to record how they checked each claim.

## Delegation board

The board in activity 5 has columns describing how much the agent should do
(the first run used: *Full delegation*, *Must approve*, *Never delegate*, plus
a column for cards not yet placed). Cards are placed twice: before and after
using the tool, so you can see which moved.

| Column | Meaning |
|---|---|
| Full delegation | The agent acts on its own. A person may check afterwards and undo it. |
| Must approve | The agent drafts or proposes. A person approves before anything takes effect. |
| Never delegate | A person decides. The agent explains the issue and points to the right person or team. |

## Evidence handling

- Polls and scratchpads are anonymised and aggregated before any report.
- Do not publish participants' names, group notes or screenshots without their consent.
- Do not store real research data. If a participant uploads some by mistake, stop, delete it and follow your institution's incident process.

## After the session

- Write a short summary report and post it to the relevant working group.
- File actionable code changes as issues on the tool's repository.
- Use the evidence for personas, user stories and acceptance criteria (Given/When/Then).
