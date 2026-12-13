# CC implementation — Slice03 programmatic Chord

Execute initial assignment for project01-lykn-library-port / arc01-core-theory / slice03-chord-realization, refinement 0 of 5. Own prompt: arc01-core-theory/slice03-chord-realization/cc-prompt.md. Coordinating CDC /root/lykn_arc01_cdc03; Root /root is Git/index/setup custodian. Operator authorized WHOLE Arc01 Autonomous Mode on 2026-12-12 and explicitly selected OpenAI CDC gpt-6.1-sol/high, CC gpt-6-luna/high. This is implementation, tests, teaching and proposed closure, not a reading-only return. Independent acceptance remains separate.

## Baseline, authority and custody

S=/Users/oubiwann/lab/lykn/music-theory/.worktrees/release-0.1.x, branch release/0.1.x, clean accepted 17625a663ff4ec32772dd947de62ab5fb9f751b5. P=/Users/oubiwann/lab/lykn/music-theory/.worktrees/planning/project01-lykn-library-port; R=/Users/oubiwann/lab/music-comp/mt-rs/.worktrees/release-0.7.x at b5fc62a80ecf242abe8596e52b31655f44e3589a. Initial planning commit is supplied at dispatch; read that actual open set. Check worktrees/status/active assignment before edits. Do not alter unrelated changes.

On explicit dispatch, you exclusively own source edits and source build/test/loaders until released. CDC owns parent/design/planning; you may write ONLY own artifacts/execution.md, own closing-report.md and evidence/status cells of own ledger (first 5 fields unchanged). Request Root commits through CDC with exact allowlists; NEVER git add/commit/reset/checkout/worktree or mutate an index/ref yourself. Wait returned SHA before source-independent review. No Main product integration, push/tag/publish/release, Arc02, sibling edits, SDK rebuild/clean or generated-JS patches. No model substitution. Report uncertainty against exact row without silently narrowing scope. Five refinement cap and preserved prompt history apply.

Source allowlist ONLY:
- packages/music-theory/chord.lykn (new)
- packages/music-theory/mod.lykn
- test/chord_test.lykn (new)
- test/public_consumer_test.lykn
- examples/chord-inversion.lykn (new)
- README.md

Do not add public APIs/files outside the recipe without CDC resolution. Existing 20 tests, five modules, two examples, developer setup and complete MIT attribution must survive. No expected future feature is removed:04 owns recognition/Notes/error Display;05 KeySignature/context/vocab;06 Scale;07 all six wires/canonical keys. A03/A04 stay open through07. This useful increment makes complete programmatic Chord available now.

## Required reading and intake BEFORE dependent edits

Paths below are local and resolvable. Read content completely in bounded contiguous output; recover every clip immediately. Existence/hash/headings/grep/predecessor receipts are not reading. Record actual ranges/tool outputs and exclusions in artifacts/execution.md, separately for required-data; do not paste whole sources. Write a source-cited contract readback covering API/default/error order, full caches/ownership, root recipe-versus-inversion, exact spelling/register/failure and native modes. Surface contradictions before dependent work; after coherent intake execute without asking another permission.

Required-full in order: S/AGENTS.md and planning AGENTS.md; this prompt, own slice-plan.md and ledger.md; installed /Users/oubiwann/Library/Application Support/ChatGPT-Profiles/personal/codex-home/skills/collaboration-framework/SKILL.md and its knowledge/project-management/guides/README.md; knowledge/testing/guides/01-testing-discipline.md and03-validation-gates.md; knowledge/work-verification/guides/01-ledger-discipline.md,02-evidence-strength.md,03-row-closure.md. Framework paths resolve under that skill directory. These define preserved history/proof, not future source scope. Required-section: knowledge/engineering-methods/guides/07-implementation-prompt-authoring.md, complete "Required reading and CC intake" through the next heading (including the five-step preflight and evidence-strength paragraphs). Author-responsibility chapters are reference-only for CC; CDC read them completely before authoring.

