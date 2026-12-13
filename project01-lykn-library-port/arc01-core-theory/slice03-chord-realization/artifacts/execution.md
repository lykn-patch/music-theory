# Slice03 CC execution record

Assignment: initial `cc-prompt.md`, refinement 0 of 5. CC: `/root/lykn_arc01_cdc03/chord_cc`, OpenAI `gpt-6-luna`/high. Coordinating CDC: `/root/lykn_arc01_cdc03`, OpenAI `gpt-6.1-sol`/high. Root `/root` owns all Git/index/ref/worktree mutations and SDK setup. Source custody is exclusive to CC from CDC dispatch until an explicit release after a committed candidate.

## Intake and source state

The active prompt is the preserved file at planning commit `b0424dbc4cccc7d3c849cdd2fdb61420c90f10be`, SHA256 `11b3e6f668f2b8cfa1d8aed6e2bed77704ebf35b865fefb50becc257ae4661b4`. Root committed CC dispatch receipt `cb7c02cb99c58b8addcd0053336e7aa8481b2603` and reviewer assignment `7ccbaab934509886e999ad216d55683aacb0ad7e`; the current planning HEAD is the latter. I reloaded the full current slice plan after those commits. Source worktree was clean at accepted `17625a663ff4ec32772dd947de62ab5fb9f751b5`, branch `release/0.1.x`, before the exact candidate commit. Rust reference is pinned `b5fc62a80ecf242abe8596e52b31655f44e3589a` and read-only.

| Required input | Loaded extent / coverage | Notes |
| --- | --- | --- |
| Source `AGENTS.md`; planning `AGENTS.md` | Both complete | Confirmed root/index/worktree custody, source branch, allowed scope, initial planning boundary and Arc01 Autonomous override. |
| Initial prompt, current slice plan, slice ledger | Prompt 1–119; current slice plan 1–52 (reloaded after dispatch); ledger 1–12 | Full reads, including six open ledger rows and current CC/reviewer identities. |
| Collaboration-framework `SKILL.md`; project-management README | Framework 1–581; README 1–232 | First combined framework output was truncated; recovered the complete file in contiguous 1–300 and 301–581 reads, then read the README alone. |
| Testing `01-testing-discipline.md`, `03-validation-gates.md`; verification `01-ledger-discipline.md`, `02-evidence-strength.md`, `03-row-closure.md` | Each complete | Used for native tooling, attested versus reproduced evidence, six-row close and artifact inventory obligations. |
| Implementation prompt guide, “Required reading and CC intake” | Complete heading span 297–398, through the next heading | Applied five-step preflight, truncation recovery, source-cited readback and honest evidence-strength requirements. |
| Project plan, project ledger | Current plan 1–128; complete nine-row table | Read assigned current sections; all project rows remain open. |
| Arc plan, arc ledger | Current plan 1–184; complete six-row table | Read capability/composition/authority and current accepted02/CDC03 handoff sections; A03–A06 remain open. |
| `design.md` | Current file 1–117 | Read musical/API/numeric/ownership decisions, full Chord binding preparation and CDC03 factory/guard resolution. |
| `artifacts/porting-notes.md` | Current file 1–151 | Read custody; musical behavior 1–2; G01–G04; D01–D07; Arc01 readback; v1.6 continuation. Later owner contracts were read as boundaries, not implemented. |
| Slice01 verification and retrospective | Verification 19–26 and 49–54; retrospective 1–19 | Applied supplementary-scalar controls, complete-read recovery, `?`/`if` source review and README setup lessons. |
| Slice02 verification and retrospective | Verification 22–39; retrospective 1–21 | Applied colon member access, expression rule, exact native same-path strip/restore and close-report bubble-up lessons. |
| Pinned language skill / host contract / philosophy | `skills/lykn/SKILL.md` 1–808; `docs/host-contract.md` 1–79; `docs/philosophy.md` 12–218 | All required-full/required-section extents complete. SDK `toolchain.json` identifies language revision `99a09c7f66f595b3b1135d328475b50b3e6c1a5c`; the staged source snapshot has no `.git`, so its manifest is the revision receipt. CLI checksum matches the manifest: `5e39842d98792c3253566d01edc3840345e2dbf408ca80a28bfbab5ba3ce0c61`; runtime is Deno 2.9.6. |
| Pinned Lykn guide entries | Complete selected entries with examples/definitions | Anti-patterns 02–06, 14–17, 24, 38–41, 47; core idioms 01–02, 07–09, 15, 18, 25–33, 41; API design 01, 04, 06–11, 28; errors 01–04, 10–11, 24–26; values 08, 12–18, 24–27; types 01, 05–08, 21, 23, 29–30; functions 01–02, 20, 22, 24, 28–29; project structure 03, 08–12, 14, 26; testing 01–02, 05–06, 11–12, 15; CLI 02–04d, 05–06. |
| Accepted Lykn product baseline | All five `packages/music-theory/*.lykn` modules; all four `test/*.lykn`; both existing examples; `README.md`, `project.json`, ignored `project.local.json`, package `deno.json` (2,787 lines total) | Complete reads of the actual interval/note/pitch/facade/result APIs, tests, public consumer, user documentation and native config/overlay. |
| Rust library router and core guide | `docs/skills/library/SKILL.md` complete; `guides/03-core-and-parsing.md` complete | The prompt's shorthand `guide03-core-and-parsing.md` did not exist; router named the actual `guides/03-core-and-parsing.md`, which was then read fully. |
| Rust Chord source witnesses | `chord/mod.rs` 579; `quality.rs` 75; `number.rs` 52; `errors.rs` 50 | Complete source reads, including programmatic recipes and excluded recognition/wire/output sections as boundary context. |
| Rust Chord test witnesses | `test_chord.rs` 647; `test_enharmonics.rs` 240 | Both complete. Number/quality and recognizer-specific test files remain outside this slice's semantic implementation scope. |

