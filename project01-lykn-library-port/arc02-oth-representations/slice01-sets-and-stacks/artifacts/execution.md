# Slice01 execution evidence

CDC prepared the initial open set; no CC assigned, source/native grant or implementation exists yet. Preserve all actual attempts and distinguish doer attestation from independent review.


## CC intake and readback (Phase I; 2026-12-13)

### Custody and source identity

This entry records CC's actual intake after the preserved initial prompt; it does not attest implementation, execution, or review. No source file, build configuration, loader, generated artifact, or test was changed or run. Native/build/test/compile/run/dist/loaders and all source/native writes remain on HOLD pending CDC+Root concordance and an explicit source/native handoff. Root retains all Git/index/ref/worktree/setup actions.

Read-only current identities: S `release/0.1.x` HEAD `5ceec1ba4bb1adba28c16a51880af82e4f0235b2`, clean; R `release/0.7.x` HEAD `b5fc62a80ecf242abe8596e52b31655f44e3589a`, clean. P HEAD `61962c7bafe72de938feaf061f5c1ef54631dec8`; at this read P reports only CDC's `arc02-oth-representations/arc-plan.md` and `slice01-sets-and-stacks/slice-plan.md` modified. The pinned toolchain path is `/tmp/lykn-music-theory-toolchain-99a09c7f`; no toolchain operation was performed.

The first ordinary read-only executor dispatch failed before process creation because an unrelated writable-root path traverses a symlinked `.codex` component. As provided in the task handoff, focused `require_escalated` read-only commands succeeded. No configuration/restart or source mutation was made. One initial reference-router guess (`docs/guides`) did not exist; following the required router revealed the actual `docs/skills/library/guides` paths. A combined output containing current-source bodies and a combined Serde output were clipped; every affected required body/span was re-read in separate contiguous ranges before marking loaded. An initial Serde helper search in a presumed directory returned no match; locating the module file `serde_derive-1.0.230/src/de.rs` found and loaded the required `deserialize_seq` definition at 450-553.

### Required-reading manifest status

All manifest entries applicable to Slice01 below are loaded now. “Full” means the actual file body to EOF was read; “section” means the prompt's complete named span including its body/tables/code; path discovery, metadata, hashes, and projections are not represented as semantic reading. Fork-none supplied no retained earlier body.

| Manifest | Actual intake and disposition |
|---|---|
| 1: authority and initial packet | Full `S/AGENTS.md`, `P/AGENTS.md`, the complete committed `cc-prompt.md`, sibling `slice-plan.md` and `ledger.md`, and complete `artifacts/porting-notes.md` through actual EOF 276. Historical Arc01 stop wording is treated as superseded only by current Arc02 authority as instructed. |
| 2: shared design and plans | `project-plan.md`: complete metadata, DoD, boundaries/dependencies, roadmap, authority/workflow sections and final Arc02 v1.21 block (not a claim that unrelated project text was semantically read). `design.md`: complete initial architecture sections 1-47 and D01-D07/ownership table; complete Slice07 shared core-wire section 348-447; complete Slice01 binding section 448-EOF 540. Full project ledger, current Arc02 `arc-plan.md` and arc `ledger.md`. |
| 3: framework | Full collaboration-framework `SKILL.md`, project-management `guides/README.md`, posture guides 01-03, engineering-methods `07-implementation-prompt-authoring.md`, work-verification guides 01-02, testing guides 01 and 03. Required methodology 01 Notes for Codex/Roles and shared invariants plus all Autonomous Mode; PM 01, PM 02, and PM 03 required scales/layout/iteration/open-set/intake/issuing portions. Conditional close guides 04 and work-verification 03 are not triggered because no proposed close is being written. |
| 4: pinned Lykn | Full pinned `source/skills/lykn/SKILL.md` (actual EOF 808), full `source/docs/host-contract.md` v2 (EOF 79), and full `docs/philosophy.md` preamble/principles 1-3 (1-97). Required guide spans: `09-anti-patterns.md` preamble and complete IDs 01-17; `01-core-idioms.md` IDs 14-19, 22, 26, 31, 32; `02-api-design.md` IDs 01-04, 06-11; `05-type-discipline.md` IDs 05-08, 12-15; `10-project-structure.md` IDs 08-14; `15-lykn-cli.md` IDs 02-04d, 05-06; `16-testing.md` IDs 01, 02, 05, 06, 11, 15. Recorded G01-G04 discrepancies were applied; this is not a claim about unlisted guide chapters. |
| 5: reference and primary Serde | Full library router `docs/skills/library/SKILL.md`, full OTH guides 05 and 06, all specifically assigned full R source files and both quintal/quartal module facades, and all five assigned Slice01 test files. Required primary Serde source spans loaded: `serde_core-1.0.230/src/de/impls.rs` conversion definitions 129-165 and 285-325, `uint_to_self` and usize visitor region 336-450; full `serde_derive-1.0.230/src/de/enum_externally.rs` through EOF 213; `serde_derive-1.0.230/src/de/struct_.rs` required visitor/map policy spans 1-155 and 230-365; and `serde_derive-1.0.230/src/de.rs` `deserialize_seq` definition 450-553. Source bodies owned by later slices and six nonassigned tests remain only inventoried as data; their hashes are not a reading claim. |
| 6: current S and README baseline | Full `project.json`, `project.local.json`, package `deno.json`, `result.lykn`, `json-reader.lykn` (1-440), `core-wire.lykn` (1-701), `mod.lykn` (1-166), and `test/public_consumer_test.lykn` (1-385). `pitch.lykn`: full requested exports/shape/copier/InvalidInput span 1-220 and complete `unicode-scalar-string?` span 442-459. `README.md` was loaded contiguously through actual EOF 2154: Native setup/check commands, core teaching, source mapping/attribution/license references, and all 12 actual fenced blocks with complete raw bodies. No claim that unrelated README prose outside this assigned population is needed for the current design. |
| 7: required data | Full source-map dataset queried: 154 total rows; exact `owner_arc=arc02` projection 24/24, with 13 production and 11 test/fixture rows. Every selected map SHA was compared against the current pinned R file SHA and all 24 match. Current tracked S package/test/example Lykn population was enumerated and SHA-256 captured: 16 package, 14 test, 7 example files (37 total). README actual fenced population: 12 blocks; raw header-through-closing-fence SHA-256 captured for each below. These are data/readback baselines, not semantic claims about files excluded from the full-read manifest. |
| 8: reference-only history | No historical Arc01 prompts/reviews/retrospectives or final Arc01 gate was required to complete this intake; no claim is made that they were loaded. |

### Source-backed contract readback

The source library and current design keep a sorted, distinct `PcChord` set apart from a `PcStack` whose four pitch classes retain traversal order. `PcStack::to_pc_chord` is an explicit projection; it does not authorize sorting a stack. Source test `crates/mt/tests/quintal/test_stack_contract.rs::stack_order_and_set_order_are_separate` uses literal set `[0, 2, 7, 9]` and quintal walk `[0, 7, 2, 9]`, then expects names `["C", "G", "D", "A"]`. Sorting the stack to reuse set representation is a plausible wrong implementation rejected by that exact test (source lines 200-210).

Selection remains three separate policies: quintal selects its own first legal fifth-walk in source traversal order; quartal independently selects its first legal fourth-walk; duality reverses/complements a selected quintal stack as a distinct operation. It is wrong to derive the selected quartal result by dualizing the selected quintal result. The literal exhaustive source test `exhaustive_stack_selection_matches_independent_495_set_oracle` independently computes both answers for every four-note set, checks each selected walk and renderer, and asserts 13 selected quintal duals differ from the independently selected quartal result (`test_stack_contract.rs` lines 145-195). The fixed `[0,1,6,7]` witness and exact traversal/rendering expected by the design remain required in CC implementation proof.

Raw interval tuples are validated in their submitted order against the source rules before any complement/conversion arithmetic; validation reports the original failing index/value and never sorts, reduces, or silently certifies an arbitrary tuple. Modular interval conversion and complementation are explicit operations. The documented full boundary examples remain binding: byte complements 13→11 and 255→9; reverse plus complement `[6,7,8] -> [4,5,6]`; raw tuple `[255,17,0] -> [0,7,9] -> [3,5,0]`. A raw tuple type is not evidence of a factory-certified legal stack.

Errors retain separate Quintal/Quartal source families, tags, Display strings, causes, equality and conversion rules. The legacy source wording in Quartal `NoLegalStacking` remains exactly “quintal”. Converted Stack causes preserve identity; passive value records copy/freeze known owned structure without freezing caller-owned cause/error objects. Error diagnostics may carry values that do not themselves fail a factory. Wire validation keeps raw text/type/Unicode-scalar checks, selector validation, and model target precedence distinct; typed model maps are strict or permissive per the model table, while passive inner error structs follow Serde's unknown-field-ignore and known-duplicate-reject policy. Externally tagged outer errors require one enum entry; exact struct sequence forms remain accepted. There is no whole-object parse shortcut, recursive unknown-value normalization, or arbitrary depth cap.

The shared passive unsigned domain is integer `usize` from 0 through `18446744073709551615`, accepting a safe JS Number or BigInt through the inclusive maximum; unsafe Number representations must not be accepted or used in arithmetic. Signed `i16` is -32768 through 32767. Wire integer lexical rules reject fractional/exponent forms and negative zero where prescribed. Rust serde's integer visitor uses checked conversion, not clamping/wrapping; the task's exact bound and conversion policy comes from current design, not from treating JS Number as a complete u64.

Caller inputs are not sorted, frozen, or mutated. Constructors copy validated owned arrays/records and freeze their own results. Persistent invariants must still guard public operations after assertion stripping. Exported names must be selectively surfaced by the current package facade.

Musical distinctions remain: unordered pitch-class set; selected ordered fifth stack; independently selected ordered fourth stack; registered/physical voicing with signed pitch and scientific octave semantics; no Slice01 registered roots. The old numeric block discrepancy is a corrected Rust bug, not a compatibility option. OTH root C4 means MIDI 60 as in core; distinct allowed input ranges do not change octave convention.

This phase grants no implementation handoff. Root owns Git/index/ref/worktree/toolchain setup; CDC owns design/review; CC may implement this assigned Slice01 only after the separate explicit handoff. The later native proof must use the exact pinned PATH and DENO_DIR and actual owning cwd from the prompt. It must cover all 495 sets against independent expected quintal and quartal walks/renderings, the 13 dual-vs-independent witness count, full constructor/error/wire/usize/i16 boundaries, old README fence preservation, normal/stripped/re-normalized source imports, staged graph, and fresh external consumer. Nothing in this readback claims any such command was run.

### Required data projections and protected baseline

Source-map CSV command logic: load all rows, filter exact `owner_arc == arc02`, print `source_path, role, lines, owner_arc, inspection, mapped sha256`, then hash the actual R path for each selected row and compare. Exit 0; denominator 154; selected 24; comparison 24/24 true. Source-map historical inspection labels remain unchanged.

| R relative path | role | lines | inspection | mapped SHA-256 = actual R SHA-256 |
|---|---:|---:|---|---|
| crates/mt/src/quartal/constructors.rs | production | 223 | declaration-survey | 748ea3b5de5431fc10f6924f73ad5b1ac3ffb85911ce297f3d834abde96588d2 |
| crates/mt/src/quartal/conversion.rs | production | 14 | declaration-survey | dd773daa90883364607a4bfabe63f9ff0b0ac293eae57bb303e539ff5539a79d |
| crates/mt/src/quartal/display.rs | production | 69 | declaration-survey | 9d7928ce16ff1ec199473dbbf21d771cfd635e7df3fe93cc2ef84e3bd6f7be30 |
| crates/mt/src/quartal/error.rs | production | 92 | declaration-survey | 601726e34145d0802b42a81244d8af52c0f629cb2f64174e15179ccc268379dd |
| crates/mt/src/quartal/interval.rs | production | 49 | declaration-survey | ce9915c30fb85f6b633c29bc263b46551bfc968856a3342bdf6b9502d84f6d53 |
| crates/mt/src/quartal/types.rs | production | 105 | declaration-survey | af75f5cb6771b6ec2901a359ac6e6e586a3ac2d7a17ef74b4ccf6fb177a6be8d |
| crates/mt/src/quartal/voicing.rs | production | 147 | declaration-survey | 4b11883173e1101fd161a6fd0b6c388a6c3b39b3f22b686589f8d174087bbfbc |
| crates/mt/src/quintal/constructors.rs | production | 46 | declaration-survey | f11eb6e123a540a021734b3345210a6d20d73e82a7e105380f160505adbf0c08 |
| crates/mt/src/quintal/display.rs | production | 123 | declaration-survey | cbf13a391d62ba44f759facbd231243084fc7705ba398e2aa59fd7e3cc398d54 |
| crates/mt/src/quintal/error.rs | production | 49 | declaration-survey | 9490c512dd343198ec988a28a63903805cbfa00f6cbe6523bed26796b8bb044f |
| crates/mt/src/quintal/fiber.rs | production | 239 | declaration-survey | 1bba9acdc9b5436356db0a90b5903cf91e9ce9f0b406c007f7c960a3c1d2f784 |
| crates/mt/src/quintal/stack.rs | production | 277 | declaration-survey | 5ad7b080a2467487bbc8ed563cf5a2952426ddeda125629194ce4fb77366b8d2 |
| crates/mt/src/quintal/types.rs | production | 296 | declaration-survey | baa4361b0857b3b8238c9cb64027ee0e6c163d7b05fc28beb4dc2f02496bd3d8 |
| crates/mt/tests/quartal/test_constructors.rs | test-or-fixture | 110 | inventoried-not-fully-read | 82b63d55e914c3bee6877cbb97f6f36a6f0ebcacdc8e7e82711ec43696cd60e8 |
| crates/mt/tests/quartal/test_duality.rs | test-or-fixture | 59 | inventoried-not-fully-read | 8addb3ec20cafba4c1677cfc7fcf2a460240073d  |
| crates/mt/tests/quartal/test_root_constructors.rs | test-or-fixture | 115 | inventoried-not-fully-read | 1f20e29776c9c30c59495f68e00754ec4b4037f47f292ce0a5c66aa49f9b4709 |
| crates/mt/tests/quartal/test_types.rs | test-or-fixture | 196 | inventoried-not-fully-read | e0ec4c8ec9fdad1730f4415ec3c929865938f3bff98b3572d68bad894eea10ec |
| crates/mt/tests/quartal/test_voicing.rs | test-or-fixture | 226 | inventoried-not-fully-read | 8965a0fff9f807b6e78241e856359af78f4bf38dc39f534620030a35675e57dc |
| crates/mt/tests/quintal/test_constructors.rs | test-or-fixture | 67 | inventoried-not-fully-read | 88ddbcee9bb43ed1b2ad78ca119130557a2e11a5a42c7c47d9aabc78323bdec0 |
| crates/mt/tests/quintal/test_duality.rs | test-or-fixture | 228 | inventoried-not-fully-read | 8e3557f13425296794cbf4188eba1c98ce183423e019384908e04c39dcf06c46 |
| crates/mt/tests/quintal/test_fiber.rs | test-or-fixture | 210 | inventoried-not-fully-read | 97077bd24551d4a323bced6b73862b4e80add87036013a144245dc6cd1591025 |
| crates/mt/tests/quintal/test_fiber_orbits.rs | test-or-fixture | 214 | inventoried-not-fully-read | e9d2a67694c4d3cc738e4b6f451eb0254f53061f5104d19f17adb5d079844bad |
| crates/mt/tests/quintal/test_stack_contract.rs | test-or-fixture | 607 | inventoried-not-fully-read | a8f4da82dc81af9f6205c859be533c99ba84bbb1cff10cd771a84556495ebd1d |
| crates/mt/tests/quintal/test_types.rs | test-or-fixture | 250 | inventoried-not-fully-read | c23f2be210e11070cb67251989e5e09ec46a39587ddad7478b11d897e845f7b3 |

S baseline query: `git ls-files packages/music-theory test examples`, select tracked `.lykn/.lyk`, SHA-256 each file; denominator 37 (package 16, tests 14, examples 7); exit 0. README query enumerated each opening fence to its closing fence through EOF and hashed each raw range header-through-close; denominator 12, EOF 2154; exit 0. These hashes establish the intake baseline only; no post-change comparison has occurred.

