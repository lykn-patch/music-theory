# Reading notes for the full Lykn library port

Initial pass: **2026-12-12**, Sofie/Codex, preparing design with Duncan. These notes seed the project/arc plans and later CDC/CC assignments. They do not record a completed port, whole-source re-audit, independent review or accepted implementation design.

## Decisions supplied by Duncan

- New repository: `/Users/oubiwann/lab/lykn/music-theory`. Create Main, release/0.1.x with `.worktrees/release-0.1.x`, and orphan planning with `.worktrees/planning`.
- Follow collaboration-framework; start with Lykn idioms/anti-patterns and Rust source reading before implementation planning.
- Initial release aims at **full library capabilities**, not a controller-specific subset. The Rust CLI is a separate scope decision.
- Use language `/Users/oubiwann/lab/lykn/lang`, book `/Users/oubiwann/lab/lykn/book`, Rust reference `/Users/oubiwann/lab/music-comp/mt-rs`.
- Bitwig context: `/Users/oubiwann/lab/music-comp/bitwig-oth/.worktrees/planning/`. Its index points to the separate `/Users/oubiwann/lab/lykn/bitwig` working reference.
- Lykn 0.6.0 is pending book/docs review. Guide errors may be real and fixes are in scope. A concurrent workstream is merging remaining docs improvements into release/0.6.x; Duncan will report completion. **Do not edit those guides concurrently.** Recheck findings after its handback.

## Pinned inputs and custody

| Input | Observed identity | Use and limit |
| --- | --- | --- |
| Rust reviewed release | `b5fc62a80ecf242abe8596e52b31655f44e3589a`, release/0.7.x and 0.7.0 tag peel | Behavioral/reference baseline; source checkout Main `64794851ef1695c578edf6b299847b4b0da99885` adds only README badge maintenance |
| Lykn language Main | `12afe1c7c7c8acaabce5b7b75e0df19f3b3fb6ec` | Supplied guide path; clean checkout, not latest pending 0.6 docs |
| Lykn language release/0.6.x | `82f1b65b92529979afd6c624183912ca31453927` | Current 0.6 compiler and updated guide comparison; not a released/fully reviewed 0.6.0 claim |
| Lykn book | `6fefa869081dfebccfd63add862684916b04ce5a` | Explanatory context; book path is linked to its existing checkout; no move or writes |
| Bitwig OTH planning | `3a9b9cb5d650c4b35a7e86f34f157a590cf6908b` | Product context and explicit project boundaries; visualiser/CLAP work not imported here |
| Generic Bitwig working reference | `72d043be61817db0099faa7ea92d7d7fff5635bb` | Local skill plus guides09/10; historical host statements remain versioned observations, not newly checked running-host facts |
| New library bootstrap | `2486b74` | Main/release initial metadata only; no Lykn library implementation |

No sibling refs, indexes, source files or worktrees were changed. A pinned compiler was built **offline**, with output solely in `/tmp/lykn-music-theory-toolchain-20261212`, for language-guide investigation. No global installation. Deno and an installed Lykn CLI were not found on PATH; Rust/Cargo were available. The locally built compiler reports 0.6.0. No Lykn test DSL or in-host run is claimed.

The app's default sandbox could not start because its supplied writable visualization root includes a symlinked `.codex` component. Read/setup commands used the reviewed alternate execution path. No Codex configuration edit or trust-policy change was made. This setup issue does not indicate a Lykn/compiler defect.

## What was actually read or queried

