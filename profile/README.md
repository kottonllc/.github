# Kotton

**You hold the keys.**

Kotton exists so that the people who make things online are the people who own them. We build the software, and publish the rules, for a digital life that belongs to the person living it: your identity, what you make, and the say over who uses it.

## What we believe

- **Ownership means what it means for a physical thing.** You hold it. You can lend it and take it back. You can take it with you when you leave.
- **Nobody sits above you.** No host, no app and no company, including this one, can read what's yours, lock you out, or decide for you.
- **Apps should earn their place.** An app works with what you already have, with your permission. It keeps you by being good, not by holding your things.
- **Say what's true.** Where something is weaker than it should be, or not built yet, we say so.
- **Anyone can take part.** The rules are open. Anyone may run a host, build an app, or write their own version of Kotton.

## What we're building

- **[Kotton](https://github.com/kottonllc/kotton)**: an identity and a store that belong to you, and the services that keep them on your devices.
- **[The protocol](https://github.com/kottonllc/kotton-protocol)**: the rules every piece follows, written so that others can build to them.
- **Further out:** phones, apps that come to your data, infrastructure a community can own and run, and in time our own operating system and open hardware.

## Where things stand

Pre-release. Nothing here is ready to rely on yet. The design has not had an outside security review, and we'll say so until it has.

## How we work

In the open. Every change is held to one question: does this leave the person owning what's theirs? How decisions are made is written down in the [protocol repository](https://github.com/kottonllc/kotton-protocol).

## The repositories

Kotton is several repositories, one per process boundary that holds its own authority, joined
by a versioned protocol that anyone may implement. The decision is
[RFC 0001](https://github.com/kottonllc/kotton-protocol/blob/main/rfcs/0001-the-product-is-repositories-along-process-boundaries-joined-by-the-protocol.md).

| Repository | What it is |
|---|---|
| [`kotton-protocol`](https://github.com/kottonllc/kotton-protocol) | the contract: what crosses between Kotton's processes and what it means; the RFCs; the design pages; the versioning rule. Start here to understand the whole, or to implement any part of it. |
| [`kotton`](https://github.com/kottonllc/kotton) | the system: the services that hold the keys, the `kotton` command, and what a host runs; builds from source today |
| [`kotton-dist`](https://github.com/kottonllc/kotton-dist) | the distribution: which versions go together, the installers, the nine lines a person types; no release cut yet |
| `kotton-cli`, `kotton-relay` | the CLI and the relay, each its own archive; not yet cut |
| `kotton-mailbox`, `kotton-storage` | the mailbox, which holds what is sent to a person, sealed, until a device of theirs collects it, and the storage, which keeps drives as sealed packs it cannot open; each its own archive; not yet cut: today one program in `kotton` does both |
| `kotton-compositor`, `kotton-desktop`, `kotton-sdk` | the reference compositor, the reference desktop, and the bindings an app is written against; one compositor and one desktop among any that speak the protocol; not yet cut |
| `kotton-gateway`, `kotton-portal` | the door from the network, and the page a person opens from any browser to reach their things at home; not yet cut |
| `kotton-infer` | inference on your own hardware; not yet cut |
| `kotton-ahead` | the reference tree: the whole in one tree, read-only, from which a repository is cut |
| `kotton-kernel` | reserved: the capability kernel, the last implementation of the protocol; empty until the protocol is stable enough that bare metal is a defined task |

The repositories not yet cut are being carved from the reference, one at a time, and this
table changes in the same pull request as the RFC that changes it.

## Contributing, and security

Every repository takes changes as pull requests, every commit signed off under the
[Developer Certificate of Origin](https://github.com/kottonllc/kotton-protocol/blob/main/DCO.md);
the rules are in each repository's `CONTRIBUTING.md`, and the protocol's is the model. A
vulnerability is a report to the address in
[`SECURITY.md`](https://github.com/kottonllc/kotton-protocol/blob/main/SECURITY.md), never a
public issue.