### Required-data query

Input: planning `artifacts/source-map.csv`; query parsed the complete CSV with `csv.DictReader`, selected `owner_arc == "arc01"` (35/154 rows; role values are 15 `production` and 20 `test-or-fixture`; 119 excluded), then selected `source_path` containing `/chord/` (10 rows). The prompt's “20 test” is shorthand; the actual schema value is `test-or-fixture`.

| source_path | role | lines | owner_arc | inspection | public_declaration_lines | sha256 / comparison |
| --- | --- | ---: | --- | --- | --- | --- |
| `crates/mt/src/chord/errors.rs` | production | 50 | arc01 | declaration-survey | 7 | `62517f38e479f6206289a78aeabc20057698a1ae78cf62deb482c487d920e9ca` MATCH |
| `crates/mt/src/chord/mod.rs` | production | 579 | arc01 | declaration-survey | 7;8;9;18;29;33;37;41;45;49;54;58;62;69;74;141;146;166;192;228;274;350 | `63ee6ed31c398a6cfe37c6dd0073fbcf95412fc3d05c9bdb9172912e45635b00` MATCH |
| `crates/mt/src/chord/number.rs` | production | 52 | arc01 | declaration-survey | 22;41 | `b9fd3410de171120c8952e6c081a69ec2c8838f5930b335df4822a9bf339435c` MATCH |
| `crates/mt/src/chord/quality.rs` | production | 75 | arc01 | declaration-survey | 39;61 | `d28cceb3c61e69c7b5898f894b92c29fe2a00864d664e1a29d07d8f1d4cb7e9f` MATCH |
| `crates/mt/tests/chord/test_chord.rs` | test-or-fixture | 647 | arc01 | inventoried-not-fully-read | — | `37acaecd9b1bd47a319726bd82746ac74d3b04aeb4aff1fc0b900a91e7ed9d38` MATCH |
| `crates/mt/tests/chord/test_enharmonics.rs` | test-or-fixture | 240 | arc01 | inventoried-not-fully-read | — | `193e8a699ad27f3b1df3959f54b2f73b83818f8cb02588743f9495827da3f999` MATCH |
| `crates/mt/tests/chord/test_identify.rs` | test-or-fixture | 81 | arc01 | inventoried-not-fully-read | — | `3d7526f3948f7073080c67396ca613525d1d12bf30e28151b59c486c1eaf86d8` MATCH |
| `crates/mt/tests/chord/test_number.rs` | test-or-fixture | 53 | arc01 | inventoried-not-fully-read | — | `3a8944cb6693ebf87cdf1f20359de36d8f1cbd0be303dae431f8924e5b93f5d4` MATCH |
| `crates/mt/tests/chord/test_quality.rs` | test-or-fixture | 49 | arc01 | inventoried-not-fully-read | — | `77094c481b5369eb93a0741e0a8496cbcd5eaebc275de569454414e2c0975ff1` MATCH |
| `crates/mt/tests/chord/test_regex.rs` | test-or-fixture | 295 | arc01 | inventoried-not-fully-read | — | `2b949e5a8539cb99619be8a0293b5f89805e32ea749e2d037bcbc27fa81de87b` MATCH |