- Completely read language Main `docs/guides/01-core-idioms.md` (1357 lines) and `09-anti-patterns.md` (1117 lines), recovering contiguous sections after clipped initial output. Compared relevant release/0.6.x changes; anti-pattern guide has no diff at this cutoff. Full current release guide re-reading is due after the pending merge, not falsely asserted here.
- Read language AGENTS.md completely. Read the current release Lykn skill's introductory/toolchain/routing sections, host-contract v2 completely and philosophy through the initial principles/implications. Topic sections sampled: type checks/domain constraints/numeric guards, test imports and test-file layout, project structure/package roots, CLI compilation/build/test/permissions. Other guide chapters and remaining sections are **not fully read**. This is an initial design pass, not a complete language-guide audit.
- Read book contents/navigation and the equality, dev/production assertion split and Option/Result sections. The whole book has not been read. Its claims are checked against the current language rather than adopted as compiler guarantees.
- Read Rust repository skill/router and manual guides01–05,07–09; guide06's physical/group/graph/centrality portions were recovered in bounded reads. Figured-bass/counterpoint guide10 was sampled and source contracts inspected. CLI/release guides11–12 are references for future scope, not fully read this pass.
- Surveyed **all 67 production Rust files** by module/public declaration; they contain **12,536 lines including inline tests**. Inventory includes all **154 tracked member inputs**:67 source,73 tests/fixtures,12 example/data files, manifest and license. Read core Note production prefix, Pitch arithmetic/parser, Interval operations, PcStack validation/duality, PcChord/set and physical-carrier contracts, graph enumeration/adjacency/canonical wire, generic assignment, top-K recurrence and selected figured-bass/counterpoint/harmonization contracts. The whole 12,536-line corpus has **not** been read line by line; each implementation slice must inspect its complete source/test ownership before issuing a recipe.
- Read Bitwig OTH planning AGENTS/index/backlog, then its linked local Bitwig skill and Lykn-boundary/validation guides. These references explicitly distinguish a reconstructed installer-engine observation from an actual controller witness. No official-host refresh or live host test was performed in this pass.
- Loaded framework planning wayfinder, sizing/layout/confirmation/top-down and ledger discipline. Requested canonical layout already had Operator authority; no duplicate layout permission was required. Rust skill entry/routing is available; the earlier mt-rs audit's full Rust-guide reading is historical, not a fresh full reading in this porting pass.

[Source map](source-map.csv) is a reproducible inventory with reference hashes, source declaration locations and capability owners. Its `declaration-survey` label remains intentionally weaker than complete body review. Examples, test data, re-exports and metadata are not quietly omitted from the full port.

## Musical behavior that must survive the translation

### 1. Written identity is different from sound

Source: `crates/mt/src/note/{mod.rs,pitch.rs}` and `interval/mod.rs` at b5fc. Pitch carries A–G letter and i8 accidental; Note adds u8 written octave. Sound is `12*(octave+1)+natural+accidental`, evaluated before modulo or MIDI checking. Cb4 and B3 differ structurally but both sound59; B#4 and C5 both sound72. Core Note Display omits octave, so display is not a full wire representation. `parse_midi_pitch("C-1")` succeeds with0 although raw Note's written octave does not admit -1. OTH signed scientific root arguments are a separate domain.

`Interval::between` combines letter distance and chromatic modulo12, distinguishing F–B augmented fourth from F–Cb diminished fifth. Physical signed motion is another operation. Compound intervals cover up to24 semitones in the source factory. Note production can fail chosen written representation even before finite MIDI is relevant.

Port implications: explicit value equality; positive modulo; always-on integral/range guards; no automatic enharmonic normalization of stored Pitch; retain failed symbolic realization separately from failed MIDI conversion. Preserve exact source spelling limits, rather than promising fully theoretical double-accidental chord spellings where the source falls back.

### 2. Core patterns have ordered and cached meaning

Source: Chord/Scale public getters/setters, manual03 and owned tests. Chord recipe remains root-position adjacent intervals; first inversion C major yields E4/G4/C5 with sounds[64,67,72] while stored recipe stays[4,3]. A Scale's PCs include terminal tonic; descending melodic minor uses its distinct pattern. Atomic pattern updates leave the previous valid value unchanged on failure. KeySignature/context helpers participate in these policies and must not disappear because they are not top-level modules.

Recognizer policies are not universal notation validators: `Csus2` consumes C-sharp because `s` is an accidental alias; `C sus2` selects suspended2. Complete-token Pitch parsing differs from maximal-prefix helpers. C♯ has UTF-8 length4 but UTF-16 length2. A supplementary-plane 𝄪 is another control. Keep origin/range semantics explicit; no sharing offsets between coordinate systems or suffix strings.

### 3. OTH set, stack, scalar cycle and physical voices are four views

Source: `quintal/{types,stack,fiber,constructors}.rs`, quartal wrappers and manual05/06. CGDA stack[0,7,2,9] projects to sortedset[0,2,7,9], with physical[48,55,62,69] and scalar gaps[2,5,2,3]. A C fourth stack[0,5,10,3] projects to a different set[0,3,5,10]. Reversing the selected CGDA PC stack yields A–D–G–C upward modular[5,5,5]; physical descending[69,62,55,48] has signed[-7,-7,-7]. Altered quintal[6,7,8] dualizes to[4,5,6], not merely complementing without reversing.

