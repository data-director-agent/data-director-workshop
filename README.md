# Agentic AI for Research Data Management: workshop materials

Open materials for a 3-hour hands-on workshop on agentic AI in research data
management (RDM), first run by the [Data Stewards Network](https://sheffield.ac.uk/library/research-data-management/data-steward-network)
at the University of Sheffield on 24 November 2026.

Participants try an agentic AI assistant (the [Data Director](https://doi.org/10.15497/RDA00157))
on realistic data stewardship tasks, judge each output as an experienced
practitioner, and decide where a human must stay in control.

- **Audience:** data stewards, digital research technical professionals, researchers
- **Length:** 3 hours, about 25 people, in-person or hybrid
- **Prerequisites:** none (no coding)
- **Language:** English
- **Version:** 1.0.0

## What's here

| Path | Contents |
|---|---|
| [`docs/session-plan.md`](docs/session-plan.md) | Aims, learning outcomes, programme and timings, hybrid and safety notes |
| [`docs/activities/`](docs/activities/) | Five activity sheets, one per phase of the data journey |
| [`docs/closing-and-extension-activities.md`](docs/closing-and-extension-activities.md) | Closing discussion and optional extension activities |
| [`docs/facilitator-guide.md`](docs/facilitator-guide.md) | Preparation checklist, scenario design, evidence handling |
| [`templates/`](templates/) | Scratchpad, claim rubric, verification log, data dictionary |
| [`cards/`](cards/) | Action cards and delegation board |
| [`slides/`](slides/) | Slides as Markdown ([Marp](https://marp.app/)) |
| [`metadata/`](metadata/) | Machine-readable description (schema.org JSON-LD) |

Start with the [session plan](docs/session-plan.md).

## Reuse

Adapt freely for your own institution or tool: the structure (a sign-off after
each stage, an A–D rubric for claims, a delegation board) works with any agentic
RDM tool. The workshop needs scenario cards and facilitator keys; the
[facilitator guide](docs/facilitator-guide.md) explains how to write them. Sample
data: <https://github.com/data-director-agent/sample-data>.

Slides: `npx @marp-team/marp-cli slides/slides.md --pdf` (or `--html`).

**Safety:** never use real research data in the exercises.

## Cite

Please cite using [`CITATION.cff`](CITATION.cff) (GitHub's "Cite this
repository" button). A DOI is issued on each release via Zenodo.

> Heffer, J., Gyenge, N. G., Mendocilla Sato, E., & Saikia, Q. (2026).
> *Agentic AI for Research Data Management: workshop materials* (v1.0.0).

## Licence

- Text, slides, templates, cards and metadata: [CC BY 4.0](LICENSE). Credit the authors and link to this repository.
- Any software or code: MIT, see [`LICENSES/MIT.txt`](LICENSES/MIT.txt). (This release contains no code.)

## Related

- [Data Director Blueprint (RDA)](https://doi.org/10.15497/RDA00157)
- [Global Community Consultation on Agentic AI (RDA)](https://doi.org/10.15497/RDA00151)
- [Ten simple rules for making training materials FAIR](https://doi.org/10.1371/journal.pcbi.1007854), which guided how this package is described and licensed

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Issues and pull requests are welcome.
