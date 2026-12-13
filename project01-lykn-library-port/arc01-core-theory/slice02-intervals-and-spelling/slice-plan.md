---
slice: slice02-intervals-and-spelling
status: closed
version: 1.2
depends-on: [slice01-spelled-pitch-and-sound]
---

# Intervals and written motion

Deliver the complete interval vocabulary, raw/canonical construction, written interval naming and upward/downward symbolic note production through the public package. A consumer can retain an unusual spelling on a zero step, transpose by full compound sound distance, and distinguish a failed written representation from MIDI range.

Source destination is release/0.1.x at cda02037e9e2c7426da62d1c281e96e67b10467c. Rust baseline b5fc62a80ecf242abe8596e52b31655f44e3589a. CDC /root/lykn_arc01_cdc02 (OpenAI gpt-6.1-sol/high) prepares and independently reviews; fresh CC OpenAI gpt-6-luna/high implements (actual identity recorded at dispatch). Root exclusively owns Git/index/commits and SDK setup. One active source writer; CC owns source/build/test loaders until explicit return, CDC thereafter. Autonomous endpoint remains Arc01, no Main integration or remote action.

## Scope and resolved design

Own interval/mod.rs and errors.rs, all three interval test files, and Pitch transpose_up/down/from_interval/from_interval_down. Canonical table covers0..24; raw interval metadata is independently valid and is never canonicalized by its factory/simple identity. Full APIs, exact implementation recipe and oracles are in cc-prompt.md. Contextual Pitch remains04; raw wire and Note/Interval/Chord error displays remain03. Those explicit later owners are not waived.

Binding API adaptation: make-interval takes an untyped options object {semitoneCount,quality,number,step}; fields checked in that order, step is required and null models None. Vocabulary is frozen ordered string arrays consistent with existing letters/symbols. Fallible ingestion returns shared Result and InvalidInput; ordinary queries retain persistent TypeError misuse guards. Interval.InvalidInterval has {tag:"InvalidInterval",family:"Interval"}; display is03-owned. Other Note error records remain unchanged. Sequence production accepts any iterable (source IntoIterator) and returns frozen Array<Note>; from-semitones accepts an array (source slice). Query misuse throws, expected production errors return Err without partial notes. Pitch motion aliases share one implementation in interval.lykn to avoid low-level import cycles.

## Author readiness and sizing

CDC loaded complete current notes129lines, design76, project plan96/ledger15, complete arc plan/ledger; complete accepted source4modules,3tests/example/README and Slice01 review/retro. Read complete Rust interval527/errors16/test_interval475/test_compound96/test_between139 and exact Pitch85–128/199–242. Required-data inspected154row source-map interval/note projection; original survey flags are not upgraded. Read stable SDK skill (recovered200–345), philosophy principles and remainder/host contract, scoped language sections recorded in prompt; actual setup inspected in ignored project.local.json. Framework sizing/layout/topdown/prompt-authoring/roles/autonomous/ledger/verification/review/validation rules applied. Earlier combined reads clipped output; recovered required extents before drafting. Nonrelevant chapters were not read in full.

Readiness: source-grounded, design-complete, guideline-applied, executable and falsifiable. The initial unmeasured20k–25kpacket/10k–15kimplementation estimate is historical and explicitly corrected below; it does not establish context fit. This is one domain module and focused test/example/doc increment. No new investigation or budget questionnaire. No unsupported toolchain/host claim.

## Verification and exit

Ledger S01–S06 must be independently reproduced on committed candidate. Run native build/test all tests, check/fmt/lint all owned Lykn, docs/example/dist. Compile every package source with strip into actual build paths, test, then explicitly restore normal compilation. Fresh staged public consumer verifies usable interval task; numeric/ownership/errors pass in both modes. Review complete changed files and intake/readback against actual sources and detailed notes. No raw runtime bypass or generated-output patches.

Durable artifacts default to artifacts/: execution.md records concise intake, actual command populations/failures, API mapping and source-backed readback; reviewer may keep a focused native probe only for an unmet behavioral verification need. First-class close/review/retro remain here.

## Assignment history

- Initial cc-prompt.md, 2026-12-12, predecessor none; issued at21ec55d, source9e6f798 returned by independent review for R01/R02/R03. Initialpass0; preserved.
- cc-prompt-iteration01.md, 2026-12-12, predecessor cc-prompt.md, bounded idiom/docs/close refinement1of5; CURRENT assignment on Root commit/dispatch, not yet accepted.

