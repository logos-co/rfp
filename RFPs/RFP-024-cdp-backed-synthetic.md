---
note: This metadata is for internal programme tracking only. It is not part of this document and does not form part of its requirements.
id: RFP-024
title: CDP-Backed Synthetic Assets
tier: L
status: draft
category: Applications & Integrations
dependencies:
  - id: RFP-019
    reason: Price feeds are read through the LEZ oracle price data standard defined in RFP-019; RFP-019 (TWAP) and RFP-020 (RedStone) feeds are illustrative sources.
  - id: LEZ-token-program
    reason: Requires a token program compatible with the current LEZ testnet actor model, with mint, burn and transfer authorised by PDAs of the deployment, for sASSET, the collateral held by positions and the protocol token.
---

# RFP-024 — CDP-Backed Synthetic Assets

> **Status:** Draft. This RFP is not yet open for expressions of interest.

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

Build a collateralised debt position (CDP) synthetic-asset protocol on the Logos
Execution Zone (LEZ). Users lock collateral in a position and mint a synthetic
token (sASSET) that tracks the price of another asset, such as `sETH`, `sBTC`,
`sXMR` or `sZEC`, as reported by a price feed. Positions that fall below their
liquidation threshold are liquidated. The software is a program that anyone can
deploy: each deployer chooses, for each administrative role, whether it is
immutable, held by a multisig or held by a governance program. The team likely
to succeed has CDP protocol design experience (Maker, Synthetix, Indigo or
similar).

## 🔥 Why This Matters

A synthetic asset gives LEZ programs price exposure to an asset that is not on
LEZ. sASSET is a fungible LEZ token that DEXes, lending markets and other LEZ
programs can integrate. Several protocols issue synthetics for many assets from
one system: Synthetix V2 issued `sETH`, `sBTC` and `sXMR` from one debt pool
shared by all its stakers, and Indigo and Youves issue several synthetics from
per-position CDPs. They differ in who takes a loss first, who can change the
rules, and whether a protocol token is involved. The
[CDP Synthetics Ecosystem appendix](../appendix/synthetics-ecosystem.md)
compares these protocols.

## 🎯 Desired Properties

- **Permissionless:** anyone can open a position, repay debt, add collateral or
  trigger a liquidation, with no whitelist or special permission.
- **Configured by the deployer:** each role is immutable, held by a multisig or
  held by a governance program, and the software does not pick a governance
  model. Authority holders, fee recipients, price feeds and parameter values are
  set at deployment, and none is hardcoded.
- **Isolation:** a loss is contained to some extent, so that holders are
  not exposed to every collateral and synthetic a deployment lists. How far it
  is contained is Open Questions 1 to 3 and 9, and the answer must fit the
  Permissionless property.
- **Open to competing deployments:** anyone can deploy the program as it is, with
  their own configuration, so that deployments can compete. This needs no
  permission and no change to the program, especially once audited.
- **Multi-synthetic:** the software issues synthetics sASSET for many assets, each
  priced from a feed. It is not limited to a single stablecoin, fiat-pegged or
  not.
- **Sound state:** collateral, debt and any pool accounting invariants always
  hold.
- **Private-account capable:** users can hold sASSET and collateral in private
  accounts and interact with the program from them.

## 🧩 Design Decisions and Technical Constraints

- **Software, not a product or factory:** there is no central party, and any
  deployer can modify the software before deploying. A deployer is whoever takes
  the output of this RFP and runs it.
- **Competing deployments:** a competitor can deploy the same program with no
  change to it. Deployments share nothing (state, tokens or authorities), so
  deployment A's `sXMR` and deployment B's `sXMR` are different tokens, though
  they may trade against each other on a DEX. How deployers compete for users is
  out of scope.
- **Defaults, not caps:** the delivery provides sane, recommended default values
  for every parameter, but the program does not limit what a deployer can set,
  unless the protocol mechanism strictly requires it (for example, fee shares
  cannot add up to more than 100%). Choosing values such as the minimum
  collateral ratio is the deployer's call.
- **Branch:** one collateral paired with one synthetic, with its own collateral
  ratio, price feed and debt ceiling, and optionally its own first-loss pool and
  shutdown.
- **One token per synthetic, several collaterals behind it:** a synthetic is a
  single token whatever the collateral (aggregate collateral). The CDP should be
  usable from mainnet launch, when native Logos collateral (the Logos gas token,
  or the reflexive stablecoin of [RFP-013](./RFP-013-reflexive-stablecoin-protocol.md))
  is unlikely to have price history, deep liquidity or a feed. A deployment can
  start on wrapped ETH ([RFP-022](./RFP-022-wrapped-erc20.md)) and wrapped BTC
  (the planned Strata bridge), which have feeds, and add native Logos collateral
  as new branches over time, or from the start under a limit on its share of
  total collateral (for example 5%). The limit is enforced by blocking a deposit
  that would breach it. Whether the software also supports a separate token per
  branch is Open Question 2.
