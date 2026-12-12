# Slice01 CC execution evidence

## Assignment and source state

- Active assignment: initial `arc01-core-theory/slice01-spelled-pitch-and-sound/cc-prompt.md`, planning revision `742977330d46991e0a5aa86c70503b468abe3f5a`; the three governing plans recorded there are dirty relative to that revision and were read from the live planning worktree.
- Source worktree: `.worktrees/release-0.1.x`, branch `release/0.1.x`, HEAD `bf1b464823c21c0839d979b2a6bde492f7211e97`, initially clean. The root source repository's `AGENTS.md` and source worktree `AGENTS.md` agree on the authorized branch, path, and ownership limits.
- Reference: mt-rs `.worktrees/release-0.7.x`, reviewed revision `b5fc62a80ecf242abe8596e52b31655f44e3589a`; actual source-map hashes/line counts match the pinned map for the inspected note files. `LICENSE` is the pinned MIT 2020 Ozan Kaşıkçı notice.
- Language: immutable snapshot `/tmp/lykn-music-theory-toolchain-99a09c7f/source`, revision `99a09c7f66f595b3b1135d328475b50b3e6c1a5c`, compiler SHA256 `5e39842d98792c3253566d01edc3840345e2dbf408ca80a28bfbab5ba3ce0c61`, Deno 2.9.6 binary SHA256 `b3ac3bd206e48c26026cadd80c1367e96c149f9c66130952382a642b09fa8a71`. The private `toolchain.json` was reread after Root added `verified_native_setup`; executable and snapshot identities were unchanged. No moving language checkout or sibling repository was edited.
- Planning status at intake: `project-plan.md`, `arc-plan.md`, and `slice-plan.md` were modified in the planning worktree; `design.md`, ledgers, notes, CSV, prompt and guide probes were not shown modified. I used the current authorized text, not the superseded v1.0 no-dispatch/read-only language.
- Tool access: default executor launch rejected its configured symlinked `~/.codex` writable root. Read commands succeeded through reviewed scoped command escalation; no global configuration was changed.

## Required text coverage

Visible bounded reads completed with no unresolved truncated ranges:

| Required input | State / loaded extent |
|---|---|
| Source root `AGENTS.md` and `.worktrees/release-0.1.x/AGENTS.md` | Complete; same authority text. |
| Active initial CC prompt | Complete; supplied in the dispatch message and independently loaded from planning. No predecessor. |
| Planning `AGENTS.md` | Complete. |
| Slice plan and slice ledger | Complete, 36 and 10 lines respectively; live planning versions. |
| Project plan and project ledger | Complete, 86 and 15 lines. Current project plan includes the Arc01 Autonomous Mode amendments. |
| Design and arc plan and arc ledger | Complete, 68, 57 and 10 lines; design includes the binding D01–D07 appendix. |
| `artifacts/porting-notes.md` | Complete, lines 1–113. Both musical-behavior sections, G01–G04, D01–D07 and their caveats loaded. |
| `artifacts/guide-probes.json` | Complete, all 57 lines. Historical diagnostics only, not executed runtime/library proof. |
| `artifacts/source-map.csv` | Required-data query returned every one of 35 rows whose owner is `arc01`, including path, role/kind, source line count and hash. Separate note queries returned 5 production rows and 6 test/fixture rows. The sixth note test row (`test_key_signature.rs`, 649 lines) is Slice04-owned and outside this prompt's required set. The five required tests total 932 lines; all were read completely. |
| Pinned compiler `toolchain.json` | Complete JSON read, including Root's subsequently appended verified setup entry. |
| Lykn `skills/lykn/SKILL.md` | Complete, lines 1–808. |
| Lykn `docs/philosophy.md`, `docs/host-contract.md` | Both complete, 465 and 79 lines. |
| Lykn `docs/guides/09-anti-patterns.md`, then `01-core-idioms.md` | Both complete, 1–1117 and 1–1372; anti-patterns were loaded before code work. In particular anti-14/15/16/24/39/47 and idiom-02/07/15/26/30/31 plus `?` versus statement `if` were applied. |
| Lykn selected sections | `02-api-design.md` IDs 01–04, 06–11, 27–28; `03-error-handling.md` IDs 01–04, 23–26; `04-values-references.md` IDs 01–13, 24–26; `05-type-discipline.md` IDs 01–08, 29–30; `10-project-structure.md` IDs 01–03, 08–14; `15-lykn-cli.md` IDs 00–04d, 05–06; and `16-testing.md` IDs 01–16 and conventions, complete named sections including examples/rationales. |
| Framework guides | Collaboration-framework skill loaded; project-management `guides/README.md` complete (232 lines); prompt-authoring guide complete (524 lines, including required-reading/intake and readiness); work-verification ledger discipline and evidence-strength guides complete. |
| Rust library router/manual | `docs/skills/library/SKILL.md` and guides 01-orientation, 02-representations, 03-core-and-parsing all complete. |
| Rust production witnesses | `errors.rs` (48), `pitch_symbol.rs` (91), `pitch.rs` (343), `note/mod.rs` (569) each complete. `key_signature.rs` (374) is mapped to Slice04 and was not required for this assignment. |
| Rust public tests | `test_note.rs` (143), `test_pitch.rs` (410), `test_pitch_symbol.rs` (92), `test_enharmonic.rs` (92), `test_notes_trait.rs` (195) each complete. `test_key_signature.rs` is not in the prompt's required-full set and remains Slice04-owned. |
| Rust license | Complete, full MIT text copied for faithful `LICENSE` delivery. |