2026-12-12 dispatch: initial cc-prompt.md at planning21ec55d757fbdd8fc2edfc9184bd1aac7860dae2 issued to actual CC /root/lykn_arc01_cdc02/interval_cc, OpenAI gpt-6-luna/high fresh context. Assignment was ACTIVE at this historical dispatch. CC exclusively owned source/build/test/loaders until explicit return; CDC retains planning, Root all Git/index/setup.

## Author read-extent correction — 2026-12-12

CDC found a precise timing limitation in its own initial SDK-skill reading: the first combined output clipped the Bindings/Mutation middle, and the pre-issue recovery started at200; the remaining160–199 boundary was visibly reloaded only after21ec55d dispatch. Current160–210 read completes that gap, but does not retroactively establish complete required-full reading before authoring. Core/anti/value/type/function guide sections covering the same binding/cell/ownership rules were fully read before issue; issued behavior/recipe is unchanged. This procedural limitation belongs to CDC, not CC. Independent source review must still inspect actual use, and closing retrospective must evaluate the repeated truncation-boundary mechanism without inventing source rework. Earlier readiness wording is qualified by this correction.

## Sizing-estimate correction — 2026-12-12

The initial approximate20–25ktoken packet estimate was not measured and must not be treated as evidence of context fit. Fresh04author measured its actual selected full shared text/primary bodies/guides at roughly108.7ktokens using chars/4, before current product/ownopen-set/implementation/recovery; this is a rough04subtotal, not a measured02token count or selected-model capacity. Actual context capacity was not established. No retroactive fit claim follows. Future03/04CCmanifests must bound shared non-owning documents to complete exact relevant sections where governing rules permit; AUTHOR still reads complete current detailed notes/design/governingplans+ledgers and actual required source/guides, CCownprompt/plan/ledger remain full, all detailed musical/error/numeric/wire/ordering/ownership/oracles retained. Further usable source-backed re-slicing is preferred to omission. This corrects planning confidence, not the source acceptance standard; independent current candidate proof remains mandatory.

## Current independent review and assignment — 2026-12-12

Initial source9e6f798b998553190b9351ede725a08349aab970 RETURNED for R01sourceidioms/R02docs/R03namedbubbleup in cdc-verification.md after actual independent native20/0normal+stripped+restored, all11filegates/docscompile2/2/examples/dist and expanded3072casefreshstagedprobe. No musical defect found in checked scope. All6rows stayopen. Current assignment is cc-prompt-iteration01.md, issued at855e2d57; predecessor cc-prompt.md at21ec55d. Refinement1of5, initialhistorypreserved. Correction source allowlist ONLY interval.lykn andREADME.md; no CDCproductrepair. Corrected doerclose retains failed/nonconformingroutes and exact6rowwalk/bubbleup.

2026-12-12 v1.1 — Actual independent review returned9e6f798 after complete native/public proof; preserved iteration01 resolves mandatory idioms/accurate teaching/namedbubbleup, no musicalpolicy or APIchange. Author fullcurrentreads completed before correctiveprompt; CCsharednorms scoped explicitly to retain headroom without omitting contracts. Root commits TWOsourcepaths on correction, selectedroles/custodyunchanged.

2026-12-12 iteration01 dispatch: cc-prompt-iteration01.md issued from planning855e2d57e72d89767735a820e154dee89a8fc96e to sameactual /root/lykn_arc01_cdc02/interval_cc (OpenAI gpt-6-luna/high), refinement1of5. Sourcebaseline9e6f798clean, outputsNORMAL; SOURCEinterval.lykn+README.md and ALL sharedloaders transferred exclusivelyCC. RootGit/index/setup; CDCplanning/review. No current acceptance.

## Accepted close and current owners — 2026-12-12 v1.2

Independent CDC accepts `17625a663ff4ec32772dd947de62ab5fb9f751b5` after iteration01. All six unchanged criteria are done; complete CC close, review and mandatory retrospective are present. Native20 normal/actual-five-path stripped/explicit same-five-path normal restoration,3,072-case probe in each mode, all11 source gates, README3 compilation blocks with zero skips, examples, dist and fresh staged use were reproduced. Outputs are NORMAL and source clean. Initial RETURN, failures, nonconforming routes and reading/sizing limits remain preserved. A02 is done; other arc/project gates remain open. Root's exact planning close commit is pending.

Current v1.6 delivery placement supersedes historical later numbers:03 programmatic Chord;04 Chord recognition/Notes/Note-Interval-Chord error Display;05 KeySignature/context/vocabulary;06 Scale/recognition/errors;07 all six wires. No assigned02 scope is deferred. CDC owns planning/loaders after explicit CC release; Root owns all Git mutations. The next prompt requires complete current author readiness and a committed open set before fresh selected CC dispatch.
