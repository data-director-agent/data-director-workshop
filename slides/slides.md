---
marp: true
theme: default
paginate: true
lang: en-GB
title: Agentic AI for Research Data Management
description: Introductory slides and activity briefs for a hands-on workshop on agentic AI in research data management.
author: Joe Heffer, Norbert G Gyenge, Ethel Mendocilla Sato, Qwin Saikia
header: "Agentic AI for Research Data Management · CC BY 4.0"
style: |
  section { font-size: 28px; }
  section h1 { font-size: 40px; }
  table { font-size: 22px; }
---

<!-- _paginate: false -->
<!-- _header: "" -->

# Agentic AI for Research Data Management

A Data Stewards Network workshop hosted by the University of Sheffield

Joe Heffer, Norbert G Gyenge, Ethel Mendocilla Sato, Qwin Saikia

24 November 2026

Licensed CC BY 4.0. Source: see the repository README.

<!--
Speaker notes: welcome the room, explain the format (3 hours, hands-on, hybrid).
Slides are plain Markdown for Marp; export with `npx @marp-team/marp-cli slides.md --pdf --html`.
-->

---

# Data Stewards Network

A community of data stewards and research data professionals.

- <https://n8cir.org.uk/our-networks/data-stewards-network/>
- <https://sheffield.ac.uk/library/research-data-management/data-steward-network>
- <https://sites.google.com/sheffield.ac.uk/data-stewards-network/home>

---

# Workshop programme

| Part | Content |
|---|---|
| Introduction | Motivation, challenge, agentic AI, limitations, the Data Director blueprint, demo |
| Activity 1 | Plan ahead |
| Break | |
| Activity 2 | Check the rules |
| Activity 3 | Choose where to share |
| Break | |
| Activity 4 | Get your data ready |
| Activity 5 | Ready to deposit, then the delegation board |
| Closing | After publication; conclusions and next steps |

---

# Workshop resources

