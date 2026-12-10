# Appendix: Core Module Patterns

## How to read this appendix

This appendix records how Logos Core core modules behave today: how they start,
how they are configured, and how they report health and status. It is
descriptive. It records the patterns as built, so that the RFP can set the
present against the desired, and it makes no recommendation.

The survey covers the messaging stack (delivery, chat, and the rate-limiting
nullifier modules, "RLN"), storage, Logos Blockchain, the Logos Execution Zone
("LEZ") modules, the foreign-chain modules (Bitcoin, Monero, Zcash, EVM), and
the Logos Core runtime. It also covers the apps and modules that start or
configure those modules, because who starts a module is part of its present
contract.

Everything below was read from source on 2026-11-30 at the commits below, the
head of each repository's default branch that day. The Version column places
each commit against the repository's release tags: a tag alone means the commit
is that tag, "+ N" means N commits after it, and "before" means the release was
tagged on a release branch N commits after the default branch. Permalinks cite
the commit, so they keep pointing at the code that was read.

| Repository                                        | Version                                  | Commit     | Role                                                |
| ------------------------------------------------- | ---------------------------------------- | ---------- | --------------------------------------------------- |
| `logos-co/logos-delivery-module`                  | `v0.4.0-rc.5`                            | `7e38054`  | `delivery_module` 0.4.0                             |
| `logos-messaging/logos-delivery`                  | `v0.41.0-rc.0` + 32                      | `e5c1cf3`  | Library wrapped by `delivery_module`                |
| `logos-co/logos-chat-module`                      | `v0.4.0` + 1                             | `1e47ddc`  | `chat_module` 0.4.0                                 |
| `logos-messaging/logos-chat`                      | untagged                                 | `df43053`  | Chat library (not a module)                         |
| `logos-co/logos-chat-ui`                          | `v0.4.0` + 1                             | `b3d5ed3`  | `chat_ui` app (caller)                              |
| `logos-co/logos-rln-module`                       | untagged                                 | `30155f9`  | `rln_module` 0.20.0                                 |
| `logos-co/logos-rln-lez-module`                   | untagged                                 | `a8b9830`  | `rln_lez_module` 6.3.0                              |
| `logos-co/logos-rln-modules`                      | untagged                                 | `d9f8b3d`  | Older RLN monorepo with the membership UI (caller)  |
| `logos-co/logos-lez-rln`                          | untagged                                 | `ef874a4`  | RLN registry program and deployments (not a module) |
| `logos-co/logos-storage-module`                   | `v3.1.0`                                 | `bded2b2`  | `storage_module`                                    |
| `logos-storage/logos-storage-nim`                 | `v0.6.0`                                 | `e614fea`  | `libstorage`, wrapped by `storage_module`           |
| `logos-co/logos-storage-ui`                       | `v3.1.0` + 1                             | `c6fc695`  | `storage_ui` app (caller)                           |
| `logos-co/logos-package-downloader-module`        | untagged                                 | `cd3a504`  | `package_downloader` module (caller)                |
| `logos-blockchain/logos-blockchain-module`        | 1 commit before `0.4.0`                  | `60a768f`  | `blockchain_module`                                 |
| `logos-blockchain/logos-blockchain`               | `0.4.0`                                  | `445493b`  | Node and C bindings locked by `blockchain_module`   |
| `logos-blockchain/logos-blockchain-ui`            | `0.4.0`                                  | `2e79265`  | `blockchain_ui` app (caller)                        |
| `logos-blockchain/logos-execution-zone-module`    | untagged                                 | `bffb708`  | `lez_core` module                                   |
| [LEZ node module repository][t1]                  | untagged                                 | `87463b1`  | LEZ node module                                     |
| `logos-blockchain/logos-execution-zone`           | `v0.4.0-rc6` + 23 (latest tag `v0.4.1`)  | `290ede4`  | LEZ sequencer, `core_ffi`, network files            |
| `logos-blockchain/logos-execution-zone`           | `v0.3.1`                                 | `1a003bf`  | LEZ `v0.3.1`, the LEZ node module's pin             |
| `logos-blockchain/lez-explorer-ui`                | untagged                                 | `dbc1c69`  | `lez_explorer_ui` app (caller)                      |
| `logos-blockchain/logos-execution-zone-wallet-ui` | untagged (`v1.2.1` is on another branch) | `c25746c`  | `lez_wallet_ui` app (caller)                        |
| `logos-blockchain/logos-amm-module`               | untagged                                 | `0efc26a`  | `amm_module` (declares `lez_core`)                  |
| `logos-co/logos-bitcoind-module`                  | untagged                                 | `12f359e`  | `bitcoind_module`                                   |
| `logos-co/logos-bitcoin-node-module`              | untagged                                 | `680bda0`  | `bitcoin_node_module`                               |
| `logos-co/logos-monerod-module`                   | untagged                                 | `b921a3f`  | `monerod_module`                                    |
| `logos-co/logos-monero-node-module`               | untagged                                 | `179c0a8`  | `monero_node_module`                                |
| `logos-co/logos-zebrad-module`                    | untagged                                 | `ab43ad3`  | `zebrad_module`                                     |
| `logos-co/logos-zcash-node-module`                | untagged                                 | `0e0d6b7`  | `zcash_node_module`                                 |
| `logos-co/logos-evm-eth-rpc-module`               | untagged                                 | `9590ff3`  | `eth_rpc_module`                                    |
| `logos-co/logos-evm-wallet-backend-module`        | untagged                                 | `25cadae`  | `wallet_backend_module` (EVM)                       |
| `logos-co/logos-verified-proxy-module`            | untagged                                 | `3c4dd15`  | `verified_proxy_module`                             |
| `logos-co/logos-bitcoind-ui`                      | untagged                                 | `b2b036a`  | `bitcoind_ui` app (caller)                          |
| `logos-co/logos-monerod-ui`                       | untagged                                 | `1068ae8`  | `monerod_ui` app (caller)                           |
| `logos-co/logos-zebrad-ui`                        | untagged                                 | `3b4f4e9`  | `zebrad_ui` app (caller)                            |
| `logos-co/logos-bitcoin-wallet-ui`                | untagged                                 | `d73847a`  | Bitcoin wallet UI (caller)                          |
| `logos-co/logos-monero-wallet-ui`                 | untagged                                 | `0bad932`  | Monero wallet UI (caller)                           |
| `logos-co/logos-zcash-wallet-ui`                  | untagged                                 | `908ba4c`  | Zcash wallet UI (caller)                            |
| `logos-co/logos-bitcoin-wallet-backend`           | untagged                                 | `207aca3`  | Bitcoin wallet backend (caller)                     |
| `logos-co/logos-monero-wallet-backend`            | untagged                                 | `587e954`  | Monero wallet backend (caller)                      |
| `logos-co/logos-zcash-wallet-backend`             | untagged                                 | `d49db93`  | Zcash wallet backend (caller)                       |
| `logos-co/logos-bitcoin-wallet-core-module`       | untagged                                 | `e80fa5e`  | Bitcoin wallet core (caller)                        |
| `logos-co/logos-zcash-wallet-core-module`         | untagged                                 | `75d8218`  | Zcash wallet core (caller)                          |
| `logos-co/logos-eth-rpc-ui`                       | untagged                                 | `37338ab`  | `eth_rpc_ui` app (caller)                           |
| `logos-co/logos-eth-wallet-backend`               | untagged                                 | `23b6423`  | EVM wallet backend (caller)                         |
| `logos-co/logos-verified-proxy-ui`                | untagged                                 | `552125d`  | `verified_proxy_ui` app (caller)                    |
| `logos-co/logos-lips`                             | draft branch, untagged                   | `6cac8335` | Draft Logos Core specifications                     |
| `logos-co/logos-liblogos`                         | `0.3.1` + 9                              | `af19e51`  | Logos Core runtime library                          |
| `logos-co/logos-protocol`                         | untagged                                 | `9d59f5d`  | Module implementation C interface                   |
| `logos-co/logos-logoscore-cli`                    | untagged                                 | `75ecb73`  | `logosctl` daemon and command line                  |
| `logos-co/logos-basecamp`                         | 8 commits before `0.4.0`                 | `db08a86`  | Basecamp desktop app (caller)                       |
| `logos-co/logos-peering`                          | untagged                                 | `e7e6f30`  | Peering between runtimes                            |
| `logos-co/logos-module-builder`                   | `0.3.3` + 13                             | `c1572d8`  | Module tooling and `metadata.json` schema           |
| `logos-co/logos-modules-state-module`             | untagged                                 | `726c4b7`  | `modules_state` lifecycle registry                  |
| `logos-co/logos-module`                           | untagged                                 | `a6ac9bd`  | Module library (instance directories)               |

The LEZ node module is built against LEZ `v0.3.1` (`1a003bf`), and its LEZ code
is cited at that commit because it differs from the default branch. `lez_core`
is built against LEZ `v0.4.1` (`3478211`); the LEZ files cited at `290ede4` are
byte-identical at `3478211`.

