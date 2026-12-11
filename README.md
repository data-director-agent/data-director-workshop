# Agentic AI for Research Data Management: workshop materials

[![DOI](https://zenodo.org/badge/doi/10.5281/zenodo.25061144.svg)](https://doi.org/10.5281/zenodo.25061144)

Open materials for a 3-hour hands-on workshop on agentic AI in research data
management (RDM), first run by the [Data Stewards Network](https://sheffield.ac.uk/library/research-data-management/data-steward-network)
at the University of Sheffield on 24 November 2026.

Participants try an agentic AI assistant (the [Data Director](https://doi.org/10.15497/RDA00157))
on realistic data stewardship tasks, judge each output as an experienced
practitioner, and decide where a human must stay in control.

- **Audience:** data stewards, digital research technical professionals, researchers
- **Length:** One day, about 25 people, in-person or hybrid
- **Prerequisites:** none (no coding)
- **Language:** English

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

## Licence

- Text, slides, templates, cards and metadata: [CC BY 4.0](LICENSE). Credit the authors and link to this repository.
- Any software or code: MIT, see [`LICENSES/MIT.txt`](LICENSES/MIT.txt). (This release contains no code.)

## Related

- [Data Director Blueprint (RDA)](https://doi.org/10.15497/RDA00157)
- [Global Community Consultation on Agentic AI (RDA)](https://doi.org/10.15497/RDA00151)
- [Ten simple rules for making training materials FAIR](https://doi.org/10.1371/journal.pcbi.1007854), which guided how this package is described and licensed

## AI usage declaration

This repository was prepared with the assistance of generative AI (Claude Code, Anthropic; model Claude Sonnet 5.5, with earlier drafting by other Claude models; used 2026). AI assisted with drafting and editing text, slides and repository files. All output was reviewed and validated by the human authors, who remain accountable for the content. No research data, personal data or synthetic data were provided to or produced by the tool. Prompt texts were not systematically recorded. This declaration follows the University of Sheffield's principles for using GenAI in research and innovation.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Issues and pull requests are welcome.
