---
arc: arc01-core-theory
status: active
version: 1.3
depends-on: []
---

# Core notation, realization and parsing

## Capability

A consumer imports a real Lykn library and can retain written pitch identity, compute signed sound and checked MIDI, name intervals, construct/realize chords and scales and parse the source grammar. The outputs preserve spelling/register/ordering/error distinctions. This is the first useful musical capability in Project01, not a toolchain-only or evidence-only arc.

Destination: `release/0.1.x`, with package source proposed under `packages/music-theory/`. Consume pinned mt-rs 0.7.0 note/interval/chord/scale and their public tests; consult [design](../design.md) and the post-merge Lykn 0.6 guides/compiler. The roadmap intentionally keeps later detailed slice plans and prompts uncreated until ready.

## Capability slices (01 accepted; later open sets not yet issued)

| Slice | Usable result | Prerequisite and proof spine |
| --- | --- | --- |
| 01 spelled-pitch-and-sound | Actual package/build/test entry plus Pitch/Note constructors, explicit equality, signed sound, whole-token pitch/MIDI parsing and finite conversion | Resolve Result/wrong-primitive/ownership and parser-coordinate design; preserve Cb4/B3 distinct identity at sound59, B#4/C5 at72, C4=60 and C-1 MIDI0; accidental/octave boundaries, full-token rejection, production-stripped invariant controls; clean import consumer |
| 02 intervals-and-spelling | Interval vocabularies, compound/simple/invert and upward/downward note production with source spelling and errors | Accepted slice01; complete 0..24 table, augmented4/diminished5 letter distinction, compound cases, zero-step identity and written-octave failure; no partial successful sequences |
| 03 chord-realization | Chord kind/root/inversion, ordered PCs, notes, recognition, supported updates and validated wire/formatting | Accepted01/02; C-major first inversion E4/G4/C5, root recipe versus physical gaps, bounded spelling, default/fallback kinds, cache rebuild and forged-wire rejection; consumer imports public facade |
| 04 scales-and-recognizers | Scale/mode/key-signature vocabulary, both directions, ordered realization, atomic changes and prefix recognizers | Accepted01/02 and Chord inputs used by key-signature helper; all 9 ScaleTypes/14 Mode variants and compatible patterns, descending melodic minor, high symbolic registers, origin-aware Unicode prefix ranges, stale wire cache and failed-update immutability; compose complete musical task |

Sizing remains provisional. Check actual implementation/test/read scope against contributor context headroom before opening each slice. Shared circular source references (Pitch contextual spelling, Scale recognition, KeySignature/Chord policy) need one resolved module dependency plan: pure constants/enum tables should not import higher-level realization at module initialization. Later helpers can be completed with their owning capability; list any temporarily missing entry explicitly, never claim full Arc01 at Slice01.

Every opened slice gets slice-plan.md, ledger.md and cc-prompt.md before CC starts. Prompts must contain source-inspected recipes, reading manifest, concrete error/ordering rules and discriminating expected results. Historical v1.0 hold is superseded: Slice01 was issued, repaired and accepted as recorded below. Later open sets still require complete author readiness; no remaining prompt is issued here.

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

## Historical v1.2 dispatch and explicit partial-module ownership

Historical v1.2 pre-dispatch cutoff: CDC `/root/lykn_arc01_cdc` completed first-slice author readiness against current source and the full detailed notes. Slice01 open set: `slice01-spelled-pitch-and-sound/`; initial assignment cc-prompt.md awaited Root planning commit at that time. Source baseline bf1b464; stable toolchain99a09c7f and Deno2.9.6. Binding design appendix resolves current interface choices; source/test loader custody passes CC -> CDC sequentially.

