# Challenge 02: Technology in the Service of Humanitarian Relief and Crisis Management

**Event:** DevFest Algiers 2026 · **Organized by:** GDG Algiers
**Track:** Connected Relief: a coordination and statistics platform for relief work, and internet-free communication for distress calls and aid requests
**Authors:** Madani Mahdi, Mougari Aymen, Bouchoucha Mohamed Amine
**Target audience:** web and mobile developers, software and network engineers, UI/UX designers, and tech enthusiasts interested in humanitarian technology
**Related technologies:** APIs, databases, Bluetooth, Wi-Fi Direct, mesh networking (P2P), GPS, maps, JWT, RBAC

---

## Overview

Harness technology as a tool of mercy and solidarity, moving humanitarian relief from randomness to an organized response. Build a polished prototype (MVP) with two connected parts: a platform that coordinates associations and keeps accurate statistics, and a way for affected people to call for help and request aid **without internet**. How it is built is up to the team.

Without proper governance, relief efforts fragment: associations work in isolation without unified census data, stocks lack tracking for surplus and shortages (causing duplication or deprivation), communication networks collapse and isolate the stricken, affected people lack practical survival guidance, and volunteers are deployed without prior qualification or specialization, delaying aid when lives are measured in minutes.

## Problem statement

> How can we organize relief work so that aid reaches everyone entitled to it, fairly and without duplication, and make sure that people cut off from the internet can still call for help and ask for aid?

## What matters most

**Creative, innovative ideas, built on technology that is robust, secure and solid.** The ideas below are a starting point, not a checklist or a limit.

- **Creative and innovative:** look at the problem from an angle nobody has tried and offer something existing tools don't.
- **Robust and solid:** it works live, handles failure gracefully, and would survive real users in the field.
- **Secure:** the data of affected people is sensitive and must be protected from day one.

## The track: two parts, one goal

Getting the right aid to the right people, fast.

### Part A: Coordination and statistics platform (online)

Relief associations often work in isolation: the same family receives aid three times while another receives nothing, stocks expire in one warehouse while another runs empty, volunteers are sent where they are not needed. This part rests on two principles: **coordination** (associations complement rather than compete) and **accurate statistics** (everyone entitled receives their due, without randomness, duplication or exclusion). It is used by associations, field teams, volunteers and administrators.

Ideas to build on:
- **Unified beneficiary records:** one file per family with a unique ID (e.g. a QR code) and a log of aid received, preventing duplicate distribution and revealing families nobody has reached.
- **Needs monitoring:** field teams record and prioritize needs per family or area and update them after each delivery, so the remaining shortfall is always visible.
- **Smart inventory:** track food, tents and bedding, and medicines, with surplus/shortage indicators and expiry alerts so stock moves between associations before it spoils.
- **Volunteers by skill:** distinguish beginners from verified professionals (such as doctors) and assign tasks by specialty and need.
- **Coordination dashboard:** a map or list of affected areas, urgent needs, available stock and nearby volunteers.

### Part B: Communication without internet

In war and disaster zones, phone and internet networks are often the first to collapse, and the people who need help most become invisible. This part lets affected people send distress calls and aid requests **without any internet or phone network**, phone to phone, until the message reaches a relief team or civil protection.

Ideas to build on:
- **Device-to-device links:** real phone-to-phone connections over Bluetooth and/or Wi-Fi Direct, with no internet and no central server.
- **Multi-hop, store-and-forward:** requests hop across phones (show **at least 3 devices**) and wait on relay phones until a new device comes into range.
- **SOS and aid requests with location:** GPS coordinates, the person's condition, what they need (medical help, water, food, shelter) and a severity level, with distress calls relayed first.
- **Secure, reliable messages:** encryption and integrity checks, protection against duplicates and flooding, and a clear status and time for each request.

### How the two parts work together

A request for help is only useful if someone acts on it, and a coordination platform is only fair if it hears from everyone, including those cut off. For example:
- A family in a cut-off area sends an aid request. It travels from phone to phone until one device reaches the internet, then appears on the coordination platform as a new need, with its location and priority.
- An SOS arrives on the dashboard and the platform suggests the nearest volunteer with the right skills, or the association holding the needed stock.

