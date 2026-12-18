---
id: RFP-033
title: Reflexive Stablecoin Position Management UI
tier: M
status: draft
category: Applications & Integrations
dependencies:
  - id: RFP-013
    reason: The interface operates the stablecoin program described in RFP-013 through a core module providing position operations, private account handling, discovery and seed recovery, delivered for the current LEZ testnet; the core module and CLI described in RFP-013 are illustrative examples.
---

# RFP-033 — Reflexive Stablecoin Position Management UI

> **Combined interest.** Teams expressing interest in both this RFP and the
> separate liquidation and auction UI RFP over
> [RFP-014](./RFP-014-liquidation-auction-engine.md) will be prioritised.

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

Build the mini-app, delivered as a ui module, for the reflexive stablecoin of
[RFP-013](./RFP-013-reflexive-stablecoin-protocol.md), in which a user opens a
collateralised position, mints the stablecoin against it, monitors its health,
adjusts it and closes it (delivered for the current LEZ testnet). A core module
for that program provides the operations, the private account path, position
discovery and recovery; this RFP covers the ui module built on it. It serves
first-time borrowers, active managers of many positions, privacy-first users,
and CLI users who manage the same positions from both interfaces. Liquidation
and auction screens belong to a separate UI RFP over
[RFP-014](./RFP-014-liquidation-auction-engine.md). A team likely to succeed has
shipped CDP or lending interfaces and built QML ui modules over core modules.

## 🔥 Why This Matters

