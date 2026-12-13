# Slice04 independent review — RETURN

Reviewer `/root/lykn_arc01_cdc04/recognition_review`, explicitly selected OpenAI gpt-6.1-sol/high, 2026-12-12. Implementer `/root/lykn_arc01_cdc04/recognition_cc`, selected gpt-6-luna/high; coordinating CDC `/root/lykn_arc01_cdc04`; Root `/root` owns all Git/index/ref/worktree/setup. This is the assigned independent slice gate, not CDC self-review, arc assembly or the separate final arc composition gate. I authored no product implementation or repair.

**RETURN source `f14016bcfec9cbc954ecee1e0965193f6df8ed37` for R01–R05.** Two source-fidelity defects reproduce in normal, actual-import stripped, explicitly restored and isolated staged execution. Native suite 40/0 and all static/docs/example gates pass, but those tests do not discriminate the defects. Source-form and explicitly promised example/teaching obligations also remain. No slice/arc/project/host/release acceptance is implied.

Reviewed clean release/0.1.x against accepted `c82ce1b01c03ed35edeec28cda2b25efb774f4c6`: exactly 13 paths,1,913 additions/24 deletions. Active initial assignment is unchanged `cc-prompt.md` at planning `cab8063ef0469fcb587f3c106f2a372f08295ad6`, refinement 0/5. Doer packet cutoff `076d0b2f33077b77a30487020c503c11251420d9`; exact review-custody receipt/current planning `33259d2c9ddf953ddaca70bc580b40421c81dd4b`. CC explicitly stopped all writes/loaders before this review. Root/CDC ran no competing loader during review.

## Blocking findings

### R01 — correctness-grade: adjacent equal pitch classes produce zero instead of 12

`packages/music-theory/chord.lykn:451` branches on `pc < previous`; equality follows subtraction and emits 0. Pinned b5fc `chord/mod.rs:180–188` uses `x < y ? y-x : y+12-x`, which emits 12 for equality. Issued prompt step3 and literal S01 explicitly require this distinction.

Independent facade observations, identical in all four routes:

| Input | Candidate UnknownIntervalPattern.intervals | Required source payload |
|---|---|---|
| `C C` | `[0]` | `[12]` |
| `C C E G` | `[0,4,3]` | `[12,4,3]` |
| `Cb B E G` | `[0,5,3]` | `[12,5,3]` |

Both routes reject these patterns, but their preserved source diagnostics differ. The enharmonic case demonstrates equality by pitch class rather than spelling. Repair only the adjacent-step branch to preserve the source upward-gap rule; retain all-token parsing/validation order and caller ownership. Add literal full-payload regressions, not merely an Unknown tag assertion. Current `chord_recognition_test.lykn` checks only the tag for `C C`, so it passes the wrong payload. Blocking S01.

### R02 — correctness-grade: slash bass chooses the last repeated spelled tone

`packages/music-theory/chord-recognition.lykn:343–351` assigns inversion for every matching tone and never stops. b5fc `chord/mod.rs:389–393` uses `.position`, selecting the FIRST exact spelled tone. Its `spelled_tones` recipe gives C Diminished Thirteenth `[C,Eb,Gb,A,D,F,A]`, with A at indices 3 and 6.

`parse-chord("C diminished thirteenth/A")` returns inversion 6; required inversion 3. The independent probe reproduces 6 in normal/stripped/restored/staged execution. This changes the registered tone sequence as well as metadata. Honor the first match, including the rule that a first match at index 0 leaves root position; do not skip an index0 match and search for a later duplicate. Retain exact spelling, maximal bass-prefix/trailing-text behavior and numeric-byte policy. Add a literal repeated-spelling slash regression. Blocking S02.

### R03 — required source conformance: two value-position `if` forms remain

`chord-recognition.lykn:94` (`starts-with-quality`) and `:249–255` (`match-number-prefix`) end in value-producing `if` forms. Pinned skill DD-50Rule5 makes `?` in expressions/`if` in statements a hard rule for LLM-authored source; the issued assignment requires a complete direct-function audit. Replace these two value selections with `?`, retaining statement guards and explicit early returns. This is supplied source/API discipline, not a claim of different musical output or a lint-detected runtime failure. Native lint 21/0 missed both. Blocking S06.

### R04 — required usable-task proof: the shipped example contains no ordinary assertions

`examples/chord-recognition-output.lykn:16–83` logs recognized spelling/sound, candidates, raw B255 failure and successful output. Its only conditional at 61 logs an error; it does not assert any promised result. The B255 path at 78 calls `chord-notes` directly rather than exercising the Production wrapper/zero-sink boundary. No written-octave assertion, exact-text comparison or producer/sink call-count check is present.

The issued step9/S05 and current design's Slice04 teaching task explicitly require facade-only ordinary guards: C# Minor/MajorSeventh spelling/register/sound, complete exact Notes text and single complete sink call, identified C first inversion with recipe `[4,3]` versus sounds `[64,67,72]`, and B255 Production with exact nested cause/zero sink calls. Console output alone is explicitly insufficient. Add these guards to the actual example, preserving its teaching. The reviewer probe demonstrates the behavior but cannot substitute for the promised product example. The doer's isolated consumer also mostly logs these musical values and does not supply the missing example checks. Blocking S05/S06.

### R05 — required public documentation: sink protocol and Prefix contracts are omitted

`README.md:208–215` calls the sink synchronous but never tells a consumer that it must return `Ok(null)` or `Err(cause)`, that a producer returns `Result<Array<Note>>`, or that malformed protocols/callbacks throw persistent TypeError while arbitrary throws propagate. Returning undefined from a conventional logging sink fails this API, so the omission prevents a reader from implementing the documented callback correctly. Its runnable block 224–232 formats only and supplies no complete imported write/sink example.

