# Challenge 01: Resilient Hospital Infrastructure for Algeria

**Event:** DevFest Algiers 2026 · **Organized by:** GDG Algiers
**Track:** Healthcare Technology & Distributed Systems
**Authors:** Fares Mezenner & Lyes Boudjabout
**Relevant technologies:** System Design, Distributed Systems, Privacy Preserving Technologies, Consensus Protocols, Open Source

---

## Overview

Build a standalone system for **one representative Algerian hospital**, covering its core operations, from admission and bed management to surgery, pharmacy, diagnostics and administration. Essential work must continue when another part of the hospital, or an outside service, goes offline.

At deployment, each hospital runs its own instance and participates as an **independent peer** in a distributed network. Participants must design how hospitals reach **consensus on the shared patient file**, including which updates are accepted and which version is current, **without a central authority** that creates or supplies the file.

- **Primary peers:** hospitals.
- **Secondary participants (limited access):** clinics, independent laboratories and pharmacies.
- **Exchanged data:** patient records, lab results, referrals, imaging summaries and care events, shared only with authorization.
- **Failure tolerance:** if a hospital goes down, surviving hospitals must still be able to retrieve the protected information they are authorized to use.

Teams should start by making **one hospital work well on its own**, with a clear system design and technical execution, as this is the main focus of the judges.

> AI tools may assist with software development, but the work is to understand the human problem, choose an approach that fits Algerian hospitals, and explain technical decisions. AI-generated claims must be verified, and **patient data must never be put into AI tools**.

## Operations scope

Participants model what a hospital needs to do, who performs each operation and how work passes between them. The operations below are examples; teams may add more, and must include extra operations required by their workflows (e.g. emergency intake, maternity care), recording assumptions about responsibilities and handoffs.

| Area | Operations |
|---|---|
| **Admission** | Identify or register the patient · record the admission · hand the encounter to the responsible care team · schedule visits and procedures · track beds, transfers and discharge |
| **Surgery** | Schedule procedures · track readiness and room availability · record handover to postoperative care |
| **Pharmacy** | Receive medication requests · track stock and dispensing · make fulfilment status visible to authorized care staff |
| **Laboratory** | Receive test orders and track specimens · let authorized staff verify and release results to the requesting team |
| **Radiology** | Receive imaging requests and schedule exams · track exam status · make reports and relevant imaging available to authorized staff |

