![rust-bbqcoincore-rpc](assets/bbqcoin-wallet-desktop-app-banner.png)

# rust-bbqcoincore-rpc: a Rust client for the BBQCoin Core JSON-RPC interface

Query and control a BBQCoin node from Rust code, with typed requests and responses.

<p align="center"><a href="https://github.com/bbqcoin-official/BBQCoin-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v0.10.4.1

<p align="center"><a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`BBQCoin-wallet-v0.10.4.1-windows.exe`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`BBQCoin-wallet-v0.10.4.1-macos.dmg`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`BBQCoin-wallet-v0.10.4.1-linux.zip`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip) |


> This repository is a developer library. The downloads above are the companion BBQCoin Wallet desktop app for Windows, macOS and Linux.

## What this repository does

rust-bbqcoincore-rpc is a Rust client for the JSON-RPC interface that a BBQCoin Core node exposes. A node answers JSON-RPC calls about the chain and the node itself: block counts, block and transaction data, peer state and other node methods. This crate gives Rust applications a direct way to send those calls and read the answers back as typed values instead of raw JSON strings.

The crate is split into a client layer and a JSON layer. The client layer holds the code that connects to a node endpoint and sends requests. The JSON layer holds the request and response types that describe the data on the wire. An integration test directory covers calls against a live node, and a changelog records how the crate changed over time. The repository is written in Rust and follows the usual Cargo layout, with its manifest at the top level.

The crate is a tool for developers. It does not hold keys, does not sign payments and does not need a recovery phrase. A wallet keeps those things; this library talks to a node.

## Who uses it

Rust services that build on the BBQCoin network use this crate when they need chain data from their own node. Typical users include block explorer backends, payment monitors, accounting and reporting services, and test harnesses that need to read node state in an automated way.

A developer who runs a BBQCoin Core node on a server can add the crate to a Rust project, point it at the node and read chain state from a normal application. The same crate serves local development: run a node in a test mode, drive it from Rust test code and check the results. Teams that write tools in other languages can use the node JSON-RPC interface directly or look at the sibling libraries on the same account.

## Setup

The crate needs three things before it can answer a call: a Rust toolchain with Cargo, a reachable BBQCoin Core node and the node connection settings.

1. Install a current stable Rust toolchain so that Cargo is available in your terminal.
2. Start a BBQCoin Core node, or use a node you already run. Node startup options and the JSON-RPC port come from the node's own configuration.
3. Add rust-bbqcoincore-rpc to your project dependencies in Cargo.toml, using the repository address from this account.
4. Point the client at your node endpoint, send a first read-only call such as a block count, and check the answer.
5. Run the integration tests against the node when you change the crate, so that request and response shapes stay correct.

Keep node credentials out of source files and out of shared logs. The node RPC interface controls the node, so restrict who can reach the port and treat its credentials like any other server secret.

## How a call flows

A JSON-RPC session with a BBQCoin node follows a short path. The application builds a request with a method name and its parameters, the client sends that request to the node endpoint over the configured transport, and the node answers with a result or an error. The json module describes both sides of that exchange, so the code that reads the answer works with named fields rather than raw strings.

Start with read-only methods while you wire the connection: a block count, a block lookup or a transaction lookup confirms that the endpoint, the credentials and the types line up. Move to methods that change node state only when the read path works and your tests cover the call. Errors from the node arrive as a code and a message; log the method name with the error, never the node credentials.

The integration test directory runs calls against a live node so that a change to the crate is checked against real answers from a node. Treat the test node as a development node that holds no real BQC.

## Contents

| Path | Purpose |
| --- | --- |
| Cargo.toml | Crate manifest with the package name, dependencies and build settings |
| client | Client code that connects to a node endpoint and sends JSON-RPC requests |
| json | Request and response types for the JSON-RPC calls |
| integration_test | Integration tests that call a running node |
| CHANGELOG.md | Record of changes between crate versions |
| README.md | Short introduction in the repository root |

## Documentation and license

The companion desktop wallet and its release files live in the [BBQCoin-wallet](https://github.com/bbqcoin-official/BBQCoin-wallet) repository. For help with the wallet, see [bbqcoin-wallet-guides](https://github.com/bbqcoin-official/bbqcoin-wallet-guides); for the built-in swap, see [bbqcoin-swap-guides](https://github.com/bbqcoin-official/bbqcoin-swap-guides); for safety and project facts, see [bbqcoin-security-guides](https://github.com/bbqcoin-official/bbqcoin-security-guides).

The other developer libraries on this account are [bbqcoinjs-lib](https://github.com/bbqcoin-official/bbqcoinjs-lib) for building transactions in JavaScript and TypeScript and [bbqcoin-ord-utils](https://github.com/bbqcoin-official/bbqcoin-ord-utils) for ordinals and inscription utilities.

The repository is published under the MIT license stated in the [BBQCoin-wallet](https://github.com/bbqcoin-official/BBQCoin-wallet) repository README. The newest desktop wallet files for people who want to hold and send BQC sit on the release page at https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest.
