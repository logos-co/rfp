---
id: RFP-027
title: LEZ Node API
tier: L
status: internal
category: Developer Tooling & Infrastructure
dependencies: []
---

# RFP-027 — LEZ Node API

> **Note.** This specification describes an outcome that may benefit the Logos
> ecosystem. It is a proposal rather than an instruction. Its requirements
> reflect the technical compatibility with the Logos technology stack and are
> the criteria against which proposals and milestones are evaluated. Logos makes
> no representation as to the legal or regulatory treatment of this
> specification or any implementation of it in any jurisdiction.
>
> This specification may also refer to other RFPs, LPs or their specifications.
> Such references are made for the purpose of identifying technical
> requirements, capabilities, dependencies or criteria applicable to a
> Submission under this RFP, including components that may need to be developed
> or incorporated as part of that Submission.
>
> Such references do not, in themselves, require or direct an Applicant to use,
> extend, modify or otherwise rely on any previous code, implementation or
> Submission associated with the referenced RFP, LP or specification. Where such
> references are made, it is for the Applicant to determine how best to develop
> or incorporate the relevant components to satisfy the requirements of the
> current RFP, whether to develop them independently or otherwise.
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

This RFP specifies the LEZ node API, the API the LEZ node module is expected to
expose: the set of functions an integrator needs to follow the chain, track
deposits, confirm transactions, and submit a transaction it has already signed.
Each requirement states what the API provides. Where it carries a readiness
marker, it cites the existing LEZ code that backs the marker, and where a node
FFI function exists for the capability, the citation points to that function. It
is the equivalent of the `eth` namespace on Ethereum's JSON-RPC: it answers what
happened and what the current state is, and it accepts a signed transaction for
the network, holding no keys and signing nothing.