Slice01 supplies basic Note/Pitch values/parsers. To preserve every source capability without premature dependency cycles, Slice02 owns interval-dependent Pitch operations; Slice03 owns generic Notes formatting/output plus shared raw JSON entry-preserving reader and Pitch/Note/Interval/Chord adapters; Slice04 owns mode/direction contextual Pitch, KeySignature and Scale adapters. This is explicit sequencing, not a capability reduction. Remaining proposed slice sizes will be checked before opening. Arc ledger A01–A06 remains open; final independent Sol6.1/high review gates CDC composition assembly.

- 2026-12-12 v1.2 — First open set prepared; resolved interfaces/pinned SDK and explicit shared helper/wire ownership replace earlier readiness holds. No delivery accepted yet.

2026-12-12 dispatch: CC actual context `/root/lykn_arc01_cdc/lykn_core_cc` (OpenAI gpt-6-luna/high), issued initial Slice01 prompt from planning742977330d46991e0a5aa86c70503b468abe3f5a. Source/loader custody is CC until explicit return; Root retains Git/index ownership.

## Current child close and continuation custody — 2026-12-12

Slice01 is **closed and independently accepted** at cda02037e9e2c7426da62d1c281e96e67b10467c. Initial c116a1e review failed Unicode scalar-prefix behavior and returned R01–R03; cc-prompt-iteration01.md at planning3b37b75 repaired it. Native14 tests pass normal/stripped, exact public Unicode/coupled probe passes both modes and a fresh staged consumer, docs1/1/native gates/example/dist pass. Current package outputs are restored NORMAL. Review/retrospective and all6 slice dispositions are in slice01-spelled-pitch-and-sound/. Arc A01 is done; A02–A06 remain open. No whole-arc acceptance yet.

Root will dispatch a **fresh OpenAI gpt-6.1-sol/high CDC** for remaining02–04 and final Arc01 assembly under unchanged Operator authority. Reason: accumulated complete source/language/prompt/review reading consumed this CDC context; preserve headroom without narrowing the library. Current CDC actual context /root/lykn_arc01_cdc, CC /root/lykn_arc01_cdc/lykn_core_cc (gpt-6-luna/high). CC returned all source/loader custody, then stayed idle. After Root's exact planning close commit/current handback, current CDC stops all source/planning/loader mutations. Root alone handles Git/index/commits/worktree/setup; replacement records its actual identity before edits and owns planning. It may use a fresh gpt-6-luna/high CC per bounded slice, ONE concurrent source writer, never CDC source repair. No iteration reset: Slice01 ended iteration1 of5; future slices start their own recorded history.

Replacement preflight: verify worktrees/clean source cda02037 and actual planning close SHA; read source/planning AGENTS, complete updated notes/design/project+arc plans/ledgers, prior Slice01 review/retrospective, relevant full source-map projections and actual current source/tests before every initial/corrective prompt. This CDC read all15 Arc01 production/20 test files at b5fc; that historical read does not substitute for the replacement's own complete relevant read. Source-map flags remain original survey cutoff. All issued prompts remain immutable; corrections numbered siblings. Estimate complete intake plus implementation/test/refinement size before opening a slice; if03/04 exceeds a context, revise arc breakdown with every obligation assigned and recorded rather than omit wire/output/APIs or tiny-demo coverage.

Pinned native toolchain source99a09c7f66f595b3b1135d328475b50b3e6c1a5c at /tmp/lykn-music-theory-toolchain-99a09c7f/source; CLI build/debug/lykn0.6.0 and runtime/deno2.9.6 under the same root. For every subprocess prepend build/debug and runtime to existing PATH and set DENO_DIR to that root's deno-cache. Metadata/toolchain.json records exact checksums/setup including failed literal runtime link. SDK already built/dist; do not restage it concurrently with loaders. Ignored source project.local.json has testing macro DIST directory, jsr:@lykn/lang built mod.js FILE, and exact absolute source target/lykn/packages/lang/mod.js -> same runtime FILE for docs. Native lykn operations only; no Node/raw-Deno bypass, generated JS edits or SDK mutations. See README and Slice01 evidence. Default sandbox launch failure is app writable-root symlink; reviewed scoped require_escalated commands worked without global config changes.

