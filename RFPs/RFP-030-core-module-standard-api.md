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

The standard is defined as three Logos Core interface contracts, one for each of
the permission categories a deployer grants separately:

- **Status**, for any caller: the service's state, its health, the issues behind
  that health with what a user does about each, its peer and sync summaries, the
  networks it serves, and a check of whether it serves a given network.
- **Operations**, for an operator's monitoring and settings views: the peer
  list, and the configuration schema and value in force.
- **Administration**, for the operator alone: changing the configuration of a
  running module, restarting its service, and resetting its data.

The requirements are drawn from a survey of the core modules as built today,
recorded in
[Appendix: Core Module Patterns](../appendix/core-module-patterns.md), and from
the draft Logos Core specification, whose lifecycle and configuration model the
standard fits into. The document serves two purposes:

- **For application developers**, it sets out how they will learn the state of
  any core module and route a user to fix it, before the modules implement it,
  so they can plan against it and give feedback early.
- **For the maintainers of the core modules and of Logos Core**, it is the basis
  for implementing the standard, and for raising any requirement they consider
  ill-founded or impractical before it is built.

This RFP is not an open call for external proposals. The work is to be carried
out by the maintainers of each core module and of Logos Core, and contributed to
the Logos-maintained repositories of those modules and their consumers through
their usual review and merge process. Once implemented, the standard's reference
documentation supersedes this document.

### Assumptions

The requirements rest on the assumptions below. Each opens with the assumption
itself, followed by what it is based on and the requirements that rest on it.
Each is for the core module and Logos Core maintainers to confirm or invalidate,
and one that is invalidated reopens the requirements that rest on it.

#### A1. A core module runs one service, and the standard describes that service

Every module in scope runs one long-lived service inside its Logos Core module
process, and the standard reports on and configures that service. Where a module
runs several, such as a LEZ module running both a node and a wallet, the
standard covers the one other modules depend on, and the module documents what
the others are.