Command behavior: the first attempt counted `role == "test"` and got zero because the source-map's literal role is `test-or-fixture`; the corrected query counted the actual role vocabulary. A separate attempt to read the guide via the prompt's shorthand path failed; the Rust router resolved the real path. The earlier combined framework output was clipped and then recovered in complete bounded reads. No source files or loaders were changed during intake.

## Contract readback before product edits

**Scope and owner boundaries.** This increment is the usable programmatic Chord surface: factories, exact quality/number vocabularies, all 48 kind recipes, complete canonical Interval caches, ordered pitch classes and spelled/register-aware notes, structural equality, and immutable updates. It does not own recognition or string parsing, Notes formatting/output, error Display/cause adapters, contextual/key vocabulary, Scale, or any wire. Those remain assigned to 04–07; A03/A04 cannot close until all applicable owners, including 07, are accepted. The source allowlist is exactly the six paths in the prompt. README changes preserve existing setup/teaching/license and update the wire-owner reference from 05 to 07.

**Construction and cache contract.** `make-chord(options)` accepts only a non-null non-array object. Own required fields are checked in order `root`, `quality`, `number`; optional `octave` and `inversion` default only on `undefined`. Explicit `null` is an error. Validate the raw inversion as finite integral byte 0..255 before reducing it modulo `intervals.length + 1`; invalid input returns the existing frozen `InvalidInput` shape with stable field/expected values. Construct from checked existing Pitch/Interval helpers, copying the root and every full Interval record and freezing the copy/array/Chord without freezing caller data. The recipe remains root-position adjacent steps after inversion. `chord-shape?` must recompute the kind recipe and compare every Interval field, array length and order plus normalized inversion; count-only or brand-only checks would accept forged state. Typed queries on malformed Chord values throw `TypeError` in both normal and stripped builds. These choices apply notes G01/G04, D01/D03 and the CDC03 factory/guard appendix in `design.md`.

**Recipes and identity.** Quality and number strings retain Rust enum variant spellings and exact order. Each of the 48 table entries is literal; count/quality/number/nullable-step records come from `interval-from-semitone`, not a parallel semitone-only cache. Structural `chord-equal?` compares root spelling, octave, kind, inversion and complete cached Interval data, so equivalent recipes of distinct kinds and enharmonic roots remain unequal. The all-48 source recipe table is Rust `chord/mod.rs:274+`; literal test oracle is `test_chord.rs`'s complete recipe test. Canonical metadata is independently specified by accepted `interval.lykn`'s `CANONICAL-INTERVALS` / `interval-from-semitone`, not by the same Chord recipe helper.

**Spelling, register and failure.** Preserve the exact supplied root as tone zero. Cumulative recipe steps determine target pitch classes; desired letter offsets are the source's ordinary, Suspended2 and Suspended4 tables. Keep that letter only when its reduced accidental is in -1..1; otherwise use canonical sharp spelling. Rotate `(spelling,target)` pairs for inversions, anchor the first rotated spelling at the stored octave, translate all targets together, then add 12 repeatedly until each target is strictly above its predecessor. Do not re-anchor at octave 4 or canonicalize after the note solver fails. Return the first solver failure as frozen `Chord.Note` with the exact nested Note error and no partial successful array. Symbolic notes may be out of MIDI range; MIDI conversion is separate. The source algorithm is pinned `chord/mod.rs:80–143`; the exact five G-major-nine vectors and Cb, D#, C#-major-seven and B255 failures are in `test_chord.rs` and `test_enharmonics.rs`.

**Ownership, replacements and public route.** Input Pitch/options are not mutated or frozen. Every successful Chord and child/cache record is frozen. Each `with-chord-*` first validates the current Chord, then passes replacements through the same checked factory, rebuilds full caches and normalizes kind-change inversions; failure returns `Err` while the original stays usable. Tests must prove failed replacements against old reads and alias mutation against caller inputs. The public facade exports only user Chord APIs; selected internal helpers can be module exports for later 04/07 owners without becoming facade exports. The README and new example import the facade, and the public consumer couples Chord use with the existing spelling, Interval, MIDI and Unicode controls.

