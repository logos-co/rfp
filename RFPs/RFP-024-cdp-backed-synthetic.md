---
note: This metadata is for internal programme tracking only. It is not part of this specification and does not form part of its requirements.
id: RFP-024
title: CDP-Backed Synthetic Assets
tier: L
status: draft
category: Applications & Integrations
dependencies:
  - id: RFP-019
    reason: Price feeds are read through the LEZ oracle price data standard defined in RFP-019; RFP-019 (TWAP) and RFP-020 (RedStone) feeds are illustrative sources.
  - id: LEZ-token-program
    reason: Requires a token program compatible with the LEZ testnet 0.4 actor model, with mint, burn and transfer authorised by PDAs of the deployment, for sASSET and for the collateral held by positions.
---

# RFP-024 — CDP-Backed Synthetic Assets

> **Status:** Draft. This RFP is not yet open for expressions of interest.

> **Note.** This specification describes an outcome that may benefit the Logos
> ecosystem. It is a proposal rather than an instruction. Its requirements
> reflect the technical compatibility with the Logos technology stack and are
> the criteria against which proposals and milestones are evaluated. Logos makes
> no representation as to the legal or regulatory treatment of this
> specification or any implementation of it in any jurisdiction.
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

Build a collateralised debt position (CDP) synthetic-asset protocol on the Logos
Execution Zone (LEZ), delivered for LEZ testnet 0.4. Users lock collateral in a
position and mint a synthetic token (sASSET) that tracks the price of another
asset, such as `sETH`, `sBTC`, `sXMR` or `sZEC`, as reported by a price feed.
Positions that fall below their liquidation threshold are liquidated against a
stability pool of sASSET deposits, in the style of Liquity. A single deployment
of the program supports several synthetics, each with its own price feed and
risk parameters, and anyone may deploy and configure their own. The team likely
to succeed has CDP protocol design experience (Liquity, MakerDAO, Synthetix or
similar) and has integrated price oracles.

## 🔥 Why This Matters

A synthetic asset gives LEZ programs price exposure to an asset that is not on
LEZ. sASSET is a fungible LEZ token that DEXes, lending markets and other LEZ
programs can integrate. Several protocols issue synthetics for many assets from
one system: Synthetix V2 issued `sETH`, `sBTC` and `sXMR` from one debt pool
shared by all its stakers, and Indigo and Youves issue several synthetics from
per-position CDPs. Liquity introduced the stability pool, which absorbs
liquidated debt from pre-deposited tokens within the liquidation transaction.
The [CDP Synthetics Ecosystem appendix](../appendix/synthetics-ecosystem.md)
compares these protocols.

## 🎯 Desired Properties

- **Permissionless:** anyone can open a position, repay debt, deposit in a
  stability pool or trigger a liquidation, with no whitelist or special
  permission.
- **Multi-synthetic:** one deployment issues several synthetics, each with its
  own price feeds, risk parameters and stability pool.
- **Neutral:** no hardcoded authority holder, fee recipient, price feed or
  production parameter value.
- **Independent deployments:** anyone can deploy the program again with their
  own configuration; deployments share no state or authority.
- **Contained failures:** a failing price feed or an unabsorbed loss in one
  synthetic affects other synthetics only as far as the debt model allows (see
  Open Question 1).
- **Sound state:** collateral, debt and stability pool accounting invariants
  always hold.
- **Private-account capable:** users can hold sASSET and collateral in private
  accounts and interact with the program from them.

## 🧩 Design Decisions and Technical Constraints

- **Liquidation against a stability pool:** the baseline. In a keeper-based CDP,
  a liquidator buys the synthetic on the market, repays the debt and claims the
  collateral at a discount. For a synthetic that tracks a volatile asset and has
  a thin secondary market, the synthetic can cost more than the discount by the
  time it is bought, and unliquidated positions leave bad debt. With a
  stability pool, the debt is burned from pre-deposited sASSET within the
  liquidation transaction, and the seized collateral is credited to depositors.
  Alternatives are Open Question 3.
- **Liquidation compensation:** as in Liquity, the account that triggers a
  liquidation receives a liquidation reserve, deposited when the position opens
  and refunded when it closes, plus a capped share of the position's collateral.
- **Fees:** any fees configured for a deployment are split between configured
  recipients in configured shares. A synthetic's stability pool can be a
  recipient. Fees may be zero.
