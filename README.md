![Banner](/public/logos-rfps.png)

# Logos RFP Program

The Logos RFP Program supports independent developers and teams through grants
to build tools, infrastructure, applications and integrations that expand the
Logos ecosystem.

Through Requests for Proposals (RFPs), Logos invites builders to submit projects
that demonstrate the capabilities of the Logos technology stack and help
accelerate ecosystem adoption.

Projects supported under the Logos RFP Program may range from experimental
prototypes and proofs-of-concept to production-ready or near-production-ready
applications and integrations.

> **Note** By participating in the Logos RFP Program, including by expressing
> interest or submitting a proposal through this repository, you agree to the
> [Terms & Conditions](./TERMS_AND_CONDITIONS.md). Please read them carefully
> before doing so.

______________________________________________________________________

## About Logos

Logos is a social movement and decentralised technology stack.

The Logos stack comprises three core layers:

- **Blockchain** – A privacy-preserving Layer 1 for execution, settlement, and
  coordination. The Logos Execution Zone (LEZ) is the programmable environment
  where decentralised applications run, featuring a unique separation of public
  and private state with shielded balances and private state as first-class
  primitives.
- **Storage** – Durable, censorship-resistant data availability powering fully
  decentralised apps and file sharing.
- **Messaging** – Private peer-to-peer communication that resists surveillance
  and censorship.

Together these form a unified, modular ecosystem, accessible through **Logos
Core**, a plugin-based runtime that lets developers compose all three layers
into privacy-preserving applications.

______________________________________________________________________

## How the Process Works

An RFP is published early as an **RFP outline**: a broad definition of the
software wanted and a few desired properties. It is not a detailed specification
and does not provide a protocol design. As Logos acquires technical expertise
through research and applicant interviews, the RFP is updated into **RFP
requirements**. Roadmap and pricing come last, from applicants who are selected
to continue. Every applicant goes through the same initial screening.

