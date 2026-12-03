---
id: RFP-030
title: Core Module Standard API
tier: L
status: internal
category: Developer Tooling & Infrastructure
dependencies: []
---

# RFP-030 — Core Module Standard API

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

This RFP specifies the standard API every Logos core module exposes about
itself: whether the service it runs is healthy, and if not what a user should do
about it; which network it serves; and how an operator reads and changes its
configuration while it runs. It also specifies how a core module starts: when
Logos Core loads it, with no configuration, on the default Logos network,
without any application or other module having to start or configure it.

A core module here is a Logos Core module that runs a long-lived service on the
user's behalf: a peer-to-peer node such as the delivery, storage, or Logos
Blockchain node, a chain follower such as the LEZ node, or a service built on
them such as RLN membership or chat. Each of these exposes, today, its own
lifecycle calls, its own configuration format, and its own words for its state,
so every application that uses one has to learn it, start it, and guess at what
its failures mean. The standard API replaces that with one surface, defined
once, that each core module implements alongside its own API.

The standard is also a contract with anyone who builds a core module, inside or
outside Logos. A developer whose module implements it gets, without further
work, what every Logos core module gets: its health in the Basecamp system tray
and Module Inspector and in `logosctl`, alongside every other module's;
management through any view a user chooses, including generic ones that read its
configuration schema; and consumers that can check, locally or across devices,
that they reach it on the right network.

The standard is defined as three Logos Core interface contracts, one for each of
the permission categories a deployer grants separately:

- **Status**, for any caller: the service's state, its health, the issues behind
  that health with what a user does about each, its peer and sync summaries, the
  networks it serves, and a check of whether it serves a given network.
- **Operations**, for an operator's monitoring and settings views: the peer
  list, and the configuration schema and value in force.
- **Administration**, for the operator alone: changing the configuration of a
  running module, adding a network to those it serves, restarting its service,
  and resetting its data.