The new quality/number Prefix APIs appear only by name in the mapping table. The promised explanation of each helper's exact origin/suffix and distinct UTF16/UTF8 coordinates, quality default/capture versus Number match/absence, and per-suffix coordinate ownership is absent. Step9/current design explicitly require this teaching and exact arities; wildcard source-error names at 217–220 also leave the newly added query call shapes implicit. Document the actual Result/null/throw/ownership conventions, complete imported working output call, the two Prefix result contracts with one discriminating range example, and concise exact formatter/cause/equality call shapes. Preserve existing setup/MIT/source grammar/default teaching. No conventional notation expansion is requested. Blocking documentation part S05/S06.

## Intake, source and contract application

The earlier stable intake is retained at its ORIGINAL cutoff: planning 7151b7a, issued cab8063e, staffing 5a3e84a, accepted source c82ce1b, reference b5fc and immutable SDK 99a. I personally read full current detailed notes/design/project+arc+owning plans and all ledgers, all three prior reviews/retrospectives, required framework/PM/readiness/intake/independence/review/testing/retrospective guidance, full SDK skill 808/host 79/philosophy1–218 and every prompt-selected COMPLETE guide entry; complete pinned Chord/quality/number/error/Notes/Pitch source and all required reference tests/router; all accepted six modules/five tests/three examples/README/tracked configs. Bounded contiguous recovery completed the clipped bodies. These are not relabelled fresh candidate reads.

Required-data independently queried 154 total / 35 Arc01 (15 production + 20 test-or-fixture) / 119 excluded / 10 Chord with complete seven-column Chord projection; all 35 actual reference hashes match b5fc. Query integrity is distinct from semantic reading. Reference HEAD and actual compiler SHA matched. SDK is an exported immutable snapshot without `.git`; its attempted `git rev-parse` failed, with provenance supplied by toolchain.json rather than an invented repository check.

At candidate intake I verified clean source f14016bc/current planning 33259d2 and read the full owning plan/ledger/doer execution/close and custody deltas. Prompt bytes are unchanged. Notes/design and parent ledgers are unchanged; project/arc current-state paragraph deltas were inspected and retain the same contracts. The owning current receipt supersedes their older CC-custody wording. The previously deferred live `project.local.json` was inspected before execution: testing ->SDKdist/testing/ DIRECTORY, jsr:@lykn/lang ->SDKbuild/lang/mod.js FILE, exact absolute S/target/lykn/packages/lang/mod.js docs alias ->same FILE. No live prerequisite was silently inferred from old evidence.

Every changed file/diff was read, including all new modules/tests and complete example, public consumer and README changes. Unchanged function bodies/dependencies/tests are retained from the full c82ce1b intake after actual diff inspection. The actual public signature table was compared against source and newly built declarations:

| Public source API | Source annotations | Build declaration |
|---|---|---|
| chord-from-intervals(root,steps) | any,any ->any | unknown,unknown ->unknown |
| chord-from-string(text),identify-chords(pitches) | any ->any | unknown ->unknown |
| parse-chord(text),parse-chord-quality-prefix(text),parse-chord-number-prefix(text) | any ->any | unknown ->unknown |
| format-produced-notes(producer),write-produced-notes(producer,sink) | function[,function] ->any | Function[,Function] ->unknown |
| format-note-error(error),format-interval-error(error),format-chord-error(error) | object ->string | object ->string |
| note-error-cause(error),interval-error-cause(error),chord-error-cause(error) | object ->any | object ->unknown |
| note-error-equal?(a,b),interval-error-equal?(a,b),chord-error-equal?(a,b) | object,object ->boolean | object,object ->boolean |
| format-notes-output-error(error,format-cause),notes-output-error-cause(error) | object,function ->string;object ->any | object,Function ->string;object ->unknown |

All signatures match. Staged declarations are compiler-generated forwarding stubs; actual typed evidence is the build declarations, not a claim that the stubs reproduce detailed types. Facade excludes shape/copier/scalar/Prefix-constructor/whitespace helpers. Module edges are acyclic/downward; Notes output imports Result/Note/Pitch only and errors imports Pitch only.

Detailed notes sections1/2 actually constrain root spelling, stored root-position recipes, written octave/signed sound/MIDI separation, order and per-origin ranges. G01 is substantially implemented by copying/freeze of known returned shapes, never arbitrary cause; G02 explicit guards, G03 imported Err.error, G04 ordinary numeric/scalar/shape/callback checks survive stripping. D01 typed queries/checked ingestion match declarations; D02 helper extraction preserves prior unrelated supplementary-scalar controls; D03 bounded integral domains/validation order, D04 pure core, D05 attribution, D06 current04–07 owners and D07 immutable SDK remain. R01/R02 are specific source-contract failures despite the correct fluent readback. R03 disproves the claimed complete `?` audit. Receipts/green tools do not prove comprehension; no unread-intent claim is inferred.

Actual error/Notes review found no further behavior defect: full i32 passive diagnostics, dense byte vectors, structural spelled Pitch/nested equality, exact causes, own payloads, caller mutation/freeze boundaries and formatter primitive String result are implemented. Source error families remain distinct; no arbitrary-cause Eq was invented. Scalar helper's charCodeAt+single-code-unit guard is equivalent to rejecting unpaired iterated code points; valid supplementary scalars remain accepted. Approved persistent guards/native-only philosophy supersede stale contracts-only/raw-runtime guide examples.

## Independently reproduced evidence

Every native subprocess used PATH prefix `/tmp/lykn-music-theory-toolchain-99a09c7f/build/debug:/tmp/lykn-music-theory-toolchain-99a09c7f/runtime` and DENO_DIR in that toolchain. Source snapshot99a09c7f66f595b3b1135d328475b50b3e6c1a5c, actual CLI SHA2565e39842d98792c3253566d01edc3840345e2dbf408ca80a28bfbab5ba3ce0c61, Deno2.9.6 cutoff unchanged. No SDK rebuild, sibling edits, raw Deno/Node or generated-JS patch.