Quintal and quartal canonical selections are independent; a selected-quintal dual is a third named policy. They differ on13 of228 legal sets. Witness[0,1,6,7] prevents perfect-stack symmetry from hiding it. Quartal re-exports do not change shared-type semantics. Scientific root4 gives C4=MIDI60; -1 retains MIDI0–11. Absolute-MIDI constructors are unchanged. Four ascending MIDI voices may share PCs; projection can then fail separately.

Raw step validation precedes modular accumulation. PC range precedes duplicates, which precede step checks. Check raw19 as illegal, never normalize it to7. Physical finite range/order, set projection and OTH legality are separate boundaries.

### 4. Finite topology and metadata have exact definitions

Graph enumeration examines all495 four-PC sets and retains228. Adjacency shares3 PCs and moves the other by±1 mod12, yielding600 undirected edges. Source graph metrics are diameter8/radius7/54 centers. Different metrics are not interchangeable: graph edges, positional MIDI L1, assignment optimum and normalized betweenness answer different questions. Brandes normalized scores divide the doubled sum by(227*226); preserve the0.7 normalization correction.

Graph HashMaps have no output order contract; several exported vectors do. Source-to-self count is1 only for a present vertex; absent-to-absent is0. Profiles exclude the source, giving227 destinations. Validated BaseSpace wire requires the exact indexed canonical graph, not any isomorphic reindexing. Passive distribution records have another ingestion policy.

All14 orbit mappings,56 requested rotations/52 canonical modes, named parent-template search/order/duplicate identities, exact unreduced coverage ratio and provisional clusters remain owned. Q777/Q877 gap-multiset collision is a truthful failed uniqueness hypothesis. Parent containment, region labels and functional pathways do not certify perception, adjacency or optimality. Quartal mode queries delegate to the same snapshots, not a newly inverted scalar theory.

### 5. General analysis and composition preserve their actual limits

General PitchClassSet normalizes byte values modulo12 and deduplicates; OTH PcChord rejects out-of-PC-range input. Set normal order uses the complete ascending-offset tie rule; prime form is a distinct T/I representative. All4096 PC subsets have an independent expected fixture, with41 implemented Forte labels across trichords/tetrachords. Do not silently expand the lookup or change conventions.

Harmony's common_tones retains the first argument's spelled Pitch values/order/repetitions despite membership by PC. Roman labels inspect root degree/kind, not complete chord containment; secondary relations do not prove resolution. P/R/L supports major/minor triads and resets some source metadata rather than preserving entire Chord identity.

Generic voice assignment compares signed sound, pairs sorted(sound,index) ranks and returns movements in original source order, preserving spellings. OTH harmonization validates all raw melody values before target arithmetic, then handles k0; finite unavailable placements differ from typed algorithm failure. Preserve candidate survivor order and colexicographic equal-cost paths. A short three-layer oracle can check exact optima independently. u64 costs and usize counts require a precise cross-language policy.

Figured bass retains numeric compound figures and accidental deltas, orders upper voices by figure number rather than sound, and can produce symbolic notes outside MIDI. Counterpoint is the documented five-predicate two-voice checker, not an unrestricted first-species teacher. Preserve diagnostic rule IDs/order and exact same-direction perfect-family checks. Their passive report wires do not become automatically certified calculations.

## Compiler observations and guide follow-up

Actual six compile invocations, exact source strings, emitted text, exit codes, warnings, compiler version/hash and build command are in [guide-probes.json](guide-probes.json). All compilation exits were0; emitted JS was inspected but not executed. No Node/Deno wrapper bypass was used to run the resulting programs. This is compiler-diagnostic work, not library implementation.