Finally, it proposes how `logosctl` and Basecamp use the standard: showing the
health of every core module, local or on a paired device, in one place, and
letting a user open any management view that declares it can manage a module.
That part concerns the hosts rather than the modules, and may be extracted into
an RFP of its own
([Presenting health and managing modules](#presenting-health-and-managing-modules)).

The requirements are drawn from a survey of the core modules as built today,
recorded in
[Appendix: Core Module Patterns](../appendix/core-module-patterns.md), and from
the draft Logos Core specification, whose lifecycle and configuration model the
standard fits into. The document serves several audiences:

- **For application developers**, it sets out how they will learn the state of
  any core module and route a user to fix it, before the modules implement it,
  so they can plan against it and give feedback early.
- **For the developers of Basecamp and `logosctl`**, it is the one API they
  consume to give users monitoring information about every core module, local or
  on a paired remote host: state, health, peers, sync and the issues to act on,
  shown in the system tray, the Module Inspector and `logosctl` without code
  specific to each module, along with the way to open the view that manages it.
- **For anyone building a core module**, it is the contract their module meets
  to be shown, managed, and checked like every other core module.
- **For the maintainers of the core modules and of Logos Core**, it is the basis
  for implementing the standard, and for raising any requirement they consider
  ill-founded or impractical before it is built.

This RFP is not an open call for external proposals. The work is to be carried
out by the maintainers of each core module and of Logos Core, and contributed to
the Logos-maintained repositories of those modules and their consumers through
their usual review and merge process. Once implemented, the standard's reference
documentation supersedes this document.

The standard could also be a Logos Improvement Proposal rather than an RFP: like
the Logos Core specifications in
[`logos-co/logos-lips`](https://github.com/logos-co/logos-lips), it defines
interface contracts that every core module, Basecamp, and `logosctl` share.
Where it lives, as an RFP, a LIP of its own, or part of the Logos Core
specifications, is for the review of this document to decide.

### Assumptions

The requirements rest on the assumptions below. Each opens with the assumption
itself, followed by what it is based on and the requirements that rest on it.
Each is for the core module and Logos Core maintainers to confirm or invalidate,
and one that is invalidated reopens the requirements that rest on it.

#### A1. A core module runs one service, and the standard describes that service

Every core module runs one long-lived service inside its Logos Core module
process, and the standard reports on and configures that service.

**Basis:** every core module surveyed wraps an in-process library or node and
drives one service through it
([Appendix, section 1](../appendix/core-module-patterns.md#1-modules-surveyed)).
**Rests on it:** the single state and health of the status ([#3](#f-3) to
[#5](#f-5)), and restarting and resetting the service ([#34](#f-34),
[#35](#f-35)).

#### A2. A deployment runs on at most one Logos network

A Logos Core deployment, a Basecamp installation or a `logosctl` daemon, runs on
one Logos network at most, such as the Logos testnet: one delivery network, one
storage network, and one Logos Blockchain network. A LEZ node on that network
may follow several zones of it. A deployment may run on no Logos network at all,
such as one that only runs a Bitcoin wallet. For networks outside Logos, the
same may or may not hold, depending on the module: a Bitcoin node serves one of
mainnet, testnet3, or testnet4 at a time and moves between them only by
switching, while an Ethereum module may follow several chains at once, through
several RPC providers, and adds one alongside the others. Each module implements
adding, switching, or both accordingly ([#14](#f-14)).

**Basis:** the delivery and storage modules already name their networks
`logos.test` and `logos.dev` alike, and Basecamp loads one instance of each
module
([Appendix, sections 3.5](../appendix/core-module-patterns.md#35-networks-and-where-their-settings-live)
and [7.4](../appendix/core-module-patterns.md#74-peering-and-remote-modules)).
**Rests on it:** Logos network names ([#20](#f-20)), the default network
([#24](#f-24)), and network identity ([#12](#f-12) to [#15](#f-15)). **If
invalidated:** modules serve several Logos networks at once, and every network
setting becomes a list.

#### A3. Logos Core will own module lifecycle and hold module configuration

Logos Core will start the modules a deployment declares, and restart them on
failure, through its orchestration module, as its draft specification describes.

Under the same draft, Logos Core will also hold each module's configuration:

- it keeps the value, and checks it against a schema the module declares;
- it hands the value to the module when the module starts;
- it applies a change only when asked to: to the running module if the module
  declares live reconfiguration and implements its hook, and otherwise at the
  module's next start. Changing the configuration never restarts a module.

Holding the configuration is not deciding it. The value comes from the module's
package default, or from the module's management view, which holds the
administrative grant. Why the draft has the runtime hold the configuration is an
[open question](#open-config-intent).

The standard defines what a core module does within that model, and fills in
what the model leaves to each module: application health, the configuration
fields core modules share, and the network a module serves.

**Basis:** the draft specification
([`spec-module-runtime.md:171-185`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-runtime.md#L171-L185),
[`spec-module-configuration.md:42-59`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-configuration.md#L42-L59),
[`:130`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-configuration.md#L130),
[`:216-225`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-configuration.md#L216-L225),
[`:281-288`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-configuration.md#L281-L288)),
which leaves application readiness to each module's own contract
([`spec-module-runtime.md:601-626`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-runtime.md#L601-L626))
and defines no configuration field shared across modules
([`spec-module-configuration.md:63-67`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-configuration.md#L63-L67)).
Neither is implemented today
([Appendix, section 7](../appendix/core-module-patterns.md#7-logos-core-specification-and-implementation)).
**Rests on it:** starting on load ([#22](#f-22) to [#27](#f-27)) and the
configuration operations ([#28](#f-28) to [#32](#f-32)), whose relation to the
specification is an open question
([Configuration is set by the management view, held by the runtime, and shaped by the standard](#configuration-is-set-by-the-management-view-held-by-the-runtime-and-shaped-by-the-standard)).

#### A4. The API is defined in CDDL, as interface contracts

The standard is defined in CDDL in the profile of the draft Logos Core
specification, as three interface contracts and a supporting schema they share.
Each core module declares them in its schema's `_implements`, which makes their
methods and events part of its own surface
([`spec-module-interface.md:141-207`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-interface.md#L141-L207)).
An application written against an interface contract calls any core module that
implements it, without knowing which module it is. The CDDL in this document is
indicative: it fixes what each method carries, and the maintainers finalise
names and encodings.

The CDDL profile is a draft specification, not yet implemented in Logos Core.
Modules publish LIDL contracts today, and their values travel as JSON.

**Basis:** the draft specification, and the LEZ node API, which takes the same
approach ([RFP-027](./RFP-027-lez-node-api.md)). **Rests on it:** the shared
types and every method below, and Supportability [#1](#sup-1).

#### A5. Callers are modules, and categories are what a deployer grants

Every caller of a module is a module instance: an application, a settings view,
or `logosctl`. "User", "operations", and "administrative" are categories of
functions that a deployer grants to the callers it chooses, not kinds of human
principal, which the draft specification does not define.

**Basis:** the draft specification
([`spec-module-runtime.md:132-135`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-runtime.md#L132-L135),
[`spec-module-capability-authority.md:263-290`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-capability-authority.md#L263-L290)).
**Rests on it:** the three interface contracts and access control ([#40](#f-40)
to [#42](#f-42)).

#### A6. A module's dependency may run on another device

A module may reach a core module it depends on in its own runtime, or in another
runtime on another device through Logos Core peering.

The standard assumes that a module does not need to start or configure its
dependencies, not that it cannot:

- A remote module is started and configured by its owner. A module that depends
  on it is unlikely to be granted either.
- Its owner may still grant its management to someone: an operator can use the
  Logos Blockchain app on a laptop to manage the Logos Blockchain node on their
  Raspberry Pi.
- Any module can ask. A LEZ wallet that needs a channel its LEZ node does not
  follow asks the node, local or remote, to follow it. The node's operator
  approves or declines, usually in the node's own management view rather than
  the wallet's.

The draft specification allows this: it starts, stops, and configures a remote
module only through authorised operations on the runtime that owns it, never
through its local stand-in.

**Basis:** the draft specification
([`spec-module-runtime.md:561-569`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-runtime.md#L561-L569),
[`:2534-2542`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-runtime.md#L2534-L2542))
and `logos-peering`, which imports a module from a paired runtime under a local
name
([`docs/api.md:164-182`](https://github.com/logos-co/logos-peering/blob/e7e6f300e38ccf870f3c2d5cdcab24ca08bc6016/docs/api.md#L164-L182)).
**Rests on it:** consumers that never start or configure their dependencies
([#36](#f-36)), the expected-network check ([#37](#f-37)), and managing a remote
module ([pm-2](#pm-2), [pm-7](#pm-7)), and network requests ([#15](#f-15)).

#### A7. Logos Core knows what each module depends on

Logos Core knows the modules each module depends on, the instance each is routed
to, whether it runs in this runtime or a paired one, and its runtime state. A
host draws the dependency tree from Logos Core, and the health of each module in
it from that module's own status; a module does not report its dependencies.
What only the module knows, the networks it needs of each dependency and whether
it can work without one, it reports as issues.

**Basis:** the draft specification, under which a module declares the providers
it requires and the runtime routes each
([`spec-module-runtime.md:712-713`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-runtime.md#L712-L713)),
and today's module metadata, which lists each module's dependencies for Logos
Core to load first
([Appendix, section 7](../appendix/core-module-patterns.md#7-logos-core-specification-and-implementation)).
**Rests on it:** a status without a dependency list ([#3](#f-3)), and dependency
issues ([#37](#f-37)). **If invalidated:** the status lists each dependency with
its state, as the module sees it.

### Who uses it

**Callers.** The standard serves four kinds of caller:

- **applications**, Basecamp apps and `logosctl` scripts, that show a user
  whether the modules they rely on work, and send the user to the right place
  when they do not;
- **consumer modules**, such as chat over delivery, delivery over RLN, RLN over
  the LEZ node, and the LEZ node over the Logos Blockchain node, that check the
  dependency they reach is healthy and on the network they expect, and report
  what they find in their own status;
- **hosts**, Basecamp and `logosctl`, that show the user the state of every core
  module, local or remote, and open the view that manages each;
- **operators**, through a settings view or `logosctl`, who read the peers and
  the configuration of a module and change it while it runs.

Together, these relieve an application developer of a status display for each
dependency, and for each dependency of those. A failure anywhere beneath an
application reaches it through the status of the modules it calls, so the
application shows the user one generic health or error indicator, and trusts
Basecamp and `logosctl` to show which module or dependency is failing, why, and
where to fix it.

**Which modules.** The standard is for every core module, whoever builds it:
delivery, storage, Logos Blockchain, the LEZ node
([RFP-027](./RFP-027-lez-node-api.md)), RLN, and chat, and equally the Bitcoin,
Monero, Zcash, and EVM modules, whose shared daemon shape is the closest
existing precedent for it
([Appendix, section 2](../appendix/core-module-patterns.md#2-lifecycle-and-start)).
Implementing it is not a condition for a module to work, and this RFP does not
make it one. It defines the API and encourages every core module to implement
it, because a module that does not loses what the standard brings: its health
shown by Basecamp and `logosctl` alongside every other module's, management
through any management view a user chooses, and consumers, including cross-chain
modules such as an atomic swap or a multi-chain wallet, that can check they
reach the right module and chain without knowing it in advance. The requirements
below state what a module that implements the standard does.

## 🔥 Why This Matters

The survey of the core modules as built
([Appendix: Core Module Patterns](../appendix/core-module-patterns.md)) finds
the same problems in every stack.

**Nothing starts on its own.** No core module surveyed starts its service when
Logos Core loads it, except the RLN modules, in part; each waits for a caller
([Appendix, section 2.1](../appendix/core-module-patterns.md#21-what-a-module-does-when-it-is-loaded)).
A Basecamp user running a Logos Blockchain node opens the Blockchain app and
presses Start on every launch
([logos-basecamp#275](https://github.com/logos-co/logos-basecamp/issues/275)).

**Only storage can start without configuration.** The storage module builds a
default configuration from what it ships, on the `logos.test` network, under the
directory Logos Core gives it
([`logos-storage-module` `src/storage_module_plugin.cpp:694-774`](https://github.com/logos-co/logos-storage-module/blob/bded2b231ca5ad57ddb2dc68e0d085f078f3752b/src/storage_module_plugin.cpp#L694-L774)).
Every other module needs something only its caller can supply: the delivery
module a configuration object naming a preset, the Logos Blockchain module the
path of a YAML file
([`logos-blockchain-module` `src/logos_blockchain_module.cpp:681-692`](https://github.com/logos-blockchain/logos-blockchain-module/blob/60a768f7f1ba27759a5e9161e7dd30d23b620a40/src/logos_blockchain_module.cpp#L681-L692)),
the LEZ modules a configuration file path and, for a sequencer, a funding key,
and the RLN module the epoch and registries the delivery module passes it
([Appendix, section 2.2](../appendix/core-module-patterns.md#22-starting-with-no-configuration)).

**So the first caller starts the module, on its network, for everyone.** The
chat app initialises the chat module with the preset `logos.test`; the chat
module creates and starts the delivery node with it; the delivery module starts
RLN with the registries of its own copy of that preset; and RLN tells its LEZ
wallet module which network to use, which maps it to a sequencer URL of its own
([Appendix, section 2.3](../appendix/core-module-patterns.md#23-who-starts-and-configures-whom)).
Four modules each hold a copy of what the Logos testnet is, and each is started
by the one before it. The chat module's code records the consequence:

> delivery_module's lifecycle should be owned by the host, not the consumer …
> the first consumer to bootstrap configures the node for every consumer after
> it … Drop these calls once the host bootstraps delivery_module and exposes it
> ready-to-use

([`logos-chat-module` `rust-lib/src/actions.rs:439-444`](https://github.com/logos-co/logos-chat-module/blob/1e47ddce843b5ff387c4c441d432803ba34c5f20/rust-lib/src/actions.rs#L439-L444)).

**Consumers write code to cater for someone else having started it.** The
delivery module accepts one `createNode` per process
([`logos-delivery-module` `src/delivery_module_plugin.cpp:874-881`](https://github.com/logos-co/logos-delivery-module/blob/7e380543e7d491719ca9f2c329290dd7c22eb13e/src/delivery_module_plugin.cpp#L874-L881)),
so when it refuses, the chat module probes whether a node exists and joins it
"with the settings it was created with", marking it adopted
([`logos-chat-module` `rust-lib/src/actions.rs:473-490`](https://github.com/logos-co/logos-chat-module/blob/1e47ddce843b5ff387c4c441d432803ba34c5f20/rust-lib/src/actions.rs#L473-L490)),
and the chat app then warns "Delivery network unknown"
([`logos-chat-ui` `src/qml/ChatUi/DeliveryNotice.qml:5-12`](https://github.com/logos-co/logos-chat-ui/blob/b3d5ed348d427d001bdda376d25c556fa7f9d6c5/src/qml/ChatUi/DeliveryNotice.qml#L5-L12)).
The package downloader and the storage app both call the storage module's `init`
and `start`, and read a failed `init` as possibly meaning "the context was
created by another consumer", then ask whether the node is running to tell that
from a real failure
([`logos-package-downloader-module` `src/storage_node.cpp:44-72`](https://github.com/logos-co/logos-package-downloader-module/blob/cd3a5049cdad60b15ce189ea4300661b083d639d/src/storage_node.cpp#L44-L72),
[`logos-storage-ui` `src/StorageBackend.cpp:73-128`](https://github.com/logos-co/logos-storage-ui/blob/c6fc695ce5ce320bb32c643cf5915ce85465182d/src/StorageBackend.cpp#L73-L128)).
None of this works once the dependency runs on another device: a chat app on a
laptop pointed at a delivery node on a Raspberry Pi is unlikely to be allowed to
start it or tell it which network to join, and today cannot find out which
network it joined either.

**Health says ready when it is not.** The delivery module reports RLN as `Ready`
when the user holds no membership, and messages then fail to send with nothing
to say why
([`logos-delivery-module` `docs/pages/rln.md:69-73`](https://github.com/logos-co/logos-delivery-module/blob/7e380543e7d491719ca9f2c329290dd7c22eb13e/docs/pages/rln.md#L69-L73)).
The chat module's `health()` returns true whatever its state
([`logos-chat-module` `rust-lib/chat_module.lidl:166-169`](https://github.com/logos-co/logos-chat-module/blob/1e47ddce843b5ff387c4c441d432803ba34c5f20/rust-lib/chat_module.lidl#L166-L169)).
The Logos Blockchain app reads its node's log file to tell a user that the
configured peers cannot be reached
([`logos-blockchain-ui` `src/BlockchainBackend.cpp:342-392`](https://github.com/logos-blockchain/logos-blockchain-ui/blob/2e79265609370e6ce04440b3ab744ed9144294d1/src/BlockchainBackend.cpp#L342-L392)).
Whether other nodes can open a connection to a node, which decides whether a
port needs forwarding, is reported only by the storage module, inside a debug
dump; the delivery library detects it and only logs it.

**Every module has its own words.** Delivery reports `Connected` or
`PartiallyConnected`, chat `online` or `offline`, the Logos Blockchain module
`Online` or `Bootstrapping`, the LEZ node `CaughtUp` or `Syncing`, and the
daemon modules `running` or `failed`, and errors arrive as free text, integer
codes, empty strings, or typed classes
([Appendix, sections 4.1](../appendix/core-module-patterns.md#41-state-vocabularies)
and [4.6](../appendix/core-module-patterns.md#46-error-formats)). Only the RLN
modules say when a user has to act, and only `eth_rpc_module` says what to do
([Appendix, section 4.5](../appendix/core-module-patterns.md#45-needs-setup-network-or-other-error)).
An application cannot tell a user whether to check their internet connection,
open a module's settings to finish setting it up, or wait, and Basecamp shows no
more of a module's health than whether it is loaded.

**Every app caters for its dependencies, and for theirs.** With no common way to
learn a module's health or set its common values, each UI module developer
handles every core module their app depends on, and every module those depend
on, themselves. The same connectivity indicator is rebuilt app by app: the
delivery demo colours delivery's connection status green, yellow, or red
([`logos-delivery-demo` `src/qml/Main.qml:516-526`](https://github.com/logos-co/logos-delivery-demo/blob/d4aa7c4a2aeda074310df07454ac25c8555fa716/src/qml/Main.qml#L516-L526)),
the storage app colours its peers and reachability
([`logos-storage-ui` `src/qml/NodeWidget.qml:36-46`](https://github.com/logos-co/logos-storage-ui/blob/c6fc695ce5ce320bb32c643cf5915ce85465182d/src/qml/NodeWidget.qml#L36-L46),
[`src/qml/PeersWidget.qml:82-87`](https://github.com/logos-co/logos-storage-ui/blob/c6fc695ce5ce320bb32c643cf5915ce85465182d/src/qml/PeersWidget.qml#L82-L87)),
the chat app turns delivery's state into labels of its own
([`logos-chat-ui` `src/ChatBackend.cpp:773-796`](https://github.com/logos-co/logos-chat-ui/blob/b3d5ed348d427d001bdda376d25c556fa7f9d6c5/src/ChatBackend.cpp#L773-L796)),
and Basecamp mirrors a storage state reported through the package downloader
([`logos-basecamp` `app/PackageCoordinator.h:104-109`](https://github.com/logos-co/logos-basecamp/blob/db08a865b689f305f9c1814daa3b3b690acf780a/app/PackageCoordinator.h#L104-L109)).
Settings every node shares are asked for again in each app: the storage app
proposes its own listening port
([`logos-storage-ui` `src/StorageBackend.h:19-26`](https://github.com/logos-co/logos-storage-ui/blob/c6fc695ce5ce320bb32c643cf5915ce85465182d/src/StorageBackend.h#L19-L26)),
the Blockchain app asks for its node's two ports at onboarding
([`logos-blockchain-ui` `src/qml/views/OnboardingNetworkStep.qml:31`](https://github.com/logos-blockchain/logos-blockchain-ui/blob/2e79265609370e6ce04440b3ab744ed9144294d1/src/qml/views/OnboardingNetworkStep.qml#L31)),
and the delivery demo picks ports so two of its instances do not collide
([`logos-delivery-demo` `src/DeliveryDemoBackend.cpp:312-317`](https://github.com/logos-co/logos-delivery-demo/blob/d4aa7c4a2aeda074310df07454ac25c8555fa716/src/DeliveryDemoBackend.cpp#L312-L317)),
so a user forwarding ports on their router has to find each one in a different
app. A dependency of a dependency is worse: an app on delivery must also follow
RLN, which delivery depends on, as the delivery demo does by tracking RLN
membership changes itself
([`src/qml/Main.qml:175-190`](https://github.com/logos-co/logos-delivery-demo/blob/d4aa7c4a2aeda074310df07454ac25c8555fa716/src/qml/Main.qml#L175-L190)),
or leave its users unable to send with no explanation, as the chat app does,
having no RLN view at all. RLN needs a membership acquired and funded before
anything works, which no app developer building on delivery should have to guide
a user through. An app developer cannot reasonably be asked to handle the health
and configuration of every module beneath their own; the standard makes it the
host's job, done once, for every module
([Presenting health and managing modules](#presenting-health-and-managing-modules)).

**Configuration is fixed once the service starts.** A running module's
configuration cannot be changed without unloading it or recreating its node,
except for the storage module's log level; the delivery module cannot be
reconfigured at all. No two modules name the same setting the same way, whether
a listening port, port mapping, or the network, and the settings of a network
often live in an application's metadata or an environment variable rather than
in the module
([Appendix, section 3](../appendix/core-module-patterns.md#3-configuration)).

None of this is new capability. The libraries already compute connection status,
peer counts, reachability, and sync state; the modules already ship network
presets and default data directories; the Logos Core draft already defines how a
module receives and applies configuration. The work is to expose it the same way
in every module, and to stop modules starting one another.

## 🏗 Design Rationale

### Present and desired

The table below sets each problem against what the standard changes. The
appendix records each present behaviour with its source.

| Area                                  | Present                                                                                                                                                                                                                                                                                                                                    | Desired                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Who starts a core module              | Its first consumer: `chat_ui` → `chat_module.init` → `delivery_module.createNode` and `start` → `rln_module.start` → `rln_lez_module.use_network`; `blockchain_ui` on the user's Start; `lez_explorer_ui` writes a sequencer configuration and starts it; the package downloader and `storage_ui` both call `init` and `start` on storage. | The module itself, when Logos Core loads it ([#22](#f-22)). No module or application calls another's lifecycle ([#36](#f-36)).                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| Configuration needed to start         | A JSON object only the caller can build (delivery), a YAML file path (Logos Blockchain), a configuration file path and a funding key (LEZ), registries and epochs (RLN). Storage alone starts from its own defaults.                                                                                                                       | None. The module ships a default configuration for each Logos network and starts on the default one ([#23](#f-23), [#24](#f-24)).                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Which network                         | Whatever the first caller asked for. `delivery_module.createNode` runs once per process, so a second consumer either adopts the node blind or fails; `chat_ui` warns "Delivery network unknown".                                                                                                                                           | The module's default: the current Logos network, today the 0.4 testnet ([#24](#f-24)). An operator may change it, but before mainnet that mostly means loading another version of the module rather than switching network ([Network identity](#network-identity-and-logos-networks)). Each module reports the networks it serves under a global identifier ([#12](#f-12)); a consumer checks the dependency serves the one it expects and, if not, warns that the network is wrong and directs the user to fix it, rather than reconfiguring the dependency ([#37](#f-37)). |
| Pointing a consumer at its dependency | An address in the consumer's configuration: RLN's LEZ sequencer URL, the LEZ node's Logos Blockchain HTTP URL.                                                                                                                                                                                                                             | The module itself, reached through Logos Core in the same runtime or a paired one ([#38](#f-38)).                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Health                                | A vocabulary per module; free-text errors; failures logged rather than reported; RLN alone says when a user has to act.                                                                                                                                                                                                                    | One status: state, health, and the issues behind it, each classed by what a user does about it, with peer, reachability, and sync summaries ([#3](#f-3) to [#11](#f-11)).                                                                                                                                                                                                                                                                                                                                                                                                    |
| Changing configuration                | Recreate the node (`destroy`, `init`, `start` on storage), or restart it with a new file path; delivery cannot be reconfigured at all.                                                                                                                                                                                                     | Read the value in force, change it, and have it applied in place or by restarting the service, as the operator allows, without unloading the module ([#28](#f-28) to [#32](#f-32)).                                                                                                                                                                                                                                                                                                                                                                                          |
| Shared settings                       | Ports, port mapping, and the network named differently by every module, and often only in a UI's metadata or an environment variable.                                                                                                                                                                                                      | One set of common fields with the same names and meaning in every module ([#19](#f-19) to [#21](#f-21)).                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |

### The messaging stack, before and after

The longest chain of modules starting one another is the messaging stack, and it
shows each part of the standard at work.

**Today.** When the chat app opens, it calls `chat_module.init` with the preset
`logos.test`
([`logos-chat-ui` `src/ChatBackend.cpp:233-301`](https://github.com/logos-co/logos-chat-ui/blob/b3d5ed348d427d001bdda376d25c556fa7f9d6c5/src/ChatBackend.cpp#L233-L301)).
The chat module calls `delivery_module.createNode` with a configuration naming
that preset, and then `start`
([`logos-chat-module` `rust-lib/src/actions.rs:385-466`](https://github.com/logos-co/logos-chat-module/blob/1e47ddce843b5ff387c4c441d432803ba34c5f20/rust-lib/src/actions.rs#L385-L466)).
`createNode` resolves the RLN registries of the preset from a table in the
delivery module and calls `rln_module.start` with them
([`logos-delivery-module` `src/delivery_module_plugin.cpp:1555-1622`](https://github.com/logos-co/logos-delivery-module/blob/7e380543e7d491719ca9f2c329290dd7c22eb13e/src/delivery_module_plugin.cpp#L1555-L1622)).
The RLN module takes the network from the registry identifier, `testnet`, and
calls `rln_lez_module.use_network("testnet")`
([`logos-rln-module` `rust-lib/src/provider.rs:183-200`](https://github.com/logos-co/logos-rln-module/blob/30155f96883444a3268df75715a6408dc614e50b/rust-lib/src/provider.rs#L183-L200)),
which maps it to the sequencer URL `https://testnet.lez.logos.co/` from a table
of its own
([`logos-rln-lez-module` `rust-lib/networks.json`](https://github.com/logos-co/logos-rln-lez-module/blob/a8b98302913a9822aacdd0851784b3cf12c31aac/rust-lib/networks.json#L1-L25)).
Four modules hold a copy of what the Logos testnet is, and each is started by
the one before it. If another module created the delivery node first, chat joins
it without knowing its network
([`logos-chat-ui` `src/qml/ChatUi/DeliveryNotice.qml:5-12`](https://github.com/logos-co/logos-chat-ui/blob/b3d5ed348d427d001bdda376d25c556fa7f9d6c5/src/qml/ChatUi/DeliveryNotice.qml#L5-L12)).
If the user holds no RLN membership, delivery reports RLN ready and sends fail
([`logos-delivery-module` `docs/pages/rln.md:69-73`](https://github.com/logos-co/logos-delivery-module/blob/7e380543e7d491719ca9f2c329290dd7c22eb13e/docs/pages/rln.md#L69-L73)).

**Under the standard.**

1. Logos Core loads the LEZ node, RLN, delivery, and chat modules, and each
   starts its own service on the default Logos network, `logos.test` (a name
   that may need to carry its version, such as `logos.test.0.4.0`, an
   [open question](#open-network-name-version)). None calls another's lifecycle
   or configuration.
2. The LEZ node follows the zones its defaults list for `logos.test`. The RLN
   module's own presets list the registries of `logos.test`; it reaches the LEZ
   node through its module dependency and calls `check_network` with the
   identifier of each registry's zone and the zone as its parameters. If the
   node does not follow the zone, because the user's LEZ node runs on a
   Raspberry Pi with other zones configured, the answer is `addable`, and RLN
   reports `dependency_network_mismatch`, class `dependency`, action `manage`,
   naming the LEZ node module, with a message saying which zone it needs. RLN
   asks the node for the zone with `request_network`, which changes nothing on
   the node: the node reports a `network_requested` issue, which Basecamp shows
   for the node, local or remote, and its operator opens the LEZ node's
   management view, not the RLN or chat one, and approves it with `add_network`
   or declines it. Had the node read another Logos Blockchain network, the
   answer would be `switch_required`, with the same issue. RLN does not try to
   configure the LEZ node.
3. If the user holds no membership, RLN reports a `setup` issue; the management
   view the user opens for RLN reads RLN's status and shows what is missing.
   Delivery reports a `dependency` issue naming RLN, and its sends fail with an
   error carrying the RLN issue code ([#39](#f-39)).
4. The chat module checks that the delivery module serves the delivery network
   of `logos.test`, and reports `dependency_network_mismatch` if it does not.
   The chat app reads the chat module's status and, following the `dependency`
   issues down, shows the user one message: finish setting up RLN, with a button
   that opens the membership view.
5. An operator who wants the delivery node to accept incoming connections reads
   the `not_reachable` issue, opens the delivery module's settings, and turns on
   port mapping. The change is applied by restarting the delivery node in place;
   chat stays loaded and sees the delivery status go from `restarting` to
   `running`.

### What a user does about an issue

The health of a service is `ok`, `degraded`, or `unavailable`, and the reasons
for anything short of `ok` are issues. Each issue says what kind of problem it
is and what a user should do about it, so an application can tell a user the
right thing without knowing the module:

- **`setup`**: the service has not been set up for use yet, and a user has to
  act in the module's management view, such as acquiring an RLN membership or
  unlocking a keystore. Nothing is wrong; something is missing.
- **`configuration`**: the configuration in force cannot work, such as a port
  already in use, and an operator changes it in the management view.
- **`network`**: the service cannot reach the network it serves, or the network
  cannot reach it. A user checks their internet connection first, before
  changing anything. Where the cause is on the device, such as a port nobody can
  reach from outside, the action is to manage it instead.
- **`dependency`**: a module it depends on is unavailable, unhealthy, or on
  another network, and the issue names that module so an application can follow
  the chain to its cause.
- **`internal`**: anything else. A user retries or restarts the service, and
  reports it if it persists.

The `action` of an issue is what the application asks the user to do: `wait`,
`check_connectivity`, `manage`, `restart`, or `report`. An issue whose action is
`manage` sends the user to a management view for the module, which the user
chooses among the views that declare they manage it
([Presenting health and managing modules](#presenting-health-and-managing-modules));
the module names no view. The view reads the module's status, and the module's
own API, to show what needs doing. The Bitcoin, Monero, and Zcash wallets
already hand a user over to the node app this way, with an intent such as
`bitcoin.node.configure`
([Appendix, section 2.3](../appendix/core-module-patterns.md#23-who-starts-and-configures-whom)).
`impact` says what the issue does to the service's health: `degraded` while the
service still does its main work, `unavailable` while it cannot, and `none` for
a notice that needs the operator but leaves the service as it is, such as a
consumer's request for a network.

- **EVM modules**: `eth_rpc_module`'s verified proxy status, whose closed sets
  of `state` and `action` (`none`, `wait`, `install_or_load`,
  `open_verified_proxy`, `restart_or_reload`) are the one existing vocabulary
  that tells a caller what to do
  ([`logos-evm-eth-rpc-module` `rust-lib/src/verdict.rs:28-107`](https://github.com/logos-co/logos-evm-eth-rpc-module/blob/9590ff37ab4a93f579fb71a3de35cff9139633ac/rust-lib/src/verdict.rs#L28-L107)).
- **RLN modules**: membership state `unknown` with a provisioning step such as
  `awaiting_funding`, which distinguishes setup from failure, and error classes
  `not_ready`, `transient`, `budget_exhausted`, and `permanent`
  ([`logos-rln-module` `rust-lib/rln_module.lidl:14-41`](https://github.com/logos-co/logos-rln-module/blob/30155f96883444a3268df75715a6408dc614e50b/rust-lib/rln_module.lidl#L14-L41)).
- **Bitcoin and Zcash node modules**: an aggregate verdict of `ok`, `degraded`,
  or `offline`, from which the three health values are drawn.

A small set of issue codes is shared, so that the same condition reads the same
in every module ([#7](#f-7)): no peers, not reachable from outside, syncing, a
stalled sync, a disabled service, a port in use, and the dependency conditions.
Everything else is the module's own code, documented with its class and action.

The table below shows, for typical situations, what is reported, what the user
is asked to do, and where the person or view acting finds what it needs. Codes
in italics are examples of a module's own codes.

| Situation                                       | Reported by                                  | Issue, class                                                          | Impact                                   | Action               | What the user does                                                                                   | Where the information comes from                                                                 |
| ----------------------------------------------- | -------------------------------------------- | --------------------------------------------------------------------- | ---------------------------------------- | -------------------- | ---------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| The user has no RLN membership                  | `rln_module`                                 | *`membership_missing`*, `setup`                                       | `unavailable`                            | `manage`             | Opens the RLN management view and acquires a membership                                              | The view reads RLN's status and RLN's own API                                                    |
| Delivery cannot send for want of RLN            | `delivery_module`                            | `dependency_unavailable`, `dependency`, naming `rln_module`           | `unavailable`                            | `manage`             | Is sent to RLN, as in the row above                                                                  | Delivery's issue names RLN; RLN's status gives the cause                                         |
| Chat cannot work because delivery cannot        | `chat_module`                                | `dependency_unavailable`, naming `delivery_module`                    | `unavailable`                            | `manage`             | The chat app follows chat to delivery to RLN, and shows one message: set up RLN                      | Each module's status, one link at a time                                                         |
| Delivery is on another network than chat needs  | `chat_module`                                | `dependency_network_mismatch`, naming `delivery_module`               | `unavailable`                            | `manage`             | Opens delivery's management view, and switches network or loads the module version for the right one | Chat's issue message says which network it needs; delivery's status lists the networks it serves |
| The LEZ node does not follow the zone RLN needs | `rln_module`, and the LEZ node once RLN asks | `dependency_network_mismatch` on RLN; `network_requested` on the node | `unavailable` on RLN; `none` on the node | `manage`             | The node's operator opens the node's management view and adds the zone, or declines                  | The request's message on the node says which zone, and who asked                                 |
| No other node can connect to the delivery node  | `delivery_module`                            | `not_reachable`, `network`                                            | `degraded`                               | `manage`             | Turns on port mapping, or forwards the port                                                          | The peer summary's reachability; the port in the configuration                                   |
| The node has no peers                           | any peer-to-peer module                      | `no_peers`, `network`                                                 | `unavailable`                            | `check_connectivity` | Checks the internet connection                                                                       | The peer summary                                                                                 |
| A configured port is taken                      | `storage_module`                             | `port_unavailable`, `configuration`                                   | the module's                             | `manage`             | Changes the port in the management view                                                              | The configuration in force                                                                       |
| The node is catching up                         | the Logos Blockchain module                  | `syncing`, `network`                                                  | the module's                             | `wait`               | Waits                                                                                                | The sync summary                                                                                 |
| The node stopped making progress                | the LEZ node                                 | `sync_stalled`, `internal`                                            | `unavailable`                            | `report`             | Restarts it, and reports it if it persists                                                           | The sync summary                                                                                 |
| An RPC provider's API key is not set            | `eth_rpc_module`                             | *`api_key_missing`*, `setup`                                          | `unavailable`                            | `manage`             | Sets the key in the module's management view                                                         | The secrets the configuration schema lists, with whether each is set                             |
| The service crashed                             | any module                                   | state `failed`, with an issue of its own, `internal`                  | `unavailable`                            | `restart`            | Restarts the service                                                                                 | The status                                                                                       |
| The operator turned the service off             | any module                                   | `service_disabled`, `configuration`                                   | `unavailable`                            | `manage`             | Turns it back on                                                                                     | The configuration's `enabled` field                                                              |

A management view needs no hint of where to start: the module it manages reports
its own issues. The one case where the information sits elsewhere is a network
another module needs, which only that module knows. It says so in its issue
message and, by asking the dependency with `request_network`, puts the request
where the dependency's operator sees it.

### The status is now; history is the caller's

The status says how the service is now, and its change event says when that
changes ([#11](#f-11)). The module keeps no record of its past health: no log of
issues raised and cleared, no uptime history. A caller that wants a history,
such as a monitor charting a node's peers over a day or an operator asking when
a node last lost its peers, keeps one from the change events. Because every core
module reports the same record through the same event, that journal is the same
code for every module, and belongs in shared infrastructure, such as Logos Core
or Basecamp, rather than in each module
([Soft Requirements](#soft-requirements)).

### Presenting health and managing modules

> **This part may not belong in this RFP.** It concerns Basecamp, `logosctl`,
> and the package catalogue rather than the core modules, and may be extracted
> into an RFP of its own depending on feedback. It is kept here because it is
> what the standard status and management functions are for.

The standard status exists so that `logosctl` and Basecamp can show the health
of every core module in one place, without knowing any of them in advance, and
so that an app developer no longer has to
([Why This Matters](#-why-this-matters)): an app shows its own state and, for
the core modules beneath it, at most a pointer to the host's view of them.

- `logosctl` gains a command that lists every core module the daemon runs with
  its state, health, and issues, and can follow their changes. Including the
  modules of paired runtimes lets an operator check, and with the grants, manage
  a node on another device without logging in to it, which is wanted but less
  pressing than in Basecamp.
- Basecamp shows the overall health of the core modules in its system tray, and
  each module's in its Module Inspector, which today shows only whether a module
  is loaded
  ([Appendix, section 7.6](../appendix/core-module-patterns.md#76-basecamp)).
  How each is drawn, its colour, icon, and the action offered, follows from the
  values the standard fixes: the health, the state, and each issue's class and
  action. The module's own words are limited to the short message of each issue,
  shown as text. Modules of paired runtimes are shown too, marked as remote,
  since a user whose delivery and LEZ nodes run on a home server wants to see
  them where they see the rest.

When a module is not set up, or needs managing, the user wants to open a view
that fixes it. Basecamp therefore offers a **Manage** action on every core
module in the tray and the inspector, whatever its health: a healthy module can
be managed too. Any developer can build a view that manages a core module, so
the module does not name one. Instead:

1. A UI package declares, in its catalogue metadata, the modules it can manage,
   by name, or that it can manage any module implementing the standard, as a
   generic settings view built on the configuration schema would.
2. On Manage, Basecamp opens the user's default view for that module if one is
   set. Otherwise it invites the user, in a modal, to pick one of the installed
   views that declare they manage the module, or to look in the catalogue for
   one to install, and to make the choice the default. The user can reset a
   default later.
3. The view opens with the module and whether it is remote, and reads the
   module's status to see what needs doing.
4. The view requests the operations and administrative categories of that module
   from Logos Core, under its capability authority, and the user approves the
   grant, once, as for any other permission; for a remote module, the grant is
   the remote runtime's to give.

The Bitcoin, Monero, and Zcash wallets show the shape of it already: they hand
the user over to the node app through an intent the node app provides, such as
`bitcoin.node.configure`
([Appendix, section 2.3](../appendix/core-module-patterns.md#23-who-starts-and-configures-whom)).
What the standard adds is that the declaration is made in the catalogue, so a
view can be found before it is installed, and that the user chooses among
several.

### Overlap with a wallet provider standard and other calls from one UI to another

The Manage action is one case of a wider pattern: a UI asks the host for "a UI
that can do X on module Y", and the user, not the caller, decides which
installed UI answers. Managing RLN is X = manage, Y = `rln_module`.

An application that needs a transaction approved and signed is in the same
position, one layer above the wallet module's own API
([RFP-028](https://github.com/logos-co/rfp/blob/9f755b432f01cc99498e42e8511db2f6fef512ca/RFPs/RFP-028-lez-wallet-api.md)).
Today each wallet UI ships its own kit for it. Evice Labs' Wallez, for example,
gives applications a QML kit whose `provider.proposeContractCall(...)`
([`e-wallet-kit` `Provider.qml:458-493`](https://github.com/evice-labs/e-wallet-kit/blob/8217f93680cea38319b77a2ae2347ffa5b207b05/Provider.qml#L458-L493))
raises Wallez's approval modal
([`e-wallet` `qml/state/ApprovalManager.qml:105-150`](https://github.com/evice-labs/e-wallet/blob/5fba9376719d472b6b6257ffe5b1c809cecf3783/qml/state/ApprovalManager.qml#L105-L150));
on approval Wallez signs and broadcasts, and the application polls for a
transaction hash or a rejection
([`e-governance` `qml/state/DaoBridge.qml:160-215`](https://github.com/evice-labs/e-governance/blob/6c560a19de3bd78a9775e0df978c21dbda6ae365/qml/state/DaoBridge.qml#L160-L215)).
The kit reaches its own wallet module by name
([`Provider.qml:95`](https://github.com/evice-labs/e-wallet-kit/blob/8217f93680cea38319b77a2ae2347ffa5b207b05/Provider.qml#L95)),
and its methods, statuses, and handshake are its own, so the application picks
the wallet, not the user, and an application integrates each wallet separately.
Ethereum solved the same problem with one provider interface that wallets
implement, [EIP-1193](https://eips.ethereum.org/EIPS/eip-1193), and a way for an
application to discover the installed wallets so that the user picks one,
[EIP-6963](https://eips.ethereum.org/EIPS/eip-6963). RFP-028 needs the same: it
requires the user's approval of a spend call, presented with what the
transaction does
([`RFP-028` `:476-479`](https://github.com/logos-co/rfp/blob/9f755b432f01cc99498e42e8511db2f6fef512ca/RFPs/RFP-028-lez-wallet-api.md#L476-L479)),
lists an approval surface among its platform dependencies
([`:666-668`](https://github.com/logos-co/rfp/blob/9f755b432f01cc99498e42e8511db2f6fef512ca/RFPs/RFP-028-lez-wallet-api.md#L666-L668)),
and leaves open how an approval reaches the user
([`:682-683`](https://github.com/logos-co/rfp/blob/9f755b432f01cc99498e42e8511db2f6fef512ca/RFPs/RFP-028-lez-wallet-api.md#L682-L683)).

What the two share is what [pm-5](#pm-5) to [pm-8](#pm-8) define for Manage:

- **A declaration in the catalogue** of what a UI can do and for which modules:
  "manages `rln_module`", or "approves LEZ transactions".
- **The user's choice** among the installed UIs that declare it, or one found in
  the catalogue, with a default the user can set and reset.
- **A hand-over of context**: the module and whether it is remote, for Manage;
  the transaction and what it does for a wallet.
- **Grants obtained through Logos Core** by the UI that answers, approved by the
  user.

What differs is that a wallet request is a call, not a hand-over. Manage opens a
view and expects nothing back. An application asking a wallet waits for an
answer, approved with a transaction hash, rejected, or cancelled; can ask its
status and cancel it; and needs the wallet to show the user faithfully what the
request does. It must also reach a user when the caller is headless, or when the
wallet runs on another device, which RFP-028 leaves open.

The declaration and choice of a UI ([pm-5](#pm-5), [pm-6](#pm-6)) are therefore
better defined once, keyed by what the UI can do, with manage the first such
capability ([pm-9](#pm-9)), so that a wallet provider standard, and any other
request from one UI to another, reuses them rather than defining its own. The
wallet provider standard itself, its request methods, statuses, and errors,
ideally aligned with RFP-028's method names and error categories, is not part of
this RFP, and may suit a LIP written with the teams building wallet UIs. Where
the shared mechanism is specified is an [open question](#open-ui-capabilities).

### Network identity and Logos networks

A consumer can only check that its dependency serves the network it expects if
both name networks the same way. The standard gives every network a module
serves an identifier, a string, and the calls that take or return one are the
same whatever the network.

For a blockchain, the identifier is a chain identifier in the
`namespace:reference` form of
[CAIP-2](https://standards.chainagnostic.org/CAIPs/caip-2), which
`eth_rpc_module` already follows in keying chains by chain identifier. The
chains with a registered CAIP-2 profile use it: Bitcoin `bip122`, EVM chains
`eip155`, and Monero `monero`. Zcash has none, and takes `zcash` with the same
rule as Bitcoin and Monero, the first 32 hexadecimal characters of its genesis
block hash. A LEZ zone takes the CAIP-2 chain identifier that
[RFP-027](./RFP-027-lez-node-api.md) proposes
([logos-co/rfp#205](https://github.com/logos-co/rfp/pull/205)), and the standard
assumes the Logos Blockchain will define one in the same form, in its node API
([logos-co/ecosystem#219](https://github.com/logos-co/ecosystem/issues/219)).
That gives a cross-chain module, such as an atomic swap or a multi-chain wallet,
one way to check that it reaches the right chain through whichever module serves
it.

For a network that is not a blockchain, such as a delivery or storage network,
the identifier is a string its protocol defines. Whether one is needed at all is
left to the implementers: the Logos network name with its version, and, for
delivery's RLN, the LEZ chain identifier of the registries' zone, may be enough
to tell a consumer it reaches the right network, or the protocol may define a
value of its own, derived from what decides whether two of its nodes
interoperate, such as the delivery cluster.

Two modules on the same Logos network therefore serve different network
identifiers, and a consumer ships, in its own presets, the identifier it expects
of each dependency on each Logos network, as the delivery module ships RLN
registry identifiers today.

The Logos network a module runs on is named the same way in every module:
`logos.test`, `logos.dev`, and so on, the names delivery and storage already
share. It is what a deployment chooses once, and what each module maps to its
own settings.

Each module defaults to the current Logos network, today the 0.4 testnet. An
operator may change it when the module starts, but running on another network
takes software compatible with it and bootstrap nodes to join it, which a module
ships only for the networks it supports. Until the choice is between a mainnet
and a testnet, changing network mostly means loading another version of the
module. What a consumer is expected to do in the meantime is warn that its
dependency is on the wrong network and direct the user to the right one, not
move the dependency.

When a dependency does not serve the network a consumer expects, what the
consumer needs to know is what an operator can do about it, so that is what the
check answers:

- **`served`**: the dependency serves it.
- **`addable`**: the dependency can serve it alongside the networks it serves,
  without disturbing the consumers of those: a LEZ node asked for a zone of the
  Logos Blockchain network it reads, which it starts following, or
  `eth_rpc_module` asked for an EVM chain it has no RPC provider for, which an
  operator adds.
- **`switch_required`**: the dependency can serve it only in place of the
  network it serves, which every other consumer of the dependency relies on: a
  Bitcoin node on mainnet asked for testnet4, a delivery node on `logos.test`
  asked for `logos.dev`, or a LEZ node asked for a zone of another Logos
  Blockchain network.
- **`unsupported`**: the dependency never serves it, and the consumer's
  expectation or its choice of dependency is wrong.
- **`unknown`**: the dependency cannot tell yet, as a LEZ node that cannot reach
  its Logos Blockchain node to learn its chain identifier.

A module serves another network by adding it alongside those it serves, by
switching to it, or either, and implements `add_network`, `switch_network`, or
both, as it can. Each takes a list of networks, each with its identifier and the
parameters the module needs to serve it, in a form the module documents: the
zone for a LEZ node, from which it recomputes an identifier that is a hash
rather than trust it; an RPC provider URL for an EVM chain, whose chain
identifier can be any the provider serves; bootstrap addresses or a discovery
tree for a peer-to-peer network. Nothing about the form is discovered at run
time: a management view, or a consumer asking for a network, knows the module it
calls and so what its parameters are. Credentials, such as the RPC provider's
API key, are set apart, through `set_service_secret`.

A consumer does not add a network to its dependency, but it may ask for one. A
LEZ wallet that needs a channel the LEZ node does not follow, or RLN a
registry's zone, calls `request_network`, a user function that changes nothing:
the dependency records the request and reports it as an issue of its own, so
that its operator sees it wherever the dependency's health is shown, local or
remote, and approves it with `add_network` or declines it, in the dependency's
management view rather than the consumer's. This is the confirm-or-deny step a
dependency on another device needs, where the consumer cannot reach its
configuration at all.

### Starting on load

Under the standard a core module starts its service when it is loaded, with the
configuration it last ran with or, the first time, its shipped default for the
default Logos network. Loading a module is the decision to run it. This is what
the Logos Core draft does through its orchestration module, which realises a
deployment's modules and recovers them, and what the specification expects of a
module with a package default configuration
([`spec-module-configuration.md:123-146`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-configuration.md#L123-L146)).
Until Logos Core implements it, the module starts its service when its context
is ready, as the RLN modules and `verified_proxy_module` already do
([Appendix, section 2.1](../appendix/core-module-patterns.md#21-what-a-module-does-when-it-is-loaded)).

<a id="open-who-starts"></a>**Open question: does Logos Core start the service,
or does the module?** Two models meet the requirement that no consumer starts a
core module ([#22](#f-22)). In the first, Logos Core loads the module and then
starts its service, through a start and stop the module exposes to the runtime
alone; the runtime then knows when the service runs, restarts it after a failure
under its restart policy, and restarts it to apply a configuration that needs
it, so restart and recovery are managed in one place for every module. In the
second, the module starts its service itself when loaded, and restarts it itself
([#30](#f-30), [#34](#f-34)); this works with today's Logos Core but leaves each
module to implement recovery on its own. The first is preferred, for the
management it allows, and matches the draft's orchestration module and its
`recover_module`
([`spec-module-runtime.md:3629-3673`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-runtime.md#L3629-L3673)).
The Logos Core maintainers are asked to decide, and whether the second serves
until the first is implemented. Either way, the requirements on what a module
does once its service runs are the same. Whether a deployment loads a core
module at start-up, before any app needs it, is Logos Core's and Basecamp's
decision
([logos-basecamp#275](https://github.com/logos-co/logos-basecamp/issues/275)),
and outside this RFP.

A service a user has not set up still starts. It reports what is missing as a
`setup` issue, rather than refusing to load or waiting for a call, so that an
application can show the user what to do. A user who does not want the service
to run turns it off with the common `enabled` setting; the module stays loaded
and reports the service as `disabled`.

### Configuration is set by the management view, held by the runtime, and shaped by the standard

The Logos Core draft makes a module's configuration a single value, checked
against a schema the module declares, held by the runtime, delivered at
initialisation and never as a file path, and changed by staging a new value and
then applying it on an explicit request: live through a hook, for a module that
declares live reconfiguration, and otherwise at its next start
([`spec-module-configuration.md:42-59`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-configuration.md#L42-L59),
[`:216-225`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-configuration.md#L216-L225),
[`:281-288`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-configuration.md#L281-L288)).
The runtime holds the value but does not choose it: it comes from a package
default, a deployment's provisioning, or an authorised update
([`:130`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-configuration.md#L130)).
Under this standard the update is made by the module's management view, which
the user chooses and which holds the administrative grant
([Presenting health and managing modules](#presenting-health-and-managing-modules));
no consumer module and no application the module serves sets it. It defines the
operations on it in Runtime Control, each authorised separately, and none that a
configuration change may use to start, stop, or grant anything
([`:56-59`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-configuration.md#L56-L59)).
The standard keeps to that model: a core module's configuration is one value,
whole rather than patched, with a revision; it carries no credentials and no
grants; and applying it either succeeds or leaves the previous value in force.

What the draft leaves to each module, the standard fills: the fields core
modules share ([#19](#f-19)), which fields a module can apply live and which
need its service restarted ([#18](#f-18)), and a way to apply a change that
needs a restart without unloading the module. A core module restarts its
service, not itself: the module stays loaded and its consumers keep their
routes, and the status shows the service `restarting`. Whether that is allowed
is the operator's choice on each change, so that no one drops a node's
connections without meaning to.

<a id="open-config-operations"></a>**Open question: where the configuration
operations live.** The draft defines the configuration operations in Runtime
Control, not in a module's contract, and Logos Core implements neither today: a
module receives only its path, instance identifier, and persistence directory
([`logos-liblogos` `docs/spec.md:171-186`](https://github.com/logos-co/logos-liblogos/blob/af19e519c9b579a1dab86e8dc3960925fc28b526/docs/spec.md#L171-L186)).
This RFP therefore defines the operations as methods of the operations and
administration contracts ([#28](#f-28) to [#32](#f-32)), with the semantics of
the draft's `get_configuration`, `update_configuration`, and
`apply_configuration`. Once Logos Core implements them, should the module's
methods give way to Runtime Control, with the module declaring its schema as its
configuration schema binding and implementing the apply hook, or remain as the
module-level view of them? The Logos Core maintainers are asked to decide.

<a id="open-config-intent"></a>**Open question: why the runtime holds
configuration.** The draft states that the runtime owns each module instance's
configuration state
([`spec-module-configuration.md:45`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-configuration.md#L45)),
but not why. What this standard relies on is narrower: a module starts with its
configuration without a consumer supplying it, and only its management view
changes it. Readings of the draft's intent include delivering configuration
without configuration files; one point where every read and change is
authorised; keeping the value across restarts and reloads, and refusing to start
a module without a valid one; and leaving a remote module's configuration with
its owner. Which of these it intends decides whether a module may keep its
configuration itself, as every core module does today, once Logos Core
implements the draft, and bears on where the configuration operations live
([open question](#open-config-operations)). The Logos Core maintainers are asked
to state it.

### Function categories

Every function belongs to one of three categories, each its own interface
contract, so a deployer grants a category as a whole or any single function in
it ([#40](#f-40)):

- **User** (`core_status`): the status, its change event, the network check, and
  the network request. Every application and consumer module needs it; it
  discloses nothing a user of the service should not see, counts rather than
  peer addresses and no external address, and changes nothing: a network request
  waits for the operator.
- **Operations** (`core_operations`): the peer list, which holds other
  operators' addresses, and the configuration schema and value, which hold this
  device's. They change nothing, and a deployer grants them to its monitoring
  and settings views.
- **Administrative** (`core_admin`): changing the configuration, setting a
  secret, adding or switching networks or declining a request for one,
  restarting the service, and resetting its data. They are for the device's
  operator alone.

This is the split [RFP-027](./RFP-027-lez-node-api.md) makes for the LEZ node,
and that `logos-peering` makes for its own management methods, read-only for a
remote caller and read-write for the local operator
([`docs/api.md:22-32`](https://github.com/logos-co/logos-peering/blob/e7e6f300e38ccf870f3c2d5cdcab24ca08bc6016/docs/api.md#L22-L32)).

### Relation to the LEZ node API

[RFP-027](./RFP-027-lez-node-api.md) defines the LEZ node module's own API, and
leaves how a module is started and configured open, pending the pattern Logos
Core sets for every module. This RFP is that pattern for core modules. Its
`start_node`, `stop_node`, `query_settings`, and `reset_storage` give way to the
standard's starting on load and configuration operations; following a zone,
which its current draft adds, is the standard's `add_network`; its peer count
and peer list are the standard's peer summary and peer list; and its
`query_status`, which carries LEZ-specific detail such as the stall reason and
peer zones, remains alongside the standard status, whose sync summary and issues
it feeds.

### Open questions

What this RFP leaves for the core module and Logos Core maintainers to settle:

- **Where the configuration operations live**
  ([open question](#open-config-operations)): module contract or Runtime
  Control.
- **Why the runtime holds configuration**
  ([open question](#open-config-intent)): the intent of the draft, and whether a
  module may keep its configuration itself once the draft is implemented.
- **Who starts the service** ([open question](#open-who-starts)): Logos Core
  after loading the module, which is preferred, or the module itself.
- **Whether presenting health and managing modules belongs here**
  ([Presenting health and managing modules](#presenting-health-and-managing-modules)):
  or in an RFP of its own.
- **Network identifiers for delivery and storage** ([#13](#f-13)): whether the
  Logos network name with its version, and the LEZ chain identifier where RLN is
  involved, are enough, or each protocol defines a value of its own; left to the
  implementers. The Logos Blockchain's CAIP-2 chain identifier is assumed to
  come from its node API
  ([logos-co/ecosystem#219](https://github.com/logos-co/ecosystem/issues/219)),
  and neither it nor LEZ has a registered CAIP-2 namespace yet.
- **Several zones in one LEZ node**
  ([Network identity and Logos networks](#network-identity-and-logos-networks)):
  the current draft of [RFP-027](./RFP-027-lez-node-api.md) has one node follow
  several zones, which a LEZ node serves with `add_network`. Were it one module
  instance per zone instead, it would implement `switch_network` only, and
  following another zone would need Logos Core to run several instances of the
  module.
- <a id="open-network-name-version"></a>**Versioned Logos network names**
  ([#20](#f-20)): whether `logos.test` becomes `logos.test.0.4.0`, so that the
  name tells apart testnets that successive releases of the modules join, as the
  0.4 testnet is today, and a consumer that expects one can tell a dependency on
  another.
- <a id="open-ui-capabilities"></a>**A shared mechanism for calls from one UI to
  another**
  ([Overlap with a wallet provider standard](#overlap-with-a-wallet-provider-standard-and-other-calls-from-one-ui-to-another)):
  whether the capability declaration and the user's choice of UI are specified
  here, in the RFP this part may be extracted into, or in a LIP that both this
  standard and a wallet provider standard use.
- **Choosing the Logos network for a whole deployment**
  ([Platform Dependencies](#-platform-dependencies)): whether Logos Core gives a
  deployment one setting that every core module's default follows.
- **Which modules hold the RLN registries** ([#36](#f-36)): the RLN module's
  presets, as proposed here, or delivery naming the registries it uses in each
  call.
- **Default ports** ([#21](#f-21)): the allocation across core modules.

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

"The module" below means a core module that implements the standard
([Who uses it](#who-uses-it)), and "the service" the long-lived service it runs
([Assumption A1](#a1-a-core-module-runs-one-service-and-the-standard-describes-that-service)).
The requirements under Functionality bind every module that implements the
standard; those under
[Presenting health and managing modules](#-presenting-health-and-managing-modules)
bind Logos Core, Basecamp, and `logosctl`. Where it cites what a module does
today, the appendix records the rest.

### Hard Requirements

#### Functionality

The CDDL under each function is indicative
([Assumption A4](#a4-the-api-is-defined-in-cddl-as-interface-contracts)): it
fixes what the method carries, while the requirements underneath it state what
is required. Each CDDL block defines one method, its request and response, or an
event.

##### Shared types

The types the three interface contracts share, in a supporting schema of their
own, since an interface reaches another document's types only through one
([`spec-module-interface.md:108-121`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-interface.md#L108-L121)).

```cddl
; -- identifiers and values --
; milliseconds since the Unix epoch
core.timestamp = uint64
; a module's runtime name, as Logos Core defines it: [a-z][a-z0-9_]*, at
; most 64 bytes (spec-module-runtime.md, section 1.3)
core.module_name = logos.runtime.module_name
; a network's identifier (#13): for a blockchain, its CAIP-2 chain
; identifier, a namespace of 3 to 8 characters from [-a-z0-9], ":", and a
; reference of 1 to 32 characters from [-_a-zA-Z0-9]; for any other network,
; a string its protocol defines
core.network_id = tstr .size (1..128)
; a Logos network, such as "logos.test" (#20)
core.network_name = tstr .size (1..64)
; a stable code naming one condition, shared (#7) or the module's own (#8)
core.issue_code = tstr .size (1..64)

; -- the service --
core.service_state =
    "starting" /
    "running" /
    "restarting" /
    "disabled" /
    "failed"

core.health = "ok" / "degraded" / "unavailable"

core.service_status = {
    state: core.service_state,
    health: core.health,
    issues: [* core.issue],
    networks: [* core.network],
    ? p2p: core.p2p_summary,
    ? sync: core.sync_summary,
    ; increases by one with every change to this record
    revision: uint64,
}

; -- issues --
core.issue_class =
    "setup" /
    "configuration" /
    "network" /
    "dependency" /
    "internal"

core.action =
    "wait" /
    "check_connectivity" /
    "manage" /
    "restart" /
    "report"

core.issue = {
    code: core.issue_code,
    class: core.issue_class,
    action: core.action,
    ; what the issue does to the service's health (#5); "none" for a notice
    ; that leaves it as it is, such as a network request
    impact: "none" / "degraded" / "unavailable",
    message: tstr .size (1..512),
    ; present when `class` is "dependency"
    ? dependency: core.module_name,
}

; -- networks --
; examples in #12
core.network = {
    ; such as "eip155:11155111" for Sepolia
    id: core.network_id,
    ; the Logos network it was configured from, such as "logos.test"
    ? name: core.network_name,
}

; what a dependency can do about a network (#14)
core.network_check =
    "served" /
    "addable" /
    "switch_required" /
    "unsupported" /
    "unknown"

; a network and the parameters the module needs to serve it, such as a LEZ
; zone or an EVM chain's RPC provider URL: deterministic CBOR under a CDDL
; rule the module documents (#14)
core.network_spec = {
    network: core.network_id,
    ? params: bstr .size (1..65536),
}

; -- the peer-to-peer node --
core.p2p_summary = {
    connectivity: "connected" / "limited" / "disconnected",
    inbound_peers: uint32,
    outbound_peers: uint32,
    reachability: "public" / "private" / "unknown",
    port_mapping: "mapped" / "failed" / "disabled",
}

; -- following a chain --
core.sync_summary = {
    state: "syncing" / "synced" / "stalled",
    ? height: uint64,
    ? target_height: uint64,
    ? tip_age_seconds: uint64,
}

; -- configuration --
core.config = {
    common: core.common_config,
    ; the module's own fields, as the deterministic CBOR encoding of the
    ; value its configuration schema declares (#17)
    module: bstr,
}

core.common_config = {
    ? enabled: bool,
    ? network: core.network_name,
    ? p2p: core.p2p_config,
    ? log_level: "error" / "warn" / "info" / "debug" / "trace",
}

core.p2p_config = {
    ? listen_address: tstr .size (1..256),
    ? ports: [* core.port_setting],
    ? port_mapping: "auto" / "upnp" / "nat_pmp" / "none",
    ? external_address: tstr .size (1..256),
    ? max_peers: uint32,
}

; 0 asks the operating system for a port
core.port_setting = {
    name: tstr .size (1..32),
    port: uint .size 2,
}

; -- errors --
core.error = {
    code: tstr .size (1..64),
    message: tstr .size (1..512),
    retry: "now" / "later" / "never",
    ; the issue that caused the failure, when one did (#39)
    ? issue: core.issue_code,
}
```

##### The standard contracts

1. <a id="f-1"></a>The module MUST implement the three interface contracts of
   this RFP, `core_status`, `core_operations`, and `core_admin`, declaring each
   in its schema's `_implements`, with the semantics defined here. The three
   contracts and their supporting schema MUST be published once, in one
   repository the Logos Core maintainers name, and every module MUST implement
   the same contract identities rather than a copy of its own. No module
   implements them today; the closest existing shape is the daemon modules'
   `status()`, `getConfig`, and `configure`
   ([Appendix, section 9](../appendix/core-module-patterns.md#9-gap-summary)).
2. <a id="f-2"></a>Every function of `core_status` MUST answer in every state of
   the service, including before it has started, while it starts or restarts,
   when it is disabled, and after it has failed, and MUST answer from state the
   module holds, without waiting on the service or the network. The Bitcoin,
   Monero, and Zcash daemon modules serve their status this way, from a sample
   their background thread takes every second; today the storage module answers
   "Storage context not initialized.", the Logos Blockchain module "The node is
   not running.", and the LEZ modules an empty string
   ([Appendix, section 4.6](../appendix/core-module-patterns.md#46-error-formats)).

##### Status

What any caller learns about the service: whether it runs, whether it is
healthy, and if not, why and what a user does about it.

- **Bitcoin, Monero, and Zcash daemon modules**: one `status()` record, the same
  record carried by a state-changed event, served without waiting on the node.
- **EVM modules**: `eth_rpc_module`'s closed sets of `state` and `action`
  ([What a user does about an issue](#what-a-user-does-about-an-issue)).
- **RLN modules**: membership states that separate a setup step from a failure.

```cddl
_interface = "core_status"

core_status.service_status_request = {}

core_status.service_status_response = {
    status: core.service_status,
} / {
    error: core.error,
}
```

Returns the state and health of the service, the issues behind them, and the
networks it serves.

03. <a id="f-3"></a>`service_status` MUST return a typed record carrying: the
    state of the service; its health; every issue in force; the networks it
    serves ([#12](#f-12)); for a module running a peer-to-peer node, the peer
    summary ([#9](#f-9)); for a module following a chain, the sync summary
    ([#10](#f-10)); and a revision that increases with every change to the
    record. When a state began or an issue arose is for the caller to track
    ([The status is now; history is the caller's](#the-status-is-now-history-is-the-callers)).

04. <a id="f-4"></a>The state MUST be one of: `starting`, from load until the
    service runs; `running`; `restarting`, while it restarts to apply a
    configuration ([#30](#f-30)) or on request ([#34](#f-34)); `disabled`, while
    the common `enabled` setting is false ([#27](#f-27)); and `failed`, when the
    service has stopped on an error it cannot recover from without a restart. A
    module whose service needs a user to set it up is `running`, with a `setup`
    issue ([#27](#f-27)).

05. <a id="f-5"></a>Health MUST follow from the state and the issues:
    `unavailable` when the state is other than `running`, or an issue whose
    impact is `unavailable` is in force; `degraded` when an issue whose impact
    is `degraded` is in force; and `ok` otherwise, an issue whose impact is
    `none` leaving health as it is. A caller reads why from the issues:
    `degraded` because of a `network` issue, or `unavailable` because of a
    `setup` one. The module MUST NOT report `ok` while its service cannot
    perform its main function. Today the delivery module reports RLN as `Ready`
    when no membership exists, and sends then fail
    ([`logos-delivery-module` `docs/pages/rln.md:69-73`](https://github.com/logos-co/logos-delivery-module/blob/7e380543e7d491719ca9f2c329290dd7c22eb13e/docs/pages/rln.md#L69-L73)),
    and the chat module's `health()` returns true whatever its state
    ([`logos-chat-module` `rust-lib/chat_module.lidl:166-169`](https://github.com/logos-co/logos-chat-module/blob/1e47ddce843b5ff387c4c441d432803ba34c5f20/rust-lib/chat_module.lidl#L166-L169)).

06. <a id="f-6"></a>Each issue MUST carry its code, its class, the action a user
    takes, its impact on health, and a message a user can read, as defined in
    [What a user does about an issue](#what-a-user-does-about-an-issue). An
    issue MUST NOT name a management view. An issue of class `dependency` MUST
    name the module it concerns, and a caller MUST be able to find the cause in
    that module's own status. A condition that has cleared MUST NOT remain
    listed.

07. <a id="f-7"></a>The module MUST report the conditions below, where they
    apply to its service, with these codes, classes, and actions, so that the
    same condition reads the same in every module:

    | Code                          | Class           | Action               | Impact        | Condition                                                                                                                                                                                        |
    | ----------------------------- | --------------- | -------------------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
    | `service_disabled`            | `configuration` | `manage`             | `unavailable` | `enabled` is false ([#27](#f-27))                                                                                                                                                                |
    | `no_peers`                    | `network`       | `check_connectivity` | `unavailable` | the node has no peer on the network it serves                                                                                                                                                    |
    | `few_peers`                   | `network`       | `check_connectivity` | `degraded`    | the node has fewer peers than it needs to work fully, a threshold the module documents                                                                                                           |
    | `not_reachable`               | `network`       | `manage`             | `degraded`    | other nodes cannot open a connection to this one ([#9](#f-9))                                                                                                                                    |
    | `port_unavailable`            | `configuration` | `manage`             | module's      | a configured port could not be bound                                                                                                                                                             |
    | `syncing`                     | `network`       | `wait`               | module's      | the service is catching up with its chain ([#10](#f-10))                                                                                                                                         |
    | `sync_stalled`                | `internal`      | `report`             | `unavailable` | the service has stopped making progress on its chain                                                                                                                                             |
    | `dependency_unavailable`      | `dependency`    | `manage`             | module's      | a dependency the service uses is not loaded, not running, or unhealthy                                                                                                                           |
    | `dependency_network_mismatch` | `dependency`    | `manage`             | module's      | a dependency does not serve a network the service needs of it; the message says which, and whether the dependency could add it, switch to it, never serves it, or cannot tell yet ([#37](#f-37)) |
    | `network_requested`           | `configuration` | `manage`             | `none`        | a consumer asked the service for a network ([#15](#f-15))                                                                                                                                        |

    Where the impact is the module's, it documents which applies.

08. <a id="f-8"></a>Every other condition the module reports MUST use a code of
    its own, and the documentation MUST list every code the module can report,
    with its class, action, and impact. A code MUST NOT change meaning between
    releases. The conditions the module detects today MUST be reported as issues
    rather than only logged or left to a caller to infer: among them, the RLN
    module's membership and keystore states as `setup` issues
    ([`logos-rln-module` `rust-lib/rln_module.lidl:218-260`](https://github.com/logos-co/logos-rln-module/blob/30155f96883444a3268df75715a6408dc614e50b/rust-lib/rln_module.lidl#L218-L260)),
    the delivery library's missing reachable address, which it only logs
    ([`logos-delivery` `logos_delivery/waku/waku.nim:389-400`](https://github.com/logos-messaging/logos-delivery/blob/e5c1cf344b981a477f54e9f878fd3939bc6d4aad/logos_delivery/waku/waku.nim#L389-L400)),
    and the Logos Blockchain node's failures that `blockchain_ui` finds today by
    reading the node's log file
    ([`logos-blockchain-ui` `src/BlockchainBackend.cpp:342-392`](https://github.com/logos-blockchain/logos-blockchain-ui/blob/2e79265609370e6ce04440b3ab744ed9144294d1/src/BlockchainBackend.cpp#L342-L392)).

09. <a id="f-9"></a>A module that runs a peer-to-peer node MUST report its peer
    summary: its connectivity, `connected`, `limited`, or `disconnected`, by a
    rule the module documents, as the delivery library computes its connection
    status from its peers today; its inbound and outbound peer counts; whether
    other nodes can reach it, `public`, `private`, or `unknown`, from a
    reachability check such as AutoNAT, which the delivery and storage libraries
    both run; and whether port mapping succeeded. When reachability is
    `private`, the module MUST report `not_reachable`. Only the storage module
    reports reachability today, inside `debug()`, and no module reports inbound
    peers but `monerod_module`
    ([Appendix, sections 4.2](../appendix/core-module-patterns.md#42-peers-and-connectivity)
    and [4.3](../appendix/core-module-patterns.md#43-inbound-reachability)).

10. <a id="f-10"></a>A module that follows a chain MUST report its sync summary:
    `syncing`, `synced`, or `stalled`, by a rule the module documents, with its
    height, the height it is syncing to where it knows it, and the age of its
    tip where it knows it. The Logos Blockchain module's mode, the LEZ node's
    sync state, and the daemon modules' sync fields carry this today, each in
    its own words
    ([Appendix, section 4.4](../appendix/core-module-patterns.md#44-sync-state)).

```cddl
core_status.service_status_changed_event = {
    status: core.service_status,
}
```

Delivers the status whenever it changes.

11. <a id="f-11"></a>The module MUST emit `service_status_changed` with the full
    record whenever the state, the health, the set of issues, or the networks
    change, and MAY emit it when a count changes, at most once per interval the
    module documents. Its revision MUST be that of the record it carries, so a
    caller that missed an event knows to read the status again. The daemon
    modules emit their status this way, as a JSON string; the delivery module
    emits connection changes and node start and stop as separate events.

##### Network identity

Which networks the service serves, under an identifier every module and consumer
shares, and whether it serves the one a caller expects
([Network identity and Logos networks](#network-identity-and-logos-networks)).

- **CAIP-2**: the `namespace:reference` chain identifier, with its registered
  profiles `bip122`, `eip155`, and `monero`, which
  [RFP-027](./RFP-027-lez-node-api.md) adopts for LEZ chains.
- **EVM modules**: chains keyed by chain identifier, added one RPC provider at a
  time, and `eth_rpc_module`'s comparison of the verified proxy's chain with the
  one asked for.

```cddl
core_status.check_network_request = {
    network: core.network_spec,
}

core_status.check_network_response = {
    result: core.network_check,
    networks: [* core.network],
} / {
    error: core.error,
}
```

Answers what the dependency can do about a network, and returns the networks it
serves.

```cddl
core_admin.add_network_request = {
    networks: [* core.network_spec],
}

core_admin.add_network_response = {
    result: "added",
    networks: [* core.network],
} / {
    error: core.error,
    ; the networks the module refused, when it refused any
    ? refused: [* core.network_id],
}
```

Adds networks to those the service serves, alongside them.

```cddl
core_admin.switch_network_request = {
    networks: [* core.network_spec],
}

core_admin.switch_network_response = {
    result: "switched" / "staged",
    networks: [* core.network],
} / {
    error: core.error,
    ? refused: [* core.network_id],
}
```

Replaces the networks the service serves.

```cddl
core_status.request_network_request = {
    network: core.network_spec,
}

core_status.request_network_response = {
    result: "already_served" /
        "requested" /
        "unsupported",
} / {
    error: core.error,
}
```

Asks the dependency's operator to add a network, changing nothing until they do.

```cddl
core_admin.decline_network_request = {
    network: core.network_id,
}

core_admin.decline_network_response = {
    result: "declined" / "not_requested",
} / {
    error: core.error,
}
```

Declines a network request, removing its issue.

12. <a id="f-12"></a>The status MUST list every network the service serves, each
    with its identifier and the Logos network name it was configured from where
    it has one. A LEZ zone's identifier already commits to the Logos Blockchain
    network it settles to ([RFP-027](./RFP-027-lez-node-api.md)), so no other
    field names it. For example:

    | Service                      | `id`                                      | `name`       |
    | ---------------------------- | ----------------------------------------- | ------------ |
    | Bitcoin node on mainnet      | `bip122:000000000019d6689c085ae165831e93` | absent       |
    | `eth_rpc_module`, two chains | `eip155:1` and `eip155:11155111`          | absent       |
    | LEZ node following one zone  | `lez:d9fa7e660d107c34c4f5f23f791fd74c`    | `logos.test` |
    | Delivery node                | the string the delivery protocol defines  | `logos.test` |

    The LEZ identifier is [RFP-027](./RFP-027-lez-node-api.md)'s example, for
    the L1 chain identifier `logos-chain-1` and a zone of 32 bytes `0x01`, under
    a namespace not yet chosen. The list MUST be answered in every state, from
    the configuration in force, without waiting for the service to connect:
    today the Logos Blockchain module reports its chain identifier only while
    the node runs, though its library computes it without one
    ([`logos-blockchain` `c-bindings/src/api/deployment.rs:27-34`](https://github.com/logos-blockchain/logos-blockchain/blob/445493b010c45601f4f38fb99e4b124f0668aa1c/c-bindings/src/api/deployment.rs#L27-L34)),
    the delivery module reports neither its preset nor its cluster, and neither
    LEZ module reports its channel
    ([Appendix, section 5.1](../appendix/core-module-patterns.md#51-what-each-module-reports)).
    When a configuration change ([#30](#f-30)) or `switch_network` moves the
    service to another network, the status and its change event MUST stop
    listing the old network before the service leaves it, and list the new one
    before it serves it, so that every consumer checks again ([#37](#f-37)) and
    none is answered from a network it did not expect.

13. <a id="f-13"></a>The identifier of a blockchain MUST be its chain identifier
    in the `namespace:reference` form of CAIP-2, and a module serving
    blockchains MUST refuse one that is not. A chain with a registered CAIP-2
    profile MUST be identified as its profile says: a Bitcoin network under
    `bip122`, an EVM chain under `eip155`, and a Monero network under `monero`.
    A Zcash network MUST be identified under `zcash`, by the first 32
    hexadecimal characters of its genesis block hash, the rule of the Bitcoin
    and Monero profiles. A LEZ zone MUST be identified by the chain identifier
    [RFP-027](./RFP-027-lez-node-api.md) defines, and the Logos Blockchain by
    the one its node API defines
    ([logos-co/ecosystem#219](https://github.com/logos-co/ecosystem/issues/219)).
    The identifier of any other network, such as a delivery or storage network,
    is a string its protocol defines, if it defines one: its maintainers MAY
    rely instead on the Logos network name and the chain identifiers of the
    blockchains it depends on, or define a value derived from the parameters
    that decide whether two of its nodes interoperate, such as the delivery
    cluster, so that every node of a network computes the same identifier and
    nodes of different networks never do. The documentation MUST state the
    identifier for each Logos network the module ships, and how it is derived,
    and MUST state that a local development network, such as a Bitcoin or Monero
    regtest, has one identifier for every such network, which therefore
    identifies none.

14. <a id="f-14"></a>`check_network` MUST answer as
    [Network identity and Logos networks](#network-identity-and-logos-networks)
    defines: `served`, `addable`, `switch_required`, `unsupported`, or
    `unknown`. The documentation MUST state whether the module serves other
    networks by adding, by switching, or both, and for each kind of network the
    parameters it takes, as a CDDL rule; it MUST NOT expect a caller to discover
    them at run time. Where an identifier is a hash, the module MUST recompute
    it from the parameters and refuse, with an error of its own, parameters that
    do not match it. A LEZ node, for example, would add zones of the Logos
    Blockchain network it reads, given the zone; `eth_rpc_module` would add any
    EVM chain, given an RPC provider URL serving it; and a Bitcoin node would
    switch among its networks, given nothing more.

15. <a id="f-15"></a>A module MUST implement `add_network`, `switch_network`, or
    both, as it can serve other networks, and MUST answer the one it does not
    implement, and both if it serves only one fixed network, with an error of
    its own whose `retry` is `never`. `add_network` MUST add every network
    listed to those the service serves, without restarting the service or
    disturbing the networks it serves, or add none and name those it refused,
    and MUST treat a network it already serves as added. `switch_network` MUST
    replace the networks the service serves with those listed, or change nothing
    and name those it refused; when it cannot switch without restarting the
    service, it MUST stage the change and answer `staged`, for the operator to
    apply with `restart_service` ([#34](#f-34)). Networks added or switched to
    MUST be part of the configuration in force, and survive a restart. A
    credential a network needs, such as an RPC provider's API key, MUST NOT be
    passed in the parameters, but set through `set_service_secret`
    ([#33](#f-33)). A LEZ node that follows several zones, as the current draft
    of [RFP-027](./RFP-027-lez-node-api.md) proposes, maps `add_network` onto
    following a zone. `request_network` MUST change nothing the service serves:
    for a network it can serve, it MUST record the request, answer `requested`,
    and report a `network_requested` issue whose message says which network was
    asked for and by which module, until the operator adds or switches to the
    network, or declines it with `decline_network`, either of which removes the
    issue. It MUST answer `already_served` for a network it serves and
    `unsupported` for one it cannot serve. Adding or switching a network is the
    operator's decision, made with the context only they have; the request only
    tells them it is wanted.

##### Peers

The node's own peer identity and its connected peers, for the operator. A peer's
address is another operator's network identity, which is why the list is in the
operations category while the counts are in the user category, as
[RFP-027](./RFP-027-lez-node-api.md) splits them for the LEZ node.

```cddl
_interface = "core_operations"

core_operations.service_peers_request = {}

core_operations.service_peers_response = {
    ? peer_id: tstr .size (1..128),
    listen_addresses: [* tstr .size (1..256)],
    ? external_address: tstr .size (1..256),
    peers: [* core.peer],
} / {
    error: core.error,
}

core.peer = {
    peer_id: tstr .size (1..128),
    address: tstr .size (1..256),
    direction: "inbound" / "outbound",
    ? connected_at: core.timestamp,
}
```

Returns the node's own identity and addresses, and each connected peer.

16. <a id="f-16"></a>A module that runs a peer-to-peer node MUST return its peer
    identifier, its listening addresses, the external address it advertises
    where it has one, and each connected peer with its address and direction.
    The storage module's `debug()`, the delivery module's node information, and
    the Logos Blockchain module's peer identifier carry parts of this today.

##### Configuration

The schema of the module's configuration, the fields core modules share, and the
value in force
([Configuration is set by the management view, held by the runtime, and shaped by the standard](#configuration-is-set-by-the-management-view-held-by-the-runtime-and-shaped-by-the-standard)).

- **Logos Core draft**: one configuration value per module instance, checked
  against a CDDL schema the module declares, replaced whole and never patched,
  with a revision, staged and then applied live or at the next start.
- **Storage module**: a configuration saved on `init`, read back by
  `loadConfigOrDefault`, and returned by `nodeConfig` with its network expanded.
- **Bitcoin, Monero, and Zcash daemon modules**: `getConfig` and `defaultConfig`
  per network, saved in the module's own directory, applied at the next start.

```cddl
core_operations.service_config_schema_request = {}

core_operations.service_config_schema_response = {
    ; the CDDL document of the module's own fields
    schema: tstr .size (1..262144),
    ; the Logos networks the module ships settings for (#20)
    networks: [* core.network_name],
    default_network: core.network_name,
    ; the secrets the module takes, and whether each is set (#33)
    secrets: [* core.secret_slot],
    ; the fields, by path, that the module applies only by restarting
    ; its service
    restart_fields: [* tstr .size (1..128)],
} / {
    error: core.error,
}

```

Returns what the module's configuration can hold, and the networks it ships.

17. <a id="f-17"></a>`service_config_schema` MUST return the CDDL schema of the
    module's own fields, the Logos networks the module ships settings for, the
    default network, and the secrets it takes ([#33](#f-33)), and MUST answer in
    every state, before any configuration has been set. Today the delivery
    module's `getAvailableConfigs` fails until `createNode` has accepted a
    configuration
    ([`logos-delivery-module` `src/delivery_module_plugin.cpp:1437-1454`](https://github.com/logos-co/logos-delivery-module/blob/7e380543e7d491719ca9f2c329290dd7c22eb13e/src/delivery_module_plugin.cpp#L1437-L1454)),
    and no other module lists its networks.
18. <a id="f-18"></a>The module MUST apply every field it can while its service
    runs, and MUST list as restart fields only those it cannot. Today no module
    applies a change in place but the storage module's log level
    ([Appendix, section 3.3](../appendix/core-module-patterns.md#33-changing-configuration-while-running)).
19. <a id="f-19"></a>The module MUST take the common fields of
    `core.common_config` where they apply to its service, with the names, types,
    and meaning defined here, and MUST NOT define a field of its own for what a
    common field carries: whether the service runs (`enabled`), the Logos
    network (`network`), and for a peer-to-peer node, the listening address,
    each listening port by name, port mapping, the external address, and the
    peer limit; and the log level. How a node finds its first peers, bootstrap
    addresses, a discovery tree, or nothing at all for a module that reaches its
    network through an RPC provider, is not universal, and stays in the module's
    own fields. A setting the module's existing configuration carries under
    another name, such as the delivery library's `nat`, the storage library's
    `nat` and `listen-port`, the Logos Blockchain node's `net_port` and
    `external_address`, or `monerod_module`'s `noIgd`, MUST be taken from the
    common field instead
    ([Appendix, section 3.4](../appendix/core-module-patterns.md#34-common-values)).
20. <a id="f-20"></a>The module MUST ship the settings of each Logos network it
    supports under the network's Logos name, the same in every core module, and
    MUST refuse a network name it does not ship with an error of its own. The
    delivery and storage modules name their networks `logos.test` and
    `logos.dev` today; the Logos Blockchain module ships one unnamed testnet
    deployment, the LEZ repository ships `local`, `devnet`, and `testnet`
    sequencer settings, and the RLN modules use `testnet`
    ([Appendix, section 3.5](../appendix/core-module-patterns.md#35-networks-and-where-their-settings-live)).
    Every setting a network needs MUST ship with the module rather than with an
    application: today the Logos Blockchain testnet's bootstrap peers ship in
    `blockchain_ui`'s metadata, and the LEZ testnet's sequencer address as a
    constant in two applications.
21. <a id="f-21"></a>Each listening port of a module MUST have a documented,
    fixed default, distinct from the defaults of every other core module, so an
    operator can forward it and two core modules on one device never contend for
    one. The documentation of the standard MUST carry the table of default ports
    across the core modules. Today the delivery and storage libraries default to
    ports the operating system assigns, which no one can forward. **Open
    question:** the allocation.

##### Starting the module

What happens when Logos Core loads a core module
([Starting on load](#starting-on-load)).

- **Bitcoin, Monero, and Zcash daemon modules**: `start(network)` with no prior
  configuration runs on the module's defaults.
- **`verified_proxy_module`**: starts itself on load from its saved
  configuration when its `autoStart` setting is on.
- **RLN modules**: bring up their wallet and keystore when their context is
  ready, and report a network not yet selected as a pending state.

There is no function to call: starting is what the module does on load.

22. <a id="f-22"></a>When Logos Core loads the module, its service MUST start
    without any call from an application, a consumer module, or an operator,
    whether Logos Core starts it or the module does
    ([open question](#open-who-starts)), and the module MUST NOT expose to its
    callers a function whose purpose is to start its service for the first time.
    Loading MUST NOT wait for the service to run: the module answers its status
    as `starting` at once ([#2](#f-2)). Today no core module surveyed starts its
    service on load except the RLN modules, in part
    ([Appendix, section 2.1](../appendix/core-module-patterns.md#21-what-a-module-does-when-it-is-loaded)).
23. <a id="f-23"></a>The module MUST start with no configuration ever having
    been supplied, from a default configuration it ships, and MUST NOT need a
    file path, a key, or any other value only a caller can supply. Every file
    the service needs, such as a network's genesis or a sequencer's settings,
    MUST ship with the module or be generated by it. Today the Logos Blockchain
    module needs a configuration file path
    ([`logos-blockchain-module` `src/logos_blockchain_module.cpp:681-692`](https://github.com/logos-blockchain/logos-blockchain-module/blob/60a768f7f1ba27759a5e9161e7dd30d23b620a40/src/logos_blockchain_module.cpp#L681-L692)),
    the LEZ node module an absolute configuration path, `lez_core` a
    configuration path and a funding key, and the RLN module the epoch and
    registries `delivery_module` passes it; only the storage module starts from
    its own defaults, and only once a caller calls it
    ([Appendix, section 2.2](../appendix/core-module-patterns.md#22-starting-with-no-configuration)).
24. <a id="f-24"></a>The default configuration of a module that runs on a Logos
    network MUST run the service on the default Logos network, which the
    documentation of the standard names and which MUST be the same for every
    core module.
25. <a id="f-25"></a>The module MUST keep its data under the per-instance
    directory Logos Core gives it
    ([`logos-liblogos` `docs/spec.md:175-184`](https://github.com/logos-co/logos-liblogos/blob/af19e519c9b579a1dab86e8dc3960925fc28b526/docs/spec.md#L175-L184)),
    and MUST keep the data of each network apart, so that a service moved to
    another network and back resumes where it was rather than starting over, as
    the LEZ node keeps a store per channel today.
26. <a id="f-26"></a>The module MUST start, after it is reloaded or its device
    restarts, with the configuration in force when it stopped, and MUST hold
    that configuration itself, or in Logos Core once Logos Core holds module
    configuration, rather than expect a caller to supply it again. Today the
    Logos Blockchain module forgets its configuration path on stop and
    `blockchain_ui` keeps it in its own settings
    ([Appendix, section 3.2](../appendix/core-module-patterns.md#32-persistence-and-read-back)).
27. <a id="f-27"></a>A service that cannot do its work until a user sets it up,
    such as an RLN service with no membership or a keystore that is locked, MUST
    start nonetheless and report what is missing as a `setup` issue, and MUST
    NOT fail to load or wait for a call. A service whose `enabled` setting is
    false MUST NOT run, and the module MUST stay loaded, report the state
    `disabled` with the issue `service_disabled`, and start the service when the
    setting becomes true.

##### Reading and changing the configuration

The value in force, and changing it on a running module.

```cddl
core_operations.service_config_request = {}

core_operations.service_config_response = {
    revision: uint64,
    ; the value in force, every field resolved
    current: core.config,
    ; a value set but not yet applied (#30)
    ? staged: core.config,
    ; the fields, by path, whose value is the default
    defaults: [* tstr .size (1..128)],
} / {
    error: core.error,
}
```

Returns the configuration in force, and any value waiting for a restart.

```cddl
core_operations.service_config_changed_event = {
    revision: uint64,
}
```

Signals that the configuration in force or staged has changed.

```cddl
_interface = "core_admin"

core_admin.set_service_config_request = {
    config: core.config,
    ; whether the module may restart its service to apply the value;
    ; "never" when absent
    ? restart: "never" / "if_needed",
}

core_admin.set_service_config_response = {
    result: "applied" / "applied_with_restart" / "staged",
    revision: uint64,
    ; the restart fields the value changes, when it changes any
    restart_fields: [* tstr .size (1..128)],
} / {
    error: core.error,
    ; the fields, by path, the module refused, when it refused any
    ? fields: [* tstr .size (1..128)],
}
```

Replaces the configuration, and applies it as far as the caller allows.

28. <a id="f-28"></a>`service_config` MUST return the value in force, with every
    field resolved to the value the service runs with, a network expanded into
    the settings it stands for, as the storage module's `nodeConfig` does today;
    the value staged, if any; which fields hold their default; and the revision.
    It MUST answer in every state.
29. <a id="f-29"></a>`set_service_config` MUST take a whole value, never a
    patch. It MUST refuse a value that does not meet the schema, names a network
    the module does not ship, or sets a field the module cannot accept, naming
    each field it refused, and change nothing.
30. <a id="f-30"></a>A value that changes no restart field MUST be applied while
    the service runs and answered `applied`. A value that changes a restart
    field MUST, when the caller allows a restart, be applied by restarting the
    service, the module staying loaded, and answered `applied_with_restart` once
    the service runs with it; and when the caller does not, MUST be staged,
    answered `staged`, returned by `service_config`, and applied at the next
    restart of the service. Today a running module cannot be reconfigured at all
    without unloading it or recreating its node, except for a log level
    ([Appendix, section 3.3](../appendix/core-module-patterns.md#33-changing-configuration-while-running)).
31. <a id="f-31"></a>A value MUST be saved durably before `set_service_config`
    answers, and an interruption at any point MUST leave either the previous or
    the new value in force, never a mixture. If the service fails to run with a
    value that met the schema, the module MUST return to the previous value,
    report an issue naming the failure, and keep the value it could not apply as
    staged for the operator to correct.
32. <a id="f-32"></a>The module MUST emit `service_config_changed` whenever the
    value in force or the value staged changes, by any means.

##### Secrets

Credentials a service needs, such as an RPC provider's API key, which the
configuration cannot hold ([priv-2](#priv-2)).

```cddl
core.secret_name = tstr .size (1..64)

core.secret_slot = {
    name: core.secret_name,
    set: bool,
}

core_admin.set_service_secret_request = {
    name: core.secret_name,
    ; the secret; clears it when absent
    ? value: bstr .size (1..16384),
}

core_admin.set_service_secret_response = {
    result: "set" / "cleared",
} / {
    error: core.error,
}
```

Sets or clears a secret, which no function returns.

33. <a id="f-33"></a>A module whose service needs a credential MUST list each it
    takes in `service_config_schema`, with whether it is set, and MUST take it
    through `set_service_secret` and no other standard function. No function,
    event, issue, or log MUST return or show a secret's value; the module MUST
    keep it in a keystore of its own, or in the Logos Core credential store
    where a deployment provides one
    ([`spec-module-credential-store.md`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-credential-store.md)),
    and keep it across restarts. A service that cannot work without a secret
    that is not set MUST report a `setup` issue naming it, with action `manage`.

##### Restarting and resetting the service

```cddl
core_admin.restart_service_request = {}

core_admin.restart_service_response = {
    result: "restarted",
} / {
    error: core.error,
}
```

Restarts the service, applying any staged value.

```cddl
core_admin.reset_service_data_request = {
    ; the network whose data is removed; the one in force when absent
    ? network: core.network_id,
}

core_admin.reset_service_data_response = {
    result: "reset",
} / {
    error: core.error,
}
```

Removes the data the service keeps for one network.

34. <a id="f-34"></a>`restart_service` MUST stop and start the service, with any
    staged value applied, without unloading the module, so that the module's
    consumers keep their routes to it, and MUST answer once the service runs
    again or has failed.
35. <a id="f-35"></a>`reset_service_data` MUST remove the data the service keeps
    for the network named, by default the one in force, and leave its
    configuration, restarting the service if it serves that network. Three
    modules offer this today, each in its own form: `bitcoind_module`'s
    `resetData`, the Logos Blockchain module's `purge_state`, and the LEZ
    modules' `reset_storage`
    ([Appendix, section 2.4](../appendix/core-module-patterns.md#24-stopping-restarting-and-unloading)).

##### Using other core modules

How a module that depends on another core module uses it, whether the dependency
runs in the same runtime or in a paired one
([Assumption A6](#a6-a-modules-dependency-may-run-on-another-device)).

36. <a id="f-36"></a>A module MUST NOT start, stop, restart, or configure
    another core module, nor pass it the parameters of a network, whether
    through that module's own functions or the standard's. Among the calls this
    removes
    ([Appendix, section 2.3](../appendix/core-module-patterns.md#23-who-starts-and-configures-whom)):
    `chat_module`'s calls to `delivery_module.createNode` and `start`;
    `delivery_module`'s call to `rln_module.start` with the registries of its
    preset, the RLN module taking the registries of each Logos network from
    presets of its own; `rln_module`'s call to `rln_lez_module.use_network`; the
    package downloader's calls to the storage module's `init` and `start`; and
    the calls of `chat_ui`, `storage_ui`, `blockchain_ui`, and `lez_explorer_ui`
    that start the module they display. An application MAY change a module's
    configuration through `core_admin`, when a deployer grants it, as an
    operator's view does, local or remote. A module MAY ask its dependency for a
    network with `request_network` ([#15](#f-15)), which changes nothing until
    the dependency's operator adds it.
37. <a id="f-37"></a>A module that depends on a core module serving a network
    MUST check, with `check_network`, that the dependency serves each network it
    needs of it, when it first reaches the dependency and whenever the
    dependency's status reports a change of networks. A result other than
    `served` MUST be reported as `dependency_network_mismatch` ([#7](#f-7)),
    naming the dependency, with a message saying which network the module needs
    and what the check answered; for `addable` or `switch_required`, the module
    MAY also ask the dependency for the network with `request_network`
    ([#15](#f-15)), so that the dependency's operator sees the request among the
    dependency's own issues; one that leaves the consumer unable to do its work
    keeps its health from being `ok`. A module MUST ship the network identifiers
    it expects of each dependency for each Logos network it supports. A module
    that chooses its networks per operation, as a cross-chain module chooses the
    chains of a swap, MAY check when the operation needs the network, and MUST
    report issues only for the networks it currently needs. A module MUST NOT
    add, switch, or otherwise reconfigure its dependency's networks itself
    ([#36](#f-36)); it only checks and asks. Today `chat_module` cannot tell
    which network a delivery node it did not create is on
    ([`logos-chat-module` `rust-lib/chat_module.lidl:86-92`](https://github.com/logos-co/logos-chat-module/blob/1e47ddce843b5ff387c4c441d432803ba34c5f20/rust-lib/chat_module.lidl#L86-L92)),
    and `rln_lez_module`'s refusal to re-point a wallet at another network is
    the only such check in the messaging stack.
38. <a id="f-38"></a>A module that uses the service of another core module MUST
    reach it through that module, as a Logos Core dependency the runtime routes
    to an instance in the same runtime or a paired one, and MUST NOT reach it
    through an address in its own configuration. Today the RLN module reaches
    LEZ through a sequencer URL its LEZ wallet module maps from a network name,
    and the LEZ modules reach the Logos Blockchain node through an HTTP URL in
    their configuration files, while declaring no dependency on the Logos
    Blockchain module
    ([Appendix, section 2.3](../appendix/core-module-patterns.md#23-who-starts-and-configures-whom)).

##### Surface-wide obligations

39. <a id="f-39"></a>Every function of the three contracts MUST fail with
    `core.error`, whose code is stable and machine-readable and whose `retry`
    says whether the caller retries at once, later, or never. Every function of
    the module, standard or its own, that fails because of an issue in force
    MUST carry that issue's code in its error, so that a caller whose send fails
    for want of an RLN membership learns it is the `setup` issue the status
    reports and not a fault of its own. Today error formats range from free-text
    strings and bare booleans to integer codes, empty strings, and typed classes
    ([Appendix, section 4.6](../appendix/core-module-patterns.md#46-error-formats)).

##### Access control

Who may call which function. This subsection is worded as per the Logos Core
specification draft, under which the runtime decides every call
([`spec-module-runtime.md:1641-1644`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-runtime.md#L1641-L1644)).
Where today's Logos Core falls short of that, the requirement says so.

40. <a id="f-40"></a>Every function of the standard MUST belong to the category
    of its contract ([Function categories](#function-categories)): the user
    category holds `service_status`, `service_status_changed`, `check_network`,
    and `request_network`; the operations category `service_peers`,
    `service_config_schema`, `service_config`, and `service_config_changed`; and
    the administrative category `set_service_config`, `set_service_secret`,
    `add_network`, `switch_network`, `decline_network`, `restart_service`, and
    `reset_service_data`. The three contracts are separate so that a deployer
    grants each as a whole, as the specification requires of a separately
    visible subset of a contract
    ([`spec-module-capability-authority.md:271`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-capability-authority.md#L271)).
41. <a id="f-41"></a>An operations or administrative function MUST be reachable
    only by a consumer a grant admits to it, as the Logos Core runtime enforces.
    The module MUST NOT treat a caller identity as authorisation, and MUST NOT
    carry grants in its configuration, which the specification forbids
    ([`spec-module-configuration.md:58`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-configuration.md#L58)).
    Until Logos Core enforces method grants
    ([logos-liblogos#232](https://github.com/logos-co/logos-liblogos/pull/232)),
    the documentation MUST state that the operations and administrative
    functions are open to every caller the module's access policy admits.
42. <a id="f-42"></a>A call Logos Core refuses arrives as `NOT_AUTHORISED` and
    never reaches the module, and the documentation MUST state that a caller
    does not retry it.

#### Usability

1. <a id="use-1"></a>The delivery MUST include, for each core module that
   implements the standard, its CDDL module schema declaring the three contracts
   in `_implements`, with the configuration schema of its own fields.
2. <a id="use-2"></a>Every function of the standard MUST be callable through
   `logosctl` on every module that implements it, and the documentation of the
   standard MUST give a working `logosctl` invocation of each, with an example
   response, and state how a caller reads and writes a module's own
   configuration fields, which travel as encoded bytes
   ([`core.config`](#shared-types)).
3. <a id="use-3"></a>The delivery MUST include a guide for application
   developers on presenting the health of the core modules an application uses:
   reading and following the status, following `dependency` issues to their
   cause, what to tell a user for each class and action, and opening a
   management view for a `manage` issue ([#pm-4](#pm-4)).
4. <a id="use-4"></a>The delivery MUST include a guide for operators on running
   the core modules on one device and using them from another through peering:
   choosing the Logos network, forwarding the default ports or turning on port
   mapping, reading peers and reachability, and adding a network, such as a zone
   to a LEZ node, that a consumer reports as not added.
5. <a id="use-5"></a>Every issue message MUST be written for the user who reads
   it, say what is wrong in the terms of the service rather than of its
   implementation, and be accompanied in the documentation by what the user does
   about it.

#### Reliability

1. <a id="rel-1"></a>The status MUST reflect a condition within a bounded time
   the module documents: a lost last peer, a port nobody can reach, a stalled
   sync, a dependency gone or on another network.
2. <a id="rel-2"></a>A service that fails MUST NOT take its module down: the
   module MUST report `failed` with an issue naming the failure, keep serving
   `core_status`, and run again after `restart_service`. Where Logos Core offers
   a way for a module to report a failure it cannot recover from, such as the
   draft's `report_failure`, the module MUST use it.
3. <a id="rel-3"></a>A consumer MUST keep working across its dependency's
   restart, by reconnecting and checking the dependency's network again, without
   being restarted itself.
4. <a id="rel-4"></a>A module MUST start with its default configuration, and
   report an issue, when the configuration it holds cannot be read, rather than
   fail to load.

#### Performance

1. <a id="perf-1"></a>`service_status` and `check_network` MUST answer within a
   bound the documentation states, measured on stated hardware, in every state
   of the service, including while it starts, restarts, or is busy.

#### Supportability

1. <a id="sup-1"></a>The three contracts and their supporting schema MUST be
   delivered as CDDL documents in the profile of the Logos Core draft
   specification, in the repository of [#1](#f-1), with the schema root of each.
2. <a id="sup-2"></a>The delivery MUST include a conformance test suite, run in
   CI against every module that implements the standard, loaded in a Logos Core
   runtime, that checks at least: the module starts on load with no
   configuration and reaches `running`, or `running` with a `setup` issue; the
   status answers in every state; health follows the issues; a status change
   emits its event; `check_network` answers each result that applies to the
   module; `add_network` and `switch_network`, where implemented, apply a list
   whole or refuse it whole, and where not, refuse every call; `request_network`
   changes nothing, raises its issue, and is cleared by adding or declining; a
   live and a restart field are applied as [#30](#f-30) requires; an invalid
   value is refused and changes nothing; the configuration survives a reload;
   and `enabled` false disables the service.
3. <a id="sup-3"></a>Each module's tests MUST cover every issue it can report,
   and a consumer module's tests MUST cover its dependency missing, unhealthy,
   on a network it could add, on one it could only switch to, and on one it
   never serves, with the dependency in the same runtime and, once Logos Core
   supports it, in a paired one.
4. <a id="sup-4"></a>Every consumer of a module implementing the standard that
   starts or configures it today
   ([Appendix, section 2.3](../appendix/core-module-patterns.md#23-who-starts-and-configures-whom))
   MUST be changed to use the standard instead, in the same release as the
   module. A function of a module whose purpose was to start or first configure
   its service, such as `createNode`, `init`, `start`, `start_sequencer`, or
   `start_indexer`, MUST be removed, or kept for one documented release as a
   function that changes nothing and reports success, with its removal
   announced.
5. <a id="sup-5"></a>Each module's documentation MUST state its issue codes
   ([#8](#f-8)), its network identifiers for each Logos network ([#13](#f-13)),
   its configuration fields ([#18](#f-18)), its default ports ([#21](#f-21)),
   and its dependencies with the networks it expects of each ([#37](#f-37)).
6. <a id="sup-6"></a>The delivery MUST include an API reference for the three
   contracts, generated from their CDDL rather than maintained by hand.

#### + Privacy

1. <a id="priv-1"></a>The user category MUST NOT disclose an address: not the
   device's external address, nor a peer's, which are in the operations
   category. Issue messages MUST NOT carry an address, a key, a credential, or
   anything a caller of the user category could not otherwise read.
2. <a id="priv-2"></a>The configuration MUST NOT hold credentials or keys, which
   the Logos Core draft forbids in module configuration; a module that needs a
   secret takes it through `set_service_secret` ([#33](#f-33)), keeps it in a
   keystore, and reports a missing or locked one as a `setup` issue.

#### + Presenting health and managing modules

> **This part may not belong in this RFP**
> ([Presenting health and managing modules](#presenting-health-and-managing-modules)).
> Its requirements bind `logosctl`, Basecamp, and the package catalogue, not the
> core modules, and may be extracted into an RFP of their own depending on
> feedback.

1. <a id="pm-1"></a>`logosctl` MUST offer a command that lists every module the
   daemon runs that implements the standard, with its state, health, and issues,
   each issue with its class, action, and message, and that can follow their
   changes until interrupted. Logos Core SHOULD offer the same listing as one
   call, so that `logosctl`, Basecamp, and any other host need not each query
   every module.
2. <a id="pm-2"></a>The `logosctl` command SHOULD include the modules imported
   from paired runtimes, marked as remote, and `logosctl` SHOULD reach the
   operations and administrative functions of a remote module the remote runtime
   grants, so that an operator manages a node on another device without logging
   in to it.
3. <a id="pm-3"></a>Basecamp MUST show the overall health of the core modules in
   its system tray, and the state, health, and issues of each in its Module
   Inspector, for the modules of paired runtimes as well as its own, marked as
   remote. How a module and each issue are drawn MUST be decided by the values
   the standard fixes, the health, the state, and each issue's class and action,
   and not by the module; the module's own text is limited to each issue's
   message, shown as plain text.
4. <a id="pm-4"></a>Basecamp MUST offer, in the tray and the inspector, an
   action to manage every core module, whatever its health, and on each issue
   whose action is `manage`, an action to manage the module it names: the module
   itself, or for a `dependency` issue, the dependency.
5. <a id="pm-5"></a>A UI package MUST be able to declare, in its catalogue
   metadata, the modules it can manage, by module name, or that it can manage
   any module that implements the standard. The declaration MUST be readable
   from the catalogue before the package is installed.
6. <a id="pm-6"></a>On the manage action, Basecamp MUST open the user's default
   management view for that module if one is set and installed; otherwise it
   MUST invite the user to choose one of the installed views that declare they
   manage the module, or to find one in the catalogue and install it, and to
   make the choice the default. The user MUST be able to reset the default for a
   module.
7. <a id="pm-7"></a>The view MUST be opened with the module to manage, and
   whether it is in a paired runtime.
8. <a id="pm-8"></a>A management view MUST obtain the operations and
   administrative categories of the module it manages through Logos Core's
   permission request and the user's approval, as the capability authority of
   the Logos Core draft defines, and MUST NOT reach them otherwise; for a module
   in a paired runtime, the grant is that runtime's. A view without the grant
   MUST say so rather than fail silently.
9. <a id="pm-9"></a>The declaration of [pm-5](#pm-5) and the choice of
   [pm-6](#pm-6) SHOULD be keyed by a capability, what the UI can do, with
   managing a module the first, so that other requests from one UI to another,
   such as asking the user's chosen wallet to approve a transaction, reuse them
   ([Overlap with a wallet provider standard](#overlap-with-a-wallet-provider-standard-and-other-calls-from-one-ui-to-another)).

### Soft Requirements

If possible.

1. <a id="soft-1"></a>The standard SHOULD include, in the operations category, a
   function returning the module's metrics in OpenMetrics text, which the
   delivery, storage, and Logos Blockchain modules each serve today under a name
   of their own, and one returning the last lines of the service's log, as the
   daemon modules' `logTail` does.
2. <a id="soft-2"></a>A module SHOULD report the progress of a `setup` issue
   that takes time, such as an RLN membership awaiting funding, through its own
   API, and name it in the issue message.
3. <a id="soft-3"></a>A journal of the status changes of every core module, kept
   from their change events ([#11](#f-11)), SHOULD be provided once, by Logos
   Core or Basecamp, for every module and every host to use, rather than by each
   module
   ([The status is now; history is the caller's](#the-status-is-now-history-is-the-callers)).
4. <a id="soft-4"></a>A module's documentation SHOULD give, for every field of
   its configuration, its type, unit, default, the value each shipped network
   gives it, and whether a change applies live or by restarting the service; and
   SHOULD give a `logosctl` example for its status in its common states, for
   each network check result that applies to it, and for changing a live and a
   restart field. The reference implementations SHOULD run those examples as
   doctests in CI, as the delivery and storage modules run theirs.
5. <a id="soft-5"></a>A module's documentation SHOULD state the time from load
   to `running` on its default configuration, with an empty store and with one
   already synced, and the time each restart field takes to apply, on stated
   hardware and connection.

### Out of Scope

The following are explicitly excluded from this RFP:

- **What Logos Core provides.** Deciding which modules a deployment loads and
  when, restart policy after a crash, holding and delivering module
  configuration, granting categories to callers, and peering are the
  framework's. The standard defines what a core module does within them.
- **Each module's own API.** Messaging, storage, chain reads, and every other
  function a module offers beyond the standard are defined by its own
  specification, such as [RFP-027](./RFP-027-lez-node-api.md) for the LEZ node.
- **Redesigning the management views.** The views that manage a module are the
  existing applications, changed only as far as [#36](#f-36) and
  [Presenting health and managing modules](#-presenting-health-and-managing-modules)
  need.
- **A wallet provider standard**, the requests an application makes of the
  user's chosen wallet UI, beyond the shared declaration and choice of a UI
  ([pm-9](#pm-9)).
- **A history of health in the module.** The module reports its status now and
  each change; it keeps no journal of past states
  ([The status is now; history is the caller's](#the-status-is-now-history-is-the-callers)).
- **Registering CAIP-2 namespaces** for LEZ and the Logos Blockchain, and the
  `zcash` profile [#13](#f-13) uses, which is worth proposing to the
  ChainAgnostic namespaces repository separately.

## ⚠ Platform Dependencies

What the work needs that Logos Core does not provide today, listed so the work
can be planned around it.

- **The CDDL profile**
  ([Assumption A4](#a4-the-api-is-defined-in-cddl-as-interface-contracts)) is
  not implemented: modules publish LIDL contracts with JSON values today, and
  `_implements` is not supported. The interface contracts and the module schemas
  that implement them wait on it.
- **Starting on load.** Logos Core starts no module on load today, and the
  `logosctl` daemon starts clean
  ([Appendix, section 7.1](../appendix/core-module-patterns.md#71-lifecycle-and-orchestration)).
  Until the draft's orchestration module is implemented, a module starts its
  service when its context is ready ([#22](#f-22)); whether a deployment loads
  core modules at start-up is
  [logos-basecamp#275](https://github.com/logos-co/logos-basecamp/issues/275).
- **Module configuration.** Logos Core passes a module only its path, instance
  identifier, and persistence directory, and holds no configuration for it
  ([open question](#open-config-operations)).
- **A deployment's Logos network.** Nothing in Logos Core today, or in its
  draft, lets a deployment choose one Logos network for every core module at
  once. Until it does, each module defaults to the same network ([#24](#f-24))
  and an operator changes each.
- **Access enforcement.** Logos Core enforces no policy unless the deployer
  turns it on, grants per module rather than per method, and does not track a UI
  app as a dependent in Basecamp; per-method grants are in development
  ([logos-liblogos#232](https://github.com/logos-co/logos-liblogos/pull/232)).
  [#41](#f-41) depends on them.
- **Peering.** Reaching a dependency in another runtime ([#38](#f-38)) needs
  `logos-peering` integrated in Logos Core and `logosctl`, which is not on their
  default branches.
- **Asking the user for a grant.** A management view obtains a module's
  operations and administrative categories through a permission request the user
  approves ([#pm-8](#pm-8)). The draft's capability authority provides for an
  approval, but today's Logos Core grants per module, by policy, with no request
  and no approval.
- **Catalogue metadata.** The package catalogue has no field in which a UI
  package declares the modules it manages ([#pm-5](#pm-5)), and Basecamp's tray
  icon offers only Show/Hide and Quit
  ([`logos-basecamp` `app/window.cpp:421-453`](https://github.com/logos-co/logos-basecamp/blob/db08a865b689f305f9c1814daa3b3b690acf780a/app/window.cpp#L421-L453))
  while its Module Inspector shows a module's load state and resource use, not
  its health ([#pm-3](#pm-3)).
- **Several instances of one module.** Logos Core runs one instance of each
  module, which bears on a LEZ node per zone
  ([RFP-027](./RFP-027-lez-node-api.md), Assumption A10).

## 🌍 Open Source Requirement

All code must be released under the **MIT+Apache2.0 dual License**.

## Resources

- [Appendix: Core Module Patterns](../appendix/core-module-patterns.md): the
  as-built lifecycle, configuration, health, and network identity of every core
  module, who starts whom today, and the Logos Core draft against its
  implementation
- [RFP-027: LEZ Node API](./RFP-027-lez-node-api.md): the LEZ node module's own
  API, whose start and configuration functions give way to this standard
- Logos Core draft specification,
  [`docs/logos-core/raw/`](https://github.com/logos-co/logos-lips/tree/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw)
  in `logos-lips`, branch `draft/logos-core-module-specs`
  ([logos-lips#317](https://github.com/logos-co/logos-lips/pull/317)):
  `spec-module-runtime.md`, `spec-module-configuration.md`,
  `spec-module-interface.md`, and `spec-module-capability-authority.md`
- [`logos-peering`](https://github.com/logos-co/logos-peering): pairing runtimes
  and importing a module from another device
- [logos-basecamp#275](https://github.com/logos-co/logos-basecamp/issues/275):
  core modules that start and resume on their own
- [logos-logoscore-cli#199](https://github.com/logos-co/logos-logoscore-cli/issues/199):
  starting modules from the `logosctl` daemon, closed in favour of Logos Core
  orchestration
- [CAIP-2: Blockchain ID Specification](https://standards.chainagnostic.org/CAIPs/caip-2)

The Resources listed above, and any third-party material referred to elsewhere
in this specification, are for informational purposes only and are intended
solely as guidance regarding tools or other artefacts that may be relevant to
preparing a Submission under the Program. They may include, or may refer to,
earlier published specifications, some of which may have received Submissions.
Logos does not endorse or approve, and makes no representation regarding, any
Submission or referenced material. It is ultimately the Applicant’s
responsibility to determine whether, and how, if at all, to use any Resource.

## 💬 Feedback

This RFP is not open for proposals. Developers with questions about the standard
it describes, or with needs it does not meet, are invited to raise them in the
repository's **Discussions**.