The requirements are drawn from research into how established chains serve their
integrators and from common practice across the blockchain ecosystem (see
[Why This Matters](#-why-this-matters) and the appendices). The document serves
two purposes:

- **For integrators**, it sets out what the LEZ node API is expected to provide
  before the software is ready, so that they can plan against it and give
  feedback early.
- **For the LEZ maintainers**, it is the basis for implementing the API, and for
  raising any requirement they consider ill-founded or impractical before it is
  built.

This RFP is not an open call for external proposals. The work is to be carried
out by the LEZ maintainers and contributed to the Logos-maintained repositories
of the LEZ node and its Logos Core module, `logos-execution-zone` among them,
and this specification is designated for integration into them through their
usual review and merge process. Once the API is implemented, its reference
documentation supersedes this document for integrators.

### Node module and wallet module

Each Logos chain is served by two modules, as
[Integrate Logos into your application](https://docs.logos.co/build-an-app#the-modules-you-integrate)
shows:

```mermaid
flowchart LR
    subgraph app["Runs where the keys are"]
        LW["LEZ wallet"]
        BW["Blockchain wallet"]
    end
    subgraph node["Runs locally or remotely"]
        LN["LEZ node"]
        BN["Blockchain node"]
    end
    LW -->|node API| LN
    BW -->|node API| BN
    LN -->|finalised LEZ state| BN
    LN -.->|used if it acts as sequencer| BW
    LN <-->|p2p| LP(("Other LEZ nodes"))
    BN <-->|p2p| BP(("Other Blockchain nodes"))
```

The two LEZ modules differ as follows:

|               | LEZ node module (this RFP)                                                                          | LEZ wallet module (the LEZ wallet API, RFP-028)                                                                                                                                                                                                                                                                                                      |
| ------------- | --------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Whose         | Nobody's: it is user agnostic and stores no key and no wallet information                           | One user's, or one service's                                                                                                                                                                                                                                                                                                                         |
| Keys          | None                                                                                                | Holds the keys, and does everything that needs them: derivation, signing, proving, decryption                                                                                                                                                                                                                                                        |
| Sync          | Runs continuously, following other LEZ nodes for transactions and the Logos Blockchain for blocks   | Does not follow the chain. It reads the latest state from a LEZ node when it needs it: public accounts and their history, transaction statuses, fees. The one thing it catches up on is encrypted notes: it fetches every note since its last sync and trial-decrypts each with its viewing keys, since the node cannot tell which notes are its own |
| Where it runs | A server (in the cloud or at home), or a desktop, where it catches up at every start; not on mobile | Where the keys are: the user's device, including mobile, or a backend that needs a hot wallet                                                                                                                                                                                                                                                        |
| Who calls it  | LEZ wallet modules, and services that read the chain: explorers, DeFi indexers, and the like        | Wallet UIs, and backends that need a hot wallet                                                                                                                                                                                                                                                                                                      |

### How a caller reaches the node API

This RFP defines the node API as a CDDL contract, and the delivery is a node
module that implements it. It includes no client library written by hand: a
client library is generated from the CDDL, and each caller includes one, whether
the caller is another module or an application that hosts Logos Core
([Assumption A9](#a9-the-api-defined-here-is-the-lez-node-modules-api)).

```mermaid
flowchart TB
    CDDL["CDDL contract<br/>as defined in this RFP"]
    subgraph callers["Callers"]
        direction LR
        subgraph M["Wallet module or other core module"]
            C1["Client library"]
        end
        subgraph U["UI module"]
            C2["Client library"]
        end
        subgraph X["Application outside a module,<br/>using the Logos SDK"]
            C3["Client library"]
        end
    end
    N["LEZ node module<br/>(implements CDDL, is the delivery of this RFP)"]
    CDDL -->|generates| C1
    CDDL -->|generates| C2
    CDDL -->|generates| C3
    C1 -->|node API| N
    C2 -->|node API| N
    C3 -->|node API| N
```

A client reaches the node module in the same runtime, or in another runtime
through Logos Core peering.

### Where the node module sits (illustration)

```mermaid
flowchart TB
    subgraph callers["Callers"]
        W["LEZ wallet module<br/>(RFP-028)"]
        S["Services that read<br/>the chain"]
    end
    subgraph nm["LEZ node module (this RFP)"]
        API["Node API<br/>zones, head and final reads,<br/>subscriptions, status, retention"]
    end
    subgraph below["Built on what exists today"]
        LC["lez_core module<br/>(stays as it is)"]
        LIB["LEZ node libraries"]
    end
    W -->|node API| API
    S -->|node API| API
    API --> LC
    API --> LIB
    LC --> CH(("LEZ network and<br/>Logos Blockchain"))
    LIB --> CH
```

**Diagram assumption.** The diagram assumes the `lez_core` module stays as it
ships today, and that the node module is a module of its own above it, which
gives callers the API defined here and any abstraction it needs. This is an
implementation detail, drawn only to show where the API sits. It is not one of
the assumptions below, and nothing the requirements ask for depends on it: a node
module built another way meets them equally
([Assumption A9](#a9-the-api-defined-here-is-the-lez-node-modules-api)).

### Assumptions

The requirements rest on the assumptions below about where the LEZ node is
heading, drawn from
[Integrate Logos into your application](https://docs.logos.co/build-an-app/integrate-logos)
and from the LEZ code at `dcbd318f0`. Each opens with the assumption itself,
followed by what it is based on and the requirements that rest on it. Each is
for the LEZ maintainers to confirm or invalidate, and one that is invalidated
reopens the requirements that rest on it.

#### A1. Each chain has a wallet module and a node module

Each Logos chain is served by a wallet module and a node module, and a wallet
reaches its node only through the node API, which this RFP defines for LEZ.

The two modules differ as
[Node module and wallet module](#node-module-and-wallet-module) sets out;
everything on the wallet side belongs to the LEZ wallet API (RFP-028), a
separate component outside this RFP. Today `lez_core` combines the LEZ wallet,
holding its keys in its own process, with a direct connection to a sequencer.

**Basis:** a wallet and the node it uses can run on separate devices, and be run
by separate parties
([Who uses it, and how it is deployed](#who-uses-it-and-how-it-is-deployed)),
which works only if the wallet reaches its node through the node API alone; the
integration guide draws the split that way. **Rests on it:** the split between
this RFP and the LEZ wallet API throughout, the simulation rationale, and Out of
Scope.

#### A2. A sequencer is a LEZ node in sequencer mode

A LEZ node runs in one of two modes, in sequencer mode or outside it, and a
sequencer is a LEZ node in sequencer mode. It serves the same API as any other
node.

In that mode it also holds the mempool it builds blocks from, produces blocks,
and inscribes them on the Logos Blockchain.

The mode decides what the node depends on. In either mode a LEZ node depends on
a Logos Blockchain node, from which it reads the inscriptions it follows. In
sequencer mode it also depends on a Logos Blockchain wallet module, which holds
the L1 keys it inscribes blocks with; outside sequencer mode that module is not
needed. Logos Core's module builder documents optional dependencies, loaded with
a module when installed and never required (`logos-module-builder`
[`docs/configuration.md`](https://github.com/logos-co/logos-module-builder/blob/c1572d8fab858151e2547c752a856dc96215c290/docs/configuration.md),
`optional_dependencies`), but whether that serves a dependency needed in one
mode only, and how a node configured for sequencer mode reports a wallet module
that is absent, is open. This RFP defines every function once. Where a function
or an outcome is available only in sequencer mode, or means something different
there, the requirement says so.

**Basis:** the integration guide, which has a LEZ node acting as a sequencer
also use a Logos Blockchain wallet. **Rests on it:** the node's mode in status
([#45](#f-45)), admission and relay ([#46](#f-46) to [#48](#f-48)), and the
mempool ([#50](#f-50)).

#### A3. Following the chain, serving its history, and sequencing are one node

Following the chain, serving its history, and sequencing are functions of one
LEZ node, which serves the API defined here in either mode.

Today the node and the sequencer run as separate services, each with its own
RPC, and the node joins no peer-to-peer network. Bringing them together is part
of the work as far as the API needs it, and Platform Dependencies lists what
that takes.

**Basis:** the integration guide, which draws a single LEZ node. **Rests on
it:** every requirement that a node answers in both modes, and Platform
Dependencies.

#### A4. Every node validates what it relays and keeps the state it validates against

Every LEZ node validates a transaction before relaying it, and keeps the state
of every public account and of the commitment set.

That state is what lets a node validate, and serve this API for any account
rather than for some.

**Basis:** the gossip actor's validation of each transaction it receives, and
the state the node holds today. **Rests on it:** validation at submission
([#47](#f-47) and [#48](#f-48)), and every read of account state, membership
proofs, and publications ([#16](#f-16) to [#39](#f-39)).

#### A5. LEZ nodes talk to each other over a p2p protocol outside this API

LEZ nodes communicate with each other over the LEZ p2p protocol, which is not
part of this API.

Relaying a submitted transaction to the nodes that sequence and gossiping it run
over that network (see [Out of Scope](#out-of-scope)). What a caller can learn
about the node's place in it, such as how many peers it has, is part of this API
([#89](#f-89) and [#90](#f-90)).

**Basis:** the integration guide, and the sequencer's gossip today. **Rests on
it:** relay ([#46](#f-46) and [#48](#f-48)), the observed mempool
([#51](#f-51)), and the peer reads ([#89](#f-89) and [#90](#f-90)).

#### A6. A node outside sequencer mode sees mempool transactions on gossip

A node outside sequencer mode observes mempool transactions on the LEZ
transaction gossip, and serves those it has not yet seen inscribed as its
mempool.

Transactions sequencers gossip travel on a peer-to-peer topic per zone, which
any node following the zone can subscribe to, so a wallet on the user's own node
can still see a mempool transaction that conflicts with one it is building.

**Basis:** the transaction topic of the gossip actor today
([`lez/sequencer/actors/gossip/src/actor.rs:338-340`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/actors/gossip/src/actor.rs#L338-L340)).
**Rests on it:** the mempool outside sequencer mode ([#50](#f-50) and
[#51](#f-51)) and the received status ([#40](#f-40)).

#### A7. LEZ blocks are not propagated over the LEZ p2p protocol

LEZ blocks are not propagated between LEZ nodes over the LEZ p2p protocol. Every
node, sequencers included, learns of a block only from its inscription on the
Logos Blockchain.

Sequencers learn of each other's blocks through the L1 alone today, gossip
carrying transactions and approvals
([`lez/sequencer/actors/gossip/src/lib.rs:4-6`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/actors/gossip/src/lib.rs#L4-L6)),
and no plan to change that was found. A sequencer inscribes a LEZ block in an L1
block, and the block is final once that L1 block is irreversible, about an hour
after inscription on testnet today.

**Basis:** the code at the commit read, and the absence of any plan found.
**Rests on it:** the transaction statuses ([#40](#f-40)), the head subscription
([#57](#f-57)), and the head of
[Assumption A8](#a8-every-node-holds-a-head-as-well-as-a-final-chain-and-reads-default-to-the-head).
**If invalidated:** a node learns of a block before its inscription, and
[#40](#f-40) gains a status for that.

#### A8. Every node holds a head as well as a final chain, and reads default to the head

Every LEZ node holds a final chain, the blocks inscribed in L1 blocks that are
final, and a head, the final chain plus the blocks inscribed in L1 blocks that
are not yet final. A read at `pending` answers against the head and a read at
`finalized` against the final chain, and a read answers at `pending` unless the
caller asks for `finalized`.

An L1 reorganisation or a competing inscription can still replace the head;
nothing replaces the final chain. A transaction's status moves through being
received, inscribed, and finalised. The sequencer service already keeps both
tiers and answers against the head
([`lez/chain_state/src/chain.rs:1-3`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/chain_state/src/chain.rs#L1-L3)),
while the node today reads only to finality
([`lez/chain_state/src/zone_indexer.rs:54-86`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/chain_state/src/zone_indexer.rs#L54-L86)).

**Basis:** the sequencer service's head and final tiers, and a finality delay
too long for a wallet to build against the final chain alone. **Rests on it:**
the Bedrock status a read takes ([#93](#f-93)), status ([#40](#f-40)), the head
subscription ([#57](#f-57)), the chain tip ([#78](#f-78)), the fee state
([#85](#f-85) and [#86](#f-86)), and the recovery binding lookup ([#30](#f-30)).

#### A9. The API defined here is the LEZ node module's API

The API this RFP defines is the API the LEZ node module is expected to expose,
and it is defined here in CDDL, in the profile of the draft Logos Core
specification:
[`spec-module-interface.md`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-interface.md),
[`spec-cdcddle.md`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-cdcddle.md),
[`spec-module-transport.md`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-transport.md),
and
[`spec-module-commitment-model.md`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-commitment-model.md),
under
[`docs/logos-core/raw/`](https://github.com/logos-co/logos-lips/tree/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw)
in `logos-lips`, branch `draft/logos-core-module-specs` at commit `6cac8335`.

The CDDL the module delivers is its contract: a module schema and any interface
contracts it implements, each in a document of its own ([#104](#f-104)), with
the supporting schemas they share. The schema root computed from each document
is that contract's identity
([`spec-module-interface.md:189-192`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-interface.md#L189-L192)).
Callers use clients generated from that schema, whether they run in the same
runtime as the node or reach it from another through Logos Core peering. The
CDDL in this document is indicative: it fixes what each method carries, and the
LEZ maintainers finalise names and encodings. The requirements below state what
the API provides, and each readiness marker is backed by a citation to the
existing LEZ code. How the module is built, including any FFI library it links,
is the implementation's. See
[Appendix: Logos API Surfaces](../appendix/logos-api-surfaces.md) for the
as-built inventory of every layer.

The CDDL profile is a draft specification, not yet implemented in Logos Core.
Modules publish LIDL contracts today, and their values travel as JSON.

**Basis:** the integration guide and the draft Logos Core specification. **Rests
on it:** the module contract, module parity ([#94](#f-94)), access control and
concurrent callers ([#104](#f-104) to [#108](#f-108)), and Supportability
[#9](#sup-9) and [#10](#sup-10).

#### A10. A LEZ node follows the zones it is asked to follow

A LEZ node follows a set of zones, and an operator adds a zone to the set or
removes one through the API while the node runs
([Following zones](#following-zones)). Every function that answers about a
zone's chain names the zone it answers for, and the functions that describe the
node itself take none.

The node's configuration names one channel today
([`lez/indexer/core/src/config.rs:37`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/core/src/config.rs#L37)),
so following several is new, but its store is already namespaced by channel so
that the stores of different zones can share a storage directory
([`lez/indexer/core/src/lib.rs:108-110`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/core/src/lib.rs#L108-L110)).

This also settles how the node fits Logos Core, which runs one instance of each
kind of module: an application that uses several zones asks the one node module
to follow each of them, rather than restarting it to move from one zone to
another or needing an instance per zone.

**Basis:** the direction taken for the node module, and the per-channel store.
**Rests on it:** the zone a request names ([#114](#f-114)), following and
unfollowing a zone ([#109](#f-109) to [#113](#f-113)), the zones the network
identity lists ([#79](#f-79)), and the end of a subscription whose zone is
unfollowed. **If invalidated:** a node follows the one zone its settings name,
no request names a zone, and an application that uses several zones needs an
instance of the node module per zone, or a restart to move between them.

#### A11. The LEZ wallet module holds the keys

The LEZ wallet module holds the keys it derives, signs, and proves with, and LEZ
has no separate keystore module. A keystore module that holds the keys apart
from the wallet module is planned but not scheduled. The Logos EVM wallet
already splits it out
([`logos-evm-keystore-module`](https://github.com/logos-co/logos-evm-keystore-module)).

**Basis:** the integration guide, whose wallet modules handle keys, derivation,
signing, and proving. **Rests on it:** the split between this RFP and the LEZ
wallet API
([Assumption A1](#a1-each-chain-has-a-wallet-module-and-a-node-module)), and
wallet and key management in [Out of Scope](#out-of-scope). **If invalidated:**
the node API is unchanged, since the node holds no keys either way; key custody
moves out of the LEZ wallet module into the keystore module.

### Who uses it, and how it is deployed

**Integrators.** The
[integration guide](https://docs.logos.co/build-an-app/integrate-logos) gives two
ways to integrate Logos. They differ in how the application is built and run,
not in what it can reach, and the node API is the same in both:

|                             | Built from Logos modules                                                                | Hosts Logos Core                                                                                                              |
| --------------------------- | --------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| What the application is     | One or more core modules, and a UI module for a graphical application                   | Its own code, such as an existing mobile wallet, a server backend, an exchange, or a custodian                                |
| Where it runs               | In Basecamp (desktop, with mobile in progress) or headless with `logosctl` on a server  | In the application's own process, with the runtime and the modules it uses bundled inside it: neither Basecamp nor `logosctl` |
| How it reaches the node API | Through a client library generated from the CDDL, included in the application's modules | Through a client library generated from the CDDL, called from the application's code through the Logos SDK                    |

A third kind of integrator runs the node rather than calls it: node operators
offering access to their LEZ nodes as a service, paid or not. They run the node
module in a runtime, headless with `logosctl` on a server, or in Basecamp on a
desktop.

**Deployments.** A wallet module and the node it uses can be run:

- by the same user on the same machine, in one runtime or on one device;
- by the same user on separate machines: a wallet on a phone or a desktop using
  the user's own node on a desktop, a home server, or a VPS;
- within the same infrastructure: a custodian or an exchange running both
  wallets and nodes, its users reaching them through its own interface;
- by separate parties: the mobile wallet of company A using a LEZ node run by
  RPC provider B.

Three examples, each drawn with the modules that run where. In each, the LEZ
node module follows the Logos Blockchain through a Logos Blockchain node module
next to it.

**1. A user on a desktop: everything runs in Basecamp.**

```mermaid
flowchart LR
    subgraph desktop["User's desktop"]
        subgraph bc["Basecamp: one Logos Core runtime"]
            UI["LEZ wallet UI module"] --> W["LEZ wallet module"]
            W -->|"node API<br/>(this RFP's delivery)"| N["LEZ node module<br/>(this RFP's delivery)"]
            N -->|finalised LEZ state| BN["Logos Blockchain<br/>node module"]
        end
    end
    N <-->|p2p| P1(("Other LEZ nodes"))
    BN <-->|p2p| P2(("Other Logos Blockchain nodes"))
```

**2. A user on a phone or a desktop: Basecamp with the LEZ wallet pairs with
Basecamp on the user's own desktop, which runs the LEZ node.**

```mermaid
flowchart LR
    subgraph phone["User's phone"]
        subgraph bc1["Basecamp: Logos Core runtime"]
            UI["LEZ wallet UI module"] --> W["LEZ wallet module"]
        end
    end
    subgraph desktop["User's desktop"]
        subgraph bc2["Basecamp: Logos Core runtime"]
            N["LEZ node module<br/>(this RFP's delivery)"]
            N -->|finalised LEZ state| BN["Logos Blockchain<br/>node module"]
        end
    end
    W -->|"node API (this RFP's delivery),<br/>over Logos Core peering"| N
    N <-->|p2p| P1(("Other LEZ nodes"))
    BN <-->|p2p| P2(("Other Logos Blockchain nodes"))
```

**3. A wallet integrator: a mobile wallet that bundles the Logos Core runtime
and the LEZ wallet module through the Logos SDK pairs with a LEZ node the
integrator runs with `logosctl` in its infrastructure.**

```mermaid
flowchart LR
    subgraph phone["User's phone"]
        subgraph app["Integrator's mobile wallet (own code, own distribution)"]
            UI["Wallet UI"]
            subgraph sdk["Logos SDK"]
                subgraph rt["Bundled Logos Core runtime"]
                    W["LEZ wallet module"]
                end
            end
            UI --> W
        end
    end
    subgraph infra["Integrator's infrastructure"]
        subgraph ctl["logosctl: Logos Core runtime"]
            N["LEZ node module<br/>(this RFP's delivery)"]
            N -->|finalised LEZ state| BN["Logos Blockchain<br/>node module"]
        end
    end
    W -->|"node API (this RFP's delivery),<br/>over Logos Core peering"| N
    N <-->|p2p| P1(("Other LEZ nodes"))
    BN <-->|p2p| P2(("Other Logos Blockchain nodes"))
```

Hosting Logos Core is Planned in the integration guide, on development branches
only.

The API is the same in every case. What changes is who calls a node, how many
callers it serves, and what its operator learns about them. A node therefore
scales with its callers and the accounts they follow (Performance
[#8](#perf-8)), sorts its functions into categories a deployer grants separately
([Function categories](#function-categories)), and documents what its operator
can see (Privacy [#1](#priv-1)). Pairing a wallet's runtime with a remote node,
and enrolling and authenticating its callers, are delivered by Logos Core and
are outside this RFP.

**Reference users.** The requirements are written against two. An exchange reads
chain state, tracks deposits to accounts it controls, and waits for a
transaction to reach a status it is willing to act on. A wallet also needs what
an exchange never asks for: the proofs it spends with, the mempool it checks
before proving and submitting, and the publications and encrypted notes it
receives through.

Wallet and key management, transaction construction and signing, the protocol
between LEZ nodes, the Logos Blockchain APIs, and hosting Logos Core in an
application are separate components outside the scope of this RFP.

## 🔥 Why This Matters

An integrator adding a chain reaches it through a node API, and expects that API
to answer the same questions it answers on the chains the integrator already
supports. The requirements below are therefore drawn from what those integrators
rely on elsewhere. Nine established chains were surveyed for that purpose. LEZ
does not currently meet several of the norms: there are no per-transaction
effects; no confirmation status; and no subscription reaches the node module,
which is the boundary an integrator can actually call. Some norms this RFP
declines rather than fills: simulation, for the reason given in the Design
Rationale, and the functions that go with constructing a transaction rather than
reading the chain, which [Out of Scope](#out-of-scope) lists. See
[Appendix: Blockchain API and SDK Ecosystem, section 4](../appendix/blockchain-api-sdk-ecosystem.md#4-gap-summary).

Most of the missing capability already exists one layer below the FFI, as the
readiness markers below record, so the work is largely exposure rather than
invention.

## 🏗 Design Rationale

### The target is LEZ testnet 0.4

The node API is delivered for LEZ testnet 0.4 (Supportability [#1](#sup-1)).
Testnet 0.4 is to be released from the LEZ `dev` branch, so the readiness
markers and file references below were read at commit `dcbd318f0` on that
branch, which is newer than the `v0.4.0-rc3` tag. The markers describe the
starting point for the work, not a limit on what the API may express.

Fees are already in force there. A public transaction declares a payer, a gas
limit, a tip, and a cap on the fee
([`lez/indexer/service/protocol/src/lib.rs:291-307`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/service/protocol/src/lib.rs#L291-L307)).
A privacy-preserving transaction pays in one of two ways: from a reserve its
proof commits to, which also commits the tip paid from it and names where a
surplus is refunded
([`lez/indexer/service/protocol/src/lib.rs:373-380`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/service/protocol/src/lib.rs#L373-L380)),
or through a fee declaration signed by one of its public signers, settled as a
public transaction's is
([`lez/indexer/service/protocol/src/lib.rs:402-403`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/service/protocol/src/lib.rs#L402-L403),
[`lez/chain_state/src/classify.rs:171-183`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/chain_state/src/classify.rs#L171-L183)).
Gas is metered in two dimensions, execution and storage
([`lez/programs/fee/core/src/lib.rs:24-29`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/programs/fee/core/src/lib.rs#L24-L29)),
and storage is charged on a transaction's serialised size, a privacy-preserving
transaction's proof being counted at a fixed length
([`lez/common/src/transaction.rs:38-57`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/common/src/transaction.rs#L38-L57)).
Cost is therefore something a caller estimates, reports, and budgets against.
Each user transaction's outcome is recorded in a receipt the block carries:
whether its action applied, the gas charged in each dimension, the base fee, the
tip, and the refund
([`lez/common/src/block.rs:59-105`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/common/src/block.rs#L59-L105)).
Who paid, and by which of the two ways, is computed when the transaction settles
and then discarded.

[Functionality](#functionality) [#7](#f-7) requires the fee to be reported
separately from the balance changes, so a caller reads it rather than
reconstructing it by arithmetic, and [#8](#f-8) requires the gas consumed
alongside it.

### Simulation belongs to the wallet, not to the node

Simulation is the most prominent capability an integrator expects from a node
API that this RFP does not require. Six of the nine surveyed chains execute an
unsubmitted transaction and return its outcome, and an RPC provider elsewhere is
expected to offer it
([Appendix: Blockchain API and SDK Ecosystem, section 1.15](../appendix/blockchain-api-sdk-ecosystem.md#115-simulate-transaction-execution)).
On LEZ that shape does not fit.

The private part of a privacy-preserving transaction is executed by the wallet,
which runs the program locally over notes only it can decrypt. That execution
produces a proof that it was correct, and the proof travels inside the
transaction the wallet submits to the chain. A node verifies the proof but never
runs the private execution itself, and holds neither the witness material nor
the decrypted notes it runs over, so it cannot simulate that part; and by the
time a transaction reaches a node, the wallet has already done the execution a
simulation would repeat. The node executes only the public part. Zcash does not
simulate its shielded leg, for the same reason. It does not simulate its
transparent leg either, though nothing there prevents it, so it is no precedent
for the public half.

Public execution could be simulated by the node, but siting it there would split
one capability across two components and answer against the node's state rather
than the state the caller is building on, its own transactions not yet included
among it. It would also show the node every transaction a caller considered, not
only those it submitted, which a node several wallets share should not see
(Privacy [#1](#priv-1)). The wallet already holds the executor for the private
path and can read whatever state it needs through the queries below, so it can
answer for both kinds of transaction, against a state it chose, at the moment it
is constructing the transaction. That is also what simulation is for elsewhere:
Stellar returns the transaction data and the minimum resource fee that the
caller copies back into the transaction before submitting, which makes
simulation a construction step rather than a read. Construction is out of scope
here and belongs to the LEZ wallet API, defined separately.
[Out of Scope](#out-of-scope) records the exclusion.

The LEZ wallet already works this way. Before it sends a public transaction it
simulates it locally against the actor states and program loader state it has
read, measures the gas the run consumed to set the declaration's gas limit, and
refuses a send whose simulation reverts unless the caller allows it
([`lez/wallet/src/lib.rs:238-292`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/wallet/src/lib.rs#L238-L292),
[`lez/wallet/src/lib.rs:2352-2362`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/wallet/src/lib.rs#L2352-L2362),
[`lez/wallet/src/lib.rs:2706-2783`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/wallet/src/lib.rs#L2706-L2783)).
What it needs from a node for that is reads: the states the transaction touches,
which the account reads below serve, and the current fee market, which it prices
the declaration against and reads from the sequencer service's `getFeeState`
today
([`lez/wallet/src/lib.rs:363-365`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/wallet/src/lib.rs#L363-L365)).
[Functionality](#functionality) [#85](#f-85) and [#86](#f-86) require the node
to serve the fee market, and [#93](#f-93) lets every read answer at the head, so
a wallet simulating on its own side reaches every input it needs, at the state
it is building on, through the node API.

### Precedents for the wallet and node split

Bitcoin and Ethereum both draw the line this RFP sits on one side of: a wallet
that holds the keys, and a node that holds none and serves the chain.

**Bitcoin: BDK.** The [Bitcoin Development Kit](https://bitcoindevkit.org) keeps
the wallet, `bdk_wallet`, with descriptors, key derivation, coin selection, and
transaction building and signing, apart from four interchangeable chain clients
for Esplora, Electrum, Bitcoin Core's JSON-RPC, and compact block filters. The
wallet performs no network I/O: the integrator fetches chain data with a client
and applies it to the wallet, so the same wallet works against any of them (read
at `bdk-ffi` `3.1.0-alpha.0` and the BDK crates it depends on).

**Ethereum: Geth and viem.** A Geth node serves the `eth` JSON-RPC namespace:
reads of chain state, gas estimation, and `eth_sendRawTransaction` for a
transaction signed elsewhere. [viem](https://viem.sh), the most downloaded
Ethereum library on npm
([Appendix: Blockchain API and SDK Ecosystem, section 3.3](../appendix/blockchain-api-sdk-ecosystem.md#33-deprecations)),
keeps a public client, which reads from a node over HTTP, WebSocket, or an
injected provider, apart from a wallet client and its local accounts, which hold
the keys and sign. A transaction is signed in the library and handed to the node
raw.

**What carries over.** A wallet reaches its node only through the node API, so
the functions below are specified by what they answer, not by where the node
runs or which component holds the data
([Assumption A1](#a1-each-chain-has-a-wallet-module-and-a-node-module)). And a
convenience that syncs a wallet against a node, which BDK leaves to its
integrators and the `lez_core` module ships today, belongs to the LEZ wallet
API, not to this one.

### What a node can answer about a privacy-preserving transaction

**The constraint.** A public account's state is held in the clear by every node,
as part of the state it validates against. A private account's state is on chain
only as a commitment; the state itself travels inside the transaction encrypted,
and only the account's viewing key decrypts it. A node holds no viewing keys.

A privacy-preserving transaction is not opaque in full. A
`PrivacyPreservingMessage` carries, in plaintext, the deliveries that cross
between its private execution and public state in either direction, an optional
public root call, the public nonces it consumes, its validity windows, and its
fee terms
([`lez/indexer/service/protocol/src/lib.rs:337-404`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/service/protocol/src/lib.rs#L337-L404)).
The node executes that public part itself
([`lee/state_machine/src/validated_state_diff/mod.rs:382-407`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lee/state_machine/src/validated_state_diff/mod.rs#L382-L407)),
so the public leg's effects are as readable as a public transaction's, but only
from execution: the body carries the inputs to the public part, not its
post-states. The fee is paid in the clear either way: a fee reserve is one of
those crossings, and it names the address it was paid from
([`lez/chain_state/src/classify.rs:113-128`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/chain_state/src/classify.rs#L113-L128)),
and a declared fee names a payer that signs the transaction.

The private part carries four kinds of encrypted note. Each private action
carries a `nullifier`, a `commitment`, the commitment set `root` it was proven
against, and an `encrypted_post_state`; each async message published sealed
carries a commitment and a note; each recovery binding carries a private address
and a note; and the fee fallback carries a private action of its own
([`lez/indexer/service/protocol/src/lib.rs:362-441`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/service/protocol/src/lib.rs#L362-L441)).
An async message may instead be published clear, as a plaintext envelope, at the
prover's choice per message
([`lez/indexer/service/protocol/src/lib.rs:392`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/service/protocol/src/lib.rs#L392),
[`lez/indexer/service/protocol/src/lib.rs:432-435`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/service/protocol/src/lib.rs#L432-L435),
[`lee/state_machine/core/src/circuit_io.rs:292-295`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lee/state_machine/core/src/circuit_io.rs#L292-L295)).
A node can report that a private action occurred, prove a commitment's
membership, and serve every ciphertext. What it cannot read is what those
ciphertexts hold: which private account an action touched, and the state it now
carries, its nonce and its actor states, the native balance among them
([`lez/indexer/service/protocol/src/lib.rs:100-127`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/service/protocol/src/lib.rs#L100-L127)).

A send to a private account sits between the two. A public-to-private send is
published clear, and a send from a private account may be: its envelope names
the sender, a private one as the prover presents it, the receiving private
address, and the message in plaintext
([`lee/state_machine/core/src/program/mod.rs:314-332`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lee/state_machine/core/src/program/mod.rs#L314-L332)).
The amount and the receiving address of a send published clear are therefore
readable, while who controls that address and what it holds afterwards are not.
A send published sealed reveals neither.

Two limits bound this. Decryption requires the viewing key, which belongs to the
wallet. And a node cannot link a private action's input to its output: the
protocol records that a private action's commitment is not necessarily connected
in content to its nullifier
([`lez/indexer/service/protocol/src/lib.rs:366-368`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/service/protocol/src/lib.rs#L366-L368)).

**Consequences for the API.** The surface serves the wallet the material it
needs to interpret private state itself, and serves other consumers the public
leg. Commitments, nullifiers, roots, and ciphertext are returned rather than
elided, and each read says which side of the boundary it answers for, so a
consumer is not left to infer the boundary from the shape of a response.

[Functionality](#functionality) [#2](#f-2) requires the returned transaction to
discriminate public and privacy-preserving bodies, so a consumer knows which it
is holding. [#6](#f-6) scopes the balance deltas the transaction read returns to
public transactions and the public leg of privacy-preserving ones, which is what
an integrator crediting deposits reads: a deshield into a public account is
reported, and a transfer between private accounts is not. Because the public leg
of a privacy-preserving transaction is readable only by executing it, [#5](#f-5)
persisting what ingest computed is what makes that leg reportable at all.

The wallet is the other consumer, and there the work is on this surface rather
than on the capability. [#37](#f-37) and [#38](#f-38) require the membership
proofs and the root they are proven against, which a wallet needs to spend. The
publication listing and recovery-binding reads under Private message delivery
are what a wallet needs to receive. The sequencer service answers all of these
today, and its own RPC marks them for removal once the wallet reads from the
node
([`lez/sequencer/service/rpc/src/lib.rs:64-65`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/service/rpc/src/lib.rs#L64-L65)),
while the state the node already holds carries the data
([`lee/state_machine/src/state/mod.rs:357-438`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lee/state_machine/src/state/mod.rs#L357-L438)).
What is new is serving them from the node. [#69](#f-69) requires the
oldest-first ordering a wallet walking forward from its last processed block
relies on. Recognising which of what it reads belongs to it, and decrypting it,
is the wallet's.

### Serving what a viewing key opens

**Who holds only a viewing key.** Several consumers need to read a private
account without being able to move what it holds: an auditor, an accountant or
tax provider, a custodian monitoring funds whose spending keys are held offline,
and a member of a shared private account who is given sight of it but not
control. Each holds a viewing key and nothing else. Zcash serves them in two
ways. `z_importviewingkey` hands the node the key, which leaves the node's
operator able to read everything the key can. lightwalletd instead streams
compact blocks ([ZIP 307](https://zips.z.cash/zip-0307)) carrying only what a
light client needs to detect payments to its keys, by height range, and the
client scans them on its own side
([Appendix: Blockchain API and SDK Ecosystem, section 1.32](../appendix/blockchain-api-sdk-ecosystem.md#132-subscribe-to-new-blocks-and-to-events)).

**The node serves; the wallet scans.** The node holds no viewing keys (see the
constraint above) and keeps the state of every account rather than of any one,
so it takes the lightwalletd position. Recovering a particular account's states
from what the chain carries is an active process run for that account: trial
decryption, checking each opened note against the transaction that commits it,
and following the account from there. That is wallet work and belongs to the LEZ
wallet API, as do how a viewing key is exported, how a shared account's viewing
key is derived, and what a viewing key holder can and cannot establish. What the
node owes is the material, complete and unfiltered. Each note is encrypted under
a key derived from a secret shared with the recipient's viewing key and a public
value: the action's nullifier, the sealed message's commitment, or the bound
address
([`lee/state_machine/core/src/encryption/mod.rs:91-150`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lee/state_machine/core/src/encryption/mod.rs#L91-L150)).
The walk therefore carries those values with each note.

**Consequences for the API.** [Functionality](#functionality) under Viewing key
reads requires a walk of every encrypted note with the public values that open
and check it, and nothing a scanner cannot use: the proofs and witness sets a
privacy-preserving transaction carries are omitted. The walk covers every
private account kind, since the node cannot tell them apart, and is
parameterised by position alone, so the walk itself reveals nothing about which
accounts the consumer holds keys for.

### One node, many wallets

**The node keeps nothing per wallet.** It holds no keys, and every read is an
answer about the chain, which is the same answer whoever asks. A wallet does not
register with the node, and the node does not need to know a wallet exists in
order to serve it. What is per caller is narrow: the subscriptions a caller
opened and the calls it has in flight. A walk part way through is carried by the
cursor or position the caller holds, not by the node. The requirements keep
those from reaching across callers, and keep the node's lifecycle out of every
wallet's hands.

**Access follows the caller and the function, not a role.** Logos Core attaches
a caller identity to a call it dispatches. The receiving runtime writes that
identity, it is not a parameter of the method, and a module reads it. It names
the runtime itself or a named module, a shell and a UI plugin arriving as named
modules, and work in development adds an operator and a consumer on another
runtime, in today's code. The deployer's access policy names, per target module,
which callers may reach it, and a grant can name the methods a caller reaches
([logos-liblogos#232](https://github.com/logos-co/logos-liblogos/pull/232),
[logos-capability-module#37](https://github.com/logos-co/logos-capability-module/pull/37)).
Its specification defines no fixed user, operator, or administrator class
([`spec-module-security-considerations.md:560`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-security-considerations.md#L560)).

This RFP therefore sorts the node's functions into categories rather than
defining kinds of account; [Function categories](#function-categories) below
sets them out.

**The boundary is the module, not the FFI.** A caller identity exists only on a
call that arrives through Logos Core. Whoever links the node's library directly
is the node's host and can call whatever it exports, so the requirements below
bind the node module's contract, which is the surface a wallet reaches.

**Callers are no finer than Logos Core makes them.** Two wallets in two modules,
two UI plugins, or two runtimes are two callers. Two wallets behind one calling
module are one caller, and the node cannot tell them apart. Because the node
keeps nothing per wallet, it does not need to. Sessions and user identity are
Logos Core's: a paired runtime or the holder of a token arrives as the caller
identity Logos Core attaches to the call, and the node logs against that
identity, when the operator turns logging on ([#92](#f-92)), rather than issuing
credentials of its own ([Out of Scope](#out-of-scope)).

### Function categories

Every function belongs to one of three categories, and a deployer grants a
category, or any single function in it, to the callers it chooses
([#104](#f-104) and [#105](#f-105)).

- **User**: every function a wallet or an integrator calls to read the chain,
  follow it, and submit a transaction, and to learn whether the node is healthy
  and connected, through its status, version, and peer count. Every deployment
  grants it to the wallets the node serves.
- **Operations**: functions that observe how the node runs in more detail than a
  user needs, or that disclose what an operator would not show its users, such
  as the peer list with other operators' addresses ([#90](#f-90)) and any
  metrics or diagnostics the module exposes. They change nothing, and a deployer
  grants them to its own monitoring.
- **Administrative**: functions that change how the node runs: starting it, with
  new settings among them, stopping it, and choosing the zones it follows. They
  are for the node's operator alone.

**Operations and administrative functions are closed unless granted.** Under the
Logos Core specification the runtime denies what no policy allows, and
[#106](#f-106) relies on that enforcement rather than on where a caller runs.

### Chain identifiers and CAIP

The [Chain Agnostic Improvement Proposals](https://chainagnostic.org/) (CAIP)
give wallets one way to name chains and accounts across ecosystems, and many
web3 wallets support them. CAIP-2 names a chain as `namespace:reference`, the
namespace matching `[-a-z0-9]{3,8}` and the reference `[-_a-zA-Z0-9]{1,32}`.
Each ecosystem profiles its namespace in the ChainAgnostic namespaces
repository, which says how a reference is derived.

Where a chain has no short name of its own, the reference is a truncated hash:
`bip122` takes the first 32 lowercase hex characters (16 bytes) of the genesis
block hash, and `solana` the first 32 characters of the base58 genesis hash. A
LEZ chain cannot do the same. A zone is named by its Bedrock channel identifier,
32 bytes
([`lez/indexer/core/src/config.rs:37`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/core/src/config.rs#L37)),
and the same zone identifier on two L1 networks is two chains ([#80](#f-80)).
Nor can the L1 chain identifier serve alone: it is a UTF-8 string of 1 to 255
bytes with no rule on its characters (`logos-blockchain`
[`core/src/mantle/transactions/genesis_tx.rs:252-264`](https://github.com/logos-blockchain/logos-blockchain/blob/a159f8c155df68d7e2f045a418ae737de246354e/core/src/mantle/transactions/genesis_tx.rs#L252-L264)).
The LEZ chain identifier therefore commits to both, and since the pair does not
fit in 32 characters, it is a truncated hash of the pair.

**The proposed LEZ chain identifier** is the first 16 bytes of
SHA-256(`D || C || Z`), written as 32 lowercase hex characters, where:

- `D` is the 32 ASCII bytes `/LEZ/v0.4/ChainId/0000000000000/`;
- `C` is the L1 chain identifier as the L1 encodes it: one byte holding its
  length in bytes, then its UTF-8 bytes (`logos-blockchain`
  [`core/src/mantle/transactions/genesis_tx.rs:341-349`](https://github.com/logos-blockchain/logos-blockchain/blob/a159f8c155df68d7e2f045a418ae737de246354e/core/src/mantle/transactions/genesis_tx.rs#L341-L349),
  [`binary-codec/src/canonical/length_prefix.rs:41-50`](https://github.com/logos-blockchain/logos-blockchain/blob/a159f8c155df68d7e2f045a418ae737de246354e/binary-codec/src/canonical/length_prefix.rs#L41-L50));
- `Z` is the 32-byte zone identifier.

This follows how LEZ already derives identifiers outside a circuit: SHA-256 over
a 32-byte domain prefix and then the encoded fields, as for a block hash
([`lez/common/src/block.rs:170-186`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/common/src/block.rs#L170-L186))
and a public account identifier
([`lee/state_machine/src/signature/public_key.rs:77-86`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lee/state_machine/src/signature/public_key.rs#L77-L86)).
The length prefix keeps the input unambiguous, and hex is how LEZ already writes
a hash
([`lez/common/src/lib.rs:34-37`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/common/src/lib.rs#L34-L37)).
For the L1 chain identifier `logos-chain-1` and a zone identifier of 32 bytes
`0x01`, the LEZ chain identifier is `d9fa7e660d107c34c4f5f23f791fd74c`.

The domain tag `D` takes the form LEZ gives its own tags, part by part:

- it is a fixed 32 bytes, as every LEZ and LEE tag is, so no tag can read as the
  start of another followed by data;
- it opens with `/LEZ/` rather than `/LEE/`, since it names a zone rather than
  something inside the execution environment: tags under `/LEE/` hash state
  machine values such as a block
  ([`lez/common/src/block.rs:175`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/common/src/block.rs#L175)),
  while tags under `/LEZ/` belong to the zone's own derivations, one of them
  over a zone identifier
  ([`lez/programs/cross_zone_inbox/core/src/lib.rs:9`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/programs/cross_zone_inbox/core/src/lib.rs#L9),
  [`lez/programs/cross_zone_inbox/core/src/lib.rs:147-155`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/programs/cross_zone_inbox/core/src/lib.rs#L147-L155));
- it carries `v0.4`, the version that introduces it, as a tag keeps the version
  it was introduced in: the PDA tag still reads `v0.2` while the rest read
  `v0.3`
  ([`lee/state_machine/core/src/program/mod.rs:202`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lee/state_machine/core/src/program/mod.rs#L202));
- it is padded with ASCII `0` and closed with `/`, as the `/LEZ/` tags are,
  where the trailing digits serve as a revision number if the derivation ever
  changes
  ([`lez/programs/cross_zone_inbox/core/src/lib.rs:11-14`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/programs/cross_zone_inbox/core/src/lib.rs#L11-L14)).

CAIP-10 follows from it: an account is `<namespace>:<chain_id>:<address>`, the
CAIP-2 chain identifier followed by the account address, and an account
identifier's existing base58 text form
([`lee/state_machine/core/src/account.rs:234`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lee/state_machine/core/src/account.rs#L234),
[`lee/state_machine/core/src/account.rs:269`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lee/state_machine/core/src/account.rs#L269))
meets CAIP-10's address rules. That holds for public accounts; whether a blinded
alias for private accounts may be written in the clear is a privacy question for
the LEZ wallet API. CAIP-25, which negotiates a wallet session, belongs to the
LEZ wallet API too ([Out of Scope](#out-of-scope)).

This RFP defines the identifier and requires the node to serve it
([#83](#f-83)). Registering a CAIP namespace for LEZ is not part of the work.

### Retention is bounded and reported

A deployment bounds the history the node retains (Reliability [#7](#rel-7)), and
the node reports what it holds rather than leaving a caller to discover it
through a failed request. History is what can be bounded: blocks, transaction
bodies, effects, per-account indexes, and events. The state the node validates
against, the commitment set, the nullifier set, publications, and recovery
bindings among it, only grows
([`lee/state_machine/src/state/mod.rs:163-174`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lee/state_machine/src/state/mod.rs#L163-L174)),
and the node reports its size rather than bounding it. Cosmos reports
`earliest_block_height` and Bitcoin `pruneheight` for that purpose, and XRPL
reports what it retains as a range that may have gaps
([Appendix: Blockchain API and SDK Ecosystem, section 1.2](../appendix/blockchain-api-sdk-ecosystem.md#12-health-and-sync-status-check)).
EIP-4444, which bounds the history Ethereum clients keep, does so deliberately
so that callers seek old data elsewhere, which only works if a caller can tell
what a node no longer holds
([section 1.29](../appendix/blockchain-api-sdk-ecosystem.md#129-read-historical-state-at-a-past-version)).

[Functionality](#functionality) [#87](#f-87) requires what the node retains to
be exposed, and [#88](#f-88) requires a read below it to be answered as such,
distinctly from a read for data that never existed.

### Open questions

What this RFP leaves for the LEZ and Logos Core maintainers to settle:

- **Two transactions can share a hash** ([#4](#f-4)): which of options A to D
  resolves it.
- **Following several zones** ([open question](#open-following-zones)): how the
  node's bounds and settings apply across the zones it follows, and how the
  zones it follows relate to the peer zones it reads.
- **A dependency needed in one mode**
  ([A2](#a2-a-sequencer-is-a-lez-node-in-sequencer-mode)): whether Logos Core's
  optional dependencies can load the Logos Blockchain wallet module for
  sequencer mode only, and how a node reports it missing.
- **Block propagation**
  ([A7](#a7-lez-blocks-are-not-propagated-over-the-lez-p2p-protocol)): whether
  LEZ blocks will travel over the LEZ p2p protocol, which would add a
  transaction status.
- **Reads before the first block** ([#93](#f-93)): whether anything relies on
  reading the seeded accounts before the first block.
- **Events kept with every transaction**
  ([open question](#open-events-with-transaction)): whether keeping each
  transaction's events whatever the event filter costs more storage than the
  filter saves.
- **A `safe` status** ([open question](#open-safe-status)): whether to add one,
  and by what rule.
- **An account subscription** ([open question](#open-account-subscription)):
  whether to add one beside the block summary, given that it tells the node
  which accounts a caller watches.
- **How a module is started and configured**
  ([open question](#open-start-and-configure)): the pattern Logos Core sets for
  every module, which the proposal in
  [Starting and configuring the node](#starting-and-configuring-the-node) gives
  way to, including whether a node reuses the settings it last started with.
- **Call identifiers** ([Call identifiers](#dep-call-identifiers)): whether
  Logos Core will pass a module the identifier of the call it is serving.

## ✅ Scope of Work

The key words MUST, MUST NOT, REQUIRED, SHALL, SHALL NOT, SHOULD, SHOULD NOT,
RECOMMENDED, NOT RECOMMENDED, MAY, and OPTIONAL in this document are to be
interpreted as described in BCP 14
([RFC 2119](https://www.rfc-editor.org/rfc/rfc2119),
[RFC 8174](https://www.rfc-editor.org/rfc/rfc8174)) when, and only when, they
appear in all capitals, as shown here. Hard requirements are stated with MUST or
MUST NOT, and soft requirements with SHOULD; text outside the requirement lists,
such as rationale, descriptions of the current code, and citations, is
informative.

### Hard Requirements

#### Functionality

Each requirement carries a readiness marker describing its starting point in the
current LEZ codebase, and cites the existing code that backs the marker. That
code is not always the node FFI: it may be the node service, its RPC, the store,
the chain state, or the sequencer. Where a node FFI function exists for the
capability, the citation points to that function.

- **Ready**: the node FFI already exports the capability, and only a
  specification, test, or documentation obligation remains.
- **Ready, not exposed**: the existing code holds or computes the capability, in
  the node service, RPC, or store, or in the sequencer service from state the
  node also holds, but the node FFI does not export it. The work is exposure.
- **Computed, not persisted**: the node derives the data during ingestion but
  neither stores nor exposes it. The work is persistence plus exposure.
- **New**: the capability does not exist today, whether or not the data it would
  serve does. Any citation is to the code nearest to it.

A requirement whose behaviour depends on the node's mode says so. The markers
indicate effort, not priority: every hard requirement is required regardless of
its marker. The CDDL under each function is indicative
([Assumption A9](#a9-the-api-defined-here-is-the-lez-node-modules-api)): it
fixes what the method carries, while the requirements underneath it state what
is required. Each CDDL block defines one method: its request and response, and
its event for a subscription.

The markers and citations describe the code on the LEZ `dev` branch, so a marker
of **Ready** means ready in the node FFI. Only the `v0.4.0` release candidates
(`v0.4.0-rc1` to `v0.4.0-rc3`) are considered at the time of writing. Where a
capability landed on `dev` after `v0.4.0-rc3`, as transaction receipts did, the
marker gives its state at the release tags and a note says it is on `dev`. Each
citation is to the node FFI function where one exists for the capability, and a
capability ready in the FFI reaches a caller only once the module carries it,
which [#94](#f-94) requires.

##### Shared types

The CDDL in this section follows the profile of
[Assumption A9](#a9-the-api-defined-here-is-the-lez-node-modules-api). The rules
under each function below continue it. Where [#104](#f-104) gives a category an
interface contract of its own, that category's rules go in the interface's
document and the shared rules it uses in a supporting schema, since an interface
reaches another document's types only through one
([`spec-module-interface.md:108-121`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-interface.md#L108-L121)).
Every method is a pair of maps, `lez_node.<method>_request` and
`lez_node.<method>_response`, and every event a `lez_node.<name>_event` map. The
rules below are shared by them. Every request of a method that answers about a
zone's chain opens with the `zone` it answers for ([#114](#f-114)).

```cddl
; -- metadata --
_module = "lez_node_module"

; -- identifiers and values --
lez_node.hash = bstr .size 32
lez_node.account_id = bstr .size 32
lez_node.zone_id = bstr .size 32
; the chain identifier as per CAIP-2 (Chain identifiers and CAIP)
lez_node.chain_id = tstr .size 32
lez_node.commitment = bstr .size 32
lez_node.nullifier = bstr .size 32
lez_node.selector = bstr .size 8
lez_node.block_id = uint64
lez_node.timestamp = uint64
; a leaf's index in the commitment set, LEZ's `CommitmentPosition`
; (lee/state_machine/core/src/commitment.rs:108)
lez_node.commitment_position = uint64

; u128 values: 16 bytes, little-endian
lez_node.amount = bstr .size 16
lez_node.nonce = bstr .size 16

; a block position: its identifier and its hash together
lez_node.block_ref = {
    id: lez_node.block_id,
    hash: lez_node.hash,
}

; where a caller resumes: the last block it processed, its hash optional
lez_node.resume_from = {
    id: lez_node.block_id,
    ? hash: lez_node.hash,
}

; a resume position whose hash the node's chain does not match; `held` is
; the block the node holds at that identifier
lez_node.resume_mismatch = {
    held: lez_node.block_ref,
    tips: lez_node.tips,
}

; -- what a read answers against --
lez_node.bedrock_status = "pending" / "finalized"

lez_node.tips = {
    ? head: lez_node.block_ref,
    ? final: lez_node.block_ref,
}

; -- pages --
lez_node.order = "oldest_first" / "newest_first"
lez_node.limit = uint32
lez_node.cursor = bstr .size (1..256)

; -- subscriptions --
lez_node.subscription_id = bstr .size 16

lez_node.subscription_end = {
    reason: "unsubscribed" / "consumer_lagging" / "zone_unfollowed",
    ? last_delivered: lez_node.block_ref,
}

; -- errors --
; the values are the implementer's (#96), one for each expected failure
lez_node.error_code = tstr .size (1..64)

lez_node.error = {
    code: lez_node.error_code,
    message: tstr .size (1..512),
}

; -- transactions --
; a transaction as a read returns it
lez_node.transaction = {
    kind: "public",
    hash: lez_node.hash,
    message: lez_node.public_message,
    witness_set: lez_node.witness_set,
} / {
    kind: "privacy_preserving",
    hash: lez_node.hash,
    message: lez_node.privacy_preserving_message,
    witness_set: lez_node.witness_set,
}

; a transaction as a submission sends it: the Borsh encoding of LEZ's
; `LeeTransaction` (`lez/common/src/transaction.rs:14-35`), the value the
; sequencer RPC's `sendTransaction` takes today
; (`lez/sequencer/service/rpc/src/lib.rs:52-53`)
lez_node.encoded_transaction = bstr

lez_node.public_message = {
    public_context: lez_node.public_execution_context,
    root: lez_node.root_call,
    ? fee: lez_node.fee_declaration,
    nonces: [* lez_node.account_nonce],
    admission_evidence: [* lez_node.public_account_evidence],
}

lez_node.privacy_preserving_message = {
    public_context: lez_node.public_execution_context,
    boundary: [* lez_node.boundary_step],
    async_messages: [* lez_node.transaction_publication],
    recovery_bindings: [* lez_node.recovery_binding],
    ? public_root: lez_node.root_call,
    nonces: [* lez_node.account_nonce],
    private_actions: [* lez_node.private_action],
    block_validity_window: lez_node.validity_window,
    timestamp_validity_window: lez_node.validity_window,
    admission_evidence: [* lez_node.public_account_evidence],
    ? proven_fee: lez_node.proven_fee,
    ? fee: lez_node.fee_declaration,
}

lez_node.witness_set = {
    signatures_and_public_keys: [* {
        signature: lez_node.signature,
        public_key: lez_node.public_key,
    }],
    ? proof: lez_node.proof,
}

lez_node.fee_declaration = {
    payer: lez_node.account_id,
    gas_limit: uint64,
    tip: uint64,
    max_fee: lez_node.amount,
}

lez_node.public_execution_context = {
    actors: [* lez_node.actor],
    authorized_accounts: [* lez_node.account_id],
    promotions: [* uint64],
}

lez_node.root_call = {
    to: lez_node.actor,
    message: bstr,
}

lez_node.message_envelope = {
    from: lez_node.actor,
    to: lez_node.actor,
    message: bstr,
}

lez_node.public_account_evidence = {
    kind: "key",
    public_key: lez_node.public_key,
} / {
    kind: "pda",
    program: lez_node.account_id,
    seed: lez_node.pda_seed,
}

lez_node.boundary_step = {
    kind: "private_to_public",
    envelope: lez_node.message_envelope,
    inherited_authorizations: [* lez_node.account_id],
    inherits_entry_authorizations: bool,
    pda_seeds: [* lez_node.pda_seed],
} / {
    kind: "public_to_private",
    envelope: lez_node.message_envelope,
    inherited_authorizations: [* lez_node.account_id],
    inherits_entry_authorizations: bool,
    pda_seeds: [* lez_node.pda_seed],
} / {
    kind: "end_private_subtree",
} / {
    kind: "end_public_subtree",
}

; `root` is a commitment set digest
lez_node.private_action = {
    nullifier: lez_node.nullifier,
    root: lez_node.hash,
    commitment: lez_node.commitment,
    encrypted_post_state: lez_node.encrypted_note,
}

lez_node.proven_fee = {
    ? refund_to: lez_node.account_id,
    tip: uint64,
    ? fallback: lez_node.fee_fallback,
}

lez_node.fee_fallback = {
    action: lez_node.private_action,
    boundary: [* lez_node.boundary_step],
}

; a publication as a transaction carries it; `lez_node.publication` is one as
; listed, with its position
lez_node.transaction_publication = {
    kind: "clear",
    from: lez_node.actor,
    to: lez_node.actor,
    message: bstr,
} / {
    kind: "sealed",
    commitment: lez_node.commitment,
    note: lez_node.encrypted_note,
}

; the range [start, end), either end unbounded when omitted
lez_node.validity_window = {
    ? start: lez_node.block_id,
    ? end: lez_node.block_id,
}

lez_node.pda_seed = bstr .size 32
lez_node.signature = bstr .size 64
lez_node.public_key = bstr .size 32
lez_node.proof = bstr

lez_node.actor = {
    account_id: lez_node.account_id,
    program_account_id: lez_node.account_id,
}

lez_node.actor_state = {
    program_account_id: lez_node.account_id,
    data: bstr,
}

lez_node.account = {
    nonce: lez_node.nonce,
    actor_states: [* lez_node.actor_state],
}

lez_node.encrypted_note = {
    ciphertext: bstr,
    epk: bstr,
}

lez_node.recovery_binding = {
    address: lez_node.account_id,
    note: lez_node.encrypted_note,
}

lez_node.publication = {
    kind: "clear",
    position: lez_node.commitment_position,
    from: lez_node.actor,
    to: lez_node.actor,
    message: bstr,
} / {
    kind: "sealed",
    position: lez_node.commitment_position,
    commitment: lez_node.commitment,
    note: lez_node.encrypted_note,
}

lez_node.gas = {
    execution: uint64,
    storage: uint64,
}

lez_node.receipt = {
    applied: bool,
    gas: lez_node.gas,
    base_fee: lez_node.amount,
    tip: lez_node.amount,
    refund: lez_node.amount,
}

lez_node.event_record = {
    block: lez_node.block_ref,
    transaction_index: uint32,
    transaction_hash: lez_node.hash,
    event_index: uint32,
    program_account_id: lez_node.account_id,
    selector: lez_node.selector,
    data: bstr,
}
```

- **Integers above 64 bits.** The profile has no 128-bit integer, so an amount
  or a nonce, a `u128` in LEZ, is a 16-byte string holding the value
  little-endian (`lez_node.amount`, `lez_node.nonce`).
- **Block positions.** A `lez_node.block_ref` names a block by its identifier
  and hash together. The API MUST report one for every tip, since an identifier
  at the head names a height rather than a block ([#24](#f-24)). A caller
  resuming from a block passes a `lez_node.resume_from`, whose hash is optional,
  and the API MUST answer a hash the node's chain does not match with a
  `lez_node.resume_mismatch` rather than resume from it ([#59](#f-59)).
- **Bedrock status.** A read of chain state takes an optional `bedrock_status`:
  `pending`, the default, answers against the head, and `finalized` against the
  final chain. Its response carries the `block` it answered at; a read at a
  status where the node holds no block fails instead ([#93](#f-93)). Where the
  two chains stand is read from the chain tip ([#78](#f-78)) and the status
  query ([#44](#f-44)), and the API MUST omit a tip there only while the node
  holds no block on that chain.
- **Absence and errors.** The API MUST report a record the node does not hold as
  an omitted field, not an error. Every response MUST be either its success map
  or an `error` map whose `code` names the failure. Which codes exist is the
  implementer's choice ([#96](#f-96)), provided each expected failure this RFP
  names has a code of its own ([#95](#f-95) to [#97](#f-97)). These are contract
  responses: the shared `logos.error_code` values are reserved for failures of
  the invocation itself, such as a request that does not match its schema, and
  the API MUST NOT use them for an expected failure, as the profile forbids
  ([`spec-module-interface.md:345-346`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-interface.md#L345-L346),
  [`:3260-3264`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-interface.md#L3260-L3264)).
- **Transactions.** A read returns a transaction as a `lez_node.transaction`,
  the typed structure the node RPC's `Transaction` already serves
  ([`lez/indexer/service/protocol/src/lib.rs:254-503`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/service/protocol/src/lib.rs#L254-L503)),
  with a `kind` naming which of the two kinds it is and the transaction's hash
  beside its fields ([#3](#f-3)). A submission sends a transaction as a
  `lez_node.encoded_transaction`: the bytes the LEZ `LeeTransaction` type
  serialises to under Borsh
  ([`lez/common/src/transaction.rs:14-35`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/common/src/transaction.rs#L14-L35)),
  the value the sequencer RPC's `sendTransaction` takes today
  ([`lez/sequencer/service/rpc/src/lib.rs:52-53`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/service/rpc/src/lib.rs#L52-L53)).
- **Pages.** A `lez_node.cursor` MUST be stable ([#66](#f-66)); what it holds is
  the implementer's choice. A page MUST carry the position or cursor the next
  page resumes from, and only an empty page marks the end ([#70](#f-70)).
- **Subscriptions.** A subscription is a method that watches, as the profile
  models one: its invocation stays open while it delivers `_event` maps to the
  caller that opened it, and its final response, carrying a
  `lez_node.subscription_end`, ends it
  ([`spec-module-interface.md:419-421`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-interface.md#L419-L421),
  [`spec-module-runtime.md:1173-1201`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-runtime.md#L1173-L1201)).
  The caller names each subscription with a random `lez_node.subscription_id` of
  its choosing, which every event carries, since an identifier the node returned
  only in the final response could not tell earlier events apart
  ([`spec-module-transport.md:833`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-transport.md#L833),
  [`spec-module-runtime.md:1190-1191`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-runtime.md#L1190-L1191)).

##### Transaction effects

The read that says what a transaction did to balances
([Appendix: Blockchain API and SDK Ecosystem, section 1.27](../appendix/blockchain-api-sdk-ecosystem.md#127-get-execution-effects-and-state-changes)).

- **Solana**: `getTransaction`, returning the transaction with its pre-balances
  and post-balances, the shape of the balance deltas here.
- **XRPL**: `tx`, returning with the transaction the metadata describing how the
  ledger changed.
- **Sui**: `sui_getTransactionBlock`, returning the transaction's effects with
  it.
- **Ethereum**: `eth_getTransactionReceipt`, whose receipt carries the
  transaction's logs, as the effects here carry its events.

```cddl
lez_node.query_transaction_request = {
    zone: lez_node.zone_id,
    transaction_hash: lez_node.hash,
}

lez_node.query_transaction_response = {
    ? record: lez_node.transaction_record,
} / {
    error: lez_node.error,
}

; option C or D of the shared-hash problem adds the block and index here
lez_node.transaction_record = {
    transaction: lez_node.transaction,
    effects: lez_node.effects,
}

lez_node.effects = {
    diffs: [* lez_node.state_diff],
    balance_deltas: [* lez_node.balance_delta],
    fee: lez_node.fee_report,
    gas: lez_node.gas_report,
    events: [* lez_node.event_record],
    ? root_program_account_id: lez_node.account_id,
}

lez_node.state_diff = {
    stage: "fee_reserve" / "action" / "refund",
    accounts: [* lez_node.account_change],
    commitments: [* lez_node.commitment],
    nullifiers: [* lez_node.nullifier],
    publications: [* lez_node.publication],
    recovery_bindings: [* lez_node.recovery_binding],
}

lez_node.account_change = {
    account_id: lez_node.account_id,
    pre_nonce: lez_node.nonce,
    post_nonce: lez_node.nonce,
    actor_states: [* lez_node.actor_state_change],
}

; an actor state that did not exist, or no longer does, is empty
lez_node.actor_state_change = {
    program_account_id: lez_node.account_id,
    pre: bstr,
    post: bstr,
}

lez_node.balance_delta = {
    account_id: lez_node.account_id,
    program_account_id: lez_node.account_id,
    pre: bstr,
    post: bstr,
}

lez_node.fee_report = {
    kind: "exempt",
} / {
    kind: "declared",
    payer: lez_node.account_id,
    charged: lez_node.amount,
    base_fee: lez_node.amount,
    tip: lez_node.amount,
    refund: lez_node.amount,
} / {
    kind: "reserve",
    payer: lez_node.account_id,
    charged: lez_node.amount,
    base_fee: lez_node.amount,
    tip: lez_node.amount,
    surplus: lez_node.surplus,
}

lez_node.surplus = {
    fate: "refunded",
    amount: lez_node.amount,
    to: lez_node.account_id,
} / {
    fate: "private_credit",
    amount: lez_node.amount,
    alias: lez_node.account_id,
} / {
    fate: "kept_as_tip",
    amount: lez_node.amount,
}

lez_node.gas_report = {
    kind: "exempt",
} / {
    kind: "metered",
    gas: lez_node.gas,
}
```

Returns the transaction carrying the given hash, as stored in the block that
holds it, together with its effects ([#5](#f-5) to [#9](#f-9)). Absence is
signalled by an omitted `record`, not by an error.

1. <a id="f-1"></a>The query MUST return the stored transaction for a known hash
   and an omitted `record` for a hash no indexed block holds, keeping the two
   distinct from a backend failure. **[Ready]**
2. <a id="f-2"></a>The returned transaction MUST discriminate public and
   privacy-preserving bodies, exposing for each the fields the wire type carries
   ([`lez/indexer/service/protocol/src/lib.rs:254-441`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/service/protocol/src/lib.rs#L254-L441)).
   A program is deployed by a public transaction to the program loader rather
   than by a transaction kind of its own. **[Ready]**
3. <a id="f-3"></a>The returned transaction carries its hash, as the wire type
   does
   ([`lez/indexer/service/protocol/src/lib.rs:277-289`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/service/protocol/src/lib.rs#L277-L289)),
   and MUST carry every field of the transaction as the chain holds it, so a
   caller can recompute that hash. The wire type drops a privacy-preserving
   transaction's program image claims
   ([`lez/indexer/service/protocol/src/convert.rs:599-602`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/service/protocol/src/convert.rs#L599-L602)),
   so a transaction carrying any cannot be reproduced from what is returned.
   **[New]**
4. <a id="f-4"></a>**Problem: two transactions can share a hash.** Every block
   ends with a fee transaction that carries no nonce and no block identifier
   ([`lez/common/src/transaction.rs:355-395`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/common/src/transaction.rs#L355-L395)),
   so when consecutive blocks have the same producer and no fee revenue, their
   fee transactions are identical byte for byte and have the same hash. The
   node's index from transaction hash to block keeps only the latest of them
   ([`lez/storage/src/indexer/write_atomic.rs:40-46`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/storage/src/indexer/write_atomic.rs#L40-L46)),
   and the transaction a read by hash returns carries no block identifier, so
   such a read is ambiguous. The LEZ maintainers MUST choose one of the
   following, and the API documentation MUST state the guarantee that results
   **[New]**:
   - **A. Make the fee transaction unique.** The fee transaction carries its
     block identifier, as the clock transaction that closes each block already
     does
     ([`lez/common/src/transaction.rs:267-283`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/common/src/transaction.rs#L267-L283)),
     so a hash names one transaction everywhere. This changes what a block
     contains, so it lands before testnet 0.4 is frozen.
   - **B. Keep system transactions out of hash lookups.** Transactions the
     sequencer injects, the fee and clock transactions among them, are served
     only as part of their block. A read by hash answers for user transactions,
     which their nonces and nullifiers keep unique.
   - **C. Answer every read by hash with its block.** A read by hash returns the
     block identifier and index of the transaction it found, and every
     transaction is readable by its block identifier and index, which no other
     shares. A hash can still name more than one transaction.
   - **D. Index every occurrence.** The index keeps every block a hash appears
     in, and a read by hash returns each match with its block, for the caller to
     choose.

**Effects.** The same read returns what the transaction did, read from storage
rather than recomputed on the caller's behalf, as Solana's `getTransaction`,
XRPL's `tx`, and Sui's `sui_getTransactionBlock` return effects with the
transaction rather than from a call of their own. If returning effects with
every transaction read proves a performance bottleneck, they may instead be
served by a separate function, such as
`query_transaction_effects(transaction_hash)`, and the requirements below hold
either way.

5. <a id="f-5"></a>The API MUST return, with a transaction read by its hash, the
   state diff that transaction produced: the accounts whose public state
   changed, with their pre-state and post-state nonces and, for each actor state
   that changed and only those, its pre-state and post-state value; the new
   commitments; the new nullifiers; the publications produced, with their
   positions; the recovery bindings introduced; and the program the public root
   call invokes, absent when execution starts privately. A diff as computed
   today carries each touched account's whole post-state, untouched actor states
   included
   ([`lee/state_machine/src/validated_state_diff/mod.rs:33-42`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lee/state_machine/src/validated_state_diff/mod.rs#L33-L42)),
   and any party can write actor states of any size onto any account, so
   reporting whole states would let a third party inflate every effects response
   for an account it targets. The diff MUST be the one the chain applied when
   the transaction settled, which the node computes on ingest today
   ([`lez/chain_state/src/apply.rs:391-812`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/chain_state/src/apply.rs#L391-L812))
   but does not keep. A transaction paying a declared fee settles as separate
   diffs for its fee reserve, its action, and its refund
   ([`lez/chain_state/src/apply.rs:654-812`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/chain_state/src/apply.rs#L654-L812));
   one paying from a reserve its proof commits to carries the reserve as a
   crossing inside its action, with any refund separate
   ([`lez/chain_state/src/apply.rs:485-592`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/chain_state/src/apply.rs#L485-L592)).
   Each diff MUST be reported with the stage it belongs to. **\[Computed, not
   persisted\]**

6. <a id="f-6"></a>The read MUST return a balance delta per affected account,
   expressed as pre-state and post-state values, for public transactions and for
   the public leg of privacy-preserving transactions. The native balance is the
   account's actor state at the native token program
   ([`lez/indexer/service/protocol/src/lib.rs:106-127`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/service/protocol/src/lib.rs#L106-L127)),
   and a token held through another program is that program's actor state, so
   the delta MUST be reported per actor state rather than as a single balance.
   **[Computed, not persisted]**

7. <a id="f-7"></a>The fee MUST be reported separately from the balance changes
   the transaction itself caused, naming the account charged, the amount taken,
   and any amount refunded. An exchange reconciling a withdrawal has to tell
   what it sent from what it paid to send it, and a caller that has to
   reconstruct the fee by arithmetic on the remaining deltas is reimplementing
   the chain's fee rules. A public transaction declares a payer, a gas limit, a
   tip, and a cap on the fee; the payer need not be an account the transaction
   otherwise acts on, but it signs
   ([`lee/state_machine/src/fees.rs:34-52`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lee/state_machine/src/fees.rs#L34-L52)).
   A privacy-preserving transaction pays either from a reserve its proof commits
   to, together with a tip it commits, or through a fee declaration signed by
   one of its public signers, as a public transaction does, and the effects
   query MUST report which. A surplus left in a proof-committed reserve has one
   of three fates: refunded to the target the proof names, published to the
   payer's bound alias as a private credit, or, when it is no more than
   `MIN_PRIVATE_REFUND` or there is nowhere to send it, kept as tip
   ([`lez/chain_state/src/apply.rs:575-592`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/chain_state/src/apply.rs#L575-L592)),
   and the query MUST report which and where. A fee-exempt system transaction
   MUST be reported as exempt rather than as one that paid nothing. The base
   fee, tip, and refund, the account charged, which way a privacy-preserving
   transaction paid, and the fate of its surplus are computed when the
   transaction settles and then discarded **[Computed, not persisted]** (on
   `dev` since `f99ba435f`, after `v0.4.0-rc3`, the base fee, tip, and refund
   are kept in the block's receipts).

8. <a id="f-8"></a>The gas a transaction consumed MUST be reported alongside the
   fee, in each dimension the chain meters, execution and storage
   ([`lez/programs/fee/core/src/lib.rs:24-29`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/programs/fee/core/src/lib.rs#L24-L29)),
   so a caller comparing what it budgeted against what it paid can tell a
   transaction that ran long from one that paid a high price per unit. Both
   kinds of transaction are metered: a privacy-preserving transaction is charged
   a fixed verification cost, storage on its serialised size with its proof
   counted at a fixed length, and the metered execution of its public part
   ([`lez/chain_state/src/apply.rs:515-544`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/chain_state/src/apply.rs#L515-L544)).
   The API MUST report a fee-exempt transaction as exempt rather than as one
   that consumed zero, which a charged transaction never does, since it always
   meters storage. **[Computed, not persisted]** (on `dev` since `f99ba435f`,
   after `v0.4.0-rc3`, the block's receipts carry both dimensions and record an
   exempt transaction as all zeros,
   [`lez/common/src/block.rs:59-95`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/common/src/block.rs#L59-L95)).

9. <a id="f-9"></a>The effects MUST include the events the transaction emitted,
   in the order it emitted them, each as [#12](#f-12) describes, as Ethereum's
   receipt carries its logs and Solana's `getTransaction` its log messages,
   whatever the node's event filter: the filter decides only what the event
   query and the event subscription cover ([#13](#f-13), [#61](#f-61)), so the
   node MUST keep every transaction's events with the transaction, for as long
   as it keeps the transaction. The FFI serves them today through `query_events`
   with a transaction hash
   ([`lez/indexer/ffi/src/api/query.rs:553-583`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/ffi/src/api/query.rs#L553-L583)),
   which reports a hash it does not hold as an invalid argument; with the
   transaction read, an unknown hash is not found ([#1](#f-1)). **[Ready]** on
   an archival node. Today a transaction the filter excluded has no events
   stored, and asking for them fails
   ([`lez/indexer/ffi/src/api/query.rs:555-576`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/ffi/src/api/query.rs#L555-L576)),
   so keeping them whatever the filter is **[New]**.

<a id="open-events-with-transaction"></a>**Open question: events kept with every
transaction.** Keeping each transaction's events with it, whatever the event
filter, changes how the node stores events: the filter would select only the
programs whose events the event query and subscription index, as a Solana RPC
operator selects the account indexes its node builds. Does that cost the node
more storage than the filter was meant to save, on a node an end user runs
(Reliability [#7](#rel-7))? The LEZ maintainers are asked to confirm the
approach.

```cddl
lez_node.query_transaction_receipt_request = {
    zone: lez_node.zone_id,
    transaction_hash: lez_node.hash,
}

lez_node.query_transaction_receipt_response = {
    result: "receipt",
    receipt: lez_node.receipt,
} / {
    result: "no_receipt",
} / {
    result: "not_found",
} / {
    error: lez_node.error,
}
```

Returns the receipt the block records for a transaction: whether its action
applied, and the gas, base fee, tip, and refund it was charged.

10. <a id="f-10"></a>The API MUST return a transaction's receipt, exporting what
    the node RPC's `getTransactionReceipt` serves
    ([`lez/indexer/service/rpc/src/lib.rs:100-105`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/service/rpc/src/lib.rs#L100-L105),
    [`lez/indexer/ffi/src/api/query.rs:359-407`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/ffi/src/api/query.rs#L359-L407)).
    The wallet already reads a finished transaction's outcome this way, from the
    sequencer service today
    ([`lez/sequencer/service/rpc/src/lib.rs:92-97`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/service/rpc/src/lib.rs#L92-L97)).
    **[New]** (exported on `dev` since `f99ba435f`, after `v0.4.0-rc3`).
11. <a id="f-11"></a>A transaction the chain records without a receipt, the fee
    and clock transactions that close each block
    ([`lez/common/src/block.rs:100-105`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/common/src/block.rs#L100-L105)),
    MUST be reported as having none, distinctly from a hash no indexed block
    holds. Both return an absent receipt today. **[New]**

```cddl
lez_node.query_events_request = {
    zone: lez_node.zone_id,
    from_block: lez_node.block_id,
    ? to_block: lez_node.block_id,
    ? program_account_id: lez_node.account_id,
    ? selector: lez_node.selector,
    ? cursor: lez_node.cursor,
    limit: lez_node.limit,
}

lez_node.query_events_response = {
    events: [* lez_node.event_record],
    next_cursor: lez_node.cursor,
} / {
    error: lez_node.error,
}
```

Returns one page of the program events emitted in a block range, from
`from_block` to `to_block`, defaulting to the head, optionally filtered by
emitting program and selector. The events of one transaction come with the
transaction read instead ([#9](#f-9)), so the query takes no transaction hash,
which the FFI's `query_events` does today
([`lez/indexer/ffi/src/api/query.rs:536-543`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/ffi/src/api/query.rs#L536-L543)).

12. <a id="f-12"></a>The query MUST return each matching event record with its
    block identifier, transaction index, transaction hash, emitting program,
    selector, and data payload **[Ready]**, and its index among the
    transaction's events, so a consumer deduplicates an event it has already
    seen, on the subscription or an earlier page **[New]**.
13. <a id="f-13"></a>A request the query cannot answer MUST be reported as the
    outcome [#95](#f-95) and [#97](#f-97) define for its case rather than as an
    empty result: a range spanning more than `MAX_EVENT_QUERY_BLOCK_SPAN`
    blocks, or inverted, as an invalid argument; a bound past the head as the
    lagging case; a range outside the node's event-filter history as data the
    node does not hold, as a read below the retention floor is (an invalid
    argument, a lagging node, and a read below the retention floor, as three
    distinct errors). Each returns `InvalidArgument` today
    ([`lez/indexer/ffi/src/api/query.rs:553-633`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/ffi/src/api/query.rs#L553-L633)).
    The programs the query covers are the node's `event_filter` setting
    ([#103](#f-103)), which `query_settings` reports ([#102](#f-102)); a caller
    learns of a range the query does not cover from this error, as a Solana RPC
    node's caller learns of an account index its operator excluded, and the
    documentation MUST say so. **[New]**
14. <a id="f-14"></a>The query MUST return at most `limit` events, in block,
    transaction, and event order, from the position the cursor names, or from
    `from_block` when the cursor is absent, and MUST stop at the end of the
    range rather than failing. The cursor MUST be stable, as [#66](#f-66)
    requires of every cursor, and every response MUST carry the cursor the next
    page resumes from ([#70](#f-70)). A page MUST also stay within a documented
    size bound: where the matching events would exceed it, the page holds fewer
    than `limit` events rather than failing, so a block dense with events can
    still be read. A range wider than the span limit is still refused, as
    [#13](#f-13) requires. Today the node RPC returns the whole range as one
    list, with no limit and no resume position
    ([`lez/indexer/service/rpc/src/lib.rs:121-125`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/service/rpc/src/lib.rs#L121-L125)),
    and caps a response at 8 MiB
    ([`lez/indexer/service/src/service.rs:28`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/service/src/service.rs#L28)).
    **[New]**
15. <a id="f-15"></a>Events emitted by the public part of a privacy-preserving
    transaction MUST be indexed as a public transaction's are
    ([`lee/state_machine/src/validated_state_diff/mod.rs:586-621`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lee/state_machine/src/validated_state_diff/mod.rs#L586-L621)),
    and execution inside the proof emits none a node can observe, so the query,
    and the events a transaction read returns, answer for public execution only.
    **[Ready]**

##### Account reads

Reading account state, at the tip and at a past block, singly and in batches
([Appendix: Blockchain API and SDK Ecosystem, section 1.7](../appendix/blockchain-api-sdk-ecosystem.md#17-get-an-account-or-object)).

- **Solana**: `getAccountInfo` and `getMultipleAccounts`, the shape of the
  account read and the batch read. Its node decodes balances for a fixed set of
  well-known programs, SPL Token among them, and returns any other program's
  accounts as raw bytes, as the balances read does.
- **Ethereum**: `eth_getStorageAt`, which reads one storage slot rather than an
  account's whole storage, as `query_account_view` reads one program's actor
  state; and EIP-1898's block pinning, so balances read in separate calls
  reconcile, which the batch read's shared block gives.

**What an account is.** An account identifier can name any account, a program's
included: a program is an account written through the program loader, and its
image sits in that account's actor state at the program loader
([`lee/state_machine/src/state/mod.rs:405-430`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lee/state_machine/src/state/mod.rs#L405-L430)).
An account holds a nonce and one actor state per program that has written to it,
keyed by that program's account identifier
([`lez/indexer/service/protocol/src/lib.rs:100-110`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/service/protocol/src/lib.rs#L100-L110)).
A read of one program's actor state on an account, `query_account_view` below,
is how a caller reads the native balance (the actor state at the native token
program), a balance held through another program, or a program's image (the
actor state at the program loader). It is also the safe way to read any one of
them: anyone can write actor states of any size onto any account
([`lez/indexer/service/protocol/src/lib.rs:136-146`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/service/protocol/src/lib.rs#L136-L146)),
so a read of the whole account can be inflated by a third party, as Ethereum's
`eth_getStorageAt` reads one storage slot rather than an account's whole
storage.

Every read in this section answers at the head or on the final chain, as the
caller chooses ([#93](#f-93)).

```cddl
lez_node.query_account_request = {
    zone: lez_node.zone_id,
    account_id: lez_node.account_id,
    ? bedrock_status: lez_node.bedrock_status,
}

lez_node.query_account_response = {
    ? account: lez_node.account,
    block: lez_node.block_ref,
} / {
    error: lez_node.error,
}
```

Returns the account record as it stands at the requested Bedrock status: its
nonce, and one actor state per program holding state on the account.

16. <a id="f-16"></a>The query MUST return the account's nonce and its actor
    states, each keyed by the account identifier of the program it belongs to
    ([`lez/indexer/service/protocol/src/lib.rs:100-110`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/service/protocol/src/lib.rs#L100-L110)).
    The native balance is the actor state at the native token program, and the
    API documentation MUST state how to read it. **[Ready]**
17. <a id="f-17"></a>An identifier the state holds no record for MUST return an
    omitted `account`, distinct from a recorded account whose actor states are
    empty and from a backend failure. **[Ready]**

```cddl
lez_node.query_account_view_request = {
    zone: lez_node.zone_id,
    account_id: lez_node.account_id,
    program_account_id: lez_node.account_id,
    ? block_id: lez_node.block_id,
    ? bedrock_status: lez_node.bedrock_status,
}

lez_node.query_account_view_response = {
    ? view: lez_node.account_view,
    block: lez_node.block_ref,
} / {
    error: lez_node.error,
}

; `data` is omitted when the program holds no actor state on the account
lez_node.account_view = {
    nonce: lez_node.nonce,
    ? data: bstr,
}
```

Returns an account's nonce and the actor state of one program, optionally pinned
to a block.

18. <a id="f-18"></a>The API MUST expose a read of one program's actor state on
    an account, with the account's nonce, at the tip or at a pinned block,
    exporting the existing `getAccountView` and `getAccountViewAtBlock` node RPC
    methods
    ([`lez/indexer/service/rpc/src/lib.rs:83-91`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/service/rpc/src/lib.rs#L83-L91)).
    Nothing bounds how many actor states an account holds or how large each is,
    and any party can write its own onto any account
    ([`lez/indexer/service/protocol/src/lib.rs:136-146`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/service/protocol/src/lib.rs#L136-L146)),
    so a whole-account read is not a safe way to read one balance; this is.
    **[Ready, not exposed]**

```cddl
lez_node.query_account_summary_request = {
    zone: lez_node.zone_id,
    account_id: lez_node.account_id,
    ? bedrock_status: lez_node.bedrock_status,
}

lez_node.query_account_summary_response = {
    ? summary: lez_node.account_summary,
    block: lez_node.block_ref,
} / {
    error: lez_node.error,
}

; `balance` is omitted when the native actor state is not a canonical encoding
lez_node.account_summary = {
    nonce: lez_node.nonce,
    ? balance: lez_node.amount,
    actor_states: [* lez_node.actor_state_size],
}

lez_node.actor_state_size = {
    program_account_id: lez_node.account_id,
    size: uint64,
}
```

Returns an account's nonce, its native balance, and the size of each actor state
rather than its bytes.

19. <a id="f-19"></a>The API MUST expose an account summary: the nonce, the
    native balance, and the size of each actor state rather than its bytes,
    exporting the existing `getAccountSummary` node RPC method
    ([`lez/indexer/service/rpc/src/lib.rs:77-78`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/service/rpc/src/lib.rs#L77-L78)),
    so a caller learns which programs hold state on an account in a response
    whose size follows their count. **[Ready, not exposed]**
20. <a id="f-20"></a>An identifier the state holds no record for MUST return an
    omitted `summary`, on the same terms as the account read ([#17](#f-17)). The
    RPC method returns a default summary for it today
    ([`lez/indexer/service/src/service.rs:151-161`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/service/src/service.rs#L151-L161)),
    which a caller cannot tell from a recorded account that is empty. **[New]**

```cddl
lez_node.query_balances_request = {
    zone: lez_node.zone_id,
    account_id: lez_node.account_id,
    ? bedrock_status: lez_node.bedrock_status,
}

lez_node.query_balances_response = {
    ? balances: lez_node.balances,
    block: lez_node.block_ref,
} / {
    error: lez_node.error,
}

lez_node.balances = {
    ; omitted when the native actor state is not a canonical encoding
    ? native: lez_node.amount,
    tokens: [* lez_node.token_balance],
}

lez_node.token_balance = {
    program_account_id: lez_node.account_id,
    token: lez_node.account_id,
    amount: lez_node.amount,
}
```

Returns a public account's balances, decoded: its native balance, and its
balance in each token a builtin token program issues.

21. <a id="f-21"></a>The API MUST return a public account's native balance,
    decoded from its actor state at the native token program, as the summary
    already decodes it
    ([`lez/indexer/service/src/service.rs:164`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/service/src/service.rs#L164))
    and as the sequencer service's `getAccountBalance` serves it today
    ([`lez/sequencer/service/rpc/src/lib.rs:82`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/service/rpc/src/lib.rs#L82)).
    **[Ready, not exposed]**
22. <a id="f-22"></a>The same call MUST return the account's balance in each
    token a builtin token program issues, decoded, each with the identifier of
    the token it is denominated in, and the API documentation MUST state which
    programs it decodes. A wrapped token's balance sits not on the holder's
    account but in a holding account the program derives from the token and the
    holder, whose data is the balance
    ([`lez/programs/wrapped_token/core/src/lib.rs:171-198`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/programs/wrapped_token/core/src/lib.rs#L171-L198)),
    so the node MUST resolve it for each wrapped token deployed. Solana's node
    does the same for a fixed set of well-known programs, SPL Token among them,
    and returns any other program's accounts as raw bytes
    ([Appendix: Blockchain API and SDK Ecosystem, section 1.8](../appendix/blockchain-api-sdk-ecosystem.md#18-get-a-balance)).
    A balance held through any other program is likewise left to the caller,
    whose SDK decodes the actor state from the program's IDL. **[New]**

```cddl
lez_node.query_account_at_block_request = {
    zone: lez_node.zone_id,
    account_id: lez_node.account_id,
    block_id: lez_node.block_id,
    ? bedrock_status: lez_node.bedrock_status,
}

lez_node.query_account_at_block_response = {
    ? account: lez_node.account,
    block: lez_node.block_ref,
} / {
    error: lez_node.error,
}
```

Returns the account record as it stood at a given block, rather than at the tip.

23. <a id="f-23"></a>The API MUST expose an account read pinned to a block
    identifier, returning the account record as it stood at that block, on the
    same terms as the read at the tip. This exports the existing
    `getAccountAtBlock` node RPC method
    ([Appendix: Logos API Surfaces, section 2](../appendix/logos-api-surfaces.md#2-lez-indexer-rpc)).
    **[Ready, not exposed]**
24. <a id="f-24"></a>The pinned read MUST return the hash of the block it
    answered against, and the API documentation MUST state that a block
    identifier at the head names a height rather than a block: until it is
    final, the same identifier can resolve to a different block after the head
    is replaced, and the hash is what tells a caller which one it read.
    **[New]**

```cddl
lez_node.query_accounts_request = {
    zone: lez_node.zone_id,
    account_ids: [* lez_node.account_id],
    shape: lez_node.batch_shape,
    ? block_id: lez_node.block_id,
    ? bedrock_status: lez_node.bedrock_status,
}

lez_node.batch_shape = {
    kind: "account",
} / {
    kind: "summary",
} / {
    kind: "view",
    program_account_id: lez_node.account_id,
}

lez_node.query_accounts_response = {
    entries: [* lez_node.batch_entry],
    block: lez_node.block_ref,
} / {
    error: lez_node.error,
}

; an entry omits its record for an identifier the state holds no record for
lez_node.batch_entry = {
    kind: "account",
    ? account: lez_node.account,
} / {
    kind: "summary",
    ? summary: lez_node.account_summary,
} / {
    kind: "view",
    ? view: lez_node.account_view,
}
```

Returns one result per requested account identifier, optionally pinned to a
block.

25. <a id="f-25"></a>The API MUST expose a batch account read taking a list of
    account identifiers and returning a result per identifier in request order.
    An identifier the state holds no record for MUST be reported absent in its
    entry rather than failing the call. **[New]**
26. <a id="f-26"></a>The batch account read MUST accept an optional block
    identifier that pins every account in the batch to the same block, so a
    multi-account read is internally consistent under concurrent ingestion.
    **[New]**
27. <a id="f-27"></a>The batch read MUST also return, per account, the summary
    of [#19](#f-19) or the view of one program's actor state of [#18](#f-18) in
    place of the whole record, as the caller asks, so a batch need not carry the
    unbounded actor states [#18](#f-18) warns of. The wallet reads its accounts'
    nonces in a batch today, through the sequencer service's `getAccountsNonces`
    ([`lez/sequencer/service/rpc/src/lib.rs:98-102`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/service/rpc/src/lib.rs#L98-L102)).
    **[New]**

##### Private message delivery

Reading the messages a private account receives. A send to a private account the
sender does not hold is published rather than applied, at a position in the
commitment set: as a clear publication whose envelope is in plaintext, always
for a public-to-private send and at the sender's choice for a private one, or as
a sealed publication. The receiving wallet reads the publications, finds those
addressed to it, and later consumes them. Among the surveyed chains only Zcash,
whose shielded payments a recipient finds by scanning, has a comparable
structure. The sequencer service serves it today
([`lez/sequencer/service/rpc/src/lib.rs:112-129`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/service/rpc/src/lib.rs#L112-L129)),
and the node holds the data in its own state
([`lee/state_machine/src/state/mod.rs:357-406`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lee/state_machine/src/state/mod.rs#L357-L406)).

```cddl
lez_node.query_publications_request = {
    zone: lez_node.zone_id,
    from_position: lez_node.commitment_position,
    limit: lez_node.limit,
}

lez_node.query_publications_response = {
    publications: [* lez_node.publication],
    recovery_bindings: [* lez_node.recovery_binding],
    next_position: lez_node.commitment_position,
} / {
    error: lez_node.error,
}
```

Returns a page of publications in commitment-set order, from a given position.

28. <a id="f-28"></a>The API MUST list publications in position order from a
    given position, each with its position: for a clear publication its
    plaintext envelope, and for a sealed one its commitment and encrypted note.
    Each page MUST also carry, once, the recovery note bound to each destination
    of a clear publication in it, as the state already pages them
    ([`lee/state_machine/src/state/mod.rs:178-181`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lee/state_machine/src/state/mod.rs#L178-L181),
    [`lee/state_machine/src/state/mod.rs:383-406`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lee/state_machine/src/state/mod.rs#L383-L406))
    and the sequencer service's `getPublications` returns them. **\[Ready, not
    exposed\]**
29. <a id="f-29"></a>The listing MUST be bounded, on the same terms as the other
    paginated reads, and MUST NOT take an account identifier, so a wallet
    receiving messages discloses nothing beyond the position it resumes from.
    **[New]**

```cddl
lez_node.query_recovery_binding_request = {
    zone: lez_node.zone_id,
    address: lez_node.account_id,
    ? bedrock_status: lez_node.bedrock_status,
}

lez_node.query_recovery_binding_response = {
    ? note: lez_node.encrypted_note,
    block: lez_node.block_ref,
} / {
    error: lez_node.error,
}
```

Returns the encrypted note bound to a private address, if one is.

30. <a id="f-30"></a>The API MUST return the recovery note bound to a private
    address, or an omitted `note` when none is, at the requested Bedrock status
    ([#93](#f-93)), exporting what the sequencer service's `getRecoveryBinding`
    serves today from its head. A wallet building a transaction reads it at the
    head: it checks whether each address it would bind is bound already, a
    duplicate binding making the transaction invalid, and whether the
    destination of a clear send is bound, a clear send to an unbound one being
    refused
    ([`lez/wallet/src/lib.rs:1474-1520`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/wallet/src/lib.rs#L1474-L1520)).
    **[Ready, not exposed]**
31. <a id="f-31"></a>The API documentation MUST state that this lookup names a
    private address to the node: the caller's own, or, when a sender checks a
    destination before a clear send, the address of the account it is about to
    pay. A consumer reading its own notes without disclosing its addresses reads
    them from the publication listing or the viewing key walk instead, neither
    of which takes an address. **[New]**

##### Viewing key reads

Serving every encrypted note the chain carries, without the node holding any
key, to a consumer that scans them on its own side (see
[Serving what a viewing key opens](#serving-what-a-viewing-key-opens)). The
publication listing above covers received messages; this walk covers every
encrypted note, account state updates included. Scanning it is the wallet's.

- **Zcash**: lightwalletd streams compact blocks a light client scans on its own
  side ([ZIP 307](https://zips.z.cash/zip-0307)), rather than the node answering
  for a key imported into its wallet with `z_importviewingkey`.

```cddl
; `from` is the last block the caller processed
lez_node.query_private_notes_request = {
    zone: lez_node.zone_id,
    from: lez_node.resume_from,
    limit: lez_node.limit,
}

lez_node.query_private_notes_response = {
    blocks: [* lez_node.note_block],
    ? next_from: lez_node.block_ref,
} / {
    mismatch: lez_node.resume_mismatch,
} / {
    error: lez_node.error,
}

lez_node.note_block = {
    block: lez_node.block_ref,
    transactions: [* lez_node.note_transaction],
}

lez_node.note_transaction = {
    transaction_hash: lez_node.hash,
    index: uint32,
    applied: bool,
    notes: [* lez_node.private_note],
}

lez_node.private_note = {
    kind: "private_action" / "fee_fallback",
    nullifier: lez_node.nullifier,
    commitment: lez_node.commitment,
    position: lez_node.commitment_position,
    encrypted_post_state: lez_node.encrypted_note,
} / {
    kind: "sealed_message",
    commitment: lez_node.commitment,
    position: lez_node.commitment_position,
    note: lez_node.encrypted_note,
} / {
    kind: "recovery_binding",
    address: lez_node.account_id,
    note: lez_node.encrypted_note,
}
```

Returns, block by block in ascending order, every encrypted note the chain
carries with the public values needed to decrypt and check it.

```cddl
lez_node.subscribe_to_private_notes_request = {
    zone: lez_node.zone_id,
    subscription: lez_node.subscription_id,
    ? from: lez_node.resume_from,
}

lez_node.subscribe_to_private_notes_response = {
    ended: lez_node.subscription_end,
} / {
    mismatch: lez_node.resume_mismatch,
} / {
    error: lez_node.error,
}

lez_node.private_notes_event = {
    subscription: lez_node.subscription_id,
    notes: lez_node.note_block,
}
```

Delivers the same walk as new blocks arrive.

32. <a id="f-32"></a>The API MUST expose a walk, ascending by block from a given
    block, returning for each privacy-preserving transaction its hash, its index
    in the block, and whether its action applied, and for each encrypted note it
    carries the values a scanner needs to open and check it: for a private
    action, including the fee fallback's, its nullifier, its commitment with the
    commitment's position in the commitment set, and its encrypted post-state;
    for a sealed async message, its commitment, note, and position; and for a
    recovery binding, its address and note. Proofs, witness sets, and public
    bodies MUST be omitted; a clear publication, whose envelope is plaintext, is
    read from the publication listing, [#28](#f-28). The notes are in the stored
    transaction
    ([`lez/indexer/service/protocol/src/lib.rs:362-441`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/service/protocol/src/lib.rs#L362-L441)),
    whether an action applied is in the block's receipts, and the positions are
    in the state's commitment set and publications, so the work is a compact
    projection of data the node holds. **[New]**
33. <a id="f-33"></a>The walk MUST cover every encrypted note whatever kind of
    private account it addresses: a regular private account, a private PDA, and
    a shared private account keyed from a group master secret, of either kind.
    The node needs no knowledge of which kind a note belongs to, and the walk
    MUST NOT depend on it. **[New]**
34. <a id="f-34"></a>The walk MUST NOT take a viewing key, account identifier,
    or other value tied to the consumer's accounts. Every caller asking for the
    same range MUST receive the same result, so the walk discloses to the node
    the range read and nothing else. **[New]**
35. <a id="f-35"></a>The walk MUST resume from a block identifier, with or
    without its hash, on the same terms as each block subscription
    ([#55](#f-55), [#57](#f-57)) under [#59](#f-59), and MUST also be delivered
    as a subscription, so a viewing key consumer following the tip neither polls
    nor misses a block. **[New]**
36. <a id="f-36"></a>The API documentation MUST state what the walk serves for
    each kind of note, and that it serves every encrypted note in the range,
    whichever account it addresses. What a viewing key holder can and cannot
    establish from it belongs in the LEZ wallet API's documentation, since the
    wallet does the scanning. **[New]**

##### Commitment membership proofs

Reading the inclusion proofs a caller needs to spend a private account state or
consume a received message, and the root they are proven against. Zcash is the
one surveyed chain with a comparable structure. It serves the state of its
commitment tree at a height, `z_gettreestate` on the node and a tree-state read
on lightwalletd, from which a light client keeps its own witnesses up to date
rather than asking for a proof of the notes it holds
([Appendix: Blockchain API and SDK Ecosystem, section 1.29](../appendix/blockchain-api-sdk-ecosystem.md#129-read-historical-state-at-a-past-version)).

**Where the inputs come from.** A caller computes the commitment of each private
account it holds from the account's identifier and state
([`lee/state_machine/core/src/commitment.rs:56-59`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lee/state_machine/core/src/commitment.rs#L56-L59)),
a state it learns from its own transactions or from the viewing key walk
([#32](#f-32)). It learns the position of each message addressed to it from the
publication listing ([#28](#f-28)), or from the walk for a sealed message. The
proofs answer at the Bedrock status the caller chooses and name the block they
were served at ([#93](#f-93)), so the caller knows which root they belong to.
The single position read the sequencer service also serves, `getMessagePath`
([`lez/sequencer/service/rpc/src/lib.rs:119-123`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/service/rpc/src/lib.rs#L119-L123)),
is this call with one message position and no commitment.

```cddl
lez_node.query_commitment_proofs_request = {
    zone: lez_node.zone_id,
    commitments: [* lez_node.commitment],
    message_positions: [* lez_node.commitment_position],
    ? bedrock_status: lez_node.bedrock_status,
}

; one entry per requested item, in request order; `proof` is omitted for an
; item the set does not hold
lez_node.query_commitment_proofs_response = {
    root: lez_node.hash,
    commitment_proofs: [* lez_node.proof_entry],
    message_proofs: [* lez_node.proof_entry],
    block: lez_node.block_ref,
} / {
    error: lez_node.error,
}

lez_node.proof_entry = {
    ? proof: lez_node.membership_proof,
}

lez_node.membership_proof = {
    position: lez_node.commitment_position,
    siblings: [* lez_node.hash],
}
```

Returns a membership proof per requested commitment and per requested message
position, together with the commitment set root they are proven against.

37. <a id="f-37"></a>The API MUST return, for a list of commitments and a list
    of message positions, a membership proof per entry in request order and the
    commitment set root those proofs are proven against. A commitment or
    position the set does not hold MUST be reported as absent per entry rather
    than failing the call. This is the data the sequencer service's
    `getProofsAndRoot` returns today
    ([`lez/sequencer/service/rpc/src/lib.rs:131-145`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/service/rpc/src/lib.rs#L131-L145)),
    which the wallet reaches the sequencer for
    ([`lez/wallet/src/lib.rs:1310-1325`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/wallet/src/lib.rs#L1310-L1325)),
    and the state the node already holds answers it
    ([`lee/state_machine/src/state/mod.rs:206`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lee/state_machine/src/state/mod.rs#L206),
    [`lee/state_machine/src/state/mod.rs:431-438`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lee/state_machine/src/state/mod.rs#L431-L438)).
    **[Ready, not exposed]**
38. <a id="f-38"></a>The proofs and the root returned by one call MUST be
    consistent with one another: every proof verifies against the returned root,
    as those `getProofsAndRoot` returns do. **[Ready, not exposed]**
39. <a id="f-39"></a>The API documentation MUST state that this read names to
    the node the commitments and message positions the caller is about to spend,
    which is what a node shared by several wallets learns from it, and Privacy
    [#7](#priv-7)'s list of disclosing calls MUST include it. Soft [#5](#soft-5)
    asks for a way to spend that names none. **[New]**

##### Transaction status

Answering how far a transaction has progressed and whether it succeeded
([Appendix: Blockchain API and SDK Ecosystem, section 1.24](../appendix/blockchain-api-sdk-ecosystem.md#124-get-transaction-status)).

- **Solana**: `getSignatureStatuses`, reporting per transaction an explicit
  confirmation level, processed, confirmed, or finalized, as the status here
  names the Bedrock status of the block that holds it.

```cddl
lez_node.query_transaction_status_request = {
    zone: lez_node.zone_id,
    transaction_hash: lez_node.hash,
}

lez_node.query_transaction_status_response = {
    status: lez_node.transaction_status,
    ? location: lez_node.transaction_location,
    ? assessed_at: lez_node.l1_block,
    ? execution: lez_node.execution_outcome,
} / {
    error: lez_node.error,
}

lez_node.transaction_status =
    "not_known" /
    "received" /
    "pending" /
    "finalized"

lez_node.transaction_location = {
    block: lez_node.block_ref,
    index: uint32,
}

lez_node.l1_block = {
    slot: uint64,
    hash: lez_node.hash,
}

lez_node.execution_outcome = {
    applied: true,
} / {
    applied: false,
    reason: lez_node.revert_reason,
}

lez_node.revert_reason = {
    code: uint32,
    message: tstr .size (1..512),
}
```

Returns how far a transaction has progressed, where it sits, and whether its
execution succeeded.

40. <a id="f-40"></a>The API MUST expose a per-transaction status query
    returning a status from a documented set that distinguishes at minimum the
    following, and the documentation of each status MUST state what a caller may
    conclude from it, that documented meaning being what the API guarantees:

    - **not known**, on the terms of [#43](#f-43);
    - **received**: the transaction is in the mempool the node holds or observes
      ([#50](#f-50)), having been submitted through this node or seen on the LEZ
      peer-to-peer network;
    - **pending** (`BedrockStatus::Pending`): in a LEZ block carried by an L1
      block that is not yet final, which an L1 reorganisation or a competing
      inscription can still replace, returning the transaction to received;
    - **finalized** (`BedrockStatus::Finalized`): in a LEZ block carried by an
      L1 block that is final, so a caller acting on it is acting on a settled
      result. This is not a statement about how much of the chain the node has
      processed.

    `pending` and `finalized` are the LEZ `BedrockStatus` values of the same
    names
    ([`lez/common/src/block.rs:118-121`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/common/src/block.rs#L118-L121));
    its `Safe` has no status here ([open question](#open-safe-status)). Before a
    transaction is finalised its status can move back as well as forward, and
    the API documentation MUST state when. Today the node reports only
    `finalized`, and the sequencer service alone follows the head
    ([Assumption A8](#a8-every-node-holds-a-head-as-well-as-a-final-chain-and-reads-default-to-the-head)).
    No status comes before inscription, since a node learns of a block only from
    its inscription
    ([Assumption A7](#a7-lez-blocks-are-not-propagated-over-the-lez-p2p-protocol)).
    **[New]**

41. <a id="f-41"></a>The per-transaction status query MUST return the identifier
    and hash of the block containing the transaction and the transaction's index
    in it, which the node's store already resolves from the transaction hash
    ([`lez/indexer/core/src/block_store.rs:161-163`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/core/src/block_store.rs#L161-L163))
    **[Ready, not exposed]**, and the L1 block the status was assessed against,
    so a caller can tell how current the answer is. The store already records
    the L1 slot of the validated tip
    ([`lez/indexer/core/src/block_store.rs:211-216`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/core/src/block_store.rs#L211-L216))
    **[Ready, not exposed]**; the rest is **[New]**.

42. <a id="f-42"></a>The per-transaction status query MUST report execution
    success or failure, with a typed reason on failure, for any transaction the
    node has executed. A charged transaction whose action fails is included in
    its block and keeps its fee, and its receipt records the failure
    ([`lez/common/src/block.rs:79-84`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/common/src/block.rs#L79-L84)).
    At the release tags the stored block keeps a list of reverted transactions
    that the FFI block type drops, so that outcome is **[Ready, not exposed]**;
    on `dev` since `f99ba435f`, after `v0.4.0-rc3`, receipts carry it and
    `query_transaction_receipt` exports it. The reason is computed as free text
    when the action fails and then discarded
    ([`lee/state_machine/src/validated_state_diff/mod.rs:66-72`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lee/state_machine/src/validated_state_diff/mod.rs#L66-L72)),
    so a typed reason is **[Computed, not persisted]**.

43. <a id="f-43"></a>The API documentation MUST state that a transaction this
    node never saw, absent from the chain and from the mempool, is reported as
    not known, whether it was never submitted, was submitted elsewhere and
    discarded, or left the mempool without reaching a block, no record of a
    declined transaction being retained. **[New]**

##### Node status

Reporting whether the node is caught up with the chain, which mode it runs in,
and why it stopped if it has
([Appendix: Blockchain API and SDK Ecosystem, section 1.2](../appendix/blockchain-api-sdk-ecosystem.md#12-health-and-sync-status-check)).

```cddl
lez_node.query_status_request = {
    zone: lez_node.zone_id,
}

lez_node.query_status_response = {
    sync: lez_node.sync_state,
    tips: lez_node.tips,
    ? last_error: tstr .size (1..512),
    ? stall_reason: lez_node.stall_reason,
    ? cross_zone_halt: lez_node.cross_zone_halt,
    peer_zones: [* lez_node.peer_zone],
    mode: lez_node.node_mode,
} / {
    error: lez_node.error,
}

lez_node.sync_state =
    "starting" /
    "syncing" /
    "caught_up" /
    "error" /
    "stalled" /
    "halted"

; the first block that broke the chain, as LEZ's `StallReason`; the block
; fields are absent when the block could not be decoded
lez_node.stall_reason = {
    ? block_id: lez_node.block_id,
    ? block_hash: lez_node.hash,
    ? prev_block_hash: lez_node.hash,
    l1_slot: uint64,
    error: lez_node.block_ingest_error,
    ? first_seen: lez_node.timestamp,
    orphans_since: uint64,
}

; why the node could not apply a block, as LEZ's `BlockIngestError`
lez_node.block_ingest_error = {
    kind: "deserialize",
    reason: tstr .size (1..512),
} / {
    kind: "unexpected_block_id",
    expected: lez_node.block_id,
    got: lez_node.block_id,
} / {
    kind: "broken_chain_link",
    expected_prev: lez_node.hash,
    got_prev: lez_node.hash,
} / {
    kind: "hash_mismatch",
    computed: lez_node.hash,
    header: lez_node.hash,
} / {
    kind: "empty_block" / "invalid_clock_transaction" /
        "invalid_fee_transaction" / "non_public_genesis_transaction" /
        "undecodable_system_registry",
} / {
    kind: "invalid_reward_target",
    reason: tstr .size (1..512),
} / {
    kind: "missed_system_upgrade",
    name: tstr .size (1..512),
} / {
    kind: "misplaced_system_upgrader_transaction" / "missing_fee_declaration",
    transaction_index: uint64,
} / {
    kind: "invalid_fee_class" / "gas_cap_exceeded" /
        "restricted_account_modification" / "state_transition",
    transaction_index: uint64,
    reason: tstr .size (1..512),
} / {
    kind: "receipt_mismatch",
    transaction_index: uint64,
    ? listed: lez_node.receipt,
    ? settled: lez_node.receipt,
} / {
    kind: "unfinalized_release",
    transaction_index: uint64,
    key: tstr .size (1..512),
}

; a halt on a cross-zone verdict, as LEZ's `CrossZoneHalt`: the local block
; whose dispatch failed, where the dispatch came from, and the verdict
lez_node.cross_zone_halt = {
    block: lez_node.block_ref,
    source_zone: lez_node.zone_id,
    source_block_id: lez_node.block_id,
    source_transaction_index: uint32,
    verdict: tstr .size (1..512),
}

; one peer zone's reader, as LEZ's `PeerStatus`
lez_node.peer_zone = {
    zone: lez_node.zone_id,
    ? verified_tip_block_id: lez_node.block_id,
    ? cursor_slot: uint64,
    stuck_slot_attempts: uint32,
    health: "live" / "lagging" / "holed" / "suspended" / "pin_mismatch" / "halted",
}

lez_node.node_mode = {
    sequencer: true,
    accepting: bool,
} / {
    sequencer: false,
    relay_available: bool,
}
```

Returns the node's own state as a typed record: how far it has followed the
chain, its mode, and why it stopped if it has.

44. <a id="f-44"></a>The query MUST return a typed record, defined in the module
    contract like every other return type, carrying: the sync state, one of
    `starting`, `syncing`, `caught_up`, `error`, `stalled`, or `halted`; the
    tips at the head and on the final chain, each as a block identifier and
    hash; the last error; when the node stopped, the stall reason (the block
    that broke the chain and why) or the cross-zone halt (the block whose
    dispatch failed, where the dispatch came from, and the verdict), each as the
    typed record LEZ keeps; and, for each peer zone it reads, its verified tip,
    read cursor, stuck slot attempts, and health, one of `live`, `lagging`,
    `holed`, `suspended`, `pin_mismatch`, or `halted`. The node holds this data
    ([`lez/indexer/core/src/status.rs:16-24`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/core/src/status.rs#L16-L24),
    [`:45-98`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/core/src/status.rs#L45-L98),
    [`:159-161`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/core/src/status.rs#L159-L161)),
    but the FFI's `query_status` returns it as a JSON string, untyped by any
    contract, and as a bare null pointer on any failure
    ([`lez/indexer/ffi/src/api/query.rs:120-145`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/ffi/src/api/query.rs#L120-L145)).
    The node RPC's `getStatus` serves all of this typed today
    ([`lez/indexer/service/rpc/src/lib.rs:127-128`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/service/rpc/src/lib.rs#L127-L128),
    [`lez/indexer/service/protocol/src/lib.rs:543-709`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/service/protocol/src/lib.rs#L543-L709))
    **[Ready]**, except the tips: it reports the final block's identifier alone,
    with no hash and no head **[New]**.
45. <a id="f-45"></a>The status query MUST report the node's mode: whether it is
    in sequencer mode and, if it is, whether it is accepting transactions or
    still starting, as the sequencer service's `getSequencerStatus` reports
    today
    ([`lez/sequencer/service/rpc/src/lib.rs:158-159`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/service/rpc/src/lib.rs#L158-L159));
    and, outside sequencer mode, whether the node has a peer to relay a
    submission through. A caller learns before submitting whether its
    transaction is admitted here or relayed, and whether it can be either.
    **[New]**

##### Transaction submission

Handing a public or privacy-preserving transaction to the network
([Appendix: Blockchain API and SDK Ecosystem, section 1.21](../appendix/blockchain-api-sdk-ecosystem.md#121-broadcast-a-signed-transaction)).

- **Ethereum**: `eth_sendRawTransaction`, which hands a signed transaction to
  the node a caller reads from and returns an identifier to track it by.
- **Bitcoin**: `sendrawtransaction`, likewise.
- **Solana**: `sendTransaction`, documented as a successful response not
  guaranteeing that the transaction will be processed, as acceptance outside
  sequencer mode does not mean a sequencer admitted it.

Every surveyed chain accepts a signed transaction at the same endpoint a caller
reads from. A wallet that builds and signs a transaction has to hand it
somewhere, and since the node API is the only surface a consumer reaches, that
somewhere is the node: a caller that had to reach past it to submit would be
reaching into LEZ for the one operation the read surface does not cover.

This does not make the node a writer of chain state. It accepts a transaction
another party constructed and signed, and takes it from there. Nothing here
constructs, signs, or executes a transaction.

```cddl
lez_node.submit_transaction_request = {
    zone: lez_node.zone_id,
    transaction: lez_node.encoded_transaction,
}

lez_node.submit_transaction_response = {
    transaction_hash: lez_node.hash,
} / {
    declined: lez_node.declined_reason,
    message: tstr .size (1..512),
} / {
    unavailable: "starting" / "no_relay_peer" / "mempool_full",
} / {
    error: lez_node.error,
}

lez_node.declined_reason =
    "malformed" /
    "stateless_check_failed" /
    "too_large" /
    "gas_above_block_limit" /
    "fee_below_price" /
    "payer_cannot_fund" /
    "payer_not_authorised" /
    "program_not_callable"
```

Accepts a public or privacy-preserving transaction and returns the hash it will
be known by.

46. <a id="f-46"></a>The API MUST accept a transaction of either kind, a public
    transaction signed by its signers or a privacy-preserving transaction
    carrying its proof
    ([`lez/common/src/transaction.rs:20-23`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/common/src/transaction.rs#L20-L23)),
    and returns the transaction hash a caller then tracks through
    `query_transaction_status`. A node in sequencer mode MUST admit the
    transaction to its own mempool, as the sequencer service does today through
    its RPC's `sendTransaction`
    ([`lez/sequencer/service/rpc/src/lib.rs:52-53`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/service/rpc/src/lib.rs#L52-L53))
    and its FFI's `sequencer_ffi_send_transaction`
    ([`lez/core_ffi/src/sequencer/api/query.rs:408-438`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/core_ffi/src/sequencer/api/query.rs#L408-L438)),
    both taking either kind. **[Ready, not exposed]** Any other node MUST relay
    it over the LEZ peer-to-peer network to the nodes that sequence, which is
    not part of this API; no node outside sequencer mode submits today.
    **[New]**
47. <a id="f-47"></a>Every node MUST validate a transaction before it admits or
    relays it, against its head state, as the sequencer service screens fees
    against its head today
    ([`lez/sequencer/actors/executor/src/actor.rs:369-384`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/actors/executor/src/actor.rs#L369-L384)),
    and a transaction it declines MUST be reported as a typed failure. The
    failures MUST distinguish at least: a malformed transaction; one that fails
    a stateless check; one too large for a block; one declaring more gas than a
    block allows; one whose fee, or whose proof-committed reserve less its tip,
    is below the current price at the head; one whose payer cannot fund the fee
    or is not authorised to pay it
    ([`lez/sequencer/core/src/fees.rs:13-33`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/core/src/fees.rs#L13-L33),
    [`lez/programs/fee/core/src/validity.rs:17-39`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/programs/fee/core/src/validity.rs#L17-L39));
    and one invoking a program a user transaction may not call. These MUST be
    reported separately from a node that cannot take a submission at all: one
    still starting, or, outside sequencer mode, one with no peer to relay
    through. A node in sequencer mode MUST also report a mempool that is full.
    The sequencer service's RPC gives three outcome codes of their own today, a
    full mempool, a privacy-preserving reserve below the head fee, and not yet
    online
    ([`lez/sequencer/service/rpc/src/lib.rs:18-27`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/service/rpc/src/lib.rs#L18-L27)),
    and reports a public fee shortfall, an oversized transaction, and a call to
    a sequencer-only program as invalid parameters with text
    ([`lez/sequencer/actors/rpc_server/src/actor/service.rs:58-68`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/actors/rpc_server/src/actor/service.rs#L58-L68),
    [`lez/sequencer/actors/rpc_server/src/actor/service.rs:467-475`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/actors/rpc_server/src/actor/service.rs#L467-L475));
    the sequencer FFI reports every admission failure alike, apart from a
    transaction it cannot decode. A caller re-prices on an insufficient fee,
    funds the payer when it cannot pay, retries on a full mempool or a node that
    cannot take a submission yet, and does not retry the others. **[New]**
48. <a id="f-48"></a>Outside sequencer mode, acceptance means the node validated
    the transaction and handed it to the peer-to-peer network, not that a
    sequencer admitted it. Gossip forwards a transaction whatever a receiving
    sequencer's admission decides
    ([`lez/sequencer/actors/gossip/src/actor.rs:528-540`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/actors/gossip/src/actor.rs#L528-L540)),
    and a publication that cannot go out at once waits in a bounded queue that
    drops its oldest entry on overflow
    ([`lez/sequencer/actors/gossip/src/actor.rs:66`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/actors/gossip/src/actor.rs#L66),
    [`lez/sequencer/actors/gossip/src/actor.rs:114`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/actors/gossip/src/actor.rs#L114)),
    so a sequencer's refusal never comes back to the relaying node, and
    acceptance may mean queued for relay. The API documentation MUST state both,
    and the caller learns what became of the transaction from the status query
    ([#40](#f-40)). **[New]**

##### Mempool

Listing what the network holds but has not yet included in a block
([Appendix: Blockchain API and SDK Ecosystem, section 1.26](../appendix/blockchain-api-sdk-ecosystem.md#126-inspect-the-mempool-or-pending-set)).

- **Bitcoin**: `getrawmempool` lists the set and `getmempoolinfo` reports how
  many transactions it holds and its limit, the latter in bytes of memory, as
  the listing's `size` and `max_size` do; `-maxmempool` bounds it and
  `-mempoolexpiry` expires its entries, as the two operator settings here do.

A privacy-preserving transaction's proof commits to its private actions, its
recovery bindings, and the messages crossing between its private and public
execution
([`lee/state_machine/src/privacy_preserving_transaction/circuit/mod.rs:77-79`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lee/state_machine/src/privacy_preserving_transaction/circuit/mod.rs#L77-L79),
[`lee/state_machine/core/src/circuit_io.rs:506-523`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lee/state_machine/core/src/circuit_io.rs#L506-L523)),
while its public part runs against the state at block production
([`lee/state_machine/src/validated_state_diff/mod.rs:380-408`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lee/state_machine/src/validated_state_diff/mod.rs#L380-L408)).
A transaction in the mempool can still defeat one being built: one that binds
the same private address first has it dropped at settlement
([`lee/state_machine/src/state/mod.rs:535-551`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lee/state_machine/src/state/mod.rs#L535-L551)),
and one that changes a public account whose replies to private actors the proof
predicted has it included as reverted, its fee charged
([`lee/state_machine/core/src/execution_state.rs:930-941`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lee/state_machine/core/src/execution_state.rs#L930-L941),
[`lee/state_machine/src/validated_state_diff/mod.rs:426-470`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lee/state_machine/src/validated_state_diff/mod.rs#L426-L470)).
Proving takes tens of seconds
([`docs/benchmarks/cycle_bench.md:92-104`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/docs/benchmarks/cycle_bench.md#L92-L104)),
so a wallet that checks the mempool before proving and again before submitting
avoids discarding a proof or paying for a revert. A spent nullifier needs no
such check, since only the key holder can spend it, and a changed nonce costs a
new signature rather than a new proof.

The mempool also answers where a submitted transaction has got to. Absence from
the chain alone means nothing, since a transaction not yet included and one the
network declined look identical, and only four of the nine surveyed chains
expose a mempool to tell them apart. A charged transaction whose action fails
during block production is included as reverted, but one that fails settlement
is dropped without a record: it is logged and omitted from the block
([`lez/sequencer/core/src/lib.rs:1793-1804`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/core/src/lib.rs#L1793-L1804)),
so no drop is retrievable afterwards and the mempool is the only surface on
which its disappearance is visible. Detecting a conflict with a transaction
being built, together with status, is what makes the mempool a requirement here.

Which mempool a node can show depends on its mode. A sequencer's mempool is a
bounded mempool, fed both by submission and by gossip from its peers, and it is
only pushed to today
([`lez/mempool/src/lib.rs:66-92`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/mempool/src/lib.rs#L66-L92)).
A node outside sequencer mode holds none, but the transactions sequencers gossip
travel on a peer-to-peer topic per zone
([`lez/sequencer/actors/gossip/src/actor.rs:338-340`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/actors/gossip/src/actor.rs#L338-L340))
that any node following the zone can observe. Either way, one transaction sits
in several mempools at once, none of them observable today, until it appears in
a block
([Appendix: Blockchain API and SDK Ecosystem, section 1.26](../appendix/blockchain-api-sdk-ecosystem.md#126-inspect-the-mempool-or-pending-set)).

```cddl
lez_node.query_mempool_digests_request = {
    zone: lez_node.zone_id,
    ? cursor: lez_node.cursor,
    limit: lez_node.limit,
}

lez_node.query_mempool_digests_response = {
    digests: [* lez_node.mempool_digest],
    next_cursor: lez_node.cursor,
    ; transactions the listing holds, those of produced blocks not yet seen
    ; inscribed among them (#50), and the most it may hold (#52); outside
    ; sequencer mode both describe the observed set
    size: uint64,
    max_size: uint64,
} / {
    error: lez_node.error,
}

; `account_ids` and `nonces` name public accounts; `nullifiers` are those it
; spends, and `bound_addresses` the private addresses it binds
lez_node.mempool_digest = {
    transaction_hash: lez_node.hash,
    account_ids: [* lez_node.account_id],
    nonces: [* lez_node.account_nonce],
    nullifiers: [* lez_node.nullifier],
    bound_addresses: [* lez_node.account_id],
}

lez_node.account_nonce = {
    account_id: lez_node.account_id,
    nonce: lez_node.nonce,
}
```

Lists the mempool as digests: per entry, its transaction hash, the public
account identifiers and nonces it touches, the nullifiers it spends, and the
private addresses it binds.

49. <a id="f-49"></a>The API MUST list mempool transactions as digests carrying,
    per entry, its transaction hash, the public account identifiers and nonces
    it touches, the nullifiers it spends, and the private addresses it binds, so
    a caller detects a conflict with a transaction it is about to build without
    fetching bodies. **[New]**
50. <a id="f-50"></a>In sequencer mode the listing MUST be the mempool the node
    builds blocks from. A transaction in a block the node has produced and not
    yet seen inscribed MUST be treated as in that mempool until the inscription
    is seen: the listing includes it and the status query reports it as
    received. Outside sequencer mode, the listing MUST be the transactions the
    node has observed on the LEZ peer-to-peer network and not yet seen
    inscribed, together with those submitted through it. In either mode an entry
    another node has included MUST leave the listing once the inscription is
    seen. The API documentation MUST describe the listing in each mode, and MUST
    state that in neither mode does absence from the listing show that a
    transaction is not in another node's mempool. **[New]**

**Blocks produced but not yet inscribed count as in the mempool.** A node in
sequencer mode holds the blocks it has produced and not yet seen inscribed on
the Logos Blockchain, whose transactions have left its mempool
([`lez/sequencer/core/src/lib.rs:1587-1591`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/core/src/lib.rs#L1587-L1591)),
and since LEZ blocks are not propagated over the LEZ p2p protocol
([Assumption A7](#a7-lez-blocks-are-not-propagated-over-the-lez-p2p-protocol)),
no other node knows of them. Counted neither in the mempool nor on the head,
such a transaction would have no status of [#40](#f-40), and a caller's conflict
check against the mempool would miss it. [#50](#f-50) therefore counts it as in
the mempool until its inscription is seen.

51. <a id="f-51"></a>Outside sequencer mode, the observed set MUST admit only a
    transaction that passes the node's validation ([#47](#f-47)), as the gossip
    actor evaluates each transaction it receives
    ([`lez/sequencer/actors/gossip/src/actor/validation.rs:57-89`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/actors/gossip/src/actor/validation.rs#L57-L89)),
    and is bounded and expires its entries as [#52](#f-52) requires. **[New]**

52. <a id="f-52"></a>The mempool a node holds MUST be bounded by an operator
    setting ([#103](#f-103)), with a documented default, that limits its size in
    transactions. An entry MUST leave the mempool after a time set by a second
    operator setting, also with a documented default. This holds in either mode,
    for a sequencer's mempool and for the set a node outside sequencer mode
    observes on gossip alike. The sequencer's `mempool_max_size`
    ([`lez/sequencer/core/src/config.rs:72-73`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/core/src/config.rs#L72-L73))
    is the prior art: a transaction count with no default in code, which the
    shipped devnet and testnet configurations set to 10000
    ([`lez/sequencer/service/networks/devnet.json:4`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/service/networks/devnet.json#L4)).
    Bitcoin Core bounds its mempool with `-maxmempool` and expires its entries
    with `-mempoolexpiry`, with defaults of 300 MB and 336 hours. **[New]**

53. <a id="f-53"></a>The listing MUST be bounded and paginated by a cursor that
    is stable as [#66](#f-66) requires, a caller resuming from one neither
    skipping nor repeating an entry still in the mempool. The mempool turns over
    as entries are included or dropped, so an offset into it names a different
    entry from one call to the next. **[New]**

54. <a id="f-54"></a>The listing MUST report how many transactions it holds,
    counted as the mempool counts its entries
    ([`lez/mempool/src/lib.rs:30-32`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/mempool/src/lib.rs#L30-L32)),
    and the most it may hold ([#52](#f-52)), both in transactions, which a
    caller retrying on a full mempool reads. Bitcoin's `getmempoolinfo` reports
    both, its limit in bytes of memory, and no surveyed chain reports how long
    an entry stays
    ([Appendix: Blockchain API and SDK Ecosystem, section 1.26](../appendix/blockchain-api-sdk-ecosystem.md#126-inspect-the-mempool-or-pending-set)).
    **[New]**

##### Subscriptions

Pushing new blocks and events to a consumer instead of making it poll
([Appendix: Blockchain API and SDK Ecosystem, section 1.32](../appendix/blockchain-api-sdk-ecosystem.md#132-subscribe-to-new-blocks-and-to-events)).

- **Starknet**: `starknet_subscribeNewHeads`, with an explicit
  `starknet_subscriptionReorg` notification carrying the first and last block of
  the orphaned chain, each as a hash and a number, which the head subscription's
  `orphaned` change follows.
- **The Graph**: keeps its position as a block number and hash together, as a
  resume position here carries both.
- **Firehose**: a cursor encodes the block number and hash of the position it
  names, and Substreams sends an undo signal when blocks it delivered leave the
  chain.
- **Cardano**: chain sync resumes from intersection points, each a slot and a
  block hash.
- **Ethereum**: `eth_subscribe` with `newHeads`, and `logs` with a filter. It has
  no account-state subscription, so an application re-reads the accounts it
  follows on each new head, as a consumer here would without the block summary.
- **Solana**: `accountSubscribe`, which delivers an account's new state but
  tells the node which accounts the caller watches, and `blockSubscribe` with a
  `mentionsAccountOrProgram` filter, which filters on the node where the block
  summary here leaves the filtering to the consumer.

```cddl
lez_node.subscribe_to_finalized_blocks_request = {
    zone: lez_node.zone_id,
    subscription: lez_node.subscription_id,
    ? from: lez_node.resume_from,
    ? summary: bool,
}

lez_node.subscribe_to_finalized_blocks_response = {
    ended: lez_node.subscription_end,
} / {
    mismatch: lez_node.resume_mismatch,
} / {
    error: lez_node.error,
}

lez_node.finalized_block_event = {
    subscription: lez_node.subscription_id,
    block: lez_node.block_ref,
    ? summary: lez_node.block_summary,
}

; what a block's transactions did and touched, the same for every caller;
; delivered only when the subscription asked for it with `summary`
lez_node.block_summary = {
    transactions: [* lez_node.transaction_outcome],
    accounts: [* lez_node.account_id],
}

lez_node.transaction_outcome = {
    hash: lez_node.hash,
    applied: bool,
}
```

Delivers each newly finalised block to the caller as an event, optionally
resuming from a position the consumer already processed.

55. <a id="f-55"></a>The API MUST expose a subscription to finalised blocks that
    notifies a registered consumer of each block as it becomes final, exporting
    the existing `subscribeToFinalizedBlocks` node RPC method
    ([`lez/indexer/service/rpc/src/lib.rs:44-45`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/service/rpc/src/lib.rs#L44-L45)).
    The consumer MUST be notified through `lez_node.finalized_block_event`
    deliveries rather than by polling, and reads a block it is told of through
    `query_block_by_hash`. **[Ready, not exposed]**
56. <a id="f-56"></a>Each notification MUST carry the block's height and its
    hash together, so a consumer knows which block occupied the position without
    a second read. The existing subscription yields a height alone
    ([`lez/indexer/service/rpc/src/lib.rs:45`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/service/rpc/src/lib.rs#L45)),
    which a consumer cannot match against the head subscription's blocks, whose
    positions can be replaced; the pair already exists as `BlockMeta`
    ([`lez/common/src/block.rs:11-14`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/common/src/block.rs#L11-L14)).
    **[New]**

```cddl
lez_node.subscribe_to_head_request = {
    zone: lez_node.zone_id,
    subscription: lez_node.subscription_id,
    ? from: lez_node.resume_from,
    ? summary: bool,
}

lez_node.subscribe_to_head_response = {
    ended: lez_node.subscription_end,
} / {
    mismatch: lez_node.resume_mismatch,
} / {
    error: lez_node.error,
}

lez_node.head_block_event = {
    subscription: lez_node.subscription_id,
    change: lez_node.head_change,
}

; on a conflict the blocks that left the head come first, as LEZ's
; `ViewChange::Conflict` lists them, and the blocks replacing them then enter;
; `blocks` is never empty; when the subscription asked for `summary`, an
; entered block carries its summary, and `summaries` carries one for each
; orphaned block, in the order of `blocks`
lez_node.head_change = {
    kind: "entered",
    block: lez_node.block_ref,
    ? summary: lez_node.block_summary,
} / {
    kind: "orphaned",
    blocks: [* lez_node.block_ref],
    ? summaries: [* lez_node.block_summary],
}
```

Delivers each change to the head to the caller as an event: a block entering it
on inscription, and the blocks that leave it when it is replaced, optionally
resuming from a position the consumer already processed.

57. <a id="f-57"></a>The API MUST expose a subscription to the head, notifying a
    consumer of each block as it enters the head on inscription and, when blocks
    leave the head, of the blocks that left it, at least one in each such
    notification, before any block that replaces them enters. The sequencer
    service already folds each L1 update into its head as an extension or as a
    conflict listing the entries it orphans
    ([`lez/sequencer/core/src/lib.rs:350-358`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/core/src/lib.rs#L350-L358),
    [`lez/sequencer/actors/bedrock/src/protocol.rs:68-76`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/actors/bedrock/src/protocol.rs#L68-L76)).
    Finality is not reported here: a consumer that needs it subscribes to
    finalised blocks ([#55](#f-55)). Starknet likewise reports a reorganisation
    as the range of orphaned blocks, while the EVM rollups signal one only by a
    second header at the same height
    ([Appendix: Blockchain API and SDK Ecosystem, section 1.32](../appendix/blockchain-api-sdk-ecosystem.md#132-subscribe-to-new-blocks-and-to-events)).
    **[New]**
58. <a id="f-58"></a>A notification that cannot be delivered, because the
    consumer is not keeping up, MUST end the subscription with a final response
    carrying the last position delivered, `last_delivered`, so the consumer
    resumes from it ([#59](#f-59)) rather than missing a block. The finalised
    block subscription logs a failed send and goes on to the next block today
    ([`lez/indexer/service/src/service.rs:526-534`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/service/src/service.rs#L526-L534)).
    A resume position below the retention floor MUST be answered as [#88](#f-88)
    defines. **[New]**
59. <a id="f-59"></a>Each block subscription ([#55](#f-55), [#57](#f-57)) MUST
    accept a start position: the identifier of the block the consumer last
    processed, and optionally its hash. Delivery MUST resume from the block
    after that position, so a consumer that reconnects observes no gap. Given an
    identifier alone, delivery MUST resume after the block the node holds at
    that identifier. Given an identifier and a hash, the node MUST check the
    hash against the block it holds at that identifier. On a mismatch it MUST
    NOT resume, and it MUST report the mismatch together with the block it holds
    at that identifier and the tips, and the caller walks back from there. The
    node cannot name the block where the two chains part, since the caller's
    block may never have been on the node's chain. Neither existing RPC
    subscription carries a position: `subscribeToFinalizedBlocks` takes no
    arguments, and `subscribeToEvents` filters by transaction, program, and
    selector but not by position
    ([Appendix: Blockchain API and SDK Ecosystem, section 1.33](../appendix/blockchain-api-sdk-ecosystem.md#133-resume-a-stream-from-a-known-position)).
    **[New]**

Base-layer RPCs resume by height and leave reorg detection to the client:
Ethereum's `eth_getLogs` accepts a `blockHash` only instead of a block range,
never with one (EIP-234), and Solana relies on commitment levels. Reorg-aware
consumers each rebuild the check: The Graph keeps its position as a block number
and hash, Firehose cursors encode the block number and hash, and Cardano's chain
sync resumes from slot and hash points. Reads here default to a head that can be
replaced
([Assumption A8](#a8-every-node-holds-a-head-as-well-as-a-final-chain-and-reads-default-to-the-head))
and the walk is a range read, so the node performs the check once for every
caller. A caller that sends no hash resumes by height alone, as on those base
layers
([Appendix: Blockchain API and SDK Ecosystem, section 1.33](../appendix/blockchain-api-sdk-ecosystem.md#133-resume-a-stream-from-a-known-position)).

```cddl
lez_node.unsubscribe_request = {
    subscription: lez_node.subscription_id,
}

lez_node.unsubscribe_response = {
    result: "cancelled" / "not_found",
} / {
    error: lez_node.error,
}
```

Cancels a registered subscription and releases the resources it holds.

60. <a id="f-60"></a>Cancelling a subscription MUST stop delivery, and an event
    for it MUST NOT be delivered after `unsubscribe` returns. **[New]**

```cddl
lez_node.subscribe_to_events_request = {
    zone: lez_node.zone_id,
    subscription: lez_node.subscription_id,
    filter: lez_node.event_filter,
    ? from: lez_node.resume_from,
}

lez_node.event_filter = {
    ? transaction_hash: lez_node.hash,
    ? program_account_id: lez_node.account_id,
    ? selector: lez_node.selector,
}

lez_node.subscribe_to_events_response = {
    ended: lez_node.subscription_end,
} / {
    mismatch: lez_node.resume_mismatch,
} / {
    error: lez_node.error,
}

lez_node.event_record_event = {
    subscription: lez_node.subscription_id,
    record: lez_node.event_record,
}
```

Delivers each new event record matching a filter to the caller as an event,
optionally resuming from a position the consumer already processed.

61. <a id="f-61"></a>The API MUST expose a subscription to program events,
    exporting the existing `subscribeToEvents` node RPC method
    ([`lez/indexer/service/rpc/src/lib.rs:48-49`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/service/rpc/src/lib.rs#L48-L49))
    with the filter it takes by transaction, program, and selector, and
    delivering each record in the shape `query_events` returns. Cancellation,
    and delivery to the caller that opened the subscription alone, MUST be on
    the same terms as each block subscription ([#55](#f-55), [#57](#f-57)).
    Today the subscription stops at the node RPC, so no application can follow a
    program's events. A filter the node's event filter does not persist MUST be
    refused at subscription, as the RPC refuses it
    ([`lez/indexer/service/src/service.rs:80-87`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/service/src/service.rs#L80-L87)),
    rather than accepted and left silent. **[Ready, not exposed]**
62. <a id="f-62"></a>The event subscription MUST resume from a block identifier,
    with or without its hash, on the same terms as each block subscription under
    [#59](#f-59), so a consumer following a program's events across a
    disconnection misses none. A resume position outside the node's event-filter
    history MUST be answered as data the node does not hold, as [#13](#f-13)
    defines for the query. **[New]**

Tells a consumer what a block touched, so it reads only what it needs to.

115. <a id="f-115"></a>The finalised block subscription ([#55](#f-55)) and the
     head subscription ([#57](#f-57)) MUST, at the caller's request, deliver
     with each block the hash of each of its transactions with whether its
     action applied, and the identifiers of the public accounts its
     transactions touched. An account is touched if a transaction acts on it or
     declares it, the signers among them and so the account that paid a declared
     fee, which must sign. The list can include an account a reverted
     transaction left unchanged: it names the accounts a consumer needs to
     re-read, and a consumer that re-reads one that did not change loses
     nothing. A transaction paid from a reserve inside its proof has no public
     payer to list, and a public account that a fee refund credits is listed
     only if the transaction also declares it. A consumer that follows a few accounts or
     awaits its own transaction then re-reads only the accounts the block
     touched, and recognises its own transaction without a status query
     ([#40](#f-40)) or a block read per block, instead of re-reading every
     account and every awaited transaction on each block. For a block that
     leaves the head, the summary MUST be delivered with it, since its effects
     on those accounts no longer hold. The delivery MUST be the same for every
     caller and MUST NOT take an account identifier or other value tied to the
     caller, so it discloses nothing about the caller's accounts, as
     [#34](#f-34) requires of the walk. Private accounts are out of it: the
     walk ([#32](#f-32) to [#35](#f-35)) covers them. The node already stores
     each transaction's outcome with its block, in the block's receipts
     ([#42](#f-42))
     ([`lez/common/src/block.rs:79-83`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/common/src/block.rs#L79-L83)),
     and the accounts each transaction declares, which it indexes from account
     to transaction
     ([`lez/storage/src/indexer/write_atomic.rs:196-221`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/storage/src/indexer/write_atomic.rs#L196-L221)).
     The subscriptions deliver neither, and the sequencer's head holds a block's
     receipts and transactions when it reports the block as orphaned
     ([`lez/chain_state/src/chain.rs:92-97`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/chain_state/src/chain.rs#L92-L97)).
     **[Ready, not exposed]**

<a id="open-account-subscription"></a>**Open question: an account
subscription.** The block summary leaves it to the consumer to filter, so the
node learns nothing of the accounts a caller follows. A subscription that
delivers the new state of named public accounts when they change, like Solana's
`accountSubscribe`, would be simpler for a consumer, but it tells the node which
accounts the caller watches. That costs nothing on the user's own node and
leaks on a node another party runs, as in the paired-phone and remote
deployments ([Who uses it, and how it is deployed](#who-uses-it-and-how-it-is-deployed)).
Should it be added? If it is, its documentation MUST say so
([#34](#f-34)), and the block summary ([#115](#f-115)) stays for the caller
that must not tell the node which accounts it watches.

##### Pagination and account history

Walking an account's transaction history in bounded pages
([Appendix: Blockchain API and SDK Ecosystem, section 1.30](../appendix/blockchain-api-sdk-ecosystem.md#130-paginate-a-result-set)
and
[section 1.31](../appendix/blockchain-api-sdk-ecosystem.md#131-query-historical-transactions-for-an-address)).

- **Solana**: `getSignaturesForAddress`, walking an address's history from a
  `before` position with a `limit` rather than from an offset.
- **XRPL**: `account_tx`, paged by a `marker` whose value "is stable even if
  there is a change in the server's range of available ledgers", as a cursor
  here stays stable when history is pruned.
- **Stellar**: Horizon's `cursor`, `limit`, and `order`, with a link to the next
  page, the parameters the account history and block walks take and the resume
  position each page carries.

```cddl
lez_node.query_transactions_by_account_request = {
    zone: lez_node.zone_id,
    account_id: lez_node.account_id,
    ? cursor: lez_node.cursor,
    limit: lez_node.limit,
    order: lez_node.order,
}

lez_node.query_transactions_by_account_response = {
    entries: [* lez_node.history_entry],
    next_cursor: lez_node.cursor,
} / {
    error: lez_node.error,
}

lez_node.history_entry = {
    transaction: lez_node.transaction,
    location: lez_node.transaction_location,
    applied: bool,
}
```

Returns one page of the transactions touching an account, resumed from a cursor
the previous page returned. Exported today as a numeric offset into the
per-account index.

63. <a id="f-63"></a>The query MUST return at most `limit` transactions from the
    position the cursor names, or from the start of the walk when the cursor is
    absent, and MUST stop early at the end of the account's history rather than
    failing. The bounded read exists; the cursor replaces the offset it takes
    today. **[New]**
64. <a id="f-64"></a>Each entry MUST carry, beside the transaction, the
    identifier and hash of its block, its index in the block, and whether its
    action applied, so a deposit tracker judges each entry without a status call
    per entry. History entries are bare transactions today
    ([`lez/indexer/ffi/src/api/types/transaction.rs:343-346`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/ffi/src/api/types/transaction.rs#L343-L346)).
    **[New]**
65. <a id="f-65"></a>`query_transactions_by_account` MUST accept an ordering
    parameter supporting both oldest-first and newest-first. Newest-first is the
    order a deposit tracker reads in. **[New]**
66. <a id="f-66"></a>The page MUST be walked by a cursor rather than by a
    numeric offset, and the cursor MUST be stable: a caller resuming from one
    neither skips nor repeats an entry that existed when the walk began, however
    many transactions have landed or been pruned since. The per-account index is
    append-only
    ([`lez/storage/src/indexer/write_atomic.rs:64-76`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/storage/src/indexer/write_atomic.rs#L64-L76)),
    so an offset from the oldest entry holds that property, but an offset from
    the newest, which is how a deposit tracker reads, shifts with every arrival,
    and so does any offset once history is pruned. What a cursor holds is the
    implementer's choice, and MAY differ from one paginated read to another.
    **[New]**

```cddl
lez_node.query_blocks_request = {
    zone: lez_node.zone_id,
    ? from: lez_node.block_id,
    limit: lez_node.limit,
    order: lez_node.order,
    ? bedrock_status: lez_node.bedrock_status,
}

lez_node.query_blocks_response = {
    blocks: [* lez_node.block],
    ? next_from: lez_node.block_id,
    block: lez_node.block_ref,
} / {
    error: lez_node.error,
}
```

Returns a page of blocks after `from`, `from` itself excluded, walked in the
requested direction. With `from` absent, a newest-first walk starts at the head
and an oldest-first walk at the retention floor. Exported today as
`query_block_vec`, which descends only.

67. <a id="f-67"></a>The query MUST return at most `limit` blocks, in the
    requested order from `from`, or from the tip at the requested Bedrock status
    ([#93](#f-93)) when `from` is absent. **[Ready]** at `finalized`; at the
    head **[New]**
68. <a id="f-68"></a>The API documentation MUST state that the bound is
    exclusive in both directions. The store already implements it that way when
    descending, from `before_id.saturating_sub(1)`
    ([`lez/storage/src/indexer/read_multiple.rs:11-12`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/storage/src/indexer/read_multiple.rs#L11-L12))
    **[Ready]**; ascending is new with [#69](#f-69) **[New]**.
69. <a id="f-69"></a>`query_blocks` MUST accept an ordering parameter supporting
    both oldest-first and newest-first, on the same terms as
    `query_transactions_by_account`. Oldest-first is the order a consumer
    scanning forward reads in: a wallet syncing private accounts walks ascending
    from the last block it processed to the tip, decrypting each
    privacy-preserving transaction body against its own viewing key. Descending
    from the tip cannot serve that walk. An ascending walk with `from` absent
    MUST start at the retention floor. **[New]**
70. <a id="f-70"></a>Every paginated response MUST carry the position a caller
    resumes from. A caller pages until it receives an empty page: a page shorter
    than `limit` does not mark the end of the result set, and the API
    documentation MUST say so. For the account history, the mempool listing, and
    the events query that position is a stable cursor ([#66](#f-66)); for the
    walks keyed by position, the blocks, publications, and encrypted notes, it
    is the block or commitment-set position the next page starts after. Today
    the block walk and the account history return a bare list with no resume
    position, so a caller can infer the end only from a short or empty page.
    **[New]**

##### Node version

Which software the node runs, so a caller can tell which build answered it.

- **Cosmos**: `GetNodeInfo`, returning the version together with the commit it
  was built from, the build identity that tells two builds of one version apart.
- **Ethereum**: `web3_clientVersion`, the version a caller reports alongside a
  defect.

```cddl
lez_node.query_version_request = {}

lez_node.query_version_response = {
    version: tstr .size (1..64),
    build: tstr .size (1..128),
    ; the privacy-preserving circuit whose proofs the node verifies
    circuit_id: lez_node.hash,
} / {
    error: lez_node.error,
}
```

Returns the software the node is running, so a caller knows which build answered
it
([Appendix: Blockchain API and SDK Ecosystem, section 1.1](../appendix/blockchain-api-sdk-ecosystem.md#11-get-node-version-and-software-identity)).
Every surveyed chain reports this and LEZ reports none: `web3_clientVersion` on
Ethereum, `getVersion` on Solana, `getnetworkinfo` on Bitcoin and Zcash.

71. <a id="f-71"></a>The API MUST report the version of the node serving the
    call, together with enough build identity to tell two builds of the same
    version apart. An integrator that hits a defect can then say which build
    produced it, and one that knows a build is bad can route around it. Neither
    the FFI's `query_status` nor the node RPC's `checkHealth`, which the FFI
    does not export, reports a version
    ([Appendix: Logos API Surfaces, section 2](../appendix/logos-api-surfaces.md#2-lez-indexer-rpc)).
    **[New]**
72. <a id="f-72"></a>The same call MUST return the identifier of the
    privacy-preserving circuit whose proofs this node verifies, which a wallet
    compares with its own before it proves: a mismatch otherwise surfaces only
    when a transaction that took tens of seconds to prove is rejected. The
    sequencer service's `getProgramIds` returns that identifier today as its one
    entry
    ([`lez/sequencer/actors/rpc_server/src/actor/service.rs:275-283`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/actors/rpc_server/src/actor/service.rs#L275-L283)),
    and the wallet's health check compares it with its own
    ([`lez/wallet/src/cli/mod.rs:300-309`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/wallet/src/cli/mod.rs#L300-L309)).
    **[Ready, not exposed]**

##### Blocks and the chain tip

Reading a block by height or by hash, and where the chain ends
([Appendix: Blockchain API and SDK Ecosystem, section 1.5](../appendix/blockchain-api-sdk-ecosystem.md#15-get-a-block-by-height-or-hash)
and
[section 1.6](../appendix/blockchain-api-sdk-ecosystem.md#16-get-the-current-chain-tip)).

- **Ethereum**: `eth_getBlockByNumber` and `eth_getBlockByHash`, one block
  record reached by either key, as LEZ's node RPC already serves it with
  `getBlockById` and `getBlockByHash`.

```cddl
lez_node.query_block_request = {
    zone: lez_node.zone_id,
    block_id: lez_node.block_id,
}

lez_node.query_block_response = {
    ? block: lez_node.block,
} / {
    error: lez_node.error,
}

lez_node.block = {
    header: lez_node.block_header,
    transactions: [* lez_node.block_transaction],
    bedrock_status: lez_node.bedrock_status,
}

lez_node.block_header = {
    id: lez_node.block_id,
    prev_hash: lez_node.hash,
    hash: lez_node.hash,
    timestamp: lez_node.timestamp,
}

; `receipt` is omitted for the fee and clock transactions that close a block
lez_node.block_transaction = {
    transaction: lez_node.transaction,
    ? receipt: lez_node.receipt,
}
```

Returns the block at a given identifier: its header, its full transaction body,
and its bedrock status.

73. <a id="f-73"></a>The query MUST return the stored block for a known
    identifier and an omitted `block` for one the node does not hold, keeping
    the two distinct from a backend failure. **[Ready]**
74. <a id="f-74"></a>The returned header MUST carry the block identifier,
    previous block hash, own hash, and timestamp
    ([`lez/indexer/service/protocol/src/lib.rs:178-184`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/service/protocol/src/lib.rs#L178-L184)),
    and the body MUST carry every transaction in the block. **[Ready]**
75. <a id="f-75"></a>The returned body MUST carry each user transaction's
    receipt, so a consumer reading a block can tell a transaction that took
    effect from one that only paid its fee. The stored block, the node RPC, and
    the FFI block type already carry them
    ([`lez/indexer/service/protocol/src/lib.rs:207-252`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/service/protocol/src/lib.rs#L207-L252),
    [`lez/indexer/ffi/src/api/types/block.rs:10-45`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/ffi/src/api/types/block.rs#L10-L45)).
    Whether an action applied is **[Ready, not exposed]** and its gas and fee
    are **[Computed, not persisted]** (all carried in receipts on `dev` since
    `f99ba435f`, after `v0.4.0-rc3`).

```cddl
lez_node.query_block_by_hash_request = {
    zone: lez_node.zone_id,
    hash: lez_node.hash,
}

lez_node.query_block_by_hash_response = {
    ? block: lez_node.block,
} / {
    error: lez_node.error,
}
```

Returns the same block record, resolved by block hash rather than by height. The
store already holds the hash as a secondary index onto the height
([`lez/storage/src/indexer/read_once.rs:67-70`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/storage/src/indexer/read_once.rs#L67-L70)).

76. <a id="f-76"></a>The query MUST return the same record `query_block` returns
    for the corresponding height, and an omitted `block` for a hash no indexed
    block carries. **[Ready]**

```cddl
lez_node.query_last_block_request = {
    zone: lez_node.zone_id,
}

; `block_id` is omitted while the final chain is empty
lez_node.query_last_block_response = {
    ? block_id: lez_node.block_id,
} / {
    error: lez_node.error,
}
```

Returns the identifier of the node's last finalised block.

77. <a id="f-77"></a>The query MUST return the last finalised block identifier,
    and MUST report an empty chain as an outcome distinct from an error.
    **[Ready]**

```cddl
lez_node.query_chain_tip_request = {
    zone: lez_node.zone_id,
}

lez_node.query_chain_tip_response = {
    ? head: lez_node.tip,
    ? final: lez_node.tip,
} / {
    error: lez_node.error,
}

lez_node.tip = {
    block: lez_node.block_ref,
    timestamp: lez_node.timestamp,
}
```

Returns the tip as one record rather than as a height the caller must then
resolve.

78. <a id="f-78"></a>The API MUST expose the chain tip as a single call
    returning, for the head and for the final chain, the tip block's height
    together with its hash and timestamp, so learning about the tip does not
    cost a second call and a caller knows which block holds the position. Below
    the FFI, `getLastFinalizedBlockId` returns a height alone; the chain state
    keeps a tip as a height and hash
    ([`lez/chain_state/src/apply.rs:38-41`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/chain_state/src/apply.rs#L38-L41)),
    and the timestamp comes from a second read. **[New]**

##### Network identity

Which zones and which network the node follows
([Appendix: Blockchain API and SDK Ecosystem, section 1.3](../appendix/blockchain-api-sdk-ecosystem.md#13-identify-the-network-or-chain)).

- **Ethereum**: `eth_chainId`, added because a client could otherwise connect to
  the wrong network without knowing it (EIP-695), the case the network identity
  read guards against.
- **CAIP-2**: the `bip122` and `solana` namespaces take a truncated genesis hash
  as a chain's reference, as the LEZ chain identifier is a truncated hash.

```cddl
lez_node.query_network_identity_request = {}

lez_node.query_network_identity_response = {
    ; the Logos Blockchain (Bedrock) chain identifier from its genesis
    ; inscription
    ? bedrock_chain_id: tstr .size (1..255),
    zones: [* lez_node.followed_zone],
} / {
    error: lez_node.error,
}

lez_node.followed_zone = {
    ; the Logos Blockchain (Bedrock) channel identifier
    zone: lez_node.zone_id,
    ; the chain identifier as per CAIP-2 (Chain identifiers and CAIP)
    ? chain_id: lez_node.chain_id,
}
```

Returns what the node is following: which Logos Blockchain chain, and which
zones settling to it, each with its chain identifier as per CAIP-2.

79. <a id="f-79"></a>The call MUST return the identifier of every zone the node
    follows ([#109](#f-109)), so an application can confirm the zone it uses is
    among them. The node's channel configuration already holds the one zone it
    follows today
    ([`lez/indexer/core/src/config.rs:37`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/core/src/config.rs#L37)).
    **[Ready, not exposed]**; the list is **[New]**.
80. <a id="f-80"></a>The same call MUST return the chain identifier of the Logos
    Blockchain the zones settle to. A zone identifier alone does not distinguish
    the same zone running against different L1 networks, which is the case an
    integrator connecting to the wrong network hits first, and the two are
    answered together so a caller cannot check one and assume the other.
    **[New]**
81. <a id="f-81"></a>The chain identifier MUST be the one inscribed in the L1
    genesis block as a Cryptarchia parameter, a bounded UTF-8 string such as
    `logos-chain-1`, and not a value the node is configured with independently:
    a configured string would agree with whatever an operator typed rather than
    with the chain the node is settling to. The Logos Blockchain node serves it,
    read off the genesis inscription, at `GET /chain/id` (`logos-blockchain`
    [`nodes/api-common/src/paths.rs:11`](https://github.com/logos-blockchain/logos-blockchain/blob/a159f8c155df68d7e2f045a418ae737de246354e/nodes/api-common/src/paths.rs#L11)),
    and the node MUST serve the value its L1 node reports. The node already
    holds a client for its L1 node
    ([`lez/indexer/core/src/lib.rs:112-115`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/core/src/lib.rs#L112-L115)).
    **[New]**
82. <a id="f-82"></a>Where the chain identifier cannot be obtained, because the
    L1 node is unreachable, the call MUST omit `bedrock_chain_id` and `chain_id`
    rather than return a placeholder, `chain_id` for every zone, and MUST omit
    them in no other case, so a caller reads their absence as an unreachable L1.
    **[New]**
83. <a id="f-83"></a>The call MUST also return, for each zone, `chain_id`, the
    chain identifier as per CAIP-2, derived from the L1 chain identifier of
    [#81](#f-81) and the zone identifier of [#79](#f-79) as
    [Chain identifiers and CAIP](#chain-identifiers-and-caip) defines it, so a
    wallet that names chains in CAIP-2 form has a reference for this chain that
    commits to both. It MUST be absent exactly when the L1 chain identifier is
    ([#82](#f-82)). **[New]**

##### Chain parameters

The largest transaction a block accepts, which a caller needs before it builds
and proves a transaction.

- **Cosmos**: CometBFT's `/consensus_params` returns the block's `max_bytes`, a
  limit governance can change, at a height the caller names, as this read
  returns the limit with the block it was read at.

```cddl
lez_node.query_chain_parameters_request = {
    zone: lez_node.zone_id,
    ? bedrock_status: lez_node.bedrock_status,
}

lez_node.query_chain_parameters_response = {
    max_transaction_bytes: uint64,
    block: lez_node.block_ref,
} / {
    error: lez_node.error,
}
```

Returns the largest transaction a block accepts, with the block it was read at.

84. <a id="f-84"></a>The API MUST return the largest transaction a block
    accepts, at the requested Bedrock status ([#93](#f-93)): the channel's
    maximum block size, which the committee votes
    ([`lez/programs/sequencer_stake/core/src/lib.rs:238-252`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/programs/sequencer_stake/core/src/lib.rs#L238-L252)),
    less the block's own overhead, as the sequencer computes it
    ([`lez/sequencer/core/src/lib.rs:2488-2493`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/core/src/lib.rs#L2488-L2493)).
    A wallet that learns a transaction is too large only on submitting it has
    already spent tens of seconds proving it. The value changes by committee
    vote, so it MUST be reported with the block it was read at. The fee market's
    values, such as the proof's verification gas and charged length and the
    smallest refunded surplus, are protocol constants that change only with a
    protocol version
    ([`lez/programs/fee/core/src/market.rs:1-4`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/programs/fee/core/src/market.rs#L1-L4))
    and are not served. **[Ready, not exposed]**

##### Fee state

The fee market a transaction is priced against.

- **Ethereum**: the EIP-1559 base fee, which one block can move by at most an
  eighth, the rule LEZ's fee market follows and the band of the next block's
  base fees reports.

```cddl
lez_node.query_fee_state_request = {
    zone: lez_node.zone_id,
    ? bedrock_status: lez_node.bedrock_status,
}

lez_node.query_fee_state_response = {
    base_fees: lez_node.gas_prices,
    next_block_lowest: lez_node.gas_prices,
    next_block_highest: lez_node.gas_prices,
    gas_caps: lez_node.gas,
    block: lez_node.block_ref,
} / {
    error: lez_node.error,
}

lez_node.gas_prices = {
    execution: lez_node.amount,
    storage: lez_node.amount,
}
```

Returns the fee market a transaction is priced against: the base fees at a
stated block, the band the next block's may move within, and the per-block gas
caps
([Appendix: Blockchain API and SDK Ecosystem, section 1.17](../appendix/blockchain-api-sdk-ecosystem.md#117-estimate-the-fee-or-fee-rate)).

85. <a id="f-85"></a>The API MUST expose the execution and storage base fees,
    the block height they were read at, and the per-block execution and storage
    gas caps, from the fee state the chain state holds
    ([`lez/chain_state/src/apply.rs:335-344`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/chain_state/src/apply.rs#L335-L344)).
    The wallet prices every fee declaration and every in-proof reserve against
    these values, read today from the sequencer service's `getFeeState`
    ([`lez/sequencer/service/rpc/src/lib.rs:57-58`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/service/rpc/src/lib.rs#L57-L58)),
    and the node FFI serves none of them. **[Ready, not exposed]**
86. <a id="f-86"></a>The same call MUST return the lowest and highest base fees
    the next block can open at, in each dimension, as `getFeeState` does, so a
    caller sets a cap on the fee from the band rather than from a guess. The
    band follows from the fee state and the fee market's constants
    ([`lez/sequencer/core/src/fees.rs:89-123`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/core/src/fees.rs#L89-L123)).
    The API documentation MUST state that the band bounds the next block and is
    not an estimate for a given transaction. **[Ready, not exposed]**

The fee state is read at the Bedrock status the caller chooses ([#93](#f-93)),
and a wallet pricing a transaction reads it at the head, as the sequencer
service quotes it today. A base fee can move by up to an eighth between blocks
([`lez/programs/fee/core/src/market.rs:16`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/programs/fee/core/src/market.rs#L16)),
so a band read on the final chain, which on testnet trails the head by about an
hour, bounds only the block after the final tip, and the API says so.

No tip history is required. A sequencer takes transactions from its mempool in
arrival order
([`lez/mempool/src/lib.rs:40-58`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/mempool/src/lib.rs#L40-L58),
[`lez/sequencer/core/src/lib.rs:1591`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/core/src/lib.rs#L1591)),
so at the commit read the tip, paid to the block's producer whichever way a
transaction pays, does not buy earlier inclusion. Each receipt records the tip a
transaction paid ([#75](#f-75)). For a proof-committed fee that figure includes
any surplus kept rather than refunded, so it can exceed the tip the sender
chose, which the transaction body carries. Soft [#4](#soft-4) covers the case
where inclusion comes to depend on the tip.

##### Retention

How far back the node can answer
([Appendix: Blockchain API and SDK Ecosystem, section 1.2](../appendix/blockchain-api-sdk-ecosystem.md#12-health-and-sync-status-check)).

- **Bitcoin**: `getblockchaininfo` reports `pruneheight`, the floor the
  retention read reports.
- **Cosmos**: `earliest_block_height`, likewise.

```cddl
lez_node.query_retention_floor_request = {
    zone: lez_node.zone_id,
}

; `scopes` lists any data kept further back than the two floors
lez_node.query_retention_floor_response = {
    account_state: lez_node.block_id,
    transactions: lez_node.block_id,
    scopes: [* lez_node.retention_scope],
} / {
    error: lez_node.error,
}

lez_node.retention_scope = {
    scope: tstr .size (1..64),
    floor: lez_node.block_id,
}
```

Returns the earliest block the node can still answer for, separately for account
state pinned to a block and for transaction retrieval.

87. <a id="f-87"></a>The API MUST expose the node's retention floor: the
    earliest block for which account state can be read at a pinned block
    identifier, and the earliest block for which a transaction can be retrieved.
    A deployment that retains everything reports genesis and one bounded by
    Reliability [#7](#rel-7) reports a moving value, and a caller learns which
    by asking rather than by discovering it through a failed read. Where a
    deployment keeps some data further back than the rest, as Soft [#3](#soft-3)
    allows, the call MUST report retention per scope rather than one floor that
    is wrong for part of the data. **[New]**
88. <a id="f-88"></a>A read for data below the retention floor MUST be answered
    as such, distinctly from a read for data that never existed. Asking for a
    block the node discarded and asking for one the chain never held are
    different questions with different answers: the first is retried against an
    archival source and the second is not. A caller learns which without a
    second call to the retention floor, which may itself have moved between the
    two. **[New]**

##### The node on the peer-to-peer network

What a caller can learn about the node's place in the LEZ peer-to-peer network.
The protocol between nodes is not part of this API
([Out of Scope](#out-of-scope)), but a node's connectivity is: a node with no
peers relays nothing and observes no mempool transaction.

- **Ethereum**: `net_peerCount` for any caller, while Geth keeps `admin_peers`
  and `admin_nodeInfo` for the operator, the split between the peer count in the
  user category and the peer list, with the node's own identity, in the
  operations category.

```cddl
lez_node.query_peer_count_request = {}

lez_node.query_peer_count_response = {
    inbound: uint32,
    outbound: uint32,
    sequencers: uint32,
} / {
    error: lez_node.error,
}
```

Returns how many LEZ peers the node is connected to.

89. <a id="f-89"></a>The API MUST report how many LEZ peers the node is
    connected to, inbound and outbound, and how many of them are in sequencer
    mode where a peer makes that known, so a caller can tell a node that can
    relay and observe from one that cannot. It is in the user category. The
    sequencer's gossip actor already tracks the peers it is connected to
    ([`lez/sequencer/actors/gossip/src/actor.rs:82-86`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/actors/gossip/src/actor.rs#L82-L86)).
    **[New]**

```cddl
lez_node.query_peers_request = {}

lez_node.query_peers_response = {
    peer_id: tstr .size (1..128),
    listen_addresses: [* tstr .size (1..256)],
    peers: [* lez_node.peer],
} / {
    error: lez_node.error,
}

lez_node.peer = {
    peer_id: tstr .size (1..128),
    address: tstr .size (1..256),
    direction: "inbound" / "outbound",
    connected_at: lez_node.timestamp,
    ? sequencer: bool,
}
```

Returns the node's own peer identity and listening addresses, and each connected
peer.

90. <a id="f-90"></a>The API MUST return the node's peer identifier and
    listening addresses, and, for each connected peer, its identifier, address,
    direction, the time it connected, and, where known, whether it is in
    sequencer mode. A peer's address is another operator's network identity, so
    the function is in the operations category ([#104](#f-104)), as Geth keeps
    `admin_peers` off its public endpoints. **[New]**

##### Operating the node

What an operator watches to keep a node healthy and to answer a user who reports
a failed call
([Appendix: Blockchain API and SDK Ecosystem, section 2.4](../appendix/blockchain-api-sdk-ecosystem.md#24-per-call-logging-and-metrics)).

- **Geth**: request, success, and failure counts and serving-time histograms per
  method; each served call logged at debug level with its request identifier.
- **Bitcoin**: with `-debug=rpc`, each call logged with its method, the
  authenticated user, and its request identifier.

```cddl
lez_node.query_metrics_request = {}

lez_node.query_metrics_response = {
    methods: [* lez_node.method_metrics],
    open_subscriptions: uint64,
} / {
    error: lez_node.error,
}

lez_node.method_metrics = {
    method: tstr .size (1..128),
    calls: uint64,
    succeeded: uint64,
    failed: [* lez_node.failure_tally],
    serving_time: lez_node.histogram,
}

lez_node.failure_tally = {
    code: lez_node.error_code,
    calls: uint64,
}

; `buckets` holds one tally per bound, and one above the last
lez_node.histogram = {
    bounds_us: [* uint64],
    buckets: [* uint64],
}
```

Returns the node's call metrics, per method.

91. <a id="f-91"></a>The API MUST report, for each function of the user
    category, how many calls it served, how many succeeded and failed by outcome
    ([#95](#f-95), [#97](#f-97)), and the distribution of their serving times,
    together with the number of open subscriptions, as Geth reports per method.
    It is in the operations category ([#104](#f-104)). The node MUST NOT keep
    figures per caller: who called what is in the audit records the Logos Core
    draft specification defines. **[New]**
92. <a id="f-92"></a>The node MUST log each call, when an operator setting
    ([#103](#f-103)) turns it on, with its method, its outcome, its serving
    time, the caller identity Logos Core attached to it, and the identifier
    Logos Core gives the call, so an operator can find a call a user reports. It
    MUST be off by default (Privacy [#6](#priv-6)), the operator chooses whether
    caller identities are recorded, and the documentation MUST state what each
    setting records. Bitcoin Core's `-debug=rpc` is the precedent. **[New]**

##### Sequencer mode

**TODO.** Sequencer mode is in scope
([Assumption A2](#a2-a-sequencer-is-a-lez-node-in-sequencer-mode)). The reads
and actions specific to running a sequencer, such as its committee, approvals,
slashing, the channel parameter votes, and cross-zone dead letters, are to be
specified here. The sequencer service serves some of them today, such as
`getSequencerStatus`, `getChannelId`, and `getCrossZoneDeadLetters`
([Appendix: Logos API Surfaces](../appendix/logos-api-surfaces.md)).

##### Surface-wide obligations

These bind every function above rather than adding one
([Appendix: Blockchain API and SDK Ecosystem, section 1.34](../appendix/blockchain-api-sdk-ecosystem.md#134-structured-errors-and-a-code-taxonomy)).

- **Ethereum**: EIP-1898's rule that two failures a caller recovers from
  differently must not share a code.
- **Solana**: signature verification failure moved out of the transport error
  channel and into the result body, keeping an execution outcome apart from a
  transport failure, as an expected failure here is a contract response rather
  than a `logos.error_code`.
- **XRPL**: named string error codes, such as `tooBusy`, rather than numeric
  ones, as `lez_node.error_code` is a string.

The module parity requirement has no ecosystem analogue, because no surveyed
chain interposes a plugin layer between its API and its consumers.

Every function defined above is further bound by the following.

93. <a id="f-93"></a>Every read of chain state MUST take a Bedrock status,
    `pending` or `finalized`, and answer at it: at `pending` against the head,
    at `finalized` against the final chain. A caller that omits the status reads
    at `pending`, as the sequencer service answers today
    ([`lez/sequencer/actors/executor/src/actor.rs:542-553`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/actors/executor/src/actor.rs#L542-L553),
    [`lez/sequencer/core/src/lib.rs:1956`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/core/src/lib.rs#L1956)).
    Each answer to such a read MUST name the block, with its hash, it was served
    at, because an answer at the head can be overtaken when the head is
    replaced. A read at a status where the node holds no block yet, as before it
    has read the genesis block, or at `finalized` until the first block's
    inscription is final, MUST fail with an error of its own, which the caller
    retries later, rather than answer from the state the node starts from before
    any block
    ([`lez/testnet_initial_state/src/lib.rs:224-243`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/testnet_initial_state/src/lib.rs#L224-L243)).
    Today such a read answers from that state, so an account it does not hold
    reads as absent, as an account that does not exist does
    ([`lez/indexer/core/src/block_store.rs:36-62`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/core/src/block_store.rs#L36-L62),
    [`lez/indexer/service/src/service.rs:125-136`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/service/src/service.rs#L125-L136)).
    **Open question:** does anything rely on reading before the first block,
    such as a wallet, a tool, or a test reading the seeded accounts as soon as
    the node starts? The LEZ maintainers are asked to confirm that failing these
    reads breaks nothing. The lookups by transaction hash and by block, and the
    walks of publications, encrypted notes, events and an account's history
    (`query_transaction`, `query_transaction_receipt`, `query_block`,
    `query_block_by_hash`, `query_publications`, `query_private_notes`,
    `query_events`, and `query_transactions_by_account`), take no status: they
    answer against the head, and whether what they return is final is read from
    the transaction status ([#40](#f-40)) or the block's own `bedrock_status`.
    The two values are LEZ's `BedrockStatus`
    ([`lez/common/src/block.rs:118-122`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/common/src/block.rs#L118-L122)).
    `BedrockStatus` also declares `Safe`, which the API omits
    ([open question](#open-safe-status)). The selector is new: no read takes a
    status today. The node's reads answer at the final chain only ([#40](#f-40))
    and the sequencer's at its own head, so a caller chooses between the two by
    choosing the service it calls
    ([`lez/indexer/service/rpc/src/lib.rs:63-91`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/service/rpc/src/lib.rs#L63-L91),
    [`lez/sequencer/service/rpc/src/lib.rs:82-110`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/service/rpc/src/lib.rs#L82-L110)).
    **[New]**

<a id="open-safe-status"></a>**Open question: a `safe` status.** `BedrockStatus`
declares `Safe`, but LEZ never assigns it: a block is created `Pending`, and is
only ever set to `Finalized` or reset to `Pending`
([`lez/common/src/block.rs:203`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/common/src/block.rs#L203),
[`lez/sequencer/actors/storage/src/actor.rs:272-306`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/actors/storage/src/actor.rs#L272-L306),
[`:1638`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/actors/storage/src/actor.rs#L1638),
[`lez/indexer/core/src/block_store.rs:362`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/core/src/block_store.rs#L362)).
Bedrock reports no block between its tip and its last immutable one
(`logos-blockchain`
[`c-bindings/src/api/cryptarchia.rs:63-70`](https://github.com/logos-blockchain/logos-blockchain/blob/a159f8c155df68d7e2f045a418ae737de246354e/c-bindings/src/api/cryptarchia.rs#L63-L70)),
so this RFP offers `pending` and `finalized` only. Finality trails the head by
about an hour on testnet
([Assumption A7](#a7-lez-blocks-are-not-propagated-over-the-lez-p2p-protocol)),
and a level between the two would let a deposit tracker or an explorer act on a
block unlikely to be replaced well before it is final. Ethereum and most of the
surveyed rollups offer one
([Appendix: Blockchain API and SDK Ecosystem, section 1.29](../appendix/blockchain-api-sdk-ecosystem.md#129-read-historical-state-at-a-past-version)):

- **Ethereum**: the `safe` block tag, "The most recent block that is safe from
  re-orgs under honest majority and certain synchronicity assumptions".
- **OP Stack**: `safe_l2`, the L2 head derived from data the L1 holds, ahead of
  `finalized_l2`, derived from finalised L1 data only.
- **Arbitrum**: `safe`, a block whose batch has reached the parent chain's
  `safe` block.
- **zkSync Era**: `safe`, an alias of its `precommitted` stage, documented in
  source as "Real chances of revert are very low".
- **Polygon zkEVM**: a `safe` tag between `latest` and `finalized`.
- **Solana**: the `confirmed` commitment, between `processed` and `finalized`.

Should support for `Safe` be added, and by what rule? One needs Bedrock to
report a block deeper than its tip but short of immutable, or LEZ to define a
depth of its own. Added later, it is a new value of `lez_node.bedrock_status`
that callers built before it will have to tolerate.

**The module contract**

What a caller generates its client from, and what Logos Core peering checks both
sides agree on.

94. <a id="f-94"></a>Every function above MUST be served by the node module
    under its contract with the semantics defined here, including the not-found
    and error distinction required by Functionality [#95](#f-95). The module
    that wraps the FFI today carries eight of its queries, omitting
    `query_events`, and at `dev`, where the FFI has ten,
    `query_transaction_receipt` as well. **[New]**
95. <a id="f-95"></a>The API MUST signal not-found, invalid-argument, and
    backend failure as three distinguishable outcomes on every query: an omitted
    record or a `not_found` result, an invalid-argument error, and a
    backend-failure error. The module currently flattens not-found and failure
    into an empty string
    ([Appendix: Logos API Surfaces, section 1](../appendix/logos-api-surfaces.md#1-lez-indexer-ffi)).
    **[New]**
96. <a id="f-96"></a>Errors MUST be machine-readable and stable: a caller
    branches on a value rather than on message text, and that value MUST NOT
    change meaning between releases. Which values exist is for the
    implementation to decide; two failures a caller would recover from
    differently MUST NOT arrive as the same value. The node RPC returns the
    stock JSON-RPC `InternalError` code with free text for most failures, typing
    only an invalid event range, and the FFI's status type has five values, so
    most failures look alike
    ([Appendix: Blockchain API and SDK Ecosystem, section 1.34](../appendix/blockchain-api-sdk-ecosystem.md#134-structured-errors-and-a-code-taxonomy)).
    **[New]**
97. <a id="f-97"></a>The distinctions a caller acts on MUST include, at minimum:
    a request that was malformed, which the caller fixes; a request for data
    below the retention floor, which the caller sends elsewhere; a request the
    node could not serve because it is stalled or lagging, which the caller
    retries; and a backend failure, which the caller retries with backoff. A
    transient failure MUST be distinguishable from a permanent one without
    parsing text. **[New]**

##### Starting and configuring the node

<a id="open-start-and-configure"></a>**Open question: how a module is started
and configured.** The Logos Core specification draft sets one pattern for every
module, which Logos Core does not yet implement: the runtime owns a module's
configuration and delivers it at initialisation, as a value checked against the
configuration schema the module declares and never as a file path
([`spec-module-configuration.md:223-226`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-configuration.md#L223-L226)),
and configuration does not start or stop a module
([`:57`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-configuration.md#L57)).
Under it, the node's settings would be module configuration the runtime holds
rather than arguments to `start_node`. What follows is this RFP's proposal for
today's Logos Core, drawn from the delivery and storage modules
([Settings from the runtime](#dep-settings-from-the-runtime)). Once Logos Core
implements the pattern, the node module follows it in place of the functions and
requirements below, and the design decision log (Supportability [#11](#sup-11))
records how they map onto it.

How the node gets its settings, and how it is started and stopped. A node on the
surveyed chains reads a configuration file and command-line flags when its
process starts, and its RPC serves a node already running, so none of them
offers a precedent. In Logos Core the runtime loads the module, which can run in
its caller's runtime, sandboxed, or on another machine reached through peering,
and the settings reach the node through its API. Two Logos modules do this
today:

- **Delivery module**: `createNode` takes a JSON object whose `preset` names the
  network, `logos.test` or `logos.dev`, and whose override objects change
  individual settings; `start` then starts the node
  ([`src/delivery_module_plugin.h:65-142`](https://github.com/logos-co/logos-delivery-module/blob/3653ba95f532992f1eff1162b27eaa44d8f06151/src/delivery_module_plugin.h#L65-L142)).
  Its data goes under the per-instance directory Logos Core gives the module
  unless the configuration names another
  ([`src/delivery_module_plugin.cpp:626-628`](https://github.com/logos-co/logos-delivery-module/blob/3653ba95f532992f1eff1162b27eaa44d8f06151/src/delivery_module_plugin.cpp#L626-L628)),
  and `getAvailableConfigs` lists the settings `createNode` accepts
  ([`src/delivery_module_plugin.h:316-318`](https://github.com/logos-co/logos-delivery-module/blob/3653ba95f532992f1eff1162b27eaa44d8f06151/src/delivery_module_plugin.h#L316-L318)).
  `createNode` runs once per module instance
  ([`src/delivery_module_plugin.h:36-37`](https://github.com/logos-co/logos-delivery-module/blob/3653ba95f532992f1eff1162b27eaa44d8f06151/src/delivery_module_plugin.h#L36-L37)),
  so the first caller to create the node chooses the network for every caller
  after it.
- **Storage module**: `init` takes a JSON object overriding its defaults, whose
  `network` names the network the node joins, and `start` then starts the node.
  `init` saves the configuration it was given and `loadConfigOrDefault` returns
  it, or the defaults when none was saved
  ([`src/storage_module_plugin.h:27-116`](https://github.com/logos-co/logos-storage-module/blob/cc38c91c2cf80db32b9667ca272be40485a070ca/src/storage_module_plugin.h#L27-L116)).
  `nodeConfig` returns the configuration the node runs with, its network
  expanded into the settings it stands for
  ([`:178-185`](https://github.com/logos-co/logos-storage-module/blob/cc38c91c2cf80db32b9667ca272be40485a070ca/src/storage_module_plugin.h#L178-L185)),
  and restarting with other settings takes `destroy`, `init`, and `start`
  ([`:117-129`](https://github.com/logos-co/logos-storage-module/blob/cc38c91c2cf80db32b9667ca272be40485a070ca/src/storage_module_plugin.h#L117-L129)).

```cddl
lez_node.start_node_request = {
    ? network: lez_node.network_name,
    ? settings: lez_node.node_settings,
}

lez_node.start_node_response = {
    result: "started" / "already_running",
    network: lez_node.network_name,
    settings: lez_node.node_settings,
} / {
    error: lez_node.error,
}

; a network the node ships settings for, as the sequencer service ships
; `local`, `devnet`, and `testnet` (lez/sequencer/service/networks/)
lez_node.network_name = tstr .size (1..64)

; the node's settings, each optional in a request and every one present in a
; response; these are the settings this RFP itself requires, and the contract
; lists the full set (#103)
lez_node.node_settings = {
    ; present in sequencer mode: the zone the node sequences, which it follows
    ? sequencer_zone: lez_node.zone_id,
    ? storage_dir: tstr .size (1..4096),
    ? mempool_max_size: uint64,
    ? mempool_expiry_seconds: uint64,
    ? start_on_load: bool,
    ? call_logging: bool,
    ? log_caller_identity: bool,
    ? max_history_bytes: uint64,
    ? max_calls_in_flight: uint64,
    ? event_filter: lez_node.event_filter_setting,
}

; what the event query and subscription cover (#13), as the node's
; `EventFilterConfig` takes it (lez/indexer/core/src/config.rs): every event,
; or those of the listed programs, each with all its selectors when
; `selectors` is absent; the default lists no program and covers no event;
; a transaction read carries its events whatever the filter (#9)
lez_node.event_filter_setting = "archival" / {
    sources: [* lez_node.event_source],
}

lez_node.event_source = {
    program_id: lez_node.account_id,
    ? selectors: [* lez_node.selector],
}
```

Starts the node with the settings it resolves from the request.

```cddl
lez_node.stop_node_request = {}

lez_node.stop_node_response = {
    result: "stopped" / "not_running",
} / {
    error: lez_node.error,
}
```

Stops the node.

```cddl
lez_node.query_settings_request = {}

lez_node.query_settings_response = {
    running: bool,
    network: lez_node.network_name,
    settings: lez_node.node_settings,
} / {
    error: lez_node.error,
}
```

Returns the settings the node runs with, or those its next start would use.

098. <a id="f-98"></a>`start_node` MUST start the node when called with no
     arguments, with the settings it last started with or, on its first start,
     the defaults. A caller MAY name a network, whose shipped settings replace
     the defaults, and MAY pass individual settings, each replacing the value of
     that setting alone; a setting the caller does not pass keeps the value it
     would otherwise have. The node MUST save the settings it starts with, and
     `start_node` MUST return them. Logos Core passes a module no settings when
     it loads it ([Platform Dependencies](#-platform-dependencies)), so a node
     it loads starts this way. The module wrapping the FFI starts the node from
     a configuration file path and a storage directory, as `start_indexer` does
     ([`lez/indexer/ffi/src/api/lifecycle.rs:33-40`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/ffi/src/api/lifecycle.rs#L33-L40)),
     with no default for either, so a node cannot start without a caller that
     knows both paths on the machine the node runs on. **[New]**
099. <a id="f-99"></a>The node's storage MUST default to the per-instance
     persistence directory Logos Core gives the module
     ([`docs/spec.md:175-184`](https://github.com/logos-co/logos-liblogos/blob/af19e519c9b579a1dab86e8dc3960925fc28b526/docs/spec.md#L175-L184)),
     as the delivery module's data does, so two instances of the module never
     share a store and a caller need not know a path on the machine the module
     runs on. **[New]**
100. <a id="f-100"></a>The node MUST ship the settings of each LEZ network it
     supports, testnet 0.4 among them, under a documented name, and the
     documentation MUST state which network is the default. A network name the
     node does not ship MUST be refused with an error of its own. The sequencer
     service ships `local`, `devnet`, and `testnet` settings today
     ([`lez/sequencer/service/networks/`](https://github.com/logos-blockchain/logos-execution-zone/tree/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/service/networks))
     **[Ready, not exposed]**; the node has none **[New]**.
101. <a id="f-101"></a>Settings take effect when the node starts. A `start_node`
     call on a running node that names no network and passes no settings MUST
     report `already_running`. One that names a network or passes settings
     differing from those in force MUST fail with an error of its own and MUST
     NOT change the node, so no caller believes the node is on a network it is
     not on. Changing a setting MUST take stopping the node and starting it with
     the new value. **[New]**
102. <a id="f-102"></a>`query_settings` MUST return the network and every
     setting in force, each with the value it resolved to, or, while the node is
     stopped, those its next start without arguments would use, as the storage
     module's `nodeConfig` returns its configuration with its network expanded.
     **[New]**
103. <a id="f-103"></a>The operator settings this RFP requires, sequencer mode
     and the zone the node sequences
     ([Assumption A2](#a2-a-sequencer-is-a-lez-node-in-sequencer-mode)), the
     mempool bounds ([#52](#f-52)), call logging and whether it records caller
     identities ([#92](#f-92)), the ceiling on retained history (Reliability
     [#7](#rel-7)), the bound on calls in flight ([#108](#f-108)), and starting
     on load, and what the event query covers ([#13](#f-13)), MUST be settings
     of `start_node`. Every setting the node's configuration file
     ([`lez/indexer/core/src/config.rs:33-73`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/core/src/config.rs#L33-L73))
     and the sequencer's
     ([`lez/sequencer/core/src/config.rs:66-109`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/core/src/config.rs#L66-L109))
     take today MUST be a setting of `start_node` or be documented as dropped.
     The documentation MUST list every setting with its type, its unit, its
     default, and the value each shipped network gives it. **[New]**

##### Access control and concurrent callers

Who may call which function, and what holds when several wallets call the same
node. This subsection is worded as per the Logos Core specification draft at
logos-lips `6cac8335` (branch `draft/logos-core-module-specs`), under which the
runtime decides every call: it denies an operation no authority policy allows
([`spec-module-runtime.md:1598`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-runtime.md#L1598)),
and checks a method against the caller's grant before any provider code runs
([`spec-module-runtime.md:815-816`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-runtime.md#L815-L816),
[`spec-module-runtime.md:1641`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-runtime.md#L1641)).
Where today's Logos Core falls short of that, the requirement says so.

- **Ethereum**: Geth groups methods into namespaces and exposes them per
  transport. Local IPC serves every namespace, and HTTP serves `eth`, `net`, and
  `web3` unless `--http.api` names others, so `admin`, `debug`, and `txpool`
  stay off a default HTTP endpoint.
- **Solana**: the validator's administrative calls, `exit` among them, are
  served over a local IPC socket in the ledger directory and not on the public
  JSON-RPC port.
- **Bitcoin**: `-rpcauth` defines several users and `-rpcwhitelist` restricts
  each to a list of methods, which is the closest precedent to a per method
  grant.

104. <a id="f-104"></a>Every function this RFP defines MUST belong to exactly
     one of the three categories of [Function categories](#function-categories),
     and the documentation MUST state which. The user category holds every
     function defined under the headings above but `query_peers`,
     `query_metrics`, and those of
     [Starting and configuring the node](#starting-and-configuring-the-node).
     The operations category holds `query_peers` ([#90](#f-90)),
     `query_settings` ([#102](#f-102)), and any function the module exposes that
     reports how the node runs in more detail than its status does, such as
     `query_metrics` ([#91](#f-91)). The administrative category holds
     `start_node`, `stop_node`, `follow_zone`, `unfollow_zone`, and any other
     function the module exposes that changes how the node runs. The operations
     and the administrative functions SHOULD each be exposed as an interface
     contract of their own, in a document the module schema names in
     `_implements`
     ([`spec-module-interface.md:160-179`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-interface.md#L160-L179)),
     so a deployer grants a category as a whole, as the specification requires
     of a separately visible subset of a contract
     ([`spec-module-capability-authority.md:271`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-capability-authority.md#L271)).
     A function added to the surface later MUST be assigned to a category when
     it is added. **[New]**
105. <a id="f-105"></a>Each function MUST be a distinct method of the module's
     contract, so a provider access grant naming it admits a consumer to it and
     to no other
     ([`spec-module-capability-authority.md:236-240`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-capability-authority.md#L236-L240),
     [`spec-module-runtime.md:1641`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-runtime.md#L1641)).
     The documentation MUST list the functions of each category for a deployer
     to grant. Until Logos Core enforces method grants
     ([logos-liblogos#232](https://github.com/logos-co/logos-liblogos/pull/232),
     [logos-capability-module#37](https://github.com/logos-co/logos-capability-module/pull/37)),
     a grant naming one of the module's functions MUST be enforceable against
     the module rather than refused as unenforceable. **[New]**
106. <a id="f-106"></a>An operations or administrative function MUST be
     reachable only by a consumer a grant admits to it, as the Logos Core
     runtime enforces: it denies what no policy allows and checks the method
     against the consumer's grant before the module runs
     ([`spec-module-runtime.md:1598`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-runtime.md#L1598),
     [`:815-816`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-runtime.md#L815-L816)).
     The module MUST NOT treat a caller identity as authorisation, and MUST NOT
     carry grants in its settings, since the specification leaves authorisation
     to the runtime and its capability authority
     ([`spec-module-capability-authority.md:408-420`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-capability-authority.md#L408-L420))
     and forbids grants in module configuration
     ([`spec-module-configuration.md:58`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-configuration.md#L58)).
     The node MUST NOT offer a mode that admits callers to these functions by
     where they run instead. The documentation MUST state the grants each
     category needs. **[New]**
107. <a id="f-107"></a>A call Logos Core refuses arrives as `NOT_AUTHORISED` and
     never reaches the module
     ([`spec-module-runtime.md:815-816`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-runtime.md#L815-L816)),
     so it has no effect on the node, and the documentation MUST state that a
     caller does not retry it. **[New]**
108. <a id="f-108"></a>Calls from different callers MUST be served concurrently,
     up to a bound on calls in flight set by an operator setting
     ([#103](#f-103)) with a documented default, and a slow call from one caller
     MUST NOT delay another's before that bound is reached. The specification
     lets a module's functions be called concurrently and leaves the module to
     synchronise its own state
     ([`spec-module-interface.md:1900-1905`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-interface.md#L1900-L1905));
     today's Logos Core dispatches one call at a time unless the module sets
     otherwise (`logos-module-builder`
     [`docs/configuration.md`](https://github.com/logos-co/logos-module-builder/blob/c1572d8fab858151e2547c752a856dc96215c290/docs/configuration.md),
     `concurrency`), and the module wrapping the FFI sets nothing, so it serves
     one call at a time today. A cursor issued to one caller MUST NOT be
     advanced or invalidated by another caller's calls. **[New]**

##### Following zones

Adding a zone to those the node follows, and removing one, while it runs
([Assumption A10](#a10-a-lez-node-follows-the-zones-it-is-asked-to-follow)).

- **Polkadot**: the smoldot light client follows several chains at once, each
  added with `addChain` and removed with `remove`, which ends that chain's
  requests and subscriptions while the others go on, as unfollowing a zone ends
  its subscriptions here.
- **Avalanche**: a node serves several chains, each tracked subnet named by
  `track-subnets` and each chain's API reached under its own identifier, and
  `info.isBootstrapped` takes the chain it reports on, as a zone's status here
  is read per zone.

```cddl
lez_node.follow_zone_request = {
    zone: lez_node.zone_id,
}

lez_node.follow_zone_response = {
    result: "following" / "already_following",
} / {
    error: lez_node.error,
}

lez_node.unfollow_zone_request = {
    zone: lez_node.zone_id,
    ? delete_store: bool,
}

lez_node.unfollow_zone_response = {
    result: "unfollowed" / "not_following",
} / {
    error: lez_node.error,
}
```

Starts following a zone, and stops following one, optionally deleting its store.

109. <a id="f-109"></a>The API MUST let a caller add a zone to those the node
     follows (`follow_zone`) and remove one (`unfollow_zone`) while the node
     runs, without restarting it and without interrupting the other zones it
     follows. Following a zone already followed MUST report `already_following`,
     and unfollowing one not followed `not_following`, each changing nothing.
     The node follows the one channel its configuration names today
     ([`lez/indexer/core/src/config.rs:37`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/core/src/config.rs#L37)).
     **[New]**
110. <a id="f-110"></a>The node MUST read a zone it starts following from the
     zone's first block, and the zone's status ([#44](#f-44)) MUST report it
     syncing until it reaches the head; meanwhile a read naming the zone MUST be
     answered as the lagging case ([#97](#f-97)). A zone whose store the node
     kept ([#112](#f-112)) MUST resume from where the store ends. **[New]**
111. <a id="f-111"></a>The set of zones the node follows MUST survive a restart:
     the node MUST follow on start the zones it followed when it stopped, or, on
     its first start, those the settings of its network name ([#100](#f-100)).
     **[New]**
112. <a id="f-112"></a>Unfollowing a zone MUST end every subscription on it with
     `zone_unfollowed` and the last position delivered, as [#58](#f-58) ends one
     for a lagging consumer, and MUST keep the zone's store unless the caller
     passes `delete_store`, so following it again resumes where it stopped. A
     deleted store is not recoverable, and the node follows the zone from its
     first block if it is followed again. In sequencer mode the node MUST refuse
     to unfollow the zone it sequences, with an error of its own. **[New]**
113. <a id="f-113"></a>A request naming a zone the node does not follow MUST
     fail with an error of its own, distinct from a record not found
     ([#95](#f-95)), which the caller does not retry against this node unless it
     is asked to follow the zone. **[New]**
114. <a id="f-114"></a>Every request of a function that answers about a zone's
     chain MUST name the zone it answers for: each read, subscription, and
     submission. The functions that describe or run the node itself, its
     version, network identity, peers, peer count, metrics, settings, starting
     and stopping, and cancelling a subscription, MUST NOT; following and
     unfollowing name the zone they act on. **[New]**

<a id="open-following-zones"></a>**Open question: following several zones.** The
node's bounds and settings are written for one zone: the mempool bounds
([#52](#f-52)), the ceiling on retained history (Reliability [#7](#rel-7)), and
the event filter ([#13](#f-13)). Does each apply per zone or across every zone
the node follows? And how do the zones it follows relate to the peer zones it
reads to verify cross-zone messages ([#44](#f-44))? Does following a zone mean
reading its peer zones too, and is a peer zone the node reads one it follows?

#### Usability

01. <a id="use-1"></a>The delivery MUST include the LEZ node module and its CDDL
    contract, with every interface and supporting schema it requires, covering
    every function in Functionality, usable to build Logos modules for reading
    LEZ state, following the chain, and tracking deposits.
02. <a id="use-2"></a>The delivery MUST make every function in Functionality
    callable from the command line through `logosctl`, the Logos Core CLI,
    calling the node module, and MUST NOT require a CLI of its own. For each
    function the documentation MUST give a working `logosctl` invocation, with
    its request in the form `logosctl` accepts and an example response, covering
    at least: read an account at current and at a pinned block, read a batch of
    accounts, read a block, read a transaction, read a transaction's effects,
    receipt, and status, read an account's balances, list an account's
    transactions with ordering and pagination, follow the head and the final
    chain, follow a program's events, read the node's status, mode, and peer
    count, read the chain parameters and the fee market, list the mempool, list
    publications, and walk the encrypted notes of a block range. Every
    invocation of a read that takes a Bedrock status ([#93](#f-93)) MUST show
    the status passed, every invocation of a function that names a zone
    ([#114](#f-114)) the zone named, and the documentation MUST show a zone
    followed and unfollowed. The documentation MUST state how a caller passes
    and reads back the contract's byte values, such as account identifiers and
    hashes, and how to convert them from and to the text forms LEZ tools print,
    and MUST show a paginated listing walked to its end. For each subscription
    it MUST show how to open it, follow its events, and cancel it from
    `logosctl`, and where `logosctl` cannot deliver a subscription's events to
    the invocation that opened it, MUST state the workaround used and its
    limits. The delivery MAY include a companion Logos module, driven by
    `logosctl`, that accepts and prints those text forms or follows a
    subscription; such a module MUST call the node module through its contract
    and MUST NOT be the only way to reach a function.
03. <a id="use-3"></a>The delivery MUST include a worked deposit-tracking
    example, as a script driving `logosctl` or as a documented reference
    consumer module, that follows the chain from a chosen start block, detects
    credits to a supplied set of public accounts, and reports each credit with
    its transaction hash, amount, block, and transaction status.
04. <a id="use-4"></a>The documentation MUST set out which state is readable and
    which is not for privacy-preserving transactions, including that a send
    published clear, from a public or a private sender, reveals its amount, its
    receiving private address, and its sender as presented, but not who controls
    that address, and that what a private account holds is not trackable from
    the node's data without its viewing key.
05. <a id="use-5"></a>The API MUST return clear, actionable error messages for
    every failure mode, each carrying the machine-readable value required by
    Functionality [#96](#f-96) alongside the text.
06. <a id="use-6"></a>The documentation MUST describe the semantics of every
    pagination parameter, including the exclusivity of the block bound, what a
    cursor guarantees across ingestion, and the behaviour when new data lands
    during a walk.
07. <a id="use-7"></a>The delivery MUST include a reference Logos Core access
    policy for each kind of deployment in
    [Who uses it, and how it is deployed](#who-uses-it-and-how-it-is-deployed):
    a user's own node, on the same machine as the wallet or another, a node in
    an integrator's infrastructure serving its users' wallets, and a node an
    operator offers as a service. Each MUST grant the user category to wallets,
    the operations category to the operator's monitoring, and the administrative
    category to the operator alone, as Functionality [#106](#f-106) requires.
    Each reference policy MUST be given as the `access_policy` of a `logosctl`
    daemon configuration, and MUST state which caller identity a `logosctl` call
    arrives with and so which categories it reaches.
08. <a id="use-8"></a>The documentation MUST describe how a deployer grants a
    caller a single function or a subset of the user category, such as the reads
    without `submit_transaction`.
09. <a id="use-9"></a>The documentation MUST describe the head and the final
    chain for a caller: what `pending` and `finalized` each guarantee, how long
    a block takes to become final on testnet, how a read at the head reports
    that the head was replaced, and which Bedrock status a deposit tracker, a
    wallet building a transaction, and an explorer should each read at.
10. <a id="use-10"></a>Every `logosctl` invocation in the documentation MUST run
    as a doctest in CI against the local stack of Supportability [#2](#sup-2),
    so the documented commands cannot drift from the module, as the delivery and
    storage modules run theirs.

#### Reliability

1. <a id="rel-1"></a>A pinned account read at a given block identifier MUST
   return the same value on every call for as long as that block is the one at
   the identifier, which on the final chain is for good, and MUST return the
   hash of the block it answered against so a caller can tell that a repeated
   read resolved to the same block.
2. <a id="rel-2"></a>A batch account read pinned to a block identifier MUST
   return a set of accounts consistent with one another as at that block, not a
   mixture of values read at different points during concurrent ingestion.
3. <a id="rel-3"></a>Pagination MUST remain valid across ingestion: a caller
   walking an account's transactions or events by cursor, or blocks,
   publications, and encrypted notes by position, neither skips nor repeats an
   entry that existed when the walk began.
4. <a id="rel-4"></a>A subscription consumer that disconnects and reconnects
   with its last processed block identifier and hash MUST receive every block
   after that position, with no gap and no assumption that the consumer was
   connected.
5. <a id="rel-5"></a>A stalled or lagging node MUST be detectable through the
   chain tip and the status query (Functionality [#78](#f-78), [#44](#f-44)),
   without waiting for a read to fail.
6. <a id="rel-6"></a>A stalled node MUST be reported as stalled by the status
   surface rather than serving stale reads silently.
7. <a id="rel-7"></a>The growth of history MUST be bounded by something the
   deployment controls rather than by the length of the chain. The node runs
   both as infrastructure an operator provisions and inside Basecamp on an end
   user's machine, where no one is watching a disk and no one can add one, so
   growth that a server operator would size for is a defect on a desktop. A
   deployment MUST be able to put a ceiling, an operator setting (Functionality
   [#103](#f-103)), on the history the node retains, blocks, transaction bodies,
   effects, per-account indexes, and events, and reaching that ceiling MUST
   degrade what the retention floor reports rather than failing reads or
   exhausting the disk. The state the node validates against cannot be bounded
   this way, so the node MUST report its size and the documentation MUST project
   its growth.
8. <a id="rel-8"></a>A caller MUST NOT be able to degrade the node for the
   others through the user set. Every user function MUST bound what one call
   consumes, including the size of a batch, the limit of a page, the span of a
   range, the size of a response, and the number of subscriptions one caller
   holds open. A call past a bound MUST return an invalid-argument error, and
   the bounds MUST be documented. A whole-account read (Functionality
   [#16](#f-16), [#25](#f-25)) of an account whose actor states exceed the
   response bound MUST report the account as too large to read whole, as an
   error of its own, and the caller reads it one program at a time
   (Functionality [#18](#f-18)).

#### Performance

1. <a id="perf-1"></a>Every user function MUST complete or fail within a
   documented time bound, as Geth bounds `eth_call` with `--rpc.evmtimeout` and
   CometBFT bounds `broadcast_tx_commit`. The documentation MUST state the
   latency of each function whose cost varies under Performance [#2](#perf-2),
   measured rather than estimated, against a stated chain size and transaction
   density.
2. <a id="perf-2"></a>Where a function's cost varies with something the caller
   controls or observes, the documentation MUST state what it varies with and
   report the typical case and the case at each bound Reliability [#8](#rel-8)
   documents. A read of a past block, a batch sized by the caller, and a page
   bounded by a limit each cost more than a read at the tip, and a caller
   choosing between them needs to know by how much.
3. <a id="perf-3"></a>The documentation MUST state the measured cost of a batch
   account read of N accounts against N single reads, for representative N up to
   the documented batch bound.
4. <a id="perf-4"></a>The documentation MUST state the storage cost of
   persisting per-transaction effects: bytes per transaction, and projected
   growth against a stated block rate and transaction density.
5. <a id="perf-5"></a>Benchmarks MUST be reproducible from the test suite and
   run against a LEZ devnet or testnet node.
6. <a id="perf-6"></a>The documentation MUST state the latency of the user
   category under concurrent callers, measured against a stated number of
   callers and open subscriptions up to the bounds of Reliability [#8](#rel-8)
   and Functionality [#108](#f-108), alongside the single caller figures.
7. <a id="perf-7"></a>The documentation MUST state the size of the viewing key
   walk against the full blocks it is drawn from, in bytes per block and per
   encrypted note, and the time the node takes to serve a stated number of
   blocks of it, so a consumer restoring from a viewing key knows what fetching
   the walk from genesis costs, as Zcash states the per-output size of its
   compact blocks (ZIP 307).
8. <a id="perf-8"></a>The documentation MUST describe how one node scales with
   the deployments it serves, from a user's own node to one an integrator or an
   operator runs for many users: the callers, open subscriptions, and calls per
   second it sustains on stated hardware, and how its cost grows with the number
   of accounts its callers read and follow. Where a figure falls short of a node
   serving many users, the documentation MUST say so.

#### Supportability

This RFP states its requirements on the LEZ node module and its CDDL contract
([Assumption A9](#a9-the-api-defined-here-is-the-lez-node-modules-api)). How the
module is built is the implementation's: the node FFI it links today is a
private detail of the module, which this RFP neither requires nor forbids. "The
module" below means the LEZ node module together with its contract.

01. <a id="sup-1"></a>The module MUST be delivered for LEZ testnet 0.4: it MUST
    be built and tested against a LEZ devnet and against LEZ testnet 0.4.
02. <a id="sup-2"></a>End-to-end integration tests MUST run in CI against a
    local stack of a Logos Blockchain node and LEZ nodes, at least one in
    sequencer mode and one outside it, with the node module loaded in a Logos
    Core runtime and called through it. The repository's
    [`docker-compose.yml`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/docker-compose.yml)
    assembles a dev Bedrock node, a sequencer committee, and the node's RPC
    service today, without the FFI, the module, or a Logos Core runtime, and
    LEZ's own CI runs a Bedrock node with its test fixtures rather than the
    compose file. The tests of the module and its access control MUST drive a
    Logos Core runtime with several callers, as `logos-capability-module` drives
    its module through `logosctl` in doctests. Every function and outcome whose
    behaviour differs by mode MUST be tested in each mode.
03. <a id="sup-3"></a>CI MUST build and test the module, and MUST be green on
    the default branch of every repository the work lands in. The module that
    wraps the FFI today has no build or test workflow.
04. <a id="sup-4"></a>Every hard requirement in Functionality, Usability,
    Reliability, and Performance MUST have at least one corresponding test.
05. <a id="sup-5"></a>Tests MUST cover, at minimum: a read of an identifier the
    state holds no record for; a pinned read at a block before and after a state
    change; a batch read spanning recorded and unrecorded accounts; effects for
    a public transaction, for the public leg of a privacy-preserving
    transaction, and for a transaction whose action reverted; membership proofs
    for a commitment and a message position the set holds and ones it does not;
    a clear publication from a public and from a private sender, and a sealed
    one, in the listing; the viewing key walk over a range, returning every
    encrypted note the range's transactions carry, for a regular private
    account, a private PDA, and a shared private account; a read at the head and
    on the final chain while a block is inscribed but not final, and a read at
    the head across the head being replaced; a transaction status at each
    documented status; a submission to a node in sequencer mode and to one
    outside it, and to one with no peers; a subscription resumed from a stored
    position across a disconnection, and one resumed from a position whose hash
    does not match; an administrative call and an operations call from a caller
    holding no grant, with no access policy in force and with a policy that
    leaves the module open; and two callers holding subscriptions when one of
    them cancels.
06. <a id="sup-6"></a>A README MUST document end-to-end usage: building the
    module, starting the node with its default settings and with each shipped
    network ([#98](#f-98) to [#103](#f-103)), and step-by-step instructions for
    every operation through `logosctl`, from starting a `logosctl` daemon and
    installing and loading the node module to calling it.
07. <a id="sup-7"></a>The delivery MUST include documentation in repo for the
    module and its contract, covering the developer integration journey for
    reading state, tracking deposits, and confirming transactions.
08. <a id="sup-8"></a>The delivery MUST include an operator guide in repo for
    running the node through `logosctl`: installing and loading the module;
    starting and stopping the node, and following, unfollowing, and deleting the
    store of a zone; reading its status, mode, peers, and settings; following
    the chain; granting callers through the daemon's access policy; and reaching
    a daemon on another host. The guide MUST state which callers can start and
    stop the node, and follow and unfollow a zone, when it is driven from
    `logosctl`.
09. <a id="sup-9"></a>The delivery MUST include a get started guide that takes a
    developer from an empty repository to a working Logos Core module calling
    the LEZ node module, covering the client generated from the module's
    contract, reading LEZ state through it, following the chain, and running the
    result against a devnet, with the node in the same runtime and reached
    through peering. A module calls another through its contract rather than
    linking its library, so the guide MUST NOT link a library of the node. The
    README required above documents building and operating what this RFP
    specifies; this documents building something else on top of it.
10. <a id="sup-10"></a>The delivery MUST include a full API reference for the
    node API, published per version as the Logos Storage module publishes its
    [API reference](https://logos-co.github.io/logos-storage-module/latest/api_reference.html),
    covering every module method and event, its parameters, its return type, its
    error values, its set, and the node modes it is available in. The reference
    MUST be generated from the module contract rather than maintained by hand,
    so it cannot drift from the surface it describes.
11. <a id="sup-11"></a>The delivery MUST include a design decision log in repo
    recording each major design decision and choice: the context, the options
    considered, the option chosen, and the rationale and trade-offs. The log
    MUST be updated as decisions are made and MUST be current at each milestone
    delivery.
12. <a id="sup-12"></a>The design decision log MUST record how the node follows
    several zones: how each bound and setting of
    [the open question](#open-following-zones) applies across them, how the
    zones it follows relate to the peer zones it reads, and what an application
    sees, and for how long, while a zone it has just added catches up.

#### + Privacy

1. <a id="priv-1"></a>The privacy properties document MUST open with the risk of
   using a LEZ node the caller does not control, written for a wallet or an
   application deciding whether to use one. It MUST state what that node's
   operator learns from the caller's calls: the account identifiers,
   commitments, private addresses, and transaction hashes they name, the
   functions Privacy [#7](#priv-7) identifies; the subscriptions the caller
   holds and their filters; the transactions it submits and when; and the caller
   identity and runtime they arrive under, including where several wallets share
   one node. It MUST state that Privacy [#5](#priv-5) and [#6](#priv-6) bind
   this node software only, and that an operator running other software can
   record all of it. It MUST state what Logos Core records about calls to the
   node, its draft specification giving every access decision an audit record.
   It MUST state how a caller discloses less: by running its own node, or by
   keeping to the functions that take positions only (Privacy [#7](#priv-7)).
2. <a id="priv-2"></a>A function MUST NOT accept a viewing key, a nullifier key,
   or a decrypted note. Private post-states MUST remain readable only by the
   viewing key holder, who decrypts them on its own side.
3. <a id="priv-3"></a>For a privacy-preserving transaction, the effects and
   status surfaces MUST NOT report anything beyond what the transaction and its
   block carry on-chain, including any ordering, grouping, or labelling of its
   commitments and nullifiers that the transaction does not itself carry. Which
   private inputs became which private outputs is hidden by the proof, so the
   node cannot report it; what it can add is metadata of its own making.
4. <a id="priv-4"></a>The privacy properties document MUST also cover what a
   third party reading any node can learn about a public transaction, about the
   public leg of a privacy-preserving transaction, including the address its fee
   was paid from under either way of paying it, and about its private leg; what
   a send published clear reveals, from a public and from a private sender; and
   which of those boundaries are enforced by encryption and which by the API
   declining to expose data it holds. It MUST state that the mempool listing
   shows, before inclusion, the private addresses a transaction binds, which its
   body already carries in clear. What a viewing key holder can learn belongs in
   the LEZ wallet API's documentation.
5. <a id="priv-5"></a>A function MUST NOT disclose one caller's activity to
   another. Which accounts, commitments, and transactions a caller asked about,
   which subscriptions it holds and with what filter, and which caller submitted
   a transaction MUST NOT be readable by any other caller through this surface.
6. <a id="priv-6"></a>Except for the logging of Functionality [#92](#f-92), the
   node MUST NOT keep a record tying a caller identity to what that caller read
   or submitted beyond what serving the call requires. Any logging that does so
   MUST be off by default, and the operator turns it on as Functionality
   [#92](#f-92) defines.
7. <a id="priv-7"></a>A viewing key consumer MUST be able to follow its accounts
   through calls that name none of them. The viewing key walk, the publication
   listing, and the subscription delivering the walk MUST take positions only,
   and the documentation MUST identify every user function that takes an account
   identifier, a commitment, or a private address, so a consumer knows which
   calls disclose what it holds.

### Soft Requirements

If possible.

#### Functionality

1. <a id="soft-1"></a>The API SHOULD expose a batch transaction read, taking a
   list of transaction hashes and returning a result per hash in request order.
2. <a id="soft-2"></a>The API SHOULD expose a block-scoped effects query
   returning the diffs for every transaction in one block, so a consumer
   following the chain reads one result per block rather than one per
   transaction.
3. <a id="soft-3"></a>The node SHOULD support retention policies beyond a single
   ceiling, such as keeping transaction history for accounts a deployment cares
   about while discarding the rest, so a desktop deployment holds what its user
   needs rather than the most recent window of everything.
4. <a id="soft-4"></a>The API SHOULD report the tips recent transactions chose,
   per block, so a caller chooses a tip against what was paid, should inclusion
   come to depend on the tip. Receipts record the tip each transaction paid
   (Functionality [#75](#f-75)), but for a proof-committed fee that figure
   includes a surplus kept rather than refunded, so this reads the tip each
   transaction body declares.
5. <a id="soft-5"></a>The API SHOULD expose a read of the commitment set that
   names no commitment: its frontier at a given block, with each commitment the
   viewing key walk (Functionality [#32](#f-32)) lists carrying its position, so
   a wallet keeps its own membership witnesses up to date and spends without
   naming to the node the commitments it holds, as a Zcash light client does
   from the tree state. Functionality [#37](#f-37) names them (Functionality
   [#39](#f-39)).

### Out of Scope

The following are explicitly excluded from this RFP:

- **Wallet work.** Keys, viewing keys, signing, building and encoding a
  transaction, simulating one and estimating its cost, and scanning the chain
  with a viewing key belong to the LEZ wallet API
  ([Simulation belongs to the wallet, not to the node](#simulation-belongs-to-the-wallet-not-to-the-node)).
  The node accepts a signed transaction, serves for every account alike what a
  viewing key consumer decrypts, and executes nothing a caller supplies.
- **The protocol between LEZ nodes.** The messages of relay, gossip, and the
  coordination of a zone's sequencers over the LEZ peer-to-peer network are not
  part of this API, though reads of the sequencer state they produce are
  ([Sequencer mode](#sequencer-mode)); the API which reports the node's
  connectivity (Functionality [#89](#f-89), [#90](#f-90)). That the node takes
  part in the network is part of the work
  ([Assumption A3](#a3-following-the-chain-serving-its-history-and-sequencing-are-one-node)).
- **Decoding other programs' actor states.** The node decodes the native balance
  and builtin token balances (Functionality [#21](#f-21), [#22](#f-22)); any
  other program's actor state is returned as bytes for the SDK to decode.
- **The other node functions the surveyed chains offer**
  ([Appendix: Blockchain API and SDK Ecosystem, section 4.1](../appendix/blockchain-api-sdk-ecosystem.md#41-absent-on-both-targets)):
  a read-only call, which is simulation by another name; a pre-submission check;
  a call that blocks until a confirmation status, which the status query
  ([#40](#f-40)) and the block subscription ([#55](#f-55)) compose; and batch
  submission.
- **What Logos Core provides.** Hosting Logos Core, carrying calls to a node on
  another machine, and pairing, enrolling, and authenticating callers are the
  framework's. The node identifies a caller as Logos Core does and no finer: it
  issues no API keys and keeps no user accounts.
- **Changing the program event system.** This RFP requires events to reach
  applications (Functionality [#12](#f-12) to [#15](#f-15), [#61](#f-61),
  [#62](#f-62)) and does not change what an event is or which are captured.
- **The Logos Blockchain node and wallet APIs**, each a separate component.
- **Deploying and operating a node**: whether, where, and by whom a node is
  deployed, which callers it admits, and who holds the administrative category.

## ⚠ Platform Dependencies

What the work needs that LEZ or Logos Core does not provide today. Closing the
LEZ items is part of the work
([Assumption A3](#a3-following-the-chain-serving-its-history-and-sequencing-are-one-node));
the Logos Core items are listed so the work can be planned around them.

**LEZ**

- **Peer-to-peer participation outside sequencer mode.** Relay (Functionality
  [#46](#f-46)), the observed mempool ([#51](#f-51)), and peer reporting
  ([#89](#f-89)) need the node on the LEZ peer-to-peer network, which only the
  sequencer joins today
  ([`lez/sequencer/actors/gossip/src/actor.rs:338-340`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/sequencer/actors/gossip/src/actor.rs#L338-L340)).
  The read-only sequencer the wallet embeds is the nearest thing
  ([`lez/core_ffi/src/sequencer/service.rs`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/core_ffi/src/sequencer/service.rs)).

- **One node in both modes.** The node and the sequencer run as separate
  services today, and the sequencer's mempool is only pushed to
  ([`lez/mempool/src/lib.rs:66-92`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/mempool/src/lib.rs#L66-L92)).

- **The head.** The node reads blocks only once final and cannot undo one
  ([`lez/chain_state/src/zone_indexer.rs:54-86`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/chain_state/src/zone_indexer.rs#L54-L86)).
  Reads at the head ([#93](#f-93)), the head subscription ([#57](#f-57)), and
  statuses short of `finalized` ([#40](#f-40)) need it to follow the L1 tip and
  handle a replaced head, as the sequencer does
  ([`lez/chain_state/src/chain.rs:1-3`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/chain_state/src/chain.rs#L1-L3)).

- **Several zones.** The node follows the one channel its configuration names
  ([`lez/indexer/core/src/config.rs:37`](https://github.com/logos-blockchain/logos-execution-zone/blob/dcbd318f0f2ef601fc93e67e0dabc49895d811ef/lez/indexer/core/src/config.rs#L37)).
  Following several, and adding and removing one while it runs (Functionality
  [#109](#f-109) to [#114](#f-114)), is new.

**Logos Core**

- **The CDDL profile**
  ([Assumption A9](#a9-the-api-defined-here-is-the-lez-node-modules-api)) is not
  implemented: modules publish LIDL contracts with JSON values today. The
  contract, its run-time schema, generated clients, and invocation-scoped events
  wait on it.
- **A dependency needed in one mode**, the Logos Blockchain wallet module in
  sequencer mode
  ([Assumption A2](#a2-a-sequencer-is-a-lez-node-in-sequencer-mode)).
- **Access enforcement.** Today Logos Core enforces no policy unless the
  deployer turns it on, grants per module, and names callers host, module, or
  unknown (`logos-protocol`
  [`cpp/logos_module_impl.h:223-283`](https://github.com/logos-co/logos-protocol/blob/d8389858fe4fc9a91113bc8dd66721bf99699173/cpp/logos_module_impl.h#L223-L283)),
  every `logosctl` call arriving as the host. Per method grants are in
  development
  ([logos-liblogos#232](https://github.com/logos-co/logos-liblogos/pull/232),
  [logos-capability-module#37](https://github.com/logos-co/logos-capability-module/pull/37)).
  The specification authorises each call in the runtime and names a caller by
  its runtime and module instance only
  ([`spec-module-interface.md:3533-3537`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-interface.md#L3533-L3537)).
  Functionality [#105](#f-105) and [#106](#f-106) depend on Logos Core enforcing
  grants by default.
- **Callers on another runtime.** Peering is in development
  ([logos-liblogos#230](https://github.com/logos-co/logos-liblogos/pull/230)),
  and serving many users' runtimes from one node through it is in design.
- <a id="dep-call-identifiers"></a>**Call identifiers.** The draft gives each
  request an identifier and each access decision an audit record
  ([`spec-module-transport.md:335-336`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-transport.md#L335-L336),
  [`spec-module-capability-authority.md:1067-1084`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-capability-authority.md#L1067-L1084)),
  but does not give a module the identifier of the call it serves, which logging
  against it ([#92](#f-92)) needs.
- **Events per caller.** Privacy [#5](#priv-5) relies on the draft's
  invocation-scoped events, which reach only the invocation that watches for
  them
  ([`spec-module-runtime.md:1173-1184`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-runtime.md#L1173-L1184)).
  Until they are implemented, the documentation states how a subscription
  reaches only its caller and how the module learns that caller has gone.
- **`logosctl`** (Usability [#2](#use-2)): delivering an invocation's events
  until its response and cancelling it on interrupt, per-token caller
  identities, and contract-driven byte encoding and `logos.schema` in
  `module show` (`logos-logoscore-cli` at `5154f41`).
- <a id="dep-settings-from-the-runtime"></a>**Settings from the runtime.** Logos
  Core passes a module only its per-instance directory today
  ([`docs/spec.md:175-184`](https://github.com/logos-co/logos-liblogos/blob/af19e519c9b579a1dab86e8dc3960925fc28b526/docs/spec.md#L175-L184)).
  The specification has the runtime deliver a module its configuration at
  initialisation, never as a file path
  ([`spec-module-configuration.md:223-226`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-configuration.md#L223-L226)),
  which is not implemented; until it is, Functionality [#98](#f-98) applies.

## 🌍 Open Source Requirement

All code must be released under the **MIT+Apache2.0 dual License**.

## Resources

- [Integrate Logos into your application](https://docs.logos.co/build-an-app/integrate-logos):
  the target architecture this RFP assumes, with wallet and node modules,
  peering, and module contracts
- [Appendix: Logos API Surfaces](../appendix/logos-api-surfaces.md): as-built
  inventory of the LEZ node FFI, RPC, and module, the sequencer RPC and FFI,
  `core_ffi` and the `lez_core` module, and the L1 bindings, routes, and module
- [Appendix: Blockchain API and SDK Ecosystem](../appendix/blockchain-api-sdk-ecosystem.md):
  34 API functions across nine established chains, with transports, SDK
  languages, response shapes, and per-function gap notes for LEZ
- [logos-execution-zone](https://github.com/logos-blockchain/logos-execution-zone):
  the LEZ node, sequencer, and wallet
- [`logos-execution-zone-module`](https://github.com/logos-blockchain/logos-execution-zone-module):
  `lez_core` Logos Core module
- [Logos glossary](https://docs.logos.co/get-started/glossary): zone, channel,
  Bedrock, Basecamp, module, viewing key, and note
- [LEZ documentation](https://docs.logos.co/lez): the sequencer and node roles,
  and the separation of public and private state
- [Logos Documentation](https://github.com/logos-co/logos-docs)
- [CAIP-2: Blockchain ID Specification](https://standards.chainagnostic.org/CAIPs/caip-2):
  the `namespace:reference` chain identifier wallets use across ecosystems, with
  the per-namespace profiles in the
  [ChainAgnostic namespaces repository](https://github.com/ChainAgnostic/namespaces)

The Resources listed above, and any third-party material referred to elsewhere
in this specification, are for informational purposes only and are intended
solely as guidance regarding tools or other artefacts that may be relevant to
preparing a Submission under the Program. They may include, or may refer to,
earlier published specifications, some of which may have received Submissions.
Logos does not endorse or approve, and makes no representation regarding, any
Submission or referenced material. It is ultimately the Applicant’s
responsibility to determine whether, and how, if at all, to use any Resource.

## 💬 Feedback

This RFP is not open for proposals. Integrators with questions about the API it
describes, or with needs it does not meet, are invited to raise them in the
repository's **Discussions**.