- **One engine, many synthetics:** the mint, repay and liquidate logic is the
  same whichever asset is tracked, so a synthetic is added by configuration. Much
  of a synthetic's risk comes from its price feeds (redundancy, liquidity of the
  underlying markets, manipulation resistance), so each synthetic has price
  guards and a documented feed assessment.
- **Price feeds:** prices are read from price-feed programs by message and follow
  the [RFP-019](./RFP-019-twap-oracle.md) oracle price data standard (asset
  identifiers, price, confidence, timestamp, source). A TWAP of a LEZ pool
  trading an sASSET is not suitable as a price feed for that sASSET.
- **Public position and pool state:** by design, so that any account can check a
  position's c-ratio and trigger its liquidation.
- **Governance token:** its design and distribution are out of scope.
- **Infrastructure:** operating price feeds, keepers or any other
  infrastructure the program relies on is out of scope.
- **Deployment and authorities:** mainnet deployment is not part of this RFP:
  whether, when and by whom the software is deployed is a matter for those who
  deploy it. The identity of persons holding the admin and freeze authorities,
  and the exercise of those authorities, including the choice of collateral,
  synthetics, price feeds, fee recipients and parameter values, in any
  deployment, are matters for the relevant independent deployer or operator and
  are outside the scope of this RFP.

### Platform Dependencies

The program depends on the capabilities below on LEZ testnet 0.4, with status as
at the date of this specification. Specific RFPs are named only as illustrative
examples. Proposals state which implementation of each capability they build
against, and how a change to its interface would be absorbed.

1. **Price feeds.** An ASSET/USD price feed for each demonstrated synthetic,
   sourced from outside LEZ and following the RFP-019 price data standard.
   [RFP-020](./RFP-020-redstone-oracle-adaptor.md) specifies an example and
   delivers BTC/USD, ETH/USD, SOL/USD, XMR/USD and ZEC/USD feeds on testnet 0.4.
2. **LEZ token program,** with mint, burn and transfer authorised by PDAs of the
   deployment: for sASSET and for the collateral held by positions.
3. **Admin and freeze authority (soft).** Bounded admin and freeze capabilities
   for the roles in Technical Request item 08.
   [RFP-001](./RFP-001-admin-authority-lib.md) and
   [RFP-002](./RFP-002-freeze-authority-lib.md) specify examples.

## ❓ Open Questions

1. **Debt model.** Should debt be shared across all synthetics (as in Synthetix
   V2), shared within a pool, or isolated per position (as in Liquity)? How does
   a price move in one synthetic affect positions in the others, and what are the
   failure modes?
2. **Adding synthetics and collateral.** Can a synthetic or a collateral asset be
   added to a live deployment, or are they fixed at initialisation (as in
   Liquity)? If they can be added, who adds them, and what bounds a new one (for
   example a low starting debt ceiling)?
3. **Liquidation mechanism.** Should the stability pool be mandatory? If a
   proposal uses another absorption mechanism, how does it handle the
   thin-secondary-market case in Design Decisions, and should it reuse the
   [RFP-014](./RFP-014-liquidation-auction-engine.md) engine?
4. **Pool shortfall.** What happens when the stability pool cannot cover a
   position's debt in full: redistribution of the remaining debt and collateral
   to other positions (as in Liquity), a keeper fallback, or something else?
5. **Price denomination.** sASSET is priced as ASSET/USD and collateral is valued
   in USD. Should pricing instead be against a LEZ-native unit, such as the
   native token or a LEZ stablecoin like the one in
   [RFP-013](./RFP-013-reflexive-stablecoin-protocol.md)?
6. **Collateral.** What collateral should the program support or expect: the
   native token, the RFP-013 stablecoin, wrapped assets via RFP-022, or
   something else?
7. **Demonstrated synthetics.** Should one of the two demonstrated synthetics be
   `sXMR` or `sZEC`, given that RFP-020 delivers XMR/USD and ZEC/USD feeds on
   testnet 0.4, or is the choice left to proposals?
8. **Price guards.** Should a synthetic use several price feeds combined by
   median, with a maximum deviation between feeds and a maximum price age? How
   does liquidation behave when the price fails a guard?
9. **Admin and freeze authority.** Can the program be viable with neither an
   admin authority (to change parameters) nor a freeze authority (to pause
   minting and collateral withdrawal)? If either is kept, what does it control,
   and how does that fit the Neutral property? Who holds it, and how it is
   exercised, is for the relevant independent deployer or operator.
