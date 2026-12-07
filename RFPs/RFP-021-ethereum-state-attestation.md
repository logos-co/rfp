---
id: RFP-021
title: Trustless Ethereum State Attestation for LEZ
tier: M
status: closed
category: Developer Tooling & Infrastructure
dependencies:
  - id: LP-0012
    reason: Structured on-chain events let clients and off-chain components follow committee handoffs and attestation submissions without polling every account.
---

<!-- Don't forget to add this RFP to the table in README.md (between RFP_TABLE_START / RFP_TABLE_END markers) -->

# RFP-021 — Trustless Ethereum State Attestation for LEZ

> **Combined proposals.** Proposals that cover both this RFP and
> [RFP-022](./RFP-022-wrapped-erc20.md) (the wrapped-token bridge that consumes
> this attestation primitive) will be given preference.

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

Build a reusable LEZ primitive that lets any LEZ program act on a fact about
Ethereum state and know that fact is true, with no trusted intermediary.

A LEZ execution is self-contained: a program reads inputs from LEZ accounts and
instruction data, and its correctness is established **given those inputs**.
Whether an input is a true statement about the outside world is not something
that execution establishes. A program that mints against "a deposit of amount X
occurred on Ethereum" establishes only that it minted given the claim; the claim
itself is uncertified, and whoever controls the input can assert a deposit that
never happened.

This RFP specification describes the missing piece: a LEZ module that verifies
Ethereum consensus and finality, verifies inclusion of a referenced piece of
state under a finalised Ethereum header, evaluates a predicate over that state,
and emits a **verified statement** with no application action attached. It takes
an Ethereum header, the consensus material needed to prove that header is
finalised, the proofs binding the referenced state to that header, and a
predicate to check. It returns a proven assertion that any LEZ program can
consume.

The output is deliberately application-free. Minting, escrow release,
settlement, and every other action belong to the consuming program. The scope is
the attestation only, plus the tooling and documentation a consumer needs to
integrate it.

Teams will need experience with Ethereum consensus, the light-client and
verified proxy protocols, and LEZ program development.

## 🔥 Why This Matters

Every LEZ program that wants to react to something that happened on Ethereum
faces the same problem, and each would otherwise have to solve it independently.