| Gate | Fresh observation at f14016bc |
|---|---|
| native build/full normal tests | Build 0;8 test files / 40 passed, 0 failed:5 recognition + 6 Chord + 3 errors + 5 Interval + 5 Note + 4 NotesOutput + 8 Pitch + 4 public. Original 27 retained. Tools598243/d2f8d2. |
| individual static gates | Derived 21 actual Lykn files:9 package + 8 test + 4 example. All 21 check and fmt--check0; lint 21/0findings. Toolsd36e16/0bc2a2. |
| README docs |5 blocks / 0 skipped / 5 passed. Actual generated target/lykn/target/lykn/test/doctest/README_md.test.js inspected: `typeof lykn(block)==string` only. Compilation proof, no embedded assertion execution. |
| all actual examples | Four native run--no-prompt exits0. Old inversion/motion/sound behavior retained; new logging-only example limitation R04. |
| original independent ordinary-guard probe |187 checks,56 literal tuples extracted from b5fc test_regex tables (a subset of 71, corrected below);4 failed observations representing R01/R02,183 passed. Exact primary quality/number ranges, compact/verbose/slash defaults, scalar-before-match, NEL/FEFF, augmented candidate order0/2/1, duplicates/holes/late-byte validation, copied/frozen unknown diagnostics, exact musical task, zeroargs/onecall phases/Result own payload/arbitrary cause/throws, passive domains/Eq/Display/cause all exercised. Source derivation is reference literals, never candidate-generated expected output. Tool5d900a. |
| actual-nine-path stripping | Native compile EACH actual package .lykn --strip-assertions -o target/lykn/build/music-theory/RELATIVE.js; full suite 40/0,new example 0,probe 1 with SAME 4observations. All 9post-loader hashes equal stripped captures. Toolsff27bf/9b1d17. |
| explicit restoration | finally compiled SAME 9 sources WITHOUTstrip to SAMEpaths despite probe failure; ALL 9hashes exactly equal current pre-strip NORMAL. Restored suite 40/0 and probe 1/SAME 4observations. No incremental restoration inference. |
| population reporting recovery | First mode script printed compiler-tail lines instead of suite summary. Repeated9 strip/full test/9 finally restore/full test specifically to expose exact selected populations:40/0both,8 files,same counts,all 9hash-survival/normal-restoration true. Tool522269. This reporting repair is not an additional product change. |
| native dist | Exit0 AFTER final restoration; all 9staged JS bytes equal normal actual build imports, selective facade/local-relative edges/no SDK/test/Deno/Node/browser/TextEncoder runtime dependency. Source/staged LICENSE and README byte-identical. Tool7af8c1; inherited metadata caveat below. |
| isolated staged consumer | `/private/tmp/lykn-s04-independent-f14016bc-89se67dp`; ONLY music-theory ->actual staged absolutemod.js mapping. Exact reviewer probe copy SHA25695a33ea953112f95ea1e1bf67cfea13f549718c70df3fe8c97013e6016144161. Native check 0/run 1,187 checks/SAME 4observations. Only project.json,consumer.lykn,generated target/lykn/run/consumer.js exist; no local/effective/source/SDK/test/compiler overlay. Tool4b6e5b. |

All nine fresh hash comparisons (after-loaders equals stripped; restoration equals normal):

| Output | Current normal/restored SHA256 | Stripped/post-loader SHA256 |
|---|---|---|
| chord-recognition.js | f5461866fb4ee28888a7f4b5334055c9f051568149622551dcf02c5407e33458 | 33f75b3dba174a090412f8afe3ac5e6a41447fc01d0fa30adaae519f3a968f13 |
| chord.js | 1210b5ff2282f5b8714bb75d4ae25afef29677349a4dac17e0292fab0eff6ff6 | 0f3912cd00b9b6326d9a440db9f15b48665da5a4d8b430c66601662c892a40ca |
| errors.js | d3ea0c78c35a613386ea768e76b377f1d8c6176c077beeed6ba1a6232e09b29b | 0ce42d972aae1ec16bc5b44f6b8b2d3a52cadd5bb6ef28634ab8a3763f596b7f |
| interval.js | f4b6a2752d659ce9916fbdba5f4ac4a45813c911fbc5082a7cc40f23b6b652df | c492f87ffcce93b5e0dd9ad116d23b95297939848316c889eb0e944b924b621c |
| mod.js | 1e8a10d37781f32e0f93d21f60f311177ba64569a1ca52a3ce2eefc0d2fe20c3 | same as normal |
| note.js | bcba55440a7208682918cb6b33b2df4208f0ac3c1fb8cd1dbb455b5271683f3f | 7faf063667b776bcdad531bfa65b79a0fdb639a1ea898c154d52645d50de608f |
| notes-output.js | 9f7b47f19d08bb9db2a02771a0c6758295cd32a4ac4e83bb561645a92766697e | 855d61434aa5eab4f3081dfdfc2c1ed625809dc1a8550d9ce14367ff0211e804 |
| pitch.js | afbbdfbc5c39a65bee8202dc8be736c17bdad982af78cd9269fbe17cfb128185 | ef2916affcc04ad4ee43f7f25fe91f5b0f0850537f3df0d164d1bba3a5399a79 |
| result.js | 3d76067ed4ad1974186ead8a3981962543fdae97f303979cfd72c6f1bc3ea317 | same as normal |

These independently captured current hashes happen to agree with doer tables; the comparison is fresh, not inherited attestation. Mode-invariant facade/Result are expected. Source remained clean throughout; no loader is active at handback.

### Inherited external metadata limitation N01

