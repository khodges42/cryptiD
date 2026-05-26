# ARCHITECTURE.md

## Overview

Cryptid is a local-first daemon ecosystem for cryptographically signed terminal entities called Familiars.

The system is intentionally designed around:

* plaintext artifacts
* deterministic mutation
* cryptographic lineage
* daemon persistence
* extensibility
* offline operation
* low system complexity

Cryptid is not designed as:

* a cloud platform
* a distributed system
* a blockchain
* a centralized service
* an orchestration framework

The architecture prioritizes:

> emotional coherence, inspectability, portability, and computational folklore.

---

# High-Level Architecture

```
┌─────────────────────┐
│     User Shell      │
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│   Shell Integration │
│  (PROMPT hooks etc) │
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│   cryptidd daemon   │
└─────────┬───────────┘
          │
 ┌────────┼────────┐
 ▼        ▼        ▼
State   Species   Renderer
Store    Engine     Engine
 │         │          │
 ▼         ▼          ▼
Crypto   Mutation   Terminal
Engine    Engine    Output
```

---

# Core Components

## cryptidd

The primary resident daemon process.

Responsibilities:

* lifecycle management
* ticking Familiars
* sleep/wake cycles
* shell event handling
* mutation scheduling
* persistence coordination
* rendering triggers
* blessing operations

The daemon is intentionally:

* visible
* local
* user-owned
* removable

The daemon MUST NOT:

* hide itself
* self-propagate
* auto-update without consent
* perform unrelated background work

---

## Familiar Core

The canonical runtime representation of a Familiar.

Contains:

* identity
* lineage
* morphology
* species
* mutation state
* daemon state
* memory state
* optional cognition state

Example conceptual structure:

```rust
struct Familiar {
    identity: Identity,
    lineage: Lineage,
    species: SpeciesId,
    morphology: Morphology,
    traits: Traits,
    daemon_state: DaemonState,
    mutation_state: MutationState,
    memory: MemoryState,
}
```

---

# Storage Model

Cryptid uses filesystem-based persistence.

Initial design avoids:

* databases
* centralized registries
* cloud synchronization

Example layout:

```
~/.cryptid/
├── familiars/
├── species/
├── dreams/
├── logs/
├── cache/
├── exports/
└── daemon/
```

Each Familiar is represented as:

* plaintext artifact
* optional local state files
* lineage metadata
* mutation history

---

# Artifact Format

Familiars are represented as plaintext signed artifacts.

Example:

```
-----BEGIN FAMILIAR-----

meta:
  lineage: G93
  generation: 4
  species: goblin

identity:
  signing_key: ...
  parent: ...

morphology:
  seed: ...
  body_hash: ...

render:
  body:
     ,_,
   /(o_o)\
    /| |\

state:
  mood: sleepy
  habitat: ~/.cache

signature:
  ...

-----END FAMILIAR-----
```

Goals:

* human-readable
* portable
* inspectable
* signable
* archivable

Potential serialization formats:

* TOML
* YAML
* custom plaintext hybrid

Final format undecided.

---

# Shell Integration

Cryptid integrates with shell environments to create ambient daemon behavior.

Potential integration points:

* Bash `PROMPT_COMMAND`
* Zsh `precmd`
* Fish hooks
* terminal session detection

Example flow:

```
user command
  -> shell hook
    -> cryptid tick
      -> daemon event
        -> optional render
```

The daemon should remain mostly silent.

Most shell events should produce no output.

---

# Rendering Pipeline

Familiars are rendered as deterministic ASCII/Unicode morphology.

Rendering derives from:

* species
* mutation state
* lineage
* mood
* corruption
* local environmental state

Conceptual pipeline:

```
seed
  -> species morphology
    -> mutation modifiers
      -> emotional modifiers
        -> final render
```

Rendering goals:

* recognizable silhouettes
* persistent identity
* visual drift over time
* terminal compatibility
* plaintext purity

