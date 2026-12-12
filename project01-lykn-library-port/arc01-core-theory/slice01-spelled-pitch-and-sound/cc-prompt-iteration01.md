# CC refinement assignment — Slice01 iteration01

Execute this preserved correction, then return for independent CDC review. Current assignment `arc01-core-theory/slice01-spelled-pitch-and-sound/cc-prompt-iteration01.md`; predecessor `cc-prompt.md` is preserved. Initial candidate c116a1eae9336103d597c177ee57e7b584698d8b is unaccepted. Same selected OpenAI CC gpt-6-luna/high, CDC `/root/lykn_arc01_cdc` gpt-6.1-sol/high; Root alone owns Git/index/commits. Iteration1 of5; replacement context does not reset it. Arc01-only authority, no Arc02/Main product integration/remote writes/publication/language edits.

Source cwd `.worktrees/release-0.1.x`, clean release/0.1.x at c116a1e. Planning root `/Users/oubiwann/lab/lykn/music-theory/.worktrees/planning/project01-lykn-library-port`. Confirm this assignment against slice-plan.md. CDC releases source/loader custody to you at dispatch; no overlapping source writer/test loader. SDK bytes remain immutable99a09c7f66f595b3b1135d328475b50b3e6c1a5c in `/tmp/lykn-music-theory-toolchain-99a09c7f/source`. Same PATH/DENO_DIR as original prompt, same compiler SHA2565e39842d98792c3253566d01edc3840345e2dbf408ca80a28bfbab5ba3ce0c61 and Deno2.9.6. Use native Lykn only, never raw Deno/Node or handwritten output. No new investigation; this is a source-inspected repair to existing contracts.

## Required reading/intake before edits

All listed required text must be loaded completely in visible bounded reads; recover truncation. Update `artifacts/execution.md` with iteration-specific source state, exact text extents/data coverage and a brief source-cited contract readback before dependent edits. Earlier receipts alone do not establish this intake. The original prompt's API/oracles/authority remain binding; its initial-intake manifest is historical for reread scope, and this iteration manifest governs current reloads. Read in order:

- Required-full: source/planning AGENTS.md; this prompt, slice-plan.md, ledger.md, cdc-verification.md and current doer closing-report.md; the complete project project-plan.md/design.md/ledger.md and arc arc-plan.md/ledger.md; complete113-line artifacts/porting-notes.md. Apply notes musical1/2, G01–G04 and D01–D07 via the binding design appendix. Historical82f cutoff and diagnostic Err.message do not supersede current99a/explicit Err.error.
- Required-full: original cc-prompt.md for preserved API/oracles, current packages/music-theory/{pitch,note,result,mod}.lykn, all3 test/*_test.lykn, README.md and examples/spelled-sound.lykn at c116a1e. Read artifacts/execution.md sections `Assignment and source state`, `Required text coverage`, `Contract readback`, implementation mapping, final checks/failed docs remedy and source/output sets; historical raw read commands are reference-only.
- Required-section: pinned Rust note/pitch.rs18–31 and232–343, tests/note/test_pitch.rs316–410 and library manual03 `Recognizer grammar and borrowed ranges`; these define maximal Unicode-scalar prefix versus whole-token contracts. Required-data: rerun complete CSV projection `owner_arc=arc01 AND source_path contains /note/` (all11 rows,5 production/6 test, no sampling), inspecting fields/path/hash/ownership and naming later exclusions. Current CSV remains original pinned b5fc reference.
- Required-section stable language snapshot: skills/lykn/SKILL.md `Before You Do Anything`, `Modules`, `Anti-Patterns to AVOID` including exact DD50 `?`/`if` hard rule599, `lykn CLI`, `Deno Runtime & Testing`; core idioms ID19/26/30/32/33; anti-patterns14–17/24/38–40/47; type discipline ID06–08/29–30; testing guide ID11–16. Required-full philosophy and host contract if no longer reliably available; otherwise revalidate unchanged bytes/current cutoff and retain prior full read with reason. Required-section engineering-methods prompt-authoring `Required reading and CC intake`, work-verification correction-review retention rule. These bound rereads without omitting any current contract.

Readback must explain why a positive𝄪 test passed the faulty code-unit class, why G-clef is a source-derived negative control, what remains unchanged under D01/G01/G03/G04, and what developer configuration is distinct from runtime package dependencies. No source edit by CDC is supplied to copy. Stop affected work on contradictions; coherent intake permits repair without another permission round.

## R01 — repair exact Unicode prefix alphabet (S04/S06)

Actual independent failure at c116a1e, in BOTH native normal and assertion-stripped package output: `parse-pitch-prefix("C𝄞minor")` and `parse-pitch-prefix("C𝄪𝄞minor")` return Err(InvalidPitch). Native13/13 tests pass while this real public probe exits1. Evidence: cdc-verification.md and artifacts/cdc-prefix-probe.lykn. The initial positive𝄪 control did not distinguish scalar matching from code-unit matching; this assignment adds the missing discriminator, not a new grammar.

At pitch.lykn135, LETTER-PREFIX-REGEX contains supplementary𝄪 without a Unicode flag. ECMAScript then treats its surrogate components as independent class members. G-clef𝄞 shares the high surrogate, which gets consumed into an invalid partial token. Rust's pinned regex operates on Unicode scalar values and stops before the G clef.

Binding repair: preserve the SAME literal source alphabet/anchoring/maximal-run policy and make matching scalar-aware. Recommended exact change: `(regex "^[ABCDEFGabcdefg][b♭#sS♯𝄪x]*" "u")`. An alternative scanner must retain identical source grammar and be explained, not silently broaden accepted accidentals. Never recover by shortening an invalid accidental run after parsing fails.

Add direct public tests in pitch_test.lykn for BOTH records:

| Input | Pitch | Token | Suffix | endUtf16 | endUtf8 |
| --- | --- | --- | --- | --- | --- |
| C𝄞minor | C0 | C | 𝄞minor | 1 | 1 |
| C𝄪𝄞minor | C+2 | C𝄪 | 𝄞minor | 3 | 5 |

Both start offsets0; origin equals exact argument; returned values remain frozen. Whole-token `parse-pitch` on either full string remains Err(InvalidPitch). Existing C♯minor2/4, C𝄪minor3/5, Csus2, mixed C#b/C♯b failure, overflow/no-shortening, leading whitespace and suffix-origin controls remain. Verify in ordinary and stripped output. Do not introduce TextEncoder/global host assumptions (D02/D04).

## R02 — document actual local developer prerequisites (S05/S06)

README currently says CLI on PATH suffices for native build/test/docs. At this pending0.6 cutoff, tests compile with a local SDK and macros; docs additionally need the independently verified absolute-path alias because pinned doctest.rs283–292 uses effective-config-parent/packages/lang/mod.js. The underlying runner bug is NOT fixed in this slice.

Keep the existing useful example/commands, but document a built/staged Lykn0.6 SDK at revision99a09c7f, native `lykn link jsr:@lykn/testing SDK_PATH`, and the ignored project.local.json import configuration. Explain three distinct override shapes with portable path placeholders/parameters, not private /tmp or /Users/oubiwann paths:

1. exact `jsr:@lykn/testing` -> SDK target/lykn/dist/testing/ DIRECTORY for macro sources;
2. exact `jsr:@lykn/lang` -> SDK target/lykn/build/lang/mod.js FILE for test compilation;
3. exact absolute THIS_CHECKOUT/target/lykn/packages/lang/mod.js -> same SDK FILE for current docs harness.

State that `lykn link` with literal runtime jsr:@lykn/lang writes a directory and is insufficient; preserve successful native setup and original failures in execution evidence. Distinguish optional development config from the dependency-free pure runtime package. No publication/version availability/Bitwig claim, generated-file patch, symlink, SDK rebuild, config broadening or language fix. README should not imply a fresh unconfigured CLI can run all commands. Native docs/example checks still run through actual Lykn.

## R03 — apply recorded surface conditional idiom (S01/S06)

The initial prompt carried stable skill599's hard rule: `?` for value expressions, `if` for statements. Current value-position ifs include format-pitch's accidental mark; symbol-index binds; parse-pitch letter/sign binds and final Result choice; midi-pitch and final text-MIDI Result choice. Convert these SELECTIVELY to `?` preserving every branch and error channel. Genuine early guards/loop updates/breaks remain `if` statements with explicit return when needed; do not reproduce G02's bad null guard. No API/error/validation-order change and no wholesale boolean rewrite. Inspect remaining conditionals manually; native lint did not flag this rule.

## Required validation, allowed delta and return

Retain ALL original musical, numeric, ownership, Result, whitespace, failure and scope contracts. Reuse tests/fixture tables and actual public facade; no new validator framework or test generated from the new algorithm. Native fmt/check/lint over affected source and complete native test suite; normal example and docs; native dist and fresh staged public consumer. All4 package sources must again be individually compiled with --strip-assertions into actual build locations before rerunning tests (native build has no strip flag), then explicitly restore normal outputs (compile without strip or remove only owned package build before native build; incremental build alone can retain newer stripped outputs). Record exact set, counts and failures. Independent probe will be rerun by CDC. Preserve13 initial tests and add discriminating cases; do not weaken expectations or replace the initial scalar witnesses.

Allowed source delta: packages/music-theory/pitch.lykn, packages/music-theory/note.lykn (conditional idiom only unless explained contract-equivalent local correction), test/pitch_test.lykn, README.md. Other initial source files remain unchanged; report a concrete need before expanding. Ignored project.local.json/generated target outputs stay within prior authority and uncommitted. Planning writes only append iteration evidence/intake and update your existing closing report with all6 row dispositions, current candidate, artifact inventory and honest bubble-up; retain the initial attempt and failure. Do not change ledger status, CDC review/probe, issued prompts or governing decisions.

Return source baseline/diff allowlist, exact native results/source-output population, R01–R03 disposition, remaining concerns and a scoped Root candidate commit request with both Co-authored-by trailers. Root commits the proposed repair BEFORE CDC re-review; then explicitly release source/loader custody. Same role/settings and no external actions. Your result is attested/proposed-done; final acceptance and slice/arc/project closure remain independent gates. If context is insufficient, report before skimming; a same-model replacement is permitted without resetting iteration1.
