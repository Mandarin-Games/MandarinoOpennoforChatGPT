# Mandarino — Architecture

## Project direction

Mandarino is a Russian-first language model project. The intended system combines:

- A decoder-only Transformer as the language-generation core.
- Dynamic Connections as an adaptive connection mechanism.
- DTM (Differentiable/ Dynamic Thought Memory) as a separate associative memory subsystem.

This document records the agreed design direction. It does not claim that every subsystem is already implemented.

## Transformer

The Transformer is responsible for language understanding and generation. Its output may also provide signals to the memory subsystem.

## Dynamic Connections

Dynamic Connections are intended to provide adaptive connections within the model. The exact algorithm and integration points remain to be specified.

## DTM

DTM is a separate associative memory, not merely a renamed Transformer cache or a placeholder module.

Intended behavior:

1. If the Transformer provides a memory-write signal, DTM records the item proposed by the Transformer.
2. If the Transformer provides no write signal, DTM can independently decide whether an item should be stored.
3. DTM supports associative links and a hierarchy that can be developed incrementally.
4. Memory operations should ultimately be differentiable where appropriate.

### Memory record

The current agreed record fields are:

| Field | Meaning |
|---|---|
| Date | When the memory was created or updated |
| Text | Stored content |
| Key | Numeric key |
| Importance | Importance score (renamed from Value) |
| Confidence | Confidence in the record, from 0 to 1 |
| Links | Associations to other records |

## Open engineering questions

- Exact Dynamic Connections algorithm.
- DTM read, write, update, and retrieval contracts.
- How the Transformer and DTM exchange signals.
- Memory serialization and persistence format.
- Evaluation metrics for retrieval quality, memory usefulness, and generation quality.

## Engineering principles

- Keep DTM architecturally separate from the Transformer.
- Do not label a stub or placeholder as a complete DTM implementation.
- Preserve checkpoints before any training or migration that could overwrite them.
- Prefer measured evaluation over judging progress from a few generated samples.
- Avoid sustained full-load local CPU training without explicit thermal and stability checks.
