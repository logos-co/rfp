---
id: RFP-022
title: Privacy-Preserving Wrapped ERC-20 and Ether Bridge for LEZ
tier: L
status: closed
category: Developer Tooling & Infrastructure
dependencies:
  - id: RFP-021
    reason: The trustless Ethereum state attestation primitive is what the LEZ bridge program uses to verify a deposit really happened on Ethereum, as specified in Functionality.
  - id: RFP-001
    reason: Admin authority governs the supported-token registry and the deposit/redemption caps, as specified in Functionality.
  - id: RFP-002
    reason: Freeze authority provides the circuit breaker to halt minting and/or redemption, globally or per token, if a proof-system or vault vulnerability is suspected.
  - id: LP-0013
    reason: Token authority primitives are required for the LEZ program to mint wrapped tokens on verified deposit, and burn them on redemption.
---

<!-- Don't forget to add this RFP to the table in README.md (between RFP_TABLE_START / RFP_TABLE_END markers) -->

# RFP-022 — Privacy-Preserving Wrapped ERC-20 and Ether Bridge for LEZ

> **Combined proposals.** Proposals that cover both this RFP and
> [RFP-021](./RFP-021-ethereum-state-attestation.md) (the Ethereum state
> attestation primitive this bridge depends on) will be given preference.

> **Note.** This specification describes an outcome that may benefit the Logos
> ecosystem. It is a proposal rather than an instruction. Its requirements
> reflect the technical compatibility with the Logos technology stack and are
> the criteria against which proposals and milestones are evaluated. Logos makes
> no representation as to the legal or regulatory treatment of this
> specification or any implementation of it in any jurisdiction.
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

Build a trustless, privacy-preserving lock-and-mint bridge that lets ERC-20
tokens and native ETH, held on Ethereum, enter LEZ as wrapped assets backed one
to one by the escrowed originals, and exit back to Ethereum on redemption.

An Ethereum-side vault contract escrows deposits. A LEZ-side program mints the
corresponding wrapped token once it has cryptographically verified, with no
trusted intermediary, that the deposit really happened on Ethereum; that
verification is the attestation primitive specified in
[RFP-021](./RFP-021-ethereum-state-attestation.md), which this RFP consumes
rather than rebuilds. Redemption reverses the flow: burning the wrapped token on
LEZ entitles the holder to release the original ERC-20 from the vault, again on
cryptographic proof alone.

