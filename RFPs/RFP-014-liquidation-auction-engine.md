---
note: This metadata is for internal programme tracking only. It is not part of this document and does not form part of its requirements.
id: RFP-014
title: Liquidation & Auction Engine
tier: L
status: closed
category: Applications & Integrations
dependencies:
  - id: RFP-013
    reason: The engine liquidates positions of a host CDP protocol; RFP-013 specifies such a protocol and is an illustrative example.
  - id: RFP-019
    reason: Price feeds for liquidation triggers and auction pricing are read through the LEZ oracle data standard defined in RFP-019; RFP-019 (TWAP) and RFP-020 (RedStone) feeds are illustrative sources.
  - id: LEZ-token-program
    reason: Requires a token program compatible with the current LEZ testnet, with transfer, mint and burn authorised by PDAs of the instance, to hold seized collateral, settle auction payouts, and mint and burn the protocol token.
---

# RFP-014 — Liquidation & Auction Engine

> **Combined interest.** Teams expressing interest in both this RFP and
> [RFP-033](./RFP-033-stablecoin-ui.md), the position management mini-app for
> the reflexive stablecoin, will be prioritised.

> **Note.** This document describes an outcome that may benefit the Logos
> ecosystem. It is a proposal rather than an instruction. Its requirements
> reflect the technical compatibility with the Logos technology stack and are
> the criteria against which proposals and milestones are evaluated. Logos makes
> no representation as to the legal or regulatory treatment of this document or
> any implementation of it in any jurisdiction.
>
> Teams implementing it are solely responsible for (i) assessing the risks and
> implications of what they build; (ii) obtaining their own professional advice;
> and (iii) complying with any legal and regulatory requirements that apply to
> them. Software developed under the Program is published and maintained by its
> developers, not by Logos.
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