**Validation and easily missed constraint.** Use only the pinned native CLI/runtime and actual accepted ignored overlays. Test the complete twenty-test population, every source gate, README compile-only docs check, three examples, native distribution, and fresh facade-only staged consumer. For production proof, compile every actual package source with assertion stripping into its normal `target/lykn/build/music-theory/<relative>.js` path, run native tests/consumer against those exact imports, then explicitly recompile those same files without stripping to those same paths and rerun. Restoration is required even after a stripped failure. Do not infer output restoration from an incremental build, use a second build tree/raw runtime, patch generated JS, or claim host support. The easily missed behavioral boundary is that inversion `255` is accepted as a byte and only then reduced by the actual number of tones; `256` must fail before modulo. The other silent trap is validating only the count of cached intervals: every canonical field, including nullable `step`, is part of the invariant and failure must survive stripping.

**Intake conclusion and headroom.** No unresolved 03 contract conflict surfaced after reading the current plan/design/notes, accepted Lykn implementations, pinned Rust source/tests and selected language guidance. The source-backed surface is coherent enough to implement under the existing authorization. The context is materially loaded; the runtime provides no trustworthy numeric remaining-context meter, so no capacity or packet-fit claim is made. Work proceeds with the prompt's full scope; no requirement is dropped.

## Implementation and validation evidence

Implementation and validation evidence follows; all intake and contract readback above preceded the first product edit.

### Source-to-export/test map

| Source | Implementation and direct evidence |
| --- | --- |
| `packages/music-theory/chord.lykn:20-146,150-230` | Chord record, frozen vocabularies, literal8×6 recipes, canonical full Interval records; constructor/cache builders. `test/chord_test.lykn:46` independently checks all48 steps and full metadata. |
| `chord.lykn:231-329` | Ordered input guard, byte-before-modulo construction, persistent complete-cache validation. `chord_test.lykn:170` covers ownership, defaults, byte/error order and255/256; `:758` covers invalid Pitch/octave/inversion and missing/extra/reordered/wrong-full caches. |
| `chord.lykn:331-416` | Deep copied cache, enum helpers, structural equality/default. `chord_test.lykn:170,758` covers defaults, kind/root spelling identity and malformed equality. |
| `chord.lykn:418-510` | Four immutable checked replacements. `chord_test.lykn:675` verifies failed changes leave old PCs, sounds, equality intact; `:504` verifies kind-change normalization. |
| `chord.lykn:523-632` | Desired-letter spelling/fallback, rotated PCs, registered-note target translation, nested first error. `chord_test.lykn:401` has all45 root-position and2 inverted applicable pinned enharmonic fixtures; `:504` contains five exact G-major-ninth vectors and C-first-inversion, Cb, D#, C#Maj7, Ab0 and repeated-PC oracles; `:675` covers B255/3087 and symbolic C10. |
| `packages/music-theory/mod.lykn:58-75` | Public facade exports14 user Chord names; internal shape/copy/spelling helpers are not facade exports. |
| `test/public_consumer_test.lykn:47-79` | Combined public Chord, Pitch spelling/sound, Interval, MIDI and Unicode-prefix consumer. |
| `examples/chord-inversion.lykn`; `README.md:141-221` | Guarded public C-major first-inversion→Minor example and complete API/options/error/ownership arities. README updates wire owner05→07 and names Slice04 owners. |

Implementation applies porting-notes musical behaviors1–2, G01–G04, D01–D07 and the v1.6 owner boundaries, as captured in the preceding readback. Rust witnesses are pinned `chord/mod.rs:80-143,274+`, `test_chord.rs`, and complete `test_enharmonics.rs`, revision `b5fc62a80ecf242abe8596e52b31655f44e3589a`.

### Native validation results

All commands used pinned SDK source `99a09c7f66f595b3b1135d328475b50b3e6c1a5c`, CLI SHA256 `5e39842d98792c3253566d01edc3840345e2dbf408ca80a28bfbab5ba3ce0c61`, Deno2.9.6, prompt PATH and DENO_DIR; no SDK rebuild/clean, raw Deno/Node, generated-JS patch or host claim.