**Basis:** every core module surveyed wraps an in-process library or node and
drives one service through it
([Appendix, section 1](../appendix/core-module-patterns.md#1-modules-surveyed)).
**Rests on it:** the single state and health of the status ([#3](#f-3) to
[#5](#f-5)), and restarting and resetting the service ([#33](#f-33),
[#34](#f-34)).

#### A2. A deployment runs on one Logos network

A Logos Core deployment, a Basecamp installation or a `logosctl` daemon, runs on
one Logos network, such as the Logos testnet: one delivery network, one storage
network, and one Logos Blockchain network. A LEZ node on that network may follow
several zones of it.

**Basis:** the delivery and storage modules already name their networks
`logos.test` and `logos.dev` alike, and Basecamp loads one instance of each
module
([Appendix, sections 3.5](../appendix/core-module-patterns.md#35-networks-and-where-their-settings-live)
and [7.4](../appendix/core-module-patterns.md#74-peering-and-remote-modules)).
**Rests on it:** Logos network names ([#20](#f-20)), the default network
([#24](#f-24)), and network identity ([#12](#f-12) to [#15](#f-15)). **If
invalidated:** modules serve several Logos networks at once, and every network
setting becomes a list as `follow` is.

#### A3. Logos Core will own module lifecycle and configuration

Logos Core will start the modules a deployment declares and restart them on
failure through its orchestration module, and will own each module instance's
configuration, delivering it at initialisation and applying a change to a
running module through a hook the module implements, as its draft specification
describes. The standard defines what a core module does within that model, and
what the model leaves to each module: application health, the configuration
fields core modules share, and the network a module serves.

**Basis:** the draft specification
([`spec-module-runtime.md:171-185`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-runtime.md#L171-L185),
[`spec-module-configuration.md:183-246`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-configuration.md#L183-L246)),
which leaves application readiness to each module's own contract
([`spec-module-runtime.md:601-626`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-runtime.md#L601-L626))
and defines no configuration field shared across modules
([`spec-module-configuration.md:63-67`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-configuration.md#L63-L67)).
Neither is implemented today
([Appendix, section 7](../appendix/core-module-patterns.md#7-logos-core-specification-and-implementation)).
**Rests on it:** starting on load ([#22](#f-22) to [#27](#f-27)) and the
configuration operations ([#28](#f-28) to [#32](#f-32)), whose relation to the
specification is an open question
([Configuration belongs to the runtime](#configuration-belongs-to-the-runtime-and-its-shape-to-the-standard)).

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
**Rests on it:** the three interface contracts and access control ([#39](#f-39)
to [#41](#f-41)).

#### A6. A consumer may reach its provider on another device

A module that depends on another core module may reach it in its own runtime or
in another runtime on another device, through Logos Core peering. A consumer
that reaches a remote provider can neither start it nor configure it: the draft
specification starts and stops a remote module only on its owner's authority,
and does not forward configuration operations to a remote owner.

**Basis:** the draft specification
([`spec-module-runtime.md:561-569`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-runtime.md#L561-L569),
[`:2534-2542`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-runtime.md#L2534-L2542))
and `logos-peering`, which imports a module from a paired runtime under a local
name
([`docs/api.md:164-182`](https://github.com/logos-co/logos-peering/blob/e7e6f300e38ccf870f3c2d5cdcab24ca08bc6016/docs/api.md#L164-L182)).
**Rests on it:** consumers that never start or configure their providers
([#35](#f-35)), and the expected-network check ([#36](#f-36)).

### Who uses it, and how it is deployed

**Callers.** The standard serves three kinds of caller:

- **applications**, Basecamp apps and `logosctl` scripts, that show a user
  whether the modules they rely on work, and send the user to the right place
  when they do not;
- **consumer modules**, such as chat over delivery, delivery over RLN, RLN over
  the LEZ node, and the LEZ node over the Logos Blockchain node, that check the
  provider they reach is healthy and on the network they expect;
- **operators**, through a settings view or `logosctl`, who read the peers and
  the configuration of a module and change it while it runs.

**Deployments.** A core module and the modules and applications that use it can
run:

- in one runtime on one device, as in Basecamp today;
- on separate devices of the same user: a delivery, storage, LEZ, and Logos
  Blockchain node on a home server or a Raspberry Pi, used by applications on a
  laptop or phone through peering;
- in an operator's infrastructure, serving the runtimes of many users.

The standard is the same in each. What changes is who may call the
administrative functions, which only the device's operator holds, and whether a
consumer can do anything about a provider it finds unhealthy or on another
network, which it cannot when the provider is remote. On a separate device the
consumer has no chance to pass the provider any configuration at all, which is
why a provider has to run correctly without one and a consumer has to check,
rather than set, the network the provider serves.

**Modules in scope.** The hard requirements apply to the Logos core modules: the
delivery module, the storage module, the Logos Blockchain module, the LEZ node
module ([RFP-027](./RFP-027-lez-node-api.md)), the RLN modules, and the chat
module. The Bitcoin, Monero, Zcash, and EVM node modules are invited to adopt
the standard ([Soft Requirements](#soft-requirements)); their shared daemon
shape is the closest existing precedent for it
([Appendix, section 2](../appendix/core-module-patterns.md#2-lifecycle-and-start)).

## 🔥 Why This Matters

Every core module surveyed waits, once loaded, for a caller to start it, and
most cannot start without a configuration file or object that only that caller
knows how to build
([Appendix, sections 2.1](../appendix/core-module-patterns.md#21-what-a-module-does-when-it-is-loaded)
and
[2.2](../appendix/core-module-patterns.md#22-starting-with-no-configuration)).
So the first application or module to reach a core module starts it, on the
network it chose, for every caller after it. The chat module starts the delivery
node, the delivery module starts RLN with the registries of its own preset, and
RLN tells its LEZ wallet which network to use
([Appendix, section 2.3](../appendix/core-module-patterns.md#23-who-starts-and-configures-whom)).
The chat module's own code records the consequence:

> delivery_module's lifecycle should be owned by the host, not the consumer …
> the first consumer to bootstrap configures the node for every consumer after
> it … Drop these calls once the host bootstraps delivery_module and exposes it
> ready-to-use

([`logos-chat-module` `rust-lib/src/actions.rs:439-444`](https://github.com/logos-co/logos-chat-module/blob/1e47ddce843b5ff387c4c441d432803ba34c5f20/rust-lib/src/actions.rs#L439-L444)).
A Basecamp user running a Logos Blockchain node opens the Blockchain app and
presses Start on every launch
([logos-basecamp#275](https://github.com/logos-co/logos-basecamp/issues/275)),
and the storage module and its consumers coordinate who starts it by treating a
failed `init` as a sign that someone else did
([Appendix, section 2.3](../appendix/core-module-patterns.md#23-who-starts-and-configures-whom)).
None of this works once the provider runs on another device: a chat application
on a laptop pointed at a delivery node on a Raspberry Pi has no way to start it
or tell it which network to join, and today no way to find out which network it
joined either.

Every module also reports its health in words of its own, and most reports leave
out what a user needs to act on
([Appendix, section 4](../appendix/core-module-patterns.md#4-health-and-status)).
The chat module's `health()` always returns true. The delivery module reports
RLN as ready when it holds no membership, so messages fail to send with nothing
to say why. The Logos Blockchain app reads its node's log file to tell a user
that the configured peers cannot be reached. Whether other nodes can open a
connection to a node, which decides whether a port needs forwarding, is reported
only by the storage module, inside a debug dump; the delivery library detects it
and only logs it. An application cannot tell a user whether to check their
internet connection, open a module's settings to finish setting it up, or wait,
because nothing distinguishes the three.

And a running module's configuration cannot be changed without unloading it or
recreating its node, except for a log level; no two modules name the same
setting the same way, whether a listening port, port mapping, or the network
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

| Area                                | Present                                                                                                                                                                                                                                                                                                                                    | Desired                                                                                                                                                                                                                                    |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Who starts a core module            | Its first consumer: `chat_ui` → `chat_module.init` → `delivery_module.createNode` and `start` → `rln_module.start` → `rln_lez_module.use_network`; `blockchain_ui` on the user's Start; `lez_explorer_ui` writes a sequencer configuration and starts it; the package downloader and `storage_ui` both call `init` and `start` on storage. | The module itself, when Logos Core loads it ([#22](#f-22)). No module or application calls another's lifecycle ([#35](#f-35)).                                                                                                             |
| Configuration needed to start       | A JSON object only the caller can build (delivery), a YAML file path (Logos Blockchain), a configuration file path and a funding key (LEZ), registries and epochs (RLN). Storage alone starts from its own defaults.                                                                                                                       | None. The module ships a default configuration for each Logos network and starts on the default one ([#23](#f-23), [#24](#f-24)).                                                                                                          |
| Which network                       | Whatever the first caller asked for. `delivery_module.createNode` runs once per process, so a second consumer either adopts the node blind or fails; `chat_ui` warns "Delivery network unknown".                                                                                                                                           | Each module reports the networks it serves under a global identifier ([#12](#f-12)), and a consumer checks the provider serves the one it expects, reporting a mismatch as an issue rather than reconfiguring the provider ([#36](#f-36)). |
| Pointing a consumer at its provider | An address in the consumer's configuration: RLN's LEZ sequencer URL, the LEZ node's Logos Blockchain HTTP URL.                                                                                                                                                                                                                             | The provider module, reached through Logos Core in the same runtime or a paired one ([#37](#f-37)).                                                                                                                                        |
| Health                              | A vocabulary per module; free-text errors; failures logged rather than reported; RLN alone says when a user has to act.                                                                                                                                                                                                                    | One status: state, health, and the issues behind it, each classed by what a user does about it, with peer, reachability, and sync summaries ([#3](#f-3) to [#11](#f-11)).                                                                  |
| Changing configuration              | Recreate the node (`destroy`, `init`, `start` on storage), or restart it with a new file path; delivery cannot be reconfigured at all.                                                                                                                                                                                                     | Read the value in force, change it, and have it applied in place or by restarting the service, as the operator allows, without unloading the module ([#28](#f-28) to [#32](#f-32)).                                                        |
| Shared settings                     | Ports, port mapping, bootstrap peers, and the network named differently by every module, and often only in a UI's metadata or an environment variable.                                                                                                                                                                                     | One set of common fields with the same names and meaning in every module ([#19](#f-19) to [#21](#f-21)).                                                                                                                                   |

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
   starts its own service on the default Logos network, `logos.test`. None calls
   another's lifecycle or configuration.
2. The LEZ node follows the zones its defaults list for `logos.test`. The RLN
   module's own presets list the registries of `logos.test`; it reaches the LEZ
   node through its module dependency and calls `check_network` with the zone of
   each registry. If the node does not follow one, because the user's LEZ node
   runs on a Raspberry Pi with other zones configured, RLN reports the issue
   `dependency_network_not_followed`, class `dependency`, action `manage`,
   pointing at the LEZ node's management intent, where the operator adds the
   zone. It does not try to configure the LEZ node.
3. If the user holds no membership, RLN reports a `setup` issue whose management
   intent opens the membership view. Delivery reports a `dependency` issue
   naming RLN, and its sends fail with an error carrying the RLN issue code
   ([#38](#f-38)).
4. The chat module checks that the delivery module serves the delivery network
   of `logos.test`, and reports `dependency_other_network` if it does not. The
   chat app reads the chat module's status and, following the `dependency`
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
`manage` names the Logos Core intent that opens a view able to resolve it, as
the Bitcoin, Monero, and Zcash wallets already hand a user over to the node app
with an intent such as `bitcoin.node.configure`
([Appendix, section 2.3](../appendix/core-module-patterns.md#23-who-starts-and-configures-whom)).
`blocking` says whether the service's main function is unavailable while the
issue lasts.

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

### Network identity and Logos networks

A consumer can only check that its provider serves the network it expects if
both name networks the same way. The standard gives every network a module
serves a global identifier, in the `namespace:reference` form of
[CAIP-2](https://standards.chainagnostic.org/CAIPs/caip-2), which
[RFP-027](./RFP-027-lez-node-api.md) already uses for LEZ chain identifiers and
which `eth_rpc_module` follows in keying chains by chain identifier. A chain
with a CAIP-2 profile uses its identifier; a module whose network has none, such
as delivery, whose network is a cluster, or storage, whose network is a set of
bootstrap nodes, defines one in the same form, derived from what decides whether
two of its nodes interoperate. Two modules on the same Logos network therefore
serve different network identifiers, and a consumer ships, in its own presets,
the identifier it expects of each provider on each Logos network, as the
delivery module ships RLN registry identifiers today.

The Logos network a module runs on is named the same way in every module:
`logos.test`, `logos.dev`, and so on, the names delivery and storage already
share. It is what a deployment chooses once, and what each module maps to its
own settings.

A module that follows several networks of one parent, as a LEZ node may follow
several zones on one Logos Blockchain network, reports each with its parent.
Checking a zone it does not follow then answers `not_followed`, which a consumer
reports as "the zone is not configured" and an operator fixes by adding it,
rather than `other_network`, which means the provider is on another network
altogether. Whether one LEZ node follows several zones is open
([RFP-027](./RFP-027-lez-node-api.md), Assumption A10); the standard supports
both.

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
Whether a deployment loads a core module at start-up, before any app needs it,
is Logos Core's and Basecamp's decision
([logos-basecamp#275](https://github.com/logos-co/logos-basecamp/issues/275)),
and outside this RFP.

A service a user has not set up still starts. It reports what is missing as a
`setup` issue, rather than refusing to load or waiting for a call, so that an
application can show the user what to do. A user who does not want the service
to run turns it off with the common `enabled` setting; the module stays loaded
and reports the service as `disabled`.

### Configuration belongs to the runtime, and its shape to the standard

The Logos Core draft makes a module's configuration a single value, checked
against a schema the module declares, owned by the runtime, delivered at
initialisation and never as a file path, and changed by staging a new value and
applying it, live through a hook the module implements or at its next start
([`spec-module-configuration.md:183-246`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-configuration.md#L183-L246)).
It defines the operations on it in Runtime Control, each authorised separately,
and none that a configuration change may use to start, stop, or grant anything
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
module-level view of them? The Logos Core maintainers are asked to decide; the
design decision log records the mapping either way (Supportability
[#7](#sup-7)).

### Function categories

Every function belongs to one of three categories, each its own interface
contract, so a deployer grants a category as a whole or any single function in
it ([#39](#f-39)):

- **User** (`core_status`): the status, its change event, and the network check.
  Every application and consumer module needs it, and it discloses nothing a
  user of the service should not see: counts rather than peer addresses, and no
  external address.
- **Operations** (`core_operations`): the peer list, which holds other
  operators' addresses, and the configuration schema and value, which hold this
  device's. They change nothing, and a deployer grants them to its monitoring
  and settings views.
- **Administrative** (`core_admin`): changing the configuration, restarting the
  service, and resetting its data. They are for the device's operator alone.

This is the split [RFP-027](./RFP-027-lez-node-api.md) makes for the LEZ node,
and that `logos-peering` makes for its own management methods, read-only for a
remote caller and read-write for the local operator
([`docs/api.md:22-32`](https://github.com/logos-co/logos-peering/blob/e7e6f300e38ccf870f3c2d5cdcab24ca08bc6016/docs/api.md#L22-L32)).

### Relation to the LEZ node API

[RFP-027](./RFP-027-lez-node-api.md) defines the LEZ node module's own API, and
leaves how a module is started and configured open, pending the pattern Logos
Core sets for every module. This RFP is that pattern for core modules. Its
`start_node`, `stop_node`, `query_settings`, and `reset_storage` give way to the
standard's starting on load and configuration operations; its peer count and
peer list are the standard's peer summary and peer list; and its `query_status`,
which carries LEZ-specific detail such as the stall reason and peer zones,
remains alongside the standard status, whose sync summary and issues it feeds.

### Open questions

What this RFP leaves for the core module and Logos Core maintainers to settle:

- **Where the configuration operations live**
  ([open question](#open-config-operations)): module contract or Runtime
  Control.
- **Network identifiers for delivery, storage, and Logos Blockchain**
  ([#13](#f-13)): the namespace and derivation of each.
- **Several zones in one LEZ node**
  ([Network identity and Logos networks](#network-identity-and-logos-networks)):
  the `follow` list or one module instance per zone, as
  [RFP-027](./RFP-027-lez-node-api.md) asks.
- **Choosing the Logos network for a whole deployment**
  ([Platform Dependencies](#-platform-dependencies)): whether Logos Core gives a
  deployment one setting that every core module's default follows.
- **Which modules hold the RLN registries** ([#35](#f-35)): the RLN module's
  presets, as proposed here, or delivery naming the registries it uses in each
  call.
- **The Bitcoin, Monero, Zcash, and EVM modules**: whether they move from the
  [Soft Requirements](#soft-requirements) into the hard scope.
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

"The module" below means each core module in scope
([Who uses it, and how it is deployed](#who-uses-it-and-how-it-is-deployed)),
and "the service" the long-lived service it runs
([Assumption A1](#a1-a-core-module-runs-one-service-and-the-standard-describes-that-service)).
Each requirement binds every module in scope unless it says otherwise. Where it
cites what a module does today, the appendix records the rest.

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
; a module's flat runtime module name
core.module_name = tstr .size (1..64)
; a network's global identifier, "<namespace>:<reference>" (#12, #13)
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
    "stopping" /
    "disabled" /
    "failed"

core.health = "ok" / "degraded" / "unavailable"

core.service_status = {
    state: core.service_state,
    health: core.health,
    issues: [* core.issue],
    networks: [* core.network],
    dependencies: [* core.dependency],
    ? p2p: core.p2p_summary,
    ? sync: core.sync_summary,
    ; when `state` last changed
    since: core.timestamp,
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
    blocking: bool,
    message: tstr .size (1..512),
    since: core.timestamp,
    ; present when `action` is "manage"
    ? manage: core.manage_target,
    ; present when `class` is "dependency"
    ? dependency: core.module_name,
}

; the Logos Core intent that opens a view able to resolve the issue
core.manage_target = {
    intent: tstr .size (1..128),
    ? section: tstr .size (1..64),
}

; -- networks --
core.network = {
    id: core.network_id,
    ? name: core.network_name,
    ; the network this one belongs to, such as a LEZ zone's Logos
    ; Blockchain network
    ? parent: core.network_id,
}

; -- what the service depends on --
core.dependency = {
    module: core.module_name,
    required: bool,
    state: "ok" /
        "degraded" /
        "unavailable" /
        "not_loaded" /
        "other_network" /
        "network_not_followed" /
        "unknown",
    remote: bool,
}

; -- the peer-to-peer node --
core.p2p_summary = {
    connectivity: "connected" / "limited" / "disconnected",
    inbound_peers: uint32,
    outbound_peers: uint32,
    reachability: "public" / "private" / "unknown",
    port_mapping: "mapped" / "failed" / "disabled",
    listening: [* core.listen_port],
}

core.listen_port = {
    name: tstr .size (1..32),
    protocol: "tcp" / "udp",
    port: uint .size 2,
    bound: bool,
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
    ; for a module that follows several networks of one parent (#14)
    ? follow: [* core.network_id],
    ? p2p: core.p2p_config,
    ? log_level: "error" / "warn" / "info" / "debug" / "trace",
}

core.p2p_config = {
    ? listen_address: tstr .size (1..256),
    ? ports: [* core.port_setting],
    ? port_mapping: "auto" / "upnp" / "nat_pmp" / "none",
    ? external_address: tstr .size (1..256),
    ? bootstrap_peers: [* tstr .size (1..1024)],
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
    ; the issue that caused the failure, when one did (#38)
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

Returns the state and health of the service, the issues behind them, the
networks it serves, and what it depends on.

03. <a id="f-3"></a>`service_status` MUST return a typed record carrying: the
    state of the service; its health; every issue in force; the networks it
    serves ([#12](#f-12)); each core module it depends on, with whether the
    dependency is required, its state as the module sees it, and whether it is
    reached in another runtime; for a module running a peer-to-peer node, the
    peer summary ([#9](#f-9)); for a module following a chain, the sync summary
    ([#10](#f-10)); when the state last changed; and a revision that increases
    with every change to the record.

04. <a id="f-4"></a>The state MUST be one of: `starting`, from load until the
    service runs; `running`; `restarting`, while it restarts to apply a
    configuration ([#30](#f-30)) or on request ([#33](#f-33)); `stopping`, while
    the module unloads; `disabled`, while the common `enabled` setting is false
    ([#27](#f-27)); and `failed`, when the service has stopped on an error it
    cannot recover from without a restart. A module whose service needs a user
    to set it up is `running`, with a `setup` issue ([#27](#f-27)).

05. <a id="f-5"></a>Health MUST follow from the state and the issues: `ok` when
    the state is `running` and no issue is in force; `unavailable` when the
    state is other than `running`, or a blocking issue is in force; and
    `degraded` otherwise. The module MUST NOT report `ok` while its service
    cannot perform its main function. Today the delivery module reports RLN as
    `Ready` when no membership exists, and sends then fail
    ([`logos-delivery-module` `docs/pages/rln.md:69-73`](https://github.com/logos-co/logos-delivery-module/blob/7e380543e7d491719ca9f2c329290dd7c22eb13e/docs/pages/rln.md#L69-L73)),
    and the chat module's `health()` returns true whatever its state
    ([`logos-chat-module` `rust-lib/chat_module.lidl:166-169`](https://github.com/logos-co/logos-chat-module/blob/1e47ddce843b5ff387c4c441d432803ba34c5f20/rust-lib/chat_module.lidl#L166-L169)).

06. <a id="f-6"></a>Each issue MUST carry its code, its class, the action a user
    takes, whether it is blocking, a message a user can read, and when it arose,
    as defined in
    [What a user does about an issue](#what-a-user-does-about-an-issue). An
    issue whose action is `manage` MUST name the Logos Core intent that opens a
    view able to resolve it, and that intent MUST be handled by a view that
    exists, whether the module's own or another's. An issue of class
    `dependency` MUST name the module it concerns, and a caller MUST be able to
    find the cause in that module's own status. A condition that has cleared
    MUST NOT remain listed.

07. <a id="f-7"></a>The module MUST report the conditions below, where they
    apply to its service, with these codes, classes, and actions, so that the
    same condition reads the same in every module:

    | Code                              | Class           | Action               | Condition                                                                                   |
    | --------------------------------- | --------------- | -------------------- | ------------------------------------------------------------------------------------------- |
    | `service_disabled`                | `configuration` | `manage`             | `enabled` is false ([#27](#f-27))                                                           |
    | `no_peers`                        | `network`       | `check_connectivity` | the node has no peer on the network it serves                                               |
    | `few_peers`                       | `network`       | `check_connectivity` | the node has fewer peers than it needs to work fully, a threshold the module documents      |
    | `not_reachable`                   | `network`       | `manage`             | other nodes cannot open a connection to this one ([#9](#f-9))                               |
    | `port_unavailable`                | `configuration` | `manage`             | a configured port could not be bound                                                        |
    | `syncing`                         | `network`       | `wait`               | the service is catching up with its chain ([#10](#f-10))                                    |
    | `sync_stalled`                    | `internal`      | `report`             | the service has stopped making progress on its chain                                        |
    | `dependency_unavailable`          | `dependency`    | `manage`             | a required dependency is not loaded, not running, or unhealthy                              |
    | `dependency_other_network`        | `dependency`    | `manage`             | a dependency serves another network than the one expected ([#36](#f-36))                    |
    | `dependency_network_not_followed` | `dependency`    | `manage`             | a dependency serves the expected parent network but not the network expected ([#36](#f-36)) |

    Whether `syncing` and `few_peers` are blocking is the module's to document.

08. <a id="f-8"></a>Every other condition the module reports MUST use a code of
    its own, and the documentation MUST list every code the module can report,
    with its class, action, whether it is blocking, and its management intent. A
    code MUST NOT change meaning between releases. The conditions the module
    detects today MUST be reported as issues rather than only logged or left to
    a caller to infer: among them, the RLN module's membership and keystore
    states as `setup` issues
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
    both run; whether port mapping succeeded; and each port it listens on, with
    whether it is bound. When reachability is `private`, the module MUST report
    `not_reachable`. Only the storage module reports reachability today, inside
    `debug()`, and no module reports inbound peers but `monerod_module`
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
    record whenever the state, the health, the set of issues, the networks, or
    the state of a dependency changes, and MAY emit it when a count changes, at
    most once per interval the module documents. Its revision MUST be that of
    the record it carries, so a caller that missed an event knows to read the
    status again. The daemon modules emit their status this way, as a JSON
    string; the delivery module emits connection changes and node start and stop
    as separate events.

##### Network identity

Which networks the service serves, under an identifier every module and consumer
shares, and whether it serves the one a caller expects
([Network identity and Logos networks](#network-identity-and-logos-networks)).

- **CAIP-2**: the `namespace:reference` chain identifier, which
  [RFP-027](./RFP-027-lez-node-api.md) adopts for LEZ chains.
- **EVM modules**: chains keyed by chain identifier, and `eth_rpc_module`'s
  comparison of the verified proxy's chain with the one asked for.

```cddl
core_status.check_network_request = {
    network: core.network_id,
    ? parent: core.network_id,
}

core_status.check_network_response = {
    result: "served" / "not_followed" / "other_network",
    networks: [* core.network],
} / {
    error: core.error,
}
```

Answers whether the service serves a network, and returns those it does.

12. <a id="f-12"></a>The status MUST list every network the service serves, each
    with its global identifier, the Logos network name it was configured from
    where it has one, and its parent network where it belongs to one, such as a
    LEZ zone to its Logos Blockchain network. The list MUST be answered in every
    state, from the configuration in force, without waiting for the service to
    connect: today the Logos Blockchain module reports its chain identifier only
    while the node runs, though its library computes it without one
    ([`logos-blockchain` `c-bindings/src/api/deployment.rs:27-34`](https://github.com/logos-blockchain/logos-blockchain/blob/445493b010c45601f4f38fb99e4b124f0668aa1c/c-bindings/src/api/deployment.rs#L27-L34)),
    the delivery module reports neither its preset nor its cluster, and neither
    LEZ module reports its channel
    ([Appendix, section 5.1](../appendix/core-module-patterns.md#51-what-each-module-reports)).
13. <a id="f-13"></a>A network identifier MUST take the `namespace:reference`
    form of CAIP-2. For a chain with a CAIP-2 namespace profile it MUST be the
    chain's CAIP-2 identifier; for LEZ it is the identifier
    [RFP-027](./RFP-027-lez-node-api.md) defines. For any other network,
    including the delivery and storage networks and the Logos Blockchain, the
    module's maintainers MUST define the namespace and the reference, derived
    from the parameters that decide whether two of its nodes interoperate, such
    as the delivery cluster, so that every node of a network computes the same
    identifier and nodes of different networks never do. The documentation MUST
    state the derivation and the identifier for each Logos network the module
    ships. **Open question:** the derivation for each of the delivery, storage,
    and Logos Blockchain networks.
14. <a id="f-14"></a>`check_network` MUST answer `served` when the service
    serves the network named; `not_followed` when it does not, but a parent is
    named and the service serves that parent, as a LEZ node asked for a zone it
    does not follow on the Logos Blockchain network it reads; and
    `other_network` otherwise. A module that can follow several networks of one
    parent MUST take them as the common `follow` setting ([#19](#f-19)), so an
    operator adds one rather than replacing the module's network.
15. <a id="f-15"></a>A change to the networks the service serves, by a
    configuration change ([#30](#f-30)), MUST be reported in the status and its
    change event before the service serves the new network, so that every
    consumer can check it again ([#36](#f-36)).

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
([Configuration belongs to the runtime](#configuration-belongs-to-the-runtime-and-its-shape-to-the-standard)).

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
    networks: [* core.network_preset],
    default_network: core.network_name,
    ; the fields, by path, that the module applies only by restarting
    ; its service
    restart_fields: [* tstr .size (1..128)],
} / {
    error: core.error,
}

core.network_preset = {
    name: core.network_name,
    networks: [* core.network],
}
```

Returns what the module's configuration can hold, and the networks it ships.

17. <a id="f-17"></a>`service_config_schema` MUST return the CDDL schema of the
    module's own fields, each Logos network the module ships settings for with
    the network identifiers it serves on it, and the default network, and MUST
    answer in every state, before any configuration has been set. Today the
    delivery module's `getAvailableConfigs` fails until `createNode` has
    accepted a configuration
    ([`logos-delivery-module` `src/delivery_module_plugin.cpp:1437-1454`](https://github.com/logos-co/logos-delivery-module/blob/7e380543e7d491719ca9f2c329290dd7c22eb13e/src/delivery_module_plugin.cpp#L1437-L1454)),
    and no other module lists its networks.
18. <a id="f-18"></a>The module MUST apply every field it can while its service
    runs, and MUST list as restart fields only those it cannot. The
    documentation MUST give, for every field, its type, unit, default, the value
    each shipped network gives it, and whether a change applies live or by
    restarting the service. Today no module applies a change in place but the
    storage module's log level
    ([Appendix, section 3.3](../appendix/core-module-patterns.md#33-changing-configuration-while-running)).
19. <a id="f-19"></a>The module MUST take the common fields of
    `core.common_config` where they apply to its service, with the names, types,
    and meaning defined here, and MUST NOT define a field of its own for what a
    common field carries: whether the service runs (`enabled`), the Logos
    network (`network`), the networks followed within it (`follow`), and for a
    peer-to-peer node, the listening address, each listening port by name, port
    mapping, the external address, bootstrap peers, and the peer limit; and the
    log level. A setting the module's existing configuration carries under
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

22. <a id="f-22"></a>When Logos Core loads the module, it MUST start its service
    without any call from an application, a consumer module, or an operator, and
    MUST NOT expose a function whose purpose is to start its service for the
    first time. Loading MUST NOT wait for the service to run: the module answers
    its status as `starting` at once ([#2](#f-2)). Today no core module in scope
    starts its service on load except the RLN modules, in part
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
24. <a id="f-24"></a>The default configuration MUST run the service on the
    default Logos network, which the documentation of the standard names and
    which MUST be the same for every core module.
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
    ; the revision the new value was made from
    revision: uint64,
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
    patch, and the revision it was made from, and MUST refuse, with an error of
    its own and without changing anything, a value made from a revision other
    than the current one, so that two operators never overwrite each other's
    change unseen. It MUST refuse a value that does not meet the schema, names a
    network the module does not ship, or sets a field the module cannot accept,
    naming each field it refused, and change nothing.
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

33. <a id="f-33"></a>`restart_service` MUST stop and start the service, with any
    staged value applied, without unloading the module, so that the module's
    consumers keep their routes to it, and MUST answer once the service runs
    again or has failed.
34. <a id="f-34"></a>`reset_service_data` MUST remove the data the service keeps
    for the network named, by default the one in force, and leave its
    configuration, restarting the service if it serves that network. Three
    modules offer this today, each in its own form: `bitcoind_module`'s
    `resetData`, the Logos Blockchain module's `purge_state`, and the LEZ
    modules' `reset_storage`
    ([Appendix, section 2.4](../appendix/core-module-patterns.md#24-stopping-restarting-and-unloading)).

##### Using other core modules

How a module that depends on another core module uses it, whether the provider
runs in the same runtime or in a paired one
([Assumption A6](#a6-a-consumer-may-reach-its-provider-on-another-device)).

35. <a id="f-35"></a>A module MUST NOT start, stop, restart, or configure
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
    operator's view does.
36. <a id="f-36"></a>A module that depends on a core module serving a network
    MUST check, with `check_network`, that the provider serves the network it
    expects on the Logos network it runs on, when it first reaches the provider
    and whenever the provider's status reports a change of networks, and MUST
    report a provider that does not as a `dependency` issue,
    `dependency_other_network` or `dependency_network_not_followed`, which keeps
    its own health from being `ok`. It MUST ship the network identifiers it
    expects of each provider for each Logos network it supports. It MUST NOT
    reconfigure the provider to match. Today `chat_module` cannot tell which
    network a delivery node it did not create is on
    ([`logos-chat-module` `rust-lib/chat_module.lidl:86-92`](https://github.com/logos-co/logos-chat-module/blob/1e47ddce843b5ff387c4c441d432803ba34c5f20/rust-lib/chat_module.lidl#L86-L92)),
    and `rln_lez_module`'s refusal to re-point a wallet at another network is
    the only such check in the messaging stack.
37. <a id="f-37"></a>A module that uses the service of another core module MUST
    reach it through that module, as a Logos Core dependency the runtime routes
    to an instance in the same runtime or a paired one, and MUST NOT reach it
    through an address in its own configuration. Today the RLN module reaches
    LEZ through a sequencer URL its LEZ wallet module maps from a network name,
    and the LEZ modules reach the Logos Blockchain node through an HTTP URL in
    their configuration files, while declaring no dependency on the Logos
    Blockchain module
    ([Appendix, section 2.3](../appendix/core-module-patterns.md#23-who-starts-and-configures-whom)).

##### Surface-wide obligations

38. <a id="f-38"></a>Every function of the three contracts MUST fail with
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

39. <a id="f-39"></a>Every function of the standard MUST belong to the category
    of its contract ([Function categories](#function-categories)): the user
    category holds `service_status`, `service_status_changed`, and
    `check_network`; the operations category `service_peers`,
    `service_config_schema`, `service_config`, and `service_config_changed`; and
    the administrative category `set_service_config`, `restart_service`, and
    `reset_service_data`. The three contracts are separate so that a deployer
    grants each as a whole, as the specification requires of a separately
    visible subset of a contract
    ([`spec-module-capability-authority.md:271`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-capability-authority.md#L271)).
40. <a id="f-40"></a>An operations or administrative function MUST be reachable
    only by a consumer a grant admits to it, as the Logos Core runtime enforces.
    The module MUST NOT treat a caller identity as authorisation, and MUST NOT
    carry grants in its configuration, which the specification forbids
    ([`spec-module-configuration.md:58`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-configuration.md#L58)).
    Until Logos Core enforces method grants
    ([logos-liblogos#232](https://github.com/logos-co/logos-liblogos/pull/232)),
    the documentation MUST state that the operations and administrative
    functions are open to every caller the module's access policy admits.
41. <a id="f-41"></a>A call Logos Core refuses arrives as `NOT_AUTHORISED` and
    never reaches the module, and the documentation MUST state that a caller
    does not retry it.

#### Usability

1. <a id="use-1"></a>The delivery MUST include, for each module in scope, its
   CDDL module schema declaring the three contracts in `_implements`, with the
   configuration schema of its own fields.
2. <a id="use-2"></a>Every function of the standard MUST be callable through
   `logosctl` on every module in scope, and the documentation MUST give a
   working `logosctl` invocation of each, with an example response, including:
   reading the status of a module that is starting, running with a `setup`
   issue, and disabled; checking a network served, one not followed, and another
   network; reading the configuration schema and value; changing a live field,
   changing a restart field with and without a restart allowed; and restarting
   the service. The documentation MUST state how a caller reads and writes the
   module's own configuration fields, which travel as encoded bytes
   ([`core.config`](#shared-types)).
3. <a id="use-3"></a>The delivery MUST include a guide for application
   developers on presenting the health of the core modules an application uses:
   reading and following the status, following `dependency` issues to their
   cause, what to tell a user for each class and action, and opening the
   management intent of a `manage` issue.
4. <a id="use-4"></a>The delivery MUST include a guide for operators on running
   the core modules on one device and using them from another through peering:
   choosing the Logos network, forwarding the default ports or turning on port
   mapping, reading peers and reachability, and adding a zone to a LEZ node a
   consumer reports as not followed.
5. <a id="use-5"></a>Every issue message MUST be written for the user who reads
   it, say what is wrong in the terms of the service rather than of its
   implementation, and be accompanied in the documentation by what the user does
   about it.
6. <a id="use-6"></a>Every `logosctl` invocation in the documentation MUST run
   as a doctest in CI, so the documented commands cannot drift from the modules,
   as the delivery and storage modules run theirs.

#### Reliability

1. <a id="rel-1"></a>The status MUST reflect a condition within a bounded time
   the module documents: a lost last peer, a port nobody can reach, a stalled
   sync, a dependency gone or on another network.
2. <a id="rel-2"></a>A service that fails MUST NOT take its module down: the
   module MUST report `failed` with an issue naming the failure, keep serving
   `core_status`, and run again after `restart_service`. Where Logos Core offers
   a way for a module to report a failure it cannot recover from, such as the
   draft's `report_failure`, the module MUST use it.
3. <a id="rel-3"></a>A consumer MUST keep working across its provider's restart,
   by reconnecting and checking the provider's network again, without being
   restarted itself.
4. <a id="rel-4"></a>A module MUST start with its default configuration, and
   report an issue, when the configuration it holds cannot be read, rather than
   fail to load.

#### Performance

1. <a id="perf-1"></a>`service_status` and `check_network` MUST answer within a
   bound the documentation states, measured on stated hardware, in every state
   of the service, including while it starts, restarts, or is busy.
2. <a id="perf-2"></a>The documentation MUST state, for each module, the time
   from load to `running` on its default configuration with an empty store, and
   with a store already synced, on stated hardware and connection.
3. <a id="perf-3"></a>The documentation MUST state the time each restart field
   takes to apply, from `set_service_config` to the service running again.

#### Supportability

1. <a id="sup-1"></a>The three contracts and their supporting schema MUST be
   delivered as CDDL documents in the profile of the Logos Core draft
   specification, in the repository of [#1](#f-1), with the schema root of each.
2. <a id="sup-2"></a>The delivery MUST include a conformance test suite, run in
   CI against every module in scope loaded in a Logos Core runtime, that checks
   at least: the module starts on load with no configuration and reaches
   `running`, or `running` with a `setup` issue; the status answers in every
   state; health follows the issues; a status change emits its event;
   `check_network` answers each of its three results; a live and a restart field
   are applied as [#30](#f-30) requires; a stale revision and an invalid value
   are refused and change nothing; the configuration survives a reload; and
   `enabled` false disables the service.
3. <a id="sup-3"></a>Each module's tests MUST cover every issue it can report,
   and a consumer module's tests MUST cover its provider missing, unhealthy, on
   another network, and not following the network expected, with the provider in
   the same runtime and, once Logos Core supports it, in a paired one.
4. <a id="sup-4"></a>CI MUST build and test every module in scope and its
   consumers, and MUST be green on the default branch of every repository the
   work lands in.
5. <a id="sup-5"></a>Every consumer of a module in scope that starts or
   configures it today
   ([Appendix, section 2.3](../appendix/core-module-patterns.md#23-who-starts-and-configures-whom))
   MUST be changed to use the standard instead, in the same release as the
   module. A function of a module whose purpose was to start or first configure
   its service, such as `createNode`, `init`, `start`, `start_sequencer`, or
   `start_indexer`, MUST be removed, or kept for one documented release as a
   function that changes nothing and reports success, with its removal
   announced.
6. <a id="sup-6"></a>Each module's documentation MUST state its issue codes
   ([#8](#f-8)), its network identifiers for each Logos network ([#13](#f-13)),
   its configuration fields ([#18](#f-18)), its default ports ([#21](#f-21)),
   and its dependencies with the networks it expects of each ([#36](#f-36)).
7. <a id="sup-7"></a>The delivery MUST include a design decision log in the
   repository of [#1](#f-1) recording each major design decision: the context,
   the options considered, the option chosen, and the rationale and trade-offs,
   among them how the configuration operations map onto Logos Core's
   ([open question](#open-config-operations)). The log MUST be current at each
   milestone delivery.
8. <a id="sup-8"></a>The delivery MUST include an API reference for the three
   contracts, generated from their CDDL rather than maintained by hand.

#### + Privacy

1. <a id="priv-1"></a>The user category MUST NOT disclose an address: not the
   device's external address, nor a peer's, which are in the operations
   category. Issue messages MUST NOT carry an address, a key, a credential, or
   anything a caller of the user category could not otherwise read.
2. <a id="priv-2"></a>The configuration MUST NOT hold credentials or keys, which
   the Logos Core draft forbids in module configuration; a module that needs a
   secret keeps it in a keystore of its own and reports a locked one as a
   `setup` issue.

### Soft Requirements

If possible.

1. <a id="soft-1"></a>The Bitcoin, Monero, and Zcash daemon modules, their node
   modules, and the EVM modules SHOULD implement the standard, mapping their
   existing `status()`, `configure`, and `getConfig` onto it.
2. <a id="soft-2"></a>The standard SHOULD include, in the operations category, a
   function returning the module's metrics in OpenMetrics text, which the
   delivery, storage, and Logos Blockchain modules each serve today under a name
   of their own, and one returning the last lines of the service's log, as the
   daemon modules' `logTail` does.
3. <a id="soft-3"></a>Basecamp SHOULD show the health of each loaded core module
   in its module view, from the standard status, with its issues and their
   management intents, in place of its load-state badge alone.
4. <a id="soft-4"></a>A module SHOULD report the progress of a `setup` issue
   that takes time, such as an RLN membership awaiting funding, through its own
   API, and name it in the issue message.

### Out of Scope

The following are explicitly excluded from this RFP:

- **What Logos Core provides.** Deciding which modules a deployment loads and
  when, restart policy after a crash, holding and delivering module
  configuration, granting categories to callers, and peering are the
  framework's. The standard defines what a core module does within them.
- **Each module's own API.** Messaging, storage, chain reads, and every other
  function a module offers beyond the standard are defined by its own
  specification, such as [RFP-027](./RFP-027-lez-node-api.md) for the LEZ node.
- **Redesigning the management views.** The views that handle a module's
  management intent are the existing applications, changed only as far as
  [#6](#f-6) and [#35](#f-35) need.
- **Registering CAIP-2 namespaces** for the network identifiers the module
  maintainers define.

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
  [#40](#f-40) depends on them.
- **Peering.** Reaching a provider in another runtime ([#37](#f-37)) needs
  `logos-peering` integrated in Logos Core and `logosctl`, which is not on their
  default branches.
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