Required-section shared P inputs (read complete named sections, definitions included):
- project-plan.md: introduction, Definition of done, Boundaries and dependencies, Workflow and authority, Authorized Arc01 execution, Current Arc01 child02 delivery and sequencing, Fresh coordinator handoff and Current CDC03 and next Chord increment. Later roadmap-only arc detail is reference-only.
- project ledger.md: entire nine-row table (all remain open); arc ledger.md: entire six-row table (A01/A02done, A03–A06open).
- arc-plan.md: Capability, Capability slices, Composition and exit, Autonomous execution authority, Current Slice02 close and delivery sequence; Current CDC03 and programmatic Chord open set; fresh coordinator handoff's Role and custody / Precise03 readiness / Toolchain and current output / Final gate and endpoint. Historical superseded numbered ownership is provenance only.
- artifacts/porting-notes.md: Decisions supplied by Duncan, Pinned inputs and custody; Musical behavior sections1 and2; Compiler observations and guide follow-up G01–G04; Consequential open decisions D01–D07; Arc01 implementation readback and continuation; Current v1.6 continuation. Read full tables/paragraphs. Other musical domains/wire fixture details remain future owners; the entire CURRENT notes are mandatory for CDC author (already read), scoped present assignment for CC.
- design.md: Preserve musical behavior; Values/names/ownership; Numeric domains/errors; Capability ownership/proof; External integration/release; Arc01 binding interface decisions entire table+dependency plan; Chord/output binding API preparation's first3 programmatic bullets, module direction and Exact source spelling/realization; Current v1.6 capability owners. Recognition/output/wire paragraphs apply to future owners only; do not implement them now.
- arc01-core-theory/slice01-spelled-pitch-and-sound/cdc-verification.md lines19–26 (Findings) and49–54 (Finding and intake adjudication); its cdc-retrospective.md entire19lines. arc01-core-theory/slice02-intervals-and-spelling/cdc-verification.md lines22–39 (Findings and protocol limits); its cdc-retrospective.md entire21lines. Read these complete selected passages for Unicode, manual ?/colon, docs compilation-only and actual-path strip/restore lessons. Other prior review sections are reference-only; this does not authorize prior source repairs.