Fresh staged package.json claims `license: Apache-2.0` and repository lykn-lang/lykn despite its byte-identical MIT LICENSE/Copyright2020 Ozan Kaşıkçı. Actual immutable T `crates/lykn-cli/src/dist.rs:532–570` hardcodes this metadata; it does not read a package-specific license/repository. The unchanged c82ce1b package config and unchanged SDK establish an inherited toolchain limitation, not a defect introduced by these13 paths. MIT notice was preserved; npm metadata correctness is NOT established. Record this for coordinating CDC/Root and the owning language/package gate before any publication claim. This review authorizes no compiler change, generated patch or sibling work; it is separate from R01–R05 and from current no-publication authority. After this independent observation, CDC relayed Root's explicit disposition: retain the pinned-SDK limitation without a pretend source-config/generated fix, leave future package/publication criteria open, and explicitly reconcile it at final Arc01 A06/S05 composition. CDC's additional config-schema diagnosis is its own inspection, not relabelled reviewer evidence.

### Evidence limits and preserved unsuccessful attempts

Doer failures/repairs retain actual attribution: initial 32/8, subsequent 38/2 helper-return failures, stale focused output, duplicate macro docs 4/5, guessed example path, unavailable sha256sum exit 127. Root found primitive String formatter/NotesOutput Eq README inaccuracies and malformed-result? value-if; CDC relayed; CC repaired. The first functional strip/restore without working hash probes is weaker than the separately repeated shasum proof. No later success erases those observations or proves its cause by itself.

My own probe first passed syntax check but failed before runtime execution due anonymous object-return form; after a probe-only fix, an anonymous throw callback produced another generated syntax rejection. Named probe callbacks resolved it. The next partial run reproduced R01/R02 before an unbound `inc` in MY formatter counter stopped it; explicit typed increment lambdas fixed only the reviewer fixture, then187 checks completed. Preserve these three attempts as reviewer-tooling failures, not product failure or adjudicated compiler bugs. Nonfatal unused-binding warnings in the probe remain visible; all 21 product-source lint gates pass. A guessed T dist.rs path and wrongly combined T-cwd git/LICENSE reads also failed; actual source located with rg--files and correct S/T workdirs supplied the metadata evidence. Initial sandbox symlink-root failure and rejected private-memory lookup were setup observations; no retry/bypass/config change followed the rejection. No private-memory content was used.

## Six-row assessment and bubble-up

Six opening rows equal six doer closing dispositions; all original first-five fields and issued prompt bytes are intact. Canonical statuses remain open pending acceptance. No deferral/no-op or weaker amendment is introduced by review.

| Row | Independent assessment |
|---|---|
| S01 | RETURN R01. Exact 24 table, 48-versus-24 distinction, validation order/ownership/identify behavior otherwise reconciled; equal-PC ordered payload is wrong. |
| S02 | RETURN R02. The original 56-tuple subset and amended full 71-tuple primary regex table/ranges/Unicode/default/priority/slash controls otherwise reproduce; repeated spelled slash member uses last rather than first. Owning tests must retain literal repaired cases/full required source controls. |
| S03 | Reproduced/reconciled: native suite plus independent zeroarg/singlecall/phase/ownpayload/sparse/malformed/throws/cause-identity controls pass both modes/staged; no additional adapter defect found. |
| S04 | Reproduced/reconciled: full passive source domains, Eq/Display/cause and persistent guards verified; caller formatting/no arbitrary Eq preserved. R01 concerns the produced diagnostic payload, separately accounted S01. |
| S05 | RETURN R04/R05. Native/static/compile-only docs/examples/staged loading reproduce, but promised guarded product task/usable complete API teaching is incomplete. N01 inherited metadata separately disclosed. |
| S06 | RETURN R03 plus R04/R05. Typed matrix, actual notes use, exact 9 modes/restoration/row-artifact accounting substantially reconciled; two hard source rules and promised delivery checks remain. CDC retrospective is pending, not filled by this review. |

The candidate supplies substantial recognized-Chord/Notes/diagnostic capability but has not delivered its full assigned increment. R01/R02 correct existing source-fidelity obligations; R03–R05 fulfill already-issued conformance/teaching checks, not new features or an architecture/scope change. CDC should issue a preserved numbered correction, retain this failed evidence and require affected normal/actual-strip/restored/staged gates on the committed repair. No reviewer repair was made. N01 needs explicit inherited-tooling disposition/owner; no silent npm/host-readiness inference. Current04–07 ownership, A03/A04 open wire obligations, all nine project rows and final NEW independent arc gate remain unchanged.

Supporting artifact inventory now: existing CC `artifacts/execution.md`; new reviewer-owned `artifacts/cdc-recognition-probe.lykn` only. First-class `cdc-verification.md` is this record, not a supporting artifact. Probe serves the concrete independent literal-primary, uncovered behavior, ordinary-guard and staged-consumer gaps above; no generic verifier or separate log archive was created. Scratch consumer/generated output is outside source or ignored.

At handback source f14016bc is clean; ALL 9 actual package imports and staged JS are NORMAL/exactly restored; no native subprocess is active. Reviewer releases ALL source/build/test/loader custody to CDC/Root and stops writes after this record. Root commit allowlist is exactly owning `cdc-verification.md` and `artifacts/cdc-recognition-probe.lykn`. Verdict RETURN; acceptance/retrospective/parent closure remain pending.


## Coverage attribution correction and completed 71-tuple reproduction — 2026-12-12

CDC's full probe readback identified my incorrect “every table tuple” comment. I independently rechecked the actual b5fc `crates/mt/tests/chord/test_regex.rs` bodies: the seven quality tables contain 71 tuples, not 56. My first extraction regex required Number to be followed directly by `)`; it omitted 15 multiline tuples that have a trailing comma. This is my evidence-construction/coverage overclaim, not a product defect. The earlier 187-check runs and four failing observations remain valid at their original 56-tuple coverage. They never established all 71 fixtures.

| Primary table | Original executed tuples | Complete tuples | Omitted |
|---|---|---|---|
| Major |11|11|0|
| Minor |11|11|0|
| Augmented |8|11|3|
| Diminished |7|11|4|
| HalfDiminished |4|11|7|
| Dominant |10|11|1|
| Suspended |5|5|0|
| Total |56|71|15|