| Gate | Population/result |
| --- | --- |
| `lykn build` | Exit0; native package built. |
| `lykn test test` |5 files;27 tests (6 Chord,5 Interval,5 Note,8 Pitch,3 public);27 passed,0 failed. Existing20 retained. |
| `lykn check` all `packages/music-theory/*.lykn test/*.lykn examples/*.lykn` |14 files; each `ok`. |
| `lykn fmt --check` same14 |Exit0, no output. |
| `lykn lint packages/music-theory test examples` |14 files; no findings. |
| `lykn test --docs README.md` |1 generated file;4 blocks,0 skipped,4 passed. Pinned docs gate is compile-only, not assertion-runtime proof. |
| `lykn run --no-prompt` all3 examples |Each exit0; new example checks and prints recipe, `[4,7,0]`, `[E,G,C]`, octaves `[4,4,5]`, sounds `[64,67,72]`, Minor sounds `[63,67,72]`. |
| `lykn dist` |Exit0 after explicit normal restoration; staged `target/lykn/dist/music-theory/`. |
| Temporary consumer under source worktree `/Users/oubiwann/lab/lykn/music-theory/.worktrees/release-0.1.x/target/lykn/fresh-chord-consumer` |Its project.json explicitly maps only `music-theory -> ../dist/music-theory/mod.js`; `lykn check` and `lykn run --no-prompt consumer.lykn` exited0. Guards cover C first inversion/update/failed replacement, B255 nested D#3087, Cb4/B3 spelling/sound/interval/MIDI0 and Unicode UTF16/UTF8 ranges. This was not run from an independent project root; effective config isolation was not established and remains for reviewer verification. Scratch is ignored under target. |

Staged module imports/exports were inspected: package edges are local relative imports and facade public names match the intended API; scan found no Deno, Node, browser global, TextEncoder/Decoder, `jsr:`, `@std` or test imports. This is package loader evidence only.

### Exact-path stripped proof and explicit restoration

`rg --files packages/music-theory -g '*.lykn'` yielded exactly chord, interval, mod, note, pitch and result. Every file was compiled via native `lykn compile SOURCE --strip-assertions -o target/lykn/build/music-theory/RELATIVE.js`; all six succeeded. Against those same paths, tests passed27/27 and the guarded chord example passed. A `try/finally` explicitly recompiled those same six sources without stripping to those same outputs; all succeeded. Restored tests again passed27/27 and example passed. `STRIP_FAILURE=None`, `RESTORE_FAILURES=[]`. Final `lykn dist` and staged consumer followed restoration. Nonfatal warnings were source type-name shadowing and unused local warnings from accepted package modules; no compile errors.

### Failed attempts and corrections

- Initial parse reported unterminated Chord lists at572 then397; delimiter review found missing loop/equality closes and fixed them. This was source syntax, not a compiler defect.
- First behavior tests caught iteration destructuring a scalar recipe as index/value (`.for is not iterable`) and tone-count arithmetic using the recipe array instead of its length. Corrected to `steps:entries` and `recipeSteps:length + 1`; byte255/256 regressions now pass.
- An initial G-major-ninth→Major-triad expected root position `[7,11,2]`; the actual contract carries inversion4 then reduces to1, `[11,2,7]`. Corrected the oracle from prompt/source, not product behavior.
- Initial test/example attempts chained map access to a `get` call, and one internal relative test import resolved against generated output. Tests now bind arrays and import through only the public facade. All interim failures were rerun; final normal and stripped suites passed.

### Self-review, scope and candidate

Complete changed functions were reviewed beyond lint: first-error order; finite/integer byte boundaries; caller ownership; full-cache order and all fields; stripped guards; exact root spelling and single-accidental fallback; rotated spelling/absolute targets; stored-octave anchor and strict ascending register; first nested Note error without partial output; immutable checked updates and normalized kind changes. Source status is exactly the six allowlisted files; `git diff --check` passed. No sibling compiler/guides, Main or remote files changed.

Final source SHA256: `chord.lykn` `fb5bd74db35187e067abd590bacec75766b36d4dbe3c99327305f8713a48195c`; `mod.lykn` `60ada3ecc1d05e04a30243bfaeb64d602efc6b5bc48616443e485c929980d09a`; `chord_test.lykn` `9ccdd5fc1e24f4b92f045ddfab675eb832fc3255250cf44d5d10a5b085429818`; `public_consumer_test.lykn` `5a85d6bd52ab4b1218629e2239f1dd9265e4e73240fbadbf79f98a96e5047736`; `chord-inversion.lykn` `3c2b42767db7d040655b2b6340279b53f4e239fe88861a56d8ea622431d4896d`; `README.md` `24115d3092e8294acc7d30941596e7a99ee48b27e451d84f4263923c50a957a4`. Normal `chord.js` SHA256 `0cdd44772583fa8a6a5ad240ee9173d1741522bf54f824ff57b3803859886828`; staged `mod.js` SHA256 `b4ba32a1dd3cc9916624417c7fcb9feab9007783bc609fe693804586cc3ff902`.

Root committed the exact six authorized source paths as candidate `379ad655778fdfbc3773b3e1bf79303628ec5af7` and reports a clean source worktree with no other source/index paths. CC explicitly released all source/build/test/loader custody to CDC and the assigned independent reviewer after receiving this SHA. No push/publication/Main integration. Independent review remains pending. CC will make no further source/build/test/loader changes.