| ID | Reading claim or risk | Actual observed 0.6 output | Disposition |
| --- | --- | --- | --- |
| G01 | Core ID14/24 can read as enforcing deep immutability; anti ID15 also overstates elimination | `bind items` becomes const array; `items:push` remains a mutating method; no freezing/copy protection | Confirmed documentation overclaim against emitted code and anti ID14/17's correct caveat; recheck merged guides, then propose scoped wording changes |
| G02 | Core ID26 guard example supposedly exits on inactive/missing-email user | Each intermediate conditional emits `null;` and execution proceeds to toLowerCase/sendWelcome | Confirmed bad early-return example; after merge use actual explicit supported early control flow or a value-producing conditional; verify exact revised example before commit |
| G03 | Book Option/Result section promises automatic prelude availability | Standalone Ok42 emits only a free `Ok(42)` call; explicit type Result emits actual constructor definitions | Evidence of a book/compiler mismatch at this pinned invocation, not a completed all-entrypoint prelude audit; verify intended contract after merge, define/import explicit shared types if appropriate |
| G04 | Number annotation/contracts might seem sufficient for public domain checks | Dev output rejects nonnumber/NaN and emits precondition; stripped output is only return value | Intended language behavior, not a defect; this port needs ordinary persistent invariant checks and finite/integer checks beyond annotations |

Additional static documentation leads: core idioms repeats ID38 and uses some Deno guide links with filenames differing from the on-disk12-xx names; testing/CLI snippets include layout/output-validation language that conflicts with newer philosophy/skill guidance. These are **untriaged leads**, not a request to rewrite all guides. Do not broaden into a guide-audit project. The concurrent merge may already correct them.

## Consequential open decisions and next owners

| ID | Decision/input | Proposed direction and next owner | When needed |
| --- | --- | --- | --- |
| D01 | Public value factories, equality/ownership, result vocabulary and wrong-primitive channel | CDC resolves concrete compiled API examples with Operator; deep array invariants and typed cause preservation are required | Before Slice01 assignment |
| D02 | Prefix result coordinate and source-domain compatibility | Preserve origin/suffix and explicitly label UTF-8 versus UTF-16; do not expose an ambiguous numeric range | Before parser public API freezes |
| D03 | Exact u64/usize values, float behavior and JSON compatibility | CDC proposes BigInt/check/conversion policy from concrete source operations and actual host support; no silent Number truncation | Foundation policy before dependent API implementation |
| D04 | Bitwig target/version/loading and first-release host gate | Consume lykn/bitwig's actual witness; Operator decides whether0.1 release waits for it. Current reference is historical evidence only | Before packaging/compatibility promise; independent pure core can progress |
| D05 | Package identity, distribution registries and license notices | Select scoped name with Operator; retain MIT attribution for derived code; no scaffold license overwrite | Before package config stabilizes/publication |
| D06 | Rust CLI and runnable example/SMF application parity | Operator chooses separate application scope; retain all source/example/data inventory and useful library tasks regardless | Before final release scope is frozen |
| D07 | Incoming Lykn guide merge | Duncan supplies completion; Root checks actual ref/status/diff and rechecks G01–G04 without overwriting other work | Before implementation prompt reading manifest freezes |

These decisions do not block further authorized reading or draft planning. No implementation prompt is issued with them silently assumed. The current project roadmap is a concrete proposal for discussion, not approval of every interface choice. Later arc detail follows the framework's plan-late/plan-deep rule.

## Local setup validation

Self-checks reconciled all154 inventory paths/hashes,67 production files/12,536 lines, all15 open project/arc rows, local Markdown links, six captured compiler invocations and clean Main/release separation. Git's pre-commit whitespace check caught Python CSV's default CRLF line endings; these were normalized to LF and rechecked before the first planning commit. The failed check stopped the commit sequence; no remote operation occurred. These are preparatory self-checks, not independent port acceptance.

## Arc01 implementation readback and continuation — CDC 2026-12-12

This supplements, rather than rewrites, the initial 113-line survey above. CDC `/root/lykn_arc01_cdc` subsequently read the complete Arc01-owned 15 production and 20 test files at the same Rust b5fc baseline. The CSV inspection labels remain the historical inventory cutoff, not an implementation acceptance claim. Current governing decisions are D01–D07 in design.md. Compiler/tooling now uses the immutable99a09c7f snapshot and Deno2.9.6; the initial82f probe binary is historical only.

Slice01 review found that an ECMAScript character class containing supplementary𝄪 needs Unicode mode: without it, unrelated𝄞 shares a surrogate half and corrupts maximal-prefix matching. Both `C𝄞minor` (tokenC, endUTF16/UTF8=1/1) and `C𝄪𝄞minor` (tokenC𝄪,3/5) discriminate the defect. Whole-token parsing rejects both. Keep scalar-aware matching, exact maximality and each suffix's own origin in subsequent recognizers; ordinary positive𝄪 tests alone did not distinguish the faulty matcher. Full review/repair evidence belongs to Slice01's cdc-verification.md, not this summary.