Build a permissionless liquidation and auction program for collateralized debt
position (CDP) protocols on the Logos Execution Zone (LEZ), delivered for the
current LEZ testnet. It detects undercollateralized positions, seizes their
collateral and sells it in auctions where the discount to market price grows
over time, until the debt is covered. Surplus and bad debt are managed through
separate surplus and debt auctions. The program is reusable: it may be
independently deployed and configured for use with individual CDP protocols. The
design follows the auction model of
[RAI / Reflexer Finance](https://reflexer.finance/); the
[companion appendix](../appendix/appendix-liquidation-auction-ecosystem.md)
surveys liquidation mechanisms.

## 🔥 Why This Matters

A CDP protocol relies on liquidation to keep outstanding debt backed by
collateral: when a position's collateral value falls below the required ratio,
the collateral is seized by the protocol and sold to cover the debt. Collateral
auction systems of this kind are a standard component of CDP protocols in other
ecosystems, including Sky/MakerDAO's Liquidation 2.0 Dutch auctions and
Reflexer's discount auction houses on Ethereum, where the liquidation logic is
typically coupled to a single host protocol. This RFP describes it as a separate
program with a defined host interface, so that a CDP protocol such as the one
described in [RFP-013](./RFP-013-reflexive-stablecoin-protocol.md), or another
CDP design that implements the interface, can integrate with it without
reimplementing the auction logic. Each independently deployed instance carries
its own configuration, which requires its own assessment.

## 🎯 Desired Properties

- **Permissionless:** anyone can trigger a liquidation or bid, with no whitelist
  or special permission.
- **Reusable:** integrates with any host CDP protocol through a defined
  interface.
- **Open to competing deployments:** anyone can deploy the program as it is,
  with their own configuration, so that deployments can compete. This needs no
  permission and no change to the program.
- **Neutral:** no hardcoded authority holder and no hardcoded production
  parameter values; these are configuration choices of whoever initialises the
  instance.
- **Isolated:** concurrent auctions do not interfere, and a failing price feed
  affects only its own collateral type.
- **Sound state:** auction state transitions are atomic and one-way, and
  accounting invariants always hold.
- **Private-account capable:** users can interact directly from LEZ private
  accounts.

## 🧩 Design Decisions and Technical Constraints

- **Auction model:** the protocol uses a discount auction to sell seized
  collateral, with the discount increasing over time, partial lots allowed, and
  early termination when the target is raised. Surplus and debt auction houses
  manage system-level balances, as in RAI / GEB.
- **Public auction state:** all auction and liquidation state is public, by
  design: it enables permissionless liquidation, price feed integration and
  composability.
- **Protocol token:** each instance is configured with a protocol token, which
  debt auctions mint and sell to cover shortfalls, and surplus auctions buy and
  burn. It is any standard mintable fungible token of the LEZ token program,
  with its mint authority assigned to the instance; the engine needs no other
  feature. A deployer may configure a token that has other features or uses, for
  example as a governance token; these are out of scope. The delivery is tested
  with a standard mintable token.

### Platform Dependencies

The program depends on the availability, on the current LEZ testnet, of the
following capabilities. Proposals must state which implementation of each they
build against, and how a change to its interface would be absorbed.

1. **Price feeds** for collateral valuation and liquidation triggers, read
   through the
   [LEZ oracle data standard](./RFP-019-twap-oracle.md#lez-oracle-data-standard)
   defined in RFP-019. The feed per collateral type is an instance configuration
   choice. [RFP-020](./RFP-020-redstone-oracle-adaptor.md) (RedStone) and
   [RFP-019](./RFP-019-twap-oracle.md) (TWAP) feeds are illustrative sources.
2. **A host CDP protocol** that provides positions to liquidate and implements
   the host interface. [RFP-013](./RFP-013-reflexive-stablecoin-protocol.md) is
   an illustrative example.
3. **LEZ token program**, with transfer, mint and burn authorised by PDAs of the
   instance: to hold seized collateral and settle payouts according to its
   programmed rules, and to mint and burn the protocol token.

## ❓ Open Questions

1. Is a protocol token required for an instance to function, or should an
   instance also operate without one? If so, how are shortfalls absorbed and
   surplus handled?
2. Can the protocol be viable with neither an admin authority (to update
   parameters such as the discount schedule or surplus threshold) nor a freeze
   authority (to pause new debt generation)? If an authority is kept, what does
   it control, and how does that fit the Neutral property? Who holds it, and how
   it is exercised, is for the relevant independent deployer or operator.
   [RFP-001](./RFP-001-admin-authority-lib.md) and
   [RFP-002](./RFP-002-freeze-authority-lib.md) describe such capabilities.
3. Should an instance use several price feeds per collateral type, with a
   fallback when the primary is stale? If so, what is the fallback policy?
4. Should the auction invariants (Technical Request item 05) be formally
   verified?
5. How is the security audit planned: several arrangements are acceptable
   regarding audit of the LEZ program, such as auditor selection. This should be
   discussed during the selection process and catered for within the proposed
   roadmap.

## ✅ Technical Request

These are subject to changes as we progress with the RFP selection process.

01. Anyone can trigger liquidation of an undercollateralized position and
    receives an incentive (e.g. a percentage of the seized collateral).
02. Seized collateral is sold by the protocol in discount auctions with a
    configurable discount schedule, partial-lot bids, and early termination at
    the target amount.
03. The debt auction (for shortfalls) and surplus auction (for excess
    stablecoin) are fully implemented against the instance's configured protocol
    token.
04. The program integrates with its host CDP protocol through a well-defined
    interface. Each instance's configuration (price feeds, discount schedule,
    surplus threshold, protocol token) is set at initialisation.
05. Auction state transitions are strictly one-way and atomic; operations are
    non-reentrant; each auction has isolated state. Invariants hold: seized
    collateral equals collateral in auction, debt shortfalls are accounted, and
    surplus and debt auctions maintain system balance.
06. Liquidation uses time-weighted or confidence-adjusted prices. Stale or
    failed price feeds pause only the affected collateral type; other types and
    non-liquidation operations continue.
07. Liquidation and bid transactions complete within one block, and many
    concurrent auctions run within compute limits.
08. The mini-app is the liquidator and bidder interface. It lists
    undercollateralized positions with estimated liquidator incentives, and
    active auctions with collateral type, amount, current discount, raised
    amount against target and time remaining, with previews of received
    collateral and cost when bidding.
09. The core module, CLI and mini-app support each operation (liquidate, bid,
    settle) directly from a public account or a private account. Where an
    operation cannot be performed directly from a private account, the
    documentation states which, why, how it is done instead, and what that path
    records in public on-chain state.
10. Every requirement in this section has at least one corresponding test.
11. The program is security audited by an independent auditor, and the audit
    report is published with the code. How the audit is planned is open to
    discussion (see Open Question 5).
12. A liquidator bot built on the core module monitors positions and triggers
    liquidations automatically. It is reference software that third parties may
    fork and run; liquidation remains permissionless and does not depend on any
    particular bot operator.

### Standard Deliverables

These deliverables are usually expected from most RFP. Exact commitment will be
reviewed in the last phase of the RFP selection process.

01. A core module with a contract API that contains the core business logic, to
    enable other parties to build their own clients and interact with the
    on-chain program. It runs headless in Logos Core.
02. A mini-app GUI, delivered as a ui module, with local build instructions,
    downloadable assets, loadable in Logos Basecamp.
03. All produced core modules and ui modules published in a catalogue, available
    for users to install in Basecamp and `logosctl`.
04. A CLI using the Logos Core headless framework and the core module. It may
    have fewer features than the GUI mini-app but must support all essential
    operations (trigger liquidation, bid, settle, and the position and auction
    queries).
05. An IDL for the LEZ program, using [SPEL](https://github.com/logos-co/spel).
06. Documented compute unit usage of each operation (LEZ's per-transaction
    compute budget may change during testnet).
07. The LEZ program is delivered for the current LEZ testnet: it is deployed and
    tested on it.
08. Any other Logos component used as a dependency, including Basecamp, uses the
    release for the current LEZ testnet.
09. End-to-end integration tests run against a LEZ sequencer (standalone mode)
    with `RISC0_DEV_MODE=0` and are included in CI.
10. CI is green on the default branch.
11. A README documents end-to-end usage: deployment steps, program addresses,
    and step-by-step instructions for interacting with the program via CLI and
    mini-app.
12. Documentation in repo for the core module, covering the developer
    integration journey, including an API reference.
13. Documentation in repo for the CLI, covering the core operator/user journey.
14. Figma designs or equivalent for all GUI artifacts.
15. A privacy properties document covering: what on-chain state and transaction
    data is visible to observers; what is not recorded in public on-chain state
    when the private account path is used; trust assumptions, specifying which
    guarantees are enforced by the on-chain program and which depend on correct
    client behaviour; and what happens if a user bypasses the expected
    interaction path.
16. A design decision log in repo recording each major design decision and
    choice: the context, the options considered, the option chosen, and the
    rationale and trade-offs. The log is updated as decisions are made and is
    current at each milestone delivery.

## 👤 Recommended Team Profile

- RISC Zero zkVM program development in Rust
- DeFi protocol design: liquidation systems, auction mechanisms, CDP protocols,
  reflexive stablecoins and synthetic assets
- Oracle integration and price feed security
- Qt, QML and C++ front-end development (ui modules) for DeFi applications

## ⏱ Timeline Expectations

Estimated duration: **10–12 weeks**

The applicant's own timeline is part of the roadmap shared privately in the
final stage of the process.

## 🌍 Open Source Requirement

All code must be released under the **MIT+Apache2.0 dual License**.

## 📚 Resources

- [RAI / GEB Code](https://github.com/reflexer-labs/geb)
- [RFP-001 — Admin Authority](./RFP-001-admin-authority-lib.md)
- [RFP-002 — Freeze Authority](./RFP-002-freeze-authority-lib.md)
- [RFP-008 — Lending & Borrowing](./RFP-008-lending-borrowing-protocol.md)
- [RFP-013 — Reflexive Stablecoin Protocol](./RFP-013-reflexive-stablecoin-protocol.md)
- [Appendix: Liquidation & Auction Ecosystem](../appendix/appendix-liquidation-auction-ecosystem.md)

The Resources listed above, and any third-party material referred to elsewhere
in this document, are for informational purposes only and are intended solely as
guidance regarding tools or other artefacts that may be relevant to preparing a
Submission under the Program. They may include, or may refer to, earlier
published RFP documents, some of which may have received Submissions. Logos does
not endorse or approve, and makes no representation regarding, any Submission or
referenced material. It is ultimately the Applicant's responsibility to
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