- **Pricing:** the program values collateral and debt from feeds in one common
  unit. USD feeds are enough: XMR/USD, BTC/USD and ETH/USD,
  with no direct ETH/XMR feed. Dividing two USD feeds gives the same ratio as a
  direct feed.
- **An admin switch per role:** the levers are grouped into roles, and each role
  has one controller account set at deployment. The core program checks only
  that the caller is authorised as the role's controller, and does not need to
  know what kind of account it is. A deployer can therefore set a role to a
  renounced account (immutable), a multisig program account, or a governance
  program account whose process (proposal window, delay, vote or veto) must run
  before a change is accepted, and can mix them across roles. The roles are:
  program upgrade; listing (collateral list and synth list); risk (collateral
  ratios, liquidation penalty, debt ceilings); oracle (which price account each
  pair reads); fees (mint fee, borrower rate, fee recipient); guardian (pause
  new minting); and shutdown (global settlement). Whether this grouping is
  right is Open Question 14.
- **Guardian:** its own fast role. It can pause new minting only, and cannot
  block repaying, adding collateral, withdrawing excess collateral or
  liquidating. A pause expires on its own, and unpausing belongs to the risk or
  shutdown controller.
- **Delay:** the core enforces a minimum delay per role, fixed at deployment
  (zero allowed), so holders can read the delay without auditing the controller.
- **Rules in every mode:** renouncing a role is one way; transferring a role
  takes two steps (nominate, then the new controller accepts); the deployer sets,
  at deployment, bounds on what each controller can change (for example a floor
  on the collateral ratio, caps on fees, a maximum pause length), and the code
  enforces them so the controller cannot widen them; no role can move a position's collateral or
  stop a borrower from repaying and withdrawing; every change and every
  controller change emits an event; and a renounced role is only as final as the
  program upgrade role, so a front end shows each lever's effective mode as the
  weaker of its own role and program upgrade.
- **Protocol token:** a deployment may have a deployer or protocol token where
  its design needs one. The software supports it as a standard mintable token of
  the LEZ token program, with mint authority assigned to the deployment, and
  needs no other feature of it. Its roles are Open Question 13. It cannot be
  collateral for the deployment's own synthetics. Its distribution and issuance
  are for the deployer.
- **Price feeds:** for each pair, the program reads a price account in the
  [RFP-019](./RFP-019-twap-oracle.md) oracle price data standard, checks the
  pair and applies its own maximum age. The oracle role pins which price account
  each pair reads. A separate Proxy Oracle program reads one to n price accounts
  for the same pair and publishes their median in the same format, so to the
  program it is one more source. A TWAP of a LEZ pool trading an sASSET is not
  suitable as a price feed for that sASSET.
- **Liquidation:** in a keeper-based CDP, a liquidator buys the synthetic on the
  market, repays the debt and claims the collateral at a discount. For a
  synthetic that tracks a volatile asset and has a thin secondary market, the
  synthetic can cost more than the discount by the time it is bought, and
  unliquidated positions leave bad debt. A first-loss pool of pre-deposited
  sASSET avoids this. Which path the software provides is Open Question 6.
- **Public position state:** by design, so that any account can check a
  position's c-ratio and trigger its liquidation.
- **Infrastructure:** operating price feeds, keepers or any other
  infrastructure the program relies on is out of scope.

### Platform Dependencies

The program depends on the capabilities below on the current LEZ testnet, with
status as at the date of this document. Specific RFPs are named only as
illustrative examples. Proposals state which implementation of each capability
they build against, and how a change to its interface would be absorbed.

1. **Price feeds.** An ASSET/USD price feed for each demonstrated synthetic and
   each collateral, sourced from outside LEZ and following the RFP-019 price
   data standard. [RFP-020](./RFP-020-redstone-oracle-adaptor.md) (RedStone)
   specifies an example and delivers BTC/USD, ETH/USD, SOL/USD, XMR/USD and
   ZEC/USD feeds on the current testnet. A collateral without a feed in the
   common unit cannot be listed.
2. **LEZ token program,** with mint, burn and transfer authorised by PDAs of the
   deployment: for sASSET, the collateral held by positions and the protocol
   token.
