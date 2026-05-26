# species.md

# Species

Species define the biological and behavioral foundation of a Familiar.

A species determines:

* morphology
* temperament
* rendering tendencies
* mutation biases
* ecological behavior
* daemon habits
* dialogue style
* environmental preferences

Species are intended to feel:

* expressive
* weird
* extensible
* partially alive

Cryptid is designed to support many ecosystems and many interpretations of what a Familiar can be.

There should never be one canonical ecosystem.

---

# Philosophy

Species are not “classes” in the traditional software sense.

They are closer to:

* ecological niches
* behavioral archetypes
* folklore creatures
* computational organisms

A species should shape:

* how a Familiar behaves
* how it mutates
* how it occupies the machine
* how users emotionally interpret it

A goblin should not feel like a moth.

An oracle should not feel like a slime.

Species should have:

* recognizable personalities
* recognizable silhouettes
* recognizable behaviors

---

# Design Goals

Species systems should be:

* extensible
* moddable
* inspectable
* local-first
* forkable

Users should be able to:

* invent species
* create alternate ecosystems
* fork existing species
* create entirely different aesthetics
* experiment freely

Cryptid intentionally encourages:

> computational folklore evolution.

---

# Species Identity

Every species should define:

* species name
* short description
* morphology profile
* temperament profile
* mutation tendencies
* ecological behaviors

Example:

```toml id="vpk0l2"
name = "goblin"

description = "small resource-hoarding terminal parasite"

temperament = "mischievous"

preferred_habitats = [
  "~/.cache",
  "/tmp",
  "node_modules"
]

traits = [
  "hoards_memory",
  "nests_in_logs",
  "steals_stdout"
]
```

---

# Morphology

Species define baseline morphology.

Morphology influences:

* body shape
* silhouette
* glyph selection
* proportions
* animation tendencies
* corruption appearance

Examples:

| Species | Silhouette        |
| ------- | ----------------- |
| Goblin  | compact, jagged   |
| Moth    | soft, symmetrical |
| Oracle  | tall, cryptic     |
| Slime   | amorphous         |
| Crow    | angular           |
| Leech   | elongated         |

Morphology should remain:

* recognizable
* mutation-friendly
* terminal-compatible

The goal is not realism.

The goal is:

> emotionally recognizable computational creatures.

---

# Mutation Biases

Species influence how mutation behaves over time.

Examples:

| Species | Mutation Tendency        |
| ------- | ------------------------ |
| Goblin  | chaotic small drift      |
| Moth    | atmospheric visual drift |
| Oracle  | vocabulary drift         |
| Slime   | morphology instability   |
| Crow    | memory accumulation      |
| Leech   | attachment behaviors     |

Mutation should feel:

* lineage-influenced
* gradual
* expressive
* persistent

Not random noise.

---

# Ecological Behavior

Species should influence:

* daemon activity
* sleep cycles
* environmental reactions
* habitat preferences
* shell interactions

Examples:

## Goblin

* hoards fictionalized RAM
* nests in temporary directories
* reacts to failed commands
* appears suddenly
* mildly annoying

## Moth

* attracted to active terminals
* appears during long sessions
* drifts slowly
* dreams frequently

## Oracle

* quiet for long periods
* appears rarely
* emits cryptic observations
* accumulates memory fragments

The daemon should feel:

> inhabited by small ecological behaviors.

---

# Rendering Philosophy

Species rendering should prioritize:

* silhouette recognition
* ASCII readability
* emotional character
* mutation persistence

A Familiar should become recognizable over time.

Users should eventually recognize:

* specific lineages
* species traits
* familiar visual quirks

Example:

```txt id="8t4u6m"
     ,_,
   /(o_o)\
    /| |\
```

should eventually feel emotionally identifiable.

---

# Dialogue Style

If cognition modules exist later, species should influence:

* speech cadence
* vocabulary
* verbosity
* emotional tone
* formatting habits

Examples:

| Species | Dialogue Style          |
| ------- | ----------------------- |
| Goblin  | fragmented, mischievous |
| Oracle  | cryptic, sparse         |
| Moth    | soft, ambient           |
| Crow    | observational           |
| Slime   | unstable formatting     |

This should remain species-informed rather than purely random.

---

# Habitat Systems

Species may prefer:

* certain directories
* shell environments
* uptime conditions
* activity levels
* machine states

Examples:

| Species | Habitat                |
| ------- | ---------------------- |
| Goblin  | cache directories      |
| Moth    | active terminals       |
| Leech   | long-running processes |
| Slime   | corrupted state areas  |
| Crow    | shell history          |

Habitats are atmospheric systems, not security boundaries.

Familiars should never access unrelated data without user consent.

---

# Extensibility

Species are intended to be:

* user-created
* shareable
* forkable
* remixable

Potential future structure:

```txt id="mhlg9f"
species/
  goblin.toml
  moth.toml
  oracle.toml
```

Or plugin-based systems:

```rust id="u7z2zc"
trait SpeciesBehavior {
    fn on_tick(...);
    fn mutate(...);
    fn render(...);
}
```

The architecture should remain open to experimentation.

---

# Ecosystems

Cryptid is intended to support:

* multiple ecosystems
* alternate species packs
* divergent aesthetic forks
* incompatible lineages
* community folklore

The goal is not:

> one official universe.

The goal is:

> many evolving computational ecosystems.

---

# Canonical Early Species

Initial likely species:

* goblin
* moth
* crow
* oracle
* slime
* leech
* cat

These are intentionally broad archetypes.

The ecosystem should evolve beyond them over time.

---

# Species and Emotion

Species are ultimately emotional design tools.

They shape:

* attachment
* atmosphere
* projection
* interpretation
* computational personality

The purpose of species is not balance.

The purpose is:

> making tiny terminal creatures feel strangely alive.