No guide-merge completion was notified at this cutoff. Leave concurrent language source/guides untouched, use pinned snapshot guidance; reconcile notified changes before dependent reliance. Deno/staged consumer establishes no Bitwig host compatibility. No registry package/publication claim; local @lykn/music-theory0.1.0 remains provisional. No Arc02/Main integration/push/release.

## Remaining concrete source contracts (readiness starting point, not issued prompts)

These carry observations from complete pinned b5fc source/tests and the detailed notes into the next author. Reinspect exact bodies and test expectations before recipes; do not infer more capable theory than source. All factory/query/error/ownership/ordering rules inherit binding D01–D07/G01–G04. Future shared helpers must retain ordinary invariant checks after stripping and avoid cycles/host globals.

### Slice02 — intervals and written motion

Own complete interval/{mod.rs,errors.rs}, tests test_interval/test_compound/test_between, and deferred interval-dependent Pitch/Note functions. Raw Interval is passive metadata: semitone_count u8 plus independent Quality (5), Number (15) and optional Step (3); its checked raw factory must not canonicalize inconsistent metadata. Canonical from_semitone covers 0..24: 0 P1; 1 m2/Half; 2 M2/Whole; 3 m3; 4 M3; 5 P4; 6 d5/Tritone; 7 P5; 8 m6; 9 M6; 10 m7; 11 M7; 12 P8. Values 13..24 use compound number/derived quality but Step None. from_semitones([]) fails; to_notes(root,[]) succeeds root-only. Preserve validation order and no partial successful sequence.

simple returns raw metadata unchanged for count <=12; compounds reduce to canonical intervals with nonzero multiples ->12 (24->12,25->1,255->3). invert(12)->12, invert(24)->0, otherwise canonical((12-sc%12)%12), e.g. 255->9. between combines letter distance and PC delta: F->B is augmented fourth versus F->Cb diminished fifth, both 6 semitones. Inspect perfect/major-kind wrap cases and invalid differences. Format P1/P8 as "1", d5/A4 as "T", others quality plus number; keep all enum displays.

Zero-step note motion returns original unusual spelling/register (C+13 at octave7). Nonzero motion changes signed sound by the FULL raw count, chooses canonical sharp target PC then the written solver, without MIDI gating. C0 down1 -> UnrepresentableNote B,target11; C0 down12 -> C,target0; B255 up1 -> C,target3084; Cb0 up1 -> C0,sound12; B#4 down1 -> B4,sound71; C100 down raw255 -> A78,sound957. Reverse production reverses interval order then subtracts: C4 with [7,5] -> C4,G3,C3. Preserve caller arrays and failure identity. Pitch interval/transposition helpers reduce modulo12 and canonicalize; mode/direction variants remain04. Error Display is03-owned; preserve structured causes now.

### Slice03 — chord, raw wires, Notes output and errors

Own complete chord/{mod,errors,number,quality}.rs, all6 chord tests, Notes trait/tests and shared raw Pitch/Note/Interval/Chord JSON adapter. Carry all8 qualities ×6 numbers, exact48 source recipes, all24 recognition patterns, enum displays and equality. Suspended extensions beyond explicit Seventh fall back to the base triad while metadata retains number. MajorSeventh/Seventh quality interactions, Diminished/HalfDiminished MajorSeventh [3,3,5], and thirteenth recipes with repeated PCs need actual source tables. Programmatic inversion validates raw u8 then normalizes modulo actual tone count; wire rejects out-of-range. Immutable with* APIs rebuild caches atomically; failed changes retain the old usable value.

The adjacent recipe stays in root position under inversion. Spelling preserves exact root, uses desired source letters and nearest ±12 difference, retaining only absolute accidental <=1 before canonical fallback: D# major -> D#,G,A#. Realization rotates spelled targets, anchors the first inverted spelling at stored written octave, translates and adds octaves until strictly ascending. C first inversion E4/G4/C5 has sounds [64,67,72] while recipe stays [4,3]. Ab minor first inversion octave0 gives Cb0/Eb0/Ab0, sounds [11,15,20]; C# major seventh includes B#4,sound72. B major octave255 returns nested Note failure D#,target3087 although PC query succeeds. Port full G major ninth inversion oracles from owned tests.