All 15 omitted actual tuple bodies were loaded and checked, beginning at primary lines 63/73/79/97/105/112/118/135/141/148/154/160/166/172/196 (tool a26cd3). Their literal expected Pitch/Quality/Number values were added to the SAME reviewer probe, preserving the previous checks. The original executed probe SHA256 was 95a33ea953112f95ea1e1bf67cfea13f549718c70df3fe8c97013e6016144161; its old staged copy remains at the original consumer path above. The amended 262-line probe SHA256 is f5a5bd22b9b70ea4f0b9cfb1adae9de49fd5af3e5adfd0986beb4e97624e6660. These are distinct observations and fixture states; no old run is relabelled as full coverage.

Root required complete reproduction after adding the missing tuples and explicitly returned exclusive review-loader custody. Source candidate f14016bc and issued prompt are unchanged. Planning is now 264f36663c9cfca424a2106cbe9132a75c58bbdf; I read its exact notes/design metadata-limitation appendices, which add no product correction or changed musical/verification contract. No product, SDK, configuration or generated-JS repair was made.

Fresh amended results (tools 714d9a/6af65b):

| Route | Amended observation |
|---|---|
| Normal native public probe |202 ordinary checks, 71 primary tuples;198 pass and the SAME 4 R01/R02 observations fail, exit 1. All 15 added tuples pass. |
| Actual nine-import stripped | EACH package source natively compiled --strip-assertions to its actual normal import path; full suite 40/0, 8 files; new example 0; amended probe202/71 with SAME 4 failures. ALL 9 post-loader hashes equal their stripped captures. |
| Explicit same-nine-path normal restoration | finally compiled SAME 9 sources normally to SAME 9 paths despite probe failure. ALL 9 hashes equal current pre-strip NORMAL captures; restore errors [] / strip failure None. Fresh restored suite40/0 and amended probe202/71 with SAME 4 failures. |
| Dist after restoration | Native dist 0; ALL 9 staged JS bytes equal restored normal imports. Fresh normal/stripped/post-loader/restored hash sets match the corresponding independently recorded table above exactly; this was checked anew, not inferred from the original proof. |
| Fresh isolated staged consumer | `/private/tmp/lykn-s04-independent-full71-anblt_9c`, only public music-theory ->actual staged absolute mod.js mapping and exact amended probe copy. Native check 0; run 1, 202 checks / 71 tuples / SAME 4 failures. Only project.json,consumer.lykn,generated target/lykn/run/consumer.js exist; no local/effective/source/SDK/test overlay. |

The full 71 source-table requirement is now independently reproduced for this candidate, with no additional behavior failure. R01–R05 and the six-row RETURN assessment remain unchanged. Product regression requirements still belong in CDC's preserved correction; reviewer fixture coverage does not turn the incomplete shipped example/README into delivered work. Original native static/docs/example evidence is retained at its original cutoff because only reviewer literals/comment changed. The full new mode hashes and exact source-clean f14016bc were freshly checked.

Final amended handback: source f14016bc is clean; ALL 9 actual imports/staged JS are NORMAL and exactly restored; no subprocess is active. I again RELEASE ALL source/build/test/loader custody to CDC/Root and STOP writes. Root's allowlist remains exactly this `cdc-verification.md` and `artifacts/cdc-recognition-probe.lykn`; no other authored path. Current verdict remains RETURN.


## Iteration01 independent correction review — RETURN — 2026-12-13

**RETURN source `930356e87bb5c0c071c2d4dee2a9d330985621c3` for the remaining R04/R05 delivery gaps below.** R01/R02 library defects and R03 source forms are repaired. Fresh native gates all pass, including 41 tests and the unchanged 202-check/71-tuple independent probe in normal, actual-import stripped, explicitly restored and staged routes. This verdict concerns remaining explicit example/documentation requirements; I found no additional library behavior failure. The original RETURN and every historical attempt above remain unchanged.

Same independent reviewer `/root/lykn_arc01_cdc04/recognition_review`, selected OpenAI gpt-6.1-sol/high; CC recognition_cc, Luna6/high, authored all repairs. Current issued correction is refinement 1/5, `cc-prompt-iteration01.md` at planning `3b07bd4d20a8a65e7a4044bf9a218d4ca2360bf0`; predecessor cab8063 is preserved. Stable doer packet is `a3aeee1f04585a83ac0713801655648a5f181f9d`; full current review/custody receipt is `4388f4ab3957321fb80f5105d7412c4dafd04b66`. I verified both clean worktrees at those source/planning cutoffs before execution. Root owns all Git/index/setup; CC and Root ran no concurrent loaders during this review. I wrote no product repair. This is still the child slice gate, separate from CDC retrospective/assembly and the NEW final Arc01 composition gate.

### Findings and R01–R05 disposition

| Finding | Current independent disposition |
|---|---|
| R01 | Resolved. `chord.lykn:451` now wraps when current PC <= previous PC. Pinned b5fc chord166–188 selects subtraction only for previous < current. Facade observations are exact full Chord.UnknownIntervalPattern payloads `C C -> [12]`, `C C E G -> [12,4,3]`, `Cb B E G -> [12,5,3]`; shipped tests compare literal full `{tag,family,intervals}` objects. All-token validation/order/ownership remain intact. |
| R02 | Resolved. `chord-recognition.lykn:343–350` stops at FIRST exact letter/accidental, including index0. Re-read b5fc chord350–400 `.position` and actual spelling context. `C diminished thirteenth/A` and `/A trailing` select3 rather than6; `/C`0, C/G trailing2, C/Fb0, +7/0007=1,255/256=0 controls pass. |
| R03 | Resolved. Complete `starts-with-quality` and `match-number-prefix` now end in `?`; whole changed/new functions and callbacks were manually reviewed, including explicit early returns, statement if, named colon/computed get and bound computed receivers. No public signature changed. This is direct source review, not an inference from lint. |
| R04 | **RETURN, serious acceptance gap in the promised usable example.** The example is now substantively guarded and passes all routes, but the issued correction explicitly requires checking EVERY Result tag before payload access and the complete identified written-register vector. Remaining details below. |
| R05 | **RETURN, minor required teaching omission.** Complete sink/producer, Prefix/origin/range/error/ownership teaching is now substantially present and the exact complete block actually executes, but the two public adapter return shapes remain unstated. Details below. |