Required-full language: T=/tmp/lykn-music-theory-toolchain-99a09c7f/source; T/skills/lykn/SKILL.md (808 lines) and docs/host-contract.md (79 lines). Required-section docs/philosophy.md: Preamble, The three principles, Rationale and Implications (complete, before Audit checklist). Required-section docs/guides/ (complete entries, with each heading's definitions/examples):
- 09-anti-patterns: ID02–06, ID14–17, ID24, ID38–41 and ID47.
- 01-core-idioms: ID01–02, ID07–09, ID15, ID18, ID25–28, ID30–33 and ID41.
- 02-api-design: ID01, ID04, ID06–11 and ID28.
- 03-error-handling: ID01–04, ID10–11 and ID24–26.
- 04-values-references: ID08, ID12–18 and ID24–27.
- 05-type-discipline: ID01, ID05–08, ID21, ID23 and ID29–30.
- 06-functions-closures: ID01–02, ID20, ID22, ID24 and ID28–29.
- 10-project-structure: ID03, ID08–12, ID14 and ID26.
- 16-testing: ID01–02, ID05–06, ID11–12 and ID15.
- 15-lykn-cli: ID02–04d and ID05–06.

Resolve endpoints from actual headings. These bounded sections cover every present construction, ownership, failure, numeric, source-form, package and validation decision; unrelated async/classes/publishing/other APIs remain reference-only. Philosophical native-only/source-only rules override stale raw-runtime snippets; D01/G04 persistent guards override stripped-contract-only advice. Skill599's hard ? expression / if statement rule and core ID28 colon member access require direct self-review. Binding D02 old Unicode controls remain. Do not substitute a skim or a full-file claim for actual selected extents.

Required-full current product: all S/packages/music-theory/*.lykn, four test/*.lykn, two examples/*.lykn, README.md, project.json, ignored project.local.json, package deno.json. Why: reuse actual internal shape/copiers/canonical metadata and selective facade, preserve public teaching and every accepted regression. Required-full Rust witnesses: R/docs/skills/library/SKILL.md and guide03-core-and-parsing.md; chord/mod.rs579,quality.rs75,number.rs52,errors.rs50; tests/chord/test_chord.rs647,test_enharmonics.rs240. For03 number/quality parser tests are reference-only; all recognition/error format/wire implementation remains04/07, although source bodies include it.

Required-data: P/artifacts/source-map.csv pinned baseline; parse csv, select owner_arc=arc01 (35of154, roles15production/20test,119excluded) and source_path containing /chord/ (10rows). Print complete projection source_path/role/lines/owner_arc/inspection/public_declaration_lines/sha256; hash actual R files and compare every selected hash. Historical survey labels do not assert full reading. Retain query command/exits/denominators/errors. Do not silently sample. Extra recognition witnesses conditional only if an ambiguity affects03; notify CDC before expanding scope.

Packet sizing: these exact scoped shared inputs preserve all present contracts; source-specific capability was split from recognizers/output/wires for implementation/recovery headroom. Do not claim a model capacity or20–25kfit. If intake materially exhausts headroom, report actual state to CDC before edits; omission is not the remedy.

## Binding API and implementation spine

Applied notes sections1/2,G01–G04, D01–D07 and current design govern. G01 explicit copy/freeze, G02 actual early return, G03 shared Result, G04 ordinary finite/integer/cache guards; D01 typed query versus checked ingress, D02 old prefix regressions, D03 bounded Number/positive modulo, D04 pure host neutral,D05 native package/MIT,D06 complete owner accounting,D07 immutable SDK. Consequential behavior below is binding; private helper names/local loop mechanics are discretion. Use type+func, named module exports/selective facade, lisp-case/colon member/get, ? in value position and if for statement guards. Lint is not proof of these last two.

1. Add chord.lykn importing lower-level Result, Pitch, Note, Interval actual module exports. Private type Chord fields root,octave,intervals,quality,number,inversion,tag Chord. Public constants exact order: CHORD-QUALITIES[Major,Minor,Diminished,Augmented,HalfDiminished,Dominant,Suspended2,Suspended4]; CHORD-NUMBERS[Triad,Seventh,MajorSeventh,Ninth,Eleventh,Thirteenth]. Frozen arrays of strings, strings provide enum Eq/Hash; format-chord-quality(:string quality)/format-chord-number(:string number)->same variant text with persistent misuse TypeError. No enum constructor needed. No parse exports now.

2. `chord-intervals-for-kind(:string quality,:string number)->frozenArray<Interval>` guards vocab in quality then number order with TypeError. Literal recipes below, columns EXACT number order above. Convert each raw step via existing interval-from-semitone into FULL canonical records (including nullable Step); copy/freeze each record and array. Do not use raw simple metadata, semitone-only caches or suspended-number tone count inference.

| Quality | Triad | Seventh | MajorSeventh | Ninth | Eleventh | Thirteenth |
|---|---|---|---|---|---|---|
| Major |4,3|4,3,4|4,3,4|4,3,4,3|4,3,4,3,3|4,3,4,3,3,4|
| Minor |3,4|3,4,3|3,4,4|3,4,3,4|3,4,3,4,3|3,4,3,4,3,4|
| Diminished |3,3|3,3,3|3,3,5|3,3,3,5|3,3,3,5,3|3,3,3,5,3,4|
| Augmented |4,4|4,4,2|4,4,3|4,4,2,4|4,4,2,4,3|4,4,2,4,3,4|
| HalfDiminished |3,3|3,3,4|3,3,5|3,3,4,4|3,3,4,4,3|3,3,4,4,3,4|
| Dominant |4,3|4,3,3|4,3,4|4,3,3,4|4,3,3,4,3|4,3,3,4,3,4|
| Suspended2 |2,5|2,5,3|2,5|2,5|2,5|2,5|
| Suspended4 |5,2|5,2,3|5,2|5,2|5,2|5,2|

3. `make-chord(:any options)->Result<Chord>` checked ingress. Validate non-null object excluding array (InvalidInput field options expected object), own required root (Pitch),quality(ChordQuality),number(ChordNumber), then octave/inversion (integer0..255). Exactorder options->root->quality->number->octave->inversion. Required own fields missing/undefined fail; optional octave/inversion use4/0 ONLY when their value is undefined, explicit null fails. Ordinary byte check typeof number,finite,integer,range; raw inversion byte BEFORE modulo(actual recipe.length+1). InvalidInput records match accepted tag/field/value/expected; root field expected Pitch, enum fields expected ChordQuality/ChordNumber, numeric expected integer 0..255. Store copied frozen root, complete frozen interval array and all fields frozen; never freeze/mutate caller options/root. Construction does not realize notes. `default-chord()->Chord` is frozen natural C pitch, octave4,Major/Triad,inversion0,caches[canonical4,canonical3].

4. Persistent internal `chord-shape?(:any)->boolean` + assert guard checks tag,root shape,vocab,octave byte,interval array length AND every full canonical Interval field equals kind recipe, inversion integer 0..tone count-1. Shapes may be valid mutable caller records (queries must not mutate them); do not use brand/freeze as sole certificate. `chord-equal?(:object a,:object b)->boolean` guards both and compares root spelling,octave,quality,number,inversion,full interval metadata structurally. `copy-validated-chord`, `spelled-chord-tones` andshape may be module exports for04/07, excluded from facade. Compare full caches: same counts/wrong quality or step is misuse, TypeError in both modes. Private constructors excluded too.

5. Spell root-position tones: exact supplied root first; cumulative recipe steps give modulo12 target PC. Desired letter offsets ordinary[0,2,4,6,1,3,5],Suspended2[0,1,4,6,1,3,5],Suspended4[0,3,4,6,1,3,5],relative NOTE-LETTERS index. For each non-root desired letter compute PC-natural and reduce once into[-6,6]. If abs<=1 make that Pitch, else canonical sharp pitch-from-u8. No theoretical double accidental invention. Root+13 or negative accidental keeps first root unchanged. `chord-pitch-classes(:object chord)->frozenArray<number>` rotates these tones left by stored inversion and returns PCs, preserving every repeated extension PC. It must succeed independently of physical range.

6. `chord-notes(:object chord)->Result<frozenArray<Note>>`: build (spelled tone,target) pairs rooted at Note(root,octave)'s signed sound with cumulative FULL steps. Rotate pairs left by inversion. Anchor=absoluteSound(Note(first rotated spelling,stored octave)), translation=anchor-first rotated target. Translate ALL targets. In traversal order add 12 REPEATEDLY while target<=previous to obtain strictly ascending sound; an extended inversion may need more than one addition. Solve each exact pitch/target via note-from-spelling-and-absolute. On FIRST error return Err(frozen{tag:Note,family:Chord,cause:exact NoteError}); no partial Ok array, no MIDI gate, no accidental canonicalization after solver failure. Successful Note/Pitch records+array frozen, copied input.

7. `with-chord-root(:object chord,:any pitch)`, `with-chord-octave(:object chord,:any octave)`, `with-chord-kind(:object chord,:any quality,:any number)`, `with-chord-inversion(:object chord,:any inversion)` each return Result<Chord>. Guard existing chord FIRST; forward all unchanged inputs with replacement to checked factory, rebuild/freeze complete caches, renormalize inversion for kind change. Expected replacement failure uses InvalidInput (not throw); old chord remains byte-for-byte usable. No successful mutation of old inputs. No public setter alias pretending in-place behavior.

8. Selectively export public API via mod.lykn. Tests use public music-theory specifier. README retains full setup/sound/interval teaching and adds complete imported Chord options example and exact arity mapping, all updates, immutable frozen return and error separation. Fix historical wire Slice05 to07 and name04 Notes/error owners. New examples/chord-inversion.lykn imports facade only, executes C first inversion -> Minor update and checks/prints recipe, spellings, written octaves, sounds; no test SDK at runtime. Extend public test with coupled Chords+old Pitch/Interval/MIDI task. No product README exposition of internal review machinery.

## Literal discriminating proof

Derive assertions from pinned Rust, not new algorithm outputs. Port complete48 table and all applicable test_enharmonics fixtures. Full cache oracle may use a separate literal mapping steps2=M2/Second/Whole,3=Minor/Third/null,4=Major/Third/null,5=Perfect/Fourth/null. Do not compare cache against the same kind function as its only oracle.

- Cfirst inversionMajorTriad: stored recipe[4,3], PCs[4,7,0], spellings[E,G,C],octaves[4,4,5],sounds[64,67,72]. With Minor then stored[3,4],PCs[3,7,0],sounds[63,67,72], original still Major.
- CbMajorTriad: [Cb,Eb,Gb],octaves[4,4,4],sounds[59,63,66]. D#MajorTriad:[D#,G,A#] (fallbackFdouble#->G). C#MajorMajorSeventh endsB#4sound72 (notC5).
- AbMinorTriadinv1octave0:[Cb,Eb,Ab],octaves[0,0,0],sounds[11,15,20],PCs[11,3,8]. Reanchoring at canonical octave is wrong.
- Gmajor9 inversions0..4 EXACT five vectors:
  0 pitches[G,B,D,F#,A],octaves[4,4,5,5,5],sounds[67,71,74,78,81]
  1 pitches[B,D,F#,A,G],octaves[4,5,5,5,6],sounds[71,74,78,81,91]
  2 pitches[D,F#,A,G,B],octaves[4,4,4,5,5],sounds[62,66,69,79,83]
  3 pitches[F#,A,G,B,D],octaves[4,4,5,5,6],sounds[66,69,79,83,86]
  4 pitches[A,G,B,D,F#],octaves[4,5,5,6,6],sounds[69,79,83,86,90]
- Diminished13 C PCs[0,3,6,9,2,5,9];inv1[3,6,9,2,5,9,0],retain duplicate9. Inversion255->3,thenSuspended4Triad->0; MajorNinthinv4->MajorTriadinv1.
- BMajorTriadoctave255 constructor Ok and PCs[11,3,6]; notesErr{tag:Note,family:Chord,cause:{tag:UnrepresentableNote,pitch:D#(letterD,accidental1),absoluteSemitones:3087}}. Preserve old usable chord/PCs after failure. SymbolicC10Chord notes may exceed127 yet Ok; MIDI conversion fails separately.
- All48 recipe combinations retain quality/number metadata even where caches coincide (MajorSeventh/Seventh, suspendedfallback); chord-equal? must distinguish differing metadata and F# versus Gb root.
- Ingress negative values null,string,boolean,NaN,Infinity,(- Infinity),fraction,-1,256 for bytes; malformed root accidental-129/128; bad vocab/missing fields/explicit null options; first-error order with all fields bad. Explicit undefined defaults are Ok. Raw255 accepted before modulo;raw256 invalid, not0. All four failed replacements followed by exact old PCs/notes/equality queries. Test caller root/options remain unfrozen/unmodified and mutation after construction cannot alter Chord; frozen root/cache/each Interval/notes/each Pitch reject mutation.
- Forged query records: invalid root,octave,inversion,missing/extra/reordered cache,correct count but wrong full metadata. Test same predicate normal/stripped via public queries/equality/all with APIs. Existing Unicode C𝄞minor tokenC end1/1 and C𝄪𝄞minor tokenC𝄪 end3/5 plus whole-token reject remain selected.

## Native validation — exact substrate, both modes and restoration

For EVERY subprocess env: PATH=/tmp/lykn-music-theory-toolchain-99a09c7f/build/debug:/tmp/lykn-music-theory-toolchain-99a09c7f/runtime:$PATH; DENO_DIR=/tmp/lykn-music-theory-toolchain-99a09c7f/deno-cache. Established scoped exec_command require_escalated fallback avoids app symlink launch failure; no global config change/user reconfirmation. SDK already built/staged; do not rebuild/clean. Inspect accepted ignored project.local.json exactly as README teaches.

Native commands in S: lykn build; lykn test test; lykn check each current package/test/example file; lykn fmt --check each current file; lykn lint packages/music-theory test examples; lykn test --docs README.md; lykn run --no-prompt each of3 examples. Read results/populations/exits, preserve failures. Docs harness at this cutoff COMPILES blocks ONLY even lykn,run:0-skip compile proof, not embedded assertion runtime proof. Runtime proof comes from actual tests/examples/consumer.

Use a Python orchestration if helpful, subprocess calls ONLY lykn for project operations. Discover exact package .lykn population with rg --files before strip (now6 expected:result,pitch,note,interval,chord,mod; derive actual). For EACH source compile `lykn compile SOURCE --strip-assertions -o target/lykn/build/music-theory/RELATIVE.js`, SAME actual paths normal build imports. Run lykn test test and useful public probe/examples against those actual imports. A separate strip directory/direct Deno route is NONCONFORMING. In try/finally explicitly compile SAME sources WITHOUT strip to SAME paths then rerun native tests/probe; restoration must happen even if strip check fails. Incremental lykn build alone cannot prove restore. Capture actual outputs restored NORMAL. Native lykn dist AFTER restoration.

Fresh owned temporary consumer has project.json with ONLY music-theory mapped to actual staged target/lykn/dist/music-theory/mod.js; no compiler/test/source SDK overlay. Lykn consumer imports ONLY public facade and runs actual assertions via ordinary guard throw, covering complete Cfirst inversion/update/failed replacement preservation,B255 error and Cb4/B3identity sound59/interval between/MIDI0/Unicode prefix. `lykn run --no-prompt consumer.lykn` from fresh root must pass. Inspect actual staged imports/exports for local relatives only, no Deno/Node/browser/TextEncoder/test SDK dependencies. No host/registry compatibility claim.

## Return and proposed close

Self-review COMPLETE changed functions against named guidance (especially ? value/colon access, exact guards/caches/aliasing, early returns) and actual notes contracts. Complete artifacts/execution.md with truthful intake/readback, source-to-export/test mapping, actual commands/populations/exits, significant failed attempts, current gaps and normal output restoration. Request Root exact6 source path commit through CDC; candidate before independent review. After SHA record exact candidate, release ALL source/build/test/loaders explicitly; planning-only SHA receipt writing may remain with notice. No extra source fix during review.

Write own closing-report.md identifying this prompt/initial assignment, candidate(or explicit pending Root SHA), all6 ledger row proposals+attested evidence,exact source/planning allowlists, artifacts inventory and FINAL named 'Bubble-up to the arc' answering delivered piece/new findings/silent-drop diff. Do not mark independent acceptance or close parents. Readiness and doer close are subject to actual review. Report which later owner remains held; CDC handles retrospective, parent version and next slice after acceptance. Return concise actual result, source SHA, evidence paths, ownership release and unresolved findings.