## Contract readback before implementation

The core has three separate questions. A `Pitch` is its written letter plus signed accidental; a `Note` adds a written octave. Structural equality preserves both, while pitch-class equality deliberately forgets spelling and register. Signed sound is `12 * (octave + 1) + natural(letter) + accidental`, evaluated before any modulo operation. MIDI is a later checked finite boundary, never a wrap or clamp. The pinned source and notes establish Cb4/B3 as distinct spellings at sound 59, B#4/C5 as distinct spellings at 72, C4 as 60, and textual C-1 as MIDI 0 without admitting a negative stored Note octave (porting-notes musical behavior 1; `note/mod.rs` 25–115; `test_note.rs`; `test_pitch.rs`).

Factories accept untyped external values only so they can return a stable `Result` for malformed primitives and shapes. They must check primitives and finite integral domains in ordinary body code before arithmetic, preserve the original bad value, and report the prompt's exact field/expected strings and validation order. Constructors remain private; records and nested records are rebuilt and frozen without freezing or mutating caller input. Typed domain queries still validate forged shapes at runtime and throw `TypeError` even in assertion-stripped output. This is required because Lykn `bind`, annotations, and shallow `Object.freeze` do not establish deep mutable-array invariants; `=` on objects is identity, not musical equality (design D01/G01/G04; anti-pattern IDs 14–16/39; values IDs 01–13/24–26; slice ledger S02–S03).

The two pitch scanners cannot be collapsed. Whole-token parsing accepts only the exact accidental alphabet and one sign direction, rejects overflow while scanning so later cancellation cannot repair an invalid run, and does not trim. Prefix parsing takes the source regex's entire maximal anchored run, then validates that whole run; it cannot shorten an invalid maximal run to an earlier valid pitch. Its result keeps the exact origin and suffix, UTF-16 slice offsets, and separately counted UTF-8 bytes. Thus C♯minor ends at UTF-16 2 / UTF-8 4, C𝄪minor at 3 / 5; C#b and C♯b fail, leading em-space fails, and C-sus2 text consumes `Cs` as C-sharp (porting-notes musical 1/2; design D02; Rust `pitch.rs` 18–31, 275–342; `test_pitch.rs` parser controls; slice ledger S04). The easy-to-miss constraint is *maximal-prefix validation before returning*: regex matching is not permission to backtrack to a shorter valid token.