1. **Publication.** The RFP outline is published in the `RFPs/` folder. It
   defines the required software broadly (for example "verify Ethereum state on
   LEZ"), its approximate size, and some desired properties. It is not a
   detailed specification.

2. **Expression of interest.** Applicants express interest in the RFP, either by
   [opening an issue](https://github.com/logos-co/rfp/issues/new?template=proposal.yml)
   in this repository, or privately by email to `ecosystem@logos.co`. Share:

   - The company: who you are, how long you have been in this space, your
     background.
   - Key team members: who they are, their background, their role.
   - Relevant experience: previous projects related to the RFP, with their TVL
     and other success metrics.
   - Motivation: what excites you about the Logos ecosystem.
   - Future relation: how you see your involvement in Logos after delivery.
   - Other: anything else that helps tip the scale.
   - Contact information: how to reach you.
   - Optionally, questions (technical or product) and suggestions, or ideas you
     already have, kept brief: further exploration happens in the first
     interviews.

3. **Interviews.** Logos invites selected applicants to a first interview, led
   by a Logos Ecosystem Development engineer, to discuss their experience, their
   understanding of the domain, and their long-term involvement with Logos. This
   may include technical discussions about the specific RFP.

4. **RFP requirements.** From the interviews and further exploration of the
   domain, the RFP is updated with the "final" requirements: open questions,
   design challenges, design decisions, desired properties, and specific
   technical requests and constraints, such as trust assumptions, privacy, and
   architecture. This is posted publicly on the RFP. The requirements are not a
   specification or a protocol: they constrain the solution so that it fits
   Logos principles, technology stack, and business requirements.

5. **Technical discussions.** Applicants still in the process discuss the RFP
   requirements with Logos, asynchronously or on a call. Those invited to
   continue then share a roadmap, privately, including technical commitments,
   their approach to the open questions, pricing, and timeline. It is never
   added to the repository.

6. **Selection and contracting.** Logos selects the applicant and negotiates the
   terms with them.

7. **Delivery.** Once contracted, milestones are created and reviewed with the
   grantee. Payment is usually made upon milestone delivery and verification.

Logos Business Development may also reach out to potential partners while an RFP
is open. Anyone approached enters the same process as other applicants.

Use the GitHub issue for your expression of interest for any questions or
clarifications, or the contact information you provided. Updates regarding your
application will be made there. We typically respond within 14 days of the RFP's
expression of interest (EOI) closing date.

Roadmap and pricing are not requested when you first express interest, and only
after the RFP requirements are defined. Do not send them until asked.

______________________________________________________________________

## Open RFPs

Click an RFP to view details. Use the Express Interest link to apply.

<!-- RFP_TABLE_START -->

| ID      | Title                                                                                       | Tier | Status | EOI Closing Date | Category                           | Express Interest                                                                     |
| ------- | ------------------------------------------------------------------------------------------- | ---- | ------ | ---------------- | ---------------------------------- | ------------------------------------------------------------------------------------ |
| RFP-001 | [Admin Authority Library](RFPs/RFP-001-admin-authority-lib.md)                              | XS   | closed | -                | Developer Tooling & Infrastructure | Closed                                                                               |
| RFP-002 | [Freeze Authority Library](RFPs/RFP-002-freeze-authority-lib.md)                            | XS   | closed | -                | Developer Tooling & Infrastructure | Closed                                                                               |
| RFP-003 | [Atomic Swaps with LEZ](RFPs/RFP-003-atomic-swaps.md)                                       | XL   | closed | -                | Applications & Integrations        | Closed                                                                               |
| RFP-004 | [Privacy-Preserving DEX](RFPs/RFP-004-privacy-preserving-dex.md)                            | XL   | closed | -                | Applications & Integrations        | Closed                                                                               |
| RFP-005 | [Multisig and Coordination](RFPs/RFP-005-multisig-and-coordination.md)                      | L    | closed | -                | Applications & Integrations        | Closed                                                                               |
| RFP-008 | [Lending & Borrowing Protocol](RFPs/RFP-008-lending-borrowing-protocol.md)                  | XL   | closed | -                | Applications & Integrations        | Closed                                                                               |
| RFP-012 | [Curated Lending Vaults](RFPs/RFP-012-curated-lending-vaults.md)                            | L    | closed | -                | Applications & Integrations        | Reopening soon                                                                       |
| RFP-013 | [Reflexive Stablecoin Protocol](RFPs/RFP-013-reflexive-stablecoin-protocol.md)              | XL   | closed | -                | Applications & Integrations        | Closed                                                                               |
| RFP-014 | [Liquidation & Auction Engine](RFPs/RFP-014-liquidation-auction-engine.md)                  | L    | open   | 15/01/27         | Applications & Integrations        | [Express Interest](https://github.com/logos-co/rfp/issues/new?template=proposal.yml) |
| RFP-015 | [Token Launchpad: Bonding Curve](RFPs/RFP-015-bonding-curve-launchpad.md)                   | L    | closed | -                | Applications & Integrations        | Closed                                                                               |
| RFP-016 | [Token Launchpad: LBP](RFPs/RFP-016-lbp-launchpad.md)                                       | XL   | closed | -                | Applications & Integrations        | Closed                                                                               |
| RFP-017 | [Privacy-Preserving Token Vesting](RFPs/RFP-017-token-vesting.md)                           | L    | closed | -                | Applications & Integrations        | Closed                                                                               |
| RFP-019 | [On-Chain TWAP Oracle](RFPs/RFP-019-twap-oracle.md)                                         | L    | closed | -                | Developer Tooling & Infrastructure | Closed                                                                               |
| RFP-020 | [RedStone Off-Chain Oracle Adaptor for LEZ](RFPs/RFP-020-redstone-oracle-adaptor.md)        | M    | closed | -                | Developer Tooling & Infrastructure | Closed                                                                               |
| RFP-021 | [Trustless Ethereum State Attestation for LEZ](RFPs/RFP-021-ethereum-state-attestation.md)  | M    | closed | -                | Developer Tooling & Infrastructure | Closed                                                                               |
| RFP-022 | [Privacy-Preserving Wrapped ERC-20 and Ether Bridge for LEZ](RFPs/RFP-022-wrapped-erc20.md) | L    | closed | -                | Developer Tooling & Infrastructure | Closed                                                                               |
| RFP-033 | [Reflexive Stablecoin Position Management UI](RFPs/RFP-033-stablecoin-ui.md)                | M    | open   | 15/01/27         | Applications & Integrations        | [Express Interest](https://github.com/logos-co/rfp/issues/new?template=proposal.yml) |

<!-- RFP_TABLE_END -->

## Terms & Conditions

All participants are bound by the
[Terms & Conditions](./TERMS_AND_CONDITIONS.md). Key points (summary only):

- Logos acts solely as grantor. It does not custody users' assets and does not
  build, deploy, host, operate or control software developed under the Program.
- RFP documents are proposals, not instructions, and are not legal, regulatory,
  financial or technical advice. Publishing an RFP is not a commitment nor an
  intention by Logos to build, deploy, operate or maintain anything.
- Teams act independently and are responsible for what they build. Logos makes
  no representation as to their legal or regulatory treatment, and each team
  must obtain its own advice before implementing one. Teams retain full
  discretion over the approach to build any software under the Program.
- Anyone who deploys, hosts, operates or uses software developed under the
  Program does so at their own risk and on their own legal and regulatory
  responsibility.
- Code and technical deliverables must be open sourced under MIT and Apache 2.0
  unless otherwise agreed. Submissions are non-confidential: those made through
  GitHub are public, and those sent privately (such as by email, or a roadmap
  and pricing) are not published by Logos in this repository but are not subject
  to confidentiality obligations on Logos unless agreed in writing.
- Logos may decide not to pursue an applicant at any stage, for the relevant RFP
  and/or future RFPs.
- Logos retains sole discretion over evaluation and Grant awards.
- No Grant is awarded and no obligation to provide any Grant arises unless a
  Grant Agreement is executed, and acceptance of a submission is not an
  endorsement, audit, or security review or warranty.

See the full [Terms & Conditions](./TERMS_AND_CONDITIONS.md) for eligibility,
IP, liability, and other provisions.

______________________________________________________________________

## License

Licensed under either of:

- [Apache License, Version 2.0](http://www.apache.org/licenses/LICENSE-2.0)
- [MIT License](http://opensource.org/licenses/MIT)

at your option.

## Formatting

Markdown files in this repository are formatted with
[mdformat](https://mdformat.readthedocs.io/). The configuration lives in
`.mdformat.toml` at the repo root.

Install mdformat along with the GitHub-Flavored Markdown and frontmatter
plugins:

```bash
pip install mdformat mdformat-gfm mdformat-frontmatter
```

Format all markdown files before committing:

```bash
mdformat .
```

Please run `mdformat` on any markdown you change before opening a pull request,
so reviews focus on content rather than formatting noise.

## How to add a new RFP

To create a new Request For Proposal, follow the
[RFP creation guide](/NEW_RFP.md)