3. **A controller program (soft).** A multisig or governance program that can
   act as a role's controller. [RFP-005](./RFP-005-multisig-and-coordination.md)
   specifies an example. No reference governance program ships with this RFP.

## ❓ Open Questions

1. **Loss group.** How wide should the group that carries a loss first be: the
   positions on one collateral, one synthetic, all collaterals of a synthetic, or
   all synthetics (one debt pool shared by every borrower, as in Synthetix V2)?
   Should the software fix it, or the deployer choose?
2. **Smallest unit.** Is the smallest unit a branch (for example LGO to `sXMR`,
   LGO to `sBTC`, the RFP-013 stablecoin to `sXMR`)? Supporting the narrowest
   unit lets a deployer choose a separate token per branch, with each holder
   taking on one collateral's risk only, at the cost of fragmented liquidity.
   Grouping branches is then the deployer's choice.
3. **Synthetics per deployment.** The software issues several synthetics: does
   one deployment issue them all, or is each synthetic its own deployment of the
   same program? If one deployment issues several, what do they share: a
   first-loss pool, a fee sink, one guardian, one shutdown?
4. **Cross-margin.** Should a position be able to hold several collaterals or
   synthetics: supported, optional or never? It saves capital but joins risks
   that branches keep apart.
5. **Loss path.** Which steps does the software provide when a position goes
   underwater: the liquidator, the branch's first-loss pool, redistribution to
   other borrowers in the branch, a deployment-wide first-loss pool or reserve,
   and finally the holders? When a branch's losses exceed its first-loss pool,
   who pays: every holder of that synthetic, a shared reserve, or nobody, in
   which case the synthetic trades below its price?
6. **Liquidation path.** Which liquidation path should the software provide: a
   first-loss pool, an auction (for example the
   [RFP-014](./RFP-014-liquidation-auction-engine.md) engine) or both? Who
   triggers it, and what does the trigger receive?
7. **Role level.** At what level is each role set: deployment, synthetic or
   branch?
8. **Shutdown.** Should one branch be able to shut down without touching the
   others?
9. **New collateral or synthetics in a live deployment.** Should an added branch
   be isolated from the holders already in (its own first-loss pool, debt ceiling
   and shutdown) by default, or optionally?
10. **Starting ceiling.** Does a new branch start with a debt ceiling of zero,
    raised later by the risk role, or with a value the deployer sets?
11. **Open positions.** Do risk changes apply to open positions or only to new
    ones?
12. **Peg mechanism and oracle bounds.** Beyond repaying at the oracle price,
    which peg mechanisms should the software provide, and should it include a
    rate mechanism (changing a borrowing rate or fee to move demand for the
    synthetic)? Which oracle limits, such as maximum price age and maximum jump,
    are fixed at deployment, and which can the oracle role change later?
13. **Protocol token roles.** Which roles can the protocol token play in the
    software: carrying the votes and vetoes of a governance program, receiving
    fees or rewarding first-loss depositors, or acting as a backstop in the loss
    path? The backstop is optional: Indigo's token has no role in the loss path.
14. **Role grouping.** Are the seven roles the right split? The grouping is a
    proposal. Per-role controllers exist in Aave V3 and Morpho Vault V2, but this
    split is not seen elsewhere.
15. **Demonstrated synthetics.** Should one of the demonstrated synthetics be
    `sXMR` or `sZEC`, given that RFP-020 delivers XMR/USD and ZEC/USD feeds on the
    current testnet, or is the choice left to proposals?
16. **Lending-market substrate.** Should position accounting be built on an
    existing LEZ lending market, such as one implementing
    [RFP-008](./RFP-008-lending-borrowing-protocol.md), in the style of
    MakerDAO's Direct Deposit modules?
17. **Keeper software.** Should the delivery include reference software that
    third parties may run to monitor positions and trigger liquidations?
    Liquidation remains permissionless and does not depend on it.
18. **Formal verification.** Should the invariants in Technical Request item 11
    be formally verified?

## ⚠️ Identified Risks

- **Launch collateral does not exist yet:** the RFP-022 submission window closed
  on 18 November 2026 with no award announced, and mainnet deployment is outside
  its scope. Strata runs only on Bitcoin signet with no mainnet date, and Logos
  has no RFP for it yet.
- **Bridged collateral:** with one token per synthetic, every holder carries
  every collateral, so a bridge failure reaches all of them. The limit on each
  collateral's share bounds it, but it only blocks deposits and does not act when
  prices alone push a share over the limit.
- **Native Logos collateral:** with no outside market, its price may come from a
  LEZ pool that a large trade can push, and it tends to fall when demand for the
  synthetic does. A collateral stablecoin valued at par is the same shortcut that
  hides a depeg from the ratio check.