Neither leg may publish data that connects its two ends: an Ethereum deposit
must not name its LEZ destination, a LEZ burn must not name its Ethereum
destination, and no signal other than amount, token and timing may narrow down
which LEZ mint a deposit funded or which Ethereum release a burn triggered
(Privacy Preservation #1 to #3). Where the design leaves a correlation
observable, the proposal must document which correlation it is, why it remains,
and what an observer can infer from it.

Teams will need experience with zero-knowledge proof systems, privacy-preserving
protocol design, Solidity smart-contract development, and LEZ program
development.

## 🔥 Why This Matters

LEZ separates public and private state: private account state is held on chain
only as commitments, and private state transitions are verified by
zero-knowledge proof without revealing the accounts, balances or program inputs
involved. Beneath it, Logos Blockchain's Cryptarchia consensus lets a block
proposer prove its eligibility without revealing its identity or stake, and the
Blend network relays block proposals through other nodes so the proposer's
network origin is not exposed. To let users move assets in from public
blockchains such as Ethereum, that move has to happen while preserving Logos'
principle of sovereignty: no custodian, signer, or federation needs to be
trusted with a user's assets or identity along the way.

Wrapped tokens are what let users bring assets they already hold, and whose
value is already established, on Ethereum into that private DeFi, spending them
there directly or posting them as collateral: the privacy-preserving DEX
([RFP-004](./RFP-004-privacy-preserving-dex.md)), the lending protocol
([RFP-008](./RFP-008-lending-borrowing-protocol.md)), the reflexive stablecoin
([RFP-013](./RFP-013-reflexive-stablecoin-protocol.md)), and the price feeds
that collateralise them ([RFP-019](./RFP-019-twap-oracle.md),
[RFP-020](./RFP-020-redstone-oracle-adaptor.md)). This RFP invites proposals for
that wrapping primitive for the Ethereum leg. Bitcoin, Monero, and Zcash are
outside the scope of this RFP: [RFP-003](./RFP-003-atomic-swaps.md) covers
direct, trustless swaps between those assets and LEZ assets, and alternative
approaches such as wrapped Bitcoin or synthetic assets are likewise out of scope
here.

RFP-003 explicitly carved Ethereum out of its scope for this reason. Bitcoin,
Monero, and Zcash lack general smart-contract expressiveness, so a trustless
swap protocol, which needs a counterparty online at the same time to complete
the trade, is the only construction available for them. Ethereum's
programmability makes a wrapping bridge possible instead, and wrapping is the
better choice on every count that matters here: a deposit does not need a
counterparty to be online, so the exchange is non-interactive; it needs no
additional infrastructure such as a market of counterparties or order matching;
and unlike a swap, which merely trades an external asset for one already on LEZ,
wrapping creates a genuine LEZ-native representation of the external asset
itself, which is what lets it be deposited into an AMM pool, posted as loan
collateral, or otherwise composed with LEZ DeFi programs directly.

### Linkability between Ethereum and LEZ events

Ethereum is public: the deposit and the release it eventually triggers are
visible to anyone. A conventional lock-and-mint bridge adds to that a deposit
event naming both the Ethereum depositor and the LEZ recipient, and a redemption
event naming the Ethereum destination alongside the LEZ account that funded it,
each permanently binding a traceable Ethereum identity to LEZ activity for
anyone to read.

The applicant must document every correlation the design leaves observable
between an Ethereum deposit and the LEZ mint it funds, and between a LEZ burn
and the Ethereum release it triggers: which signal carries it, why it remains
given what a lock-and-mint bridge to a public chain necessarily reveals, and
what an observer can infer from it.

### Target tokens

Wrapping is one of several ways to make assets available as collateral and
liquidity on LEZ, alongside native LEZ assets and synthetics. The design must
support registering at least USDC, USDT, DAI, and WETH, which between them cover
6- and 18-decimal tokens and a token whose transfer functions do not return a
boolean (USDT, Functionality #17).

### Bridge risks: hacking

Chainalysis found that cross-chain bridge protocols accounted for 64% of the
$3.1B stolen from DeFi in 2022, the single largest category that year. A large
share of that historical loss traces to compromised custody of validator or
multisig keys (Ronin, Harmony Horizon, Multichain); this RFP's cryptographic
verification design is aimed directly at that vector, since it requires no
signer, validator, or federation to be trusted with a key at all. But key
custody is not the only cause, and by some reasonable ways of counting is not
even the largest: a comparable or larger share of losses (Wormhole, Nomad, BNB
Bridge, Poly Network) came from bugs in verification logic itself, a risk a
cryptographic design does not remove, because it depends on that logic being
correct (see
[Appendix: Bridges and Wrapped Tokens](../appendix/bridges-and-wrapped-tokens.md)
for the sourced figures, per-hack root causes, and the exact Chainalysis
citation). The verification logic is therefore fixed at deployment (Security
#8). Mutable verification logic carries two distinct risks: whoever can change
it can point the bridge at a verifier that accepts anything, and an upgrade made
in good faith can ship a catastrophic bug. The first has no documented
cross-chain bridge example; the second caused Nomad (~$190M) and nearly caused a
second Ronin incident in 2024 ($12M, returned). Verification logic correctness
(audit, formal methods, extensive adversarial testing) is a security requirement
of the same order as eliminating signer trust. Per-token and global caps and an
admin-governed freeze authority remain as operational safety nets against both
failure modes.

## 🏗 Design Rationale

### The privacy requirement, stated precisely

Deposit amount and depositor address, and release amount and recipient, are
public on Ethereum by construction: ordinary token transfers, not designed away.
The hard requirement is precise about what it covers instead: **no information
other than amount, token, and timing may enable an adversary who observes all
public state on both chains, indefinitely, and who may themselves deposit and
redeem, to link an Ethereum deposit to the LEZ mint it funded, or a LEZ burn to
the Ethereum release it triggered.**

- **Inbound.** No signal other than amount, token, and timing may narrow down
  which LEZ mint an Ethereum deposit funded, beyond uniform probability over the
  remaining candidates. Formalised as a testable requirement in Privacy
  Preservation #1, below.
- **Outbound.** No signal other than amount, token, and timing may narrow down
  which Ethereum release a LEZ burn triggered, beyond uniform probability over
  the remaining candidates. Formalised as a testable requirement in Privacy
  Preservation #2, below.

Both are stated relative to this *anonymity set*, the candidates amount, token,
and timing leave unresolved, and degrade to nothing when that set is small.
Sizing and minimising it (amount and timing above all, see Soft Requirement 1,
Committed amounts, below) is a first-class requirement. Privacy comes from
making these public facts *uninformative about which counterparty they pair
with*, not from hiding them.

Three further consequences follow from what stays public, and proposals must
address each:

- **Amounts correlate.** A deposit of 1,337.42 USDC followed by a mint of
  1,337.42 wUSDC is matched by elimination regardless of what cryptography sits
  between them. The amount visible on the Ethereum side must not act as a
  fingerprint. Restricting transfers to a fixed set of per-token denominations
  is the simpler and better-understood mitigation, and is the expected baseline
  for this RFP; recording amounts as value commitments is stronger but
  considerably heavier, and is specified as a soft requirement below.
- **Timing correlates.** A deposit followed promptly by a mint, at a quiet
  moment, is matched by inspection. The protocol must not force users into
  correlated timing, and the UI must encourage some delay.
- **Fee payers correlate.** If the user pays their own gas to mint or release,
  the funding source of that account re-identifies them and the construction
  collapses. Permissionless relayers paid out of the bridged amount are the
  conventional mitigation, with the destination bound into the proof so a
  relayer cannot redirect funds or overcharge.

### Trust model

This bridge is **trustless**. It requires no trust in signers, validators,
attestor federations, relayers, or proof-generation services. A user relies only
on the correctness of the proof system, the security of the Ethereum network,
the security of the LEZ network, and the issuer of the underlying ERC-20 token.

The last of these is inherited from the token, not introduced by the bridge.
Some issuers retain administrative powers over their contracts, such as the
ability to freeze or blacklist addresses, and upgradeable tokens can have their
logic changed. Such an issuer could block redemption by blacklisting the vault
or a release destination, or by altering the token contract. Because the vault
pools every deposit of a given token, an action against the vault affects all
holders of that wrapped token at once, not just one user. The bridge cannot
remove this dependency; holding the wrapped token carries the same issuer risk
as holding the underlying asset on Ethereum.

The protocol should not depend on any specific off-chain participant at all: a
deposit or burn should not need a particular counterparty online to complete,
consistent with the non-interactive design this RFP requires (see Why This
Matters). Where an off-chain participant is unavoidable, for example relaying a
transaction or generating a proof, that role must be permissionless so any
single participant declining to act never blocks the user, and no participant
may be trusted with anything beyond that: never able to steal, redirect, forge,
censor selectively, or deanonymise. Proposals must identify every such
participant and justify that none of them, individually or as a class, can block
a user's deposit or burn from eventually completing.

These constraints apply to the permissionless off-chain participants, the
relayers and provers, and none of them may block or single out a user. They do
not restrict the controls of an entity deploying its own configuration
(Functionality #16): token registration and deregistration, caps, and global or
per-token freezes (Functionality #10, #11, #14).

Caps and the freeze authority remain in place as operational safety mechanisms
independent of the cryptographic trust model. Note that the freeze authority can
necessarily operate at token and protocol granularity only: it cannot freeze an
individual user's holdings, because the protocol does not know whose are whose.
This is a designed consequence of the privacy guarantees, not a gap, and must be
documented as such.

### Loss of access

Once minted, a wrapped token is an ordinary LEZ token: whoever holds it, however
they acquired it (received directly from their own deposit, or bought on an AMM
from someone else), can burn it and claim the underlying Ethereum asset.
Redemption depends only on holding the token, never on the original depositor's
credentials.

The credentials-recovery problem is narrower than that, and specific to the two
windows where a claim is outstanding: between depositing on Ethereum and
claiming the mint on LEZ, and between burning on LEZ and claiming the release on
Ethereum. In any design meeting these requirements, the protocol cannot identify
who owns what, so there is no administrative recovery path if a user loses
access to a deposit or burn before it is claimed. This is the largest UX risk in
the RFP and must be designed against rather than disclaimed: a user must be able
to recover every one of their own unclaimed deposits and unreleased burns from
their existing wallet seed alone, with no other information and no separately
backed-up secret. Concretely, if data loss occurs between lock and mint, or
between burn and release, the client must be able to rediscover and re-derive
everything it needs from the user's seed plus on-chain state, with no dependence
on locally-cached state that isn't recoverable that way. A construction where
the claim or entitlement data can be regenerated from on-chain events or state
(for example, re-deriving a proof from a deposit event the user's own keys can
scan for) is preferred over one that generates an ad hoc secret at deposit or
burn time with no on-chain trace, since the latter is unrecoverable the moment
that secret is lost, however it was backed up.

### Token registry and decimal normalisation

The registry is admin-curated rather than permissionless: anyone can deploy an
ERC-20 on Ethereum, and a bridge that minted a wrapped representation for any
token a depositor names would inherit every failure mode of an open listing
process. Curation defends against several distinct problems a permissionless
registry cannot:

- **Metadata and configuration errors.** A wrong symbol, name, or decimals value
  in the LEZ mint, whether an honest mistake or deliberate, corrupts every
  downstream integration that reads that metadata, and is exactly the class of
  error the decimals-conversion requirement below exists to catch. Curated
  registration is the point at which that check happens.
- **Scam and impersonation tokens.** A permissionless registry lets anyone
  deploy a token with a name or symbol crafted to be confused with an
  established asset, and have the bridge mint a wrapped version
  indistinguishable in a wallet UI from the real thing. Curation is what
  prevents the bridge itself from becoming a vector for that.
- **Unbounded registry growth.** Every registered token adds to on-chain state
  that the bridge program and its clients must read and iterate over; an
  open-ended, permissionless list of approved tokens has no bound on this cost,
  where a curated registry does.

Because the design is open source, and supports multiple independently
configured entities on both chains (Functionality #16), curation also enables
competition: multiple entities or DAOs can each run their own configuration,
with their own token registry and admin policy, competing on the quality of
curation and the resulting reputation of their specific wrapped tokens, rather
than the ecosystem depending on one canonical, centrally-curated list.

Each supported ERC-20 is registered individually by the admin authority: its
Ethereum contract address, its LEZ wrapped-token mint, its decimals, its
permitted transfer amounts, and its per-token caps. ERC-20 tokens do not share a
common decimals convention (6 for USDC, 8 for WBTC, 18 for WETH and DAI); the
wrapped LEZ mint for each token must document its own decimals and the exact
conversion applied on mint and burn, and registration must reject any token
whose values cannot be represented exactly in the chosen LEZ mint precision.

### Finality and reorg protection

Wrapped tokens must not be minted against an Ethereum deposit that a reorg could
still remove, and the vault must not release against a LEZ burn that is not yet
final. Both directions require a configured finality condition on the source
chain. The chosen depth is a direct trade-off between user-facing latency and
reorg risk; proposals must recommend a specific default depth for each direction
and document the residual risk it leaves. The depth must also be configurable by
the admin authority per deployment, for the same reason the token registry is
(see "Token registry and decimal normalisation" above): different deployers may
reasonably want to strike the latency-versus-risk balance differently, and a
fixed, hard-coded depth would foreclose that choice.

Once a user's claim is valid it must remain valid indefinitely, since delayed
submission may be used to reduce timing correlation, and a valid claim must not
expire as a result.

### Fee structure

This RFP requires that the program support a protocol fee on both minting
(deposit-side) and burning (redemption-side) of the wrapped token on LEZ. The
rate itself is not mandated: it must be configurable by the admin authority per
deployment, for the same reason the token registry and finality depth are (see
"Token registry and decimal normalisation" and "Finality and reorg protection"
above), so different deployers can compete on sustainability and fee policy
rather than being locked into one rate. This RFP does not mandate a fee on the
Ethereum side; the focus here is the Logos ecosystem and its privacy-preserving
LEZ side, and an Ethereum-side protocol fee is left to the proposal if it
chooses to specify one.

Configuration proposals must specify:

1. **Denomination.** Whether the fee is charged in the wrapped token itself, in
   native LEZ tokens, or a mix of both, with the design rationale for the
   choice. Charging in the wrapped token keeps the fee self-contained to the
   asset being bridged and requires no separate LEZ balance from the user;
   charging in native LEZ tokens routes value to the LEZ token instead and
   requires the user (or their relayer) to hold it. Proposals may support more
   than one denomination if the admin authority can select between them per
   deployment.
2. **Rate.** The initial rate and range, and the mechanism (a
   governance-activatable fee switch gated by the admin authority per RFP-001 is
   the expected baseline) by which the admin authority adjusts it per
   deployment.
3. **Collection point.** Whether the mint-side fee is deducted at claim time,
   and the burn-side fee at burn or at release, and how partial amounts (after
   fee deduction) interact with the fixed-denomination requirement in "The
   privacy requirement, stated precisely," above.
4. **Routing.** The destination of collected fees (the deploying entity's
   treasury, relayer compensation, burn, or a combination).

Whatever the denomination and rate, any fee paid by a user (protocol or relayer)
must take a value that does not distinguish their transaction from others, since
a distinctive fee is itself a fingerprint; this constraint applies regardless of
which token the fee is charged in.

### One program pair = one chain pair

A given instance of the LEZ program, under a given configuration, supports a
single EVM chain ID. The reason is blast-radius containment: an incident on one
EVM chain, whether a reorg, a consensus bug, or a compromised token contract,
should not contaminate the wrapped supply backed by another chain.

This raises the question of whether USDC deposited from EVM chain A should be
represented by the same LEZ token as USDC deposited from EVM chain B. Separation
reduces risk, since a failure on one chain leaves the other chain's wrapped
supply untouched. Unification increases liquidity, and increases privacy, since
a mint of USDC on LEZ could then have originated from any of several chains,
enlarging the anonymity set.

This RFP is written assuming separation, and Functionality #15 and Soft
Requirement #5 reflect that. Applicants are welcome to argue for either
direction, with the reasoning made explicit.

## ✅ Scope of Work

### Hard Requirements

Use the FURPS framework. Each numbered item should be a testable statement.

#### Functionality

01. Implement an EVM smart contract vault that escrows deposits of any ERC-20 in
    the supported-token registry, plus native ETH deposited directly: a user
    locking ETH must not be required to convert it to WETH or any other ERC-20
    themselves first.
02. A deposit must not publish, store, or otherwise reveal its LEZ destination.
    No Ethereum transaction argument, event, or contract state may identify the
    account that will receive the wrapped tokens.
03. Implement a LEZ bridge program that mints the corresponding wrapped token on
    cryptographic verification of a valid Ethereum deposit. Verification must
    require no trusted party, and must consume the attestation primitive from
    [RFP-021](./RFP-021-ethereum-state-attestation.md) rather than implementing
    its own Ethereum consensus and inclusion verification. Uniqueness (that one
    deposit cannot be minted against twice, per Reliability #3) is this
    program's responsibility, keyed on the statement identifier the attestation
    carries.
04. Minting must support both a private LEZ account and a public LEZ account as
    the destination, at the depositor's choice.
05. Implement a burn path on the LEZ bridge program that entitles the holder to
    release the original asset from the Ethereum vault. The burn must not
    publish, store, or otherwise reveal its Ethereum destination.
06. Burning must support the wrapped token being held in, and burned from,
    either a private or a public LEZ account, at the holder's choice.
07. The Ethereum vault releases the original asset (the deposited ERC-20, or
    native ETH) on cryptographic verification of a valid LEZ burn, verified
    natively on Ethereum.
08. The amounts visible on Ethereum must not identify which mint or burn they
    correspond to. Proposals must state the mechanism chosen (fixed
    denominations are the expected baseline) and its effect on anonymity-set
    size.
09. A user must be able to recover every one of their own unclaimed deposits and
    unreleased burns from credentials they already hold, with no dependence on
    any server-side index and no separately-backed-up secret generated during
    the flow. This does not extend to the wrapped token itself: once minted, it
    is an ordinary LEZ token redeemable by whoever holds it, regardless of who
    made the original deposit.
10. An admin authority (per RFP-001) can register a supported ERC-20 (Ethereum
    address, LEZ wrapped mint, decimals, permitted amounts, caps) and deregister
    a token. Documentation needs to be provided to handle registration changes
    with minimum impact for users, including delisting of a token.
11. Global and per-token deposit and redemption caps, configurable by the admin
    authority, bound the maximum value that can be minted or released within a
    rolling window, as a rate limiter independent of the freeze authority. Cap
    enforcement per blockchain account is sufficient.
12. The finality depth required before a deposit may be claimed, and before a
    burn may be released, is configurable by the admin authority per deployment,
    defaulting to the depth recommended in Design Rationale, "Finality and reorg
    protection." A change to the configured depth must not invalidate a claim or
    release that was already valid under the previous depth.
13. A protocol fee can be charged on both minting and burning of the wrapped
    token on LEZ, in a denomination (wrapped token, native LEZ token, or a
    configurable mix, per Design Rationale, "Fee structure") and at a rate
    configurable by the admin authority per deployment. The fee value must not
    distinguish a user's transaction from others, consistent with Functionality
    #8. The admin can also set either fee to zero.
14. A freeze authority (per RFP-002) can pause minting and/or redemption, either
    globally or for a single registered token, on the Ethereum vault and the LEZ
    bridge program independently.
15. Each LEZ bridge program deployment refers to a specific EVM smart contract
    deployment on a specific chain (contract address plus chain ID as the
    identifier), and reciprocally, each EVM smart contract deployment refers to
    a specific zone instance (LEZ blockchain ID, zone ID, and program ID). The
    design must not assume Ethereum mainnet is the only chain a deployment can
    target: the same program and contract design must be deployable, unmodified,
    against any EVM chain, mainnet or testnet, with each pairing checked as part
    of proof verification so a deposit or registration valid for one pairing is
    never accepted as valid for another.
16. The design must let multiple entities each operate under their own
    independent configuration (token registry, fee recipients and rates, admin
    authority, caps, finality depth) on the same or different pairs of
    blockchain programs, with strict separation between them: one entity's
    configuration must have no privileged access over another's configuration or
    funds, as if each were a fully separate deployment. Document how a client
    identifies and switches between configurations.
17. The Ethereum vault must correctly deposit and release ERC-20s whose
    `transfer` and `transferFrom` do not return a boolean (USDT).

#### Usability

01. Build core functionalities for both users and admin in a Logos core module,
    enabling the delivery of different Logos ui modules to use these programs:
    depositing, claiming a deposit on LEZ, redeeming, releasing on Ethereum,
    recovering a position from user credentials, and reading and administering
    the supported-token registry and its permitted amounts. All off-chain
    software described here, including every user and admin interface, must be
    implemented as Logos modules: core modules for functionality and Logos ui
    modules for interfaces. The Ethereum vault contract and the LEZ bridge
    program are the only components that are not Logos modules, apart from any
    supplementary interface offered under Soft Requirement #5.
02. Provide a Logos mini-app, aka Logos ui module, covering the deposit and
    redemption flows end to end, position recovery, and a registry view showing
    supported tokens, permitted amounts, caps and current utilisation. Also
    provide a UI for the admin functionality; whether this is combined into one
    UI or delivered as two separate ones is left to the applicant's choice.
03. Any long-running off-chain component the design requires must be provided as
    a **Logos module accompanied by a Logos Core headless CLI/daemon**, runnable
    standalone, using LEZ module and Ethereum module for the respective chains
    access, configurable finality depth, structured logging, and a clean
    shutdown path. Document the operator journey end-to-end: install, configure,
    run, monitor.
04. Provide an IDL for the LEZ bridge program using the
    [SPEL framework](https://github.com/logos-co/spel).
05. The mitigations to the three correlation points in Design Rationale, "The
    privacy requirement, stated precisely" (amount, timing, fee payer) must be
    enabled by default for users. The mini-app and CLI must show a clear
    indicator of what data would be leaked by the user's current choices, and
    default to the recommended parameters (fixed denomination, delayed
    submission, permissionless relayer) rather than requiring the user to select
    them.
06. Although minting and burning both support public LEZ accounts (Functionality
    #4, #6), the mini-app and CLI must default to inviting the user to mint
    into, and burn from, a private account: the private path is the pre-selected
    option in the flow, and choosing the public path instead requires an
    explicit action, consistent with Privacy Preservation #7.
07. Documentation and UI must clearly explain what is public and what is private
    at each step on both chains, so users can judge their own exposure.
08. Return clear, actionable error messages for all failure modes: unsupported
    token, invalid amount, cap exceeded, verification failure, insufficient
    finality, already claimed, and program or per-token frozen. Error messages
    must not reveal which deposit or burn a failed attempt referred to.
09. The UI must let users change the targeted Ethereum RPC address and the
    targeted LEZ sequencer or zone.
10. Publish the resulting modules in a module catalog of the team's own, built
    from the
    [Logos module catalog template](https://github.com/logos-co/logos-modules-release-base),
    so the modules are installable by Logos clients.

#### Reliability

01. Minting is atomic: a failed or rejected claim leaves the deposit claimable
    on retry and consumes nothing.
02. Redemption is atomic at each stage: a failed burn does not destroy wrapped
    tokens without preserving the holder's entitlement to release, and a failed
    release leaves that entitlement intact.
03. No deposit can be claimed twice and no burn redeemed twice,
    deterministically and under adversarial retry.
04. A valid claim remains valid indefinitely; later chain activity must never
    invalidate a user's outstanding entitlement.
05. Position recovery is complete: a client restored from user credentials
    alone, with no local state, rediscovers every claimable deposit and
    unredeemed burn.
06. Temporary RPC or connectivity failure on either chain leaves any off-chain
    component in a recoverable state, able to resume without duplicating work
    already done.
07. An interrupted user-side operation does not consume, corrupt, or expose the
    user's entitlement.
08. Proposals must integrate mature, audited proof-system implementations rather
    than reimplementing zero-knowledge primitives from scratch.
09. If any off-chain component is necessary, and expected to be run by a 3rd
    party, document the effect, and mitigate it, of an outage or malfunction of
    said component.
10. End-to-end integration tests exercise the full deposit and redemption round
    trip against a LEZ sequencer (standalone mode) and an Ethereum test network
    or local fork, and are included in CI.
11. Every hard requirement has at least one corresponding test.
12. Provide documentation in repo for the core module, covering the developer
    integration journey for both flows including position recovery.
13. Provide documentation in repo for the CLI and any operator-facing
    components, covering the core user and operator journeys respectively.
14. Provide documentation in repo for the deployer journey, covering how an
    entity stands up its own independently configured deployment (Functionality
    #16): registering tokens, setting fees, configuring the admin and freeze
    authorities, and the finality depth.

#### Performance

1. Verifying an inbound claim and minting must complete within a single LEZ
   public transaction at the per-transaction compute budget in force at the time
   the work is completed. Document the compute-unit cost with a breakdown by
   component, extending the measurement methodology from
   [RFP-020](./RFP-020-redstone-oracle-adaptor.md).
2. Document the compute-unit cost of any additional LEZ-side verification the
   design requires beyond the per-claim path, and its amortised per-deposit cost
   at the recommended operating cadence.
3. Document the Ethereum-side gas cost of a deposit, of a release, and of any
   additional on-chain verification the design requires.
4. Any proving the user's own device must perform has to be practical on the
   desktop hardware Basecamp runs on. Measure and document wall-clock time and
   peak memory on a mid-range laptop and on the lowest specification the team
   declares as supported, and state that minimum explicitly.
5. Document end-to-end deposit latency (deposit to LEZ mint) and redemption
   latency (burn to Ethereum release), each broken down by source-chain finality
   wait, proof generation, any privacy-motivated delay, and on-chain
   verification.
6. Document the compute resources (CPU, RAM, time) required to run any off-chain
   component the design requires.
7. Document the growth rate and on-chain storage cost of all bridge state that
   accumulates with usage, projected at 1M and 10M operations.

#### Supportability

1. The Ethereum vault contract and the LEZ bridge program are deployed and
   tested on a public Ethereum testnet and LEZ testnet 0.4 respectively.
2. The modules work on both Linux and MacOS platforms.
3. The modules must be built and released to the team's module catalog
   (Usability #10) using
   [logos-modules-release-action](https://github.com/logos-co/logos-modules-release-action).
4. Provide a design decision log in repo recording each major design decision
   and choice: the context, the options considered, the option chosen, and the
   rationale and trade-offs. The log is updated as decisions are made and is
   current at each milestone delivery.

#### + Security

1. Both blockchain contracts undergo an independent third-party smart-contract
   security audit prior to any mainnet deployment; the audit report must be
   published. Mainnet deployment is not part of this RFP: whether, when and by
   whom the software is deployed is a matter for those who deploy it.
2. Proof verification must be independently verifiable. Both the LEZ program and
   the Ethereum vault must reject invalid proofs, including those with incorrect
   public inputs, proofs for incorrect chain state, tampered headers, and
   replayed proofs.
3. A malicious party submitting on a user's behalf must not be able to redirect
   funds, inflate their fee, or replay the user's submission to a different
   destination: a deposit and a burn must each secretly commit to the
   destination on the other chain, so that the claim can only be completed by
   whoever holds the seed or credentials that produced the commitment, and no
   information that leaks beyond that seed, whether from the deposit or burn
   transaction itself, public or observable state, or any party the flow depends
   on, can be used to steal it (see Functionality #2, #5). An adversary who
   observes everything public about a deposit or burn, but does not hold the
   originating seed, cannot construct a valid claim for a different destination.
4. Caps (Functionality #11) bound the maximum value at risk in any rolling
   window; proposals must document recommended defaults and the reasoning behind
   them.
5. The freeze authority (Functionality #14) must be exercisable independently on
   each half, so either can be paused without the other being operational or
   reachable.
6. Soundness of supply: total wrapped supply on LEZ must never exceed the
   vault's holdings. Minting without a valid deposit, minting twice from one
   deposit, and releasing without a valid burn must all fail.
7. User-facing documentation must state the trustless verification model and the
   liveness-only role of any off-chain participant (see Design Rationale, "Trust
   model").
8. **The verification logic cannot be swapped.** No party may change what the
   bridge accepts as a valid proof after deployment. Change requires deploying a
   new version and migrating to it. Proposals must document the migration
   mechanism and how in-flight deposits and burns are honoured across it.
9. The freeze authority (Functionality #14) stops new activity but does not by
   itself recover funds already at risk or resolve deposits and burns left
   in-flight once a vulnerability in the verification logic is found. Proposals
   must specify a failsafe strategy for this scenario, constrained as follows:
   the failsafe must not become a backdoor, meaning any recovery must still be
   claimed by the depositor or burner proving their own entitlement, the same
   way an ordinary claim or redemption works (see Design Rationale, "Trust
   model" and "Loss of access"), not by an admin authority or any other party
   identifying who owns what and redirecting funds on their behalf; it must not
   be able to mint, redirect, or release funds to any destination other than the
   address or account the proof specifies; and it must not be able to act on
   funds beyond what a specific, proven vulnerability put at risk. If no
   mechanism satisfying these constraints is achievable, the proposal must
   instead document explicitly why a failsafe should not be implemented, and
   what happens to affected funds and in-flight positions in its absence.

#### + Privacy Preservation

1. **Inbound unlinkability.** No signal other than amount, token, and timing may
   narrow down which LEZ mint an Ethereum deposit funded. Across the anonymity
   set those three signals leave unresolved, no correlation derivable from
   public state identifies the true deposit-to-mint pairing better than chance.
2. **Outbound unlinkability.** No signal other than amount, token, and timing
   may narrow down which Ethereum release a LEZ burn triggered. Across the
   anonymity set those three signals leave unresolved, no correlation derivable
   from public state identifies the true burn-to-release pairing better than
   chance.
3. No transaction argument, event, log, or account-state change on either chain
   may reveal a deposit's LEZ destination or a burn's Ethereum destination. This
   must hold over full event and state diffs for a complete round trip.
4. Information that would connect the two legs must never leave the user's
   control. Document every component that handles user data; such information
   must be absent from all submitted transaction data.
5. Failure and error paths must not reveal which deposit or burn was involved: a
   rejected claim, a repeat claim, and a cap rejection must be indistinguishable
   in that respect.
6. Where a third party submits on the user's behalf, document precisely what
   that party learns, and ensure the user can switch between such parties per
   operation.
7. The default configuration must be the private one. No user action may be
   required to obtain the privacy guarantees, and any override that weakens them
   must require explicit confirmation.

### Soft Requirements

1. **Committed amounts.** Record transferred values on the LEZ side as value
   commitments rather than restricting transfers to a fixed set of permitted
   amounts, removing the amount-visibility constraint. This merges all
   per-amount anonymity sets into one and reduces the need for users to split
   transfers. Whatever is delivered under the hard requirements should be
   designed so this can be adopted later without redeploying the vault or
   resetting accumulated anonymity; document the intended migration path even if
   it is not implemented.
2. Optional viewing keys allowing a user to *voluntarily* disclose their own
   bridge activity to a chosen third party, without weakening privacy for anyone
   else and without any protocol-level disclosure capability.
3. A configurable per-token release delay, in addition to finality and any
   user-chosen delay, as an extra circuit-breaker window allowing the admin
   authority to react to anomalous redemption volume before funds leave the
   vault.
4. Design the proof-system components as pluggable, so that future zkVM
   improvements, proof compression, or hardware acceleration can be adopted
   without restructuring the vault or the bridge program (redeployment and
   migration would be necessary, per Security #8)
5. **Common Ethereum wallet compatibility.** The hard requirements assume the
   use of the Logos Ethereum core module, meaning users hold their Ethereum
   assets in software loaded in Basecamp. This can add friction: a user whose
   funds are in another Ethereum wallet first has to transfer them to the Logos
   Ethereum core module before wrapping. Proposals may offer a supplementary
   approach compatible with common Ethereum wallet software, such as a web
   application or another wallet integration, in addition to the Logos modules
   required above. Browser-based software is exposed to security risks that
   locally loaded Logos modules are intended to avoid, such as malicious or
   compromised browser extensions, injected scripts, and phishing front ends.
   Any such approach must be carefully considered, and the proposal must
   document its security trade-offs.

### Out of Scope

The following are explicitly excluded from this RFP:

- Wrapping non-fungible assets (ERC-721, ERC-1155).
- Network-level anonymity. The guarantees here are properties of on-chain state.
  IP-level correlation between a user's Ethereum deposit and their later LEZ
  activity is out of scope as an implementation concern, but must be disclosed
  as residual leakage under Privacy Preservation #6.
- Protocol-level compliance mechanisms are outside the scope of this RFP. The
  requirements in this RFP concern the technical design of the software and do
  not seek to determine or prescribe legal or regulatory requirements that may
  apply to a particular deployment or operator. Those requirements will depend
  on the circumstances of the relevant deployer or operator and the
  jurisdictions in which they act. Each deployer is responsible for assessing
  its own requirements and determining whether and how the implementation should
  be adapted or supplemented as appropriate to its circumstances. Protocol-level
  disclosure, or selective-deanonymisation mechanisms are also out of scope.
  Voluntary user-held viewing keys are Soft Requirement #2; no other third-party
  deanonymisation capability is included within the scope of this RFP. This does
  not prevent an entity deploying its own configuration from screening the
  depositor, whose Ethereum address is public, in its own vault contract before
  accepting a deposit, without changing the privacy or verification design; this
  RFP does not require such a hook. Screening the Ethereum release destination
  is technically possible, but because the burn precedes the release, a refused
  release would leave the burned funds unrecoverable.
- Circuit optimisation or custom zkVM accelerators for the LEZ side: LEZ itself
  runs on RISC0, so proposals should leverage mature existing implementations
  (e.g. Zisk) for LEZ-side proving rather than implementing novel circuits or
  optimisation techniques. This RFP does not mandate a specific proof system for
  verifying LEZ state and events on Ethereum; that choice is left to the
  proposal.

## ⚠ Platform Dependencies

### Hard dependencies

#### Ethereum state attestation (RFP-021)

The inbound leg mints only against a deposit proven to have been finalised on
Ethereum, with no signer or federation trusted to attest to it (Functionality
#3). That verification, establishing Ethereum finality, proving inclusion of the
deposit under a finalised header, and emitting a verified statement, is
delivered as a shared primitive by
[RFP-021](./RFP-021-ethereum-state-attestation.md). This RFP consumes it and
does not rebuild it, so that the consensus verification path is audited once and
shared with the other LEZ programs that need to read Ethereum state. The
outbound leg, verifying a LEZ burn natively on Ethereum, is specific to this
bridge and remains in scope here.

#### Admin authority (RFP-001)

The Functionality requirements specify that an admin authority registers and
deregisters supported tokens and configures permitted amounts and caps. These
admin-gated functions require the standardised admin authority library from
[RFP-001](./RFP-001-admin-authority-lib.md).

#### Freeze authority (RFP-002)

The Bridge Security requirements specify a freeze authority able to pause
minting and/or redemption, globally or per token, as a circuit breaker
independent of the caps. This requires the standardised freeze authority library
from [RFP-002](./RFP-002-freeze-authority-lib.md).

#### Token authorities (LP-0013)

The LEZ bridge program mints wrapped tokens on verified deposits and burns them
on redemption. This requires the token authority primitives in
[LP-0013](https://github.com/logos-co/lambda-prize/blob/main/prizes/LP-0013.md),
which is **closed** (delivered). The design must work with the existing LEZ
token program, and wrapped-token accounts must be compatible with ATA
(Associated Token Account) derivation, consistent with
[RFP-004](./RFP-004-privacy-preserving-dex.md).

#### Logos Ethereum core module

The Ethereum side must use the Logos Ethereum core module, including its
verified proxy features.

#### Wallet SDK

The UI must use the wallet SDK from the Lambda Prize wallet-SDK work.

#### RISC0 zkVM

The bridge verifies proofs in-program on LEZ (the deposit attestation from
RFP-021 on the inbound leg, and the bridge's own claim and burn logic
throughout). Because LEZ itself runs on RISC0, a production-ready zkVM, this leg
of the design is a LEZ-runtime dependency rather than a choice the proposal
makes; proposals must leverage mature RISC0 implementations (e.g.
[Zisk](https://github.com/risc0/zisk)) for LEZ-side proving rather than building
custom circuits.

#### Event emission (LP-0012)

Structured on-chain events allow clients and off-chain components to react
without polling every account.
[LP-0012](https://github.com/logos-co/lambda-prize/blob/main/prizes/LP-0012.md)
is **closed** (delivered).

## 👤 Recommended Team Profile

Team experienced with:

- Zero-knowledge proof systems and RISC0 zkVM (guest program development, proof
  generation and verification, public/private input handling)
- Privacy-preserving protocol design, including anonymity-set analysis and the
  ability to reason rigorously about what public state does and does not reveal
- Solidity smart-contract development, including experience preparing a contract
  for third-party security audit, and EVM precompile integration
- Cryptographic primitives (Groth16 verification, Merkle proofs, consensus
  verification, state root inclusion proofs)
- LEZ program development, private-state programs, and on-chain proof
  verification
- Smart-contract security auditing (proof validation, replay attacks, reorg
  handling, cap bypass, privacy-leak analysis)
- Cross-chain system design and integration testing (dual-chain atomic
  operations, finality assumptions, determinism and reproducibility)

## ⏱ Timeline Expectations

Estimated development duration: **16–20 weeks**. This is longer than a
transparent lock-and-mint bridge would require; the privacy construction,
user-side proving, position recovery, and the privacy test suite are the
additional scope. The estimate excludes the third-party audit lead time required
prior to any mainnet deployment (Security #1). Proposals may include the audit
in their scope and budget or leave it to be procured separately, and must state
which.

## 🌍 Open Source Requirement

All code must be released under the **MIT+Apache2.0 dual License**.

## Resources

- [RFP-001 — Admin Authority Library](./RFP-001-admin-authority-lib.md)
- [RFP-002 — Freeze Authority Library](./RFP-002-freeze-authority-lib.md)
- [RFP-003 — Atomic Swaps](./RFP-003-atomic-swaps.md) (trustless path for BTC,
  XMR, ZEC; explicitly defers ETH to wrapping)
- [RFP-004 — Privacy-Preserving DEX](./RFP-004-privacy-preserving-dex.md)
  (downstream consumer whose privacy guarantees depend on a private on-ramp)
- [RFP-008 — Lending & Borrowing Protocol](./RFP-008-lending-borrowing-protocol.md)
  (primary consumer of wrapped collateral)
- [RFP-013 — Reflexive Stablecoin Protocol](./RFP-013-reflexive-stablecoin-protocol.md)
  (consumer of wrapped-asset collateral)
- [RFP-019 — On-Chain TWAP Oracle](./RFP-019-twap-oracle.md) (assumes wrapped
  external assets as priced collateral)
- [RFP-020 — RedStone Off-Chain Oracle Adaptor for LEZ](./RFP-020-redstone-oracle-adaptor.md)
  (reference for in-program proof verification cost measurement)
- [RFP-021 — Trustless Ethereum State Attestation for LEZ](./RFP-021-ethereum-state-attestation.md)
  (specifies the verification of finalised Ethereum state that the inbound mint
  path consumes)
- [LP-0012: Event/Log mechanism for LEZ](https://github.com/logos-co/lambda-prize/blob/main/prizes/LP-0012.md)
- [LP-0013: Token program improvements: authorities](https://github.com/logos-co/lambda-prize/blob/main/prizes/LP-0013.md)
- [RISC0 — Zero-Knowledge VM](https://github.com/risc0/risc0)
- [Zisk — RISC0 Proof Generation](https://github.com/risc0/zisk) (reference
  implementation for proof generation)
- [Chainalysis — Cross-Chain Bridge Hacks](https://www.chainalysis.com/blog/cross-chain-bridge-hacks-2022/)
  (bridge-hack loss data)

The Resources listed above, and any third-party material referred to elsewhere
in this specification, are for informational purposes only and are intended
solely as guidance regarding tools or other artefacts that may be relevant to
preparing a Submission under the Program. They may include, or may refer to
earlier published specifications, some of which may have received Submissions.
Logos does not endorse or approve, and makes no representation regarding, any
Submission or referenced material. It is ultimately the Applicant’s
responsibility to determine whether, and how, if at all, to use any Resource.

## ✏️ How to Apply

👉 Submit a proposal using the Issue form:

**[Submit Proposal](https://github.com/logos-co/rfp/issues/new?template=proposal.yml)**

We typically respond within **14 days**. For clarification questions, please use
**Discussions**.
