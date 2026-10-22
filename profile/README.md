# Kotton

Your files, your photos, your messages: kept somewhere that is yours, on every device you own,
sealed under keys only you hold, and given back to you on any machine from twenty-four words
and one line. Kotton exists so that the people who generate data are the people who own it.

**Pre-alpha.** Nothing here is released yet. Put nothing in it you cannot afford to lose.

## The repositories

Kotton is several repositories, one per process boundary that holds its own authority, joined
by a versioned protocol that anyone may implement. The decision is
[RFC 0001](https://github.com/kottonllc/kotton-protocol/blob/main/rfcs/0001-the-product-is-repositories-along-process-boundaries-joined-by-the-protocol.md).

| Repository | What it is |
|---|---|
| [`kotton-protocol`](https://github.com/kottonllc/kotton-protocol) | the contract: what crosses between Kotton's processes and what it means; the RFCs; the design pages; the versioning rule. Start here to understand the whole, or to implement any part of it. |
| [`kotton`](https://github.com/kottonllc/kotton) | the system: the daemons that hold the keys, and what a person installs today |
| `kotton-dist` | the distribution: which versions go together, the installers, the nine lines a person types; not yet cut |
| `kotton-cli`, `kotton-relay`, `kotton-vault` | the CLI, the relay and the vault, each its own archive; not yet cut |
| `kotton-compositor`, `kotton-desktop`, `kotton-sdk` | the reference compositor, the reference desktop, and the bindings an app is written against; one compositor and one desktop among any that speak the protocol; not yet cut |
| `kotton-gateway`, `kotton-portal` | the door from the network, and the page a person opens from any browser to reach their things at home; not yet cut |
| `kotton-infer` | inference on your own hardware; not yet cut |

The repositories not yet cut are being carved from the reference, one at a time, and this
table changes in the same pull request as the RFC that changes it.

## Contributing, and security

Every repository takes changes as pull requests, every commit signed off under the
[Developer Certificate of Origin](https://github.com/kottonllc/kotton-protocol/blob/main/DCO.md);
the rules are in each repository's `CONTRIBUTING.md`, and the protocol's is the model. A
vulnerability is a report to the address in
[`SECURITY.md`](https://github.com/kottonllc/kotton-protocol/blob/main/SECURITY.md), never a
public issue.
