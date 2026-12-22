# How to add a new RFP

The RFP process goes through several stages. See
[How the Process Works](/README.md#how-the-process-works). Note that the RFP
format has changed, and detailed specifications are **not** expected anymore.

A published RFP changes over time as technical expertise is acquired and the
design is refined. This involves two main versions of a published RFP:

- **RFP outline:** Define the required software broadly, with its approximate
  size and some desired properties. Fill in the Overview, Why This Matters, and
  Desired Properties sections of the template only. Do not write a detailed
  specification, and refrain from providing a protocol design. Work with the
  relevant stakeholders to produce the definition.
- **RFP requirements:** After further exploration in the domain, update the RFP
  with the "final" requirements: Open Questions, Design Challenges, Design
  Decisions, specific Technical Request and Constraints, and desired properties.

Note that **RFP requirements** do not need to be specs or a protocol. The
requirements are here to constrain the solution to fit with our desire and align
with Logos principles, technology stack and business requirements.

Roadmap, pricing, and timeline from applicants are shared privately and never
added to the repository. Applicants are expected to share them **after** the RFP
requirements are defined, **and** if they were selected to continue the
discussion.

1. Create a new file in `RFPs/` named `RFP-###-short-title.md` based on
   [this template : RFP-000](/RFPs/RFP-000-template.md)
2. Include YAML frontmatter at the top like:

```yaml
---
id: RFP-001
title: Example Title
tier: XS/S/M/L/XL
status: open
category: Applications and Integrations
dependencies:
  - id: RFP-XXX
    reason: short reason this RFP depends on it
  - id: LP-XXXX
    reason: short reason this RFP depends on it
---
```

The `dependencies` field is a structured, machine-readable list of other RFPs,
Lambda Prizes (LP), platform features, or R&D items (tracked in
[logos-co/journeys.logos.co](https://github.com/logos-co/journeys.logos.co))
that must complete or exist before this RFP can be contracted or delivered. Use
canonical IDs (e.g. `RFP-XXX`, `LP-XXXX`). If the RFP is standalone, use an
empty list: `dependencies: []`.

Only **hard dependencies** belong in the frontmatter: blockers the RFP cannot be
contracted or delivered without. Each frontmatter entry must also be explained
in the body, in the Platform Dependencies section. Soft dependencies
(nice-to-have, stubbable with a placeholder, or merely better once available)
are described in the body only. When a dependency is delivered, keep its entry
for traceability.

3. Include the frontmatter content on the [README.md](/README.md) file in the
   RFPs table
4. If the RFP is `open`, add it as an option in the **RFP ID** dropdown of
   [`.github/ISSUE_TEMPLATE/proposal.yml`](/.github/ISSUE_TEMPLATE/proposal.yml),
   e.g. `- "RFP-021 — Your Title"`. This drives the per-RFP label that proposal
   issues are tagged with (used for proposal counts in the BI dashboard).
5. Create a Pull Request and wait for review by the Logos EcoDev team
6. When the RFP requirements are defined, open a second PR that updates the RFP
   with them (see above)
