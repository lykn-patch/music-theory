---
arc: arc01-core-theory
status: active
version: 1.1
depends-on: []
---

# Core notation, realization and parsing

## Capability

A consumer imports a real Lykn library and can retain written pitch identity, compute signed sound and checked MIDI, name intervals, construct/realize chords and scales and parse the source grammar. The outputs preserve spelling/register/ordering/error distinctions. This is the first useful musical capability in Project01, not a toolchain-only or evidence-only arc.

Destination: `release/0.1.x`, with package source proposed under `packages/music-theory/`. Consume pinned mt-rs 0.7.0 note/interval/chord/scale and their public tests; consult [design](../design.md) and the post-merge Lykn 0.6 guides/compiler. The roadmap intentionally keeps later detailed slice plans and prompts uncreated until ready.

## Proposed slices

| Slice | Usable result | Prerequisite and proof spine |
| --- | --- | --- |
| 01 spelled-pitch-and-sound | Actual package/build/test entry plus Pitch/Note constructors, explicit equality, signed sound, whole-token pitch/MIDI parsing and finite conversion | Resolve Result/wrong-primitive/ownership and parser-coordinate design; preserve Cb4/B3 distinct identity at sound59, B#4/C5 at72, C4=60 and C-1 MIDI0; accidental/octave boundaries, full-token rejection, production-stripped invariant controls; clean import consumer |
| 02 intervals-and-spelling | Interval vocabularies, compound/simple/invert and upward/downward note production with source spelling and errors | Accepted slice01; complete 0..24 table, augmented4/diminished5 letter distinction, compound cases, zero-step identity and written-octave failure; no partial successful sequences |
| 03 chord-realization | Chord kind/root/inversion, ordered PCs, notes, recognition, supported updates and validated wire/formatting | Accepted01/02; C-major first inversion E4/G4/C5, root recipe versus physical gaps, bounded spelling, default/fallback kinds, cache rebuild and forged-wire rejection; consumer imports public facade |
| 04 scales-and-recognizers | Scale/mode/key-signature vocabulary, both directions, ordered realization, atomic changes and prefix recognizers | Accepted01/02 and Chord inputs used by key-signature helper; all 9 ScaleTypes/14 Mode variants and compatible patterns, descending melodic minor, high symbolic registers, origin-aware Unicode prefix ranges, stale wire cache and failed-update immutability; compose complete musical task |

Sizing remains provisional. Check actual implementation/test/read scope against contributor context headroom before opening each slice. Shared circular source references (Pitch contextual spelling, Scale recognition, KeySignature/Chord policy) need one resolved module dependency plan: pure constants/enum tables should not import higher-level realization at module initialization. Later helpers can be completed with their owning capability; list any temporarily missing entry explicitly, never claim full Arc01 at Slice01.

Every opened slice gets slice-plan.md, ledger.md and cc-prompt.md before CC starts. Prompts must contain source-inspected recipes, reading manifest, concrete error/ordering rules and discriminating expected results. None is issued here. The first slice remains held for the guide merge and design readiness, while source reading/planning continues.

## Composition and exit

Demonstrate a public consumer parsing/constructing spelled material, generating registered notes, naming intervals and deriving PCs/MIDI without collapsing those views. Preserve source policy examples such as first inversion recipe [4,3] versus realized E4/G4/C5 sounds [64,67,72], the C# Ionian terminal B# crossing, and a failed incompatible Scale update leaving the old value usable. Standalone docs and public exports must work from generated package output, not only private functions.

Reconcile all core source/test/map entries and any explicit API adaptations, both build modes, numeric/alias controls, validated versus passive wire records and output adapter errors. Independent review is required before row closure. New language guide findings stay in the existing project notes with their observed revision and post-merge recheck; no concurrent guide editing.

## Version history

- 2026-12-12 v1.0 — Four proposed usable core slices from the actual note/interval implementations, complete source declaration survey and library manual. This is a design draft; no slice open set or implementation is dispatched and no acceptance is claimed.

## Autonomous execution authority and current preflight

2026-12-12 Operator explicitly authorized this whole arc and selected OpenAI CDC gpt-6.1-sol/high and CC gpt-6-luna/high. Root owns Git/index and toolchain custody. Source `.worktrees/release-0.1.x`/release/0.1.x; planning `.worktrees/planning`. The initial draft no-dispatch limit is superseded, while actual first-prompt design/toolchain readiness remains required. Stop after independently gated arc close/retrospective; do not open Arc02 execution.

Every CDC initial/corrective prompt must apply the complete detailed notes and cite the relevant sections/G/D decisions, actual current source/tests and language guidance. This standing instruction is recorded in AGENTS.md. Selected CDC owns concrete prompt design, CC implementation handoff and independent slice review. A fresh selected Sol6.1/high context must gate CDC's final arc composition assembly; Root does not invent independent acceptance.

No remote push or package release is authorized. Preserve concurrent language documentation work. Use a pinned toolchain/guidance snapshot and record subsequent drift, rather than building against a changing sibling checkout.

- 2026-12-12 v1.1 — Operator authorized Arc01 Autonomous Mode and the two selected role configurations. Mandatory detailed-notes use is now standing prompt-authoring policy; toolchain/design readiness is being resolved before the initial assignment.

## Current dispatch and explicit partial-module ownership

2026-12-12 CDC `/root/lykn_arc01_cdc` completed first-slice author readiness against current source and the full detailed notes. Slice01 open set: `slice01-spelled-pitch-and-sound/`; active initial assignment cc-prompt.md, awaiting Root planning commit before selected CC dispatch. Source baseline bf1b464; stable toolchain99a09c7f and Deno2.9.6. Binding design appendix resolves current interface choices; source/test loader custody passes CC -> CDC sequentially.

Slice01 supplies basic Note/Pitch values/parsers. To preserve every source capability without premature dependency cycles, Slice02 owns interval-dependent Pitch operations; Slice03 owns generic Notes formatting/output plus shared raw JSON entry-preserving reader and Pitch/Note/Interval/Chord adapters; Slice04 owns mode/direction contextual Pitch, KeySignature and Scale adapters. This is explicit sequencing, not a capability reduction. Remaining proposed slice sizes will be checked before opening. Arc ledger A01–A06 remains open; final independent Sol6.1/high review gates CDC composition assembly.

- 2026-12-12 v1.2 — First open set prepared; resolved interfaces/pinned SDK and explicit shared helper/wire ownership replace earlier readiness holds. No delivery accepted yet.

2026-12-12 dispatch: CC actual context `/root/lykn_arc01_cdc/lykn_core_cc` (OpenAI gpt-6-luna/high), issued initial Slice01 prompt from planning742977330d46991e0a5aa86c70503b468abe3f5a. Source/loader custody is CC until explicit return; Root retains Git/index ownership.