**R04 exact locations and limit.** `examples/chord-recognition-output.lykn:27` is an unchecked `value-of` helper. At85 it consumes `format-produced-notes` without checking Ok; at131–133 it unwraps make-pitch Results; at158 it unwraps candidate chord-notes without checking Ok; at187–199 it unwraps make-chord/make-pitch and never checks the one B255 chord-notes Result is Err before passing it onward/reading its error; at267 it consumes `_sink-failure:error` without first checking `_sink-failure:tag == Err`. The prompt's R04 paragraph explicitly says “Check every Result tag before consuming its payload.” Existing downstream value comparisons do not establish that contract: an Err carrying an extra value field can satisfy an unchecked value read. This is a source/usable-task proof omission, not an observed current malformed library return. Bind/check each Result (or make the local unwrap helper perform the appropriate ordinary tag guard) before payload access, preserving the SAME B255 Result identity and existing phase/cause checks.

At158–168 the identified notes check spelling `[E,G,C]` and signed sounds `[64,67,72]` but omit the expressly required written octave vector `[4,4,5]`. These coordinates mathematically constrain each other for valid Notes, yet the issued task explicitly teaches/tests their distinct contracts. Add the actual ordinary octave assertion; do not infer that the reader saw register because sounds were logged. Candidate root accidental0 and the B255 original Chord.Note family/tag should also be stated in the complete explicit checks rather than relying on another formatter's validation. Existing C# exact text/register/sound, one producer-before-one sink event vector, Ok(null), candidate count/recipe, exact B255 cause identity/D#/3087/zero sink and caller-owned Output cause guards are real and pass; they are retained, not dismissed as logging-only. Complete the remaining narrow R04 checks in the product example, not by changing the independent probe.

**R05 exact location and limit.** `README.md:208` gives producer `() -> Result<Array<Note>>` and sink `(string) -> Result<null>`, but never gives the separately required `format-produced-notes(producer) -> Result<string>` and `write-produced-notes(producer,sink) -> Result<null>` return shapes. The complete example unwraps formatter/writer values, which is useful behavior evidence but leaves these exact public signatures implicit. Add the concise two return shapes; preserve all newly correct teaching. The own matching-payload rule, opposite-field allowance, Err null/undefined, persistent TypeErrors/arbitrary throws, exact caller primitive-string Display/no phase prefixes/no NotesOutput Eq, precise source-error arities, Prefix result shapes/frozen fields/own origins/Unicode ranges/quality trimming/default versus Number priority and scalar rejection were reviewed and match the contract. No numeric shorthand or architecture expansion is requested.

### Intake, retention and actual contract application

Stable initial full primary/language/framework reading above stays at its ORIGINAL 7151b7a/cab8063/5a3e84a/c82ce1b/b5fc/99a cutoffs. During stable correction preparation I read the complete issued iteration01, owning plan/ledger, 951dab receipt and exact 820a160 parent administrative delta, complete 168-line prior RETURN and the entire unchanged probe; notes173/design147 at264f366 and unchanged governing contracts were reconciled. The current full receipt, complete 238-line execution/85-line close/12-line ledger and every current five-path diff/body were freshly read and reconciled during candidate review before this verdict, with bounded contiguous recovery after clipping. All9 package sources and the four named dependent tests were read/reconciled; all four examples/config/README inputs are covered. The previously deferred actual ignored project.local.json was freshly inspected: testing directory -> immutable SDK dist/testing/, runtime -> built lang/mod.js FILE, exact absolute docs-harness runtime alias ->same FILE. Actual project.json/package deno.json and output/stage paths were inspected before loaders.

I re-read the actual primary regex295-line body and b5fc upward-gap/first-spelling-match functions. Independent literal accounting, with trailing-comma multiline tuples included, proves primary groups11/11/11/11/11/11/5=71. The current shipped table matches all71 exact `(text,letter,accidental,quality,number)` tuples in source order including duplicates; it asserts inversion0. The earlier154/35(15production+20tests)/119/10Chord seven-column source-map query and35 pinned-reference hash proofs remain unchanged required-data evidence, distinct from body reading. No primary or SDK revision/guide handback changed. CLI SHA was freshly recomputed as5e39842d98792c3253566d01edc3840345e2dbf408ca80a28bfbab5ba3ce0c61; actual toolchain.json and root SOURCE-REVISION confirm99a/Deno2.9.6.

**S03/S04 retention is bounded and explicit.** Git-pinned byte comparison against f14016bc proves seven package modules unchanged: result,pitch,note,interval,mod,notes-output,errors; seven of eight tests unchanged, including notes_output/errors/public_consumer and accepted Note/Pitch/Interval/Chord tests. Only chord and chord-recognition package bodies change; the former changes the single adjacent-PC comparison, the latter two source forms and slash-loop stop. No Notes formatting/protocol/error guard, passive diagnostic Eq/Display/cause, Note/Pitch/Interval primitive or signature/exports dependency changed. I retain the earlier complete independent S03/S04 primary/domain/ownership analysis at its original cutoff for precisely those unchanged bodies/dependencies/criteria; I also freshly read notes-output/errors and relevant tests. R01 changes produced payloads and is reverified separately with full literal errors; B255 chord realization is unchanged and freshly exercised. No old runtime gate or doer attestation is substituted for current proof.