- **Price feed failure:** shared legs fail together, since an ETH/USD outage hits
  every synthetic priced against it, and thin XMR venues may weaken the XMR/USD
  feed. Repaying or swapping at a stale oracle price can be exploited.
- **Protocol token:** control follows a token price. A token that backs its own
  synthetics is how Synthetix (SNX) and Mirror (LUNA) failed.
- **Every addition:** a new collateral or synthetic exposes the holders already
  in the deployment to an asset they did not choose.
- **Mutable program:** a private transaction that calls a mutable program must
  name it, so only an immutable program can be called without revealing which
  program ran.
- **Existing authority libraries:** [RFP-001](./RFP-001-admin-authority-lib.md)
  allows one authority per program and no two-step transfer, and
  [RFP-002](./RFP-002-freeze-authority-lib.md) can freeze repayment and
  liquidation. Neither matches the roles here without changes.
- **Controller programs:** the LEZ multisig program's last commit predates
  current LEZ, so whether it works as a role's controller is not verified.
- **Liquidation economics:** the incentive may not cover the cost of triggering
  a liquidation, including reverted attempts and MEV.

## ✅ Technical Request

These are subject to changes as we progress with the RFP selection process.

01. A user opens a position by depositing collateral from the deployment's
    collateral list and minting sASSET, provided the position's collateralisation
    ratio (c-ratio) at the current price is at or above the branch's minimum. A
    holder can add or withdraw collateral, mint further and repay in any amount.
    Withdrawals and mints that would leave the position below the minimum c-ratio
    are rejected, and repaying the full debt releases all collateral. Only the
    holder can withdraw collateral, mint or close; anyone can repay debt or add
    collateral.
02. A synthetic is one fungible LEZ token whatever the collateral behind it.
    Each branch has its own collateral ratio, price feed and debt ceiling, and
    mints beyond a ceiling are rejected. Each collateral has a configurable
    limit on its share of total collateral, enforced by rejecting a deposit that
    would breach it.
03. The program obtains prices from price accounts in the RFP-019 format, checks
    the pair and rejects a price older than its own maximum age, so that the
    price's age is part of its validity. Each synthetic and each collateral is
    priced from a feed. A token that can depeg, such as a protocol-issued
    stablecoin used as collateral or as a base unit, is not valued at par.
04. A Proxy Oracle program reads one to n price accounts for a pair and
    publishes their median in the RFP-019 format. How it treats missing or stale
    inputs is documented.
05. The delivery provides at least one liquidation path (Open Question 6). Any
    account can trigger the liquidation of a position below its liquidation
    threshold and receives a configured incentive. The debt is written off and
    the collateral is distributed in one transaction, which succeeds or fails as
    a whole. The delivery provides the loss path steps chosen under Open
    Question 5.
06. Each role in Design Decisions has one controller account, set at deployment,
    that can be a renounced account, a multisig program account or a governance
    program account. The core program checks only that the caller is authorised
    as the controller. A test or demo shows the interface working with the
    RFP-005 multisig as a role's controller.
07. The rules in Design Decisions hold in every mode: one-way renounce, two-step
    transfer, bounds set at deployment, no role able to move collateral or block repaying
    and withdrawing, events for every change, and a minimum delay per role fixed
    at deployment. The guardian can only pause new minting, its pause expires on
    its own, and repaying, adding collateral, withdrawing excess collateral and
    liquidating stay available.
08. Listing a collateral or synthetic can be reversed by removal, which stops new
    debt and never seizes positions. The shutdown role starts an exit path for
    holders and borrowers.
09. Fees (mint fee and borrower rate) and their recipients are configured per
    deployment within the bounds set at deployment, and may be zero.
10. A deployment can be configured with a protocol token, which cannot be listed
    as collateral for the deployment's own synthetics.
11. For each synthetic, outstanding sASSET supply equals the total debt recorded
    across positions, with any redistributed debt accounted for separately. No
    user operation other than a price change leaves a position below the minimum
    c-ratio. Where a first-loss pool is provided, depositors' withdrawable
    deposits, collateral gains and fee income equal the pool's holdings, up to
    documented rounding, and the cost of a liquidation does not grow with the
    number of depositors. Mint, repay and liquidation flows do not depend on a
    credit to a private account being delivered in the same transaction.
12. Users can hold sASSET and collateral in private accounts and interact with
    the program from them. Position state is held in public accounts, and before
    a user confirms an operation from a private account, the GUI shows what will
    be recorded in public state.