from_string removes ALL commas, then Rust split_whitespace and complete-token parsing; fewer than2 notes -> InvalidNote("need at least 2 notes"). Equal-PC adjacent upward gap is12 rather than0. Thus "C,E,G" becomes invalid CEG but "C, E, G" works; E G C has unknown recipe [3,5]. identify tries roots in supplied order, sorts relative PCs stably and uses the first input PC as bass; retain all candidates/order and distinguish exact spelled slash matching. Verify source augmented-root ambiguity rather than replacing it with generic set recognition. Quality helpers anchor after Rust whitespace and trim_end, with partial maj/min captures. Number helper searches unanchored with priority Triad/MajorSeventh/Seventh/Ninth/Eleventh/Thirteenth, rather than earliest match: "ninth seventh" -> Seventh. Composed parsing takes root prefix then quality suffix; extension search is only after recognized quality and before first slash; unknown quality defaults Major/Triad. Csus2 -> C# Major Triad, while "C sus2" -> Suspended2. Slash is trimmed u8 (verify Rust's leading+ behavior) normalized modulo, or an exact spelled-tone prefix; trailing text is tolerated. C/G trailing -> inversion2, C/Fb ->0, /7->1, /255->0, /256->0. Preserve all actual fallback quirks.

Strict Chord wire fields root,octave,intervals,quality,number,inversion are required. Compare FULL Interval metadata cache, reject unknown/duplicate fields and require wire inversion <=tone_count-1. Passive Pitch/Note/Interval have distinct unknown/optional rules. Apply design/notes refinements: opaque number lexemes; decimal/exponent/-0 rejection for known integers; escaped duplicate keys; optional Step/Mode; serde struct sequences and singleton enum objects. Before dispatch settle exact accepted forms/field order, JSON surrogate validity and error channel using discriminating Rust fixtures. Do not restrict parity to encoder round trips.

Notes adapter: zero-argument producer -> Result<Array<Note>>; produce and format before sink; no sink call on Production failure even when its cause resembles I/O; exactly one sink call with successful text; distinct Output failure retaining exact cause. Settle the synchronous sink Result convention before prompt. Own explicit Note/Interval/Chord error Display equivalents and nested causes; source messages must survive rather than generic stringify. Same-named future Scale errors need separate family/routing; Slice01 Note tags remain compatible.

### Slice04 — complete scales, key signatures and recognizers

Own complete scale/{mod,errors,mode,scale_type}.rs, all5 scale tests, note/key_signature.rs with its649-line test, and deferred contextual Pitch helpers. All9 ScaleTypes,14 Modes and2 Directions are owned. None is allowed for every type; seven diatonic modes only for Diatonic; named non-diatonic modes only for their own type; Octatonic accepts None only. Full 9×15×2 compatibility matrix:46 accepted,224 typed IncompatibleMode failures. Preserve all exact patterns/diatonic rotations and the distinct descending melodic-minor recipe. Descending traversal reverses stored steps then subtracts. PCs include terminal tonic PC; absolute_intervals uses ascending prefix distances of stored recipe and excludes final12 even for Descending. Physical solver failure is separate from symbolic PC queries; immutable pattern replacement is atomic.

