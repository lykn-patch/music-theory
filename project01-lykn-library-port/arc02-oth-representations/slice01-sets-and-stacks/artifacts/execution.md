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