| S tracked path | SHA-256 |
|---|---|
| examples/chord-inversion.lykn | 3c2b42767db7d040655b2b6340279b53f4e239fe88861a56d8ea622431d4896d |
| examples/chord-recognition-output.lykn | 00651042e492701121864e7579247718e5d6652483ad42be66e2c780297bb6ec |
| examples/core-wires.lykn | c985b6c97223ca315336bc6ab143f088cd424d8ca6e039e20a5ee27317882e86 |
| examples/interval-motion.lykn | 6cf8cf01d3e789d5622c6fe49033083c154eed984c4251cb4aba15260256babd |
| examples/key-signature-context.lykn | 47ce059f28fbed4aed3114f3a38764c895b7636dcc7a1ccbd82600c37df1913d |
| examples/scale-realization.lykn | 0f10aaed8814627d475833efbff727677dd7ed9afa035e8c48890e0413c98db6 |
| examples/spelled-sound.lykn | 4e41886c4a8a1a69a4c5167705f4b5b67588b2bd838e74d22dca4e5811b74b91 |
| packages/music-theory/chord-recognition.lykn | 0e70d35d5bf044881b57ab801b8559ceb668845251e9b5d4b10df83f49ab48b3 |
| packages/music-theory/chord.lykn | e6af0c62ef9be7f9dc7126e0965600619e660b28b39c578d29bec7f42dc8871c |
| packages/music-theory/contextual-pitch.lykn | 3e613dac634f094b05c90b759a66cdad48fc14b072328606543ee00a18077f7e |
| packages/music-theory/core-wire.lykn | 40b7b5b2297a3a02f5b5350a37ceff6bc869da4829953eae3494c158756b0a67 |
| packages/music-theory/errors.lykn | e660ad8ae6d50f3b62acd08bfbf7c361fe56f2090fbd4325cb7d00b74d114074 |
| packages/music-theory/interval.lykn | d364709bd6855305d25f09e88032764096e2ca31202330a1cc8ddfea2365e548 |
| packages/music-theory/json-reader.lykn | 5169d872c1549c2b54d1f6660cabd726aaa88c5ccd62269479f40b98cc0026c3 |
| packages/music-theory/key-signature.lykn | e4192b76f619524bf0d1bef82f8386fbeeba0ed6e8b4ec7b76364e7d2b77d718 |
| packages/music-theory/mod.lykn | e2b4f6d2571691f960ea8a8e7fe1ec6c420b9ad54305dd826b497f44b845f22a |
| packages/music-theory/note.lykn | fd0ffb7674364b7db7718840d614f1cc641dc2b8c7cdca25ce0aa97afa78e02a |
| packages/music-theory/notes-output.lykn | 461ac6b214bdf9234184253e6ed312af6337be5f8d8af71fc6eab0a3b421f661 |
| packages/music-theory/pitch.lykn | 82073ea99797658a87f232a7d5852d2c445e5b7617eb6ec9200a3704f6d822a9 |
| packages/music-theory/result.lykn | 93d5d5b5ab542f785011609f988a87a9c80e722a55ba5de7ca111874056a5cae |
| packages/music-theory/scale-recognition.lykn | bf5ba4b92319ad9c31b0d599fa35d5ec6feb7405f9841fddf325b20913faa789 |
| packages/music-theory/scale-vocabulary.lykn | ba0abf83b0c0ee65b1a48aea35afd981d80c991b4f1a9d65f6566e6aa06e750a |
| packages/music-theory/scale.lykn | 271600a1d0f1e48b6a40a45e96e4933016dc42a9cf498679f7d7d879a08e3b84 |
| test/chord_recognition_test.lykn | d6667c90bb5391dfc06b4c02f519c463a4c64f63c9352328a8f009c811d264e4 |
| test/chord_test.lykn | 9ccdd5fc1e24f4b92f045ddfab675eb832fc3255250cf44d5d10a5b085429818 |
| test/contextual_pitch_test.lykn | 37cd1995ccfa5f52d656e9ddda006b572cd1ef81e0e10badab0da70e76c8b73a |
| test/core_wire_test.lykn | c106be19fdf2282b2b7bb3b091e7c40d88cbe0d6750b422406429afc37b74f35 |
| test/errors_test.lykn | 9de2a74142eef56eb73226f0c432418a089230346c62b86a58224cf83641b88b |
| test/interval_test.lykn | dcc9939dc0d08e51980353484e76246216c515a2dab5c8adfc764ca1caa0dc96 |
| test/key_signature_test.lykn | 8eb88113e81ebe2d701b81d3d1e88d51fbac22ee42ca0c0189a593b5a45f7a72 |
| test/note_test.lykn | b068b1b59c4f5f0053c9f7d66811647eb16ecf844197cbd179bce45b86373c8e |
| test/notes_output_test.lykn | 22fe1f168035d81bf57dbb02c55eb7a4fb4a59879b3231a0fcccc236cb070847 |
| test/pitch_test.lykn | a10e1dd66ad2f8a79975d3930f1bac14e10c8d76a0ecc999ae7d73cb06d12f9a |
| test/public_consumer_test.lykn | 4162bea4a74b134a99ee73bfe63eaf9417189096b4932c0e153307c11ea73ec4 |
| test/scale_recognition_test.lykn | 03dbb38db8e630f8f10d2c41342dc924ae21704271583369f73bf2c285b959f7 |
| test/scale_test.lykn | 147902427478a90ab071bc2f5d31343f7567b952c337429011cefe0b8ab0b06e |
| test/scale_vocabulary_test.lykn | e2b8c2b762265f76aba19fd74212e78db8b0d465a67cdab396fd73fb8f668254 |

| README existing fence | header-through-close lines | SHA-256 |
|---:|---:|---|
| 1 | 26-28 | ae705251ef38b1b11518e571142f787bced840a2343aacfe9668c43b5c304d87 |
| 2 | 35-43 | 5180b52ac6532cb414689b2d8a0ea1d5a73fbd5a1e6995d4fcdcda4389957626 |
| 3 | 60-68 | ecd62dfc582923332fea1d02694a71be77d57e50faea7f0f282ed940557900fd |
| 4 | 81-92 | 8e4b285cc3af6e83c16648280f78e91a2b603ad3a12298fb8d7957061ab3941d |
| 5 | 102-106 | 3f08f058954f8780e8bd8f0f9e9d1f4bab5d87375fd900b3beb6cd7d6faf4042 |
| 6 | 130-140 | d2b77d03c0014302536d93da1f03f852163e4661ec162d9d954903dd40b5685b |
| 7 | 169-182 | 6e167996fd7143f6b9d6ef9ccae077ef59915601fc1adad4232c463a87ab8960 |
| 8 | 214-299 | e2998f49b2b105082a4cf97c254b64ee9dc9240490fe68c27f8eb15d368eeb38 |
| 9 | 307-315 | 7f934e42f302c47f816b390538c1a2bdb002cb56164a0c77a7c342303b60e496 |
| 10 | 431-773 | 742293607aa36858b4b852393a435b2c1dbd0bce418eadf47a921da0724c3354 |
| 11 | 829-1385 | f83ebf84a686e559046dced70d9731eaf97b280e7758170d65de8e226de55f5a |
| 12 | 1450-2154 | 691638b42aaff69166a59223c5053da637d5e1f5fd841cad7231dd509ef8056f |

### Intake errors, correction, and return status

The first aggregate read of several required paths exceeded the available output/context and was not accepted as complete evidence. It was recovered with isolated contiguous file/range reads (including README 1-300, 301-600, 601-900, 901-1200, 1201-1500, 1501-1800, 1801-2154; core wire 1-220, 221-440, 441-701; assigned public consumer 1-170, 171-385; pitch 1-220 and 442-459; and primary Serde spans above). No failed/clipped output is counted as body reading.

Return to CDC: current assigned manifest is complete for intake; this evidence is for CC/CDC concordance only. No source/native custody is accepted yet. CDC+Root must compare actual reads, identities, current S protected baseline, and this readback, then issue the separate explicit handoff before any implementation or native action.


### Post-append transcription corrections (append-only)

An audit immediately after appending compared each recorded SHA-256 against its actual pinned file. The independent source-map comparison remains 24/24 true; the following two values in the tables above were copied incorrectly during transcription, not produced by the query. Preserve the original attempt as history and use these corrected values:

- R `crates/mt/tests/quartal/test_duality.rs`: full mapped/actual SHA-256 is `8addb3ec20cafba4c1677ac7cfc46ee2e3d886e2b98fb5d8f4ecbf87c62130cb` (the table's 40-character value was incomplete).
- S `test/chord_recognition_test.lykn`: SHA-256 is `d6667c90bb5391dfc06b4c02f519c463a4c64f63c935081afa7785f7460f66a3`.

Audit result: R table 24 rows, 1 transcription discrepancy, all actual map-vs-R comparisons 24/24 match; S table 37 rows, 1 transcription discrepancy; README fence table 12 rows, 0 discrepancies. All three are now explicitly recorded. No source, Git, toolchain, build, or test action occurred.


### Arc02 projection column clarification

The 24-row R table above is the exact `owner_arc=arc02` filter; therefore every displayed R row has `owner_arc=arc02`. The query printed that column for all 24 rows before the compact table was transcribed. Counts are 13 production and 11 tests/fixtures; no row outside that filter was represented as fully read.


### Clarification: raw interval tuples versus stack recipes

The earlier raw-tuple sentence must be read with this distinction. `make-interval-structure([255, 17, 0])` succeeds because it validates the tuple's byte-domain ingress and preserves those raw values; `interval-structure-legal?` is false for that tuple. The explicit conversion sequence is `[255, 17, 0] -> [0, 7, 9] -> [3, 5, 0]`. A raw tuple factory does not reject a tuple merely because its steps do not form a legal stack.

`PcStack-from-intervals(Quintal, 0, [19, 7, 7])` is a different boundary: it rejects the first supplied recipe step before modulo conversion, with exact `Stack.IllegalStep(kind Quintal, index 0, semitones 19)`. Thus byte-domain ingress failures (including their supplied index/value) are distinct from stack-step legality failures; only the latter applies legal stack constraints. This is an intake clarification, not an implementation or test result.


Clarification correction: the exact expected passive error record is `{tag:"IllegalStep",family:"Stack",kind:"Quintal",index:0,semitones:19}`; the kind string is exactly `"Quintal"`.


## Phase II source/native custody grant (Root, 2026-12-13)

Root's explicit handoff after CDC concordance authorizes CC `/root/lykn_arc02_cdc/oth_cc` to implement the preserved initial Slice01 prompt `61962c7bafe72de938feaf061f5c1ef54631dec8` under its exact 11-path allowlist and pinned native gates. Root verified the corrected raw-tuple/recipe readback and S baseline `release/0.1.x` `5ceec1ba4bb1adba28c16a51880af82e4f0235b2`, clean with empty index. Planning packet commit is `8b00260a6d3c0c8406a06b94f76e9353cd4d4387`, reported clean at handoff. This records the actual custody transition; it does not transfer Git/index/ref/worktree/toolchain setup ownership from Root.

Authorized source paths only:
- New `packages/music-theory/oth-intervals.lykn`, `oth-errors.lykn`, `pc-chord.lykn`, `oth-wire.lykn`.
- Append internal helper exports only in `packages/music-theory/core-wire.lykn`; selectively add names in `packages/music-theory/mod.lykn`.
- New `test/oth_sets_test.lykn`, `test/oth_wire_test.lykn`; append tests/imports to `test/public_consumer_test.lykn`.
- New `examples/oth-sets-and-stacks.lykn`; append the approved teaching/example block to `README.md`, preserving all 12 baseline fence bodies.

No other source/config/generated/SDK/sibling path is authorized. All native subprocesses will run with explicit cwd S (or the actual new external-consumer cwd) and `PATH=/tmp/lykn-music-theory-toolchain-99a09c7f/build/debug:/tmp/lykn-music-theory-toolchain-99a09c7f/runtime:$PATH`, `DENO_DIR=/tmp/lykn-music-theory-toolchain-99a09c7f/deno-cache`. No raw Deno/Node. The required assertion-stripped same-source/same-output restoration, fresh normal build/test, staged dist graph inspection, and isolated public-map consumer remain required. Root retains all Git/index/ref/worktree/setup operations; source candidate commit will be requested through CDC/Root with the exact allowlist before final custody release. No implementation is self-accepted; CDC performs independent review.

## Phase II implementation and verification evidence (CC, 2026-12-14 America/Chicago)

### Live source identity and scope

At final validation, S remained at HEAD `5ceec1ba4bb1adba28c16a51880af82e4f0235b2`, the pinned `release/0.1.x` baseline. The index was empty. The working tree contained exactly the 11 authorized source paths: the four new OTH modules; internal helper exports in `core-wire.lykn`; public facade names in `mod.lykn`; two new focused tests; the appended public consumer test; the approved `examples/oth-sets-and-stacks.lykn`; and README additions. `git diff --check` returned 0. No Git/index/ref/worktree mutation was performed by CC.

I initially created and ran the example at `examples/oth-representations.lykn`, which was not the exact example filename in this allowlist. Before dependent final validation I verified that file was my own newly created untracked file, moved it to the authorized `examples/oth-sets-and-stacks.lykn`, updated the README's command/link references, and confirmed the original path was absent. The initial wrong-path runs remain history and are not counted as final approved-path evidence. No source, API, or iteration scope changed.

### Implemented behavior

- `IntervalStructure` and `QuartalIntervalStructure` are immutable copied three-byte tuples. Their factories check tuple shape and byte-domain ingress only; family legality is a separate query. Structure conversions reverse tuple order and complement each byte modulo twelve. The verified sequence is `[255, 17, 0] -> [0, 7, 9] -> [3, 5, 0]`.
- `PcChord` owns a sorted four-element pitch-class set. `PcStack` owns a kind and ordered four-element traversal. Quintal and quartal selectors choose independently; paired duality reverses a quintal walk and changes kind. Stack recipes validate byte-domain ingress before family step legality and modulo accumulation.
- Passive OTH errors preserve exact family/tag payload fields; formatting and equality include family-specific numeric payloads and nested stack causes. Stack-to-quartal wrapping retains the caller's exact cause object and does not freeze that cause.
- Canonical wire encoders/decoders cover sets, ordered stacks, both raw tuple types, StackKind and OTH errors. The public facade exports the selected API surface; core JSON helpers are exported only for internal module reuse.
- README explicitly distinguishes modular PC step families from written interval spelling/quality: a six-semitone step alone does not establish a diminished fifth. It explains the separate set, stack, raw tuple, error and wire contracts.

### Validation history and final gate results

Early focused attempts exposed actual defects and were corrected before final gates: test loop/array callback placement; a PcStack duplicate-check loop that accidentally enclosed step checks and the success return; structure encoders stringifying the wrapper instead of its tuple; and wire error branches whose scoped bindings were not returned. The first focused README run also found a duplicate doctest macro import. The public consumer first reported a query-return access mismatch. Each was repaired within this initial assignment and focused gates were rerun. These failed attempts are preserved as history; only the following final results are acceptance evidence for the current bytes.

All native commands used cwd S except the explicitly external consumer, with `PATH=/tmp/lykn-music-theory-toolchain-99a09c7f/build/debug:/tmp/lykn-music-theory-toolchain-99a09c7f/runtime:$PATH` and `DENO_DIR=/tmp/lykn-music-theory-toolchain-99a09c7f/deno-cache`.

- `lykn build`: pass.
- `lykn check` over all current package, test and example `.lykn/.lyk` files: 44 files pass.
- `lykn lint packages test examples`: no findings in 44 files.
- `lykn fmt --check` over all current package, test and example `.lykn/.lyk` files: pass.
- `lykn test test`: 16 test files, 122 passed, 0 failed.
- `lykn test --docs README.md`: 10 blocks, 10 passed, 0 failed.
- Every repository example ran, including the final approved OTH example. Its output includes the set `C–C#–F#–G`, quintal `C–F#–C#–G`, independent quartal `C#–G–C–F#`, the expected tuple conversions and `illegal Quintal step at index 0: 19 semitones`.
- Focused OTH sets suite: 6/6, including an independent walk oracle and independent renderer/fallback expectations for all 495 unordered four-PC sets; 228 legal quintal sets, 228 legal quartal sets and 13 paired-dual/independent-quartal differences; comparator opposing-order witnesses; traversal identity; ownership/frozen-query controls; tuple and validation precedence boundaries.
- Focused OTH wire suite: 4/4, including canonical shapes, strict malformed-wire rejection, raw tuple roundtrips, StackError u64 max and nested wrapper roundtrip.
- Public facade consumer: 8/8.
- README's 12 pre-existing fenced blocks were compared against S HEAD byte-for-byte: 12/12 unchanged. The current README has 14 total fenced blocks because the append added one JSON illustration and one OTH doctest.

### Assertion-stripped mode, explicit restoration, and import hashes

For the final test bodies, each actual `packages/music-theory/*.lykn` source was compiled with `lykn compile --strip-assertions` to its normal, same-path `target/lykn/build/music-theory/<module>.js`. The full suite passed 122/122 in this mode. The post-loader SHA-256 values for all 20 package JS modules were:

| Module | SHA-256 |
|---|---|
| chord-recognition.js | 2364f6f8fecd11a715037ffd133d7b13e95d162c3f120ac63b5cb1c1c93a5f87 |
| chord.js | 0c192bcbc01cfd34ddeb3a00775762a57129c2373c21d886373ef4dbafb5e037 |
| contextual-pitch.js | dc2ea5024b9d23ffde6e06de8e67188f5ac653bcca31315a964b88727eac24f5 |
| core-wire.js | 231e90d69e12057e0b947d3af6307fa7a3c911b62dc3dec8d634c6ca74193e04 |
| errors.js | d7b096fa6d9f301497866e160ed9f941dce2e614c4f2bf7803af53b16d31cabd |
| interval.js | c492f87ffcce93b5e0dd9ad116d23b95297939848316c889eb0e944b924b621c |
| json-reader.js | c00fa5e8ffccd9794f4315d0004cf7ea601eafcdb9e747e1283e0fb1d5958570 |
| key-signature.js | 73daf510c42eff5e93825d3ceb25ec57fc20e925988ba15a516d15be07804b52 |
| mod.js | fd203f3a3f6bdbfedad57fa74851807a6c6b72814e2cf013dab7a6ff5f330de7 |
| note.js | 7faf063667b776bcdad531bfa65b79a0fdb639a1ea898c154d52645d50de608f |
| notes-output.js | 855d61434aa5eab4f3081dfdfc2c1ed625809dc1a8550d9ce14367ff0211e804 |
| oth-errors.js | 1b85cdf872db12b2ca94daf3e4a6dead9c65bd058013774c4cd4f007e3c06367 |
| oth-intervals.js | 4d00a03437b86bd3ec33e8c667836062e6bf6e4330b0895b9033ebaf53626841 |
| oth-wire.js | 522077f967061514683697e55740463ebf634ca406a3fcc161ef35703223eecb |
| pc-chord.js | 5643db871a107bb84b3971f3f71f1ff8925036d2f054988c3d2de5282dee9737 |
| pitch.js | ef2916affcc04ad4ee43f7f25fe91f5b0f0850537f3df0d164d1bba3a5399a79 |
| result.js | 3d76067ed4ad1974186ead8a3981962543fdae97f303979cfd72c6f1bc3ea317 |
| scale-recognition.js | 615e3e7dc52d3e9583596aa3ba2652a68610ffef528e34ace59964f2a9f52961 |
| scale-vocabulary.js | b379b273885feeaa2c573b8527b362c1627f8abbb70af55be968eadcc30e4d2b |
| scale.js | 0830242b22b04ebf2d0fd13b015270f3a8c7ddbff114057c6a71a9b9502cd026 |

A shell EXIT restoration path then recompiled each same actual source normally to the same module path and reran the full suite: 122 passed, 0 failed. Normal post-loader hashes for the same 20 modules were:

| Module | SHA-256 |
|---|---|
| chord-recognition.js | 579c489c3588c61cc5a59cf8534b05e8c40c898fb599f78158da43c8d6e5d3d0 |
| chord.js | 02f350553b517cdbbed998e4948a85f57241ddeda6938df886c605bf2572eea2 |
| contextual-pitch.js | d2a20b9b68a3a646e30127309f8dd0062c975eae9c8f82b1487e156632283662 |
| core-wire.js | a37b70f16964c617178578f2ecfd1bc6dd1c1d71cffd42a04ab412edb85c2336 |
| errors.js | d460f1e3df8f48f1d7ef2ffd2acf6283bf7e94f0c84e244c0fbb942c02a94ce8 |
| interval.js | f4b6a2752d659ce9916fbdba5f4ac4a45813c911fbc5082a7cc40f23b6b652df |
| json-reader.js | 8e9f4f319abe087d9cf8b4a8c8c176cecad5c865a4b5c103cd59bf358631fbab |
| key-signature.js | c3b549a32402d850b7054da5dc0a84235af5039e8eb86d81f028e8f9fc5ad5a3 |
| mod.js | fd203f3a3f6bdbfedad57fa74851807a6c6b72814e2cf013dab7a6ff5f330de7 |
| note.js | bcba55440a7208682918cb6b33b2df4208f0ac3c1fb8cd1dbb455b5271683f3f |
| notes-output.js | 9f7b47f19d08bb9db2a02771a0c6758295cd32a4ac4e83bb561645a92766697e |
| oth-errors.js | 0bc5e434ebd152d76eff1493885dc94f0f2be4590a436238200f583655992024 |
| oth-intervals.js | a031e01207738d9b8760015756f99956dc27fd6a4932bc506f943b76e1b2e7f2 |
| oth-wire.js | 555921026d6c1d5a0350aa794c68e8677cec2918aad55d4041d4fa7bb6162e19 |
| pc-chord.js | 5f18b0ebb6ab61de2f0fd8515d488b5d6e93dc0e6c63f9bdadc57298d9916e95 |
| pitch.js | afbbdfbc5c39a65bee8202dc8be736c17bdad982af78cd9269fbe17cfb128185 |
| result.js | 3d76067ed4ad1974186ead8a3981962543fdae97f303979cfd72c6f1bc3ea317 |
| scale-recognition.js | 4a56cabac337add731ebf7981768dec1201d4b129c65a0b0c8f31811953907c9 |
| scale-vocabulary.js | 382671f390fb8f6214f2eb68341e849387da0b8a6cf0fe6a5f6c5384cc0d600f |
| scale.js | cd0ca55acd087d18b4c66b6b0d893eebdbbc2b3254015b8983b46617f0cc8f2b |

### Distribution inspection and external consumer

`lykn dist` staged `target/lykn/dist/music-theory/`. Inspection found 20 JS modules and 20 `.d.ts` files. Every staged JS import is a resolvable relative `./` path; there are zero external runtime imports and zero missing relative imports. The staged README contains the OTH section. Concrete build declarations include generated function signatures but use broad types such as `unknown`/`object`; the build has no `mod.d.ts`. Staged declarations are forwarding stubs (for example, `export * from "./mod.js"`). No TypeScript typed-facade claim is made, per inherited N01/P06 limitation.

The staged npm metadata says Apache-2.0 while the staged `LICENSE` heading is MIT. This is an inherited pinned SDK distribution-writer limitation recorded as N01/P06 in the design and prompt: the SDK hardcodes npm fields, the source LICENSE is the original MIT text, and no supported source config override exists. CC did not change package metadata, LICENSE, generated output, config or SDK. Publication ownership/disposition remains with P06/Arc06; this candidate is not release-ready on that basis.

A fresh `/tmp/lykn-music-theory-oth-consumer-20261214` consumer has a single `project.json` import mapping, `music-theory` to the staged public `mod.js`, and no SDK, testing or local-source overlay. From that external cwd, `lykn check main.lykn` passed and `lykn run --no-prompt main.lykn` completed the full OTH task with the expected set/stack output, tuple conversion and exact stack-step diagnostic.

### Custody status

Final validation is complete for the authorized initial Slice01 candidate. The candidate remains uncommitted at the pinned S HEAD with an empty index; implementation is not self-accepted. Root retains all Git/index/ref/worktree/setup operations. CC requests the exact 11-path scoped candidate commit through CDC/Root, followed by independent CDC review. No Arc03, Main integration, push, publication or release work is authorized by this return.

## Candidate pin and full custody release — 2026-12-14 America/Chicago

The preceding custody paragraph records the state at CC's candidate request and is retained as history. Root subsequently committed the exact11 authorized paths as `3ec20b978fef00d71e334bd72fed45668d7f3b2f` and reported S clean/index empty. CC confirms full release of S/source/native/build/test/loader custody and no running process; no source/native work followed release. The candidate is proposed-done only, pending CDC's independent review. This later pin corrects the earlier uncommitted-at-request status without rewriting that chronology.


### Root planning-commit formatting check - 2026-12-14

The first staged check rejected two trailing Markdown hard-break spaces on closing-report lines 3 and 4. Root restored only its four newly staged paths to the previously empty index, removed only those two trailing-space pairs, and retained all doer claims and the six original criterion fields. This was a planning-format correction; source candidate 3ec20b9 and native custody were unchanged.


## Correction01 PhaseI intake and readback — 2026-12-14 America/Chicago

This is the actual read-only preflight for preserved `cc-prompt-iteration01.md` (refinement 1/5), issued to the same selected CC context. It supplements the initial intake without rewriting its chronology. No source/native/build/test/compile/run/dist/loader action or product edit occurred during this correction intake. Root still owns Git/index/ref/worktree/toolchain setup; S/source/native/build/test/loader custody remains HELD pending CDC concordance and a separate explicit Root grant.

### Current input state

- P HEAD: `d9209bbaef805c0d5aa31a87c85f3cd0a5e7bc58`. The actual current dirty P diff consists only of CDC's receipt/dispatch additions to `arc02-oth-representations/arc-plan.md` (v1.3 status/history) and `.../slice01-sets-and-stacks/slice-plan.md` (dispatch plus CDC reload-receipt correction). The P index is empty. These additions record correction01 PhaseI as read-only and the actual project-plan 261–265 recovery; they do not change musical/API/source scope or authorize implementation. The updated closing report and CDC verification are current and read; CDC's final receipt correction is loaded.
- S `release/0.1.x` HEAD: `3ec20b978fef00d71e334bd72fed45668d7f3b2f`, clean with empty index. This is the returned candidate pin named by the correction prompt. There are zero working-tree/index changes relative to that HEAD at intake. The prompt's eight paths describe the permitted future correction scope, not current edits.
- R `release/0.7.x` HEAD: `b5fc62a80ecf242abe8596e52b31655f44e3589a`, clean with empty index.
- T was not invoked or mutated. Its pinned identities and explicit future environment remain as recorded in the prompt. No native evidence is claimed here.
- Current P `porting-notes.md` SHA-256 is `53ad7cf83e5add017f4ffd4abdb268e0cfa36124d77142031edd4897e3b9adaa`, identical to the body at issue pin d9209bba. The full 285-line file had been loaded in contiguous ranges 1–100, 101–145, 146–180, 181–220, 221–260, and 261–285 at the earlier actual intake cutoff; lines 261–285 were reloaded through actual EOF for this checkpoint. This is body availability/read evidence, not an attention or cognition claim.

### Correction01 required-reading manifest

| Item | Actual coverage and disposition |
|---|---|
| 1. Required-full current assignment and authority | Complete correction prompt (88 lines; initial aggregate output clipped and was recovered as contiguous 1–45 and 46–88); current S `AGENTS.md` was fully loaded at its unchanged 3ec20b9 body; current slice plan, slice ledger, CDC verification and closing report are loaded through their current bodies. CDC's newest append in `cdc-verification.md` and `slice-plan.md` was read after it arrived. Complete current notes are identified above. Historical failed claims remain historical. |
| 2. Shared design, project and arc inputs | Design's initial architecture 1–47, D01–D07 and adjoining ownership/wire decisions, Slice07 348–447, Slice01 448–540 were retained from the actual complete earlier loads at the same current P content; correction 541–547 was reloaded now. Project metadata, DoD, boundaries/dependencies, full roadmap, authority/workflow and final whole-Arc02 v1.21 section were loaded at their actual scoped ranges; project ledger and Arc02 arc-plan/arc-ledger were read fully. The post-issue CDC plan append was read in the exact diff. No unrelated design history is represented as current instruction. |
| 3. Current product and accepted helper | Actual complete current S bodies previously loaded at this exact clean 3ec20b9 pin: all four OTH production modules; both focused OTH tests; exact 137-LF example; complete current `mod.lykn`; OTH imports/tests and `public-value`/`public-error` definitions in the public-consumer file; complete new README OTH section plus source-attribution/Native workflow; protected `core-wire.lykn` 1–245 and `wire-string-value` through EOF. No body is inferred from the source diff or file hashes. |
| 4. Pinned Rust primary and relevant tests | R router, manuals 05/06, both module facades, `quartal/constructors.rs`, all assigned error/display/stack/conversion/interval sources and required type sections were loaded at R b5fc; the previous complete load of guide05 and source bodies remains at its earlier actual cutoff, while guide06 and constructor/facade bodies were loaded now. Relevant complete test bodies: quintal `test_types.rs` and `test_stack_contract.rs`, quartal `test_types.rs`, `test_constructors.rs`, `test_duality.rs`. A wrong path attempt for the quintal type-test file failed before read and was immediately corrected to the pinned mt-rs path; only the successful corrected path counts. Later-owned graph/physical methods are not claimed implemented or fully inspected by this correction. |
| 5. Framework, native guide and exact Lykn contract | Correction prompt's initial-prompt items 3–5 were read in full. Framework skill's clipped 481–540/final ranges were recovered as 481–500, 501–540 and 541–587; posture guide's clipped ranges were recovered contiguously through 253. Posture, structural-pulls, collaborative-rights; prompt-authoring 1–532; WV ledger 1–115, evidence 1–72, independent verification 1–147; testing discipline 1–91 and validation gates 1–132 are fully loaded. Methodology's Notes for Codex, Roles/shared invariants, and Autonomous Mode 330–585 were loaded. PM README and PM01–03 required paths/sections remain actual earlier full/section loads. PM04/WV03 closeout guides are conditional and not triggered by this PhaseI intake; reload before a future close if their actual bodies are no longer available. Lykn SKILL 1–808 and host contract v2 1–79 were loaded through EOF; Anti-Patterns preamble and IDs 01–17 were loaded 1–344, including hard SKILL line 599 rule (`?` in expression position; `if` in statement position). Required philosophy and selected core/API/type/project-structure/CLI/testing sections were loaded at the prompt's exact boundaries. No unlisted Lykn chapters are claimed. |
| 6. Pinned local Serde visitors | Required local `serde_core-1.0.230/src/de/impls.rs` spans 129–165, 285–372 and 373–450 are loaded, including `uint_to_self` and usize's `deserialize_u64` conversion path. Full `serde_derive-1.0.230/src/de/enum_externally.rs` 1–213 is loaded. `de/struct_.rs` 50–155 and 230–365 are loaded; the separately located `de.rs` `deserialize_seq` definition 450–553 is loaded. These establish visitor policies only; they do not imply a general Rust Deserializer implementation. |
| 7. Required-data queries | Complete current Arc02 source-map projection and every reference hash comparison are recorded below. Current S package/test/example population, empty source diff, and old README fence comparison are recorded below. Data checks are separate from body reads. |

The framework conditional close guides are not silently counted as correction PhaseI obligations. The original initial prompt and its initial cutoff remain preserved; this row is only the current correction manifest account.

### Required-data results

The source-map query used `csv.DictReader` on the 154-record `J/artifacts/source-map.csv`, selected only `owner_arc == arc02`, projected all listed columns, resolved each `source_path` under R, and SHA-256 hashed each actual file. Exit 0; denominator 154 source-map records, filter population 24 (13 production, 11 test-or-fixture), missing files 0, hash mismatches 0. Columns `source_path/role/lines/owner_arc/inspection/map_sha256/actual_sha256/result`:

| source_path | role | lines | owner_arc | inspection | map SHA-256 | actual SHA-256 | result |
|---|---|---:|---|---|---|---|---|
| crates/mt/src/quartal/constructors.rs | production | 223 | arc02 | declaration-survey | 748ea3b5de5431fc10f6924f73ad5b1ac3ffb85911ce297f3d834abde96588d2 | 748ea3b5de5431fc10f6924f73ad5b1ac3ffb85911ce297f3d834abde96588d2 | match |
| crates/mt/src/quartal/conversion.rs | production | 14 | arc02 | declaration-survey | dd773daa90883364607a4bfabe63f9ff0b0ac293eae57bb303e539ff5539a79d | dd773daa90883364607a4bfabe63f9ff0b0ac293eae57bb303e539ff5539a79d | match |
| crates/mt/src/quartal/display.rs | production | 69 | arc02 | declaration-survey | 9d7928ce16ff1ec199473dbbf21d771cfd635e7df3fe93cc2ef84e3bd6f7be30 | 9d7928ce16ff1ec199473dbbf21d771cfd635e7df3fe93cc2ef84e3bd6f7be30 | match |
| crates/mt/src/quartal/error.rs | production | 92 | arc02 | declaration-survey | 601726e34145d0802b42a81244d8af52c0f629cb2f64174e15179ccc268379dd | 601726e34145d0802b42a81244d8af52c0f629cb2f64174e15179ccc268379dd | match |
| crates/mt/src/quartal/interval.rs | production | 49 | arc02 | declaration-survey | ce9915c30fb85f6b633c29bc263b46551bfc968856a3342bdf6b9502d84f6d53 | ce9915c30fb85f6b633c29bc263b46551bfc968856a3342bdf6b9502d84f6d53 | match |
| crates/mt/src/quartal/types.rs | production | 105 | arc02 | declaration-survey | af75f5cb6771b6ec2901a359ac6e6e586a3ac2d7a17ef74b4ccf6fb177a6be8d | af75f5cb6771b6ec2901a359ac6e6e586a3ac2d7a17ef74b4ccf6fb177a6be8d | match |
| crates/mt/src/quartal/voicing.rs | production | 147 | arc02 | declaration-survey | 4b11883173e1101fd161a6fd0b6c388a6c3b39b3f22b686589f8d174087bbfbc | 4b11883173e1101fd161a6fd0b6c388a6c3b39b3f22b686589f8d174087bbfbc | match |
| crates/mt/src/quintal/constructors.rs | production | 46 | arc02 | declaration-survey | f11eb6e123a540a021734b3345210a6d20d73e82a7e105380f160505adbf0c08 | f11eb6e123a540a021734b3345210a6d20d73e82a7e105380f160505adbf0c08 | match |
| crates/mt/src/quintal/display.rs | production | 123 | arc02 | declaration-survey | cbf13a391d62ba44f759facbd231243084fc7705ba398e2aa59fd7e3cc398d54 | cbf13a391d62ba44f759facbd231243084fc7705ba398e2aa59fd7e3cc398d54 | match |
| crates/mt/src/quintal/error.rs | production | 49 | arc02 | declaration-survey | 9490c512dd343198ec988a28a63903805cbfa00f6cbe6523bed26796b8bb044f | 9490c512dd343198ec988a28a63903805cbfa00f6cbe6523bed26796b8bb044f | match |
| crates/mt/src/quintal/fiber.rs | production | 239 | arc02 | declaration-survey | 1bba9acdc9b5436356db0a90b5903cf91e9ce9f0b406c007f7c960a3c1d2f784 | 1bba9acdc9b5436356db0a90b5903cf91e9ce9f0b406c007f7c960a3c1d2f784 | match |
| crates/mt/src/quintal/stack.rs | production | 277 | arc02 | declaration-survey | 5ad7b080a2467487bbc8ed563cf5a2952426ddeda125629194ce4fb77366b8d2 | 5ad7b080a2467487bbc8ed563cf5a2952426ddeda125629194ce4fb77366b8d2 | match |
| crates/mt/src/quintal/types.rs | production | 296 | arc02 | declaration-survey | baa4361b0857b3b8238c9cb64027ee0e6c163d7b05fc28beb4dc2f02496bd3d8 | baa4361b0857b3b8238c9cb64027ee0e6c163d7b05fc28beb4dc2f02496bd3d8 | match |
| crates/mt/tests/quartal/test_constructors.rs | test-or-fixture | 110 | arc02 | inventoried-not-fully-read | 82b63d55e914c3bee6877cbb97f6f36a6f0ebcacdc8e7e82711ec43696cd60e8 | 82b63d55e914c3bee6877cbb97f6f36a6f0ebcacdc8e7e82711ec43696cd60e8 | match |
| crates/mt/tests/quartal/test_duality.rs | test-or-fixture | 59 | arc02 | inventoried-not-fully-read | 8addb3ec20cafba4c1677ac7cfc46ee2e3d886e2b98fb5d8f4ecbf87c62130cb | 8addb3ec20cafba4c1677ac7cfc46ee2e3d886e2b98fb5d8f4ecbf87c62130cb | match |
| crates/mt/tests/quartal/test_root_constructors.rs | test-or-fixture | 115 | arc02 | inventoried-not-fully-read | 1f20e29776c9c30c59495f68e00754ec4b4037f47f292ce0a5c66aa49f9b4709 | 1f20e29776c9c30c59495f68e00754ec4b4037f47f292ce0a5c66aa49f9b4709 | match |
| crates/mt/tests/quartal/test_types.rs | test-or-fixture | 196 | arc02 | inventoried-not-fully-read | e0ec4c8ec9fdad1730f4415ec3c929865938f3bff98b3572d68bad894eea10ec | e0ec4c8ec9fdad1730f4415ec3c929865938f3bff98b3572d68bad894eea10ec | match |
| crates/mt/tests/quartal/test_voicing.rs | test-or-fixture | 226 | arc02 | inventoried-not-fully-read | 8965a0fff9f807b6e78241e856359af78f4bf38dc39f534620030a35675e57dc | 8965a0fff9f807b6e78241e856359af78f4bf38dc39f534620030a35675e57dc | match |
| crates/mt/tests/quintal/test_constructors.rs | test-or-fixture | 67 | arc02 | inventoried-not-fully-read | 88ddbcee9bb43ed1b2ad78ca119130557a2e11a5a42c7c47d9aabc78323bdec0 | 88ddbcee9bb43ed1b2ad78ca119130557a2e11a5a42c7c47d9aabc78323bdec0 | match |
| crates/mt/tests/quintal/test_duality.rs | test-or-fixture | 228 | arc02 | inventoried-not-fully-read | 8e3557f13425296794cbf4188eba1c98ce183423e019384908e04c39dcf06c46 | 8e3557f13425296794cbf4188eba1c98ce183423e019384908e04c39dcf06c46 | match |
| crates/mt/tests/quintal/test_fiber.rs | test-or-fixture | 210 | arc02 | inventoried-not-fully-read | 97077bd24551d4a323bced6b73862b4e80add87036013a144245dc6cd1591025 | 97077bd24551d4a323bced6b73862b4e80add87036013a144245dc6cd1591025 | match |
| crates/mt/tests/quintal/test_fiber_orbits.rs | test-or-fixture | 214 | arc02 | inventoried-not-fully-read | e9d2a67694c4d3cc738e4b6f451eb0254f53061f5104d19f17adb5d079844bad | e9d2a67694c4d3cc738e4b6f451eb0254f53061f5104d19f17adb5d079844bad | match |
| crates/mt/tests/quintal/test_stack_contract.rs | test-or-fixture | 607 | arc02 | inventoried-not-fully-read | a8f4da82dc81af9f6205c859be533c99ba84bbb1cff10cd771a84556495ebd1d | a8f4da82dc81af9f6205c859be533c99ba84bbb1cff10cd771a84556495ebd1d | match |
| crates/mt/tests/quintal/test_types.rs | test-or-fixture | 250 | arc02 | inventoried-not-fully-read | c23f2be210e11070cb67251989e5e09ec46a39587ddad7478b11d897e845f7b3 | c23f2be210e11070cb67251989e5e09ec46a39587ddad7478b11d897e845f7b3 | match |

S source-population query used `pathlib.Path.rglob` below package, test and examples, retaining actual regular files with suffix `.lykn` or `.lyk`. Exit 0. Current denominators: 20 package files, 16 test files, 8 example files (44 total). Files: packages/music-theory/{chord-recognition,chord,contextual-pitch,core-wire,errors,interval,json-reader,key-signature,mod,note,notes-output,oth-errors,oth-intervals,oth-wire,pc-chord,pitch,result,scale-recognition,scale-vocabulary,scale}.lykn; test/{chord_recognition,chord,contextual_pitch,core_wire,errors,interval,key_signature,note,notes_output,oth_sets,oth_wire,pitch,public_consumer,scale_recognition,scale,scale_vocabulary}_test.lykn; examples/{chord-inversion,chord-recognition-output,core-wires,interval-motion,key-signature-context,oth-sets-and-stacks,scale-realization,spelled-sound}.lykn. This is the current checkout population only, not the future candidate count.

The source diff query at clean S HEAD 3ec20b9 returned no changed paths, staged paths 0; exit 0. The eight correction allowlist paths are not present as a dirty diff at this intake.

README fence data query parsed every fenced block through its close using raw line endings and compared the tuple (opening header, exact body bytes, closing fence) at current S, `git show 3ec20b9:README.md` and `git show 5ceec1b:README.md`. Exit 0; current=14, 3ec=14, 5ce=12. The pre-existing first 12 header/body records are equal current-vs-3ec and 3ec-vs-5ce, 12/12 each. Their original header-through-close line ranges and body hashes remain in the earlier baseline table in this file; this comparison is byte identity, not a source-reading claim.

### Contract readback and difficult boundaries

The current assignment retains the Slice01 boundary: an unordered sorted `PcChord` set, an ordered kind-tagged `PcStack` walk, raw three-byte `IntervalStructure` tuples, passive source error records, strict model wires, passive inner-error wires and finite registered MIDI are distinct values/contracts (notes musical §3; design Slice01 §§448–547; initial prompt item 2). StackKind names a modular PC traversal family; the step interval families 6–8 and 4–6 do **not** encode written interval qualities. A modular step of 6 does not prove a written diminished fifth, perfect interval or any enharmonic spelling (R guide05; prompt correction recipe).

The raw tuple factories validate shape/byte ingress, not family legality: `make-interval-structure([255,17,0])` succeeds and `interval-structure-legal?` returns false; conversion yields `[0,7,9]` then `[3,5,0]`. In contrast, `PcStack-from-intervals(Quintal,0,[19,7,7])` fails before modulo normalization with exact `{tag:"IllegalStep",family:"Stack",kind:"Quintal",index:0,semitones:19}`. No raw tuple factory rejects a tuple merely because its steps are not family-legal. Byte-domain ingress failure indices and stack-step legality indices are separate error paths. This rejects the plausible but wrong “normalize 19 to 7 and accept the recipe” implementation with an exact result oracle (design Slice01; R quintal/stack.rs and test_stack_contract.rs validation-order test).

The selected quintal walk, independent selected quartal walk, and quartal dual of a selected quintal walk remain separate policies. The asymmetric `[0,1,6,7]` gives Q5 `[0,6,1,7]`, independent Q4 `[1,7,0,6]`, paired Q4 `[7,1,6,0]`; these cannot be replaced by one symmetric/perfect-stack example. `PcStack` stores three modular steps, so CGDA `[7,7,7]` sums 21 and has no registered span or mandatory fourth closing step. Future Slice03 `ChordScale` has four cyclic set gaps `[2,5,2,3]` summing twelve (notes current correction; design correction; R guide05/06). The correction's example and README fence must be byte-identical, import only the public package, and check Result tag plus OWN matching payload before every value/error consumption. Full teaching includes signatures, result/null behavior, comparator/key/migration groups and family-specific diagnostics, not a short code illustration.

Source NoLegalStacking displays are family-specific: Quartal exactly `pitch-class chord has no legal quartal stacking`; Quintal exactly `pitch-class chord has no legal quintal stacking` (design correction541–547; notes correction; R error/display sources). All18 source error variants remain in-scope. Wire contracts distinguish strict model decoders from passive inner error records; passive payloads may record invalid domain values without being failed inputs. Exact usize decoding preserves numeric lexemes, accepts safe Number or BigInt through `18446744073709551615`, uses Number only through `9007199254740991`, BigInt above that, rejects unsafe Number and retains unquoted decimal numeric JSON. The maximal passive WrongCardinality value is not evidence of an actual array of that size (notes D03; Serde visitor source; correction prompt).

All work after PhaseI still requires Root's explicit source/native handoff; no design receipt, role selection or readback is that grant. Native gates must use the pinned Lykn toolchain/cwd/environment and the exact source-mode strip/restore, final task, dist graph and external-only-map consumer contract in the prompt. Deno/Node bypass, SDK/generated/sibling edits, host/TypeScript/publication claims, Arc03 and Main integration remain excluded.

A value-position `if` is functionally equivalent in the current emitter but violates the pinned source rule: use `?` for value selectors and ordinary `if` for statement guards. This is explicitly source-form conformance, not an invented runtime defect (SKILL 599; Anti-Patterns 01–17; correction R02). Expected test values must come from source/manual/literal oracles, not the production selector/renderer under test; all495 set results and both walks/renderers need the independent expected path (R manual05; correction R03).

No unavailable required item or unresolved contract conflict remains at this PhaseI cutoff. The early wrong-router/path attempts, clipped-output recoveries and newly corrected CDC receipt timing remain part of their actual chronology. This entry makes no claim about attention, cognition, model effectiveness or time saved.


## Addendum correction — current P dirt and passive diagnostic payload domains — 2026-12-14

The current-input sentence in the preceding correction01 intake addendum that the dirty P diff “consists only” of `arc-plan.md` and `slice-plan.md` is incomplete. A fresh read-only query at P HEAD `d9209bbaef805c0d5aa31a87c85f3cd0a5e7bc58` reports exactly four working-tree paths and an empty index: `project01-lykn-library-port/arc02-oth-representations/arc-plan.md` and `.../slice01-sets-and-stacks/slice-plan.md` (CDC dispatch/receipt updates); `.../slice01-sets-and-stacks/cdc-verification.md` (CDC reload-receipt correction); and `.../slice01-sets-and-stacks/artifacts/execution.md` (this CC intake record and correction). The prior sentence remains as historical transcription; this append is the current exact path/index account. No other P path is dirty.

The preceding phrase “passive payloads may record invalid domain values” requires a field-domain qualification. A passive error record may describe a failure that its payload would not itself trigger; it must still use values within the source field's valid primitive or enum domain. For example, `PitchClassOutOfRange(0)`, `MidiPitchOutOfRange{pitch:60}`, `WrongCardinality(4)`, and `StackError::IllegalStep{kind:Quintal,index:0,semitones:7}` are well-typed passive records even though the recorded value alone does not violate the corresponding Quintal/source field predicate. A `semitones:7` record paired with Quartal may describe an actual illegal step; passivity does not redefine that predicate. Values outside their source field domains are rejected: byte 256, an i16 overflow, an unsafe JavaScript Number for usize, or an unknown StackKind are not accepted passive payloads. Thus the distinction is “passive report versus constructor-validated model,” not “unbounded or type-invalid payload.” This sharpens the prior wire readback; it changes no prompt, product scope, or contract.

This was an append-only correction to the PhaseI record. CC now releases ownership of further P/execution-record writes for this intake. S/source/native/build/test/loader custody remains fully HELD and unreleased pending CDC concordance and a separate explicit Root grant; no process was started by CC and no source/native operation occurred.

## Correction01 PhaseII grant receipt — 2026-12-14

Root explicitly grants `/root/lykn_arc02_cdc/oth_cc` sole S/source/native/build/test/loader custody for the preserved `cc-prompt-iteration01.md` correction01/refinement1-of-5, limited to its exact eight existing product paths and pinned native gates. Grant receipt identifies the committed PhaseI intake/provenance pin as P `3c1fc5dff1a5ef5d2eb4e4dc47834b24d1cddc2f` (clean), and Root's verified current S source pin as `release/0.1.x` `3ec20b978fef00d71e334bd72fed45668d7f3b2f` (clean, index empty). Root retains all Git/index/ref/worktree/setup operations; CDC performs no source or loader work. Root requires complete normal restoration before a same-handoff explicit full release with no running process, followed by Root's exact-scope source commit and a separately granted P-only closeout. This receipt precedes all source/native/build/test/loader actions. Arc02 remains authorized through all three slices, actual composition and a separate fresh final gate; Arc03, Main integration, remote actions and publication remain outside this assignment.

## Correction01 implementation and final native evidence — 2026-12-14

This section records implementer evidence for the exact correction01/refinement1 assignment under Root's PhaseII grant above. S is `/Users/oubiwann/lab/lykn/music-theory/.worktrees/release-0.1.x`, branch `release/0.1.x`, initial pin `3ec20b978fef00d71e334bd72fed45668d7f3b2f`. Immediately before handoff, the only dirty source paths are the exact eight authorized paths: `README.md`, `examples/oth-sets-and-stacks.lykn`, `packages/music-theory/oth-errors.lykn`, `packages/music-theory/oth-wire.lykn`, `packages/music-theory/pc-chord.lykn`, `test/oth_sets_test.lykn`, `test/oth_wire_test.lykn`, and `test/public_consumer_test.lykn`. Index is empty; `git diff --check` passes. Root retains all Git/index/ref operations; no commit has been made by CC.

The implementation preserves the existing OTH model boundaries and corrects the requested public teaching task, tests, and value-position source forms. The example and the complete README task fence match byte-for-byte. The runnable task now demonstrates CGDA's actual selected quintal, independent quartal, and paired quartal walks; the three distinct selector results for asymmetric `[0,1,6,7]`; kind and order identity; raw byte tuple conversions versus stack-recipe legality; family-specific displays; all required wire key paths; and exact maximal `usize` handling/formatting. Public example and README Results are guarded before consumption. Tests independently cover all 495 pitch-class sets and both selected walks/renderers/fallbacks, comparator order, ownership and persistent-query misuse, all 256 raw tuple conversions and scalar complements, validation order, error displays, passive versus strict wire behavior, all 18 source variants, malformed typed payloads, Unicode keys, and numeric boundaries. The public-consumer test imports only the public facade and checks the exposed model/error keys. Protected source modules and SDK/generated/sibling paths were not changed.

Corrections during this assignment remain visible in the run history. An early example run had the wrong CGDA quartal expectation; the correct independent quartal is `[9,2,7,0]`, rendering `A–D–G–C`, while `C–F–A#–D#` belongs to the separate C-fourths set. A later wire test initially encoded newtype errors as one-element sequences; source Serde shape is scalar for newtypes, while only the two struct errors use field sequences, so the fixture was corrected. The escaped lone-surrogate positive fixture was accidentally a direct unknown key in a typed `IllegalStep` map; that is correctly rejected as `InvalidWire`/`StackError`. The positive control now places that key inside an ignored `extra` value and the direct typed-key case remains a negative control. No parser/core wire repair was warranted. Earlier unsupported attribution to a protected parser was withdrawn. A prior claim that an example failure consumed stale `dist` is also withdrawn: the recorded failed command does not establish its import map/output path; `lykn build` writes `target/lykn/build`, not `dist`, so no causal stale-dist claim is made. The initial reserved loop identifier and duplicate import errors were corrected before final gates.

### Final normal-mode gates

All Lykn subprocesses used the pinned toolchain with explicit `PATH=/tmp/lykn-music-theory-toolchain-99a09c7f/build/debug:/tmp/lykn-music-theory-toolchain-99a09c7f/runtime:$PATH`, `DENO_DIR=/tmp/lykn-music-theory-toolchain-99a09c7f/deno-cache`, and S cwd; no raw Deno or Node was used. On final product/test/task bytes: `lykn build` passed; `lykn check` and `lykn fmt --check` passed for all 44 discovered Lykn source/test/example files; `lykn lint packages/music-theory test examples` passed (44 files, no findings); full `lykn test` passed (16 files, 136 passed, 0 failed); `lykn test --docs README.md --compile-only` passed (10 README blocks, 0 skipped); all eight examples ran, and the OTH example plus exact complete README task fence each ran separately.

### Stripped-source and restoration proof

The pinned driver `/private/tmp/lykn_oth_mode_proof.py` and full log `/private/tmp/lykn_oth_mode_proof.log` record the source-mode check. Each of the 20 actual package sources was compiled with `lykn compile --strip-assertions` to its same normal `target/lykn/build/music-theory/<module>.js` path. Stripped-mode full tests passed 136/136, and the complete example and exact README task passed. The driver's `finally` path explicitly recompiled all 20 actual sources in normal mode to those same paths. The complete normal baseline and post-restoration/post-loader SHA-256 arrays matched (`RESTORATION_MATCH=YES`); normal full tests and both tasks passed again after restoration. The recorded final log ends with the successful task outputs, `EXIT 0`, the normal post-loader module hashes, and `RESTORATION_MATCH=YES`. A process check at custody release found no running Lykn or mode-proof process.

### Distribution and external consumer

After normal restoration, `lykn dist` succeeded. The staged distribution contains 45 files: 20 JavaScript modules, 20 declaration forwarders, README, LICENSE, `deno.json`, and `package.json`. Static inspection found 78 relative import/re-export edges, all resolving within the stage, with no dynamic imports. Each declaration file is a one-line `export *` forwarder, not proof of a typed public facade. Staged/source README bytes match (SHA-256 `e7ea20bd5298f115acf34f30804f26468c68405d8e6fa95ce7890a530dfce819`); staged/source LICENSE bytes match (SHA-256 `62950e6c8791ed4716cadb5e36330ce3d2d98314b27e198dbcea684fc153fef6`). The pinned SDK npm writer emits `Apache-2.0` and the Lykn repository URL in generated package metadata, while the actual source LICENSE is MIT and source package config has no such override. This is the inherited N01 limitation assigned to P06/Arc06; no SDK/config/generated repair was attempted and no release-ready metadata claim is made.

The external-only-map consumer at `/private/tmp/lykn-oth-external-consumer/` maps `music-theory` only to the staged `target/lykn/dist/music-theory/mod.js`. It contains the copied complete example and README task, not source, SDK, test macros, or local overlay. Both copied tasks have SHA-256 `92090ea588882ba093594022c857502619c5352f6d0236f7c932f91f04d1450d`; staged `mod.js` is `fd203f3a3f6bdbfedad57fa74851807a6c6b72814e2cf013dab7a6ff5f330de7`. With external cwd and the pinned Lykn environment, `lykn check` passed both files and native `lykn run` passed each task. This establishes the tested public-map consumer path only; it makes no TypeScript, Bitwig/host, publication, or release claim.

These are implementer results, not independent CDC acceptance, slice closure, Arc02 composition, or a retrospective. CC now explicitly releases all S/source/native/build/test/loader custody; no process is running. The exact eight-path source candidate is ready for Root's Git-owned commit and independent review. P-only closeout remains subject to a separate explicit grant after Root pins that candidate.


## Root candidate pin and staged inventory correction — 2026-12-14

After the full source/native/build/test/loader release recorded above, Root committed exactly the eight authorized correction01 product paths at S `release/0.1.x` commit `b1cbd9d67dce68d7fe366788d46de21759fa72c7`. A subsequent read-only status/hash query confirms that pin; Root reports S clean with an empty index. This is an unaccepted candidate awaiting CDC review. The prior statement that CC had not committed was true at CC's release boundary; Root's later Git-owned commit is now the current state. Root also confirmed the 12 retained prior README fences are byte-exact and the unique full new fence matches the approved example (15,333 bytes; SHA-256 `92090ea588882ba093594022c857502619c5352f6d0236f7c932f91f04d1450d`).

Inventory correction: the actual staged distribution has 45 entries: 20 JavaScript modules, 20 declaration forwarders, `.build-stamp`, `README.md`, `LICENSE`, `deno.json`, and `package.json`. The previous inventory named only four files after the 40 module/declaration entries and omitted `.build-stamp`; the total remains 45. No dist regeneration or other validation was performed during P-only closeout.

## Correction02 PhaseI intake and readback — 2026-12-14 America/Chicago

This is the actual read-only intake for committed `cc-prompt-iteration02.md` (refinement 2/5), issued to the same selected OpenAI gpt-6-luna/high CC context. It does not reopen the earlier PhaseII grant: S/source/native/build/test/loader custody is HELD pending CDC reconciliation of this actual intake and a separate explicit Root grant. No product file was edited; no native/build/test/compile/run/dist/loader process was started. Root retains all Git/index/ref/worktree/toolchain operations.

### Current pins and actual dispatch state

- The complete prompt was read from the committed P path, lines 1–97; actual SHA-256 `970ef5954a9ae0c751c841adde972079cd344244d5c429096ed7007e3fc6ce8d`, matching the issued packet. It assigns only the five paths and changes listed in that prompt, and expressly bars source/native work during PhaseI.
- P is at `8195eb917d9143ca5e63713c2ed85804630a6ae5`; index empty. The current working diff has exactly CDC's `arc-plan.md` and `slice-plan.md` dispatch updates. Both changed current bodies were read through their actual current ends. They record correction02 as the active read-only assignment and preserve the whole Arc02 endpoint; they do not extend product scope or grant implementation.
- S is `release/0.1.x` at `b1cbd9d67dce68d7fe366788d46de21759fa72c7`, clean with empty index. R is `release/0.7.x` at `b5fc62a80ecf242abe8596e52b31655f44e3589a`, clean with empty index. These identities were queried directly in their actual worktrees. T was not run or mutated. No source/native evidence is claimed.

### Required-reading manifest coverage

| Item | Actual coverage and disposition |
|---|---|
| 1. Current assignment, authority and notes | Prompt 1–97 was loaded fully. Current `S/AGENTS.md` (38 LF), current slice plan (1–109), slice ledger (full current body), CDC verification (94 LF), and closing report (90 LF) were loaded in complete bounded reads; CDC dispatch additions in the two dirty plan files were included. Complete current `porting-notes.md` (285 LF, actual EOF; SHA-256 `53ad7cf83e5add017f4ffd4abdb268e0cfa36124d77142031edd4897e3b9adaa`) and the correction01 return/grant/implementation append in `execution.md` 278–410 (actual EOF at that cutoff) were retained from the actual prior body read. Earlier failed attempts, mistaken attributions and recovered ranges remain historical, not promoted by this record. |
| 2. Shared design, project and arc records | Current shared design sections 1–81, 119–126, 145–152, 348–448, and the complete Slice01 section 449–547 (including the final Quartal display correction) were loaded at the unchanged body/hash (`fb8b8e82cd73508a0a5434309b26d5036d6bbbdd749f6827823b0d4b2e1da5a1`). Project plan required sections (metadata, DoD, boundaries, full roadmap, workflow/authority, authorized whole Arc02 v1.21) and its full ledger were retained from the prior actual complete reads (`project-plan.md` SHA-256 `00e35799a7d23c0179de35094ee140ce2b428758d644f4bc02f221c9b33ffa4b`). Current arc plan and arc ledger were read fully; CDC's current dispatch append was read in the dirty current body. This is the specified scoped contract, not a fresh read of unrelated historical design. |
| 3. Current S product and accepted helpers | At the unchanged `b1cbd9d` body, the four OTH modules, two focused OTH tests, complete facade, and full current example were loaded as complete bodies. The required README OTH prose (lines 2156–2235) and complete task fence (2219–2805; contiguous recovered ranges 2230–2805 after an earlier output clip) were loaded through actual EOF. `public_consumer_test.lykn` imports and both OTH tests (1–140 and 410–501), including the actual `public-value` and `public-error` definitions, were read. `json-reader.lykn` was read completely, lines 1–440. Accepted `core-wire.lykn` lines 1–245 and complete `wire-string-value` through line 246 were retained from the actual previous source read. The public task consumes only the `music-theory` facade and must guard both tag and OWN matching payload before every Result consumption. |
| 4. Pinned R primary and tests | R router `docs/skills/library/SKILL.md` and complete guide05 (OTH manual, actual EOF) were read. Complete `quintal/stack.rs` (277), `quintal/error.rs` (49), `quartal/error.rs` (92), `quartal/interval.rs` (49), and `quartal/conversion.rs` (14) were read. Required `quintal/types.rs` raw tuple/PcChord and validated Serde body (1–168), `quartal/types.rs` raw tuple (1–29), and the complete relevant `from_stacked_fourths` and `pure_quartal_stack` definitions were read. Complete tests `quintal/test_stack_contract.rs` (607), `quintal/test_types.rs` (250), and `quartal/test_types.rs` (196) were read. Later-owner constructor/root/graph behavior was not promoted to this slice's API. |
| 5. Framework and Lykn guides | The prior correction01 manifest item5 record identifies actual complete unchanged framework bodies and exact Lykn cutoffs; its source remains unchanged. This turn reloaded the complete prompt-authoring guide (1–532), complete work-verification guides 01, 02 and 05, complete testing guides 01 and 03, PM guide README (1–232), exact PM02 iteration-preservation section (302–end) and PM03 issue/execute section (202–256). The applicable Lykn `SKILL.md` Anti-Patterns section (567–602, including line599's hard `?`/`if` expression-vs-statement rule) and full Anti-Patterns IDs14–17 (247–344) were read from pinned T. Prior actual record retains the full Lykn skill (808), host-contract v2 (79), applicable philosophy/core/API/type/project-structure/CLI/testing sections, framework skill/posture 01–03 and methodology Notes for Codex/Roles/Autonomous Mode. No unlisted chapter is claimed. PM04 and work-verification03 remain conditional for a later P-only closeout and are not triggered by this read-only intake. |
| 6. Locked Serde sources | Exact locked `serde_core-1.0.230/src/de/impls.rs` conversion definitions 129–165, 285–325, the `uint_to_self` definition 336–374, and usize visitor instantiation 373–450 were loaded. Full `serde_derive-1.0.230/src/de/enum_externally.rs` (1–213), `de/struct_.rs` visitor/map spans (50–155, 230–365), and `de.rs` `deserialize_seq` (450–553) were loaded. These describe derived visitor mechanics at the pinned dependency; they do not imply general Serde behavior beyond those bodies. |
| 7. Required data | Fresh exact P/S/R identities and cleanliness are recorded above. The complete 154-row source-map query, its full 24-row Arc02 projection (all fields), and the 24/24 actual R SHA comparisons were rerun; every row remains identical to the complete table already in this execution record. Current S source populations, README fence identities and example/task identity are recorded below. These queries are data evidence, separate from body reading. |

### Required-data refresh

A fresh CSV query selected `owner_arc == arc02` from all 154 source-map records and projected `source_path`, `role`, `lines`, `owner_arc`, `inspection`, map SHA-256 and actual R SHA-256. Exit 0: 24 rows (13 production, 11 test-or-fixture), zero missing paths and 24/24 hashes match. Every row and digest is the same as the preceding complete projection table above; the table remains the full visible projection rather than a sampled summary.

A fresh read-only filesystem population query over regular `*.lykn`/`*.lyk` files returned 20 package, 16 test and 8 example files (44 total). The filenames are the complete current populations recorded above: package files include all 20 names from `chord-recognition.lykn` through `scale.lykn`; test files are the 16 current `*_test.lykn` files; examples are the 8 current `.lykn` examples. The command enumerated each path; this is not a future validation count.

A parser compared complete README fence triples (opening line, exact body bytes, closing line) at current S and `git show 5ceec1ba4bb1adba28c16a51880af82e4f0235b2:README.md`. Current README has 13 fences and the original baseline has 12. Each of the original 12 header/body/close records is byte-identical at its original position; their exact per-fence hashes are in the earlier baseline table in this file. After the OTH heading there is exactly one new `lykn,run` fence: line 2219, body 15,333 bytes, SHA-256 `92090ea588882ba093594022c857502619c5352f6d0236f7c932f91f04d1450d`. The complete current example is also 15,333 bytes with that same digest, and exact byte comparison is true. This identity is pre-correction02; both permitted label copies are the only bytes that correction02 may change.

At the exact current source body, `wire-raw-model-node` lines 155–171 preserve `decode-pc-array`, the checked tuple factory Result, and the Err-to-null branch; the final expression at line 171 is `(if (= result:tag "Err") null result:value)`. In value position it is the remaining source-form `if` targeted by the one-keyword correction. The current `oth_sets_test.lykn` 495-set loop checks independent Q5/Q4 oracle walks; the correction still must add paired-Q4 reverse-of-Q5/null checks and retain the independent source-derived oracle. The current wire fixture set lacks the required actual 513-depth alternating opaque subtree. These are contract-backed missing proof, not permission to change protected parser/core helpers.

### Contract readback and exact boundaries

Notes musical §§1 and 3, G01–G04 and D01–D07, shared design Slice01 449–547, guide05, and the current public tests preserve distinct contracts: sorted unordered `PcChord`, ordered kind-tagged `PcStack`, raw three-byte tuples, passive errors, strict model wires, passive error wires, and finite MIDI. StackKind names a modular PC traversal domain; 6–8 and 4–6 semitone families do not encode written letter quality. CGDA's `[7,7,7]` has three open steps summing 21 and no registered span or fourth closing step; later cyclic set gaps are a separate four-value sum-12 model.

A tuple factory accepts `[255,17,0]` as three bytes even while its legality query is false; the two direct structure conversions yield `[0,7,9]` then `[3,5,0]`. A stack recipe `[19,7,7]` must instead return exact `Stack.IllegalStep{kind:Quintal,index:0,semitones:19}` before modulo. Byte-domain ingress failure index and raw-step legality index belong to different checks. This rejects “reduce 19 modulo twelve and accept” without conflating tuple construction and recipe validation (R `stack.rs` and `test_stack_contract.rs`).

The 495-set paired oracle derives only from the independent expected quintal walk: null exactly when Q5 is absent; otherwise reverse that expected walk and require exact paired Quartal kind/order. It must not derive expected results from production selectors. Factory negatives use each same public factory's valid baseline and preserve the stipulated validation precedence; raw tuple legality never changes factory acceptance. Typed own-field guards remain specific to OTH models, and do not authorize changing the accepted core helpers. Passive error payloads may be non-failing diagnostics but must remain in their primitive/enum field domains: byte 256, i16 overflow, unsafe Number for usize and unknown kind are rejected. Strict model unknown keys fail; nested unknown passive values are opaque, while a direct typed-map key still requires valid scalar text. A real alternating depth-513 subtree under an ignored `extra` value is the required positive; that same content as an unknown strict model field rejects at its exact target.

The five-path scope remains exact: one source `if`→`?`, missing cases in the two focused public tests, and only the inaccurate “same traversal” label in example plus identical README fence. Do not fix the parser or widen the allowlist to make a mistaken fixture pass. No raw Deno/Node, loader, config, SDK/generated/sibling, host, TypeScript, publication or Arc03/Main action is authorized by this intake. The concrete R02/R03 findings are recorded as current review inputs, not independently accepted implementation work.

No required intake item remains pending at this PhaseI cutoff. This append records body availability and query coverage, not attention, cognition, or a reviewer verdict. S/source/native/build/test/loader remains held; no source/native process is running.

## Correction02 current-body availability and locator clarification — 2026-12-14

The Correction02 manifest's phrases that earlier material was “retained” conflate an actual prior body read with present body availability after context compaction. In particular, row5's “Prior actual record retains” means the Correction01 PhaseI record documents actual complete reads at that earlier cutoff; it does not mean those bodies remained loaded in this continuation. That prior cutoff is the committed Correction01 PhaseI/provenance packet P `3c1fc5dff1a5ef5d2eb4e4dc47834b24d1cddc2f`; the exact framework/Lykn guide identities and loaded ranges are recorded in the Correction01 item5 row above (execution record at that cutoff). Preserve that as historical read evidence, not a current-retention assertion. The same qualification applies to Correction02 rows1–2's descriptions of the 285-line notes, shared design, project plan and core-wire as retained from earlier reads.

For this clarification, the actual bodies available now were reloaded as follows: collaboration-framework skill 1–587; posture guide 1–253; structural-pulls 1–64 and collaborative-rights 1–42; methodology Notes/Roles 26–157 and Autonomous Mode 330–554; current porting-notes 1–285 (actual EOF); current Slice01 design 449–547; project-plan scopes 1–51, 58–68, 311–319 and the full project ledger; accepted protected `core-wire.lykn` 1–246 (actual EOF); and the current source locator quoted below. Other full-body reads and exact guide scopes named in the earlier Correction01/Correction02 rows remain historical actual-read records at their stated cutoffs; this clarification makes no claim that those bodies are continuously retained now. The earlier PhaseI completion/concordance statement remains a statement about its actual recorded cutoff; this is a qualification, not a second intake cycle or new pending-item claim.

The source locator in the preceding Correction02 “Required-data refresh” sentence is corrected without rewriting that history: at the pinned S candidate `b1cbd9d67dce68d7fe366788d46de21759fa72c7`, `wire-raw-model-node` occupies `packages/music-theory/oth-wire.lykn` lines 155–170; its final value-position `if` is line 170, and line 171 is blank. The earlier line-171 locator was imprecise. This is read-only source evidence; S/source/native/build/test/loader remain HELD, no process was started, and no source operation occurred.

Current P read-only status still shows exactly three modified paths: CDC's `arc-plan.md` and `slice-plan.md` dispatch records plus this existing `artifacts/execution.md`; index remains empty. This append is the only CC record change. CC releases P record-write ownership again; S/source/native/build/test/loader custody remains held pending CDC concordance and a separate explicit Root grant.

## Correction02 availability audit and withdrawn cutoff claim — 2026-12-14

I explicitly withdraw the preceding sentence “No required intake item remains pending at this PhaseI cutoff” as an accurate completion claim for that earlier cutoff. It remains preserved as the original record, but its blanket status was not warranted by the reliable body availability then. The later pregrant reads below are actual recovery at this later cutoff; they do not retroactively certify the earlier claim. No source/native action or new grant is involved.

The correction02 manifest is qualified scope-by-scope. “Loaded now” names bodies actually read in this recovery or in the immediately preceding correction02 PhaseI reads and gives their actual ranges. “Retained-identical” means an actual earlier body read at its named cutoff remains applicable to the same pinned, unchanged input; it does not mean that the whole file is continuously resident in the current context. Current relevant binding contracts are named so a receipt/hash alone is not offered as body evidence.

| Required item | Current availability and binding contract |
|---|---|
| 1. Prompt, authority, current records and notes | The full correction02 prompt (1–97), S `AGENTS.md` (38), slice plan (1–109 plus the actual CDC dispatch append), full slice ledger, `cdc-verification.md` (94) and `closing-report.md` (90) were actually read in correction02 PhaseI at P `8195eb917d9143ca5e63713c2ed85804630a6ae5`; the current dispatch-bearing plan bodies were read through their current ends. The complete notes body was read in actual bounded ranges 1–80, 81–160, 161–240 before this recovery, then 241–285 now through EOF. The correction01 return/grant/implementation record at `execution.md` 278–410 was actually read at that earlier correction02 cutoff; correction02's original intake and this later correction are read through their actual current ends now. These ranges and cutoffs are read history, not continuous-body claims. Authority is still PhaseI read-only; no source/native work is released. |
| 2. Shared design, project and arc records | The exact design scopes are now actually loaded: architecture and D01–D07/adjoining rules 1–81; source-error/raw-scalar decisions 119–126; package limits 145–152; shared core-wire 348–447; and complete Slice01 449–547 including the superseding Quartal display. The project plan scopes 1–51, 58–68 and 311–319 and its full ledger were actually read now. Current full arc plan/ledger and the current dispatch-bearing slice plan/ledger were read during correction02 PhaseI at P `8195...`; CDC's changed plan append was included at that actual cutoff. The available Slice01 binding contract keeps sorted `PcChord`, ordered kind-tagged `PcStack`, raw byte tuples separate; guards consumed values with `?`; distinguishes passive diagnostics from constructor validation; and preserves strict typed fields versus opaque ignored nested values. The current project/arc records continue to assign only this five-path correction and keep all broader Arc02 endpoints open. |
| 3. Current S product and accepted helpers | Actual full reads of the four OTH modules, both focused tests, facade, example, required README section/task, public-consumer additions, JSON reader, and accepted core-wire helper were completed at the correction02 PhaseI source cutoff P `8195...`, S `b1cbd9d67dce68d7fe366788d46de21759fa72c7`; the exact scopes remain those in the preceding item3 row. They are retained as actual reads at that cutoff for this unchanged clean source pin, not described as continuously loaded now. This recovery re-read the relevant `oth-wire.lykn` function tail 155–171 and accepted `core-wire.lykn` 1–246. The binding current correction is only the consumed final `if`→`?` and the task-label replacement; no public API or semantic source change is selected. Core-wire 1–246 reaches the END of required helper `wire-string-value`; it is not the end of the file, and no unrelated remainder is required. |
| 4. Pinned R and locked Serde sources | The correction02 item4 full/section bodies and tests listed above, plus the exact locked Serde visitor ranges, were actually loaded at correction02 PhaseI cutoff P `8195...`, with R at immutable clean `b5fc62a80ecf242abe8596e52b31655f44e3589a`. They remain retained-identical evidence at that actual cutoff; no body is inferred from a row count or digest. Their binding contract is currently available in the just-read Slice01 design, notes, and prompt: raw `[255,17,0]` is a valid tuple whose legality is separate; recipe `[19,7,7]` yields `Stack.IllegalStep{kind:"Quintal",index:0,semitones:19}` before modulo; passive payloads remain in byte/i16/usize/kind domains; exact model error/wire shape rules remain family-specific. No later-owner API is introduced. |
| 5. Framework, native and Lykn guides | Loaded during this recovery: framework skill 1–587; posture 1–253, structural-pulls 1–64 and collaborative-rights 1–42; methodology Notes/Roles 26–157 and Autonomous Mode 330–554; Lykn `SKILL.md` Anti-Patterns 567–602 and guide09 IDs14–17 at 247–344. The current contract is explicit: a consumed value uses `?`, a statement guard uses `if`; inputs are not mutated, nested ownership is not presumed from `bind`/shallow copies, and sorting needs an explicit numeric comparator. Retained-identical actual reads from correction02 PhaseI cutoff P `8195...`: prompt-authoring 1–532; work-verification guides01/02/05; testing guides01/03; PM README 1–232, PM02 iteration section 302–end and PM03 issuing section 202–256; current Lykn `SKILL.md` Anti-Patterns section 567–602 and guide09 IDs14–17. The full Lykn skill 1–808, host-contract v2 1–79 and the specified philosophy/core/API/type/project-structure/CLI/testing guide scopes were actually read at the earlier correction01 PhaseI cutoff P `3c1fc5dff1a5ef5d2eb4e4dc47834b24d1cddc2f`, as recorded in correction01 item5; they are historical actual reads, not a claim of continuous body retention. Their operative boundaries for this correction are present in the freshly read design, notes and prompt: Deno is only a development/test environment, no host claim follows, the package/native toolchain remains pinned, public interfaces stay named/selective, and tests must use independent exact oracles. PM04 and work-verification03 remain conditional on a later P-only closeout and are not required for this read-only intake. No unlisted chapter is claimed. |

The earlier item3 sentence calling core-wire 1–246 the file's “actual EOF” is also corrected: 246 is the end of the required `wire-string-value` helper span, not the file EOF. No remainder was required by the prompt. The source locator correction remains `oth-wire.lykn` 155–170, with the final value-position `if` at 170 and line171 blank.

At this later recovery cutoff, the required scoped contracts are available by the actual reads and retained-identical evidence itemized above; no required item remains pending for this PhaseI intake. That is a new, bounded completion statement for this recovery cutoff only. It does not cure or restate the withdrawn earlier completion claim. P record dirt remains the two CDC dispatch paths plus this existing `execution.md`, with an empty index. I release P record-write ownership again. S/source/native/build/test/loader remain HELD; no source/native process or operation occurred.

### Correction02 audit scope inventory and exact cutoff tokens

The shorthand `P 8195...` in the preceding audit means the full actual cutoff `P 8195eb917d9143ca5e63713c2ed85804630a6ae5`; it is the same correction02 PhaseI read cutoff named in item1, not a separate pin. The item3/4 scope names below make their retained-identical classifications explicit, with the meaningful current contract noted above; they were actually read at that PhaseI cutoff and are not claimed to be resident as complete bodies now.

- **Item3, retained-identical at P `8195eb917d9143ca5e63713c2ed85804630a6ae5`, S `b1cbd9d67dce68d7fe366788d46de21759fa72c7`:** complete current bodies of `oth-intervals.lykn`, `oth-errors.lykn`, `pc-chord.lykn`, `oth-wire.lykn`; complete `oth_sets_test.lykn`, `oth_wire_test.lykn`, `mod.lykn`, and `examples/oth-sets-and-stacks.lykn`; README OTH prose 2156–2235 and complete task fence 2219–2805; `public_consumer_test.lykn` OTH imports/tests and `public-value`/`public-error` definitions, with test ranges 1–140 and 410–501; `json-reader.lykn` 1–440; protected `core-wire.lykn` 1–245 plus `wire-string-value` through its end at line246. This recovery actually loaded the affected wire function 155–171 and the required core-wire helper span1–246. The correction relies on the existing public facade/task contracts and the one source-tail selector, not on any reclassified full-body reload.
- **Item4, retained-identical at correction02 PhaseI cutoff P `8195eb917d9143ca5e63713c2ed85804630a6ae5`, immutable R `b5fc62a80ecf242abe8596e52b31655f44e3589a`:** `docs/skills/library/SKILL.md` and guide `05-oth-sets-and-stacks.md` complete; `quintal/stack.rs` 1–277, `quintal/error.rs` 1–49, `quartal/error.rs` 1–92, `quartal/interval.rs` 1–49, `quartal/conversion.rs` 1–14; `quintal/types.rs` required raw tuple/PcChord plus validated Serde body 1–168 and `quartal/types.rs` raw tuple 1–29; the complete `from_stacked_fourths`/`pure_quartal_stack` definitions with their imports/error types; `quintal/test_stack_contract.rs` 1–607, `quintal/test_types.rs` 1–250, and `quartal/test_types.rs` 1–196. Exact locked Serde spans actually read at that cutoff: `serde_core-1.0.230/src/de/impls.rs` 129–165 and 285–450; `serde_derive-1.0.230/src/de/enum_externally.rs` 1–213; `de/struct_.rs` 50–155 and 230–365; and the `de.rs` `deserialize_seq` definition 450–553. These are actual earlier reads at the named pins, not new reads or claims about broader later-owner behavior.
- **Item5 scope split:** loaded in this recovery are framework `SKILL.md` 1–587, posture 1–253, structural-pulls 1–64, collaborative-rights 1–42, methodology Notes/Roles 26–157 and Autonomous Mode 330–554, T `SKILL.md` 567–602, and guide09 Anti-Patterns IDs14–17 at 247–344. Retained-identical at correction02 PhaseI cutoff P `8195eb917d9143ca5e63713c2ed85804630a6ae5` are prompt-authoring 1–532; work-verification guides01,02,05 complete; testing guides01,03 complete; PM README1–232, PM02 302–end and PM03 202–256. Retained-identical at correction01 PhaseI cutoff P `3c1fc5dff1a5ef5d2eb4e4dc47834b24d1cddc2f` are full T Lykn `SKILL.md` 1–808 and host-contract v2 1–79; philosophy.md 1–97; guide09 preamble/IDs01–17; guide01 core-idioms IDs14–19,22,26,31,32; guide02 API-design IDs01–04,06–11; guide05 type-discipline IDs05–08,12–15; guide10 project-structure IDs08–14; guide15 Lykn CLI IDs02–04d,05–06; and guide16 testing IDs01,02,05,06,11,15. Their actual earlier cutoffs remain evidence; only the operative contracts stated in the preceding audit are carried forward here. PM04 and work-verification03 are conditional and remain untriggered.

## Correction02 PhaseII grant receipt — 2026-12-14

Root transferred the exact three-path P intake/concordance packet by commit `8b6ae7e7d06803fc132e39187b632d59741c3581` (P clean). Root independently confirmed S `release/0.1.x` at clean commit `b1cbd9d67dce68d7fe366788d46de21759fa72c7` with empty index, then explicitly granted `/root/lykn_arc02_cdc/oth_cc` sole S/source/native/build/test/loader custody for the preserved committed `cc-prompt-iteration02.md` correction02/refinement2-of-5, limited to exactly these five existing product paths: `packages/music-theory/oth-wire.lykn`, `test/oth_sets_test.lykn`, `test/oth_wire_test.lykn`, `examples/oth-sets-and-stacks.lykn`, and `README.md`. Root retains all Git/index/ref/worktree/toolchain setup. Native commands, when run, require the pinned S or actual external-consumer cwd, `PATH=/tmp/lykn-music-theory-toolchain-99a09c7f/build/debug:/tmp/lykn-music-theory-toolchain-99a09c7f/runtime:$PATH`, and `DENO_DIR=/tmp/lykn-music-theory-toolchain-99a09c7f/deno-cache`; no raw Deno/Node or source/native bypass. Arc02 and all six slice rows remain open; no acceptance or closeout follows from this grant. This receipt precedes all source/native/build/test/loader work.


## Correction02 implementation and final source/native evidence — 2026-12-14 America/Chicago

### Current source pin, scope, and release

Root committed the exact five-path correction02 candidate as S `release/0.1.x` commit `c43325a0989e562b35b5705f34b922b5deb7abdf`; Root reports the source worktree clean and index empty. This candidate is unaccepted and remains for CDC's independent review. Its five product paths are exactly `README.md`, `examples/oth-sets-and-stacks.lykn`, `packages/music-theory/oth-wire.lykn`, `test/oth_sets_test.lykn`, and `test/oth_wire_test.lykn`. `git diff --check` passed before Root committed; the observed status contained exactly those five modified paths. No source path outside the allowlist was edited. All Lykn processes had ended before full source/native custody was released.

The production edit is limited to the existing `wire-raw-model-node` final value-position `if` becoming `?` in `oth-wire.lykn`; no public API, parser/helper, or musical semantics changed. The example and README each replace only the inaccurate label “same traversal” with “same projected set”. Root independently checked that the other twelve README fences remain byte-identical and the final complete example equals the new complete README task fence: 15,337 bytes, SHA-256 `4795d4408ca49bb17de5087b93a36ad91866346e97ccf3f8e0acc445ae512244`.

### Test changes and actual focused cases

`test/oth_sets_test.lykn` adds exact independent contracts for all 495 unordered sets and reverse-of-expected-quintal paired Quartal walks; the asymmetric Q5/Q4/paired selector witness; numeric chord/tuple comparison versus lexical order; traversal and kind key identity; copied ownership and persistent guards; raw byte tuple legality separate from factories; all six factory valid baselines and primitive, arity, dense-byte, numeric, root/kind, duplicate, PC-range, cardinality and step-precedence controls; full source error family/payload checks; all six error conversions; every passive error equality payload/family; and identity-preserving nested Stack causes through Quartal wrappers.

`test/oth_wire_test.lykn` adds mutable own-field baselines and encoders for all four model types, all supported map/sequence/enum/error shapes and exact target failures, strict model versus passive inner-map policy, valid-domain passive diagnostics that need not trigger their named failure, byte/i16/safe-Number/u64 frontiers including adjacent BigInt values, nested-cause identity, ignored depth-513 alternating JSON, opaque unknown values, typed escaped-key rejection, known duplicates, Unicode/lexical/invalid JSON controls, and encoder copy/forgery behavior. The actual focused test names and case-level suite output are retained in this record's command transcript summary: sets 13/13 and wire 15/15, total 28/28.

One test-oracle attempt expected an exact three-field `IllegalStep` sequence to fail. The source accepts that exact struct sequence, so the invalid expectation was removed; the exact short and extra-width cases remain negatives. This was a fixture/oracle correction within the issued assignment, not a product behavior change. Earlier positive ignored-passive fixture placement was also corrected: the escaped lone-surrogate key/value belongs inside an ordinary ignored `extra` value, while the same direct typed unknown-key form is retained as an exact `StackError` rejection. No parser/core-wire semantic repair was made.

### Focused OTH test names on final formatted test bytes

The focused 28/28 output contains these exact test names:

**Sets (13):**

1. `all 495 unordered sets match independent quintal and quartal walk oracles`
2. `ordered witness distinguishes quintal, independent quartal, and paired dual`
3. `comparators use numeric model order and stacks retain their supplied traversal`
4. `factories copy caller arrays and queries cannot mutate stored state`
5. `raw tuples retain bytes independently of legality and convert in reverse order`
6. `raw tuple comparators use numeric tuple order`
7. `validated queries reject malformed shapes in either argument position`
8. `constructor precedence and passive source error fields stay exact`
9. `tuple and set factory ingress reports exact fields and checks dense byte domains`
10. `all six factories preserve valid baselines and full byte-ingress precedence`
11. `all six quintal errors convert to quartal with their full payloads`
12. `passive error equality distinguishes every source payload and family`
13. `all Stack causes preserve identity through Quartal wrappers`

**Wire (15):**

1. `OTH values encode in canonical Rust wire shapes and round trip`
2. `raw interval structures preserve any byte tuple on the wire`
3. `all four own-field models accept mutable query values without mutating callers`
4. `wire decoders reject malformed shapes, unknown fields, and invalid numbers`
5. `OTH error wire adapters preserve nested identity and numeric boundaries`
6. `all passive OTH error variants retain family, fields, display, and wire shape`
7. `error decoders distinguish target mismatch, invalid domain input, and wire shape`
8. `passive error payloads need valid domains but need not trigger their named failure`
9. `unit errors accept singleton null and struct errors accept exact field sequences`
10. `passive error inner maps ignore unknowns but enforce known fields and sequence width`
11. `all OTH decoder primitive and raw Unicode errors preserve the input channel`
12. `model and vocabulary decoders accept both documented shapes and reject strict extras`
13. `every owned OTH wire shape rejects malformed structure at its exact target`
14. `wire integer frontiers preserve exact byte, i16, safe Number, and u64 values`
15. `escaped known duplicates fail while passive unknown values remain opaque`

### Final normal gates

All commands used the pinned Lykn binary and `DENO_DIR=/tmp/lykn-music-theory-toolchain-99a09c7f/deno-cache`, with `PATH=/tmp/lykn-music-theory-toolchain-99a09c7f/build/debug:/tmp/lykn-music-theory-toolchain-99a09c7f/runtime:$PATH`, from S except the actual external-consumer commands. On final source/test/docs bytes: `lykn fmt --check` and `lykn check` covered all 44 discovered `.lykn` files; recursive `lykn lint packages test examples` reported no findings across 44; `lykn build` passed; focused OTH tests passed 28/28; `lykn test` passed 141/141; `lykn test --docs README.md --compile-only` reported 10 generated README fence tests, 10 passed and 0 skipped; and each of the eight checked-in examples ran successfully. The exact final README OTH task was separately extracted and run from S.

### Stripped mode, interruption, recovery, and complete final task proof

The first aggregate proof driver was `/private/tmp/lykn_oth_mode_proof.py`, with full output in `/private/tmp/lykn_oth_mode_proof_run.log`. It individually compiled each of the 20 package `.lykn` sources using `--strip-assertions` into its same normal `target/lykn/build/music-theory/<module>.js` path. The stripped full suite passed 141/141; it ran the current actual example and the then-existing extracted README task successfully; it captured all 20 stripped post-loader hashes. It entered its explicit `finally` and began normal same-path restoration; the captured log shows successful restoration of `chord-recognition.js` and `chord.js`, then ends at the header `NORMAL RESTORED full tests: lykn test`. There is no subsequent command output, process exit marker, traceback, or attributable failure diagnostic in that log. A process check afterwards found no Lykn process. Therefore the aggregate's restored test/task tail is recorded as uncaptured, not as a complete aggregate success.

I then explicitly recompiled all 20 sources normally to those same paths. A hash comparison against the aggregate's pre-strip normal baseline found 20/20 exact matches. The restored normal full suite separately passed 141/141; the source example and then-current extracted README task also ran successfully. Afterward I noticed that `target/lykn/readme-oth-task.lykn` was a stale generated copy (15,333 bytes, old “same traversal” assertion label), although the current checked-in README and example both already contained the corrected label. I re-extracted the final README fence; it is now byte-identical to the example at 15,337 bytes and SHA-256 above. The earlier stale-task attempt is preserved here and is not counted as final-byte README evidence.

For the exact final task bytes, a separate bounded driver with an explicit Python `try/finally` individually stripped all 20 actual package sources to the same paths, ran the final example and freshly extracted final README task successfully, recorded all 20 post-loader stripped hashes below, and in `finally` normally recompiled all 20 to the same paths. It verified 20 normal outputs exactly match the pre-run normal baseline. The final example and final README task also passed from normal restored S output and from the new external consumer. A detached aggregate retry was attempted after the first interruption but produced an empty log and no running process; it is not evidence and did not affect the restored outputs.

| Module output | Stripped post-loader SHA-256 | Normal baseline = restored/post-loader SHA-256 |
|---|---|---|
| `chord-recognition.js` | `2364f6f8fecd11a715037ffd133d7b13e95d162c3f120ac63b5cb1c1c93a5f87` | `579c489c3588c61cc5a59cf8534b05e8c40c898fb599f78158da43c8d6e5d3d0` |
| `chord.js` | `0c192bcbc01cfd34ddeb3a00775762a57129c2373c21d886373ef4dbafb5e037` | `02f350553b517cdbbed998e4948a85f57241ddeda6938df886c605bf2572eea2` |
| `contextual-pitch.js` | `dc2ea5024b9d23ffde6e06de8e67188f5ac653bcca31315a964b88727eac24f5` | `d2a20b9b68a3a646e30127309f8dd0062c975eae9c8f82b1487e156632283662` |
| `core-wire.js` | `231e90d69e12057e0b947d3af6307fa7a3c911b62dc3dec8d634c6ca74193e04` | `a37b70f16964c617178578f2ecfd1bc6dd1c1d71cffd42a04ab412edb85c2336` |
| `errors.js` | `d7b096fa6d9f301497866e160ed9f941dce2e614c4f2bf7803af53b16d31cabd` | `d460f1e3df8f48f1d7ef2ffd2acf6283bf7e94f0c84e244c0fbb942c02a94ce8` |
| `interval.js` | `c492f87ffcce93b5e0dd9ad116d23b95297939848316c889eb0e944b924b621c` | `f4b6a2752d659ce9916fbdba5f4ac4a45813c911fbc5082a7cc40f23b6b652df` |
| `json-reader.js` | `c00fa5e8ffccd9794f4315d0004cf7ea601eafcdb9e747e1283e0fb1d5958570` | `8e9f4f319abe087d9cf8b4a8c8c176cecad5c865a4b5c103cd59bf358631fbab` |
| `key-signature.js` | `73daf510c42eff5e93825d3ceb25ec57fc20e925988ba15a516d15be07804b52` | `c3b549a32402d850b7054da5dc0a84235af5039e8eb86d81f028e8f9fc5ad5a3` |
| `mod.js` | `fd203f3a3f6bdbfedad57fa74851807a6c6b72814e2cf013dab7a6ff5f330de7` | `fd203f3a3f6bdbfedad57fa74851807a6c6b72814e2cf013dab7a6ff5f330de7` |
| `note.js` | `7faf063667b776bcdad531bfa65b79a0fdb639a1ea898c154d52645d50de608f` | `bcba55440a7208682918cb6b33b2df4208f0ac3c1fb8cd1dbb455b5271683f3f` |
| `notes-output.js` | `855d61434aa5eab4f3081dfdfc2c1ed625809dc1a8550d9ce14367ff0211e804` | `9f7b47f19d08bb9db2a02771a0c6758295cd32a4ac4e83bb561645a92766697e` |
| `oth-errors.js` | `e9d89f3a2375ed17201dc085da72ddeedbba4d85b59ea08dcc8558112c78f00c` | `6e54f66f3f5087845b8f9ddf9679d62efa88990bf78840c1a936dc4a005fc9ba` |
| `oth-intervals.js` | `4d00a03437b86bd3ec33e8c667836062e6bf6e4330b0895b9033ebaf53626841` | `a031e01207738d9b8760015756f99956dc27fd6a4932bc506f943b76e1b2e7f2` |
| `oth-wire.js` | `522077f967061514683697e55740463ebf634ca406a3fcc161ef35703223eecb` | `555921026d6c1d5a0350aa794c68e8677cec2918aad55d4041d4fa7bb6162e19` |
| `pc-chord.js` | `5643db871a107bb84b3971f3f71f1ff8925036d2f054988c3d2de5282dee9737` | `5f18b0ebb6ab61de2f0fd8515d488b5d6e93dc0e6c63f9bdadc57298d9916e95` |
| `pitch.js` | `ef2916affcc04ad4ee43f7f25fe91f5b0f0850537f3df0d164d1bba3a5399a79` | `afbbdfbc5c39a65bee8202dc8be736c17bdad982af78cd9269fbe17cfb128185` |
| `result.js` | `3d76067ed4ad1974186ead8a3981962543fdae97f303979cfd72c6f1bc3ea317` | `3d76067ed4ad1974186ead8a3981962543fdae97f303979cfd72c6f1bc3ea317` |
| `scale-recognition.js` | `615e3e7dc52d3e9583596aa3ba2652a68610ffef528e34ace59964f2a9f52961` | `4a56cabac337add731ebf7981768dec1201d4b129c65a0b0c8f31811953907c9` |
| `scale-vocabulary.js` | `b379b273885feeaa2c573b8527b362c1627f8abbb70af55be968eadcc30e4d2b` | `382671f390fb8f6214f2eb68341e849387da0b8a6cf0fe6a5f6c5384cc0d600f` |
| `scale.js` | `0830242b22b04ebf2d0fd13b015270f3a8c7ddbff114057c6a71a9b9502cd026` | `cd0ca55acd087d18b4c66b6b0d893eebdbbc2b3254015b8983b46617f0cc8f2b` |

### Normal distribution, external task, and inherited limits

`lykn dist` passed against normal restored sources. The staged package contains 45 files: 20 JavaScript modules, 20 declaration files, README, LICENSE, package metadata, Deno manifest, project metadata, and `.build-stamp`. A read-only scan of all 20 staged JavaScript files found every relative import/re-export edge resolves to a staged file; no missing local edge was found. The package public map exports only `.` to `./mod.js`, which exists. Staged README and LICENSE each compare byte-for-byte with current source. The 20 generated `.d.ts` files total 652 bytes and are only forwarding `export *` stubs; this does not prove a typed facade.

The pinned SDK-produced npm metadata declares Apache-2.0 while the source/staged LICENSE is MIT. This is the inherited N01/P06/Arc06 metadata limitation and has no supported source override within this correction. No package metadata, SDK, generated output, declaration, sibling, or host repair is authorized or claimed; no release-ready, TypeScript-facade, or host-compatibility claim follows.

A new outside-source consumer at `/private/tmp/lykn-oth-refinement02-external-20261214` contains only an import-map entry from `music-theory` to the staged package's absolute public `mod.js`, plus exact copies of the complete example and final README task. From that consumer cwd, `lykn check example.lykn readme-task.lykn` passed and each task ran successfully with the pinned command environment. The README task copy was refreshed only after final fence extraction; its final byte identity and digest match the example as stated above.

### P custody release

The exact5 source commit and all source/native evidence above are proposed-done only. Root owns Git/index/ref/setup. CC fully released all S/source/native/build/test/loader custody before this P-only closeout; no native process was started during P work. This record preserves initial and correction01 RETURNs, correction02 intake corrections, the test-fixture recovery, the stale generated-task discovery, the aggregate interruption with its uncaptured exit, the interim two-module restoration and later complete 20-module restoration. CDC's independent committed-candidate review, acceptance, arc-plan close-time decision, and retrospective remain pending; all six ledger rows stay `open`.

## Correction03 / refinement3-of-5 PhaseI intake and readback — 2026-12-14 America/Chicago

This is the read-only intake for the complete issued `cc-prompt-iteration03.md` (88 LF, 21,300 bytes, SHA-256 `ff5e4a423a94aa34ac43cc346b99a68b1da69c8a82531cb7c6e49e53ed52e09c`) at P `f4797c4f07dac134c8f04d9b96ae99c16226dd8f`. It assigns only the already-existing `test/oth_sets_test.lykn` and `test/oth_wire_test.lykn` paths; no source/native/build/test/compile/run/dist/loader work occurred. Only this existing execution record is writable in PhaseI. Root retains all Git/index/ref/worktree/setup operations.

### Actual pins, dispatch records, and itemized availability

At this read cutoff, P is `f4797c4f07dac134c8f04d9b96ae99c16226dd8f`, with only CDC's `arc-plan.md` and this slice's `slice-plan.md` modified before this append; index empty. S is `release/0.1.x` `c43325a0989e562b35b5705f34b922b5deb7abdf`, clean with empty index. R is `release/0.7.x` `b5fc62a80ecf242abe8596e52b31655f44e3589a`, clean with empty index. Actual dispatch/current-status bodies read in this intake: current arc plan 1–84 (v1.10); current slice plan 1–139; slice ledger 1–12; current CDC verification 1–132; current closing report 1–118; and execution history 412–596. `S/AGENTS.md` was read in full (38 LF). The two dirty plan records explicitly issue correction03 to the same selected Luna CC for PhaseI only and keep source/native held. This append makes execution.md the third dirty P path; no other P record is changed.

| Required scope | Loaded at this intake or retained-identical evidence |
|---|---|
| 1. Issued assignment, current authority, and notes | The full issued prompt was loaded from its actual committed path and its complete TWO-test allowlist, correction03 boundaries and exact B/D/E controls were read. Current source identity/cleanliness and the changed CDC plan additions were directly checked. Current notes are byte-identical to SHA-256 `53ad7cf83e5add017f4ffd4abdb268e0cfa36124d77142031edd4897e3b9adaa`; their full 1–285 body and operative musical1/3, G01–G04 and D01–D07 sections were actually loaded in the correction02 pregrant recovery recorded at P `8195eb917d9143ca5e63713c2ed85804630a6ae5` (execution 466–490). They are classified retained-identical at that named cutoff, not as continuously resident. The complete correction03-relevant correction02 execution history 412–596 was loaded now, including the withdrawn earlier completion claim and later bounded recovery; the withdrawal and its timing are preserved. |
| 2. Shared design and planning contracts | Current design SHA-256 remains `fb8b8e82cd73508a0a5434309b26d5036d6bbbdd749f6827823b0d4b2e1da5a1`. Actual correction02 recovery at P `8195...` loaded architecture/D01–D07 1–81, source-error/raw-scalar 119–126, package limits 145–152, core-wire contract 348–447, and complete Slice01 binding section 449–547. Current project plan SHA-256 remains `00e35799a7d23c0179de35094ee140ce2b428758d644f4bc02f221c9b33ffa4b`; required scopes 1–51, 58–68, 311–319 and full project ledger were actually loaded in that same named recovery. These are retained-identical evidence at the actual cutoff, not claims of a new full-parent reload. The current full arc and slice records/ledgers were loaded as specified above. |
| 3. Current S product, focused tests, and protected helpers | Both *current c433* focused test bodies were read in full: `oth_sets_test.lykn` 1–1304 and `oth_wire_test.lykn` 1–1290. The current `oth-wire.lykn` 1–677 body was also read in full; `wire-raw-model-node` ends at line 171 and its final consumed-value selector is `?` at line 170. Current file SHA-256 values are recorded below. `json-reader.lykn` 1–440, protected `core-wire.lykn` required helper 1–246 (ending at `wire-string-value`, not file EOF), and unchanged `oth-intervals.lykn`, `oth-errors.lykn`, `pc-chord.lykn`, facade and their named helper definitions were actually read at the correction02 PhaseI source cutoff P `8195...`, S `b1cbd9d67dce68d7fe366788d46de21759fa72c7`; their contents are retained-identical at current c433 because the intervening exact five-path candidate did not include them. The specific `pc-chord` ingress functions and `oth-errors` field validators/copy/usize/i16 helpers were read there. No current production defect or semantic widening is inferred. The example and README task/fence were previously read and executed at the correction02 final-byte cutoff; Root's committed-candidate check and the current execution/report records retain the byte-identical final task identity (15,337 bytes, SHA-256 `4795d4408ca49bb17de5087b93a36ad91866346e97ccf3f8e0acc445ae512244`). This intake did not re-run or re-extract the task. |
| 4. Pinned Rust reference and locked Serde contracts | The immutable R bodies and exact tests in the correction02 item4 manifest, including complete quintal stack/error and quartal error bodies, required raw tuple/type/conversion sections, guide05 and source contract tests, were actually loaded at P `8195...` against R `b5fc62a80ecf242abe8596e52b31655f44e3589a`. The exact serde_core/serde_derive visitor spans are also recorded as actual reads at that cutoff in execution 488–489. Retained-identical classification applies only to those specified bodies at those pins; the current prompt and design carry their operative source rules. No Rust behavior is inferred from a digest or row count. |
| 5. Framework, method, native, and Lykn guides | The actual correction02 recovery at P `8195...` loaded framework `SKILL.md` 1–587; posture 1–253; structural-pulls 1–64; collaborative-rights 1–42; methodology Notes/Roles 26–157 and Autonomous Mode 330–554; T Lykn `SKILL.md` Anti-Patterns 567–602; and guide09 IDs14–17 at 247–344. Actual retained-identical reads at that correction02 cutoff are prompt-authoring 1–532, work-verification guides01/02/05, testing guides01/03, PM README 1–232, PM02 302–end, and PM03 202–256. The full T skill 1–808, host-contract v2 1–79, philosophy and exact core/API/type/package/CLI/testing guide scopes were actually read at correction01 PhaseI P `3c1fc5dff1a5ef5d2eb4e4dc47834b24d1cddc2f`, as itemized in execution 490; those are historical actual reads with only the operative contract carried forward, not current full-body residence. PM04 and WV03 apply to a later P-only closeout and are not triggered by this read-only intake. |
| 6. Required data and identities | The full 154-row source-map query and Arc02 24-row projection (13 production, 11 tests/fixtures; all projection fields) plus all24 actual R digest comparisons were completed in the correction02 data refresh; current map projection SHA-256 is `6c8a838f6964bd689e0c29cac9c78ab950dc934b222bcbf459e5ed156cf082f5`, with 24/24 reference hashes matching at immutable R. Current S populations are 20 package, 16 test and 8 example Lykn files (44 total). The current README data recorded at c433 has 13 fences versus the original12; each original fence triple is byte-identical, and the unique final task fence equals the complete example at 15,337 bytes/SHA above. The final task/fence identity was verified at the c433 candidate and by Root; this is data/identity evidence, separate from source/test body reads and separate from runtime proof. Current test body digests: sets `fc2f0d6adc9800407840757602b8d5f96b45bd7592fe991713834bd3f3ed3fac`; wire `a507f7cd862ee8c96b4d0f8107f96f1832fda8f4fba92335016559fdd6a8831c`. Current `oth-wire.lykn` digest: `e6a2f96171c6c02858272d66b15ef55f457f84913d5cd209dc8e06a0f676faf5`. No test/native execution was performed to obtain these values. |

### Source-backed readback and remaining proof cells

The contracts distinguish validated `PcChord` from ordered `PcStack`, raw three-byte interval tuples from recipe legality, family-specific source errors from input-channel/wire errors, and passive diagnostic values from factory ingress checks. A passive payload may describe a non-failing condition but must still be within its byte/i16/usize/kind source domain. Exact-size `usize` payloads retain safe Number or BigInt according to value and encode as unquoted integer tokens. Typed known map fields are validated and duplicate-known keys reject; unknown passive values are opaque only in their ignored value subtree. The nested escaped lone-surrogate/deep-passive fixtures do not authorize a lone-surrogate typed key.

The current source `oth-wire.lykn` ends `wire-raw-model-node` with the value-position `?` at line170, so the prior correction02 source-form issue is present as corrected in committed c433. The remaining work is the two-file proof-only RETURN, not a newly observed source failure. In `test/oth_sets_test.lykn`, the current “constructor precedence and passive source error fields stay exact” case at 521–538 has range assertions for tag and `pitch-class` but not `family`; duplicate assertions only its tag; the `[12,0,0,"x"]` input asserts field and expected but omits echoed `value`. The requested same-case positive baseline/full literal error record is not currently asserted there. In `test/oth_wire_test.lykn`, existing selected struct sequences/negative shapes do not constitute the prompt's complete literal per-family/per-field accepted and rejected wire matrix. The existing 513-depth opaque control includes full known Stack fields and rejects both strict PcChord/PcStack unknown fields. The raw control character at 1288 is outside a JSON string; the required valid ignored-string baseline and inside-string raw U+0001 negative/escaped positive are absent. These are test coverage gaps only; no valid public behavior mismatch or concrete product defect was found in the loaded source.

No conditional item is pending: all correction03 required scopes above are either actually loaded in this intake or explicitly retained-identical at a named prior body-read cutoff with current pin/data checked. This bounded completion does not repeat, cure or rewrite the previously withdrawn correction02 cutoff claim. All source/native/build/test/loader work remains HELD; no such process is running and no source/native action occurred. CC releases P record-write ownership after this append for CDC/Root concordance. No implementation grant is inferred from this intake.

### Correction03 current-data query clarification — 2026-12-14 America/Chicago

The preceding correction03 item6 pointed to correction02/c433 checks for the complete source-map projection and current README/task identity. That did not say which queries CC actually refreshed during the correction03 PhaseI intake. I now explicitly record the narrow read-only query executed after CDC requested this clarification. It printed every Arc02 projection row with map digest, actual immutable-R digest and comparison result; it enumerated all current S `.lykn`/`.lyk` population paths; parsed all current and baseline README fence triples; compared all twelve old triples and the complete final example/task body; and queried P/S/R HEAD, status and staged-path lists. No source/native/build/test/loader operation ran.

At this query cutoff, P `f4797c4f07dac134c8f04d9b96ae99c16226dd8f` had only `arc-plan.md`, `slice-plan.md`, and this `artifacts/execution.md` modified, with an empty index. S `release/0.1.x` was clean/index-empty at `c43325a0989e562b35b5705f34b922b5deb7abdf`. R `release/0.7.x` was clean/index-empty at `b5fc62a80ecf242abe8596e52b31655f44e3589a`.

The current source-map query read 154 total entries and selected all 24 Arc02 entries (13 production and 11 test/fixture). For every selected path, the full projection and current R comparison are shown here; all24 actual R digests match the map digest. The canonical sorted projection SHA-256 is `6c8a838f6964bd689e0c29cac9c78ab950dc934b222bcbf459e5ed156cf082f5`.

| Source path | Role | Lines | Owner | Inspection | Public declaration lines | Map SHA-256 | Actual R SHA-256 | Result |
|---|---:|---:|---|---|---|---|---|---|
| `crates/mt/src/quartal/constructors.rs` | production | 223 | arc02 | declaration-survey | 34;84;131;163;210 | `748ea3b5de5431fc10f6924f73ad5b1ac3ffb85911ce297f3d834abde96588d2` | `748ea3b5de5431fc10f6924f73ad5b1ac3ffb85911ce297f3d834abde96588d2` | match |
| `crates/mt/src/quartal/conversion.rs` | production | 14 | arc02 | declaration-survey | 11 | `dd773daa90883364607a4bfabe63f9ff0b0ac293eae57bb303e539ff5539a79d` | `dd773daa90883364607a4bfabe63f9ff0b0ac293eae57bb303e539ff5539a79d` | match |
| `crates/mt/src/quartal/display.rs` | production | 69 | arc02 | declaration-survey | 22;29;34;67 | `9d7928ce16ff1ec199473dbbf21d771cfd635e7df3fe93cc2ef84e3bd6f7be30` | `9d7928ce16ff1ec199473dbbf21d771cfd635e7df3fe93cc2ef84e3bd6f7be30` | match |
| `crates/mt/src/quartal/error.rs` | production | 92 | arc02 | declaration-survey | 9 | `601726e34145d0802b42a81244d8af52c0f629cb2f64174e15179ccc268379dd` | `601726e34145d0802b42a81244d8af52c0f629cb2f64174e15179ccc268379dd` | match |
| `crates/mt/src/quartal/interval.rs` | production | 49 | arc02 | declaration-survey | 11;19;30;43 | `ce9915c30fb85f6b633c29bc263b46551bfc968856a3342bdf6b9502d84f6d53` | `ce9915c30fb85f6b633c29bc263b46551bfc968856a3342bdf6b9502d84f6d53` | match |
| `crates/mt/src/quartal/types.rs` | production | 105 | arc02 | declaration-survey | 12;16;21;26;39;53;63;69;74;82;92;97;102 | `af75f5cb6771b6ec2901a359ac6e6e586a3ac2d7a17ef74b4ccf6fb177a6be8d` | `af75f5cb6771b6ec2901a359ac6e6e586a3ac2d7a17ef74b4ccf6fb177a6be8d` | match |
| `crates/mt/src/quartal/voicing.rs` | production | 147 | arc02 | declaration-survey | 43;70;106;139 | `4b11883173e1101fd161a6fd0b6c388a6c3b39b3f22b686589f8d174087bbfbc` | `4b11883173e1101fd161a6fd0b6c388a6c3b39b3f22b686589f8d174087bbfbc` | match |
| `crates/mt/src/quintal/constructors.rs` | production | 46 | arc02 | declaration-survey | 33 | `f11eb6e123a540a021734b3345210a6d20d73e82a7e105380f160505adbf0c08` | `f11eb6e123a540a021734b3345210a6d20d73e82a7e105380f160505adbf0c08` | match |
| `crates/mt/src/quintal/display.rs` | production | 123 | arc02 | declaration-survey | 40;76;113 | `cbf13a391d62ba44f759facbd231243084fc7705ba398e2aa59fd7e3cc398d54` | `cbf13a391d62ba44f759facbd231243084fc7705ba398e2aa59fd7e3cc398d54` | match |
| `crates/mt/src/quintal/error.rs` | production | 49 | arc02 | declaration-survey | 7 | `9490c512dd343198ec988a28a63903805cbfa00f6cbe6523bed26796b8bb044f` | `9490c512dd343198ec988a28a63903805cbfa00f6cbe6523bed26796b8bb044f` | match |
| `crates/mt/src/quintal/fiber.rs` | production | 239 | arc02 | declaration-survey | 19;43;58;66;111;167;189;213;227;232 | `1bba9acdc9b5436356db0a90b5903cf91e9ce9f0b406c007f7c960a3c1d2f784` | `1bba9acdc9b5436356db0a90b5903cf91e9ce9f0b406c007f7c960a3c1d2f784` | match |
| `crates/mt/src/quintal/stack.rs` | production | 277 | arc02 | declaration-survey | 12;31;75;101;143;174;180;186;197;204 | `5ad7b080a2467487bbc8ed563cf5a2952426ddeda125629194ce4fb77366b8d2` | `5ad7b080a2467487bbc8ed563cf5a2952426ddeda125629194ce4fb77366b8d2` | match |
| `crates/mt/src/quintal/types.rs` | production | 296 | arc02 | declaration-survey | 12;16;21;26;35;50;74;87;100;109;119;125;141;152;191;211;221;227;233;239;246;264;293 | `baa4361b0857b3b8238c9cb64027ee0e6c163d7b05fc28beb4dc2f02496bd3d8` | `baa4361b0857b3b8238c9cb64027ee0e6c163d7b05fc28beb4dc2f02496bd3d8` | match |
| `crates/mt/tests/quartal/test_constructors.rs` | test-or-fixture | 110 | arc02 | inventoried-not-fully-read |  | `82b63d55e914c3bee6877cbb97f6f36a6f0ebcacdc8e7e82711ec43696cd60e8` | `82b63d55e914c3bee6877cbb97f6f36a6f0ebcacdc8e7e82711ec43696cd60e8` | match |
| `crates/mt/tests/quartal/test_duality.rs` | test-or-fixture | 59 | arc02 | inventoried-not-fully-read |  | `8addb3ec20cafba4c1677ac7cfc46ee2e3d886e2b98fb5d8f4ecbf87c62130cb` | `8addb3ec20cafba4c1677ac7cfc46ee2e3d886e2b98fb5d8f4ecbf87c62130cb` | match |
| `crates/mt/tests/quartal/test_root_constructors.rs` | test-or-fixture | 115 | arc02 | inventoried-not-fully-read |  | `1f20e29776c9c30c59495f68e00754ec4b4037f47f292ce0a5c66aa49f9b4709` | `1f20e29776c9c30c59495f68e00754ec4b4037f47f292ce0a5c66aa49f9b4709` | match |
| `crates/mt/tests/quartal/test_types.rs` | test-or-fixture | 196 | arc02 | inventoried-not-fully-read |  | `e0ec4c8ec9fdad1730f4415ec3c929865938f3bff98b3572d68bad894eea10ec` | `e0ec4c8ec9fdad1730f4415ec3c929865938f3bff98b3572d68bad894eea10ec` | match |
| `crates/mt/tests/quartal/test_voicing.rs` | test-or-fixture | 226 | arc02 | inventoried-not-fully-read |  | `8965a0fff9f807b6e78241e856359af78f4bf38dc39f534620030a35675e57dc` | `8965a0fff9f807b6e78241e856359af78f4bf38dc39f534620030a35675e57dc` | match |
| `crates/mt/tests/quintal/test_constructors.rs` | test-or-fixture | 67 | arc02 | inventoried-not-fully-read |  | `88ddbcee9bb43ed1b2ad78ca119130557a2e11a5a42c7c47d9aabc78323bdec0` | `88ddbcee9bb43ed1b2ad78ca119130557a2e11a5a42c7c47d9aabc78323bdec0` | match |
| `crates/mt/tests/quintal/test_duality.rs` | test-or-fixture | 228 | arc02 | inventoried-not-fully-read |  | `8e3557f13425296794cbf4188eba1c98ce183423e019384908e04c39dcf06c46` | `8e3557f13425296794cbf4188eba1c98ce183423e019384908e04c39dcf06c46` | match |
| `crates/mt/tests/quintal/test_fiber.rs` | test-or-fixture | 210 | arc02 | inventoried-not-fully-read |  | `97077bd24551d4a323bced6b73862b4e80add87036013a144245dc6cd1591025` | `97077bd24551d4a323bced6b73862b4e80add87036013a144245dc6cd1591025` | match |
| `crates/mt/tests/quintal/test_fiber_orbits.rs` | test-or-fixture | 214 | arc02 | inventoried-not-fully-read |  | `e9d2a67694c4d3cc738e4b6f451eb0254f53061f5104d19f17adb5d079844bad` | `e9d2a67694c4d3cc738e4b6f451eb0254f53061f5104d19f17adb5d079844bad` | match |
| `crates/mt/tests/quintal/test_stack_contract.rs` | test-or-fixture | 607 | arc02 | inventoried-not-fully-read |  | `a8f4da82dc81af9f6205c859be533c99ba84bbb1cff10cd771a84556495ebd1d` | `a8f4da82dc81af9f6205c859be533c99ba84bbb1cff10cd771a84556495ebd1d` | match |
| `crates/mt/tests/quintal/test_types.rs` | test-or-fixture | 250 | arc02 | inventoried-not-fully-read |  | `c23f2be210e11070cb67251989e5e09ec46a39587ddad7478b11d897e845f7b3` | `c23f2be210e11070cb67251989e5e09ec46a39587ddad7478b11d897e845f7b3` | match |

The current S population query enumerated 20 files under `packages/music-theory`, 16 under `test`, and 8 under `examples` (44 total). The full path enumeration was printed in the current query transcript; the counts and categories are copied here as data, not as evidence that those bodies were read.

The current README parser found 13 fences; the pinned baseline `git show 5ceec1ba4bb1adba28c16a51880af82e4f0235b2:README.md` has12. All twelve old opening/body/closing triples compare byte-for-byte in order. Exactly one current fence body equals the complete `examples/oth-sets-and-stacks.lykn` bytes: fence13, 15,337 bytes, SHA-256 `4795d4408ca49bb17de5087b93a36ad91866346e97ccf3f8e0acc445ae512244`; the example has the same length and digest. This is the current actual data-query result; it is not a runtime or task-execution claim.

The earlier sentence “the current `oth-wire.lykn` 1–677 body was also read in full; `wire-raw-model-node` ends at line 171 and its final consumed-value selector is `?` at line 170” has an imprecise function-end locator. Correction: `wire-raw-model-node` occupies lines 155–170; the final value-position `?` is at line170 and line171 is blank. This correction preserves the earlier wording/history and changes no product or scope. No required item remains pending; the bounded read-only intake is released for CDC/Root concordance. Source/native/build/test/loader custody remains HELD, and no such process is running.