Notes sections1/2/G01–G04/D01–D07 are applied, not merely linked: full copied/frozen known return shapes versus caller-owned causes; explicit guard/Result exits; ordinary numeric/shape/scalar/callback guards in stripped imports; separate24patterns/48recipes, order/root/bass/spelling/register/signed sound, and UTF16/UTF8 offsets into each exact origin. Actual annotations and newly built declarations match the complete initial matrix: checked any ->unknown Results for recognition/parsing; producer/sink Function ->unknown; object error displays ->string, causes ->unknown, equality ->boolean; cause formatter Function ->string. No public signature changed in the correction diff. Facade selective runtime exports exclude internal shape/copier/scalar/Prefix/whitespace helpers; graph remains pure and acyclic.

The premature intake claim is preserved as an actual process failure. Doer execution149–161 discloses edits to THREE paths before completing required current-context intake, then a stopped-loader full read/recovery on2026-12-13. It is not retroactively pre-edit compliant. I independently verified the initial076d0b2 execution body is the exact25,629-byte prefix of current execution. All old32/8,38/2,stale build,docs duplicate import,guessed example,missing sha256sum and current example delimiter/inc/B255-wrapper/extraction failures remain doer-attributed qualified attempts. My read attempts from the wrong S primary path, absent build mod.d.ts, and misplaced toolchain metadata paths were read-only reviewer navigation errors; corrected actual R/root toolchain/staged reads supply the evidence, not the failed attempts. Earlier rejected private-memory access remains an intake tooling limit, not a compiler/product defect; no retry/configuration change occurred.

**Probe count/coverage qualification.** Probe SHA remainsf5a5bd22b9b70ea4f0b9cfb1adae9de49fd5af3e5adfd0986beb4e97624e6660, unchanged. Actual bytes contain260 LF line terminators,262 Python splitlines records and TWO literal U+0085 NEL; prior “262-line” wording used the latter counting convention, with no missing body bytes. This differs from the REAL earlier56-of71 fixture extraction/187-check overclaim: that error and its separate amended71/202 proof remain preserved above and are not explained away by line counting.

### Fresh native and staged proof

All native subprocesses used explicit S/private cwd, pinned T/build/debug:T/runtime PATH and T/deno-cache DENO_DIR. No raw Deno/Node, SDK rebuild, source/config/generated-JS repair, Git mutation or annotation-only evidence was used.

| Current gate | Independent result |
|---|---|
| Native build/full suite | build0; 8 test files,41passed0failed normal, actual stripped and explicitly restored normal. |
| Static actual population | all21 package/test/example Lykn files check0 and fmt--check0; lint21/no findings. |
| README docs |6blocks,0skipped,6passed0failed; COMPILATION ONLY. |
| Actual examples |all4 native run0; final guarded example additionally0 stripped/restored/staged. Remaining R04 source criteria above still apply. |
| Unchanged public probe |202ordinary checks/71primary tuples/FAILURES[] in normal/stripped/restored/staged, exit0; the four original R01/R02 failed observations now pass. Existing unused-binding warnings remain reviewer-probe warnings, not product failures. |
| Complete README output block |exact final fenced bytes SHA f9bcf92ac941726ad4de08c3b310777abf71eac0fdbbb3add4568a7cad929a9c; actually run standalone from S in normal, stripped and restored modes, then independently check/run staged0. This is reviewer proof beyond the doer's narrower README mode claim. |
| Actual9 mode integrity |discover9 sources; compile EACH --strip-assertions to its exact normal build import path; full suite/example/probe/README loaders preserve ALL9 stripped hashes. Python try/finally explicitly compiles SAME9 normally to SAME9 paths even on failure. restoreErrors[],stripFailureNone; ALL9 restore hashes equal current normal baseline; restored loaders also preserve ALL9 normal hashes. |
| Dist after restoration |native dist0; ALL9 staged JS equal ALL9 restored NORMAL build bytes. Source/staged README and MIT LICENSE exact. |

Fresh exact hash matrix; every post-loader hash equals the STRIPPED column, every explicit restore/post-restored-loader/final staged hash equals NORMAL:

| Output .js | NORMAL | STRIPPED |
|---|---|---|
| chord-recognition | `579c489c3588c61cc5a59cf8534b05e8c40c898fb599f78158da43c8d6e5d3d0` | `2364f6f8fecd11a715037ffd133d7b13e95d162c3f120ac63b5cb1c1c93a5f87` |
| chord | `02f350553b517cdbbed998e4948a85f57241ddeda6938df886c605bf2572eea2` | `0c192bcbc01cfd34ddeb3a00775762a57129c2373c21d886373ef4dbafb5e037` |
| errors | `d3ea0c78c35a613386ea768e76b377f1d8c6176c077beeed6ba1a6232e09b29b` | `0ce42d972aae1ec16bc5b44f6b8b2d3a52cadd5bb6ef28634ab8a3763f596b7f` |
| interval | `f4b6a2752d659ce9916fbdba5f4ac4a45813c911fbc5082a7cc40f23b6b652df` | `c492f87ffcce93b5e0dd9ad116d23b95297939848316c889eb0e944b924b621c` |
| mod | `1e8a10d37781f32e0f93d21f60f311177ba64569a1ca52a3ce2eefc0d2fe20c3` | `1e8a10d37781f32e0f93d21f60f311177ba64569a1ca52a3ce2eefc0d2fe20c3` |
| note | `bcba55440a7208682918cb6b33b2df4208f0ac3c1fb8cd1dbb455b5271683f3f` | `7faf063667b776bcdad531bfa65b79a0fdb639a1ea898c154d52645d50de608f` |
| notes-output | `9f7b47f19d08bb9db2a02771a0c6758295cd32a4ac4e83bb561645a92766697e` | `855d61434aa5eab4f3081dfdfc2c1ed625809dc1a8550d9ce14367ff0211e804` |
| pitch | `afbbdfbc5c39a65bee8202dc8be736c17bdad982af78cd9269fbe17cfb128185` | `ef2916affcc04ad4ee43f7f25fe91f5b0f0850537f3df0d164d1bba3a5399a79` |
| result | `3d76067ed4ad1974186ead8a3981962543fdae97f303979cfd72c6f1bc3ea317` | `3d76067ed4ad1974186ead8a3981962543fdae97f303979cfd72c6f1bc3ea317` |