Text MIDI parsing trims once using the explicit Rust whitespace set (not JavaScript's broader default trim), separates an ASCII signed i16 octave with no plus sign, validates the pitch before reporting numeric range errors, then calculates the signed coordinate. Solver input order is Pitch first, then i32 target; it returns a written octave only if divisibility by 12 and u8 octave bounds both hold. Expected failures remain `Err` variants and no partial Note escapes. Domain invariants used by consumers must remain in stripped builds; the required proof therefore builds normally, compiles every owned source file with `--strip-assertions`, reruns bad public inputs against that output, then restores normal output (design D01–D03/G04; prompt proof oracles; type discipline IDs 05,08,29–30; error handling IDs 23–26; ledger S03–S04).

Scope is this first usable package increment: Result, basic Pitch/Note, symbol/byte conversion, equality, signed sound, parser and checked MIDI APIs, README/example/license, and source-backed public tests. Interval-dependent transformations, contextual spelling/KeySignature, shared raw wire parsing, and generic Notes output remain explicitly assigned to Slices02–04 (design D06 and slice plan); no Arc01 or host-compatibility claim follows from this slice. Normal package operations must use the pinned Lykn CLI; use a real `music-theory` facade import for tests and example. Distribution output is generated only by `lykn dist`; local compiler paths remain ignored config. A staged consumer and executable docs fences are separate integration checks, while all rows stay open for CDC review (prompt verification/return; project/arc/slice ledgers; Lykn philosophy principles 1–3; project-management wayfinder Autonomous Mode; evidence-strength guide).

## Required-data coverage

- Arc01 source-map query: owner=`arc01`; returned 35 data rows, no filtering beyond that predicate.
- Note production projection: path contains `crates/mt/src/note/`; 5 rows returned (all mapped source files); line-count denominator 1,425 lines.
- Note tests/fixtures projection: path contains `crates/mt/tests/note/`; 6 rows returned, 1,581 lines total; required-full subset of five tests read completely (932 lines); `test_key_signature.rs` is explicitly excluded as later owner.
- The map's `declaration-survey` and `inventoried-not-fully-read` labels remain inventory evidence, not claims of full Arc01 source review. This slice's fully read Rust subset is exactly the note source and tests listed above.

## Implementation mapping

| Pinned Rust symbol/behavior | Lykn implementation and evidence | Disposition |
|---|---|---|
| `NoteError::{InvalidPitch,MidiPitchOutOfRange,UnrepresentableNote}` | `result.lykn` exports `Ok`/`Err`; `pitch.lykn` creates stable invalid-input/pitch errors; `note.lykn` returns checked MIDI, parse, and solver errors. Public error-shape/precedence assertions are in `test/pitch_test.lykn` and `test/note_test.lykn`. | Implemented for the assigned primitive/parser/note surface. |
| `NoteLetter::{ALL,from_u8,distance}` | `pitch.lykn`: `NOTE-LETTERS`, `note-letter-from-index`, `note-letter-distance`. Independent expected values and byte boundaries are in pitch tests. | Implemented. |
| `PitchSymbol::{ALL,from_pitch,to_pitch,Display}` | `pitch.lykn`: `PITCH-SYMBOLS`, `pitch-from-symbol`, `format-pitch-symbol`; complete 21-symbol independently transcribed table in pitch tests. | Implemented. |
| `Pitch::{new,PartialEq,is_enharmonic_to,as_u8,from_u8,Display,try_parse,FromStr,from_regex}` | `pitch.lykn`: `make-pitch`, `pitch-equal?`, `pitch-enharmonic?`, `pitch-class`, `pitch-from-u8`, `format-pitch`, `parse-pitch`, `parse-pitch-prefix`; `test/pitch_test.lykn` covers all 7×256 pitch classes, boundaries, exact spelling, parser maximality, and UTF-16/UTF-8 spans. | Implemented for this slice. `pitch-shape?` and `copy-validated-pitch` are module-level named helpers needed by `note.lykn`, but are absent from the package facade. |
| `Note::{new,PartialEq,absolute_semitones,Display,midi_pitch,parse_midi_pitch,note_from_spelling_and_absolute}` | `note.lykn`: `make-note`, `note-equal?`, `absolute-semitones`, `format-note`, `midi-pitch`, `parse-midi-pitch`, `note-from-spelling-and-absolute`; `test/note_test.lykn` covers the pinned sound/MIDI/parser/solver cases and ownership invariants. | Implemented for this slice; `format-note` preserves the source's octave-free display behavior. |
| `Pitch::transpose_*`, interval constructors, contextual pitch/KeySignature helpers | Not exported in this package slice. | Slice02 for interval-dependent work; Slice04 for contextual spelling and key signatures. |
| Serde-like Pitch/Note/Interval/Chord wire functions | Not exported. | Slice03. |
| Generic `Notes` formatting/output | Not exported. | Slice03. |
| All 9 ScaleTypes and 14 Modes | No implementation in this slice. | Later Arc01 work, as the plan specifies. |

## Implementation and validation evidence

The source worktree started clean at `bf1b464823c21c0839d979b2a6bde492f7211e97`. Files requested for the candidate source commit are exactly: `.gitignore`, `LICENSE`, `README.md`, `project.json`, `packages/music-theory/deno.json`, `packages/music-theory/mod.lykn`, `packages/music-theory/note.lykn`, `packages/music-theory/pitch.lykn`, `packages/music-theory/result.lykn`, `test/note_test.lykn`, `test/pitch_test.lykn`, `test/public_consumer_test.lykn`, and `examples/spelled-sound.lykn`. `project.local.json` contains only the pinned ignored SDK/docs-runner overlay and must not be committed. Generated `target/` and `dist/` outputs are ignored and uncommitted.

The successful native developer gates, run against the stable Lykn snapshot/compiler and its recorded `DENO_DIR`, were:

| Command | Result |
|---|---|
| `lykn fmt -w packages/music-theory/*.lykn test/*.lykn examples/*.lykn` | Formatted owned `.lykn` inputs. |
| `lykn fmt --check packages/music-theory/*.lykn test/*.lykn examples/*.lykn` | Pass after formatting; 8 files checked. |
| `lykn check packages/music-theory/*.lykn test/*.lykn examples/*.lykn` | All 8 files parsed/checked. |
| `lykn lint packages/music-theory test examples` | No findings in 8 files. |
| `lykn build` | `@lykn/music-theory` built successfully. |
| `lykn test test` | 13 passed, 0 failed: 5 note tests, 7 pitch tests, 1 public-consumer test. |
| `lykn run --no-prompt examples/spelled-sound.lykn` | Pass; prints Cb/B spelling distinction, both signed sound 59, C-1 as MIDI 0, and C10 as `MidiPitchOutOfRange` at 132. |
| `lykn dist` | Staged package successfully at ignored `target/lykn/dist/music-theory/`. |
| Isolated scratch consumer: `lykn run --no-prompt consumer.lykn` with `music-theory` mapped directly to staged `mod.js` | Pass against freshly staged package; Cb4 and B3 remain unequal while both report 59. Scratch project is `/private/tmp/lykn-music-theory-slice01-consumer-7429773`, outside the repository. |
| `lykn test --docs README.md` | 1 executable block, 1 passed, 0 failed, 0 skipped after the project-local runner mapping below. |

Production proof: native `lykn compile FILE --strip-assertions -o target/lykn/build/music-theory/RELATIVE.js` compiled each of the four owned package `.lykn` files (`mod`, `note`, `pitch`, `result`). `lykn test test` then ran against the stripped build with normal test compilation and passed 13/13, including malformed numeric/type/shape inputs, caller-alias mutation checks, and parser boundaries. Afterwards `lykn build` restored the normal developer output and the normal 13-test/example/docs/lint/format gates passed again. Production compile emitted non-fatal warnings: type-constructor-name shadow warnings for the private `Note`, `Pitch`, and `Prefix` type declarations; an unused `Result` type binding; and an unused `character` binding at `rust-whitespace?`. The public tests and linter pass; these warnings remain visible for CDC review rather than being suppressed.

Preserved tool behavior and recovery:

- The first `lykn fmt --check` invocation had no file arguments and printed usage; the supported `--check` invocation with all eight owned files was then used. Its first complete pass identified only `test/public_consumer_test.lykn` and `examples/spelled-sound.lykn` as unformatted; `lykn fmt -w` corrected these, and the full check passed.
- The first `lykn test --docs README.md` generated its single-block test, then failed before executing because the harness imported the nonexistent source-worktree path `target/lykn/packages/lang/mod.js`. Root traced this to `doctest.rs` deriving the runner runtime from the effective config parent and privately confirmed a project-local mapping. The ignored `project.local.json` now maps that exact absolute import key to the pinned staged runtime file `/tmp/lykn-music-theory-toolchain-99a09c7f/source/target/lykn/build/lang/mod.js`; its testing package mapping and `jsr:@lykn/lang` file mapping remain intact. The README doctest then passed. This is a local compiler/test-runner path issue, not a source workaround; no symlink, SDK edit, or generated JS edit was made.
- The docs gate generated one ignored test under `target/lykn/target/lykn/test/doctest/README_md.test.js`; it was not manually removed or edited.

All claims above are implementer evidence for proposed-done status. CDC independent review, acceptance and ledger state remain outstanding.