## Corrective iteration01 — intake, contract readback, and gates

### Assignment and actual worktree identities

The active assignment is immutable `cc-prompt-iteration01.md`, refinement 1 of 5, issued in Root's planning commit `f05288f8faf04e3e1ef416f4e3d5fc7e65b1aae0`. Current P is `/Users/oubiwann/lab/lykn/music-theory/.worktrees/planning`, branch `planning`, clean HEAD `99d22a7fdb121135173d1b1d17a460c470e537c3`. The only delta from f052 is Root's `99d22a7` commit adding a two-line custody receipt to `slice-plan.md`; prompt bytes are unchanged. Source S is `/Users/oubiwann/lab/lykn/music-theory/.worktrees/release-0.1.x`, branch `release/0.1.x`, initial clean candidate `379ad655778fdfbc3773b3e1bf79303628ec5af7`. Reviewer RETURN was solely R01/S06 and explicitly released all source/build/test/loaders with outputs NORMAL.

An initial `git rev-parse HEAD` from repository root `/Users/oubiwann/lab/lykn/music-theory` returned Main's `bf1b464823c21c0839d979b2a6bde492f7211e97`, not the active planning checkout. No files or refs changed. I corrected with explicit `git -C` paths before editing: P `99d22a7…`, S `379ad655…`, both clean. All later source commands used explicit S workdir and planning commands used explicit P workdir.

### Required intake actually loaded

| Required input | Actual extent loaded | Receipt / qualification |
| --- | --- | --- |
| S/AGENTS.md; P/AGENTS.md | Both complete | Reconfirmed Arc01 authority, source/plan boundary and Root's all-Git custody. |
| Iteration prompt; preserved initial prompt; current own plan and ledger | 1–61; 1–119; 1–66; 1–12 | Complete contiguous reads. Combined output clipped; initial prompt recovered in 1–45, 46–90, 91–119. |
| Reviewer verdict/probe | `cdc-verification.md` 1–75; `artifacts/cdc-chord-probe.lykn` 1–129 | Complete. Clipped concatenated output recovered in verdict 1–40/41–75 and probe 1–65/66–129. RETURN is only eight existing-Chord argument slots across seven functions; prior behavior/package gates passed. |
| Current doer close/execution | `closing-report.md` 1–29; `artifacts/execution.md` 1–118 before this append | Complete, preserving earlier failures and proposed status history. |
| Current notes/design/parent plans and ledgers | Notes151 (sections1–29,42–57,84–130,147–151); design117 (1–29,37–69,82–101,109–124); project-plan128 (1–34,58–88,112–128); arc-plan184 (10–38,42–51,62–73,140–184); complete project/arc ledgers, 9/6 rows | Required sections read contiguously; clipped combined outputs were recovered. Post-dispatch P delta is only the slice-plan receipt above. |
| Framework/work-verification/close/prompt-authoring | Independent verification1–147; closing slices1–122; prompt guide297–398 and441–474 | Complete required sections. Framework SKILL1–581, PM README1–232, Lykn skill1–808 and host contract1–79 remain covered by the complete initial intake; current R01-bound language entries were reloaded. |
| Current language entries | Type discipline ID01–02 (18–96), ID05–08 (176–277); API design ID04 (114–155), ID06–11 (200–371), ID28 (859–905); anti-patterns ID14–17 (247–344); core idioms ID25–28 (788–914) | Complete selected entries with examples/definitions. Normal annotations narrow argument checks; ordinary guards remain required after stripping. |
| Current product/test sources | `chord.lykn`1–632; `chord_test.lykn`1–901; `public_consumer_test.lykn`1–77 | Complete numbered contiguous reads. Other product/Rust sources remain covered by the initial complete intake; no new musical or ownership ambiguity arose. |
| Native config/SDK identity | Accepted `project.local.json`, package `deno.json`, SDK `toolchain.json` | Macro DIRECTORY, runtime FILE, docs FILE inspected. SDK `99a09c7f66f595b3b1135d328475b50b3e6c1a5c`, CLI SHA256 `5e39842d98792c3253566d01edc3840345e2dbf408ca80a28bfbab5ba3ce0c61`, Deno2.9.6. No SDK rebuild/mutation. |

### Required-data query repeated at current P