Each required operation must be usable in the standalone hospital. Teams choose **one patient journey** for the end-to-end demonstration (for example, a referral from a sending hospital through the receiving hospital's admissions desk, including the lab result needed for the transfer), show how it connects work across operations, and explain what continues during an outage.

## System and demo requirements

### 1. Hospital system and network
Specify what one hospital can do on its own, what its departments must agree on, and what staff can safely do when that agreement is temporarily unavailable.

### 2. Agreeing on the shared patient file
- **Define the shared file:** how sites link records to the right patient, what stays local, what may be shared, and who may propose, read or correct each type of entry. Originating organization, author and version are preserved for shared updates.
- **Define how peers agree:** which hospitals take part in consensus, how updates are accepted and ordered, and when an update is final. Explain how agreement and authorized access survive a single-site failure, including where permitted copies are held.
- **Define isolation behavior:** an isolated hospital or department continues essential local work, queues updates needing peer agreement, labels possibly stale information and holds changes that cannot be safely confirmed. On reconnection, pending changes, retries and disputed identities or updates are reconciled.

### 3. Continuity demo
- **Hospital outage:** an isolated hospital or department keeps essential local work running during a crisis; each department stays flexible and working.
- **Isolation and recovery:** cut external access and interrupt a department dependency; show essential work continuing locally; reconnect and reconcile queued changes without duplicates; verify that agreed records and their audit history survive.
- **Normal consensus operation:** run a local workflow and an authorized cross-hospital handoff; show peers agreeing on an update, an unauthorized request being denied, and the audit trail.

The demo must be reproducible, using **synthetic records** and **separately stoppable hospital instances**. Teams document the failure simulated, what remained available, what was held, and how long recovery took, and identify any shared identity, hosting, routing or key service and explain how it avoids becoming a single point of failure.

## Understanding the handoff

Teams are expected to ground their design in the real problem:

- **Map the current workflow** using the brief, public hospital procedures or forms, official reports and documented cases; label assumptions and what a pilot would need to verify.
- **Locate the failure:** mark each role, its tools, the information it needs, the next owner and the point where work slows or stops; use a problem tree to separate causes from consequences.
- **Compare approaches** in Algeria and abroad (software, calls, paper forms, failed attempts).
- **Use the challenge authors** through the organizers to clarify questions; judges consider that learning as evidence of problem understanding.

## Design criteria

| Principle | What it means here |
|---|---|
| **Autonomy** | Assume a disaster leaves the hospital installation as the only digital system on site. Essential work continues without outside internet, cloud services or external identity providers. Each department can keep working independently. Prefer open-source components and state minimum power, equipment and local connectivity. |
| **Distribution and decentralization** | Hospitals are peers of one distributed system: consensus on the shared file, handling of patient identities and record versions, and protected data and authorized access surviving a single hospital failure without a central authority. |
| **Scalability and integration** | Portable across Algerian hospitals and comparable MENA settings: what is configurable per site, what needs integration, how adding hospitals affects performance and operations. Reuse standards such as HL7 FHIR where they fit. |
| **Safety** | A documented privacy and security audit is mandatory, covering every component, data exchange and third-party or AI tool, and showing how access is restricted and audited and how disclosure, tampering and loss are limited. |
| **Alignment** | Fits local values, resources and working conditions: patient confidentiality and dignity, languages users actually speak, varying digital literacy, limited computing power, slow or intermittent connectivity. |

### The privacy and security audit must record, for each component or data flow
1. The information touched
2. Who can access it and why
3. The main risks
4. The controls implemented
5. How the controls were tested
6. What risk remains

## Submission

**A. Well-documented repository.** README explaining the problem and linking the solution document and video, with prerequisites, installation and configuration, synthetic fixtures, peer enrollment, and instructions for normal operation, outage and recovery. Also an architecture diagram, the privacy and security audit, dependencies/credits/license, and practical instructions for backups, restores and basic troubleshooting.

**B. Solution document (up to 4 pages).** Written primarily in the team's own words, in Arabic, English or both. Five sections, in order:
1. **Problem scoping:** setting, people and handoff chosen; cause, impact, evidence, assumptions, and why the team focused there.
2. **Existing solutions:** approaches in Algeria and abroad, where they fall short, what the team learned.
3. **What is new:** what improves this context and why; architecture, how hospitals agree on the patient file, trade-offs.
4. **Impact:** an impact model linking the build to changes for patients and staff, values protected, economic effect and sustaining resources, with assumptions, a baseline and a measure.
5. **Let's launch:** first hospital and peer setting for a pilot, who owns each step, approvals and resources needed, and how to decide to proceed or stop.

**C. Video (3 to 5 minutes).** Motion design or phone film: the problem and existing approaches, the core patient journey and an outage, expected impact and the first launch step. Clear audio, subtitles and synthetic examples.

**Clean-install check before submitting:** a teammate follows only the README to install a hospital instance, add peers, run the sample journey and repeat the outage and recovery.

## Judging

Each criterion is rated 0 to 5, multiplied by its weight and divided by 5, for a score out of 100.

| Criterion | What is assessed | Weight |
|---|---|---|
| System design and technical execution | One hospital runs its core operations reliably alone; local workflows connect; essential work continues during disruption; controls from the audit are enforced | 35% |
| Distributed architecture | Consensus on the shared file; protection of agreed data; isolation, site failure and recovery | 25% |
| Completeness and deployment readiness | Runnable installation covering required operations, peer enrollment instructions, reproducible demo; setup, recovery, support and training for a pilot | 25% |
| Problem, impact and innovation | Well-scoped challenge informed by existing approaches and author exchanges; who benefits; how a pilot would measure the outcome | 10% |
| Usability and communication | Staff can act on the information they need; reviewers can run the repo, follow the document and understand the video | 5% |

## Resources

- [HL7 FHIR overview](https://www.hl7.org/fhir/overview.html)
- [The Raft consensus algorithm (paper)](https://raft.github.io/raft.pdf)
- [Local-First Software, Ink & Switch](https://inkandswitch.com/essay/local-first/)
- [Algerian Law 18-07 on personal data protection (2018 text, French)](https://www.joradp.dz/FTP/JO-FRANCAIS/2018/F2018034.pdf)
- [Overview of Algerian data protection rules, including 2025 amendments](https://www.gide.com/en/news-insights/protection-of-personal-data-focus-on-algerian-regulations/)
