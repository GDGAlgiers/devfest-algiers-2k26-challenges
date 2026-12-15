# Challenge 03: Algerian Legal Workbench

**Event:** DevFest Algiers 2026 · **Organized by:** GDG Algiers
**Track:** Algerian Legal Workbench
**Author:** Chamel Nadir Bouacha · **Version:** V4
**Format:** teams of 4, onsite · **Relevant technologies:** any language, model, framework or interface

---

## Overview

Build an **Algerian legal workbench**: an AI that answers questions about Algerian law, checks the documents people bring, drafts new ones, and proves every claim with the exact text and article of the **Journal Officiel** (JORADP), the official gazette. It works in **French and Arabic**, from the issues published since 2020.

Picture the tool a young lawyer, a founder or an HR manager would open every morning:
- They **ask** what the law says.
- They **drop in** a contract or internal policy, and it reports what is missing, what goes against the law and how to fix it, each point tied to its article.
- They **describe** a document they need, and it writes a draft whose every obligation points to its source.
- Whenever they doubt, **one click** shows the gazette page the claim comes from.

No legal background is needed: everything participants need is in the texts themselves.

## Context

Every Algerian law, ordinance and decree is published in the Journal Officiel, in Arabic and French, thousands of pages a year, in several issues a month, each issue holding many texts divided into articles. How the gazette is organised, and how to read it reliably, is part of the challenge.

For most people the law is hard to reach: finding the right issue among hundreds, opening a long PDF, and reading texts written for lawyers. Large language models promise answers in seconds, but a legal answer is only worth something if it is **right and checkable**. An assistant that sounds confident and is wrong, or cannot say where its answer comes from, is worse than none.

## Problem statement

- **The problem:** the law is public but hard to reach: spread over hundreds of issues, in long PDFs, in two languages, written for lawyers.
- **Why it matters:** wrong legal answers can cost people money or rights when they sign contracts, write notices or run a business.
- **Limits of existing solutions:** a chatbot can give a fluent answer without a source, or cite one that doesn't support the claim; manual search takes hours, even for lawyers.
- **Expected outcome:** a workbench that answers, checks and drafts in French and Arabic, with every claim tied to the exact text and article and one click from its gazette page.

## Objectives

| Objective | Description |
|---|---|
| **Collect** | Build a trustworthy collection of Journal Officiel issues from **1 January 2020 to 30 November 2026**, downloaded from www.joradp.dz |
| **Ask** | Answer questions in the language asked, each answer tied to its text and article |
| **Check** | Hold a user's document against the law; report what is missing and what goes against it, each point with its article and a fix |
| **Draft** | Write a new document from a short brief, every obligation pointing to its source |
| **Prove** | Keep every claim one click from its gazette page |
| **Measure** | Test on the team's own questions with known answers, and perform on a task file never seen |

## Functional requirements

### Core
- **Gazette collection:** issues from 1 Jan 2020 to 30 Nov 2026 from www.joradp.dz, plus the scripts that rebuild the collection. No older issues and no consolidated texts.
- **Grounded answers:** answers in French and Arabic, each with the text (type and number), the article relied on, and the IDs of the collection passages used.
- **Agentic workflow on documents and briefs:** multi-step work on the task file's documents and briefs: right findings, right articles, a usable output. The system should act, not only reply: take several steps on its own and show its work.
- **Run command:** one command, named in the README, of the form `run tasks.json answers.json`, run from the repository root on the team's own laptop. Internet and the team's model APIs are available. **45 minutes** from receiving the task file to send back `answers.json`.
- **Interface and proof:** a clear interface where every claim is one click from its source.

### Advanced (optional)
- **AI gateway (bonus +10, outside the 210 points):** one setting changes the model provider and model; works with at least one hosted API and one local model, with the README showing both. The technical jury may re-run the task file with a model the team did not choose.
- **Innovation (10 of the 210 points):** anything that helps a real person understand and use Algerian law, built on the same grounded core.

## Technical specifications

How the workbench works inside is up to each team. The jury sees the outside: an input never seen (question, document or brief), a usable output (answer, findings or draft) with its text and article, and the gazette page that proves it.

**Required:** a public repository under **MIT or Apache-2.0**, with a README that names the run command and lists every model and paid API used and roughly what it cost.
**Allowed:** any tool, model or framework. A general LLM may read, translate, rewrite or write, but the **legal content of an answer must come from the team's own collection**.
**Optional:** an AI gateway, for a bonus.

### Data and integration

**Source:** only the official Journal Officiel site, www.joradp.dz. No dataset is provided.

**Task file (input):** a JSON list. Each task is a question, a document with an instruction, or a brief. Documents sit in a `files/` folder next to the task file, as PDF or Word. A sample task file, `samples.json`, is shared at kickoff.

```json
[
  {"id": "q01", "question": "…"},
  {"id": "d01", "document": "files/d01.pdf", "instruction": "…"},
  {"id": "b01", "brief": "…", "instruction": "…"}
]
```