Parsed current `P/artifacts/source-map.csv` with `csv.DictReader`; `owner_arc == "arc01"` yields35/154 rows (15 production,20 test-or-fixture,119 excluded), and `source_path` containing `/chord/` yields10. Printed the full required projection `source_path,role,lines,owner_arc,inspection,public_declaration_lines,sha256` and hashed all actual R files at clean `b5fc62a80ecf242abe8596e52b31655f44e3589a`; all10 hashes MATCH. The exact ten-row projection is identical to the complete table in the initial data section above. Historical inspection flags remain inventory labels, not a semantic-reading claim.

### Source-cited contract readback and signature comparison

R01 is API/source conformance under D01 and G04, not a musical/runtime algorithm failure. The prompt and type/API guides require `:object` for existing validated Chord values and keep `:any` for genuinely untyped ingress/replacement data. `:object` narrows normal-build checks; persistent shape guards remain necessary because production stripping removes annotations and `:object` alone does not establish the Chord invariant. Therefore only existing-Chord annotations change; bodies, guard order, Result replacement errors, full-cache checks, raw input/helper `:any`, recipes, outputs, and error records remain unchanged. The source is authoritative; the generated declaration is corroboration.

| Function | Candidate line | Before | Repaired source / normal declaration |
| --- | --- | --- | --- |
| `chord-equal?` | `chord.lykn:393` | `(:any a :any b)` | `(:object a :object b)`; `chord.d.ts:10` object/object |
| `with-chord-root` | `chord.lykn:430` | `(:any chord :any pitch)` | `(:object chord :any pitch)`; `chord.d.ts:12` object/unknown |
| `with-chord-octave` | `chord.lykn:451` | `(:any chord :any octave)` | `(:object chord :any octave)`; `chord.d.ts:13` object/unknown |
| `with-chord-kind` | `chord.lykn:472` | `(:any chord :any quality :any number)` | `(:object chord :any quality :any number)`; `chord.d.ts:14` object/unknown/unknown |
| `with-chord-inversion` | `chord.lykn:493` | `(:any chord :any inversion)` | `(:object chord :any inversion)`; `chord.d.ts:15` object/unknown |
| `chord-pitch-classes` | `chord.lykn:564` | `(:any chord)` | `(:object chord)`; `chord.d.ts:17` object |
| `chord-notes` | `chord.lykn:583` | `(:any chord)` | `(:object chord)`; `chord.d.ts:18` object |

This is eight slots in seven functions: four replacement functions, two one-argument queries, and two equality arguments. The replacement values remain `:any`. `make-chord(:any options)`, shape/assert/copy/spelling helpers also remain unchanged. Complete ordinary guards still reject malformed Chords in both modes. All48 recipes/full Interval metadata, five G-major9 vectors, spelling/register/failure oracles, raw255-before-modulo, Unicode controls and later04–07 ownership remain unchanged.

### Correction diff and native gates

The source diff is exactly `packages/music-theory/chord.lykn`, 7 insertions/7 deletions (seven annotation lines, eight slots); no body, test, docs, export or other source path changed. `git diff --check` passed. Working-tree source SHA256 was `a2c99803a534521687adce9ab93e4048a080f8375aa145aeae254ac5261da235`. Root committed exactly this one path as corrected candidate `c82ce1b01c03ed35edeec28cda2b25efb774f4c6` and reported the source worktree clean; the source hash matches.

Every native subprocess used PATH prefix `/tmp/lykn-music-theory-toolchain-99a09c7f/{build/debug,runtime}` and `DENO_DIR=/tmp/lykn-music-theory-toolchain-99a09c7f/deno-cache`.

| Gate | Actual result |
| --- | --- |
| Normal `lykn build`; `lykn test test` | Build exit0. Five test files;27/27 passed (6 Chord,5 Interval,5 Note,8 Pitch,3 public). |
| `lykn check FILE`; `lykn fmt --check FILE` | `rg --files packages/music-theory test examples -g '*.lykn'` produced14 files (6 package,5 test,3 example); all14 individually passed each command. |
| `lykn lint packages/music-theory test examples` | Exit0;14 files, no findings. |
| `lykn test --docs README.md` | 4 blocks,0 skipped,4 passed. The docs gate compiles examples; it does not prove embedded assertions execute. |
| Three examples | `chord-inversion`, `interval-motion`, `spelled-sound` each exit0. |
| Reviewer probe in S | Normal imports: exit0, `CDC Chord public probe passed`; three nonfatal unused-binding warnings (`bad-cache`, `wrong-cache`, `raised-first`). |
| Normal declaration | `target/lykn/build/music-theory/chord.d.ts` emits object for all eight slots and unknown for raw replacements. Staged `.d.ts` re-exports `chord.js`; source/build declaration are the signature evidence. |