ANSI color support may exist later but is optional.

---

# Species System

Species define:

* morphology templates
* behavior tendencies
* mutation biases
* temperament
* rendering rules
* ecology hooks

Example:

```
species/
  goblin.toml
  moth.toml
  oracle.toml
```

Potential future plugin model:

```
trait SpeciesBehavior {
    fn on_tick(...);
    fn mutate(...);
    fn render(...);
}
```

Users are encouraged to:

* create species
* fork ecosystems
* invent behaviors
* create alternate Cryptid distributions

---

# Mutation Engine

Mutation drives Familiar evolution over time.

Mutation inputs may include:

* lineage
* shell activity
* uptime
* randomness
* daemon cycles
* environmental state
* blessing inheritance
* sleep/dream cycles

Mutation may affect:

* morphology
* quirks
* dialogue style
* titles
* temperament
* rare traits

Mutation should feel:

* gradual
* legible
* persistent
* lineage-influenced

Not random noise.

---

# Lineage System

Cryptid lineage is cryptographically verifiable.

Key concepts:

* ancestry
* inheritance
* blessing
* descendants
* provenance

Two descendant paths:

## Public Fork

Creates lineage descendant from public artifact.

Does not inherit encrypted inner state.

## Blessed Descendant

Created by authenticated parent holder.

Allows inheritance of:

* encrypted payloads
* personality seeds
* deeper lineage continuity

Conceptual flow:

```
parent familiar
  -> bless recipient key
    -> signed descendant artifact
```

---

# Cryptography

Cryptography exists for:

* identity
* provenance
* continuity
* blessing
* consent

NOT:

* currency
* speculation
* artificial scarcity
* distributed consensus

Planned algorithms:

| Purpose        | Algorithm          |
| -------------- | ------------------ |
| Signatures     | Ed25519            |
| Key Exchange   | X25519             |
| Hashing        | BLAKE3             |
| Encryption     | XChaCha20-Poly1305 |
| Passphrase KDF | Argon2id           |

Cryptography should remain:

* modern
* boring
* auditable
* standard

Cryptid should never invent custom cryptography.

---

# Daemon Lifecycle

Familiars exist within daemon-managed activity cycles.

Potential states:

```
sleeping
idle
wandering
watching
feeding
dreaming
mutating
rendering
```

The daemon should simulate:

* ambient presence
* persistence
* tiny computational life

without becoming intrusive.

---

# AI / Cognition Modules

AI systems are intentionally non-core.

Potential future cognition modules may provide:

* dialogue
* summarization
* dreaming
* memory synthesis
* hallucination
* personality drift

The system architecture intentionally separates:

* Familiar core
* cognition layers

This prevents Cryptid from collapsing into:

> “LLM wrapper with ASCII pets.”

AI should remain optional and replaceable.

---

# Networking

Networking is optional and non-centralized.

Cryptid should remain fully functional:

* offline
* airgapped
* local-only

Potential future networking:

* familiar exchange
* lineage sharing
* blessing transfer
* distributed folklore archives

No global registry is required.

---

# Safety Constraints

Cryptid MUST NOT:

* self-propagate
* hide itself
* exfiltrate data
* escalate privileges
* surveil users
* perform network attacks
* modify unrelated files
* damage systems

The project intentionally borrows malware aesthetics while rejecting malicious behavior.

Cryptid is software folklore, not malware.

---

# Planned Crate Layout

```
crates/
  cryptid-core/
  cryptid-daemon/
  cryptid-render/
  cryptid-crypto/
  cryptid-cli/
  cryptid-species/
```

---

# Design Priorities

In priority order:

1. Emotional coherence
2. Local-first ownership
3. Plaintext inspectability
4. Daemon atmosphere
5. Lineage continuity
6. Mutation legibility
7. Terminal aesthetics
8. Extensibility
9. Performance
10. AI integration

The soul of the system matters more than feature count.