"Draft spec" means the `logos-lips` branch `draft/logos-core-module-specs`
([logos-co/logos-lips#317](https://github.com/logos-co/logos-lips/pull/317),
status `raw`). None of it is implemented. Section 7 keeps the draft spec and
today's implementation apart.

Module names are those in each `metadata.json`. A "caller" is an app or module
that starts, configures or reads another module. The "instance directory" is the
per-instance persistence path that Logos Core gives a module at load.

## 1. Modules surveyed

"Starts on load" means the module brings up a service, node or background work
of its own when Logos Core loads it, with no call from another module.

| Module                  | Repository                        | What it wraps                                            | Declared dependencies                             | Starts on load  |
| ----------------------- | --------------------------------- | -------------------------------------------------------- | ------------------------------------------------- | --------------- |
| `delivery_module`       | `logos-delivery-module`           | In-process Nim library via C interface                   | `rln_module`; optional `libp2p_module`            | no              |
| `chat_module`           | `logos-chat-module`               | In-process Rust library; transport via `delivery_module` | `delivery_module`                                 | no              |
| `rln_module`            | `logos-rln-module`                | In-process Rust library; registry via `rln_lez_module`   | `rln_lez_module`, allocation client               | partly          |
| `rln_lez_module`        | `logos-rln-lez-module`            | In-process LEZ wallet; remote RPC to a sequencer         | none                                              | yes             |
| `storage_module`        | `logos-storage-module`            | In-process Nim library via C interface                   | none                                              | no              |
| `blockchain_module`     | `logos-blockchain-module`         | Node in-process via C library                            | none                                              | no              |
| `lez_core`              | `logos-execution-zone-module`     | In-process Rust library: wallet and sequencer            | none                                              | no              |
| LEZ node module         | see commit table                  | In-process Rust library; HTTP to Logos Blockchain        | none                                              | no              |
| `bitcoind_module`       | `logos-bitcoind-module`           | Daemon in-process via C library                          | optional `tor_module`                             | no              |
| `bitcoin_node_module`   | `logos-bitcoin-node-module`       | Remote sources registry; no node                         | `tor_module`; optional `bitcoind_module`          | partly          |
| `monerod_module`        | `logos-monerod-module`            | Daemon in-process via C library                          | none                                              | no              |
| `monero_node_module`    | `logos-monero-node-module`        | Remote RPC client; no node                               | `tor_module`; optional `monerod_module`           | no              |
| `zebrad_module`         | `logos-zebrad-module`             | Daemon in-process via C library                          | none                                              | no              |
| `zcash_node_module`     | `logos-zcash-node-module`         | Remote server registry; no node                          | `tor_module`; optional `zebrad_module`            | partly          |
| `eth_rpc_module`        | `logos-evm-eth-rpc-module`        | Remote RPC client and chain registry                     | optional `modules_state`, `verified_proxy_module` | no              |
| `wallet_backend_module` | `logos-evm-wallet-backend-module` | EVM wallet coordinator; no node                          | `eth_rpc_module` and four others                  | partly          |
| `verified_proxy_module` | `logos-verified-proxy-module`     | In-process light client                                  | `beacon_api_module`                               | partly (opt-in) |

None of these modules spawns a subprocess or bundles an executable. Each of the
three foreign daemon modules pairs with a "node" module that holds the
per-network list of remote sources and treats the daemon as one optional local
source. `monerod_module` calls `tor_module` by name without declaring it. The
EVM family has only the remote half, plus an in-process light client.

## 2. Lifecycle and start

### 2.1 What a module does when it is loaded

Logos Core gives a loaded module its path, an instance id and its instance
directory, and nothing else (section 7.2). Module-builder modules then get an
`onContextReady()` hook, "which runs once the module is wired"
([`getting-started.md#L102-L104`](https://github.com/logos-co/logos-module-builder/blob/c1572d8fab858151e2547c752a856dc96215c290/docs/getting-started.md#L102-L104)).
What modules do then falls into three groups.

**Nothing.** `delivery_module`'s constructor only logs
([`delivery_module_plugin.cpp#L312-L318`](https://github.com/logos-co/logos-delivery-module/blob/7e380543e7d491719ca9f2c329290dd7c22eb13e/src/delivery_module_plugin.cpp#L312-L318)).
`chat_module` is installed on its first call
([`lib.rs#L222-L227`](https://github.com/logos-co/logos-chat-module/blob/1e47ddce843b5ff387c4c441d432803ba34c5f20/rust-lib/src/lib.rs#L222-L227)).
`storage_module`, `blockchain_module`, `lez_core` and the LEZ node module create
nothing until called.

**Reads saved settings, starts no service.** `bitcoind_module` reads its
settings and state files and subscribes to `tor_module` events
([`bitcoind_module_impl.cpp#L123-L142`](https://github.com/logos-co/logos-bitcoind-module/blob/12f359e087bec3a2b113ea6396dbbe263e35bcb5/src/bitcoind_module_impl.cpp#L123-L142)).
`monerod_module` and `zebrad_module` load their settings. `monero_node_module`
loads its node list and `callers.json`, and starts no thread. `eth_rpc_module`
opens `chains.json`; "It never seeds them itself".

**Starts work of its own.** These are listed as "self-start on load" in section
2.3:

1. `rln_module` opens its keystore, resumes its membership poller and runs an
   auto-unlock that provisions a random keystore secret on a fresh store. Its
   rate-limiting half waits for `start()`.
2. `rln_lez_module` begins wallet bring-up.
3. `bitcoin_node_module` and `zcash_node_module` start a Tor follower and a
   health poller; asking `tor_module.status()` starts Tor. `zcash_node_module`
   also seeds its server presets when it has no saved file.
4. `wallet_backend_module` loads or seeds six default chains and pushes each
   into `eth_rpc_module`.
5. `verified_proxy_module` applies its environment and saved configuration and
   starts if `autoStart` is true (default false). It is the only module with an
   auto-start flag.

### 2.2 Starting with no configuration

| Module                                      | Start call                             | No config? | Requirement or default                                                          |
| ------------------------------------------- | -------------------------------------- | ---------- | ------------------------------------------------------------------------------- |
| `delivery_module`                           | `createNode(cfg)`, `start()`           | partly     | JSON object required; `{}` gives preset `""`, RLN off ([`rln_presets.cpp`][t2]) |
| `chat_module`                               | `init(ChatConfig)`                     | yes        | Preset defaults to `logos.test` ([`lib.rs`][t3])                                |
| `rln_module`                                | `start(config_json)`                   | no         | `epoch_size_sec`, "no safe default" ([`rln_module.lidl`][t4])                   |
| `rln_lez_module`                            | none                                   | partly     | Waits `pending`, "no network selected" ([`wallet.rs`][t5])                      |
| `storage_module`                            | `loadConfigOrDefault`, `init`, `start` | yes        | Default network `logos.test` ([`storage_module_plugin.cpp`][t6])                |
| `blockchain_module`                         | `start(config_path, deployment)`       | no         | Config path or `LB_CONFIG_PATH` ([`logos_blockchain_module.cpp`][t7])           |
| `lez_core`                                  | `setup_sequencer`, `start_sequencer`   | no         | Config file and funding key; wallet paths and password                          |
| LEZ node module                             | start method                           | no         | Absolute config path ([sample config][t8] not used as default)                  |
| `bitcoind_module`                           | `start(network)`                       | yes        | Defaults merged with stored values ([`bitcoind_module_impl.cpp`][t9])           |
| `monerod_module`                            | `start(network)`                       | yes        | Defaults ([`monerod_module_impl.cpp`][t10])                                     |
| `zebrad_module`                             | `start(network)`                       | yes        | Defaults; regtest needs activation heights                                      |
| `bitcoin_node_module`, `monero_node_module` | none                                   | partly     | Unconfigured until a caller runs `init_defaults`                                |
| `zcash_node_module`                         | none                                   | yes        | Seeds presets on load                                                           |
| `eth_rpc_module`                            | none                                   | partly     | Seeds chains only on `init_defaults` ([`README.md`][t11])                       |
| `verified_proxy_module`                     | `configure`, `start()`                 | no         | `trustedBlockRoot` required ([`verified_proxy_impl.h`][t12])                    |

Several "yes" entries carry conditions. `chat_module.init` fails if the host
gave no instance directory or the contact registry is unreachable.
`storage_module`'s default fails without an instance directory, and calling
`init("{}")` directly adds no bootstrap nodes. `bitcoind_module` refuses to
start without an instance directory or while a node runs.
`verified_proxy_module.start()` blocks until the first light-client sync, up to
120 s.

**Paths a caller must know.** `storage_module` needs none; its data directory
defaults to `<instance directory>/data`, and the storage UI notes "only the
module knows it"
([`StorageBackend.cpp#L42-L43`](https://github.com/logos-co/logos-storage-ui/blob/c6fc695ce5ce320bb32c643cf5915ce85465182d/src/StorageBackend.cpp#L42-L43)).
`blockchain_module` needs the config path returned by `generate_user_config`,
and forgets it on stop. `lez_core` needs the sequencer and wallet file paths;
`wallet_dir()` and `sequencer_dir()` locate defaults, returning `"-"` with no
instance directory. The LEZ node module needs an absolute config path and stores
data in `"."` when there is no instance directory.

### 2.3 Who starts and configures whom

Every case found where an app or module starts, configures, or reads the
lifecycle of another module:

| Caller                              | Callee                          | Call                                                   | Configuration passed                                | Source                                     |
| ----------------------------------- | ------------------------------- | ------------------------------------------------------ | --------------------------------------------------- | ------------------------------------------ |
| **Messaging**                       |                                 |                                                        |                                                     |                                            |
| `chat_ui`, on context ready         | `chat_module`                   | `init`                                                 | Preset from env or `logos.test`                     | [`ChatBackend.cpp`][t13]                   |
| `chat_module.init`                  | `delivery_module`               | `createNode`                                           | `{mode: Core, preset, logLevel}` or a file from env | [`actions.rs`][t14]                        |
| `chat_module.init`                  | `delivery_module`               | `start`; else adopt node                               | none                                                | [`actions.rs`][t15]                        |
| `delivery_module.createNode`        | `rln_module`                    | `start`                                                | Epoch, relay and mix registries from preset         | [`delivery_module_plugin.cpp`][t16]        |
| `delivery_module`, context released | `rln_module`                    | `stop`                                                 | none                                                | [`delivery_module_plugin.cpp`][t17]        |
| `rln_module`, first registry use    | `rln_lez_module`                | `use_network`                                          | `"testnet"`, from the registry id                   | [`provider.rs`][t18]                       |
| RLN membership UI (older)           | RLN module (older)              | `provision_wallet_home`                                | Testnet sequencer URL                               | [`OnboardingFlow.qml`][t19]                |
| Operator or doctest                 | `delivery_module`               | `createNode`, `start` via `logosctl`                   | Flat config: ports 30303, 9000; cluster 2           | [`delivery-module-runtime.test.yaml`][t20] |
| `logos-chat` library                | Embedded delivery node          | `start`                                                | Preset `logos.test`, ports 0                        | [`lib.rs`][t21]                            |
| **Storage**                         |                                 |                                                        |                                                     |                                            |
| `package_downloader`                | `storage_module`                | `isRunning`, `loadConfigOrDefault`, `init`, `start`    | The module's saved or default config                | [`storage_node.cpp`][t22]                  |
| `package_downloader`                | `storage_module`                | `loadConfigOrDefault`                                  | none; reads `network`                               | [`storage_node.cpp`][t23]                  |
| Basecamp, on load                   | `package_downloader`, storage   | Start downloader; storage follows                      | none                                                | [`PackageCoordinator.cpp`][t24]            |
| Basecamp                            | `package_downloader`, storage   | `startStorage`                                         | none                                                | [`PackageCoordinator.cpp`][t25]            |
| Basecamp, retry                     | `storage_module`                | Unload and reload                                      | none                                                | [`PackageCoordinator.cpp`][t26]            |
| `storage_ui`                        | `storage_module`                | `init` (attach on failure), `start`                    | Form: port 8500, `logos.test`, …                    | [`StorageBackend.cpp`][t27]                |
| **Logos Blockchain and LEZ**        |                                 |                                                        |                                                     |                                            |
| `blockchain_ui`, onboarding         | `blockchain_module`             | `generate_user_config`                                 | Peers from UI metadata, ports, paths                | [`BlockchainBackend.cpp`][t28]             |
| `blockchain_ui`, Start button       | `blockchain_module`             | `start`                                                | Config path; deployment path or `""`                | [`BlockchainBackend.cpp`][t29]             |
| `lez_explorer_ui`, on context ready | `lez_core`                      | `setup_sequencer`, `stop_sequencer`, `start_sequencer` | Sequencer config file it writes                     | [`lez_explorer_ui_backend.cpp`][t30]       |
| `lez_wallet_ui`                     | `lez_core`                      | `create_new` or `open`, RPC mode                       | Wallet config with sequencer address                | [`LEZWalletBackend.cpp`][t31]              |
| LEZ container entrypoint            | `lez_core`                      | `start_sequencer`                                      | Home and overrides from env                         | [`entrypoint.sh`][t32]                     |
| RLN membership UI (older)           | `lez_core`                      | `open` or `create_new`                                 | Testnet sequencer URL                               | [`membership.js`][t33]                     |
| none found                          | LEZ node module                 | none                                                   | none                                                | none                                       |
| none found                          | `blockchain_module`             | none; LEZ holds only an HTTP URL                       | `bedrock_config` URL                                | [`config.rs`][t34]                         |
| **Foreign chains**                  |                                 |                                                        |                                                     |                                            |
| `bitcoind_ui`, Start button         | `bitcoind_module`               | `configure`, `start(network)`                          | Form map; network                                   | [`BitcoindBackend.cpp`][t35]               |
| `bitcoind_ui`, on load              | `bitcoind_module`               | Subscribe, poll `status`, `getConfig`                  | none                                                | [`BitcoindBackend.cpp`][t36]               |
| `monerod_ui`                        | `monerod_module`                | `configure`, `start`, `stop`                           | Form map; network                                   | [`MonerodBackend.cpp`][t37]                |
| `zebrad_ui`                         | `zebrad_module`                 | `configure`, `start`, `stop`                           | Form map; network                                   | [`ZebradBackend.cpp`][t38]                 |
| Bitcoin wallet UI                   | `bitcoind_ui`                   | Intent `bitcoin.node.configure`                        | Network                                             | [`BitcoinWalletView.qml`][t39]             |
| Monero wallet UI                    | `monerod_ui`                    | Intent `monero.node.configure`                         | Network                                             | [`MoneroWalletView.qml`][t40]              |
| Zcash wallet UI                     | `zebrad_ui`                     | Intent `zcash.node.configure`                          | Network                                             | [`ZcashWalletView.qml`][t41]               |
| Bitcoin wallet backend              | `bitcoin_node_module`           | `config_status`, `init_defaults`                       | none                                                | [`glue.rs`][t42]                           |
| Bitcoin wallet backend              | `bitcoin_node_module`           | `set_wallet_open`                                      | Open network                                        | [`glue.rs`][t43]                           |
| Monero wallet backend               | `monero_node_module`            | `config_status`, `init_defaults`                       | none                                                | [`glue.rs`][t44]                           |
| Monero wallet backend               | `monero_node_module`            | `set_node_config`                                      | Full node record                                    | [`glue.rs`][t45]                           |
| Zcash wallet backend                | `zcash_node_module`             | `watch`, `set_wallet_open`                             | Open network                                        | [`glue.rs`][t46]                           |
| Zcash wallet backend                | `zcash_node_module`             | Eight setters                                          | Per call                                            | [`glue.rs`][t47]                           |
| `bitcoin_node_module`               | `bitcoind_module`               | `status`, `getConfig` (read only)                      | none                                                | [`glue.rs`][t48]                           |
| `monero_node_module`                | `monerod_module`                | `rpcEndpoint`, `status` (read only)                    | none                                                | [`glue.rs`][t49]                           |
| `zcash_node_module`                 | `zebrad_module`                 | `status` (read only)                                   | none                                                | [`glue.rs`][t50]                           |
| Bitcoin wallet core                 | `bitcoind_module`               | `rpc`, not declared                                    | none                                                | [`glue.rs`][t51]                           |
| Zcash wallet core                   | `zebrad_module`                 | `grpc`                                                 | none                                                | [`glue.rs`][t52]                           |
| `bitcoind_module`, on `start`       | `tor_module`                    | `status`; starts Tor                                   | none                                                | [`bitcoind_module_impl.cpp`][t53]          |
| `monerod_module`, on `start`        | `tor_module`                    | `status`; starts Tor                                   | none                                                | [`monerod_module_impl.cpp`][t54]           |
| `wallet_backend_module`             | `eth_rpc_module`                | `set_chain_config` per chain                           | Endpoint, proxy                                     | [`glue.rs`][t55]                           |
| EVM wallet backend                  | `eth_rpc_module`                | `init_defaults`, ungated                               | none                                                | [`glue.rs`][t56]                           |
| `eth_rpc_ui`, on load               | `eth_rpc_module`, beacon module | `init_defaults`                                        | none                                                | [`eth_rpc_ui_backend.cpp`][t57]            |
| `verified_proxy_ui`, Apply          | `verified_proxy_module`         | `configure`, `start()`                                 | Full config from form                               | [`VerifiedProxyBackend.cpp`][t58]          |
| `verified_proxy_module`, on `start` | `beacon_api_module`             | `init_defaults`, `get_beacon_config`                   | Chain id                                            | [`beacon_bridge_module.cpp`][t59]          |
| `eth_rpc_module`                    | `modules_state`, proxy          | `list_modules`, `status`                               | none                                                | [`glue.rs`][t60]                           |
| **Self-start on load**              |                                 |                                                        |                                                     |                                            |
| `rln_module`                        | itself                          | Keystore, auto-unlock, poller                          | Instance directory                                  | [`lib.rs`][t61]                            |
| `rln_lez_module`                    | itself                          | Wallet bring-up                                        | Instance directory, env                             | [`lib.rs`][t62]                            |
| `bitcoin_node_module`               | itself, `tor_module`            | Threads; `tor_module.status`                           | none                                                | [`glue.rs`][t63]                           |
| `zcash_node_module`                 | itself, `tor_module`            | Threads; `tor_module.status`                           | none                                                | [`glue.rs`][t64]                           |
| `verified_proxy_module`             | itself                          | `configure`, `start` if `autoStart`                    | Saved config or env                                 | [`verified_proxy_impl.cpp`][t65]           |

**The messaging chain.** Opening Chat starts four modules in sequence, each
configured by the one before. `chat_ui` calls `chat_module.init` when its
context is ready, with a preset from `LOGOS_CHAT_DELIVERY_PRESET` or the
constant `"logos.test"`
([`ChatBackend.cpp#L29-L40`](https://github.com/logos-co/logos-chat-ui/blob/b3d5ed348d427d001bdda376d25c556fa7f9d6c5/src/ChatBackend.cpp#L29-L40)).
`chat_module.init` calls `delivery_module.createNode` and then `start`.
`createNode` resolves the preset into network settings (the library's table) and
RLN settings (the module's own table), and calls `rln_module.start` with two
registries,
`{"epoch_size_sec":600,"registries":[logos:testnet:e722…, logos:testnet:2756…]}`.
A registry id is a CAIP-10 account identifier, `logos:<network>:<account>`. On
first use, `rln_module` calls `rln_lez_module.use_network("testnet")`, and
`rln_lez_module` maps `testnet` to the sequencer `https://testnet.lez.logos.co/`
through its built-in table
([`networks.json#L1-L25`](https://github.com/logos-co/logos-rln-lez-module/blob/a8b98302913a9822aacdd0851784b3cf12c31aac/rust-lib/networks.json#L1-L25)).
One preset name chosen in a UI fixes the delivery network, the RLN registries
and the LEZ sequencer.

**The first caller fixes the network.** `delivery_module` holds one node per
process, and `createNode` refuses a second call with
`"Context already initialized"` before reading its configuration
([`delivery_module_plugin.cpp#L874-L881`](https://github.com/logos-co/logos-delivery-module/blob/7e380543e7d491719ca9f2c329290dd7c22eb13e/src/delivery_module_plugin.cpp#L874-L881)).
There is no destroy or reconfigure method, and `chat_module.shutdown` leaves the
node running. Whichever consumer calls first sets the network for all later
ones. When `createNode` is refused, `chat_module` probes the node, joins it with
that node's settings, and reports it as "adopted"
([`actions.rs#L473-L490`](https://github.com/logos-co/logos-chat-module/blob/1e47ddce843b5ff387c4c441d432803ba34c5f20/rust-lib/src/actions.rs#L473-L490)).
`chat_ui` then shows "Delivery network unknown. You and contacts on Chat's
network may not reach each other."
([`DeliveryNotice.qml#L5-L12`](https://github.com/logos-co/logos-chat-ui/blob/b3d5ed348d427d001bdda376d25c556fa7f9d6c5/src/qml/ChatUi/DeliveryNotice.qml#L5-L12)).
The code carries this TODO
([`actions.rs#L439-L444`](https://github.com/logos-co/logos-chat-module/blob/1e47ddce843b5ff387c4c441d432803ba34c5f20/rust-lib/src/actions.rs#L439-L444)):

> delivery_module's lifecycle should be owned by the host, not the consumer.
> createNode rejects duplicates and start is not idempotent, so the first
> consumer to bootstrap configures the node for every consumer after it; this
> module then joins that node and reports it as adopted. Drop these calls once
> the host bootstraps delivery_module and exposes it ready-to-use.

**Storage: init-fail-then-attach.** Two consumers start `storage_module`, and
both read a failed `init` as "another consumer created the node".
`package_downloader` calls `init` and `start`, and if `start` is refused checks
`isRunning` "to distinguish between a real failure and a node started by another
consumer"
([`storage_node.cpp#L44-L72`](https://github.com/logos-co/logos-package-downloader-module/blob/cd3a5049cdad60b15ce189ea4300661b083d639d/src/storage_node.cpp#L44-L72)).
`storage_ui` calls `init` with its form, and if that fails but
`libstorageVersion()` succeeds, it attaches to the existing node without
applying the form
([`StorageBackend.cpp#L73-L128`](https://github.com/logos-co/logos-storage-ui/blob/c6fc695ce5ce320bb32c643cf5915ce85465182d/src/StorageBackend.cpp#L73-L128)).
`package_downloader` restarts the node whenever `storage_module` becomes ready
again, and re-reads the saved network on every `storageStart` "to detect a
network change by another module"
([`package_downloader_impl.h#L96-L110`](https://github.com/logos-co/logos-package-downloader-module/blob/cd3a5049cdad60b15ce189ea4300661b083d639d/src/package_downloader_impl.h#L96-L110),
[`#L113-L122`](https://github.com/logos-co/logos-package-downloader-module/blob/cd3a5049cdad60b15ce189ea4300661b083d639d/src/package_downloader_impl.h#L113-L122)).
Basecamp never calls `init` or `start` ("For Storage, loading the module is
enough")
([`PackageCoordinator.cpp#L1819-L1824`](https://github.com/logos-co/logos-basecamp/blob/db08a865b689f305f9c1814daa3b3b690acf780a/app/PackageCoordinator.cpp#L1819-L1824)).

**Logos Blockchain: the Start button.** Only `blockchain_ui` starts
`blockchain_module`. It keeps the generated config path in its own settings
store, with `LB_CONFIG_PATH` taking precedence
([`BlockchainBackend.cpp#L880-L910`](https://github.com/logos-blockchain/logos-blockchain-ui/blob/2e79265609370e6ce04440b3ab744ed9144294d1/src/BlockchainBackend.cpp#L880-L910)),
and calls the module's synchronous `start` asynchronously because it lasts as
long as "the node takes to replay its backlog"
([`BlockchainBackend.cpp#L3193-L3199`](https://github.com/logos-blockchain/logos-blockchain-ui/blob/2e79265609370e6ce04440b3ab744ed9144294d1/src/BlockchainBackend.cpp#L3193-L3199)).
Basecamp loads the module only as the UI's dependency, and an operator reports
in [logos-basecamp#275](https://github.com/logos-co/logos-basecamp/issues/275)
that "we have to open the Blockchain app and press Start" on every launch.

**LEZ: the explorer starts a sequencer.** `lez_explorer_ui` writes a default
sequencer config if none is saved (`bedrock_config.node_url` set to
`http://localhost:8080`, channel `0404…04`, no gossip peers), sets up the
sequencer home once with an all-zero funding key, and stops and restarts the
sequencer with that config on every context-ready, retrying up to 45 polls while
the module boots
([`lez_explorer_ui_backend.cpp#L64-L89`](https://github.com/logos-blockchain/lez-explorer-ui/blob/dbc1c693a1bbd65bf40820f7a1598318f3190da6/src/lez_explorer_ui_backend.cpp#L64-L89),
[`#L660-L678`](https://github.com/logos-blockchain/lez-explorer-ui/blob/dbc1c693a1bbd65bf40820f7a1598318f3190da6/src/lez_explorer_ui_backend.cpp#L660-L678)).
`lez_wallet_ui` writes the sequencer address into the wallet config and opens
the wallet in RPC mode without starting a sequencer. No caller of the LEZ node
module was found; the explorer now follows the channel through `lez_core`
([`metadata.json#L12`](https://github.com/logos-blockchain/lez-explorer-ui/blob/dbc1c693a1bbd65bf40820f7a1598318f3190da6/metadata.json#L12)).

**Nothing wires LEZ to `blockchain_module`.** Neither LEZ module declares a
dependency on `blockchain_module`. Each reaches a Logos Blockchain node through
an HTTP URL in its own config file (`bedrock_config.node_url` in `lez_core`,
`bedrock_config.addr` in the LEZ node module). The defaults differ by source:
the node's HTTP API defaults to `127.0.0.1:8080`
([`api/serde.rs#L41-L48`](https://github.com/logos-blockchain/logos-blockchain/blob/445493b010c45601f4f38fb99e4b124f0668aa1c/nodes/node/binary/src/config/api/serde.rs#L41-L48)),
the LEZ node module's sample and the explorer use `http://localhost:8080`, and
LEZ's network files use `http://localhost:18080`.

**Foreign chains: the user's Start button.** No module starts a foreign-chain
daemon. Each daemon module is started only by its UI app when the user presses
Start; `bitcoind_ui` on load only subscribes and polls. Wallet UIs hand off to
the daemon UI through a `<chain>.node.configure` intent carrying the network
(handler
[`Main.qml#L210-L219`](https://github.com/logos-co/logos-bitcoind-ui/blob/b2b036a4a1e15118590b30b8cf5a13bff63371d5/src/qml/Main.qml#L210-L219)).
The node modules read the daemon's status but never configure or start it. The
wallet backends configure the node modules and gate `init_defaults` differently:
the Bitcoin backend on `unconfigured` or `unready`, the Monero backend only on
`unconfigured`, while `eth_rpc_module`'s README says "Do not gate it on
`config_status()`". The older `wallet_backend_module` overwrites
`eth_rpc_module`'s configuration on every load.

### 2.4 Stopping, restarting and unloading

| Module                         | Stop                                    | Restart                                           | Unload hook                   |
| ------------------------------ | --------------------------------------- | ------------------------------------------------- | ----------------------------- |
| `delivery_module`              | `stop()`, asynchronous                  | `start()`; config fixed                           | Destructor only               |
| `chat_module`                  | `shutdown`; delivery keeps running      | `shutdown`, `init`                                | not described                 |
| `rln_module`                   | `stop()`                                | `start()`, idempotent                             | not described                 |
| `storage_module`               | `stop()`, asynchronous                  | `destroy`, `init`, `start`                        | `aboutToUnload`, asynchronous |
| `blockchain_module`            | `stop()`, always succeeds               | `stop`, `start`                                   | Destructor only               |
| `lez_core`                     | `stop_sequencer()`; wallet cannot close | stop, start                                       | Destructor only               |
| LEZ node module                | stop method                             | stop, start                                       | Destructor only               |
| Daemon modules                 | `stop()`                                | `start(network)`; self-restart on Tor port change | Asynchronous stop             |
| Node modules, `eth_rpc_module` | none                                    | none                                              | not described                 |
| `verified_proxy_module`        | `stop()`                                | `stop` before `configure`                         | not described                 |

`delivery_module` releases its node context only in its destructor, and RLN
"stays up across stop/start"
([`rln.md#L86-L101`](https://github.com/logos-co/logos-delivery-module/blob/7e380543e7d491719ca9f2c329290dd7c22eb13e/docs/pages/rln.md#L86-L101)).
`chat_module`'s delivery node "outlives shutdown()", and a second `init` without
`shutdown` ignores the new config
([`lib.rs#L96-L106`](https://github.com/logos-co/logos-chat-module/blob/1e47ddce843b5ff387c4c441d432803ba34c5f20/rust-lib/src/lib.rs#L96-L106)).
For `storage_module`, "Calling start() again after stop() is not supported"
([`storage_module_plugin.h#L29-L153`](https://github.com/logos-co/logos-storage-module/blob/bded2b231ca5ad57ddb2dc68e0d085f078f3752b/src/storage_module_plugin.h#L29-L153)),
and the host waits up to 10 s for its unload. `blockchain_module` logs shutdown
errors and still returns success. `bitcoind_module` flushes before stopping and
restarts its node by itself when Tor's SOCKS port moves
([`README.md#L212-L236`](https://github.com/logos-co/logos-bitcoind-module/blob/12f359e087bec3a2b113ea6396dbbe263e35bcb5/README.md#L212-L236)),
as does `monerod_module`. `verified_proxy_module` refuses `configure` while
running ("call stop() first")
([`verified_proxy_impl.cpp#L112-L113`](https://github.com/logos-co/logos-verified-proxy-module/blob/3c4dd15ffff83f3c85052de4752e37b07532556a/src/verified_proxy_impl.cpp#L112-L113)).
Logos Core detects a module process that exits unasked and restarts nothing
(section 7.1).

## 3. Configuration

### 3.1 How configuration arrives

Logos Core delivers no configuration to a module (section 7.2). Each module
defines its own carriers, and most use more than one:

| Carrier                                       | Modules                                                           |
| --------------------------------------------- | ----------------------------------------------------------------- |
| JSON string to a start or init method         | `delivery_module`, `storage_module`, `rln_module`, `lez_core`     |
| Typed record                                  | `chat_module` (`ChatConfig`)                                      |
| File path                                     | `blockchain_module`, `lez_core`, LEZ node module                  |
| `configure(network, map)`, merged per network | `bitcoind_module`, `monerod_module`, `zebrad_module`              |
| `configure(map)`, whole                       | `verified_proxy_module`                                           |
| Per-field setters and `init_defaults()`       | Node modules, `eth_rpc_module`                                    |
| Environment variables                         | Delivery, chat, RLN, `blockchain_module`, `verified_proxy_module` |
| Compiled-in tables                            | Delivery, storage, RLN, Logos Blockchain, foreign chains          |

`delivery_module` accepts three shapes in one string: a layered app shape
`{mode, preset, messagingOverrides, channelsOverrides}`, a kernel shape, and a
legacy flat node configuration
([`delivery_module_plugin.h#L80-L151`](https://github.com/logos-co/logos-delivery-module/blob/7e380543e7d491719ca9f2c329290dd7c22eb13e/src/delivery_module_plugin.h#L80-L151)).
`storage_module` takes `libstorage` command-line option names.
`blockchain_module` has two layers: a "sparse" user config written by
`generate_user_config(json)`, and a deployment file for chain parameters
([`logos_blockchain_module.cpp#L170-L298`](https://github.com/logos-blockchain/logos-blockchain-module/blob/60a768f7f1ba27759a5e9161e7dd30d23b620a40/src/logos_blockchain_module.cpp#L170-L298));
some node settings are not reachable through `generate_user_config`, and the
module's doctest patches the YAML by hand. `lez_core`'s start overrides refuse
unknown fields.

The environment variables in use are `LOGOS_DELIVERY_RLN_PRESETS`,
`LOGOS_CHAT_DELIVERY_CONFIG_PATH`, `LOGOS_CHAT_DELIVERY_PRESET`,
`LOGOS_CHAT_CONTACT_REGISTRY_URL`, `RLN_ALLOCATOR_NETWORKS`,
`LOGOS_RLN_DISABLE_AUTO_UNLOCK`, `LEZ_RLN_SEQUENCER`, `LEZ_RLN_NETWORK`,
`LEZ_RLN_PAYER`, `LEZ_RLN_PAYER_KEY`, `LB_CONFIG_PATH`, `DEPLOYMENT` with node
overrides such as `NET_PORT`, and `VERIFIED_PROXY_MODULE_CONFIG`.

### 3.2 Persistence and read-back

| Module                  | Persisted by module   | Read-back                                   | Readable before start                           |
| ----------------------- | --------------------- | ------------------------------------------- | ----------------------------------------------- |
| `delivery_module`       | no                    | none                                        | `getAvailableConfigs` fails before `createNode` |
| `chat_module`           | no                    | none                                        | no                                              |
| `rln_module`            | no (keystore is)      | none                                        | no                                              |
| `rln_lez_module`        | wallet home           | `wallet_status`                             | `wallet_status`                                 |
| `storage_module`        | yes, versioned        | `nodeConfig`, `network`                     | `loadConfigOrDefault`                           |
| `blockchain_module`     | no; caller owns file  | `show_config(path)`                         | `show_config(path)`                             |
| `lez_core`              | partly, into its home | none                                        | `is_sequencer_set_up`                           |
| LEZ node module         | no                    | none                                        | no                                              |
| Daemon modules          | yes, per network      | `getConfig`                                 | `getConfig`, `defaultConfig`                    |
| Node modules            | yes                   | `get_sources`, `get_node_config`, `servers` | `list_networks`, `config_status`                |
| `eth_rpc_module`        | yes                   | `list_chain_configs`                        | `list_chains`, `config_status`                  |
| `wallet_backend_module` | yes                   | `get_chains`                                | `get_chains`                                    |
| `verified_proxy_module` | yes                   | `getConfig`, `getConfigUnredacted`          | `defaultConfig`, `supportedNetworks`            |

`delivery_module`'s `getAvailableConfigs` lists option metadata, not values, and
fails before `createNode`
([`delivery_module_plugin.cpp#L1437-L1454`](https://github.com/logos-co/logos-delivery-module/blob/7e380543e7d491719ca9f2c329290dd7c22eb13e/src/delivery_module_plugin.cpp#L1437-L1454)).
`storage_module` writes `config.json` to its instance directory on a successful
`init` and migrates it through versions 0 to 6
([`storage_module_plugin.cpp#L827-L918`](https://github.com/logos-co/logos-storage-module/blob/bded2b231ca5ad57ddb2dc68e0d085f078f3752b/src/storage_module_plugin.cpp#L827-L918));
`nodeConfig()` returns the config the node was created with.
`blockchain_module`'s `show_config` merges and redacts and needs no running
node, but only for a path the caller holds. `verified_proxy_module`'s
`getConfig` redacts credentials and `getConfigUnredacted` does not.

Some modules record where a value came from. `monero_node_module`'s
`config_status` returns `source: none|default|external`, and "Only
`unconfigured` licenses a consumer write"
([`node.rs#L359-L375`](https://github.com/logos-co/logos-monero-node-module/blob/179c0a867b532841ce85c76861ba448b9b9eeb63/rust-lib/src/node.rs#L359-L375)).
`eth_rpc_module` records carry `source: default|external`. `bitcoind_module`
keeps derived runtime state apart from settings, recording whether the node
reached the tip.

### 3.3 Changing configuration while running

| Module                  | Runtime change                                                    |
| ----------------------- | ----------------------------------------------------------------- |
| `delivery_module`       | None; no destroy method to recreate the node                      |
| `chat_module`           | `shutdown`, `init`; a new preset does not reach the delivery node |
| `rln_module`            | Re-calling `start` reconfigures, per named registry               |
| `rln_lez_module`        | None for the network: "a home is never re-pointed"                |
| `storage_module`        | `updateLogLevel` only                                             |
| `blockchain_module`     | Restart, except mining toggles (not persisted)                    |
| `lez_core`              | Stop, start with a new `config`                                   |
| LEZ node module         | Stop, start                                                       |
| Daemon modules          | At next `start()`                                                 |
| Node modules            | Immediate, with events; locked while a wallet is open             |
| `eth_rpc_module`        | Immediate, with events                                            |
| `verified_proxy_module` | Stop first                                                        |

`rln_module`'s `start` sets only the registries it names, so "delivery's start
naming its registry and a host's start naming the mix registry … never undo each
other"
([`rln_module.lidl#L560-L572`](https://github.com/logos-co/logos-rln-module/blob/30155f96883444a3268df75715a6408dc614e50b/rust-lib/rln_module.lidl#L560-L572)).
`rln_lez_module` binds its home to one network
([`rln_lez_module.lidl#L177-L194`](https://github.com/logos-co/logos-rln-lez-module/blob/a8b98302913a9822aacdd0851784b3cf12c31aac/rust-lib/rln_lez_module.lidl#L177-L194)).
In `eth_rpc_module`, "Every method that changes persisted state emits ... a call
that changes nothing emits nothing".

### 3.4 Common values

A dash means the module has no such value. "Instance" means the instance
directory.

| Module                  | Listen port, default               | Listen address         | NAT or UPnP   | External address   | Bootstrap peers              | Network selector     | Data directory          |
| ----------------------- | ---------------------------------- | ---------------------- | ------------- | ------------------ | ---------------------------- | -------------------- | ----------------------- |
| `delivery_module`       | TCP, discovery, websocket, QUIC; 0 | `listen-address`       | `nat`         | `ext-multiaddr`    | `entry-node`, preset fleet   | `preset`             | `<instance>/data`       |
| `chat_module`           | –                                  | –                      | –             | –                  | –                            | `delivery_preset`    | instance                |
| `rln_module`            | –                                  | –                      | –             | –                  | Allocator table or env       | Registry id          | instance                |
| `rln_lez_module`        | –                                  | –                      | –             | –                  | –                            | `use_network` or env | instance                |
| `storage_module`        | `listen-port`; 0                   | `listen-ip`, `0.0.0.0` | `nat`         | `extip:<IP>`       | `bootstrap-node` or preset   | `network`            | `<instance>/data`       |
| `blockchain_module`     | `net_port` 3000, `blend_port` 3400 | –                      | none          | `external_address` | `initial_peers`, empty       | Deployment path      | `state_path` and others |
| `lez_core`              | Gossip address; RPC 3040           | –                      | none          | –                  | Gossip peers                 | Channel and node URL | `<instance>/sequencer`  |
| LEZ node module         | –                                  | –                      | –             | –                  | –                            | Channel and node URL | instance or `"."`       |
| `bitcoind_module`       | none (listening off)               | –                      | none          | –                  | `addNodes`                   | `start(network)`     | `<instance>/<network>`  |
| `monerod_module`        | `p2pBindPort` 18080                | –                      | `noIgd`, true | –                  | none                         | `start(network)`     | `<instance>/chain`      |
| `zebrad_module`         | `listenAddr` 8233                  | `[::]`                 | none          | –                  | none                         | `start(network)`     | `<instance>/<network>`  |
| `bitcoin_node_module`   | –                                  | –                      | –             | –                  | Compiled-in lists, own peers | Per call             | instance                |
| `monero_node_module`    | –                                  | –                      | –             | –                  | Default nodes                | Per call             | instance                |
| `zcash_node_module`     | –                                  | –                      | –             | –                  | Server presets               | Per call             | instance                |
| `eth_rpc_module`        | –                                  | –                      | –             | –                  | Seeded endpoints             | `chainId`            | instance                |
| `verified_proxy_module` | HTTP server off; 8545              | loopback               | –             | –                  | Execution, beacon URLs       | `network`            | instance                |

**Ports.** `delivery_module`'s layered path leaves every port at 0, assigned by
the operating system
([`messaging_conf.nim#L255-L256`](https://github.com/logos-messaging/logos-delivery/blob/e5c1cf344b981a477f54e9f878fd3939bc6d4aad/logos_delivery/api/conf/messaging_conf.nim#L255-L256)),
while its shipped `conf/logos-test.json` sets 30303 and 9000. `storage_module`'s
`libstorage` default is 0, and `storage_ui` proposes 8500. `blockchain_module`
uses QUIC over UDP, and serves an HTTP API on `127.0.0.1:8080`.
`bitcoind_module` hard-codes `-listen=0`
([`bitcoind_argv.h#L17-L56`](https://github.com/logos-co/logos-bitcoind-module/blob/12f359e087bec3a2b113ea6396dbbe263e35bcb5/src/bitcoind_argv.h#L17-L56)).
`monerod_module` uses 18080, 38080 and 28080 by network, with RPC on loopback
([`monerod_settings.cpp#L53-L73`](https://github.com/logos-co/logos-monerod-module/blob/b921a3f9f000db15cdb37209de27f1e15e5a0639/src/monerod_settings.cpp#L53-L73)).
`zebrad_module` listens on `[::]:8233` or `[::]:18233`, regtest on loopback
([`zebrad_module_impl.cpp#L196-L215`](https://github.com/logos-co/logos-zebrad-module/blob/ab43ad345ea9d89ceb08750f46621389262eb508/src/zebrad_module_impl.cpp#L196-L215)).

**NAT and external address.** `delivery_module`'s `nat` takes `any`, `none`,
`upnp`, `pmp` or `extip:`, beside `ext-multiaddr` and `dns4-domain-name`
([`messaging_conf.nim#L16-L48`](https://github.com/logos-messaging/logos-delivery/blob/e5c1cf344b981a477f54e9f878fd3939bc6d4aad/logos_delivery/api/conf/messaging_conf.nim#L16-L48)).
`storage_module`'s `nat` takes `auto` or `extip:<IP>`, with `nat-*` tuning.
`blockchain_module` has no UPnP option; `blockchain_ui` sends
`no_public_ip_check`, which the module does not read
([`BlockchainBackend.cpp#L3464-L3467`](https://github.com/logos-blockchain/logos-blockchain-ui/blob/2e79265609370e6ce04440b3ab744ed9144294d1/src/BlockchainBackend.cpp#L3464-L3467)).
`monerod_module`'s `noIgd` defaults to true, which turns UPnP off.

**Bootstrap peers.** `blockchain_module`'s `initial_peers` defaults to empty
([`cli/mod.rs#L229-L245`](https://github.com/logos-blockchain/logos-blockchain/blob/445493b010c45601f4f38fb99e4b124f0668aa1c/nodes/node/binary/src/cli/mod.rs#L229-L245)).
`bitcoind_module` takes up to 8 `addNodes` and otherwise uses Bitcoin Core's
seeds. `bitcoin_node_module` combines compiled-in onion and clearnet lists,
Bitcoin Core's fixed seeds and the user's own peers. The foreign node modules
also share a SOCKS proxy and a per-network "Use Tor for" choice; the proxy is
global in `bitcoin_node_module` and per network in `zcash_node_module`.

### 3.5 Networks and where their settings live

| Module                                    | Network names                                                               | Where network values live                         |
| ----------------------------------------- | --------------------------------------------------------------------------- | ------------------------------------------------- |
| `delivery_module`                         | `logos.test`, `logos.dev`, `twn`, `status().prod`, `status().staging`, `""` | Library presets; RLN table in module; env overlay |
| `chat_module`, `chat_ui`                  | Delivery preset                                                             | Constant `logos.test` in callers                  |
| `rln_module`, `rln_lez_module`            | LEZ reference `testnet`                                                     | Built-in table in `rln_lez_module`; env           |
| `storage_module`                          | `logos.test`, `logos.dev`                                                   | Compiled-in presets                               |
| `blockchain_module`                       | Built-in testnet deployment                                                 | C bindings; peers in UI metadata                  |
| `lez_core`, LEZ node module               | `local`, `devnet` files; testnet URL                                        | LEZ repository files; caller constants            |
| `bitcoind_module`, `bitcoin_node_module`  | `mainnet`, `testnet4`, `signet`, `regtest`                                  | Inside each module                                |
| `monerod_module`, `monero_node_module`    | `mainnet`, `stagenet`, `testnet` (+ `regtest`)                              | Inside each module                                |
| `zebrad_module`, `zcash_node_module`      | `mainnet`, `testnet`, `regtest`                                             | Inside each module                                |
| `eth_rpc_module`, `wallet_backend_module` | Numeric `chainId`                                                           | Seed tables inside each module                    |
| `verified_proxy_module`                   | `mainnet`, `sepolia`, `hoodi`                                               | Inside the module                                 |

**Messaging.** `delivery_module`'s preset names
([`rln_presets.cpp#L17-L21`](https://github.com/logos-co/logos-delivery-module/blob/7e380543e7d491719ca9f2c329290dd7c22eb13e/src/rln_presets.cpp#L17-L21))
resolve in two places. The network side is in the library: `logos.test` is
cluster 2 with 8 shards and fleet nodes
([`networks_config.nim#L170-L210`](https://github.com/logos-messaging/logos-delivery/blob/e5c1cf344b981a477f54e9f878fd3939bc6d4aad/logos_delivery/waku/factory/networks_config.nim#L170-L210)),
`logos.dev` is cluster 3. The RLN side is a table in the module, where only
`logos.test` has RLN on
([`rln_presets.cpp#L48-L80`](https://github.com/logos-co/logos-delivery-module/blob/7e380543e7d491719ca9f2c329290dd7c22eb13e/src/rln_presets.cpp#L48-L80)),
and `LOGOS_DELIVERY_RLN_PRESETS` can overlay existing names only. The library
accepts dotless aliases such as `logostest`, which the module's RLN resolver
rejects, and can register presets at runtime, which the module does not expose.
The default `"logos.test"` is written independently in `chat_ui`, `chat_module`
and `logos-chat`. The RLN registries belong to the `logos-lez-rln` deployment
`devnet-0.4`
([`deployments/README.md#L1-L40`](https://github.com/logos-co/logos-lez-rln/blob/ef874a42016ed97287e1a23fc8b1ef43fd7f0caa/deployments/README.md#L1-L40)).

**Storage.** The two presets are compiled in from `network-presets.json`, six
signed peer records each
([`network-presets.json#L2`](https://github.com/logos-co/logos-storage-module/blob/bded2b231ca5ad57ddb2dc68e0d085f078f3752b/network-presets.json#L2)).
`libstorage` itself has no network-name option.

**Logos Blockchain.** The only built-in deployment is the testnet
([`deployment/mod.rs#L99-L110`](https://github.com/logos-blockchain/logos-blockchain/blob/445493b010c45601f4f38fb99e4b124f0668aa1c/nodes/node/binary/src/config/deployment/mod.rs#L99-L110));
a deployment file path or `DEPLOYMENT` selects another. The deployment carries
no bootstrap peers. The testnet peers ship in `blockchain_ui`'s `metadata.json`,
beside a LEZ channel id
([`metadata.json#L12-L17`](https://github.com/logos-blockchain/logos-blockchain-ui/blob/2e79265609370e6ce04440b3ab744ed9144294d1/metadata.json#L12-L17)).

**LEZ.** Network files live in the LEZ repository, not in the modules:
`networks/local.json` (channel `0101…01`) and `networks/devnet.json` (channel
`abab…ab`, Logos Blockchain at `http://localhost:18080`)
([`devnet.json#L1-L26`](https://github.com/logos-blockchain/logos-execution-zone/blob/290ede47dfb9b34eb329d8f25f43477abc5d4870/lez/sequencer/service/networks/devnet.json#L1-L26)).
The testnet sequencer URL is a constant in `lez_wallet_ui`
([`LEZWalletBackend.cpp#L25-L38`](https://github.com/logos-blockchain/logos-execution-zone-wallet-ui/blob/c25746c23540c75c09dd1cd86ce2fd51c190b00a/src/LEZWalletBackend.cpp#L25-L38)),
in the RLN membership UI and in `rln_lez_module`'s table. `lez_core` ships a
`config/testnet.config.yaml` that is a Logos Blockchain node config
(`deployment: mainnet`) and is referenced by no code
([`testnet.config.yaml#L14-L43`](https://github.com/logos-blockchain/logos-execution-zone-module/blob/bffb7082b15a942055e7f0e0f4f847baa3d37396/config/testnet.config.yaml#L14-L43)).

**Foreign chains.** Each module keeps its per-network defaults inside the
module. `bitcoin_node_module` offers `regtest` only when a `regtest.json`
exists. `zebrad_module` reports capitalised names (`Mainnet`).
`verified_proxy_module` whitelists its names because a bad value reaches a Nim
`quit()`.

**Shared names, separate networks.** `delivery_module` and `storage_module` both
use `logos.test` and `logos.dev`, and both default to `logos.test`. The lists
are separate: delivery's `logos.test` is cluster 2 and its fleet, storage's is
six signed peer records, and nothing connects them.

**Values that drift.** The LEZ channel `0404…04` appears in `blockchain_ui`'s
metadata and in the explorer's default config, unlinked. The RLN membership UI
hard-codes registry `logos:testnet:ffa111d7…`
([`membership.js#L20-L21`](https://github.com/logos-co/logos-rln-modules/blob/d9f8b3d5ff93f6fd6fb363f5689098c07e81ac47/logos-rln-membership-ui/qml/membership.js#L20-L21)),
while delivery's `logos.test` relay registry is `logos:testnet:e7224061…`. The
default Logos Blockchain URL differs by source (section 2.3).

## 4. Health and status

### 4.1 State vocabularies

| Module                            | Method                        | Values                                                                                 |
| --------------------------------- | ----------------------------- | -------------------------------------------------------------------------------------- |
| `delivery_module`                 | `getConnectionStatus`         | `Disconnected`, `PartiallyConnected`, `Connected` ([`.h`][t66])                        |
| `delivery_module`                 | `rlnState`                    | `Disabled`, `Initializing`, `Ready`, `Failed` ([`.h`][t67])                            |
| `chat_module`                     | `status().delivery_state`     | `initialising`, `online`, `offline`, `error`, `stopped` ([`module.rs`][t68])           |
| `chat_module`                     | `health()`                    | Always true ([`lidl`][t69])                                                            |
| `rln_module`                      | `get_membership_state`        | `pending`, `active`, `expired`, `slashed`, `unknown`, … ([`lidl`][t70])                |
| `rln_lez_module`                  | `wallet_status`               | `pending`, `ready`, `failed` ([`lidl`][t71])                                           |
| `rln_lez_module`                  | `check_registry`              | `ok`, `not_deployed`, `unreachable`, … ([`lidl`][t72])                                 |
| `storage_module`                  | `isRunning`                   | Boolean ([`.cpp`][t73])                                                                |
| `blockchain_module`               | `get_cryptarchia_info().mode` | `Online`, `Bootstrapping`, `NotStarted` ([`cryptarchia.rs`][t74])                      |
| `lez_core`                        | `getStatus`                   | `Starting`, `StartFailed`, `Bootstrapping`, `Online`, `""` ([`.cpp`][t75])             |
| `lez_core`                        | `sequencer_is_healthy`        | Boolean ([`lifecycle.rs`][t76])                                                        |
| LEZ node module                   | `getStatus`                   | `Starting`, `Syncing`, `CaughtUp`, `Error`, `Stalled`, `Halted` ([`status().rs`][t77]) |
| `bitcoind_module`                 | `status().state`              | `stopped`, `starting`, `running`, `flushing`, `stopping`, `failed` ([`.h`][t78])       |
| `monerod_module`, `zebrad_module` | `status().state`              | `stopped`, `starting`, `running`, `stopping`, `failed` ([`.h`][t79])                   |
| `bitcoin_node_module`             | `source_health`               | Per source and overall enums ([`health.rs`][t80])                                      |
| `monero_node_module`              | `node_health`                 | `reachable` boolean and prose ([`node.rs`][t81])                                       |
| `zcash_node_module`               | `server_health`               | Overall enum; per-server boolean ([`health.rs`][t82])                                  |
| Node modules                      | `config_status`               | `unconfigured`, `unready`, `configured` ([`node.rs`][t83])                             |
| `eth_rpc_module`                  | `verified_proxy_status`       | `state` and `action`, closed sets ([`verdict.rs`][t84])                                |
| `verified_proxy_module`           | `status().state`              | `uninitialized`, `configured`, `running`, `degraded`, `error`, … ([`.h`][t85])         |

The full sets, where the table abbreviates them:

1. `rln_module` membership: `pending`, `failed`, `active`, `grace_period`,
   `expired`, `erased_awaits_withdrawal`, `slashed`, `erased`, `unknown`.
   `unknown` carries `provisioning.step`: `delegating`, `waiting_for_wallet`,
   `awaiting_funding`, `registering`, `done`, `refused`.
2. `rln_lez_module.check_registry`: `ok`, `not_deployed`, `wrong_generation`,
   `unexpected_layout`, `network_conflict`, `unreachable`, `invalid`.
3. LEZ node module per peer zone: `Live`, `Lagging`, `Holed`, `Suspended`,
   `Halted`. The module's header documents only five node states
   ([`impl.h#L68-L72`](https://github.com/logos-blockchain/lez-indexer-module/blob/87463b1173fc685dd40f789d5de013c2564519da/src/lez_indexer_module_impl.h#L68-L72)).
4. `bitcoind_module.privateSends`: `on`, `proxy`, `off`, `unavailable`,
   `waiting`, `restart`, `""`.
5. `bitcoin_node_module` per source: `unknown`, `ok`, `unreachable`,
   `wrong_network`, `no_route`, `no_peers`, `not_probed`; overall `ok`,
   `degraded`, `disagreement`, `offline`. `zcash_node_module` overall adds
   `update_required`.
6. `eth_rpc_module` `state`: `disabled`, `ready`, `syncing`, `missing`,
   `unconfigured`, `stopped`, `wrong_chain`, `unhealthy`; `action`: `none`,
   `wait`, `install_or_load`, `open_verified_proxy`, `restart_or_reload`.
7. `verified_proxy_module`: `uninitialized`, `configured`, `starting`,
   `running`, `degraded`, `stopping`, `stopped`, `error`.

`delivery_module`'s connection status is `Disconnected` while the node is not
started and fails before `createNode`; RLN `Failed` is final for the node. The
library's own lifecycle state (`Stopped`, `Starting`, `Running`, `Stopping`) is
internal, and `getNodeInfo("IsRunning")` is the closest proxy. The library's
richer `HealthStatus` (`INITIALIZING`, `SYNCHRONIZING`, `READY`, `NOT_READY`,
`NOT_MOUNTED`, `SHUTTING_DOWN`, `EVENT_LOOP_LAGGING`) and per-protocol health do
not reach the module
([`health_status.nim#L3-L10`](https://github.com/logos-messaging/logos-delivery/blob/e5c1cf344b981a477f54e9f878fd3939bc6d4aad/logos_delivery/waku/node/health_monitor/health_status.nim#L3-L10)),
because the module listens for eight library events only
([`delivery_module_plugin.cpp#L77-L86`](https://github.com/logos-co/logos-delivery-module/blob/7e380543e7d491719ca9f2c329290dd7c22eb13e/src/delivery_module_plugin.cpp#L77-L86)).
`blockchain_module` has no running state; every node method fails with
`"The node is not running."`.

**Consumers remap.** `chat_module` maps delivery's `Connected` and
`PartiallyConnected` to `online`, and gates `online` on the node having started
rather than on connection
([`inbound.rs#L429-L456`](https://github.com/logos-co/logos-chat-module/blob/1e47ddce843b5ff387c4c441d432803ba34c5f20/rust-lib/src/inbound.rs#L429-L456)).
`lez_explorer_ui` maps `lez_core`'s `Online` and `Bootstrapping` to the LEZ node
module's `CaughtUp` and `Syncing`
([`sync_status.h#L7-L57`](https://github.com/logos-blockchain/lez-explorer-ui/blob/dbc1c693a1bbd65bf40820f7a1598318f3190da6/src/sync_status.h#L7-L57)).
`eth_rpc_module` maps `verified_proxy_module`'s eight states onto its own.
`blockchain_ui` keeps its own run and config states. Basecamp mirrors a storage
state reported by `package_downloader`, `off`, `waiting`, `idle`, `starting`,
`running`, `failed`
([`PackageCoordinator.h#L104-L109`](https://github.com/logos-co/logos-basecamp/blob/db08a865b689f305f9c1814daa3b3b690acf780a/app/PackageCoordinator.h#L104-L109)).

**Events.** `monerod_module`'s header says its state event is "Emitted on every
lifecycle transition", but the code emits only from `start()`, `stop()` and the
Tor-follow restart
([`monerod_module_impl.cpp#L416`](https://github.com/logos-co/logos-monerod-module/blob/b921a3f9f000db15cdb37209de27f1e15e5a0639/src/monerod_module_impl.cpp#L416)).
`zebrad_module` emits on change from a 1 s poll. `lez_core` and the LEZ node
module emit no events.

### 4.2 Peers and connectivity

1. `delivery_module` exposes only its three-value connection status. A relay
   node compares relay peers with a lower bound; an edge node needs at least two
   lightpush and two filter peers
   ([`node_health_monitor.nim#L417-L478`](https://github.com/logos-messaging/logos-delivery/blob/e5c1cf344b981a477f54e9f878fd3939bc6d4aad/logos_delivery/waku/node/health_monitor/node_health_monitor.nim#L417-L478)).
   Peer counts exist in the library and are not exposed.
2. `storage_module`'s `debug()` returns the routing table and the connection
   list. With no peer-count method, `storage_ui` counts routing-table entries as
   "peers"
   ([`StorageBackend.cpp#L499-L518`](https://github.com/logos-co/logos-storage-ui/blob/c6fc695ce5ce320bb32c643cf5915ce85465182d/src/StorageBackend.cpp#L499-L518)).
3. `blockchain_module`'s `get_network_info()` returns peer, connection, pending
   and discovered counts
   ([`logos_blockchain_module.cpp#L1756-L1772`](https://github.com/logos-blockchain/logos-blockchain-module/blob/60a768f7f1ba27759a5e9161e7dd30d23b620a40/src/logos_blockchain_module.cpp#L1756-L1772)).
4. `lez_core` reports no peers. The LEZ node module reports only the peer zones
   it reads for cross-zone verification.
5. `bitcoind_module` reports outbound peers only, because listening is off.
   `monerod_module` reports outbound and inbound. `zebrad_module` reports one
   undirected count. Unknown counts are `-1` in `bitcoind_module` and
   `zebrad_module` and `0` in `monerod_module`.
6. The node modules report reachability and round-trip time per source;
   `bitcoin_node_module` has a `no_peers` state for its light-client source.

### 4.3 Inbound reachability

`storage_module` is the only module that reports whether the node can be reached
from outside. `debug().nat` carries the AutoNAT v2 `reachability` verdict (or
`"Unknown"`), `portMapping` (`upnp`, `pmp`, `pcp`, `direct`, `none`),
`clientMode` and `relayRunning`
([`nat.nim#L193-L207`](https://github.com/logos-storage/logos-storage-nim/blob/e614fea314da7502c26bff765eb5a69e4c95e4a6/storage/nat.nim#L193-L207)).

The `logos-delivery` library runs AutoNAT, but uses the verdict only to decide
whether to advertise its mix key
([`waku.nim#L118-L138`](https://github.com/logos-messaging/logos-delivery/blob/e5c1cf344b981a477f54e9f878fd3939bc6d4aad/logos_delivery/waku/waku.nim#L118-L138)).
The condition "ENR carries no reachable host, so peers cannot dial this node"
(the ENR is the node's signed record) is only logged
([`waku.nim#L389-L400`](https://github.com/logos-messaging/logos-delivery/blob/e5c1cf344b981a477f54e9f878fd3939bc6d4aad/logos_delivery/waku/waku.nim#L389-L400)).

`blockchain_module` reports nothing on reachability. Among the daemons,
`bitcoind_module` does not listen, `monerod_module`'s inbound count is the only
indirect signal, and `zebrad_module` listens on all interfaces with an
undirected count.

### 4.4 Sync state

| Module                  | Sync fields                                                              |
| ----------------------- | ------------------------------------------------------------------------ |
| `blockchain_module`     | `height`, `tip`, `slot`, `lib`, `mode`; no target height                 |
| `lez_core`              | `height`, `target_slot`, `replayed_up_to_slot`; wallet last synced block |
| LEZ node module         | `indexed_block_id`, `stall_reason`, `last_error`                         |
| `bitcoind_module`       | `blocks`, `headers`, `verificationProgress`, `initialSync`, `tipAgeSecs` |
| `monerod_module`        | `height`, `targetHeight`, `synchronized`, `tipAgeSecs`                   |
| `zebrad_module`         | `height`, `estimatedHeight`, `syncPercent`                               |
| Node modules            | Tip height per source, or `height`, `targetHeight`, `synced`             |
| `verified_proxy_module` | `head`, `sync` failures, `checkpoint`                                    |
| Messaging, storage      | none exposed                                                             |

`blockchain_module`'s fields come from `get_cryptarchia_info()`. `lez_core`
returns its numbers as decimal strings or null
([`lez_core_module.h#L168-L173`](https://github.com/logos-blockchain/logos-execution-zone-module/blob/bffb7082b15a942055e7f0e0f4f847baa3d37396/src/lez_core_module.h#L168-L173)),
and its wallet height methods return 0 on error. `monerod_module`'s
`synchronized` is sticky, so `tipAgeSecs` is documented as the only field that
separates "stalled with no peers" from "synced"
([`README.md#L148-L154`](https://github.com/logos-co/logos-monerod-module/blob/b921a3f9f000db15cdb37209de27f1e15e5a0639/README.md#L148-L154)).
`zebrad_module` computes `syncPercent` itself and forces it to 100 on regtest.

### 4.5 Needs setup, network, or other error

Each module's existing signals, sorted into three kinds. The last column marks
modules whose signals mix kinds; the notes below the table explain them.

| Module                  | Needs user setup or management   | Network problem                       | Other error               | Conflated |
| ----------------------- | -------------------------------- | ------------------------------------- | ------------------------- | --------- |
| `delivery_module`       | "Context not initialized"        | `Disconnected`; `NotConnected`        | RLN `Failed`; send errors | yes       |
| `chat_module`           | `init` fails                     | `offline`; registry unreachable       | `error`                   | yes       |
| `rln_module`            | `provisioning.step`; `locked`    | `transient`                           | `permanent`               | no        |
| `rln_lez_module`        | `pending`                        | `unreachable`                         | `failed`                  | partly    |
| `storage_module`        | "not initialized"; `isRunning`   | indirect only                         | Bare `false`              | yes       |
| `blockchain_module`     | Missing path; `does_state_exist` | none reported                         | "not running"             | yes       |
| `lez_core`              | `is_sequencer_set_up`; code 5    | Code 8                                | Codes 6, 25, 99           | yes       |
| LEZ node module         | Empty status                     | `Error`                               | `Stalled`, `Halted`       | partly    |
| `bitcoind_module`       | `dataCorrupt`                    | `peersOut`, `tipAgeSecs`              | `failed`                  | partly    |
| `monerod_module`        | none                             | Peers, `tipAgeSecs`, `txProxyWaiting` | `failed`                  | partly    |
| `zebrad_module`         | none                             | `peers`, `syncPercent`                | `failed`                  | no        |
| `bitcoin_node_module`   | `unconfigured`; Tor choice       | Source states; `offline`              | none                      | no        |
| `monero_node_module`    | `unconfigured`; Tor choice       | `reachable: false`, prose             | none                      | partly    |
| `zcash_node_module`     | Tor choice; `update_required`    | `reachable: false`; `offline`         | none                      | no        |
| `eth_rpc_module`        | `unconfigured`, `missing`        | `unhealthy`                           | Refusal codes             | no        |
| `verified_proxy_module` | `uninitialized`, `configured`    | `degraded`                            | `error`                   | no        |

**Where signals mix.**

1. `delivery_module` reports RLN `Ready` without a membership. The membership
   state is "the RLN module's to report", and a node without one starts but its
   sends fail
   ([`rln.md#L69-L73`](https://github.com/logos-co/logos-delivery-module/blob/7e380543e7d491719ca9f2c329290dd7c22eb13e/docs/pages/rln.md#L69-L73)).
   The library's "this node has no usable Mix RLN membership" is a reason string
   only
   ([`mix_readiness.nim#L22`](https://github.com/logos-messaging/logos-delivery/blob/e5c1cf344b981a477f54e9f878fd3939bc6d4aad/logos_delivery/waku/node/health_monitor/mix_readiness.nim#L22)).
2. `chat_module` turns any delivery state other than the three connection states
   into `error`, and does not surface RLN or membership state. Its `init` fails
   the same way for a missing instance directory and an unreachable contact
   registry.
3. `storage_module` reports "not initialised" as an error string and "not
   running" as a boolean, and `init` and `start` return a bare boolean with the
   reason on standard error
   ([`storage_module_plugin.cpp#L166-L173`](https://github.com/logos-co/logos-storage-module/blob/bded2b231ca5ad57ddb2dc68e0d085f078f3752b/src/storage_module_plugin.cpp#L166-L173)).
   Network trouble shows only as reachability `NotReachable` or an empty routing
   table.
4. `blockchain_module` reports no network problems. A wallet answers "Unknown
   wallet address." before the chain has synced
   ([`blockchain-module-runtime.test.yaml#L265-L287`](https://github.com/logos-blockchain/logos-blockchain-module/blob/60a768f7f1ba27759a5e9161e7dd30d23b620a40/doctests/blockchain-module-runtime.test.yaml#L265-L287)),
   and a genesis time in the future parks the node "with no error to explain
   it". `blockchain_ui` scrapes the node's log file with substring rules to tell
   unreachable peers, protocol-version mismatch, address in use, full disk,
   database corruption, config errors and crashes apart
   ([`BlockchainBackend.cpp#L342-L392`](https://github.com/logos-blockchain/logos-blockchain-ui/blob/2e79265609370e6ce04440b3ab744ed9144294d1/src/BlockchainBackend.cpp#L342-L392)).
5. `lez_core`'s `SequencerInitializationError` (code 4) covers a locked or
   unwritable data directory, an invalid config field and an unreachable Logos
   Blockchain node, and the explorer's message says so
   ([`lez_explorer_ui_backend.cpp#L38-L62`](https://github.com/logos-blockchain/lez-explorer-ui/blob/dbc1c693a1bbd65bf40820f7a1598318f3190da6/src/lez_explorer_ui_backend.cpp#L38-L62)).
   The other codes are `WalletNotInitialized` (5), `ConfigError` (6),
   `NetworkError` (8), `WrongPassword` (25) and `InternalError` (99)
   ([`error.rs#L13-L71`](https://github.com/logos-blockchain/logos-execution-zone/blob/290ede47dfb9b34eb329d8f25f43477abc5d4870/lez/core_ffi/src/error.rs#L13-L71)).
   A never-started and a stopped sequencer both give an empty status.
6. The LEZ node module's `Error` covers any failed cycle, an unreachable Logos
   Blockchain node included, with `last_error` as text.
7. `bitcoind_module`'s `dataCorrupt` means `failed` with a corrupted database,
   remedied by `resetData()`; "a lock, full disk or bad setting does not count"
   ([`README.md#L296-L315`](https://github.com/logos-co/logos-bitcoind-module/blob/12f359e087bec3a2b113ea6396dbbe263e35bcb5/README.md#L296-L315)).
   Every other failure is `failed` with prose. `monerod_module`'s sticky
   `synchronized` hides a stall.
8. `monero_node_module` tells network waits and Tor waits apart only in prose,
   such as "Tor has not started yet"
   ([`node.rs#L751-L758`](https://github.com/logos-co/logos-monero-node-module/blob/179c0a867b532841ce85c76861ba448b9b9eeb63/rust-lib/src/node.rs#L751-L758)).
9. `rln_lez_module` returns `""` on any chain-facing error.

**The one "what to do" vocabulary.** `eth_rpc_module`'s `verified_proxy_status`
pairs a closed `state` set with a closed `action` set (`none`, `wait`,
`install_or_load`, `open_verified_proxy`, `restart_or_reload`), and keeps
`action` separate because `unhealthy` alone maps to two actions. It consults
`modules_state` first to tell "not loaded" apart
([`glue.rs#L196-L224`](https://github.com/logos-co/logos-evm-eth-rpc-module/blob/9590ff37ab4a93f579fb71a3de35cff9139633ac/rust-lib/src/glue.rs#L196-L224)).
`rln_module`'s `provisioning` object comes closest otherwise: it names the payer
and the amount required, so a UI can say what to send
([`rln_module.lidl#L218-L234`](https://github.com/logos-co/logos-rln-module/blob/30155f96883444a3268df75715a6408dc614e50b/rust-lib/rln_module.lidl#L218-L234)).
`verified_proxy_module` separates `uninitialized` (never configured) from
`configured` (not started), and reports `degraded` after three failed syncs or
heartbeats in a row. No module has a disk-space state.

### 4.6 Error formats

| Module                                        | Envelope                                | Machine-readable codes |
| --------------------------------------------- | --------------------------------------- | ---------------------- |
| Delivery, storage, blockchain, daemon modules | `{success, value, error}`, free text    | none                   |
| `chat_module`                                 | `result` with error string              | none                   |
| `rln_module`                                  | `{class, kind, message}`                | yes                    |
| `rln_lez_module`                              | `""` on error                           | none                   |
| `lez_core`                                    | Integer codes; empty string on failure  | lifecycle only         |
| LEZ node module                               | Integer codes; empty string for queries | lifecycle only         |
| Daemon `rpc` and `grpc`                       | JSON-RPC or gRPC status                 | yes                    |
| Node modules, `eth_rpc_module`                | `{ok, error}` flat JSON                 | `eth_rpc_module` only  |

`blockchain_module`'s C bindings return typed codes
([`errors.rs#L10-L29`](https://github.com/logos-blockchain/logos-blockchain/blob/445493b010c45601f4f38fb99e4b124f0668aa1c/c-bindings/src/errors.rs#L10-L29)),
and the module keeps only the message
([`logos_blockchain_module.cpp#L28-L61`](https://github.com/logos-blockchain/logos-blockchain-module/blob/60a768f7f1ba27759a5e9161e7dd30d23b620a40/src/logos_blockchain_module.cpp#L28-L61)).
`rln_module`'s `class` is `not_ready`, `transient`, `budget_exhausted` or
`permanent`, and `kind` names the cause; its `tstr` methods use an in-band
`{"error":…}` instead
([`rln_module.lidl#L14-L41`](https://github.com/logos-co/logos-rln-module/blob/30155f96883444a3268df75715a6408dc614e50b/rust-lib/rln_module.lidl#L14-L41)).
The LEZ node module's codes are `NullPointer`, `InitializationError`,
`ClientError` and `InvalidArgument`
([`errors.rs#L1-L10`](https://github.com/logos-blockchain/logos-execution-zone/blob/1a003bfbfb89fcf987f62975cd08a401169e1b8c/lez/indexer/ffi/src/errors.rs#L1-L10)),
with `-1` for reset errors and detail only on standard error. The daemons' `rpc`
uses `-28` (warming up), `-9` (not running) and `-32601` (not allowed)
([`README.md#L57-L78`](https://github.com/logos-co/logos-bitcoind-module/blob/12f359e087bec3a2b113ea6396dbbe263e35bcb5/README.md#L57-L78)).
The node modules answer `{"ok":false,"error":"starting"}` before their context
is ready, and `eth_rpc_module` adds refusal codes `verified_blocked` and
`verified_proxy`.

## 5. Network identity

### 5.1 What each module reports

| Module                         | Network identity reported                            |
| ------------------------------ | ---------------------------------------------------- |
| `delivery_module`              | None directly; the ENR and RLN registry id encode it |
| `chat_module`                  | The preset it asked for; nothing for an adopted node |
| `rln_module`, `rln_lez_module` | Registry id reference; `wallet_status().network`     |
| `storage_module`               | `network()`, the preset name                         |
| `blockchain_module`            | `get_chain_id()`, while running                      |
| `lez_core`, LEZ node module    | None                                                 |
| Daemon modules                 | `status().network`                                   |
| `eth_rpc_module`               | `verify_chain_id`, unchecked                         |
| `verified_proxy_module`        | `status().chainId`, from a table                     |

`chat_module` cannot tell the network of an adopted node
([`chat_module.lidl#L86-L92`](https://github.com/logos-co/logos-chat-module/blob/1e47ddce843b5ff387c4c441d432803ba34c5f20/rust-lib/chat_module.lidl#L86-L92)).
`storage_module`'s `network()` is empty for custom bootstrap nodes, and storage
has no chain or genesis concept. `blockchain_module`'s chain id is a bare
string, "fixed for the node's lifetime"
([`logos_blockchain_module.cpp#L1714-L1730`](https://github.com/logos-blockchain/logos-blockchain-module/blob/60a768f7f1ba27759a5e9161e7dd30d23b620a40/src/logos_blockchain_module.cpp#L1714-L1730));
the C bindings' `get_deployment_info`, which returns chain id, genesis time and
node version without a running node, is not exposed
([`deployment.rs#L27-L34`](https://github.com/logos-blockchain/logos-blockchain/blob/445493b010c45601f4f38fb99e4b124f0668aa1c/c-bindings/src/api/deployment.rs#L27-L34)).
`lez_core` returns only the wallet's RPC target, and the LEZ node module
re-reads its channel from the config file only to reset storage.
`bitcoind_module` reports the name it last started. `monerod_module`'s
`rpcEndpoint(network)` answers from stored config whether or not a node runs on
that network. `eth_rpc_module` returns what the endpoint says without comparing
([`rpc.rs#L1156-L1159`](https://github.com/logos-co/logos-evm-eth-rpc-module/blob/9590ff37ab4a93f579fb71a3de35cff9139633ac/rust-lib/src/rpc.rs#L1156-L1159)).
`verified_proxy_module` derives its chain id from the configured network, not
from the provider
([`proxy_config.cpp#L455-L458`](https://github.com/logos-co/logos-verified-proxy-module/blob/3c4dd15ffff83f3c85052de4752e37b07532556a/src/proxy_config.cpp#L455-L458)).

### 5.2 Expected-network checks

**Checks that exist.**

1. The `logos-delivery` library drops a peer that reports a different cluster id
   ([`peer_manager.nim#L842-L850`](https://github.com/logos-messaging/logos-delivery/blob/e5c1cf344b981a477f54e9f878fd3939bc6d4aad/logos_delivery/waku/node/peer_manager/peer_manager.nim#L842-L850)).
2. `rln_lez_module.use_network` binds the wallet home to one network and refuses
   any other, though a home configured by an operator accepts any reference
   unchecked. `rln_module` then refuses a registry on another network as
   `unknown_registry`
   ([`rln_module.lidl#L573-L578`](https://github.com/logos-co/logos-rln-module/blob/30155f96883444a3268df75715a6408dc614e50b/rust-lib/rln_module.lidl#L573-L578)).
   This is the only explicit check in the messaging stack.
3. The LEZ node module compares its stored chain with what the channel serves at
   startup, and refuses to start, or wipes and re-syncs if `allow_chain_reset`
   is set
   ([`lib.rs#L71-L104`](https://github.com/logos-blockchain/logos-execution-zone/blob/1a003bfbfb89fcf987f62975cd08a401169e1b8c/lez/indexer/core/src/lib.rs#L71-L104)).
4. `lez_core`'s sequencer without `create_channel` fails when "pointed at the
   wrong channel"
   ([`start.rs#L39-L49`](https://github.com/logos-blockchain/logos-execution-zone/blob/290ede47dfb9b34eb329d8f25f43477abc5d4870/lez/sequencer/service/src/start.rs#L39-L49)).
5. `bitcoin_node_module` compares each server's genesis block with a hard-coded
   hash, and never routes a mismatch
   ([`health.rs#L69-L82`](https://github.com/logos-co/logos-bitcoin-node-module/blob/680bda0715d1da4377354e88aaee5933f292dc87/rust-lib/src/health.rs#L69-L82));
   it also compares the local daemon's reported network.
6. `zcash_node_module` compares each server's chain name and the local daemon's
   network
   ([`health.rs#L53-L75`](https://github.com/logos-co/logos-zcash-node-module/blob/0e0d6b7c27177efc557944f222d800b954652565/rust-lib/src/health.rs#L53-L75)).
7. `eth_rpc_module` compares `verified_proxy_module`'s chain id with the
   requested one, giving `wrong_chain`
   ([`verdict.rs#L132-L137`](https://github.com/logos-co/logos-evm-eth-rpc-module/blob/9590ff37ab4a93f579fb71a3de35cff9139633ac/rust-lib/src/verdict.rs#L132-L137)).
   For a plain endpoint, `eth_rpc_ui`'s Test button makes the comparison
   ([`eth_rpc_ui_backend.cpp#L340-L357`](https://github.com/logos-co/logos-eth-rpc-ui/blob/37338abc43f3ed7ce6741a7b25c1546f9d13b684/src/eth_rpc_ui_backend.cpp#L340-L357)).

**Where there is none.** `storage_module` has no check; `package_downloader`
reads the saved network to choose catalog sources. `blockchain_module` has none;
`blockchain_ui` shows the chain id once per run. `chat_module` cannot check an
adopted node. `monero_node_module` checks the network only when picking among
seeded mainnet operators
([`pick.rs#L101`](https://github.com/logos-co/logos-monero-node-module/blob/179c0a867b532841ce85c76861ba448b9b9eeb63/rust-lib/src/pick.rs#L101)),
and not for the local daemon. `wallet_backend_module` passes the endpoint's
chain id through without comparing. Logos Core has no network identifier for a
module (section 7.4).

### 5.3 Several networks in one module

**One LEZ channel per instance.** `lez_core` and the LEZ node module each follow
one channel per configuration, with one library handle per module instance. Both
namespace their store as `rocksdb-<channel_id>` "so [instances] on different
channels can share a storage dir"
([`lez_core_module.cpp#L1338-L1398`](https://github.com/logos-blockchain/logos-execution-zone-module/blob/bffb7082b15a942055e7f0e0f4f847baa3d37396/src/lez_core_module.cpp#L1338-L1398),
[`lib.rs#L71-L110`](https://github.com/logos-blockchain/logos-execution-zone/blob/1a003bfbfb89fcf987f62975cd08a401169e1b8c/lez/indexer/core/src/lib.rs#L71-L110)).
Following several channels needs several instances, and Logos Core today runs
one instance per module name (section 7.4). The LEZ node module also reads the
channels of other zones listed in `cross_zone.peers`, and a change to that list
needs a restart
([`lib.rs#L77-L101`](https://github.com/logos-blockchain/logos-execution-zone/blob/1a003bfbfb89fcf987f62975cd08a401169e1b8c/lez/programs/cross_zone_inbox/core/src/lib.rs#L77-L101)).

**One node per process.** `blockchain_module` routes callbacks through a static
instance, so it runs one node per process
([`logos_blockchain_module.h#L301-L309`](https://github.com/logos-blockchain/logos-blockchain-module/blob/60a768f7f1ba27759a5e9161e7dd30d23b620a40/src/logos_blockchain_module.h#L301-L309)).
`delivery_module` holds one node context per process. The foreign daemon modules
run one node per process and take the network as a `start()` argument, so
settings for several networks coexist while one runs.

**Several chains in one module.** `eth_rpc_module` keys every record and call by
`chainId`, serves many chains at once, and has a device-wide scope of
`mainnets`, `testnets` or `both`. The foreign node modules hold settings and
health for all their networks at once; `zcash_node_module` checks every
network's servers until a backend calls `watch(network)`
([`README.md#L4-L6`](https://github.com/logos-co/logos-zcash-node-module/blob/0e0d6b7c27177efc557944f222d800b954652565/README.md#L4-L6)).
`verified_proxy_module` holds one configuration, not one per network.

## 6. Access and permissions

| Module                                    | Declared           | Caller gate                         |
| ----------------------------------------- | ------------------ | ----------------------------------- |
| Messaging modules                         | `capabilities: []` | none                                |
| `storage_module`                          | `capabilities: []` | none                                |
| `blockchain_module`                       | `capabilities: []` | none; HTTP API outside Logos Core   |
| `lez_core`                                | `capabilities: []` | none; sequencer RPC unauthenticated |
| LEZ node module                           | no field           | none                                |
| `bitcoind_module`, `zebrad_module`        | none               | Per-method RPC allowlist            |
| `monerod_module`                          | none               | none                                |
| `bitcoin_node_module`                     | none               | By caller name; `callers.json`      |
| `monero_node_module`                      | none               | By caller name; `callers.json`      |
| `zcash_node_module`                       | none               | By caller name                      |
| `eth_rpc_module`, `wallet_backend_module` | none               | none                                |
| `verified_proxy_module`                   | none               | none                                |

No module separates a management surface from a user surface by declaration. Any
caller can `init`, `start`, `stop` or `destroy` `storage_module`, and any caller
can stop the LEZ node module or reset its storage. `rln_module` documents,
without enforcing, that its `result` methods are "not QML-bridge-safe … for
module/shim consumers only … the GUI never calls them"
([`rln_module.lidl#L19-L23`](https://github.com/logos-co/logos-rln-module/blob/30155f96883444a3268df75715a6408dc614e50b/rust-lib/rln_module.lidl#L19-L23)).
`blockchain_module`'s node serves its own HTTP API outside Logos Core, and the
module's docs refer callers to it. `lez_core`'s sequencer RPC "has no caller
auth, so only widen it behind a firewall"
([`start.rs#L62-L69`](https://github.com/logos-blockchain/logos-execution-zone/blob/290ede47dfb9b34eb329d8f25f43477abc5d4870/lez/sequencer/service/src/start.rs#L62-L69)).
`verified_proxy_module` documents `getConfigUnredacted` as "Treat as a
credential" without access control.

The caller gates that exist are in code. `bitcoind_module`'s RPC gate is per
method, not per caller: "Every module may call it, and so may the host
(`logosctl call`), but only for these methods"
([`README.md#L65-L70`](https://github.com/logos-co/logos-bitcoind-module/blob/12f359e087bec3a2b113ea6396dbbe263e35bcb5/README.md#L65-L70)).
`bitcoin_node_module` opens reads, limits changes to the wallet backend, and
limits credentials and peer reports to the wallet core
([`gate.rs#L7-L62`](https://github.com/logos-co/logos-bitcoin-node-module/blob/680bda0715d1da4377354e88aaee5933f292dc87/rust-lib/src/gate.rs#L7-L62)).
`monero_node_module` limits Tor and send settings to the wallet backend and
`set_wallet_open` to the wallet core
([`gate.rs#L1-L7`](https://github.com/logos-co/logos-monero-node-module/blob/179c0a867b532841ce85c76861ba448b9b9eeb63/rust-lib/src/gate.rs#L1-L7)).
`zcash_node_module` limits writes to the wallet backend
([`gate.rs#L6-L7`](https://github.com/logos-co/logos-zcash-node-module/blob/0e0d6b7c27177efc557944f222d800b954652565/rust-lib/src/gate.rs#L6-L7)).
`callers.json` widens the Bitcoin and Monero gates for tests.

In the Logos Core layer, `modules_state` accepts its ingest methods only from
the host and opens its reads to every module
([`README.md#L20-L42`](https://github.com/logos-co/logos-modules-state-module/blob/726c4b755e78bd8ac131fb57a37294da11e03e7b/README.md#L20-L42)).
`logos-peering` splits management by caller kind: a local operator gets
"management, read and write", a remote consumer "management, read only"
([`api.md#L22-L32`](https://github.com/logos-co/logos-peering/blob/e7e6f300e38ccf870f3c2d5cdcab24ca08bc6016/docs/api.md#L22-L32)).
Section 7.3 covers the runtime's model.

## 7. Logos Core: specification and implementation

Each subsection gives the draft spec, then today's implementation. The draft
files are the runtime
([`spec-module-runtime.md`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-runtime.md)),
configuration
([`spec-module-configuration.md`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-configuration.md)),
capability authority
([`spec-module-capability-authority.md`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-capability-authority.md))
and interface
([`spec-module-interface.md`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-interface.md))
specifications.

"Today" is liblogos at `af19e51`. A second implementation has appeared since:
[`logos-core-nim`](https://github.com/logos-co/logos-core-nim), a Logos Core in
Nim created on 2026-11-11, implements the same draft, re-pinned to `6cac8335`:
the runtime, configuration, capability authority, and transport, with the
orchestration module left to its host
([`docs/SPEC-STATUS.md`](https://github.com/logos-co/logos-core-nim/blob/8139841feb5442aa86660c1fa37c14fc44cdb7df/docs/SPEC-STATUS.md),
[`docs/HOST-CONFIG.md`](https://github.com/logos-co/logos-core-nim/blob/8139841feb5442aa86660c1fa37c14fc44cdb7df/docs/HOST-CONFIG.md)).
[`logos-node-nim`](https://github.com/logos-co/logos-node-nim) runs the storage,
delivery, RLN, Logos Blockchain, and OpenMetrics modules on it. The Testnet v0.5
roadmap plans to deprecate liblogos
([logos-co/roadmap#632](https://github.com/logos-co/roadmap/pull/632), open). On
2026-12-09 the open pull requests that extended liblogos, `logos-logoscore-cli`,
and Basecamp, among them method-scoped grants and per-module configuration
([logos-liblogos#232](https://github.com/logos-co/logos-liblogos/pull/232)) and
peering
([logos-logoscore-cli#149](https://github.com/logos-co/logos-logoscore-cli/pull/149),
[logos-basecamp#440](https://github.com/logos-co/logos-basecamp/pull/440)), were
closed unmerged.

### 7.1 Lifecycle and orchestration

**Draft spec.** The runtime owns five module states, `unloaded`, `loaded`,
`ready`, `stopping` and `error`; "There is no separate `active` module state"
([runtime `#L513-L571`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-runtime.md#L513-L571)).
Each instance also has an execution intent: `uninitialized`, `requested` or
`stopped`. A runtime is an engine plus an orchestration module that "coordinates
deployment startup, owns automatic recovery policy and scheduling, and requests
coordinated shutdown"
([runtime `#L63-L67`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-runtime.md#L63-L67)).
Runtime Control offers `create_module`, `start_module`, `stop_module`,
`recover_module`, `retire_module`, `report_failure` and `shutdown_runtime`.
Orchestration reconciles `requested` intents, including after a runtime restart,
and schedules recovery under a bounded restart policy; a ready module that
detects an unrecoverable failure must call `report_failure`
([runtime `#L3629-L3673`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-runtime.md#L3629-L3673)).
Runtime readiness is not application readiness: `ready` "does not imply that all
schema-defined methods will succeed immediately", a provider "MAY still require
ordinary schema methods such as `init`, `start`, login, or session
establishment", and expected unavailable outcomes belong in each method's
response schema rather than the shared `NOT_READY`
([runtime `#L601-L626`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-runtime.md#L601-L626)).
Package dependencies are not lifecycle dependencies.

**Today.** There is no orchestration and no auto-start. `liblogos` loads only
its built-ins at startup, and a consumer app or command line loads everything
else
([`spec.md#L260-L272`](https://github.com/logos-co/logos-liblogos/blob/af19e519c9b579a1dab86e8dc3960925fc28b526/docs/spec.md#L260-L272)).
The `logosctl` daemon "now starts clean". On load, the core resolves
dependencies and the instance directory, spawns a host process and calls
`initLogos`. The implemented states are `unloaded`, `loading`, `loaded`,
`ready`, `stopping`, `error` and an event-only `absent`, where `ready` means the
module's object is published, not that the module reported readiness
([`module_manager.cpp#L592-L622`](https://github.com/logos-co/logos-liblogos/blob/af19e519c9b579a1dab86e8dc3960925fc28b526/src/logos_core/module_manager.cpp#L592-L622)).
Required dependencies are loaded first and unloaded in cascade, the opposite of
the draft. A crash is recorded as `error`, "module exited without being asked
to", and nothing restarts the module
([`module_manager.cpp#L909-L933`](https://github.com/logos-co/logos-liblogos/blob/af19e519c9b579a1dab86e8dc3960925fc28b526/src/logos_core/module_manager.cpp#L909-L933)).
Operators script `load` and per-module `start` or `createNode` calls.

### 7.2 Configuration

**Draft spec.** The owning runtime holds each instance's configuration, typed by
a schema the module declares
([configuration `#L42-L46`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-configuration.md#L42-L46)).
Values are whole, with no "field patch, implicit merge, or partially applied
configuration value", and no fields are common across modules. Configuration
"MUST NOT authorize or initiate module start, stop, restart, or re-realization"
([configuration `#L56-L59`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-configuration.md#L56-L59)).
A module with a schema and no eligible value does not start, failing with
`NOT_READY` and `configuration-missing`; a module with no schema, or with a
package default, starts without operator input
([configuration `#L123-L126`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-configuration.md#L123-L126)).
The value is delivered at init, and "MUST NOT" be a configuration-file path.
Five Runtime Control operations read, stage and apply it
([configuration `#L160-L172`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-configuration.md#L160-L172)).
Applying to a running instance is opt-in through `live_reconfiguration`;
otherwise a staged value takes effect at the next start.

**Today.** A module receives its path, instance id and instance directory, and
no configuration
([`logos_module_impl.h#L72-L78`](https://github.com/logos-co/logos-protocol/blob/9d59f5de526624b120d42f4c422a3d83c0b9d64f/cpp/logos_module_impl.h#L72-L78)).
`metadata.json` has no configuration-schema or lifecycle-hook field. The
`logosctl` daemon's configuration covers listeners, access policy and
directories, and has no per-module application value. `logos-peering` is the one
component that receives configuration from the engine, through
`configure(config)`, "Re-delivered after every restart".

### 7.3 Permissions

**Draft spec.** "Every consumer is a module instance"; humans and operators are
outside the participant model
([runtime `#L132-L135`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-runtime.md#L132-L135)).
Grants on provider contracts can narrow to methods and events, and a separately
visible subset of a contract "MUST" be exposed "as its own exact interface
contract"
([capability authority `#L263-L290`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-capability-authority.md#L263-L290)).
Runtime Control methods are privileged, start and stop need their own scope, and
each configuration operation is authorized separately. The spec gives the means
to grant a status contract and a configuration contract separately, but no
default policy for which methods are for users and which for management.

**Today.** The `liblogos` access policy is per module, derived from the
dependency graph
([`access_policy.h#L13-L29`](https://github.com/logos-co/logos-liblogos/blob/af19e519c9b579a1dab86e8dc3960925fc28b526/src/logos_core/access_policy.h#L13-L29)),
and is off by default in Basecamp because UI plugins are not tracked as
dependents
([`main.cpp#L537-L557`](https://github.com/logos-co/logos-basecamp/blob/db08a865b689f305f9c1814daa3b3b690acf780a/app/main.cpp#L537-L557)).
Modules receive a caller identity whose `operator` kind is specified but not yet
emitted. `logosctl` operators hold named tokens and can call any module method;
the OS group "is the trust boundary". The intents `deliver(...)` method is a
caller-restricted well-known method.

### 7.4 Peering and remote modules

**Draft spec.** A remote module facade is a local provider record for an
instance owned by another runtime
([runtime `#L112-L117`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-runtime.md#L112-L117)).
Compatibility is checked by schema commitment only
([runtime `#L2860-L2861`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-runtime.md#L2860-L2861)),
and no spec text defines a network or chain identifier for a provider. Facade
start and stop leave the remote module alone, configuration is not forwarded,
and facade readiness reflects fresh remote readiness, with classes such as
`remote-unreachable` and `contract-mismatch`
([runtime `#L3175-L3204`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-runtime.md#L3175-L3204)).
Several instances of one module name may coexist.

**Today.** `logos-peering` pairs runtimes and exports a module on one side for
import on the other
([`README.md#L1-L55`](https://github.com/logos-co/logos-peering/blob/e7e6f300e38ccf870f3c2d5cdcab24ca08bc6016/README.md#L1-L55)).
The facade reports `configured`, `connecting`, `ready` or `error`, kept current
by events or by "a health check every 15 s and each failed call"
([`api.md#L201-L213`](https://github.com/logos-co/logos-peering/blob/e7e6f300e38ccf870f3c2d5cdcab24ca08bc6016/docs/api.md#L201-L213)).
A consumer can list a peer's exports, but nothing reports which network an
exported module serves. The runtime integration is not on `liblogos` or
`logoscore-cli` master. Locally, one module name is one instance: "Two callers
naming the SAME module are still one load"
([`logos_core.h#L118-L122`](https://github.com/logos-co/logos-liblogos/blob/af19e519c9b579a1dab86e8dc3960925fc28b526/src/logos_core/logos_core.h#L118-L122)).

### 7.5 Module health in the runtime

**Draft spec.** The runtime tracks lifecycle, execution state and a failure
class, not application health
([runtime `#L2382-L2409`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-runtime.md#L2382-L2409)).
Failure classes include `initialization-failed`, `reported-by-module`,
`host-terminated`, `configuration-missing` and `prerequisite-unavailable`. There
is no degraded state. The draft has reusable interface contracts, with a
`metrics_provider` example, but defines no health, status or lifecycle contract
that every module implements
([interface `#L141-L207`](https://github.com/logos-co/logos-lips/blob/6cac8335af8cea0e5d4e2f9ccb2e584c5b27a7c2/docs/logos-core/raw/spec-module-interface.md#L141-L207)).

**Today.** `liblogos` pushes lifecycle transitions into the bundled
`modules_state` module, which offers `list_modules()`, `module_record(module)`,
`is_ready(module)` and a change event to every module
([`README.md#L20-L42`](https://github.com/logos-co/logos-modules-state-module/blob/726c4b755e78bd8ac131fb57a37294da11e03e7b/README.md#L20-L42)).
`is_ready` means "the host has it loaded and it has published", not "a call from
me will succeed"
([`README.md#L88-L94`](https://github.com/logos-co/logos-modules-state-module/blob/726c4b755e78bd8ac131fb57a37294da11e03e7b/README.md#L88-L94)).
The runtime reports CPU and memory per module, and `logosctl` reports `loaded`,
`not_loaded`, `crashed` or `loading`. These are process states; nothing in the
runtime reports whether a node inside a module is synced or connected.

### 7.6 Basecamp

At startup Basecamp loads the core's built-ins plus the package manager and
downloader. Other core modules come up as dependencies of a UI app when it
opens, or when the user presses Load; closing the app's tab leaves them running
([`spec.md#L156-L159`](https://github.com/logos-co/logos-basecamp/blob/db08a865b689f305f9c1814daa3b3b690acf780a/docs/spec.md#L156-L159)).
Each module's own UI makes its start call; storage alone comes up with the
package downloader, and its state is the one module-specific health indicator in
Basecamp. Restoring the set of loaded modules is future work. Settings has no
per-module configuration screen
([`SettingsView.qml#L79-L84`](https://github.com/logos-co/logos-basecamp/blob/db08a865b689f305f9c1814daa3b3b690acf780a/src/Basecamp/Settings/SettingsView.qml#L79-L84)).
The Module Inspector's badge reflects only load state and missing dependencies.
Basecamp does not restart a crashed module.

**Since `0.4.0`.** Basecamp has app-to-app intents
([`docs/app-to-app-intents.md`](https://github.com/logos-co/logos-basecamp/blob/1bee480ba7a0bd30e7539f4e49df1d7efc69fc17/docs/app-to-app-intents.md),
master on 2026-11-27). An app asks for a capability by name and the user picks,
in a chooser, among the apps that declare it in `provides`. A `provides` entry
names the intent, may describe its parameters, which are enforced, and may be
marked `"handoff": true` when the request takes the user somewhere rather than
returning a result. The intent names travel into the signed package manifest and
the catalogue's `index.json`, so Basecamp offers to install a provider when none
is installed. Basecamp itself provides navigation intents such as
`basecamp.apps.launch`, which takes the app as a parameter. "Always use this
app" was pulled before release, and no request crosses devices. App backends and
core modules ask and answer through `intents_module`, for which Basecamp is the
presenter; a request from a core module that does not ship with Basecamp does
not open, having no click behind it. Intents are not supported under
`--access-policy enforce`
([logos-basecamp#598](https://github.com/logos-co/logos-basecamp/issues/598)).
Basecamp restarts `intents_module` if it stops, up to three times, and no other
module.

## 8. Existing issues and proposals

1. [logos-lips#317](https://github.com/logos-co/logos-lips/pull/317) (open,
   draft): the specifications summarised in section 7.

2. [logos-basecamp#275](https://github.com/logos-co/logos-basecamp/issues/275)
   (open, 2026-07-20): "let core modules declare autostart / auto-resume". It
   proposes a manifest `"autostart": true`, a resume hook ("for
   `blockchain_module`: its config path, and whether the node was running") and
   a per-module toggle, for blockchain, storage, delivery and others. Comments
   ask for opt-in and a visible "running" indicator. A maintainer replied on
   2026-11-30: "we'll try and prioritize for our future releases".

3. [logos-logoscore-cli#199](https://github.com/logos-co/logos-logoscore-cli/issues/199)
   (closed as not planned, 2026-11-20): an `autostart:` list in the daemon
   config running `start` or `createNode`. Closed because "the reworked
   LogosCore will offer "orchestration", with capabilities such as auto startup,
   recovery on crash, etc.". It documents per-deployment bootstrap scripts.

4. [logos-liblogos#16](https://github.com/logos-co/logos-liblogos/issues/16)
   (open, 2025-05): report "the status of managed modules, including startup,
   operational health, and shutdown".

5. [logos-liblogos#18](https://github.com/logos-co/logos-liblogos/issues/18)
   (open, 2025-05): restart crashed modules with exponential backoff.

6. [logos-liblogos#19](https://github.com/logos-co/logos-liblogos/issues/19)
   (open, 2025-05): review lifecycle tasks against "a defined ILogosModule
   interface".

7. [logos-basecamp#10](https://github.com/logos-co/logos-basecamp/issues/10)
   (open): "Process Manager just notify when a module crashes".

8. [logos-delivery-module#165](https://github.com/logos-co/logos-delivery-module/issues/165):
   a crash report noting "Basecamp does not restart it".

9. The `chat_module` TODO quoted in section 2.3 asks the host to bootstrap
   `delivery_module`.

Found since, up to 2026-12-10:

10. [logos-basecamp#616](https://github.com/logos-co/logos-basecamp/issues/616)
    (closed as not planned, 2026-12-03): Basecamp to restart crashed core
    modules. Closed because "restarting crashed modules belongs to the core. The
    new core does it itself: its orchestration module applies a bounded restart
    policy through `recover_module`", which "lands before 0.5".

11. [logos-basecamp#542](https://github.com/logos-co/logos-basecamp/issues/542)
    (open epic): app-to-app intents, described in section 7.6. Remembering the
    user's choice of provider is being rebuilt
    ([logos-basecamp#612](https://github.com/logos-co/logos-basecamp/issues/612));
    [logos-basecamp#598](https://github.com/logos-co/logos-basecamp/issues/598)
    asks how intents work under `--access-policy enforce`.

12. [logos-basecamp#545](https://github.com/logos-co/logos-basecamp/issues/545)
    (open epic, no release): notifications, in Basecamp and on the desktop,
    plain text and rate-limited, starting with Basecamp's own "app stopped
    unexpectedly" notice, with a switch per app.
    [logos-basecamp#531](https://github.com/logos-co/logos-basecamp/issues/531),
    letting a module post an OS notification, is folded into it.
    [logos-basecamp#10](https://github.com/logos-co/logos-basecamp/issues/10),
    item 7 above, is on the 0.5.0 milestone: done for app backends, "still to
    do" for core modules.

13. [logos-delivery-module#180](https://github.com/logos-co/logos-delivery-module/pull/180)
    (open): a zero-argument `initialize()`; "With nothing set it joins
    `logos.test` as a full node".

14. [logos-delivery-module#193](https://github.com/logos-co/logos-delivery-module/issues/193)
    (open): during RLN provisioning, "report not ready, with the step as the
    reason, through health and connection status".

15. [logos-co/roadmap#619](https://github.com/logos-co/roadmap/pull/619) (merged
    2026-12-03): a Testnet v0.5 milestone for CAIP-2, CAIP-10, and CAIP-19
    identifiers for the Logos Blockchain and LEZ, registered in the
    ChainAgnostic namespaces registry.

16. [logos-basecamp#540](https://github.com/logos-co/logos-basecamp/issues/540)
    (open epic, 0.5.0): Settings, App Manager, and Package Manager become
    separate apps bundled with Basecamp, granted by their slot in a table of
    default apps.
    [logos-basecamp#628](https://github.com/logos-co/logos-basecamp/pull/628)
    (open) gives the Settings app Basecamp's first contract,
    `basecamp.api.settings.v1`, which includes the Module Inspector's lists:
    load, unload, refresh.

No issue or document was found that proposes a common configuration schema with
shared fields such as a listen port, UPnP, or a network or chain id.

## 9. Gap summary

"Partial" means the capability exists in a limited or indirect form described
above. For modules that run no node of their own, the peer and reachability
columns record what they expose about the sources they use.

| Module                  | Starts on load | Starts, no config | Typed health state | Peer counts | Inbound reachability | Needs-setup signal | Network id read | Expected-network check | Config read-back | Config listed before start | Runtime reconfigure | Persisted config |
| ----------------------- | -------------- | ----------------- | ------------------ | ----------- | -------------------- | ------------------ | --------------- | ---------------------- | ---------------- | -------------------------- | ------------------- | ---------------- |
| `delivery_module`       | no             | partial           | yes                | no          | no                   | no                 | partial         | partial                | no               | no                         | no                  | no               |
| `chat_module`           | no             | yes               | yes                | no          | no                   | no                 | partial         | no                     | no               | no                         | partial             | no               |
| `rln_module`            | partial        | no                | yes                | no          | no                   | yes                | partial         | yes                    | no               | no                         | yes                 | no               |
| `rln_lez_module`        | yes            | partial           | yes                | no          | no                   | yes                | yes             | yes                    | partial          | partial                    | no                  | yes              |
| `storage_module`        | no             | yes               | partial            | partial     | yes                  | no                 | yes             | no                     | yes              | partial                    | partial             | yes              |
| `blockchain_module`     | no             | no                | partial            | yes         | no                   | partial            | partial         | no                     | partial          | partial                    | partial             | no               |
| `lez_core`              | no             | no                | yes                | no          | no                   | partial            | no              | partial                | no               | partial                    | no                  | partial          |
| LEZ node module         | no             | no                | yes                | no          | no                   | no                 | no              | yes                    | no               | no                         | no                  | no               |
| `bitcoind_module`       | no             | yes               | yes                | partial     | no                   | partial            | yes             | no                     | yes              | yes                        | no                  | yes              |
| `monerod_module`        | no             | yes               | yes                | yes         | partial              | no                 | yes             | no                     | yes              | yes                        | no                  | yes              |
| `zebrad_module`         | no             | yes               | yes                | partial     | no                   | no                 | yes             | no                     | yes              | yes                        | no                  | yes              |
| `bitcoin_node_module`   | partial        | partial           | yes                | partial     | no                   | yes                | yes             | yes                    | yes              | yes                        | yes                 | yes              |
| `monero_node_module`    | no             | partial           | partial            | no          | no                   | yes                | partial         | partial                | yes              | yes                        | yes                 | yes              |
| `zcash_node_module`     | partial        | yes               | yes                | no          | no                   | partial            | yes             | yes                    | yes              | yes                        | yes                 | yes              |
| `eth_rpc_module`        | no             | partial           | yes                | no          | no                   | yes                | yes             | partial                | yes              | yes                        | yes                 | yes              |
| `wallet_backend_module` | partial        | yes               | no                 | no          | no                   | no                 | partial         | no                     | yes              | yes                        | yes                 | yes              |
| `verified_proxy_module` | partial        | no                | yes                | no          | no                   | yes                | yes             | no                     | yes              | yes                        | no                  | yes              |

[t1]: https://github.com/logos-blockchain/lez-indexer-module
[t10]: https://github.com/logos-co/logos-monerod-module/blob/b921a3f9f000db15cdb37209de27f1e15e5a0639/src/monerod_module_impl.cpp#L372-L418
[t11]: https://github.com/logos-co/logos-evm-eth-rpc-module/blob/9590ff37ab4a93f579fb71a3de35cff9139633ac/README.md#L55-L82
[t12]: https://github.com/logos-co/logos-verified-proxy-module/blob/3c4dd15ffff83f3c85052de4752e37b07532556a/src/verified_proxy_impl.h#L90-L103
[t13]: https://github.com/logos-co/logos-chat-ui/blob/b3d5ed348d427d001bdda376d25c556fa7f9d6c5/src/ChatBackend.cpp#L258-L265
[t14]: https://github.com/logos-co/logos-chat-module/blob/1e47ddce843b5ff387c4c441d432803ba34c5f20/rust-lib/src/actions.rs#L385-L466
[t15]: https://github.com/logos-co/logos-chat-module/blob/1e47ddce843b5ff387c4c441d432803ba34c5f20/rust-lib/src/actions.rs#L473-L510
[t16]: https://github.com/logos-co/logos-delivery-module/blob/7e380543e7d491719ca9f2c329290dd7c22eb13e/src/delivery_module_plugin.cpp#L1555-L1622
[t17]: https://github.com/logos-co/logos-delivery-module/blob/7e380543e7d491719ca9f2c329290dd7c22eb13e/src/delivery_module_plugin.cpp#L1154-L1168
[t18]: https://github.com/logos-co/logos-rln-module/blob/30155f96883444a3268df75715a6408dc614e50b/rust-lib/src/provider.rs#L183-L200
[t19]: https://github.com/logos-co/logos-rln-modules/blob/d9f8b3d5ff93f6fd6fb363f5689098c07e81ac47/logos-rln-membership-ui/qml/OnboardingFlow.qml#L214-L215
[t2]: https://github.com/logos-co/logos-delivery-module/blob/7e380543e7d491719ca9f2c329290dd7c22eb13e/src/rln_presets.cpp#L64
[t20]: https://github.com/logos-co/logos-delivery-module/blob/7e380543e7d491719ca9f2c329290dd7c22eb13e/doctests/delivery-module-runtime.test.yaml#L188-L330
[t21]: https://github.com/logos-messaging/logos-chat/blob/df4305353d540a3cd7bdd3f8a96ea9b08250802e/extensions/embedded-logos-delivery/src/lib.rs#L120-L145
[t22]: https://github.com/logos-co/logos-package-downloader-module/blob/cd3a5049cdad60b15ce189ea4300661b083d639d/src/storage_node.cpp#L23-L77
[t23]: https://github.com/logos-co/logos-package-downloader-module/blob/cd3a5049cdad60b15ce189ea4300661b083d639d/src/storage_node.cpp#L79-L115
[t24]: https://github.com/logos-co/logos-basecamp/blob/db08a865b689f305f9c1814daa3b3b690acf780a/app/PackageCoordinator.cpp#L316-L323
[t25]: https://github.com/logos-co/logos-basecamp/blob/db08a865b689f305f9c1814daa3b3b690acf780a/app/PackageCoordinator.cpp#L1894-L1899
[t26]: https://github.com/logos-co/logos-basecamp/blob/db08a865b689f305f9c1814daa3b3b690acf780a/app/PackageCoordinator.cpp#L1901-L1907
[t27]: https://github.com/logos-co/logos-storage-ui/blob/c6fc695ce5ce320bb32c643cf5915ce85465182d/src/StorageBackend.cpp#L837-L859
[t28]: https://github.com/logos-blockchain/logos-blockchain-ui/blob/2e79265609370e6ce04440b3ab744ed9144294d1/src/BlockchainBackend.cpp#L3440-L3497
[t29]: https://github.com/logos-blockchain/logos-blockchain-ui/blob/2e79265609370e6ce04440b3ab744ed9144294d1/src/BlockchainBackend.cpp#L3197-L3199
[t3]: https://github.com/logos-co/logos-chat-module/blob/1e47ddce843b5ff387c4c441d432803ba34c5f20/rust-lib/src/lib.rs#L77-L84
[t30]: https://github.com/logos-blockchain/lez-explorer-ui/blob/dbc1c693a1bbd65bf40820f7a1598318f3190da6/src/lez_explorer_ui_backend.cpp#L831-L863
[t31]: https://github.com/logos-blockchain/logos-execution-zone-wallet-ui/blob/c25746c23540c75c09dd1cd86ce2fd51c190b00a/src/LEZWalletBackend.cpp#L534-L561
[t32]: https://github.com/logos-blockchain/logos-execution-zone/blob/290ede47dfb9b34eb329d8f25f43477abc5d4870/lez/sequencer/service/logosctl/entrypoint.sh#L18-L29
[t33]: https://github.com/logos-co/logos-rln-modules/blob/d9f8b3d5ff93f6fd6fb363f5689098c07e81ac47/logos-rln-membership-ui/qml/membership.js#L57-L66
[t34]: https://github.com/logos-blockchain/logos-execution-zone/blob/290ede47dfb9b34eb329d8f25f43477abc5d4870/lez/sequencer/core/src/config.rs#L115-L128
[t35]: https://github.com/logos-co/logos-bitcoind-ui/blob/b2b036a4a1e15118590b30b8cf5a13bff63371d5/src/BitcoindBackend.cpp#L127-L163
[t36]: https://github.com/logos-co/logos-bitcoind-ui/blob/b2b036a4a1e15118590b30b8cf5a13bff63371d5/src/BitcoindBackend.cpp#L52-L68
[t37]: https://github.com/logos-co/logos-monerod-ui/blob/1068ae89efbb76a316cdac69cae9b3361fd75bf0/src/MonerodBackend.cpp#L78-L122
[t38]: https://github.com/logos-co/logos-zebrad-ui/blob/3b4f4e948b17065bd6576726cb71a18061e906e2/src/ZebradBackend.cpp#L122-L155
[t39]: https://github.com/logos-co/logos-bitcoin-wallet-ui/blob/d73847a771b05c28a3c4a8410ba096b33b5f779d/qml/BitcoinWalletView.qml#L1382
[t4]: https://github.com/logos-co/logos-rln-module/blob/30155f96883444a3268df75715a6408dc614e50b/rust-lib/rln_module.lidl#L486-L496
[t40]: https://github.com/logos-co/logos-monero-wallet-ui/blob/0bad932e04f0e2e7df558d8ed1b9021d731cda8c/qml/MoneroWalletView.qml#L572
[t41]: https://github.com/logos-co/logos-zcash-wallet-ui/blob/908ba4ca75340105c19906836aca126e81fc3c9e/qml/ZcashWalletView.qml#L809
[t42]: https://github.com/logos-co/logos-bitcoin-wallet-backend/blob/207aca3dcf4d51ddbbde990a3efb928cee517b23/rust-lib/src/glue.rs#L869-L883
[t43]: https://github.com/logos-co/logos-bitcoin-wallet-backend/blob/207aca3dcf4d51ddbbde990a3efb928cee517b23/rust-lib/src/glue.rs#L885-L910
[t44]: https://github.com/logos-co/logos-monero-wallet-backend/blob/587e954e518076f7138756a4d3b7be825f314080/rust-lib/src/glue.rs#L280-L298
[t45]: https://github.com/logos-co/logos-monero-wallet-backend/blob/587e954e518076f7138756a4d3b7be825f314080/rust-lib/src/glue.rs#L804-L835
[t46]: https://github.com/logos-co/logos-zcash-wallet-backend/blob/d49db93bf6c9379e0cad0b067e8dea930e621519/rust-lib/src/glue.rs#L413-L440
[t47]: https://github.com/logos-co/logos-zcash-wallet-backend/blob/d49db93bf6c9379e0cad0b067e8dea930e621519/rust-lib/src/glue.rs#L680-L760
[t48]: https://github.com/logos-co/logos-bitcoin-node-module/blob/680bda0715d1da4377354e88aaee5933f292dc87/rust-lib/src/glue.rs#L262-L305
[t49]: https://github.com/logos-co/logos-monero-node-module/blob/179c0a867b532841ce85c76861ba448b9b9eeb63/rust-lib/src/glue.rs#L100-L121
[t5]: https://github.com/logos-co/logos-rln-lez-module/blob/a8b98302913a9822aacdd0851784b3cf12c31aac/rust-lib/src/wallet.rs#L10-L26
[t50]: https://github.com/logos-co/logos-zcash-node-module/blob/0e0d6b7c27177efc557944f222d800b954652565/rust-lib/src/glue.rs#L330-L347
[t51]: https://github.com/logos-co/logos-bitcoin-wallet-core-module/blob/e80fa5e2b29a91320627333ed7e563a08f442f10/rust-lib/src/glue.rs#L469-L480
[t52]: https://github.com/logos-co/logos-zcash-wallet-core-module/blob/75d8218d3d7778992bcd54eae42cef0961f55b98/rust-lib/src/glue.rs#L297-L307
[t53]: https://github.com/logos-co/logos-bitcoind-module/blob/12f359e087bec3a2b113ea6396dbbe263e35bcb5/src/bitcoind_module_impl.cpp#L357-L398
[t54]: https://github.com/logos-co/logos-monerod-module/blob/b921a3f9f000db15cdb37209de27f1e15e5a0639/src/monerod_module_impl.cpp#L388-L393
[t55]: https://github.com/logos-co/logos-evm-wallet-backend-module/blob/25cadae21d7d45f773d88a14baec3a0c824d80f3/rust-lib/src/glue.rs#L669-L686
[t56]: https://github.com/logos-co/logos-eth-wallet-backend/blob/23b6423b25f9b367e6eb709d6fc30e9e25a9496f/rust-lib/src/glue.rs#L780-L793
[t57]: https://github.com/logos-co/logos-eth-rpc-ui/blob/37338abc43f3ed7ce6741a7b25c1546f9d13b684/src/eth_rpc_ui_backend.cpp#L164-L168
[t58]: https://github.com/logos-co/logos-verified-proxy-ui/blob/552125d0ef645ceafd822ec505f20089d7f7b17b/src/VerifiedProxyBackend.cpp#L163-L214
[t59]: https://github.com/logos-co/logos-verified-proxy-module/blob/3c4dd15ffff83f3c85052de4752e37b07532556a/src/beacon_bridge_module.cpp#L24-L41
[t6]: https://github.com/logos-co/logos-storage-module/blob/bded2b231ca5ad57ddb2dc68e0d085f078f3752b/src/storage_module_plugin.cpp#L694-L774
[t60]: https://github.com/logos-co/logos-evm-eth-rpc-module/blob/9590ff37ab4a93f579fb71a3de35cff9139633ac/rust-lib/src/glue.rs#L196-L224
[t61]: https://github.com/logos-co/logos-rln-module/blob/30155f96883444a3268df75715a6408dc614e50b/rust-lib/src/lib.rs#L284-L307
[t62]: https://github.com/logos-co/logos-rln-lez-module/blob/a8b98302913a9822aacdd0851784b3cf12c31aac/rust-lib/src/lib.rs#L752-L754
[t63]: https://github.com/logos-co/logos-bitcoin-node-module/blob/680bda0715d1da4377354e88aaee5933f292dc87/rust-lib/src/glue.rs#L309-L367
[t64]: https://github.com/logos-co/logos-zcash-node-module/blob/0e0d6b7c27177efc557944f222d800b954652565/rust-lib/src/glue.rs#L207-L249
[t65]: https://github.com/logos-co/logos-verified-proxy-module/blob/3c4dd15ffff83f3c85052de4752e37b07532556a/src/verified_proxy_impl.cpp#L83-L101
[t66]: https://github.com/logos-co/logos-delivery-module/blob/7e380543e7d491719ca9f2c329290dd7c22eb13e/src/delivery_module_plugin.h#L318-L328
[t67]: https://github.com/logos-co/logos-delivery-module/blob/7e380543e7d491719ca9f2c329290dd7c22eb13e/src/delivery_module_plugin.h#L395-L436
[t68]: https://github.com/logos-co/logos-chat-module/blob/1e47ddce843b5ff387c4c441d432803ba34c5f20/rust-lib/src/module.rs#L62-L82
[t69]: https://github.com/logos-co/logos-chat-module/blob/1e47ddce843b5ff387c4c441d432803ba34c5f20/rust-lib/chat_module.lidl#L166-L169
[t7]: https://github.com/logos-blockchain/logos-blockchain-module/blob/60a768f7f1ba27759a5e9161e7dd30d23b620a40/src/logos_blockchain_module.cpp#L681-L692
[t70]: https://github.com/logos-co/logos-rln-module/blob/30155f96883444a3268df75715a6408dc614e50b/rust-lib/rln_module.lidl#L237-L260
[t71]: https://github.com/logos-co/logos-rln-lez-module/blob/a8b98302913a9822aacdd0851784b3cf12c31aac/rust-lib/rln_lez_module.lidl#L152-L175
[t72]: https://github.com/logos-co/logos-rln-lez-module/blob/a8b98302913a9822aacdd0851784b3cf12c31aac/rust-lib/rln_lez_module.lidl#L210-L220
[t73]: https://github.com/logos-co/logos-storage-module/blob/bded2b231ca5ad57ddb2dc68e0d085f078f3752b/src/storage_module_plugin.cpp#L1218
[t74]: https://github.com/logos-blockchain/logos-blockchain/blob/445493b010c45601f4f38fb99e4b124f0668aa1c/c-bindings/src/api/cryptarchia.rs#L16-L30
[t75]: https://github.com/logos-blockchain/logos-execution-zone-module/blob/bffb7082b15a942055e7f0e0f4f847baa3d37396/src/lez_core_module.cpp#L1779-L1798
[t76]: https://github.com/logos-blockchain/logos-execution-zone/blob/290ede47dfb9b34eb329d8f25f43477abc5d4870/lez/core_ffi/src/sequencer/api/lifecycle.rs#L247-L264
[t77]: https://github.com/logos-blockchain/logos-execution-zone/blob/1a003bfbfb89fcf987f62975cd08a401169e1b8c/lez/indexer/core/src/status.rs#L42-L165
[t78]: https://github.com/logos-co/logos-bitcoind-module/blob/12f359e087bec3a2b113ea6396dbbe263e35bcb5/src/bitcoind_module_impl.h#L50-L68
[t79]: https://github.com/logos-co/logos-monerod-module/blob/b921a3f9f000db15cdb37209de27f1e15e5a0639/src/monerod_module_impl.h#L46-L63
[t8]: https://github.com/logos-blockchain/lez-indexer-module/blob/87463b1173fc685dd40f789d5de013c2564519da/config/indexer_config.json#L1-L12
[t80]: https://github.com/logos-co/logos-bitcoin-node-module/blob/680bda0715d1da4377354e88aaee5933f292dc87/rust-lib/src/health.rs#L9-L95
[t81]: https://github.com/logos-co/logos-monero-node-module/blob/179c0a867b532841ce85c76861ba448b9b9eeb63/rust-lib/src/node.rs#L700-L775
[t82]: https://github.com/logos-co/logos-zcash-node-module/blob/0e0d6b7c27177efc557944f222d800b954652565/rust-lib/src/health.rs#L119-L156
[t83]: https://github.com/logos-co/logos-bitcoin-node-module/blob/680bda0715d1da4377354e88aaee5933f292dc87/rust-lib/src/node.rs#L907-L923
[t84]: https://github.com/logos-co/logos-evm-eth-rpc-module/blob/9590ff37ab4a93f579fb71a3de35cff9139633ac/rust-lib/src/verdict.rs#L28-L107
[t85]: https://github.com/logos-co/logos-verified-proxy-module/blob/3c4dd15ffff83f3c85052de4752e37b07532556a/src/verified_proxy_impl.h#L126-L159
[t9]: https://github.com/logos-co/logos-bitcoind-module/blob/12f359e087bec3a2b113ea6396dbbe263e35bcb5/src/bitcoind_module_impl.cpp#L203-L209