The six package sources were individually compiled with `--strip-assertions` to actual normal paths `target/lykn/build/music-theory/{chord,interval,mod,note,pitch,result}.js`. Against those imports, suite27/27, reviewer probe and Chord example passed. A `finally` explicitly recompiled the same six sources without stripping to the same paths, then reran suite27/27 and probe successfully. No incremental-build restoration inference was used.

| Output path basename | Normal before | Stripped | Explicit normal restoration |
| --- | --- | --- | --- |
| `chord.js` | `bbdee24b30b9acebad39ca8b3bcb71e5b2908286b2b3a969f48ad8e01d8969a6` | `40098c6b0f1f4070fef57348df7ab8a2e42d45f17dab2c4cba327998c7926571` | `bbdee24b30b9acebad39ca8b3bcb71e5b2908286b2b3a969f48ad8e01d8969a6` |
| `interval.js` | `f4b6a2752d659ce9916fbdba5f4ac4a45813c911fbc5082a7cc40f23b6b652df` | `c492f87ffcce93b5e0dd9ad116d23b95297939848316c889eb0e944b924b621c` | same as before |
| `mod.js` | `b4ba32a1dd3cc9916624417c7fcb9feab9007783bc609fe693804586cc3ff902` | same | same as before |
| `note.js` | `af13afe5ceb3966e11df1f75444bff452a2066429c6045ca69aa1afff168cf29` | `fce7954f4227760dd6a033ab5f8370f75335f3d358b2a9cb8a51c1f8f1bf3cf1` | same as before |
| `pitch.js` | `13423960585229dae94c84717c92261e07fe1cf34605b669768e3b62e6d470b1` | `d4715a472da06ec9070f7939c31411a2c9d8d19998fa2b91360d5dd2f403b32a` | same as before |
| `result.js` | `3d76067ed4ad1974186ead8a3981962543fdae97f303979cfd72c6f1bc3ea317` | same | same as before |

Normal before/restored hashes match for all six paths. `lykn dist` succeeded after restoration. Staged JS imports/re-exports are local-relative; no Deno, Node, browser, TextEncoder/Decoder, test SDK, `jsr:` or `@std` dependency appeared. Staged Chord/facade hashes are `bbdee24b30b9acebad39ca8b3bcb71e5b2908286b2b3a969f48ad8e01d8969a6` / `b4ba32a1dd3cc9916624417c7fcb9feab9007783bc609fe693804586cc3ff902`.

### Isolated staged consumer and preserved failures

Fresh consumer `/private/tmp/lykn-chord-cc.gy63p2` is outside S. Its `project.json` contains exactly one import, `music-theory` to S's absolute staged `target/lykn/dist/music-theory/mod.js`; it has no `project.local.json` or test/compiler overlay. `lykn check consumer.lykn` and `lykn run --no-prompt consumer.lykn` pass. It uses the unchanged reviewer probe, covering inversion/update/failure/forged-cache/ownership and cross-domain controls. Files present are `consumer.lykn`, `project.json`, and generated `target/lykn/run/consumer.js`.

Preserved iteration01 command failures (doer tool-invocation mistakes, not product defects):

- The initial consumer command ran from S instead of the temp root and `lykn check consumer.lykn` returned ENOENT. After `cd /private/tmp/lykn-chord-cc.gy63p2`, check/run passed with the one-map configuration.
- The first post-dist import-scan command had malformed quoting and reported `unexpected EOF while looking for matching quote` after dist had succeeded. I reran the scan with safe patterns; imports were relative and no forbidden runtime/test dependency was found.
- The initial repository-root `git rev-parse` returned Main's `bf1b…`; explicit P/S checks corrected the active identities before editing.
- My initial intake milestone to CDC/Root overclaimed that all six current output files matched prior NORMAL hashes. At intake I had hashed all six but only compared the then-known `chord.js` and facade `mod.js` hashes against prior review values; that did not establish prior-hash matches for the other four. I corrected the milestone before source work. Later, during the required fresh strip/restore gate, I captured actual pre-strip, stripped and explicitly restored hashes for all six paths; the table above proves current restoration equality, not a retroactive prior-hash comparison.

No Lykn source/compiler/test failure occurred in the correction. Existing nonfatal shadowing/unused-binding warnings remain unchanged. Root committed the exact one-file candidate as `c82ce1b01c03ed35edeec28cda2b25efb774f4c6`; the explicit source/build/test/loader release remains in force. No source command or loader was run after release. This coordinated candidate SHA receipt is the final planning update.
