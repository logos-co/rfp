---
id: RFP-000
title: Project Title
tier: XS/S/M/L/XL
status: open/closed
category: Developer Tooling & Infrastructure / Applications & Integrations / Ecosystem & Community Enablement
dependencies:
  # Hard dependencies only: RFPs, Lambda Prizes (LP), platform
  # features, or R&D items (tracked in logos-co/journeys.logos.co)
  # that must complete or exist before this RFP can be contracted or
  # delivered. Use canonical IDs (RFP-XXX, LP-XXXX).
  # Keep entries after they are delivered for traceability. Each entry
  # must also be explained in the Platform Dependencies section of
  # the body. If the RFP is standalone, use an empty list:
  # `dependencies: []`. Soft dependencies (nice-to-have, stubbable, or
  # better-once-available) are described in the body only, not here.
  - id: RFP-XXX
    reason: short reason this RFP depends on it
  - id: LP-XXXX
    reason: short reason this RFP depends on it
---

<!-- Don't forget to add this RFP to the table in README.md (between RFP_TABLE_START / RFP_TABLE_END markers) -->

# RFP-000 — Project Title

> **Note.** This document describes an outcome that may benefit the Logos
> ecosystem. It is a proposal rather than an instruction. Its requirements
> reflect the technical compatibility with the Logos technology stack and are
> the criteria against which proposals and milestones are evaluated. Logos makes
> no representation as to the legal or regulatory treatment of this document or
> any implementation of it in any jurisdiction.
>
> Teams implementing it are solely responsible for (i) assessing the risks and
> implications of what they build; (ii) obtaining their own professional advice;
> and (iii) for complying with any legal and regulatory requirements that apply
> to them. Software developed under the Program is published and maintained by
> its developers, not by Logos.
>
> Anyone who chooses to deploy, host, operate or use software developed under
> the Program, whether or not they were awarded a grant under the Program, does
> so at their own risk and is solely responsible for complying with any legal or
> regulatory requirements that apply to them. See the
> [Terms & Conditions](../TERMS_AND_CONDITIONS.md).
>
> Deploying the software described in this RFP, operating any service based on
> it, or carrying on business through it may amount to regulated activity in
> some jurisdictions, including where it involves holding or managing users'
> assets or providing services to others. Whoever conducts any such activity
> does so as principal, in their own name, and is solely responsible for
> assessing its regulatory treatment, including any licensing, registration,
> sanctions or anti-money laundering obligations that may apply to them. Logos
> does not make any representation, provide any advice or assume any
> responsibility in respect of any such determination or compliance.

## 🧭 Overview

Define the required software broadly, in 4–6 sentences. This is the only part
needed for first publication. Do not write a detailed specification.

Explain things like:

- What needs to be built, in one sentence (e.g. "verify Ethereum state on LEZ")
- Why it matters
- How it strengthens the Logos ecosystem
- The type of team likely to succeed
- The LEZ testnet version the LEZ program is delivered for (currently testnet
  0.4)

## 🔥 Why This Matters

Provide ecosystem context in 4-6 sentences.

Explain things like:

- Why this RFP is critical in the success of the Logos ecosystem
- How can this RFP unlock user or developer adoption
- How can this RFP enable liquidity
- How can this RFP improve privacy guarantees
- How can this RFP reduce technical barriers

Builders want to understand the impact of the RFP towards the success of Logos
ecosystem.

## 🎯 Desired Properties

Included at first publication (RFP outline). A short list of high-level
properties the software should have, with no design behaviour. Examples:
immutability, isolation, support for concurrent instances, privacy, trust
assumptions.

Keep it to what is known today. Unknowns go to the Open Questions section below.

## 🧩 Design Decisions and Technical Constraints

Added or extended as Logos learns the domain from research and applicant
interviews. List the design decisions that shape the delivery, and any criteria
that came out of discussions. Update this section publicly as they change.

Constraints can be a way to express a desired property more precisely. For
example, "trustless asset holding" becomes "no multi-sig or committee
custodians".

### Platform Dependencies

Explain each entry of the `dependencies` list in the frontmatter: what the RFP
needs from it, and why. Soft dependencies (nice-to-have, stubbable with a
placeholder, or merely better once available) are described here only. If the
RFP is standalone, remove this subsection.

## ❓ Open Questions

Design, product, protocol and other questions that remain open, including where
several paths have been identified. Listing them enables applicants to address
them by proposing technical solutions, or an approach to defining a solution.

Write them as a numbered list of questions. Optional features and other
non-mandatory requirements are also worded as questions, not as soft
requirements. Cross-reference them where relevant, e.g. "see Open Question 1".