10. **Competing deployments.** Several deployments may each issue an `sETH`.
    These are distinct tokens from the token program's point of view, though
    they may trade against each other on a DEX. Is that acceptable as is, or
    should the delivery help tell deployments apart (token metadata, a GUI view
    of each deployment's parameters, feeds and authorities)?
11. **Lending-market substrate.** Should position accounting (collateral, debt,
    c-ratios, price-feed valuation) be built on an existing LEZ lending market,
    such as one implementing [RFP-008](./RFP-008-lending-borrowing-protocol.md),
    in the style of MakerDAO's Direct Deposit modules? The stability pool stays
    required, and the program works without the lending market.
12. **Keeper software.** Should the delivery include reference software that
    third parties may choose to run to monitor positions and trigger
    liquidations? Liquidation remains permissionless and does not depend on it.
13. **Formal verification.** Should the invariants in Technical Request item 10
    be formally verified?

## ⚠️ Identified Risks

- **Price feed manipulation or failure:** a manipulated, stale or thinly sourced
  feed can let positions mint too much or be liquidated unfairly.
- **Collateral price collapse:** a fast fall in collateral value can leave debt
  above collateral value before positions are liquidated.
- **Stability pool exhaustion:** liquidations larger than the pool's deposits
  fall to the shortfall mechanism (Open Question 4) and can reach other
  positions.
- **Authority misuse:** admin and freeze authorities can change parameters or
  pause operations, depending on how a deployment configures them.
- **Fragmentation:** competing deployments split liquidity across distinct
  tokens (Open Question 10).
- **Liquidation economics:** the compensation may not cover the cost of
  triggering a liquidation, including reverted attempts and MEV.

## ✅ Technical Request

These are subject to changes as we progress with the RFP selection process.

01. A single deployment issues several synthetics. Each is a fungible LEZ token
    (sASSET) tracking the price of one asset as reported by its configured price
    feeds, with its own risk parameters and stability pool.
02. A user opens a position by depositing collateral from the deployment's
    collateral allow-list and minting sASSET, provided the position's
    collateralisation ratio (c-ratio) at the current price is at or above the
    synthetic's minimum. A holder can add or withdraw collateral, mint further
    and repay in any amount. Withdrawals and mints that would leave the position
    below the minimum c-ratio are rejected, and repaying the full debt releases
    all collateral. Only the holder can withdraw collateral, mint or close;
    anyone can repay debt or add collateral.
03. Each synthetic has a configurable debt ceiling and an issuance cap relative
    to its stability pool deposits, and each collateral asset a configurable
    concentration cap. Mints that would exceed any of them are rejected.
04. Fees follow Design Decisions: configured recipients and shares, with
    stability pool depositors credited pro rata to their deposits.
05. Prices are obtained by message from the configured price-feed programs and
    follow the RFP-019 price data standard. A synthetic's price guards (see Open
    Question 8) reject mints and collateral withdrawals when the price fails
    them. The proposal specifies and documents how liquidation behaves in that
    case.
06. Any account can trigger the liquidation of a position whose c-ratio is below
    the synthetic's liquidation threshold, and receives the liquidation
    compensation: the reserve and a share of the position's collateral, capped
    per synthetic.
07. Any account can deposit sASSET into a synthetic's stability pool and
    withdraw its deposit, less its share of debt absorbed by liquidations. On
    liquidation, the program burns sASSET from the pool equal to the position's
    debt, credits the position's collateral (less the compensation share, and up
    to the debt's value plus the configured liquidation penalty) to depositors
    pro rata, and returns any remaining collateral to the position holder.
    Burning, writing off the debt and crediting collateral happen in one
    transaction and succeed or fail together. The proposal specifies and
    implements what happens when the pool cannot cover the debt (see Open
    Question 4).
08. These are set at initialisation and, where the deployment allows it, changed
    through its admin authority: the collateral allow-list and concentration
    caps; for each synthetic, its price feeds, minimum c-ratio, liquidation
    threshold, penalty, reserve and compensation share and cap, debt ceiling,
    issuance cap and price guards; any fees, fee recipients and shares; the
    program account ids of the price-feed, collateral-token and sASSET token
    programs; and the admin and freeze authorities. The freeze authority can
    pause minting and collateral withdrawal, per synthetic or for the whole
    deployment, while repayment, adding collateral, liquidation and stability
    pool withdrawals remain available.
