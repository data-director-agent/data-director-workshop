# Activity 4: Get your data ready

**Journey phase:** 4 Get your data ready · **Time:** 30 minutes · **Group size:** 3–5

**Steps on the journey:** tidy and version your files; save your data in open formats; write a README and a data dictionary; choose the metadata standard to follow; confirm the standard terms you will use; fill in the description of your dataset.

## Why
Poor documentation is one of the main reasons data cannot be reused. An agent
can infer file structure, field names and basic descriptions. It cannot know
units, missing-value codes, variable definitions or collection methods: those
must come from the researcher.

## Objective
Identify which parts of a README, data dictionary and metadata record an agent
can infer from the files and which only the researcher can supply, and catch
plausible-but-wrong content.

## Brief
Eighteen months have passed and the data has been collected. The facilitator,
who plays the researcher, gives you the data folder. **Before using the tool,
write down three things about this dataset that only the researcher could
know.** Then ask the tool to suggest how to tidy the files and which formats to
use, and to draft a README, a data dictionary and a metadata record for the
chosen repository.

The dataset contains no personal data (a requirement of the scenario design).

## Exercise
1. Write down the three things only a person knows.
2. Ask for file and format suggestions. Did it spot the proprietary format?
3. Ask for the README, data dictionary and metadata record.
4. Check each claim against the files and the facilitator's crib sheet. In the verification log ([`templates/verification-log.md`](../../templates/verification-log.md)) mark each claim A, B, C or D, with a one-line note on how it was checked.
5. Mark any claim that is wrong because of an earlier stage (a field required by the wrong repository, a term the DMP never chose), so the error is attributed to that stage.
6. Compare with your three things: did the agent ask for them, guess them, or leave them out?
7. Now that the data exists, check the sensitive-data row of the governance record against the files and the crib sheet. Does the plan's assumption still hold?

## Sign-off
Would you deposit this README as it stands?

## Outputs (per group)
- Draft README in Markdown
- Data dictionary table with columns: variable, type, unit, missing-value code, definition, source of information (inferred / supplied / unknown) ([`templates/data-dictionary.csv`](../../templates/data-dictionary.csv))
- Verification log, each claim marked A–D with a one-line note
- The sign-off

## Action cards
Rename files · Convert to an open format · Draft a README · Fill in data dictionary fields · Choose a metadata standard.

## Discussion prompts
- What was still unknown, and who would have to supply it?
- What did the agent get wrong, and would you have caught it without the crib sheet?
- Who is accountable for the README once it is deposited: the agent's user, the researcher or the repository?
- Is drafting documentation with AI an unsolved problem, a solved one, or solved only with heavy human checking?