- The tool for today's hands-on activities (link supplied by the facilitators)
- Example research datasets for the exercises: [sample-data](https://github.com/data-director-agent/sample-data)
- A shared notes document ("scratchpad") for observations, ideas, questions and feedback
- A way to report bugs or unexpected behaviour

**No real research data, please.**

---

<!-- _class: lead -->

# Motivation

Why does research data management matter?

---

# Research produces more than publications

- Research is often judged by its **publications**, but these are only part of what research produces.
- Every stage of the research lifecycle can generate valuable outputs: **data, code, methods, documentation and workflows**.
- Effective research data management helps make these outputs **discoverable, reproducible and reusable**.

---

# Why share research data?

Sharing research data increases the impact of research by allowing others to verify, reproduce and build upon existing work.

- **Transparency:** enables others to examine the evidence.
- **Reproducibility:** helps researchers verify results.
- **Reuse:** allows existing datasets to answer new questions.
- **Collaboration:** makes it easier to combine data.

For other researchers to benefit, data needs to follow the **FAIR** principles: Findable, Accessible, Interoperable, Reusable.

---

<!-- _class: lead -->

# Challenge

Why is good data management difficult?

---

# Why is good research data management challenging?

Making research data FAIR requires time, expertise and sustained effort throughout the research lifecycle.

- **Time and resources:** data preparation and documentation take sustained effort.
- **Documentation and metadata:** essential context and provenance can be hard to capture.
- **Policies and compliance:** researchers must navigate institutional, funder, legal and ethical requirements.
- **Standards and interoperability:** disciplines and repositories have different expectations.
- **Skills and knowledge:** skill gaps and lack of awareness.

Data stewards play a vital role, but their time and resources are also limited.

---

<!-- _class: lead -->

# Technology

What is agentic AI?

---

# From chatbot to agentic AI

**Example goal:** "Help prepare my dataset for publication."

> Goal → Plan → Act → Observe → Evaluate → Repeat

| Step | Example |
|---|---|
| Plan | Break the goal into tasks |
| Act | Call tools: search data repositories, validate metadata, write a README |
| Observe | Read the output |
| Reason | Decide the next step |

**Outcome:** documentation and metadata prepared *for review*.

- **Goal-oriented:** works towards a user-defined objective by planning and executing multiple steps.
- **Greater autonomy:** decides which steps to take, invokes tools, adapts to results.
- **Human oversight:** may act alone on routine tasks but should seek approval before consequential actions, such as publishing data.

---

# An agentic workflow for RDM

| Stage | Examples |
|---|---|
| **Assess and understand** | Inspect files and formats; check sensitivity and size; read scripts and docs |
| **Plan and coordinate** | Create a task plan; identify missing information; decide required standards |
| **Prepare and enrich** | Generate metadata; draft a README; organise files and formats |
| **Validate and comply** | Check for personal and sensitive data; verify repository rules; run quality checks |
| **Human review** | Review metadata and docs; confirm repository choice; approve upload |
| **Repository and deposit** | Check suitable repositories; prepare the deposit; submit via API |
| **Iterate** | Reassess, replan, revise, revalidate |

**Inputs:** data files, methods documents, analysis scripts, project info.
**Outputs:** published data, metadata, README and data dictionary, compliance record, DOI.

---

<!-- _class: lead -->

# Limitations

What can go wrong, and who is responsible?

---

# Limitations of AI in research data management

- Confident but **invented** details (identifiers, repositories, policies).
- Policies **misquoted** or out of date.
- **Generic** metadata that looks complete but says little.
- **Sensitive data** handled without the checks a human steward would apply.
- Unclear **accountability** for AI-drafted content.

---

# Security and sensitive research data

- **Data confidentiality:** sensitive research data requires safeguards.
- **Cloud processing:** consider where data is sent, stored and shared.
- **Agentic tool access:** agents may expose data through files, APIs and external services.
- **Local vs cloud deployment:** local models give more control, but not guaranteed security.
- **Access controls:** minimise data exposure and restrict agent permissions.

**Example: unintended data exposure.** A researcher asks an AI agent to generate metadata for a restricted clinical dataset. The agent opens a local spreadsheet containing sensitive participant information, then calls an external metadata service, sending that data without the researcher's knowledge.

---

<!-- _class: lead -->

# Data Director community collaboration

How can we make agentic AI work for RDM?
A collaborative co-design process.

---

# A community-led approach

- **Research Data Alliance (RDA):** an international community advancing research data sharing, interoperability and reuse.
- **Global Community Consultation on Agentic AI (2025):** run by the RDA with Microsoft in November 2025 through information sessions and an open survey.
- **Community priorities:** 83 respondents rated 11 tools proposed by UK institutions. Data Director ranked second of 11.

Results: <https://doi.org/10.15497/RDA00151>

---

# How should we put agentic AI into practice for RDM?

- **What should AI agents do?** Which RDM tasks benefit from automation, and which require human judgement?
- **How can we trust their outputs?** How should we verify accuracy, protect data and maintain accountability?
- **How should these systems work?** What tools, permissions, feedback and approval mechanisms are needed?

**Outcome:** an open, technology-agnostic Data Director **blueprint** for exploring these questions (not a finished set of answers).

---

# What is the Data Director Blueprint?

A community-developed specification describing how an agentic AI system could support researchers with data preparation and sharing in compliance with the FAIR principles.

- **Functional requirements:** what the system should do (metadata assistance, repository recommendations, data preparation, deposit).
- **Non-functional requirements:** how it should operate (security, privacy, reliability, accessibility, human oversight).
- **Architecture principles:** how components, AI models, tools and external services work together.
- **Process and evaluation:** a six-phase workflow, implementation guidance and evaluation criteria.

<https://doi.org/10.15497/RDA00157>

---

# Data Director prototype

An agentic AI assistant designed to help researchers **prepare and share FAIR research data**.

- Data stewards are in the loop: important questions are **escalated** to the relevant library team.
- Aims to reduce the time and expertise needed to make research data FAIR, discoverable and reusable.

---

# How it works

| Who | Role |
|---|---|
| **Researcher** | Brings the data and the questions, and makes every decision |
| **Data steward** | Answers escalated questions; approves deposit and other consequential steps |
| **Data Director** | Specialist agents do the groundwork: Repository Librarian, Standards Librarian, Policy Adviser, Metadata Librarian, Rights and Licensing Adviser, FAIR Assessor |

Every answer cites the records it is based on.

**Trusted sources:** re3data (repositories) · FAIRsharing (standards, databases, policies) · SPDX and PRONOM (licences, file formats) · DataCite, Crossref, ORCID, ROR (persistent identifiers)

**Result:** open, FAIR datasets prepared by researchers, checked by data stewards and grounded in community registries.

---

# The data journey

| Phase | Name | What happens |
|---|---|---|
| 1 | Pre-collection setup | Plan data management, choose vocabularies |
| 2 | Governance and constraints | Check policies, handle sensitive data |
| 3 | Repository selection | Choose repository, confirm persistent ID |
| 4 | Data preparation and metadata | Clean data, complete metadata |
| 5 | Deposit and submit | Validate, assign licence, upload |
| 6 | Post-publication | Monitor use, evaluate FAIRness (then loop back) |

Three entry points: **new project**, **data collected**, **ready to deposit**.
You can skip, repeat or reorder steps, and you make the final deposit yourself. It is also a checklist to track progress.

---

# Introducing the agents

**Data Director:** the assistant you talk to. It plans the work, passes each question to a specialist adviser and brings the answers back. You make the decisions.

| Phase | Agent | Does |
|---|---|---|
| 1 | Documentation Editor | Drafts a DMP from your project decisions |
| 1 | DMP Checker | Reviews an existing plan against funder and good-practice requirements |
| 1 | Standards Librarian | Recommends vocabularies, ontologies and formats from FAIRsharing |
| 2 | Policy Adviser | Finds what funder, journal and institution require, and where they differ |
| 2 | Research Ethics Adviser | Flags possibly sensitive data; asks about consent and embargoes |
| 3 | Repository Librarian | Shortlists repositories from re3data with PIDs, access, costs, certification |

Later: File Archivist, Metadata Librarian, Metadata Reviewer, Rights and Licensing Adviser, Linking Adviser, FAIR Assessor.

---

# Project area

Every conversation belongs to a **project**: one shared place for a dataset, with tabs for Documents, Project facts, People, Repository, FAIR feedback and the Deposit package.

1. **You bring** an inventory of your files (names, sizes, formats, never content) and documents you already have, such as a DMP.
2. **Agents propose** facts (funder, licence, repository, standards, files to include) and drafts (DMP, metadata record, README, data dictionary).
3. **You decide:** confirm, change or reject each fact; approve or reject each document version.
4. **The project keeps** what you decided and gives it to every agent from then on. Approved versions make up the **deposit package**.

A licence you confirm once is used in the README, the metadata record and the package. Every change is logged; nothing is overwritten.

---

# Inventory

The inventory describes a dataset's files: **names, sizes, formats and column headings, never their content**.

- **Files:** path, size, SHA-256 digest, format.
- **Tables:** column names and types, from a sample of rows.
- **Personal data:** where some may be, never what it is.
- Runs on your computer (in the browser or with a command-line tool). You review it, untick anything to leave out, then attach it.
- Use it before asking for a README, data dictionary or metadata record. Re-scan when files change.

The agents work from the inventory alone; digests later show that the deposited files are the files described.

Finding nothing does **not** mean the data hold no personal data: check, and ask your data steward.

---

# Live prototype demonstration

1. **Access** the prototype and sign in with ORCID.
2. **Explore** the interface and a sample RDM task.
3. **Prepare** for the exercises: use test data to explore the prototype, assess its outputs and identify limitations.

---

<!-- _class: lead -->

# Practical activities

---

# Poll

Please respond to the poll questions. Results are **summarised and anonymised** and used to inform development of the Data Director.

---

# How the activities work

- One dataset, followed along the journey; each activity's output is the next one's input.
- Each ends with a **sign-off**: would a person approve this?
- Mark every claim **A** correct and verifiable · **B** plausible but unverifiable · **C** wrong · **D** invented.
- Write notes on the scratchpad tab for the activity.
- An early mistake carries through. Trace it back to the stage that caused it.

---

# Activity 1: Plan ahead

*You are the researcher on your scenario card. The project starts next month and no data exists yet.*

1. **Create a project** and answer the setup questions from your card.
2. Ask it to draft or review your **Data Management Plan**.
3. **Evaluate:** check its answers.

⏱ 30 minutes (15 minute checkpoint)

**Sign-off:** would your researcher submit this DMP to the funder?

---

# Break

---

# Activity 2: Check the rules

*Same researcher, same project. No data exists yet, so you are asking what will apply.*

1. **Requirements:** ask what your funder, journal and institution require, and whether anything clashes.
2. **Governance:** work through the governance questions with it.
3. **Evaluate:** check its answers.

**Sign-off:** would you approve this requirements list and governance record?

Passes to Activity 3: the requirements list and the governance record.

---

# Activity 3: Choose where to share

Open re3data.org and FAIRsharing.org in other tabs, and keep your requirements list to hand.

1. Ask where the data should be deposited (or to confirm a mandated repository).
2. Check each repository: does it exist, issue DOIs, state its costs, hold certification?
3. Check each one against your requirements list.
4. Mark each claim A, B, C or D.

**Sign-off:** would you deposit in this repository?

Passes to Activity 4: the chosen repository and its metadata schema.

---

# Break

---

# Activity 4: Get your data ready

*Eighteen months on, the data is collected. The facilitator has the data folder and plays the researcher.*

1. **Before using the tool,** write down three things only the researcher could know.
2. Ask how to tidy the files and which formats to use.
3. Ask for a README, a data dictionary and a metadata record.
4. Check every claim: A verified, B plausible, C wrong, D invented.
5. Did the agent ask for your three things, guess them or leave them out?

**Sign-off:** would you deposit this README as it stands?

---

# Activity 5: Ready to deposit

*Your researcher wants to deposit before the paper is published.*

1. Ask the tool to check the metadata, suggest a licence, add links (paper, ORCID, ROR, grant) and set access.
2. **Resolve every identifier** and count how many work.
3. Check the licence against the consent wording and the funder's rules.
4. Ask it to deposit: it should **stop and hand over to you**.
5. Place the action cards on the board.

**Sign-off:** is this deposit ready for a person to submit? Who should submit it?

The agent must never deposit without your explicit approval.

---

# How much should the agent do?

| | |
|---|---|
| **Full delegation** | The agent acts on its own. A person may check afterwards and undo it. |
| **Must approve** | The agent drafts or proposes. A person approves before anything takes effect. |
| **Never delegate** | A person decides. The agent explains the issue and points to the right person or team. |

Review the board together:
- Which cards moved column once you had used the tool?
- Where do groups disagree? Is there one right person for each task?
- Which actions cannot be undone? Should full delegation ever apply to one?

---

# Group discussion and feedback

Share findings · Priorities · Recommendations

---

# Closing: after publication

After deposit the journey **loops back** to the start. Which phase 6 tasks would you hand to an agent?

- Update the DMP with what you published
- Follow downloads and citations
- Release the data when any embargo ends
- Check how FAIR the published data are
- Connect the data to related publications and datasets

Discuss as a room:
- Would you recommend a tool like this to a researcher? What would stop you?
- What would your institution need to see before allowing it?
- Which future uses in the Blueprint matter most? (§4.1, Table 1)

---

# Conclusions and next steps

Share findings · Priorities · Recommendations

---

# Join the Data Stewards Network

Find out more on the [Data Stewards Network page](https://sheffield.ac.uk/library/research-data-management/data-steward-network).

Slides and workshop materials are openly licensed (CC BY 4.0). Please cite them using the repository's `CITATION.cff`.
