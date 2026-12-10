# Closing activity and extension activities

## Closing: after publication (15 minutes, whole room)

**Journey phase:** 6 After publication.

Show the journey map for one group's project, completed to phase 5, and walk
through phase 6:

- Update your Data Management Plan with what you published
- Follow downloads and citations
- Release your data when the delay ends
- Check how FAIR your published data are
- Connect your data to related publications and datasets

Point out that the last phase loops back rather than ending. Then ask:

1. Which phase 6 tasks would you hand to an agent, and which need a person?
2. Would you recommend it to a researcher? Why or why not? What would stop you?
3. What would your institution need to see before allowing it?
4. Which "future consideration" uses of agentic AI matter most? (The Blueprint lists these in its section 4.1, Table 1.)

## Extension activities

Use these if time allows, as a warm-up, or as an alternative step within an
activity.

| Activity | Journey phase | Where it fits |
|---|---|---|
| Data set finder | 6 | Warm-up after the break; produces a resolution rate |
| Metadata generation | 4 | Already part of activity 4 |
| Metadata validation | 5 | Extension to activity 5 |
| Pre-deposit checklist | 2 and 5 | Already part of activities 2 and 5 |
| FAIR metric high score game | 6 | Alternative closing activity |
| Provenance and explainability | all | Ask groups to open the activity log at each sign-off |

### Data set finder (10 minutes)
Researchers should be able to link a dataset to its paper, grant, software,
ORCID iD and ROR. It is cheap to do and is what makes data findable in context.

*Brief:* ask the tool to find five related datasets and three related
publications for your dataset. Then resolve every single identifier it gives you.

*Capture:* the resolution rate, as a fraction. The facilitator collects these on
a flipchart or shared sheet as pairs finish, so the room sees the aggregate
immediately. This produces a hard number and tends to be the result people
remember. If the rate is high, that is a genuine and reportable strength.

### Metadata generation
Some researchers do not know what good metadata looks like, and will not write
it if it is a blank form. The tool should read the files, propose a record in the
chosen repository's schema, and suggest community vocabularies and open file
formats. If no suitable vocabulary exists, it should say so rather than quietly
using a generic one.

1. Before touching the tool, each pair writes down three things only a human could know about the dataset.
2. Work with the agent to produce a draft metadata record.
3. Go through the output field by field and classify each field A, B, C or D (see the [rubric](../templates/rubric.md)).
4. Compare the output with the three things: did the agent ask for any of them, guess at them, or omit them silently?

*Discussion:* can a non-specialist understand and act on the agent's explanations?

### Pre-deposit checklist
The tool must never deposit anything without explicit approval. It should also
pause for ethics approval, embargo status, possible personal identifiers and
sensitive-data constraints. It flags and stops, and does not try to anonymise
anything itself. Without this it is not safe to put in front of researchers.

### FAIR metric high score game
Take a real published record from a live repository and ask the agent to
improve it. Compare before and after using a deterministic FAIR evaluator tool
(for example the one at [ora.ox.ac.uk/FAIR](https://ora.ox.ac.uk/FAIR)).

### Provenance and explainability
Every agent action should be recorded (for example with PROV-O: the acting
human, the model, the date) with a plain-English explanation of why. The
Blueprint requires this across all six phases. It has to be built in from day
one, because it is what lets a researcher trust AI-drafted output and an
institution audit it.

### Metadata validation
AI-generated metadata tends to be plausible but generic. The tool should
validate against the schema (RO-Crate, JSON Schema and so on) and flag vague or
uncurated output for mandatory human review. This stops the tool from filling
repositories with polished rubbish.