09. The program emits events for position changes, liquidations, stability pool
    deposits and withdrawals, and configuration changes.
10. For each synthetic, outstanding sASSET supply equals the total debt recorded
    across positions (except debt redistributed under the pool shortfall
    mechanism, which is accounted for separately); no user operation other than
    a price change leaves a position below the minimum c-ratio; and in each
    stability pool, depositors' withdrawable deposits, collateral gains and fee
    income equal the pool's holdings, up to documented rounding. Mint, repay and
    liquidation flows do not depend on a credit to a private account being
    delivered in the same transaction.
11. The cost of liquidating a position does not grow with the number of stability
    pool depositors.
12. Users can hold sASSET and collateral in private accounts and interact with
    the program from them. Position and stability pool state are held in public
    accounts, and before a user confirms an operation from a private account,
    the GUI shows what will be recorded in public state.
13. sASSET and the program expose a documented message interface, so that DEXes,
    lending markets and other LEZ programs can integrate sASSET without changes
    to this program.
14. The mini-app shows, for each of the user's positions: collateral, debt,
    c-ratio, liquidation price, and the current price with its age. For each
    synthetic: total debt, debt ceiling, issuance cap headroom and stability pool
    deposits. For each of the user's stability pool deposits: the deposit, the
    collateral gained from liquidations and any fee income. The CLI can trigger
    a liquidation.
15. Documentation states the testnet default value of every configuration
    parameter and how it affects position safety; for each synthetic configured
    on testnet, its price feeds, their redundancy and manipulation resistance;
    the threat model of each collateral asset used in testing; and the cost of
    triggering a liquidation, including reverted attempts, relative to the
    compensation, with the MEV considerations of the liquidation flow.
16. A threat model covers at least price-feed manipulation, collateral price
    collapse, stability pool exhaustion, and misuse of the admin and freeze
    authorities. The program undergoes an independent third-party security audit
    before any mainnet deployment, and the report is published. Proposals state
    whether the audit is in their scope and budget or procured separately.
17. At least two synthetics are configured on LEZ testnet 0.4.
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
    operations (open, mint, repay, collateral changes, stability pool deposit
    and withdrawal, liquidation, and the position and pool queries).
05. An IDL for the LEZ program, using [SPEL](https://github.com/logos-co/spel).
06. Documented compute unit usage of each operation (LEZ's per-transaction
    compute budget may change during testnet).
07. The LEZ program is delivered for LEZ testnet 0.4: it is deployed and tested
    on LEZ testnet 0.4.
08. Any other Logos component used as a dependency, including Basecamp, uses the
    testnet 0.4 release.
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

- CDP and stablecoin protocol design (Liquity, MakerDAO, Synthetix or similar),
  in particular liquidation and stability pool mechanics
- Price oracle integration and manipulation resistance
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
- [RFP-008 — Lending & Borrowing Protocol](./RFP-008-lending-borrowing-protocol.md)
- [RFP-019 — On-Chain TWAP Oracle](./RFP-019-twap-oracle.md) (canonical oracle
  price data standard)
- [RFP-020 — RedStone Off-Chain Oracle Adaptor for LEZ](./RFP-020-redstone-oracle-adaptor.md)
- [Logos Execution Zone repository](https://github.com/logos-blockchain/logos-execution-zone)
- [LEZ actor program development book](https://github.com/logos-blockchain/logos-execution-zone/tree/moudy/guide-mdbook-fixes/docs/actor-program-development-book/src)
  (draft)
- [Liquity v1 repository](https://github.com/liquity/dev) (stability pool and
  liquidation design)
- [Appendix: CDP Synthetics Ecosystem](../appendix/synthetics-ecosystem.md)
  (deployed protocols, fees and liquidation incentives)
- [Synthetix SIP-302 (Pools V3)](https://sips.synthetix.io/sips/sip-302)
- [Synthetix: Hadar release synths](https://blog.synthetix.io/new-synths-update-for-the-upcoming-hadar-release/)

The Resources listed above, and any third-party material referred to elsewhere
in this specification, are for informational purposes only and are intended
solely as guidance regarding tools or other artefacts that may be relevant to
preparing a Submission under the Program. They may include, or may refer to,
earlier published specifications, some of which may have received Submissions.
Logos does not endorse or approve, and makes no representation regarding, any
Submission or referenced material. It is ultimately the Applicant’s
responsibility to determine whether, and how, if at all, to use any Resource.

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
