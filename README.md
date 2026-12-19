# Elói Ramos

**Forward deployed engineering · AI systems engineering · Agentic development**

I build software for work where a wrong action is expensive: orders that must not be sent twice, and figures that must be explained years later. I take a problem from an unclear operational need to a running, tested and documented system, using AI where it helps and keeping people in charge of the decisions that matter.

Agentis Studio is my professional brand.

---

## Featured Engineering Projects

Two complete systems, built end to end and open to inspection. Both are portfolio projects, not commercial products: LegacyBridge runs against simulated legacy systems for a fictional client, and LEXCARB uses synthetic data.

<br>

<a href="https://github.com/EloiRamos/legacybridge-platform"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/legacybridge-logo-dark.svg"><img src="assets/legacybridge-logo-light.svg" height="36" alt="LegacyBridge"></picture></a>

### Safe order operations across two legacy systems

An operations platform that places orders in two older systems with very different limits: one cannot recognise a repeated order, the other may never confirm one. LegacyBridge puts a single approved workflow in front of both, with an AI assistant that can look things up and prepare drafts but cannot act.

<a href="https://github.com/EloiRamos/legacybridge-platform/blob/main/docs/portfolio/screenshots/05b-unknown-order-detail.png"><img src="assets/legacybridge-unknown-outcome.png" width="100%" alt="LegacyBridge order page after a lost acknowledgement. A banner says it is not known whether the order was booked. Below it, an order journey and two panels separate what was observed from what is not known."></a>

*An order whose confirmation never arrived. The console separates what was observed from what is not known, and offers only the actions that are permitted.*

**Key capabilities**

- **No blind retries.** Each authorization allows one hand-off. An uncertain result stays visible until it is checked or a person decides.
- **Approval of exact content.** A second person approves one specific version, and the server enforces it.
- **Bounded AI assistance.** Seven read tools and two drafting tools. None can approve, submit or resend.
- **Independent audit.** Events are hash-chained and can be verified without the application.

**Verified evidence**

| Check | Result |
|:--|:--|
| Backend test suite | 1,578 passed, reproduced in a separate AI-assisted review |
| Fault and recovery scenarios | 18 of 18, in two consecutive runs with identical outcomes |
| Live conformance with both simulators | 32 of 32 |

**Built with** Python, FastAPI, PostgreSQL, React, TypeScript, Docker

[Source code](https://github.com/EloiRamos/legacybridge-platform) · [Case study](https://github.com/EloiRamos/legacybridge-platform/blob/main/docs/portfolio/CASE_STUDY.md) · [Video](https://youtu.be/8KhG-c1BBUc) · [Architecture](https://github.com/EloiRamos/legacybridge-platform/blob/main/docs/architecture/ARCHITECTURE.md) · [Verification record](https://github.com/EloiRamos/legacybridge-platform/blob/main/docs/evidence/VERIFICATION.md)

<br>

---

<br>

<a href="https://github.com/EloiRamos/lexcarb-cbam"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/EloiRamos/lexcarb-cbam/v0.9.0/assets/identity/lexcarb-identity-v1.0/lexcarb-wordmark-white.svg"><img src="https://raw.githubusercontent.com/EloiRamos/lexcarb-cbam/v0.9.0/assets/identity/lexcarb-identity-v1.0/lexcarb-wordmark.svg" height="38" alt="LEXCARB"></picture></a>

### Carbon border reporting that can be traced and reproduced

A reporting workspace for the EU Carbon Border Adjustment Mechanism (CBAM). LEXCARB takes declared emissions data through calculation, declaration, filing and sign-off to a final evidence package, and keeps the link from every reported figure back to its source. The application itself uses no AI.

<a href="https://github.com/EloiRamos/lexcarb-cbam/blob/main/docs/assets/screenshots/workspace.webp"><img src="assets/lexcarb-export-workspace.png" width="100%" alt="LEXCARB export workspace. Six numbered steps run from import to export. Below them, a selected filing shows its calculation reference, timestamp, integrity hash and the export package formats."></a>

*The export step. The selected filing carries its source calculation, timestamp and integrity hash into a package of five formats.*

**Key capabilities**

- **Reproducible calculations.** Inputs, units, steps and results are stored together, so a figure can be recalculated.
- **Sign-off on one exact filing.** An evidence package needs a recorded approval for that specific filing.
- **History that stays.** Corrections are added as linked records. Earlier entries are never overwritten.
- **Two ways to run it.** A full local setup with Docker Compose, and a read-only public demo in the cloud.

**Verified evidence**

| Check | Result |
|:--|:--|
| Automated test suite | 1,099 passed in [public CI](https://github.com/EloiRamos/lexcarb-cbam/actions/runs/50428686986) |
| Safety controls removed on purpose | 18 of 18 removals caught by the tests, on the pre-release baseline |
| Repeated export of the same filing | Byte-identical ZIP archives |

**Built with** TypeScript, Node.js, React, PostgreSQL, Supabase, Docker

[Source code](https://github.com/EloiRamos/lexcarb-cbam) · [Case study](https://github.com/EloiRamos/lexcarb-cbam/blob/main/docs/case-study.md) · [Video](https://youtu.be/o8CiLseIHJo) · [Live demo](https://lexcarb.vercel.app) · [Website](https://lexcarb.agentisstudio.com)

<br>

---

## Technical Expertise

| Area | What I work with |
|:--|:--|
| **AI systems** | Tool-using assistants, permission limits, human approval, scripted and live model evaluation, prompt-injection testing |
| **Agentic development** | Written specifications for coding agents, acceptance gates, separate review agents, evidence for each release |
| **Backend and data** | Python, FastAPI, Node.js, TypeScript, PostgreSQL, Supabase |
| **Integration** | HTTP and file-based legacy systems, uncertain outcomes, reconciliation, simulators for testing |
| **Frontend** | React, TypeScript, Vite |
| **Quality and delivery** | pytest, Vitest, Playwright, Docker, GitHub Actions |

## Engineering Approach

1. **Start with the operation.** Understand who does the work, what goes wrong and what a mistake costs before choosing a design.
2. **Turn needs into testable rules.** Each important requirement becomes a control, and each control is tested, including what happens when it is missing or misused.
3. **Keep authority with people.** AI can read, draft and suggest. Approval is a separate step, enforced by the system.
4. **Show the evidence and the limits.** Results are published with how they were obtained and what was not checked.

Both projects were developed with AI assistance and then reviewed separately, also with AI. For LEXCARB, I set the requirements, scope and acceptance criteria and made every release decision, while coding agents implemented and tested the system.

## Contact

[LinkedIn](https://linkedin.com/in/el%C3%B3i-ramos) · [contact@agentisstudio.com](mailto:contact@agentisstudio.com) · [GitHub](https://github.com/EloiRamos)