Fresh isolated consumer is `/private/tmp/lykn-s04-review-staged-930356e-3mqx06cf`, outside source ancestry. Its ONLY mapping is `music-theory` -> `/Users/oubiwann/lab/lykn/music-theory/.worktrees/release-0.1.x/target/lykn/dist/music-theory/mod.js`; no local/effective/source/SDK/test/compiler overlay. Actual inputs are project.json plus exact copied `chord-recognition-output.lykn`, unchanged `cdc-recognition-probe.lykn`, and complete `readme-notes-output.lykn`. Native check/run EACH from that actual cwd exits0. Their only generated runtime imports are bare `music-theory`. The only other files are the three native-generated target/lykn/run JS entries. Exact example SHA f6f7a5248eb31a5ba0be7fd3f9d85666eb73276a3b0fada1c5533b7a0c9bd40c; probe and README-block hashes above. Staged README SHA04bf19f90a4834dcc4b97bcfd9705e3107c150f1dca3d6af559ca30d28c2a07f; MIT LICENSE SHA62950e6c8791ed4716cadb5e36330ce3d2d98314b27e198dbcea684fc153fef6.

**Bounded package/declaration disposition.** All9 runtime modules import/export only relative siblings; source-selective mod.js is correct and npm dependencies are empty. Eight concrete generated module .d.ts bodies provide the verified function signatures; build has no mod.d.ts and staged mod.d.ts is literally `export * from "./mod.js";`. Immutable dist.rs245–277 emits nonempty declarations,387–403 supplies forwarding stubs. This retains the earlier explicit qualification: no usable typed PUBLIC entry/TypeScript behavior is proved. No TypeScript gate, SDK/generated/source-facade repair or new workstream is inferred. Root/final separate Arc01 A06/S05 and future project packaging own its disposition alongside N01.

N01 freshly persists: generated package.json says Apache-2.0 and lykn-lang/lykn repository, while complete copied LICENSE is exact MIT. Immutable dist.rs532–570 hardcodes both; config.rs71–98 has no license/repository override, and deno writer488–530 only emits recognized config. This is the accepted inherited pinned-SDK limitation, not a Slice04 music-core repair. Bounded S05 native runtime/public staged usability is demonstrated, while metadata/public typed-entry readiness is explicitly limited. Final separate Arc01 A06/S05 reconciliation and future project packaging/publication remain open; no publication, registry, Main/Arc02/release or host compatibility claim follows.

### Six-row walk, inventory and bubble-up

| Row | Current independent assessment |
|---|---|
| S01 | Reproduced/reconciled; R01 repaired. Exact24 versus48, full passive equal-PC payloads, ordered/no-dedup validation/ownership and supplied-root identify controls pass current modes. |
| S02 | Reproduced/reconciled; R02 repaired. All71 literal primary tuples, own-origin/range/default/priority/scalar/whitespace and first-spelling/numeric slash controls pass current modes. |
| S03 | Reproduced/reconciled with explicit unchanged-analysis retention above and fresh phase/zeroarg/callorder/ownpayload/malformed/sparse/throws/exact-cause tests and probe in every required mode. |
| S04 | Reproduced/reconciled with explicit unchanged-analysis retention above; full passive i32/byte/spelled domains, structural equality, Display/cause/family/persistent guards and nested B255 identity freshly exercised. R01 generation repair separately passed. |
| S05 | RETURN remaining R04/R05. All native/static/docs/runtime/staged gates pass, but issued product example checks and two explicit adapter return shapes remain incomplete. N01/declaration proof limits have named external/final-gate owners, not a silent full package-readiness claim. |
| S06 | RETURN remaining R04/R05 delivery conformance. R03/full signature/source-form audit and actual notes use, native9 restoration, current row/artifact/bubble-up evidence are reconciled. Premature intake is qualified, never retroactively cured; CDC retrospective/parents remain CDC work. |

All six canonical ledger Status cells remain open; I edit no doer ledger/parent/retro. Supporting artifact inventory is exactly existing CC `artifacts/execution.md` plus unchanged reviewer `artifacts/cdc-recognition-probe.lykn`. This first-class `cdc-verification.md` appends the current verdict; prompts/plans/close/ledgers remain first-class records. Temporary command captures (`static-results.json`, `mode-results.json`, `staged-results.json`, review-context.json and exact README-block copy) under `/private/tmp/lykn-s04-review-930356e-28qj0n80` and the isolated consumer are scratch reconstruction evidence, not new repository artifacts or a verifier product. No product/probe bytes changed.

**Bubble-up:** the two source-fidelity defects, source conditional conformance and complete71-fixture regression gap are resolved. Public task guards and usable API teaching are largely delivered; only the precise remaining R04/R05 checks/return teaching above prevent acceptance. Scope remains the original Slice04 capability and five-path correction subset; no architecture/grammar expansion. CDC should preserve this review, issue the next numbered narrow correction, and require affected current normal/actual-stripped/restored/staged proof. Root retains Git ownership. Metadata/typed-entry constraints require explicit separate final Arc01/package disposition; current04–07/A03/A04/future-owner work and the NEW independent final arc gate are unchanged.

At final handback source930356e is clean; ALL9 actual build imports and staged JS remain NORMAL/exactly restored, no native subprocess is active. After writing/checking this record I RELEASE ALL source/build/test/loader and planning-write custody to CDC/Root and STOP writes. Root commit allowlist is ONLY owning `cdc-verification.md`; the unchanged probe is not a new commit path. Verdict RETURN; no child acceptance, retrospective or parent closure is implied.