A position's collateralisation ratio can change even when nothing else does:
debt is valued at the redemption price, which drifts at the redemption rate set
by the protocol's controller, and the stability fee accrues continuously. In an
**illustrative example** in
[Reflexer's FAQ](https://docs.reflexer.finance/faq#how-does-rai-workbehave),
RAI's redemption price rises from $5 to $5.20 while ETH remains at $1,000. These
are hypothetical values used to explain the mechanism, not observed market data
or proposed prices, pegs or parameters for RFP-013. An interface that shows a
single static number leaves users unaware of how close they are to liquidation.

## 🎯 Desired Properties

- **Honest risk display:** Health shown as it drifts over time, including
  relevant numbers and clear UI.
- **Private by default:** making usage from/to private account the default one.
- **Recoverable:** every position is recoverable from the wallet seed alone.
- **Self-reliant:** no mandatory third-party service, and no user data sent
  beyond the configured sequencer and node.
- **Interoperable:** the same positions are manageable from the mini-app and
  from other clients of the same core module, such as a CLI.

## 🧩 Design Decisions and Technical Constraints

- **Built on a core module:** position operations, discovery, previews,
  projections, the private account path and recovery come from a core module for
  the RFP-013 program and are not reimplemented in the UI. All off-chain
  software is delivered as core modules or ui modules. A separate CLI is not a
  deliverable.

### Platform Dependencies

The interface depends on the availability, on the current LEZ testnet, of the
stablecoin program described in RFP-013 and of a core module for it providing
position operations, discovery, private account handling and recovery. The
program and core module described in RFP-013
([logos-blockchain/lez-programs](https://github.com/logos-blockchain/lez-programs),
`programs/stablecoin`) are illustrative examples. Proposals must state which
implementation they build against, and how a change to its interface would be
absorbed.

## ❓ Open Questions

1. Client-side proving can delay a private transaction by minutes before it is
   included. What is the impact on time-critical actions, such as adding
   collateral or repaying debt when a position nears the minimum ratio, or
   repaying in full and closing while the stability fee accrues? If the delay is
   not reasonable, what alternative approaches apply, such as deshielding to an
   ephemeral public account to perform the action, and what do they cost in
   privacy?
2. What data does the mini-app need to collect to display the information users
   rely on for their decisions? Does any of it require long-lasting or
   large-scale data collection, usually provided by centralised indexers in
   other DeFi ecosystems? If so, how can users rely only on their own configured
   node, without depending on a centralised service?
3. Building on Question 2: should the mini-app show history per position
   (collateral, debt and ratio over time) and protocol history (market price,
   redemption price, redemption rate)? If so, how is that history collected and
   kept without such a service?
4. Should this mini-app interact with the RFP-014 liquidation and auction UI? Or
   is there information a user should access directly from this mini-app through
   the RFP-014 core module, such as what was seized from a liquidated position,
   the debt cleared, and anything returned?
5. Should the mini-app notify the user, while running, when a position crosses
   the warning margin? Does the core module already provide adequate automated
   actions in response? From a UI perspective, what approval needs to be in
   place to enable a potential "hot wallet" approach?
6. How does the mini-app integrate with multiple wallets: the LEZ core module
   wallet today, and the Wallet Provider SDK of
   [LP-0021](https://github.com/logos-co/lambda-prize/blob/master/prizes/LP-0021.md)
   once available? The interface holds no key material of its own.
7. Do the RFP-013 program and the core module the proposal builds against
   provide every function this RFP requires or desires? If not, which are
   missing, and what is the delivery impact?

## ⚠️ Identified Risks

- **Centralised data collection:** some information users need for their
  decisions, such as history, may require long-lasting or large-scale data
  collection, which other DeFi ecosystems usually get from centralised indexers.
  Relying on such a service would mean users could no longer depend only on
  their own configured node, and would expose their queries to a third party.
- **Upstream compatibility and schedule:** final acceptance depends on versions
  of the RFP-013 program and of the core module the proposal builds against,
  delivered for the current LEZ testnet. Proposals identify their interface
  assumptions and how breaking changes would affect scope and schedule.
- **Usage from private accounts:** time-sensitive operations, such as adding
  collateral or repaying debt when a position nears the minimum ratio, may not
  complete in time from a private account because of client-side proving time.
  Alternative mechanisms, such as performing the operation from an ephemeral
  public account, may be needed and record more information in public on-chain
  state. Proposals describe any such mechanism, what it records in public
  on-chain state, and how the trade-off is shown to the user, who chooses the
  path. Timing and amounts of operations remain public and may still be
  correlated.

## ✅ Technical Request

These are subject to changes as we progress with the RFP selection process.

01. Open a position, optionally minting in the same flow; deposit, withdraw,
    mint, repay partially or in full, and close. Withdraw and mint show the
    maximum that keeps the position at or above the minimum ratio.
02. Repaying in full and closing is one user action and leaves no residual debt
    (see Open Question 1).
03. List all the user's positions, on both paths, with collateral, debt
    including accrued fee, collateralisation ratio and distance to the minimum.
04. Recover all the user's positions from the wallet seed alone on a fresh
    install, including those created through other clients of the same core
    module.
05. Show protocol state: market price, redemption price, redemption rate (also
    annualised), stability fee rate, minimum ratio, price-feed age and frozen
    status. When the protocol is frozen or the feed is stale, actions the
    program rejects are disabled with an explanation, and the rest stay
    available.
06. Before every operation, preview collateral, debt, ratio, the redemption
    price at which the position reaches the minimum, and the estimated fee,
    computed with the program's arithmetic for a stated snapshot, and explain
    that values may change before inclusion.
07. For each position, project the ratio over a user-selectable horizon at the
    current redemption rate and fee, with the time until it reaches the minimum,
    if it does.
08. Every risk indicator shows the ratio, the minimum and the margin. Confirming
    an operation that leaves the position within a configurable margin of the
    minimum (documented default) shows a warning.
09. Errors name the violated constraint. Operations are simulated before
    submission, an included, fee-charged revert is reported as a failure, and
    the view stays consistent with chain state.
10. Every requirement in this section has at least one corresponding test.
    Automated UI tests cover opening, minting, repaying in full and closing, and
    recovery.

### Standard Deliverables

These deliverables are usually expected from most RFP. Exact commitment will be
reviewed in the last phase of the RFP selection process.

01. A mini-app QML GUI, delivered as a ui module, over the core module, with
    local build instructions, downloadable assets, loadable in Logos Basecamp.
02. The mini-app uses the same core module and wallet configuration as its other
    clients, such as a CLI: positions created or changed through either are
    manageable through the other.
03. All produced core modules and ui modules published in a catalogue of the
    team's own, built from the
    [Logos module catalog template](https://github.com/logos-co/logos-modules-release-base)
    and released with
    [logos-modules-release-action](https://github.com/logos-co/logos-modules-release-action),
    installable on Linux and macOS.
04. The mini-app is delivered for the current LEZ testnet: it is deployed and
    tested on it with versions of the RFP-013 program and of the core module for
    the same release, recorded in the final test report.
05. Any other Logos component used as a dependency, including Basecamp, uses the
    release for the current LEZ testnet.
06. End-to-end tests, on both paths, run against a LEZ sequencer (standalone
    mode) with the RFP-013 program deployed, and are included in CI.
07. CI is green on the default branch.
08. A README documents installing the mini-app in Basecamp, connecting to the
    network, and each user flow, with links to the instructions of other clients
    of the same core module, such as a CLI, and examples of using the same
    positions from both.
09. Documentation in repo for the integration with the core module, referencing
    its API documentation and recording required versions.
10. Figma designs or equivalent for all screens and states, including warning,
    frozen, stale-feed and in-progress states, with a prototype review before
    implementation, and a usability test and revision before final acceptance
    with first-time borrowers and active position managers. Proposals state
    participants, rounds, tasks and measurable acceptance criteria.
11. A privacy properties document covering what each operation reveals on-chain
    on each path, what the configured node learns from the interface's queries,
    which guarantees depend on correct client behaviour, and what happens if a
    user bypasses the interface. For each residual correlation (linkage of
    operations on one position, amount and timing, queried account sets), state
    why it remains and how the design reduces it.
12. A design decision log in repo recording each major design decision and
    choice: the context, the options considered, the option chosen, and the
    rationale and trade-offs. The log is updated as decisions are made and is
    current at each milestone delivery.

## 👤 Recommended Team Profile

- Interfaces for CDP, lending or other leveraged DeFi protocols
- Qt, QML and C++: ui module and core module integration
- Product design for financial risk (presenting liquidation risk, previews,
  confirmation flows)
- Wallet integration and client-side transaction construction
- Privacy analysis of client behaviour on public chains

## ⏱ Timeline Expectations

Estimated duration: **8–12 weeks**, excluding time spent waiting for the RFP-013
program and core module to be available on the current LEZ testnet.

The applicant's own timeline is part of the roadmap shared privately in the
final stage of the process.

## 🌍 Open Source Requirement

All code must be released under the **MIT+Apache2.0 dual License**.

## 📚 Resources

- [RFP-013: Reflexive Stablecoin Protocol](./RFP-013-reflexive-stablecoin-protocol.md)
- [RFP-014: Liquidation & Auction Engine](./RFP-014-liquidation-auction-engine.md)
- [RFP-013 program design](https://github.com/logos-blockchain/lez-programs/blob/main/docs/stablecoin/README.md)
- [logos-blockchain/lez-programs](https://github.com/logos-blockchain/lez-programs):
  the RFP-013 program and core module, and the DEX mini-app (`apps/amm`), a
  reference for a QML mini-app over a LEZ program
- [Logos Module Builder](https://github.com/logos-co/logos-module-builder):
  builds core and QML ui modules
- [Logos Design System](https://github.com/logos-co/logos-design-system)
- [LP-0021: LEZ Wallet and Provider SDK](https://github.com/logos-co/lambda-prize/blob/master/prizes/LP-0021.md)
- [Introduction to the Logos Execution Zone](https://docs.logos.co/lez): the
  public/private account model
- [RAI Whitepaper](https://github.com/reflexer-labs/whitepapers/blob/master/English/rai-english.pdf)

The Resources listed above, and any third-party material referred to elsewhere
in this document, are for informational purposes only and are intended solely as
guidance regarding tools or other artefacts that may be relevant to preparing a
Submission under the Program. They may include, or may refer to earlier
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