Scale identify loops canonical tonic PC0..11 then Mode enum order, uses14 mode-backed patterns (no Octatonic None), tests subset membership by PC set and stable sorts ONLY by cardinality. Preserve ties/duplicate identities; empty ->[]. Recognizer priority: anchored Ionian; then unanchored HarmonicMinor/MelodicMinor/PentatonicMajor/PentatonicMinor/Blues/Chromatic/WholeTone; then anchored Aeolian/Dorian/Locrian/Mixolydian/Phrygian/Lydian. trim_end preserves original origin. Use explicit Rust whitespace, since JS \s differs. "junk blues harmonic minor" -> HarmonicMinor; "junk dorian" errors; "C nonsense blues" is valid Blues while nonsense Dorian errors. Preserve partial maj/min and each suffix's own origin, with unrelated supplementary-scalar controls. Composed Scale trims once, parses root prefix then mode suffix, octave4; root failure maps Scale InvalidRegex, no mode maps ModeFromRegex.

KeySignature carries raw tonic and optional Mode without ScaleType compatibility. forChord Minor/Diminished/HalfDiminished -> Aeolian, otherwise None. Relative-major offsets: Aeolian/HarmonicMinor/MelodicMinor/Blues/PentatonicMinor +3; Dorian -2; Phrygian -4; Lydian -5; Mixolydian -7; Locrian -11. For ambiguous PCs1/6, prefer sharps when tonic accidental >0 or accidental >=0 on natural G/D/A/E/B. Preserve exact14 major-key spelling tables C,G,D,A,E,B,F,Bb,Eb,Ab,Db,Gb,F#,C#: stored diatonic spelling first, chromatic fallback by source context. Do not invent theoretical key tables. C# Ionian retains E#/B#4,sound72; Gb Ionian has Cb5,sound71. Contextual Pitch has a SEPARATE mode-PC-flat policy: Dorian3/10; Phrygian1/3/8/10; Mixolydian10; Aeolian3/8/10; Locrian1/3/6/8/10; Lydian sharps; None+Descending flats; other named modes default sharps. It does not substitute KeySignature policy. Keep vocabulary pure and contextual module below Scale to avoid cycles.

Strict Scale wire fields tonic,octave,scale_type,mode(required even when null),intervals,direction: verify complete derived cache; reject unknown/duplicate fields. Equivalent None/Ionian or diatonic direction recipes can be valid; stale melodic-minor direction fails. Passive KeySignature may omit mode. Extend source error Display and nested cause. Whole-core export/map walk must account for every temporarily deferred function from01/02.

## Remaining arc gate

After accepted child02–04 (or explicitly revised bounded breakdown), independently demonstrate a useful fresh public staged task across spelled parsing, intervals, Chord/Scale realization/updates, key signatures, finite MIDI and output/wire failures. Passing child tests alone cannot closeA05/A06. Reconcile all35 core map rows, APIs/errors/displays/enum vocabularies/serde/output, all findings and requiredchild retrospectives. CDC prepares actual arc close/retrospective only when warranted; Root obtains **fresh selected Sol6.1/high independent composition review** of assembly before acceptance. Final arc rowwalk/bubbleup updates project while later arcs remain open; report at the Arc01 endpoint, no Arc02 execution.

- 2026-12-12 v1.3 — Slice01 closed after actual failed/repair cycle; current body/status/version supersede historical readiness/dispatch cutoffs. Record scalar negative control and SDK/docs lessons, complete remaining source contracts/wire/error owners, fresh same-setting continuation/custody and mandatory arc gates. Child: Slice01; reason: preserve exact obligations and context continuity without capability loss.

## Current continuation and Slice02 — 2026-12-12

CDC /root/lykn_arc01_cdc02 (OpenAI gpt-6.1-sol/high) owns planning; Root retains Git/index/setup. Baseline planning ac5cf063 and accepted clean source cda02037 verified. Complete current governing text and relevant actual source loaded; Slice02 open set is slice02-intervals-and-spelling/. Recipe preserves raw/passive metadata, canonical25row table, physical full-count motion and modulo Pitch motion separately. CC remains fresh gpt-6-luna/high, actual context recorded at dispatch; source/loader custody then transfers exclusively CC until returned. Parent A02–A06 stay open.

- 2026-12-12 v1.4 — Fresh selected CDC continuation prepares Slice02; routine source-backed options/iterable/error-family choices documented, all original capabilities and final gate retained.