Applicants are expected to give their approach and position on each open
question in their roadmap.

## 🧗 Design Challenges

Technical design challenges the applicant is expected to consider and address in
their proposal. Write each as a bold-labelled bullet, e.g.
`- **Label:** challenge`.

## ✅ Technical Request

<!--
Added when the RFP requirements are defined, not at first publication. Leave this section out until then.

This is not a FURPS list and does not describe a specific design behaviour. List the final high-level properties, with specific criteria regarding implementation where they matter, such as trust assumptions, privacy, and architecture. Each item should be something an applicant can commit to and a reviewer can check. Number the items (01, 02, ...) so that they can be cross-referenced, e.g. "Technical Request item 05". Suggested last item: "Every requirement in this section has at least one corresponding test."
-->

These are subject to changes as we progress with the RFP selection process.

### Standard Deliverables

These deliverables are usually expected from most RFP. Exact commitment will be
reviewed in the last phase of the RFP selection process.

01. A Logos core module with a contract API that contains the core business
    logic, to enable other parties to build their own clients and interact with
    the on-chain program (if any). It runs headless in Logos Core.
02. A Logos mini-app GUI with local build instructions, downloadable assets,
    loadable in Logos Basecamp.
03. All produced modules published in a catalogue, available for users to
    install in Basecamp and `logosctl`.
04. A CLI using the Logos Core headless framework and the core module. It may
    have fewer features than the GUI mini-app but must support all essential
    operations.
05. An IDL for the LEZ program, using [SPEL](https://github.com/logos-co/spel).
06. Documented compute unit usage of each operation (LEZ's per-transaction
    compute budget may change during testnet).
07. The LEZ program is delivered for LEZ testnet 0.4: it is deployed and tested
    on LEZ testnet 0.4.
08. Any other Logos component used as a dependency, including Basecamp, uses the
    testnet 0.4 release.
09. If a LEZ program is delivered, end-to-end integration tests run against a
    LEZ sequencer (standalone mode) with `RISC0_DEV_MODE=0` and are included in
    CI.
10. CI is green on the default branch.
11. A README documents end-to-end usage: deployment steps, program addresses,
    and step-by-step instructions for interacting with the program via CLI and
    mini-app.
12. Documentation in repo for the core module, covering the developer
    integration journey, including an API reference.
13. Documentation in repo for the CLI, covering the core operator/user journey.
14. Figma designs or equivalent for all GUI artifacts.
15. A privacy and anonymisation properties document covering: what on-chain
    state and transaction data is visible to observers; what data is protected
    when the private account path is used; trust assumptions, specifying which
    guarantees are enforced by the on-chain program and which depend on correct
    client behaviour; and what happens if a user bypasses the expected
    interaction path.
16. A design decision log in repo recording each major design decision and
    choice: the context, the options considered, the option chosen, and the
    rationale and trade-offs. The log is updated as decisions are made and is
    current at each milestone delivery.

## 👤 Recommended Team Profile

Signal the bar without gatekeeping. Mention all the areas where the applying
should ideally have experience with. Examples:

- Distributed systems
- Cryptography
- Wallet infrastructure
- Production deployments

## ⏱ Timeline Expectations

Provide a realistic range aligned with tier. Example: Estimated duration: **3–7
weeks**

The applicant's own timeline is part of the roadmap shared privately in the
final stage of the process.

## 🌍 Open Source Requirement

All code must be released under the **MIT+Apache2.0 License**.

## 📚 Resources

List all the relevant resources that can be useful to understand more about the
RFP/related work.

The Resources listed above, and any third-party material referred to elsewhere
in this document, are for informational purposes only and are intended solely as
guidance regarding tools or other artefacts that may be relevant to preparing a
Submission under the Program. They may include, or may refer to, earlier
published RFP documents, some of which may have received Submissions. Logos does
not endorse or approve, and makes no representation regarding, any Submission or
referenced material. It is ultimately the Applicant’s responsibility to
determine whether, and how, if at all, to use any Resource.

## ✏️ How to Apply

Applying is a staged process. See
[How the Process Works](../README.md#how-the-process-works) for what to share
when expressing interest, and for what happens next.

👉 Express interest using the Issue form:

**[Express Interest](https://github.com/logos-co/rfp/issues/new?template=proposal.yml)**

or privately by email to `ecosystem@logos.co`.

Do not include a roadmap or pricing: these are requested privately at a later
stage.

We typically respond within **14 days** of the Expression of Interest (EOI)
closing date. For clarification questions, please use **Discussions**.