The wrapped-token bridge ([RFP-022](./RFP-022-wrapped-erc20.md)) is the primary
consumer. It requires that a LEZ program mints a wrapped representation only
against a deposit proven to be finalised on Ethereum, with no signer or
federation trusted to attest to it (Functionality #3). That is a verified
deposit statement feeding a mint. RFP-022 requires trustless verification of
Ethereum consensus and state rather than an inclusion check alone; this RFP
specifies that verification.

Different consumers do different things with the statement and carry different
trust and compliance surfaces, but they rely on the same attestation. That is
the case for building it once, as a shared primitive with a single audited
verification path, rather than separately inside each application. It also means
the hardest and most security-critical part of a cross-chain design (consensus
verification) gets one audit, one test suite, and one set of documented trust
assumptions, instead of one per consumer.

Building it once has a second consequence worth stating: it lowers the barrier
for any LEZ program that wants to read Ethereum. Confirming an Ethereum-side
escrow before a cross-chain swap authorises release, with no mint and no wrapped
asset created, is the same attestation with no minting action attached.
Cross-chain lending collateral checks, governance actions mirrored from an
Ethereum DAO, proof of holding an Ethereum-side asset, and airdrop eligibility
derived from historic Ethereum state likewise reduce to "evaluate a predicate
over finalised Ethereum state", which is exactly what this primitive returns.

## 🏗 Design Rationale

### Why an inclusion proof alone is not enough

The tempting shortcut is to verify an inclusion proof: supply a state root or
block header along with a Merkle path showing the state is included under that
root, and check the path inside the zkVM. That step is necessary and it is not
sufficient.

Given a chosen state, anyone can construct a header and a set of Merkle paths
that are internally consistent with it. An inclusion proof verifies that a leaf
is included under a **supplied** root. Whether that supplied root is the root of
the real Ethereum chain stays unchecked. A party free to choose the root can
fabricate a self-consistent state in which any deposit they like appears to
exist, generate a valid inclusion proof against it, and pass verification. The
verification will pass. It will have checked a real inclusion proof against a
fabricated Ethereum.

The missing ingredient is an anchor to canonical Ethereum. Verification has to
establish that the header it reasons about is a header the Ethereum network
agreed on, before any inclusion check against it carries meaning.

### The anchor: Ethereum finality via the sync committee

The anchor comes from Ethereum finality. Under proof of stake, Ethereum
finalises checkpoints: once a checkpoint is justified and then finalised,
roughly two epochs after a block, reverting it requires a consensus failure
severe enough to slash at least a third of all staked ETH. The light-client
protocol exposes this through finality updates, and a sync committee of 512
validators, rotating every sync-committee period, signs headers so a light
client can follow the finalised chain by checking committee signatures. The
beacon state holds `current_sync_committee` and `next_sync_committee`, so the
next committee is known a period ahead and handoffs can be followed forward. A
party tracking the sync committee can confirm that a given header is a finalised
header of the canonical chain without running a full node.

An attestation therefore establishes three things, in this order:

1. **Finality.** The supplied Ethereum header belongs to the finalised set,
   verified against sync-committee signatures over the light-client finality
   update. This is the basis the inclusion step depends on.
2. **Inclusion.** The referenced state or event (a deposit, a contract storage
   slot, a log) is included under that finalised header's state or receipts
   root, verified by Merkle proof.
3. **Predicate.** A statement over that verified state holds, for example
   "contract C holds an escrow of amount X in token T".

The output is a compact, proven assertion that the predicate holds of finalised
Ethereum state, carrying no trust in whoever supplied the inputs. A dishonest
submitter cannot forge it, since the module checks the sync-committee signature
itself and forging one would require signatures from two thirds of the
committee. A dishonest submitter can only decline to supply update material,
which is why supplying it must be a liveness role rather than a trust role: no
single party may be able to turn a refusal into a block on an honest user.

### Where the tracking state lives: the permissionless submitter

Two costs sit inside an attestation and they are not alike. Establishing that a
header is finalised requires BLS12-381 aggregate signature verification over
sync-committee signatures plus verification of committee handoffs, and it is
expensive. Establishing that a piece of state is included under that header is
Merkle-Patricia path verification, and it is cheap. Header finality is also a
fact every consumer needs and no consumer needs privately, whereas inclusion is
specific to the consumer's own transaction.

The expected design follows that asymmetry. A **light client runs inside the LEZ
program itself**: a submitter supplies light-client update material fetched from
an Ethereum consensus endpoint, the module verifies the sync-committee signature
and the committee handoff, and a module account accumulates the verified
committee and finalised header roots. A **consumer** then submits only an
inclusion proof against a header already verified in that shared state,
performing no signature verification of its own.

**Submission must be permissionless.** Anyone can spend the gas and advance the
state; no party is designated, and none can be excluded. The submitter is
untrusted because the module verifies the update: it cannot insert a header the
sync committee did not sign, since doing so would require forging signatures
from two thirds of the committee. It can only stop, which is a liveness failure
repaired by anyone else running the same software. Nothing about the role
requires the submitter to be an Ethereum validator or to have any standing on
Ethereum; it needs only access to a consensus endpoint and LEZ gas.

Permissionless submission creates a coordination problem worth designing for. If
every operator submits the moment an update becomes available, the party with
the lowest latency wins every race and pays for every update, while the others
pay for rejected transactions and get the result for free. The rational response
is to stop running one, and the role collapses precisely because it is contested
and unrewarded. The submitting component therefore has to check whether an
update is still needed before spending gas on it, and vary its timing so the
cost lands on different operators across updates rather than always the same
one.

Nobody is obliged to submit updates, and the design does not pretend otherwise.
What makes the role viable is that one submission serves every consumer reading
the resulting header, so the cost is paid once per period rather than once per
attestation, and the protocols whose users depend on fresh headers are motivated
to keep them fresh. The guarantee is not that a submitter will always act; it is
that a stalled instance can be advanced by any party willing to pay, without
permission and without any prior relationship to it. The failure mode is delay,
not loss.

Trust enters once, when an instance is initialised, through the
weak-subjectivity checkpoint. That input is independently verifiable against
public Ethereum history, which is why Functionality #9 requires that
verification be exposed as an API on the Logos Ethereum core module rather than
left as a configured value. And it is recoverable: nothing prevents initialising
a second instance with a corrected checkpoint, so a failed bootstrap is repaired
by initialising again rather than by a privileged party mutating the existing
one.

The counterweight is that fragmenting across instances splits the operator
incentive, duplicates gas, and forces every consumer to choose which instance to
trust, dissolving the shared-state benefit that motivates the architecture. The
architecture supports shared instances, which can reduce duplicated verification
costs and fragmented consensus-tracking state. Independent developers determine
whether to deploy, operate or rely on any particular instance.

Sync-committee tracking itself is established rather than novel, and has been
built and audited several times over: Telepathy, SP1 Helios, and `r0vm-helios`
all implement it, audited by Veridise, Zellic, and zkSecurity respectively.
Those systems target destination chains that cannot verify a sync-committee
signature affordably, so they prove the check off-chain and verify a succinct
proof on the destination. What transfers here is their light-client logic, which
an applicant should assess for reuse per the Design Rationale note below. The
[Ethereum Light Client Ecosystem appendix](../appendix/ethereum-light-client-ecosystem.md)
surveys these implementations, their trust models, and a production fork that
deliberately made submission permissioned, which is direct evidence that
permissionlessness is a design choice rather than a property these systems
confer automatically.

### Trust assumptions the design carries

The anchor is not free of assumptions, and both must be documented for consumers
rather than buried:

- **Honest sync-committee supermajority.** Following the chain through committee
  signatures trusts that at least two thirds of the current 512-validator sync
  committee are honest. This is weaker than Ethereum's full economic finality: a
  committee that colludes or is compromised could sign a header off the
  canonical chain, an expensive but real attack surface that verifying the full
  validator set would avoid. It is the standard light-client trade-off, and the
  proposal must state it plainly and quantify the cost of the attack it admits.
- **Weak-subjectivity checkpoint.** Sync-committee tracking only works starting
  from a trusted checkpoint, a known-good committee, following handoffs forward
  from there. That initial checkpoint is a trust anchor. The design is trustless
  after bootstrap, given a correct starting committee, so the specification must
  say how a verifier confirms the checkpoint independently, and when an instance
  that has fallen outside the weak-subjectivity period must be replaced.

Applicants may propose a stronger anchor than sync-committee tracking (full
validator-set verification, or a hybrid) and are encouraged to state the cost
trade-off explicitly if they do. The sync-committee path is the expected
baseline because it is what the light-client protocol supports today at
tractable in-zkVM cost.

### Chain binding

The attestation carries which chain and which chain ID it refers to, so a
statement valid for one network is never accepted as valid for another. This is
not incidental: the same contract address exists on mainnet and on every
testnet, and a design that omits the binding would let a testnet deposit satisfy
a mainnet predicate.

### Uniqueness is the consumer's job, not the primitive's

Two sub-problems sit inside "act on an Ethereum fact":

1. **Existence.** Did the referenced Ethereum state actually occur on the
   canonical Ethereum chain?
2. **Uniqueness.** Has this particular piece of Ethereum state already been
   consumed on LEZ, so that it cannot be acted on twice?

This RFP specification covers existence. Uniqueness is solvable with mechanisms
LEZ already has: a consuming program records a nullifier or a program-owned
account marking a given Ethereum event as spent and rejects any second attempt.
That is standard double-spend protection, and it belongs to the consumer because
only the consumer knows what "the same action" means for its own application: a
bridge mint must be once-per-deposit, whereas a read-only escrow check may
legitimately be evaluated many times.

The primitive must nonetheless make uniqueness enforceable. Every verified
statement carries a deterministic, collision-resistant identifier derived from
the attested state itself, so a consumer can key a nullifier on it without
inventing its own derivation and without two consumers deriving incompatible
identifiers from the same event. Guidance on doing this correctly is part of the
documentation (Supportability #4).

### What the attestation does not do

**It does not hide the underlying Ethereum activity.** Ethereum state is public
by construction. Amounts and timing of deposits and releases are visible on the
public chain, and linking them to LEZ activity is a separate privacy problem,
handled by the consuming application through fixed denominations, delayed
submission, and anonymity-set growth (see [RFP-022](./RFP-022-wrapped-erc20.md),
Design Rationale, "The privacy requirement, stated precisely"). What is required
here is narrower and still essential: verifying and consuming an attestation
must not itself add a new correlation signal beyond what Ethereum already
exposes. A consumer that does its own privacy work correctly must not have that
work undone by the attestation path, which is why the verified statement's
public inputs are constrained in Functionality #8.

**It does not verify LEZ state on Ethereum.** The reverse direction, proving a
LEZ event natively on Ethereum, is specific to the bridge and stays in
[RFP-022](./RFP-022-wrapped-erc20.md).

### Consumption model

For this RFP, the output is a testnet implementation. Any subsequent mainnet
deployment is independently determined and undertaken by the relevant deployer.
Source-level availability matters for local testing, review, and reproducing the
cost measurements. The architecture enables multiple consumers to use a shared
verification logic, reducing duplication of consensus-tracking state and
verification logic. Consumers independently determine which implementation or
deployment, if any, to use.

The program's code is immutable, and it supports any number of independently
configured instances. Everything that varies between chains is configuration
held in accounts owned by that program: the weak-subjectivity checkpoint, the
chain binding, the finality parameters, and the tracked consensus state. Each
such namespace of accounts is an instance, configured when it is initialised and
never reconfigured after. A consumer binds to a specific instance by address.

What has to be atomic in the consumer's transaction is the part specific to that
consumer. Two things are being consumed and they differ:

- **Verified consensus state**, the tracked committee and the finalised header
  roots, is necessarily shared and necessarily written by an earlier
  transaction. That is the point of the architecture, and it is safe because the
  module verified the update when it was submitted: the consumer's trust rests
  on that verification, not on the submitter's honesty.
- **Inclusion and predicate evaluation** must occur inside the consumer's own
  transaction, against a header the consumer checks for itself, so that
  verification and the action it authorises cannot come apart.

A consumption path that records evaluated statements to a public account, so
that cost can be amortised when many consumers care about the same Ethereum
state, is a legitimate addition and is specified as a soft requirement. Where it
exists it must share a single verification core with the direct path, so the
audit surface and the cost profile stay common, following the pattern
established in [RFP-020](./RFP-020-redstone-oracle-adaptor.md).

### Cost measurement is a primary output

Where the cost lands depends on which execution path pays it, and the two are
not alike. A public transaction is executed by the sequencer, so in-program
verification cost is a throughput concern. A private transaction is proven on
the user's own device, so the same work becomes wall-clock latency in a user
flow, on whatever hardware that user has.

The two verification steps use different primitives, and the split follows from
that. Establishing that a header is finalised means BLS12-381 aggregate
signature verification, which is pairing-based and heavy. Establishing that
state is included under that header is hashing down an SSZ and Merkle-Patricia
path, with no elliptic curve operations at all.

BLS12-381 verification is needed only for headers, and a finalised Ethereum
header is public: every consumer reads it and none needs to hide it.
Sync-committee tracking therefore belongs on the public path, where submission
is periodic, latency-tolerant, shared, and executed by the sequencer rather than
proven on a user device. What has to be established there is throughput: whether
in-program BLS12-381 verification fits the per-transaction cycle budget at the
cadence tracking requires. This is the central feasibility question of the RFP.
If it does not fit, that measurement is the input to a follow-on RFP proposing a
BLS12-381 precompile for LEZ, reachable only from public transactions, which is
where this cost sits.

The open question is the private path. A consumer that wants to use an
attestation privately has to prove inclusion verification on its own hardware,
and no existing measurement says whether that is viable. Hashing is cheap per
operation but repeats across the whole path, and whether the total lands inside
an interactive budget on a user's machine is unmeasured. That answer determines
whether the primitive is usable privately at all.

Measuring and documenting both paths, separated by where the cost is paid, is
therefore a primary output and not a side report, exactly as it was for RFP-020.
Consumers cannot size their own designs without those numbers.

### Assess reuse before rewriting

[`r0vm-helios`](https://github.com/boundless-xyz/r0vm-helios) is an Ethereum
light client built on the RISC Zero zkVM, forked from SP1 Helios and
independently audited by zkSecurity. It implements the light-client logic this
RFP needs on the same zkVM LEZ runs on, which makes it a materially different
starting point from a blank sheet, as does Helios itself upstream.

It is not a drop-in. It targets EVM destination chains with Solidity contracts,
and LEZ is neither. How much transfers, and whether the better base is one of
these zkVM forks or the upstream light-client implementations they derive from,
is a judgement the applicant is better placed to make than this specification.
That evaluation is itself work, and Reliability #6 scopes it as part of the
work. Reuse is expected to be assessed seriously; it is not mandated.

## ✅ Scope of Work

### Hard Requirements

Use the FURPS framework. Each numbered item should be a testable statement.

#### Functionality

01. Run the Ethereum light client inside the LEZ program: given a trusted
    starting checkpoint, the module verifies light-client updates and committee
    handoffs against material supplied by the submitter, and follows the
    canonical finalised chain forward without running a full node. The module
    checks the sync-committee aggregate itself.
02. Verify that a supplied Ethereum block header is finalised, and reject any
    header that is not.
03. Verify that a referenced piece of Ethereum state is included under a header
    the module has verified as finalised, covering at minimum an account, a
    contract storage slot, and an event log identified by its position within a
    transaction receipt. The execution state reasoned about is bound to that
    finalised header, so execution roots supplied by a caller are never trusted.
    Reject any claim whose inclusion does not verify.
04. Evaluate a predicate over the verified state and emit a verified statement
    asserting that the predicate holds of finalised Ethereum state. The
    predicate interface must support at least equality and inequality
    comparisons over attested values, and must be expressible by a consuming
    program without modifying the module.
05. The verified statement binds the chain identity (network and chain ID) it
    refers to. A statement produced against one chain must be rejected by a
    verifier configured for another, tested across mainnet and at least one
    testnet with the same contract address on both.
06. The verified statement carries a deterministic, collision-resistant
    identifier derived from the attested Ethereum state, suitable for a consumer
    to key a nullifier on. Identical Ethereum state yields an identical
    identifier; distinct state yields a distinct one.
07. The module is implemented and tested as a LEZ program on testnet, with a
    published interface any consuming program can call. Inclusion verification
    and predicate evaluation occur inside the consuming transaction, and no
    consumption path requires a consumer to act on a predicate result computed
    in an earlier transaction.
08. Verifying and consuming an attestation must not introduce any correlation
    signal beyond what is already public on Ethereum. The public inputs of the
    verified statement must be limited to what the consumer explicitly chooses
    to expose, and must not reveal the identity of the consuming LEZ account or
    the consuming transaction. This must hold over full event and state diffs.
09. The weak-subjectivity checkpoint, the supported chain and chain ID, and the
    finality parameters are written into an instance's accounts when that
    instance is initialised, and no later instruction changes them. The Logos
    Ethereum core module exposes an API through which anyone can independently
    verify an instance's checkpoint against public Ethereum sources before
    relying on it.
10. An instance that has fallen outside the weak-subjectivity period is replaced
    by a freshly initialised instance rather than refreshed in place. Document
    when an instance must be replaced, and what a consumer must do to migrate to
    a replacement.
11. Advancing the tracked consensus state is permissionless: any party may
    submit a valid update, and submission carries no access control, allowlist,
    role, or registration. An instance in which one party, or a set fixed at
    initialisation, is the only entity able to advance the state does not
    satisfy this requirement. An account with no prior relationship to the
    instance can advance it.
12. Supplying update material and submitting it are liveness roles, not trust
    roles: no specific party may be required for an attestation to be produced,
    and any party declining to act must not block a user. Proposals must
    identify every off-chain participant the design requires, state for each
    whether it can affect safety or only liveness, and justify that none of
    them, individually or as a class, can block an attestation from eventually
    being produced.
13. The program exposes no instruction that rewrites an initialised instance's
    checkpoint or chain configuration, whatever the caller. Recovery from a
    mis-configured or stale checkpoint is by initialising a fresh instance, per
    Functionality #10, not by mutating an existing one.
14. The design must not assume Ethereum mainnet is the only target. The same
    program, unmodified, must support instances configured for any
    Ethereum-consensus chain, mainnet or testnet, with the chain binding in
    Functionality #5 keeping instances separate.
15. Multiple independent instances coexist under the same program, each with its
    own checkpoint, chain configuration, and tracked consensus state, without
    interfering with one another. A consumer binds to a specific instance, and a
    statement from one instance is never accepted by a consumer bound to
    another.

#### Usability

1. Build the attestation functionality for consumers and operators in a Logos
   core module, so that different Logos ui modules can be built on it: producing
   an attestation, verifying one, submitting a consensus-state update, and
   reading the checkpoint and chain configuration of an instance.
2. Provide a CLI that covers producing an attestation for a given
   `(chain, contract, storage slot or log, predicate)` tuple, verifying one
   off-chain as a dry run, submitting a consensus-state update, and reading an
   instance's configuration. The dry run must report the same typed error codes
   the on-chain path returns.
3. Provide the **update-submitting component**: a process that follows Ethereum
   through the Logos Ethereum core module, detects when the tracked instance is
   behind, and submits the outstanding light-client updates to LEZ. It must be
   provided as a **Logos module accompanied by a Logos Core headless
   CLI/daemon**, runnable standalone, supporting configurable Ethereum consensus
   and execution RPC endpoints, structured logging, and a clean shutdown path.
   Document the operator journey end-to-end: install, configure, run, monitor.
4. Provide an IDL for the LEZ-side module using the
   [SPEL framework](https://github.com/logos-co/spel).
5. Return clear, actionable error messages for all failure modes: header not
   finalised, sync-committee signature invalid, committee handoff not verified,
   checkpoint stale or outside the weak-subjectivity period, inclusion proof
   invalid, predicate not satisfied, chain-ID mismatch, and malformed input.
6. Provide **reference consumer programs** that demonstrate the recommended
   consumer pattern of Supportability #4 end to end, covering at minimum two
   cases:
   - **ERC-20 transfer to a specific contract.** A transfer of a given ERC-20
     token to a specified Ethereum contract address, attesting the token,
     recipient, sender, and amount, whether read from state or from an event,
     whichever the design prefers.
   - **Native ether transfer to a specific contract.** A transfer of native ETH
     to a specified Ethereum contract address, attesting recipient, sender, and
     amount, whether read from state or from an event, whichever the design
     prefers.

#### Reliability

01. Verification is deterministic: the same inputs always yield the same
    verdict, independently reproducible from the test suite.
02. Verification is read-only with respect to consumer state: a rejected
    attestation consumes nothing and leaves the consumer able to retry.
03. A verified statement over a finalised header remains valid indefinitely.
    Later Ethereum activity, including subsequent sync-committee rotations, must
    never invalidate an attestation that was valid when produced.
04. Committee handoff tracking survives interruption: a component restarted
    after an outage resumes from its last verified state without re-verifying
    from the original checkpoint, and without accepting a handoff it has not
    verified.
05. Temporary RPC or connectivity failure on the Ethereum side leaves any
    off-chain component in a recoverable state, able to resume without
    duplicating work already done.
06. Proposals must integrate mature, audited implementations of necessary
    cryptographic primitives and the light-client protocol. Evaluating what
    existing implementations offer, and stating what is reused, what is
    rewritten, and the cost and audit-surface consequences of that split, is a
    scoped part of the work to be budgeted in the proposal (see Design
    Rationale, "Assess reuse before rewriting").
07. An instance left unadvanced does not lose safety: attestations against
    already-verified headers continue to verify, and a stalled instance resumes
    correctly when any party submits the outstanding updates, with no manual
    repair and no gap in the verified handoff chain.
08. Concurrent submission of the same update by competing operators is handled
    without corrupting tracked state: a duplicate or already-applied update is
    rejected cleanly rather than double-applied.
09. The update-submitting component checks whether an update is still needed
    immediately before submitting, and does not submit one another party has
    already applied. Running several instances against the same LEZ instance
    must not multiply the gas spent on a given update beyond what contention
    makes unavoidable.
10. Submission timing must not systematically concentrate cost on whichever
    party reacts fastest. The component defers submission by an interval it
    varies per instance, so that over many updates the gas cost is spread across
    the operators running it rather than always falling on the same one, while
    still submitting promptly once the deferral elapses and no other party has
    acted. Document the deferral strategy and its effect on update latency.
11. Statement submissions are independent of one another, so that multiple
    private transactions can submit statements in the same block, and a private
    transaction can compute its resulting state before inclusion.
12. CI must be green on the default branch.

#### Performance

1. Verifying an attestation and evaluating its predicate must complete within a
   single LEZ transaction at the per-transaction cycle budget in force at the
   time the work is completed, in the direct consumption path of Functionality
   #7. If this proves infeasible at the time the work is completed, the
   measurement in Performance #2 stands as the output and the shortfall must be
   documented with the specific component responsible.
2. Cost measurement is a primary output. Measure and document, with a breakdown
   by program action: advancing the tracked Ethereum state, and statement
   verification by type of statement. Report cycle count, gas cost, proof time,
   and proof size for each, extending the measurement methodology from
   [RFP-020](./RFP-020-redstone-oracle-adaptor.md). Numbers must be reproducible
   from the test suite.
3. Document the amortised per-attestation cost of sync-committee tracking at the
   recommended operating cadence, separately from the per-attestation
   verification cost, since the two amortise differently across consumers.
4. Any proving the user's own device must perform has to be practical on the
   desktop hardware Basecamp runs on. Measure and document wall-clock time and
   peak memory on a mid-range laptop and on the lowest specification the team
   declares as supported, and state that minimum explicitly. This includes
   running the attestation in a private transaction.
5. Document end-to-end attestation latency, from the Ethereum event to a
   verified statement usable on LEZ, broken down by finality wait, update
   availability, and on-chain verification.
6. Document the compute resources (CPU, RAM, time) required to run any off-chain
   component the design requires.
7. Document the growth rate and on-chain storage cost of any module state that
   accumulates with usage, in particular committee-tracking state, with
   projections over one and five years of continuous operation.
8. Document the cycle-count delta between the in-program BLS12-381 path and a
   hypothetical native precompile, so the measurement can inform whether a
   follow-on precompile RFP is warranted. A precompile is reachable only from
   public transactions, which the comparison must state.
9. No action's cycle count or gas cost scales with accumulated on-chain storage.
   Where a design cannot avoid it, the proposal justifies why and documents the
   mitigations.

#### Supportability

01. The LEZ program is deployed and tested on LEZ testnet 0.4, attesting to
    state on a public Ethereum testnet.
02. End-to-end integration tests exercise attestation production and consumption
    against a LEZ sequencer (standalone mode) and an Ethereum test network or
    local fork, and are included in CI.
03. Provide documentation in repo for the core module, covering the developer
    integration journey for a consuming LEZ program.
04. The consumer documentation must include a **"Recommended Consumer Pattern"**
    section covering: enforcing uniqueness with a nullifier keyed on the
    statement identifier from Functionality #6, verifying the chain binding
    matches the consumer's expectation, handling each typed error code, and the
    recommended behaviour when an attestation cannot be produced (refuse the
    action, never fall back to an unverified input).
05. Provide documentation in repo for the CLI and any operator-facing
    components, covering the core user and operator journeys respectively.
06. Provide a **trust assumptions document** covering: the honest sync-committee
    supermajority assumption and the cost of the attack it admits; the
    weak-subjectivity checkpoint, who supplies it and how a verifier confirms it
    independently; what an attestation does and does not prove; what every
    off-chain participant in the design can observe; whether each can affect
    safety or only liveness; and the conditions under which the guarantees
    degrade or fail.
07. Document the operator role for an instance: what running an operator costs,
    at what cadence updates should be submitted, how anyone can start one
    without permission, what it requires (a consensus endpoint and LEZ gas, and
    no standing on Ethereum), what an operator should expect when others are
    running one concurrently, and how to detect that an instance has stalled.
    State plainly that no party is obliged to operate and that liveness rests on
    interested parties choosing to spend the gas.
08. The module undergoes an independent third-party security audit of the
    consensus and inclusion verification logic before any production deployment
    of the software; the audit report must be published. Mainnet deployment is
    not part of this RFP: whether, when and by whom the software is deployed is
    a matter for those who deploy it.
09. Publish the resulting modules in a module catalog of the team's own, built
    from the
    [Logos module catalog template](https://github.com/logos-co/logos-modules-release-base),
    so the modules are installable by Logos clients.
10. The modules must be built and released to that catalog using
    [logos-modules-release-action](https://github.com/logos-co/logos-modules-release-action).
11. Provide a design decision log in repo recording each major design decision
    and choice: the context, the options considered, the option chosen, and the
    rationale and trade-offs. The log is updated as decisions are made and is
    current at each milestone delivery.

#### + Verification Security

1. Verification must reject a fabricated chain: given a self-consistent header
   and inclusion proof over state that was never finalised on the canonical
   chain, verification must fail. This is the central adversarial test of the
   RFP and must be exercised explicitly, not implied by other tests.
2. Verification must reject: a header signed by a committee that was never
   validly handed off from the configured checkpoint; a sync-committee signature
   below the required participation threshold; a valid inclusion proof against a
   header that is not finalised; a valid finalised header with a tampered state
   or receipts root; a proof replayed against a different chain ID; and a
   predicate asserted over state the inclusion proof does not cover.
3. **The verification logic cannot be swapped.** No consensus or inclusion
   verification may be reached through a `ProgramId` held in mutable account
   state. Change requires deploying a new version and having consumers move to
   it; document the migration mechanism and what consumers must do. The consumer
   documentation (Supportability #4) must state that the same rule applies to
   consumers: a program holding this module's `ProgramId` in mutable state lets
   whoever controls that pointer substitute a module that attests to anything.
4. Document the failure modes that follow from a compromised or colluding sync
   committee, and what a consuming application can do to bound its exposure (for
   example, caps and freeze authorities on the consumer side, as
   [RFP-022](./RFP-022-wrapped-erc20.md) specifies).
5. User-facing and developer-facing documentation must state the trustless
   verification model and the liveness-only role of any off-chain participant
   (see Design Rationale, "The anchor: Ethereum finality via the sync
   committee").
6. An update is accepted on proof validity alone and never on the submitter's
   identity: any account submitting a valid proof advances the state, and any
   account submitting an invalid proof is rejected.

### Soft Requirements

1. **Recorded-statement account.** In addition to the direct path (Functionality
   #7), provide a consumption path that evaluates a predicate and records the
   resulting verified statement to a public account, so cost can be amortised
   when many consumers care about the same Ethereum state. It must share a
   single verification core with the direct path, following the pattern in
   [RFP-020](./RFP-020-redstone-oracle-adaptor.md), so that the audit surface
   and the cost profile stay common. Document that a consumer reading such an
   account trusts whoever wrote it, which the direct path does not require.
2. **Batching.** Amortise verification cost across multiple attestations over
   the same finalised header in a single transaction, analogous to the
   multi-feed batching soft requirement in RFP-020.
3. **Historical state.** Attest to state under a header older than the
   currently-tracked finalised head, for example via historical summaries in the
   beacon state, so a consumer can prove a fact about Ethereum's past rather
   than only its recent finalised present.
4. **Richer predicates.** Support predicates over multiple attested values in a
   single statement (for example, an account balance and a storage slot under
   the same header), so a consumer can express a compound condition without
   producing and correlating several attestations.
5. **Operator incentive.** Propose a mechanism that rewards whoever advances the
   consensus state, so that liveness does not rest solely on interested parties
   choosing to spend the gas. Any such mechanism must preserve the
   permissionless property in Functionality #11: it may make operating
   attractive, but must not make it exclusive.

### Out of Scope

The following are explicitly excluded from this RFP:

- **Verifying LEZ state or events on Ethereum.** The reverse direction is
  specific to the bridge and stays in [RFP-022](./RFP-022-wrapped-erc20.md).
- **Any application action.** Minting, escrow release, settlement, and every
  other action belong to the consuming program. The software described here
  emits a verified statement and stops there.
- **Uniqueness enforcement.** The primitive supplies the statement identifier
  (Functionality #6) and the guidance (Supportability #4); the nullifier or
  spent-marker itself belongs to the consumer (see Design Rationale, "Uniqueness
  is the consumer's job, not the primitive's").
- **Hiding Ethereum-side activity.** Ethereum state is public by construction.
  Unlinkability between Ethereum activity and LEZ activity is the consuming
  application's problem; this requirement here is only to avoid adding a new
  correlation signal (Functionality #8).
- **Adding a BLS12-381 precompile to LEZ.** The in-program path is what this
  specification covers. A precompile becomes a candidate for a follow-on RFP if
  and only if the cost measurement in Performance #2 shows the in-program path
  is too expensive for production use.
- **Circuit optimisation or custom zkVM accelerators.** LEZ runs on RISC0, so
  proposals should leverage mature existing implementations rather than
  implementing novel circuits or optimisation techniques.

## ⚠ Platform Dependencies

### Hard dependencies

#### Event emission (LP-0012)

Structured on-chain events let clients and off-chain components follow committee
handoffs and attestation submissions without polling every account.
[LP-0012](https://github.com/logos-co/lambda-prize/blob/main/prizes/LP-0012.md)
is **closed** (delivered).

#### Logos Ethereum core module

Any Ethereum-side interaction, including fetching headers, update material, and
inclusion proofs, must use the Logos Ethereum core module, including its
verified proxy features.

## 👤 Recommended Team Profile

Team experienced with:

- Ethereum consensus and the light-client protocol (sync committees, finality
  updates, committee handoffs, weak subjectivity)
- BLS12-381 signature verification and aggregate signature schemes
- Merkle-Patricia trie proof verification against Ethereum state and receipts
  roots
- LEZ program development and on-chain proof verification
- Security auditing of consensus verification logic (fabricated-chain attacks,
  replay, committee-handoff attacks, checkpoint staleness)
- Designing libraries consumed by other protocol teams, including interface
  stability and integration documentation

## ⏱ Timeline Expectations

Estimated development duration: **8–12 weeks**. The scope is a single primitive
with no application logic, but sync-committee tracking, in-program BLS12-381
verification, and the cost measurement output are each substantial. This
excludes the third-party audit lead time (Supportability #8), which is typically
procured and scheduled separately.

## 🌍 Open Source Requirement

All code must be released under the **MIT+Apache2.0 dual License**.

## Resources

- [RFP-003 — Atomic Swaps](./RFP-003-atomic-swaps.md) (trustless swap path for
  chains without general smart-contract expressiveness)
- [RFP-020 — RedStone Off-Chain Oracle Adaptor for LEZ](./RFP-020-redstone-oracle-adaptor.md)
  (reference for in-program verification cost measurement, and for the shared
  verification core between two consumption paths)
- [RFP-022 — Privacy-Preserving Wrapped ERC-20 and Ether Bridge for LEZ](./RFP-022-wrapped-erc20.md)
  (primary consumer; the mint side depends on this attestation)
- [Appendix: Ethereum Light Client Ecosystem](../appendix/ethereum-light-client-ecosystem.md)
  (production zk light clients, operator models, and the permissioned-updater
  counter-example)
- [Appendix: Bridges and Wrapped Tokens](../appendix/bridges-and-wrapped-tokens.md)
  (bridge failure taxonomy, including verification-logic bugs)
- [LP-0012: Event/Log mechanism for LEZ](https://github.com/logos-co/lambda-prize/blob/main/prizes/LP-0012.md)
- [Ethereum Altair light-client specification](https://github.com/ethereum/consensus-specs/tree/dev/specs/altair/light-client)
- [Ethereum weak subjectivity specification](https://github.com/ethereum/consensus-specs/blob/dev/specs/phase0/weak-subjectivity.md)
- [`boundless-xyz/r0vm-helios`](https://github.com/boundless-xyz/r0vm-helios)
  (Boundless Ethereum light client, audited by zkSecurity; reuse candidate)
- [`succinctlabs/sp1-helios`](https://github.com/succinctlabs/sp1-helios)
  (upstream implementation of the same pattern)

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