13. sASSET and the program expose a documented message interface, so that DEXes,
    lending markets and other LEZ programs can integrate sASSET without changes
    to this program.
14. The mini-app shows, for each of the user's positions: collateral, debt,
    c-ratio, liquidation price, and the current price with its age. For each
    synthetic: total debt, debt ceilings and each collateral's share. For each
    deployment: the controller and effective mode of each role, and its delay.
    The CLI can trigger a liquidation.
15. Documentation states the testnet default value of every configuration
    parameter and how it affects position safety; for each synthetic configured
    on testnet, its price feeds, their redundancy and manipulation resistance;
    the threat model of each collateral asset used in testing; and the cost of
    triggering a liquidation, including reverted attempts, relative to the
    incentive, with the MEV considerations of the liquidation flow.
16. A threat model covers at least price-feed manipulation, collateral price
    collapse, first-loss exhaustion, and misuse of the roles. The program
    undergoes an independent third-party security audit before any mainnet
    deployment, and the report is published. Proposals state whether the audit
    is in their scope and budget or procured separately.
17. At least two synthetics are demonstrated on the current LEZ testnet, in one
    deployment or two (Open Question 3).
18. Every requirement in this section has at least one corresponding test.

### Standard Deliverables

These deliverables are usually expected from most RFP. Exact commitment will be
reviewed in the last phase of the RFP selection process.

01. A Logos core module with a contract API that contains the core business
    logic, to enable other parties to build their own clients and interact with
    the on-chain program. It runs headless in Logos Core.
02. A Logos mini-app GUI with local build instructions, downloadable assets,
    loadable in Logos Basecamp.
03. All produced modules published in a catalogue, available for users to
    install in Basecamp and `logosctl`.
04. A CLI using the Logos Core headless framework and the core module. It may
    have fewer features than the GUI mini-app but must support all essential
    operations (open, mint, repay, collateral changes, liquidation, role and
    configuration changes, and the position and deployment queries).
05. An IDL for the LEZ program, using [SPEL](https://github.com/logos-co/spel).
06. Documented compute unit usage of each operation (LEZ's per-transaction
    compute budget may change during testnet).
07. The LEZ program is delivered for the current LEZ testnet: it is deployed and
    tested on it.
08. Any other Logos component used as a dependency, including Basecamp, uses the
    current testnet release.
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

- CDP and stablecoin protocol design (MakerDAO, Synthetix, Indigo or similar),
  in particular liquidation and first-loss mechanics
- Price-feed failure modes and manipulation resistance
- RISC Zero zkVM program development in Rust, or Solana/SVM program development
- Qt, QML and C++ front-end development (Logos ui modules) for DeFi applications

## ⏱ Timeline Expectations

Estimated duration: **12–16 weeks**

The applicant's own timeline is part of the roadmap shared privately in the
final stage of the process.

## 🌍 Open Source Requirement

All code must be released under the **MIT+Apache2.0 License**.

## 📚 Resources

- [RFP-001 — Admin Authority Library](./RFP-001-admin-authority-lib.md)
- [RFP-002 — Freeze Authority Library](./RFP-002-freeze-authority-lib.md)
- [RFP-005 — Multisig and Coordination](./RFP-005-multisig-and-coordination.md)
- [RFP-008 — Lending & Borrowing Protocol](./RFP-008-lending-borrowing-protocol.md)
- [RFP-013 — Reflexive Stablecoin Protocol](./RFP-013-reflexive-stablecoin-protocol.md)
- [RFP-014 — Liquidation & Auction Engine](./RFP-014-liquidation-auction-engine.md)
- [RFP-019 — On-Chain TWAP Oracle](./RFP-019-twap-oracle.md) (canonical oracle
  price data standard)
- [RFP-020 — RedStone Off-Chain Oracle Adaptor for LEZ](./RFP-020-redstone-oracle-adaptor.md)
- [RFP-022 — Wrapped ERC-20](./RFP-022-wrapped-erc20.md)
- [Logos Execution Zone repository](https://github.com/logos-blockchain/logos-execution-zone)
- [LEZ actor program development book](https://github.com/logos-blockchain/logos-execution-zone/tree/moudy/guide-mdbook-fixes/docs/actor-program-development-book/src)
  (draft)
- [Appendix: CDP Synthetics Ecosystem](../appendix/synthetics-ecosystem.md)
  (deployed protocols, fees and liquidation incentives)
- [Synthetix SIP-302 (Pools V3)](https://sips.synthetix.io/sips/sip-302)
- [Synthetix: Hadar release synths](https://blog.synthetix.io/new-synths-update-for-the-upcoming-hadar-release/)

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