**Answer file (output):** a JSON list, one object per task. `answer` holds the answer, the findings or the draft; `refused` is true when the workbench declines; `citations` lists the text (type and number) and article relied on; `passages` lists the IDs of the pieces of the team's own collection used.

```json
[
  {
    "id": "q01",
    "answer": "…",
    "refused": false,
    "citations": [{"text": "…", "article": "…"}],
    "passages": ["…"]
  }
]
```

Answer every task id once, in the language of the task. To decline, set `refused` to true and leave `citations` empty. An answer file that does not parse scores zero.

### Security
Users may bring their own documents, but the law must still come from the team's collection. Build and demo with **fictional documents only**, never real personal data.

## Constraints and rules

- **Time window:** gazette issues from 1 Jan 2020 to 30 Nov 2026 only; no older issues, no consolidated texts.
- **One source:** only the official Journal Officiel site may feed the workbench. No other site, dataset or legal database.
- **Reference date:** answers are judged against the Journal Officiel as published up to 30 November 2026.
- **Any tool or model:** list every model and paid API in the README, with roughly what it cost.
- **Open source:** public under MIT or Apache-2.0 when coding stops. Push the code and the scripts that rebuild the collection, not the downloaded PDFs.
- **Measure, don't guess:** write your own questions with known answers and measure on them.
- **Depth over feature count:** a workflow that is right beats three that are not.
- **Timeline:** kickoff Thursday 10 December at 20:00; coding stops Saturday 12 December at 12:00.

## Expected deliverables

- **Source code and repository**, public under MIT or Apache-2.0, with the collection rebuild scripts.
- **Working application or prototype** with the run command named in its README.
- **Technical documentation:** a README that works, listing every model and paid API and rough cost, plus a **one-page approach note**: what was tried, how it was measured, what did not work, and which readings shaped the choices.
- **Answer file:** `answers.json` for the task file sent when coding stops, returned within 45 minutes.
- **Final demonstration** to the presentation jury, which tries the workbench freely. Final deliverables will be specified in another announcement.

## Evaluation criteria

*Proposal: final weights are set with the organisers across all challenges. Scores are out of 210.*

| Criterion | Description | Points | Jury |
|---|---|---|---|
| Question round: answers | Correctness against a key | 45 | Technical |
| Question round: citations | Cited text and article match the key | 15 | Technical |
| Agentic workflow | Multi-step work on documents and briefs: right findings, right articles, a usable output | 40 | Technical |
| Your collection | How complete and trustworthy the gazette collection is | 20 | Technical |
| French and Arabic | How well it serves French and Arabic speakers | 15 | Presentation |
| Interface and proof | Every claim one click from its source | 15 | Presentation |
| Innovation | Anything that helps a real person understand and use Algerian law, built on the grounded core | 10 | Presentation |
| Method and evidence | The approach note | 10 | Technical |
| Code quality and README | Readable code, a README that works, reproducible results | 10 | Technical |
| Final deliverables | To be specified | 30 | Presentation |
| **Total** | | **210** | |
| Bonus: AI gateway | | +10 | Technical |

A tie is broken by the agentic workflow points.

## Testing and validation

When coding stops, every team receives a task file in the format above: questions in French and Arabic, and documents and briefs to work on, none seen before. The team runs its command and sends back `answers.json` within 45 minutes, then presents to the presentation jury.

- **Functional validation:** answers graded against a key; citations scored separately on whether text and article match; documents and briefs judged on right findings, right articles and a usable output.
- **Edge cases:** the workbench must work on any input about the law in scope, not only those tried.
- **Source checks:** the technical jury may ask a team to open any passage ID.
- **Reproducibility:** the technical jury re-runs the code with the models named in the README and checks it reproduces what was sent.
- **Demonstration:** the presentation jury tries the workbench freely.

## Resources and references

The one source, and five papers on telling a grounded answer from a fluent one. Read them before prompting.

- Journal Officiel of the Algerian Republic: https://www.joradp.dz
- Liu, Zhang & Liang (2023). *Evaluating Verifiability in Generative Search Engines.* Findings of EMNLP. doi:10.18653/v1/2023.findings-emnlp.467
- Gao, Yen, Yu & Chen (2023). *Enabling Large Language Models to Generate Text with Citations.* EMNLP (sections 2, 3, 6). doi:10.18653/v1/2023.emnlp-main.398
- Min et al. (2023). *FActScore: Fine-grained Atomic Evaluation of Factual Precision in Long Form Text Generation.* EMNLP. doi:10.18653/v1/2023.emnlp-main.741
- Koreeda & Manning (2021). *ContractNLI: A Dataset for Document-level Natural Language Inference for Contracts.* Findings of EMNLP. doi:10.18653/v1/2021.findings-emnlp.164
- Abu Shairah et al. (2025). *ALARB: An Arabic Legal Argument Reasoning Benchmark.* ArabicNLP. doi:10.18653/v1/2025.arabicnlp-main.32

## Submission

- **Format:** a public Git repository under MIT or Apache-2.0, and `answers.json` for the task file within 45 minutes of receiving it.
- **Required information:** repository URL, run command, every model and paid API used with rough cost, and the approach note in the README.
