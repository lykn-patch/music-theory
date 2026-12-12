# CDC independent verification — Slice01

Reviewer: `/root/lykn_arc01_cdc`, OpenAI gpt-6.1-sol/high. Implementer: `/root/lykn_arc01_cdc/lykn_core_cc`, OpenAI gpt-6-luna/high. Two contributors, Arc01 Autonomous Mode. CDC has not repaired source. Current verdict: **RETURN FOR ITERATION01; no slice acceptance**.

## Initial review — 2026-12-12, candidate c116a1eae9336103d597c177ee57e7b584698d8b

Source clean release/0.1.x. Initial assignment cc-prompt.md at planning7429773, plus the recorded actual-context plan amendments. Root committed13 allowlisted files before source/loader custody passed CC -> CDC. Read every changed source/test/config/example/README/LICENSE file, the CC intake/readback/mapping and completed six-row proposed close. Read pinned Rust core bodies/tests, full detailed notes, binding design and owning plans/ledgers. Current immutable compiler99a09c7f and Deno2.9.6 used, with recorded ignored local SDK/doctest import overrides. No moving compiler or host test.

Independent reproduction:

- Native `lykn build` PASS, `lykn test test` selects3 test sources/13 tests and PASS13/0. The21-symbol and7×256 pitch-class oracles, identity/sound, copied/frozen ownership, numeric/solver/MIDI and parser controls ran through real public exports.
- `lykn lint packages/music-theory test examples` PASS8 files,0findings; native fmt --check PASS all8 owned Lykn files; `lykn test --docs README.md` selects1 block/1 test,0skips, PASS1/0. Actual docs output is nested target/lykn/target/lykn/test/doctest due the effective-config-parent runner behavior.
- Individually native-compiled all4 package source files with --strip-assertions into the actual build/music-theory locations; native tests again PASS13/0. Exact set: mod,pitch,note,result.lykn -> same-stem .js. Test command does not build the package.
- Focused real public probe `artifacts/cdc-prefix-probe.lykn`, invoked through `lykn run --no-prompt` from the source worktree, FAILS exit1 in BOTH normal and stripped modes. Both observations printed `C𝄞minor` and `C𝄪𝄞minor` as Err(InvalidPitch). The original assertion was on the first witness; both wrong return values were visible.
- Recompiled the same4 package files without stripping to restore normal output; source remained clean. Private type-shadow/unused-binding compiler warnings were visible, not suppressed. Native lint independently reports no findings; warnings are not musical failure proof.

Root independently attested exact MIT bytes and absence of generated/private-path commit contamination. CDC inspected the actual notice and JSON/export surface. Distribution and isolated staged-consumer claims are currently doer-attested; final fresh candidate will receive those independent checks after repair.

## Findings

**R01 — correctness-grade, blocking S04/S06.** pitch.lykn135 defines an ECMAScript character class containing supplementary double-sharp𝄪 without Unicode mode. That class matches UTF16 surrogate code units. G-clef𝄞 shares the high surrogate, so the maximal match wrongly consumes half of it; full-token validation then rejects what should be a valid C prefix. Rust pitch.rs18's regex consumes Unicode scalar values. Expected `C𝄞minor`: Pitch C0, token C, suffix𝄞minor, endUtf16=1,endUtf8=1; expected `C𝄪𝄞minor`: Pitch C2, token C𝄪, suffix𝄞minor, endUtf16=3,endUtf8=5. Both starts0, origin unchanged. Preserve whole-token rejection and mixed/overflow accidental-run failure; do not fix by shortening invalid accidental runs. Recommended repair is `u` regex flag, with both valid/non-accidental scalar witnesses through public APIs in both modes.

**R02 — documentation, required for S05/S06.** README's 'With the Lykn CLI available on PATH' setup is insufficient for the documented test/docs commands at this pending0.6 cutoff. Current tests rely on ignored local testing/runtime SDK overrides and the separately verified exact-path docs-runner alias. Original failing docs command and successful configuration remedy are preserved in CC execution evidence. Document these development prerequisites/portable configuration shapes explicitly, distinguishing them from runtime package dependencies; do not embed private /tmp paths, patch generated output or claim the underlying runner bug fixed.

**R03 — required source-guide conformance for S01/S06.** Current code uses `if` in value positions (format-pitch accidental mark, symbol index binds, parse-pitch letter/sign binds and final Result selection, midi-pitch/final MIDI Result selection). Stable Lykn skill599 explicitly makes `?` in expressions and `if` in statements a hard rule for LLM-authored code, carried in the initial prompt. Replace value conditionals selectively with `?`; retain genuine guard/loop statements and explicit early returns (G02). This is a source idiom correction, not a claim that native lint detected the issue or that current musical output differs.

## Row accounting and evidence retention

All6 ledger rows remain open while the slice is returned. S02/S03 behavior has reproduced normal/stripped evidence above; S01 native package/source/license checks substantially reproduced, with R03 unresolved. S04 is disproved by R01; S05 public/example/documentation claims still need the final staged-consumer check and R02; S06 intake/readback is checked but exact Unicode alphabet/application of guide rules needs repair. No doer receipt is promoted to proof of comprehension. New tests must discriminate the actual code-unit defect; the initial positive𝄪 example passed both correct and incorrect regex modes, an author-oracle gap as well as an implementation defect.

The initial close's six-row walk and artifact/bubble-up inventory are present after its administrative completion, without source changes. Retain initial failures and this verdict. Correction review will inspect the actual repair diff, rerun affected normal/stripped/parser/documentation/public-package checks, and explicitly decide retained evidence. No scope reduction or new language work is authorized. Later Note/Interval/Chord/Scale wire/output/contextual owners remain as recorded; arc/project rows remain open.