Later Arc01 wire recipes must refine the earlier blanket “require fields” language. Rust Cargo.lock pins serde_json1.0.157 and serde/serde_core/serde_derive1.0.230. Actual primary dependency source was inspected locally: serde_json src/de.rs105–140,462–532 routes decimal/exponent tokens and **-0** through a floating visitor, rejected by native integer visitors (serde_core src/de/impls.rs373–440). Therefore integer wire fields reject `1.0`, `1e0` and `-0` even though JS Number may be integral. Preserve numeric lexemes opaquely until the field owner validates the token/domain; never round unknown large values in the shared reader. Unknown ignored fields are lexically skipped by serde_json's ignore_value path, a different policy from known integer conversion.

Raw derived Pitch/Note/Interval/KeySignature object decoders ignore unknown fields but reject duplicate known fields. Optional Interval.step and KeySignature.mode may be missing, yielding None (serde src/private/de.rs24–60); Scale.mode remains required even when null because its strict helper uses deserialize_with. Chord/Scale reject unknown/duplicate keys and verify complete derived caches. Compare decoded key names, so escaped duplicate spellings cannot evade policy. A token-aware reader must retain entry pairs; JSON.parse alone cannot prove duplicate policy. JSON whitespace is only ASCII space/tab/CR/LF, distinct from Rust string trimming.

serde_json src/de.rs1938–2032 also admits struct sequences and unit enums in singleton-object form, in addition to canonical object/string encodings. The owning Slice03/04 author must verify exact field order, optional trailing positions, enum-null and extra-element/error rules against derived visitors and actual Rust fixtures before issuing the wire prompt. Canonical encoders emit Rust object/string shapes; do not silently drop accepted decoder forms. Raw JSON Unicode string/surrogate validity needs a source-backed decision in that readiness pass. No general Rust Deserializer implementation is implied by a JSON adaptation.

Full-library capability accounting also includes error Display/source behavior. Slice03 owns explicit Note/Interval/Chord error formatting and exact nested cause preservation; Slice04 extends this to Scale. Actual errors.rs strings differ: Note InvalidPitch is `invalid pitch class`; Interval InvalidInterval is `invalid interval`; Scale InvalidInterval is `cannot determine scale intervals`. Resolve error-family naming before those prompts; do not merge same-named variants across domains or drop formatting because tags already exist. Generic Notes formatting/output remains Slice03, with producer failure classified before any sink call and exact causes retained.

Exact wide u64/usize arithmetic remains a future Arc04/05 readiness duty; Arc01 bounded arithmetic does not require invented unused wide-number APIs. The remaining concrete Slice02–04 source contracts, next contributor custody and final arc gates are maintained in arc-plan.md. Each new author must still reread actual current source/tests, these complete notes and governing plans; this continuation is a starting point, never a substitute.

## Current wire sequencing and actual visitor fixtures — CDC02 2026-12-12

Readiness for remaining Arc01 now uses complete chord source/tests (2,121lines), Notes trait/errors/tests plus locked primary serde visitors. To preserve implementation/review recovery headroom, arc-plan v1.5 moves ALL6core wire adapters/shared reader to Slice05;03retains Chord/Notes/error display and04retains Scale/KeySignature/context/error display. D06 delivery ownership changes only; all original contracts/parent criterion wording remain, including their wire acceptance. No implementation scope reduction.

Actual isolated Rust fixture /private/tmp/lykn-core-wire-cdc02/main.rs executed with cargo run --offline, CARGO_TARGET_DIR in that owned temp directory. It imports pinned b5fc mt with serde; exact serde_core/serde/serde_derive1.0.230, serde_json1.0.157, regex1.13.2,strum0.28.0 match reference Cargo.lock. All declared assertions passed. Shared reader/decoder conclusions: Pitch sequence[letter,accidental],Note[pitch,octave],Interval[semitone_count,quality,number,step],KeySignature[tonic,mode],Chord[root,octave,intervals,quality,number,inversion],Scale[tonic,octave,scale_type,mode,intervals,direction] accepted. Sequence missing optional trailing step/mode FAILS invalid_length, although passive maps may omit them. Source serde_derive/src/de.rs450–538/807–838 distinguishes missing sequence default from map missing_field Option behavior; do not extrapolate optional map fields to shorter arrays. Extra positions fail. Unit enums accept strings or singleton {variant:null}; nonnull/extra-entry fails.

