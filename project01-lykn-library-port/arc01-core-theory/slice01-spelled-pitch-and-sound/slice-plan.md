---
slice: slice01-spelled-pitch-and-sound
status: active
version: 1.0
depends-on: []
---

# Spelled pitch and signed sound

A consumer imports the real package to construct exact spelled Pitch/Note values, compare identity separately from sound, parse complete pitches or maximal prefixes and obtain checked finite MIDI. Before: metadata-only source bf1b464823c21c0839d979b2a6bde492f7211e97. After: locally committed, independently accepted source on release/0.1.x, with normal native build/test and production-stripped invariants. No Main product integration or publication.

Authority and arrangement: Operator selected Arc01 Autonomous Mode, OpenAI CDC gpt-6.1-sol/high (`/root/lykn_arc01_cdc`), CC gpt-6-luna/high (actual context recorded on dispatch). CDC designs/reviews; CC alone writes source while active. Root owns Git/index/commits and pinned SDK setup. CDC resumes loaders only after CC return. Independent slice record is cdc-verification.md; fresh Sol6.1/high context gates later arc assembly.

## Scope and implementation contract

The binding contract is cc-prompt.md plus project design's `Arc01 binding interface decisions` (D01–D07/G01–G04), full porting notes and ledger. Package/API recipes and discriminating oracles live in the prompt. Scope: explicit shared Result; checked immutable Pitch/Note; A–G and21 PitchSymbol vocabulary; source byte conversions/letter distance; ASCII/Unicode display; signed absolute sound, written representation solver, finite MIDI conversion and textual parser; whole-token versus maximal-prefix parsing with dual-coordinate origin. Native package configuration, MIT notice, consumer/documentation and tests included.

Temporary partial-module ownership is explicit: interval-dependent Pitch operations belong Slice02; contextual direction/mode helpers and KeySignature belong Slice04; raw Pitch/Note/Interval JSON wire adapters and generic Notes formatting/output belong Slice03 alongside Chord. The first slice does not claim whole Note module or whole Arc01 parity. Full capability scope remains unchanged.

Durable evidence: artifacts/execution.md records CC intake/readback, exact commands/results/failures, API/export mapping and proposed row dispositions. Toolchain setup is pinned under /tmp/lykn-music-theory-toolchain-99a09c7f; preserve setup facts in that log without copying SDK payload. This evidence file is needed for handoff/reproduction. Do not prefill close/review records before work occurs.

## Author readiness

CDC read full113-line porting-notes.md; full project/design/ledgers and arc plan/ledger; all35 source-map rows with owner arc01; complete note/{errors,pitch,pitch_symbol,mod}.rs plus note/{test_note,test_pitch,test_pitch_symbol,test_enharmonic,test_notes_trait}.rs. Excluded dependent symbols are assigned above. Source revision b5fc62a80ecf242abe8596e52b31655f44e3589a; source checkout matches notes. Source branch bootstrap inspected clean. Complete native language skill, anti-patterns, core idioms, philosophy/host contract and prompt-authoring guide read; bounded relevant API/value/type/testing/structure/CLI chapters applied in prompt. Stable99a guides equal current release bytes. Framework sizing/layout/topdown and work-verification1/2 read. Native --help verified build lacks strip option; per-file native compile strips library while native test leaves built library untouched. The explicit factory sketch compiled and ran via native Lykn; failed first prototype syntax/config attempts were corrected, not library evidence. SDK native build/dist/new/run/test smoke is Root-attested setup only.

Source-grounded, design-complete, guideline-applied, executable, falsifiable and coherent readiness: achieved for this bounded delivery. The test-loader overlay uses testing DIST directory and lang built mod.js FILE; literal runtime directory link failed in Root smoke and is not prescribed. No material interface issue is left for CC. CC may challenge a source mismatch before dependent edits. Author packet estimate: about35–45k tokens including required language/source reading, leaving implementation/refinement headroom in a normal128k context; split if actual intake shows otherwise, preserving every obligation.

## Verification and exit

Ledger rows S01–S06 stay open until CDC independently inspects source/intake, reproduces meaningful tests through public exports, reruns native checks and both output modes, and walks source capabilities. Build/test output directories are owned by this slice; shared SDK cache is not cleaned. CC requests a Root commit with exact allowlist and returns custody before CDC review. Close requires a real closing report, cdc-verification.md and Autonomous CDC retrospective; then bubble to Arc01. Operator's arc endpoint and external-action gates remain.

## Assignment history

- 2026-12-12 initial `cc-prompt.md`: active on issue; no predecessor. Implements ledger S01–S06. CC actual context pending dispatch. No corrections issued.

Current assignment: cc-prompt.md.
