<p align="center">
  <img src="assets/valklife-banner.jpg" alt="ValkLife OSRS Bible — a rune-lit archive opening toward a living world" width="100%">
</p>

<p align="center">
  <img src="assets/valklife-mark.png" alt="ValkLife mark" width="170">
</p>

<h1 align="center">ValkLife OSRS Bible</h1>

<p align="center">
  <strong>A read-only RuneLite assistant and evidence-backed local OSRS knowledge platform.</strong>
</p>

<p align="center">
  <img alt="Gameplay boundary: Read only" src="https://img.shields.io/badge/GAMEPLAY-READ--ONLY-8B5CF6?style=for-the-badge&labelColor=100D16">
  <img alt="Knowledge: Evidence backed" src="https://img.shields.io/badge/KNOWLEDGE-EVIDENCE--BACKED-CB9B3E?style=for-the-badge&labelColor=100D16">
  <img alt="Architecture: Local first" src="https://img.shields.io/badge/ARCHITECTURE-LOCAL--FIRST-28C7C0?style=for-the-badge&labelColor=100D16">
</p>

> [!IMPORTANT]
> ValkLife observes and explains. It does **not** click, walk, attack, switch gear, activate prayers, consume items, bank, trade, or otherwise automate gameplay.

## The idea

ValkLife OSRS Bible brings live, read-only RuneLite context together with revision-aware OSRS research and deterministic planning. Its purpose is to answer a harder question than “what is usually true?”:

> **What is supported by current evidence, what applies to this account, and what remains unknown?**

The production project is developed privately. This repository is a deliberately separated public showcase of its identity, architecture, feature boundaries, and engineering principles.

## Product surfaces

| Surface | Purpose |
| --- | --- |
| **Chat** | Ground account questions in current context and retrieved evidence |
| **Bible** | Research OSRS topics with source and revision awareness |
| **Context** | Inspect the current immutable account snapshot and freshness |
| **Recovery** | Plan food, brew, restore, Prayer, and combat-stat recovery deterministically |
| **Gear and facts** | Present observed equipment, bonuses, requirements, and evidence boundaries |
| **Goals and training** | Turn user-selected goals into eligibility-aware, proof-carrying guidance |
| **Prices** | Show independently aged observations with explicit freshness states |
| **Open WebUI** | Separate account-aware assistance from non-personalized research |

## Architecture

```mermaid
flowchart LR
    RL["RuneLite<br/>read-only observations"] --> SNAP["Immutable<br/>context snapshot"]
    SNAP --> BRIDGE["Authenticated<br/>loopback bridge"]

    BIBLE["Revision-aware<br/>OSRS evidence"] --> BRIDGE
    MAP["Local item mapping<br/>and price cache"] --> BRIDGE
    PLAN["Deterministic<br/>planning engines"] --> BRIDGE

    BRIDGE --> PANELS["ValkLife<br/>RuneLite panels"]
    BRIDGE --> MODEL["Local presentation<br/>and reasoning layer"]
    MODEL --> WEBUI["Open WebUI<br/>research tools"]
```

The bridge accepts only the minimum context needed by its local consumers. Account snapshots, credentials, databases, runtime configuration, and production source remain outside this public repository.

## Evidence contract

| State | Meaning |
| --- | --- |
| **Verified** | Supported by inspected evidence and applicable requirements |
| **Observed** | Present in current local context, with an explicit observation time |
| **Stale** | Previously known, but outside its permitted freshness window |
| **Unknown** | Not established by the available evidence |
| **Unavailable** | The required source, context, or capability is not currently available |
| **Unreviewed** | Retrieved or generated material that has not passed its required validation |

## Engineering principles

- Keep gameplay interaction informational and user-triggered
- Fail closed when evidence, freshness, schema validity, or lifecycle ownership is unknown
- Keep slow I/O and model work away from the RuneLite client thread and Swing event thread
- Publish immutable or defensively copied context across ownership boundaries
- Use deterministic tests for concurrency, lifecycle, schemas, retrieval, and privacy
- Treat validation, packaging, installation, and live acceptance as separate gates

## Visual identity

<p align="center">
  <img src="assets/valklife-world-showcase.png" alt="The ValkLife archive opening toward a luminous world tree" width="100%">
</p>

<p align="center">
  <img src="assets/valklife-void-strike.png" alt="ValkLife void-strike concept artwork" width="32%">
  <img src="assets/valklife-claw.png" alt="ValkLife claw concept artwork" width="32%">
  <img src="assets/valklife-godsword.png" alt="ValkLife godsword concept artwork" width="32%">
</p>

## Public boundary

This showcase contains:

- Brand artwork and public product language
- High-level feature and architecture descriptions
- The read-only gameplay boundary
- Evidence, privacy, and engineering principles

It deliberately does **not** contain:

- Production source code or private Git history
- Plugin binaries, sideload packages, or release artifacts
- Account snapshots, character details, screenshots, or chat transcripts
- Credentials, capability tokens, databases, logs, or local configuration
- Private repository URLs, local filesystem paths, or installation details

## Status

ValkLife OSRS Bible is under active private development. Public screenshots, demonstrations, and release notes will be added only after they have been sanitized and independently checked against the public boundary above.

## Independent project notice

ValkLife is an independent fan project. It is not affiliated with, endorsed by, or sponsored by Jagex. Old School RuneScape and RuneScape are trademarks of Jagex Limited. See the [Jagex Fan Content Policy](https://legal.jagex.com/docs/policies/fan-content-policy).

---

<p align="center">
  <strong>Observe clearly. Verify carefully. Automate nothing.</strong>
</p>