Actual raw Pitch controls: integer tokens1.0,1e0,-0 rejected; unknown1e99999 accepted; unknown escaped lone-surrogate value and nested ignored object's surrogate key accepted; direct known/unknown typed object key or known enum string containing lone escaped surrogate rejected. Escaped duplicate known key rejected, duplicate unknown accepted, invalid unknown escape\q rejected. serde_json/read.rs625–643/955–1054/1106–1129 explains ignored lexical string vs typed UTF8 validation. Thus retain raw string tokens/decoded strings+scalar-valid flag, and validate strings/keys only when a typed visitor consumes them; ignore recursively unknown values without accidental coercion/stricter policies. Known whole input/raw UTF16lone handling still needs an explicit no-Rust-equivalent ingestion guard before05prompt.

Chord recognizer fixture confirms numeric slash +7 and0007 accepted ->inversion1. C/-0 yields fallback0 (result alone does not prove successful u8 parse). Augmented identify[C,E,G#] returns3candidates in input-root order: C AugmentedTriad inversion0; E inversion2; G# inversion1. Full algorithms/error/output remain source-owned, not inferred from these fixtures. Future05readiness will preserve reusable fixture source in owning artifacts if needed for reproduction. This fixture ran no Lykn loader and modified no source/reference worktree.

## Scale unusual-tonic spelling refinement — CDC02 2026-12-12

Fresh bounded04author /root/lykn_arc01_cdc02/scale_author completely read owned Scale/KeySignature source/tests and exposed an important extension of the preserved-spelling rule. Scale::spelled_tones preserves supplied tonic ONLY at index0; EVERY later PC, including terminal tonic PC, passes KeySignature::get_preferred_spelling. KeySignature::resolve_key uses raw tonic letter/accidental for Ionian/PentatonicMajor/Chromatic/WholeTone/None, NOT get_relative_major_key. Thus the earlier ambiguous-PC prefer_sharps observation applies only when that relative-key helper is actually called. Unknown raw major-key spellings absent the14tables fall through is_sharp_context's finite explicit whitelist, rather than canonicalizing by accidental sign. Source b5fc scale/mod.rs98–160, note/key_signature.rs183–374.

Author derived and CDC independently inspected/EXECUTED the literal: Diatonic/Ionian/Ascending tonicC accidental13 written4 -> PCs[1,3,5,6,8,10,0,1], spellings[C#############,Eb,F,Gb,Ab,Bb,C,Db], writtenoctaves[4,5,5,5,5,5,6,6], signedsounds[73,75,77,78,80,82,84,85]. TerminalDb6/sound85 differs from original C+13 notation. Actual /private/tmp/lykn-core-wire-cdc02/main.rs assertions and cargo run --offline with own CARGO_TARGET_DIR passed all3vectors, alongside earlier wire fixtures; same pinned Rust/dependency versions. No Lykn/shared loader or source/reference mutation. Slice04 must carry this discriminating full-vector case, preserving source policy over invented theoretical key normalization.

## Current v1.6 continuation — CDC02 2026-12-12

Slice02 is independently accepted at17625a663ff4ec32772dd947de62ab5fb9f751b5: six child rows/A02 done, no other parent delivery closed. Native20 normal/actual-five-path stripped/explicit same-five-path normal restoration and3,072-case probe in each mode, all11 source gates, README3 compilation blocks, examples/dist/fresh staged probe passed. Owning review/retro retain initial9e6 RETURN/one correction, nonconforming direct-Deno/separate-tree history and author reading/sizing limits. Actual docs harness compiles only. Direct manual expression`?`/colon-member source review supplements lint, which missed these rules again.

Current arc-plan/designv1.6 DELIVERY PLACEMENT supersedes earlier numbering:03 programmatic Chord/all48 recipes/realization/updates/vocabulary;04 all24 recognition patterns/note-list/identify/text recognizers plus Notes producer/sink and Note-Interval-Chord error formatting/cause;05 KeySignature/contextual Pitch/pure vocabulary;06 Scale/recognition/Scale errors;07 shared entry/lexeme reader/all six wires/canonical structural keys. ALL earlier actual source policies, literal oracles, accepted wire forms and error/output contracts remain binding, including270 Scale requests,14 key tables and raw-tonic terminal respelling. No new feature or reduced scope. Read these complete CURRENT notes and actual accepted dependencies before every author prompt; neither notes nor held-author receipts substitute for source reading.

## Next-owner API and scalar-domain refinement — CDC03, 2026-12-12

Fresh actual b5fc note/errors.rs, interval/errors.rs, chord/errors.rs and scale/errors.rs derive PartialEq/Eq. Full-library scope therefore includes explicit source-error equality alongside assigned Display/cause:04 note-error-equal?/interval-error-equal?/chord-error-equal?,06 scale-error-equal?. These are D01 structural queries with typed object arguments and persistent shape guards; NotesOutputError<E> does NOT derive Eq and receives no invented arbitrary-cause equality. Error diagnostics are passive variant payloads: accept every source i32/byte/Pitch payload, even if a supplied value would not actually trigger the named failure. Formatting/equality do not certify the failure condition. Existing Note error records remain compatible; Interval/Chord/Scale families remain distinct.

New 04 text entries chord-from-string/parse-chord/parse-chord-quality-prefix/parse-chord-number-prefix validate primitive string first, then a valid Unicode scalar sequence; raw unpaired UTF16 returns InvalidInput field "text" and expected "Unicode scalar string" before matching. Rust APIs accept &str, which cannot carry such raw units; this is a checked non-source-domain boundary, preserving all source-accepted text. It makes unanchored match startUtf8 meaningful over preceding arbitrary text. Implement a low-level persistent scalar-string predicate without TextEncoder; for-of code points in 0xD800–0xDFFF identify unpaired units. Preserve accepted existing Pitch behavior and every unrelated supplementary-scalar control when extracting the shared Prefix constructor. This does not decide07's InvalidWire channel or escaped-surrogate handling: ASCII JSON escapes remain distinct and ignored escaped lone values retain their source policy.

## C# Ionian degree 7 and repeated closure — CDC03, 2026-12-12

Root requested an explicit lowest-level wording/oracle check. Actual b5fc scale/mod.rs:98–160 includes initial tone plus all recipe steps; tests/scale/test_additional_scales.rs:298–328 and note/test_key_signature.rs:524–559 fix spelling/register. Diatonic/Ionian/Ascending tonicC accidental1 octave4 gives spellings[C#,D#,E#,F#,G#,A#,B#,C#], written octaves[4,4,4,4,4,4,4,5], signed sounds[61,63,65,66,68,70,72,73], PCs[1,3,5,6,8,10,0,1]. B#4/sound72 is degree 7, not the terminal tone; final repeated tonic is C#5/sound73. Distinguish this from raw C+13's terminalDb6 oracle above.

CDC03 executed all four literal vector assertions in owned /private/tmp/lykn-cs-ionian-cdc03-v_yvxy5v/main.rs using cargo run --offline with that directory's own target. Actual source HEAD b5fc/status clean verified. Initial fresh lock chose memchr 2.8.4; it was replaced in the owned fixture from reference Cargo.lock and rerun with 2.8.3. Final all used dependency(name,version) pairs match reference, exit 0; no reference/source/SDK/shared Lykn loader mutation. The first yielded command's completion was not captured; subsequent full runs supplied actual exit 0/vector output. Future 05/06 must use the complete vector, not the historical composition phrase “terminal B#”.

## Symbolic Chord numeric shorthand boundary — CDC03, 2026-12-12

Root requested explicit source-fidelity controls for 04 teaching. Actual b5fc chord/quality.rs regexes accept short M/m only before whitespace or end, then partial maj/min words; chord/number.rs searches spelled extension words only; chord/mod.rs:350–400 invokes Number ONLY after a recognized quality capture. The isolated reference-locked Rust fixture above was extended and cargo run --offline passed exact results: C7, Cm7 and Cmaj7 each give root C/Major/Triad/inversion 0. C7 and Cm7 have no quality match; Cmaj7 captures maj but the remaining 7 has no Number match. Successful verbose controls: C minor seventh -> Minor/Seventh; C major seventh -> Major/Seventh; C minor major seventh -> Minor/MajorSeventh; C dominant seventh -> Dominant/Seventh. All have root C/inversion 0. Slice04 must preserve these discriminating tests and teach the actual verbose grammar explicitly; no conventional numeric-shorthand feature is selected. Existing test_regex verbose/quality-capture cases support the mechanism; these new exact three-input claims are actual fixture observations, not an invented source-test claim. No shared Lykn loader or source mutation occurred.