These are examples, not requirements; a better way to connect the two parts is welcome.

## Technical foundations

The stack and architecture are free, but judges expect:

- **Secure accounts:** sign up / sign in with hashed passwords, token or session management, and input validation. Mesh-only features may use a local device identity instead of a server account.
- **Clear roles (RBAC):** e.g. association, volunteer, beneficiary, admin. Permissions are enforced at the server (or by cryptographic keys for serverless mesh features), not just hidden in the interface.
- **Security and data protection:** no secrets in code, least privilege, encryption where needed, protection against common attacks such as injection.
- **Solid data model:** a coherent schema that prevents duplication and inconsistent data.
- **Built for the field:** a simple interface usable under pressure, running on low-end phones, with **Arabic (RTL)** support at minimum. The communication part must work with **no internet at all**; the coordination platform may rely on a connection.

## Required deliverables

Three required deliverables, plus an optional Figma file for extra points.

1. **Well-documented GitHub repository.** Guides a judge from the first click to a running app: README with project summary, installation and run steps, libraries and tools used; **ready-to-use test accounts for every role**; an architecture diagram (also in the solution document).
2. **Solution document (4 to 5 pages max).** Short, specific and honest:
   1. *Existing solutions:* which tools exist locally or internationally (e.g. LMMS for relief registration, Bridgefy for mesh messaging) and their limits in a crisis like this.
   2. *What makes the solution special:* what is new, why it differs, the field scenario targeted and the gap closed.
   3. *System architecture:* diagram of main components and communication, including how help requests travel without internet and reach the platform; every major choice justified (stack, sync strategy, security model). A diagram the team drew and can explain is preferred over a generated one it can't.
   4. *Impact model:* who benefits and how (fairer, faster help; less duplication and waste), how it is sustained, how impact is measured.
   5. *Launch plan:* how it would be deployed in Algeria, based on real field information from relief associations and Civil Protection, and the first pilot (where, with whom, next steps).
3. **Video (3 to 5 minutes).** Show, don't tell: most of the time on the working product, what problem it solves, who uses it and how. A live demo beats a slideshow.
4. **Figma file (optional, +5%).** Key screens, user flows and the reasoning, showing how people under stress use the app.

**Official submission portal:** https://forms.gle/KKfpvCFQMewjzj9x8

## Evaluation

Scored out of 100%, plus up to 5% bonus for the Figma file.

| Criterion | What judges look for | Weight |
|---|---|---|
| **Justified solution that meets the need** | A real problem people on the ground face, not a showcase of technology; a simple feature a volunteer can use in seconds on a weak phone beats an impressive one nobody opens; every technical choice justified, robust and secure | 30% |
| **Creative and innovative ideas** | An angle others have missed; clearly what it does better or differently (innovation can be a simpler path or smarter use of limited resources); a smart link between coordination and offline communication | 20% |
| **Presentation** | Clear video and pitch; a live demo that works; the team can explain and defend what it built | 15% |
| **All deliverables respected** | Repository, solution document and video, submitted on time, complete, in the expected format | 20% |
| **Enablement principles** (see Hacker Guideline) | Autonomy · Distribution/Decentralization · Scalability & Integration · Safety · Alignment | 15% |
| **Bonus: UI/UX Figma file** | Thoughtful screens and flows designed for people under stress | +5% |

## Important notes

- **Quality over quantity:** one well-crafted, tested and working feature outweighs many incomplete ones. Features that don't work earn nothing.
- **Understanding over showmanship:** teams that grasp the real humanitarian situation are rewarded, not just the most complex technology.
- **Real integration:** coordination and communication should work together in one flow, not sit side by side as separate screens.
- **Data privacy:** using real personal data of affected people is strictly prohibited. Use realistic mock data only, and sanitize all sensitive information before sharing logs.
- **Code authenticity:** all core code must be written during the hackathon, with explicit disclosure of any open-source libraries or external tools. AI tools are welcome, but teams must be able to explain and justify everything they submit.
