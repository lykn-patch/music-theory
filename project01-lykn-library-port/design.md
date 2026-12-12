# Proposed port architecture

Status: design seed, 2026-12-12. These are recommendations for discussion, not an issued implementation assignment. [Porting notes](artifacts/porting-notes.md) identify source evidence and open decisions.

## Preserve musical behavior; adapt the language interface deliberately

Use a package rooted at `packages/music-theory/mod.lykn` with domain modules beside it, named exports, lisp-case source identifiers and explicit public facades. Source lives in package roots and feature subdirectories, never a top-level `src/`. `project.json` maps package and self-package specifiers to generated build output; normal user commands are `lykn build`, `lykn test`, `lykn check`, `lykn lint`, `lykn fmt` and `lykn dist` after confirming exact current CLI flags. Generated JS, declaration/package metadata and distribution output belong under ignored `target/lykn/`. Do not hand-author generated package.json or post-process output to conceal compiler defects.

Keep the musical core synchronous and independent of Deno, Node, browser globals, host proxies and import-time I/O. Build/test tooling may use Deno; that does not make Deno part of a controller's runtime. Host integration imports the core, never the reverse. Graph construction and exhaustive searches are explicit operations; module import should not run harmonization or construct the whole graph. Heavy graph/search work must be scheduled outside any bounded performance callback by its consumer; no real-time suitability claim is made here.

## Values, names and ownership

Prefer Lykn `type` + functions and checked factories to a mechanical Rust struct/method hierarchy. Candidate domain names retain Pitch, Note, PcChord, PcStack, VoicedChord and the quartal marker while making each transformation explicit. A general PitchClassSet remains a separate type. The final constructor/accessor syntax needs compiler-backed examples before approval.

Rust structural equality/hash/order must become explicit domain operations and canonical keys. Lykn `=` emits reference equality for arrays/objects; it is not Rust Eq. JS Map/Set keys are not interchangeable newly allocated equal records. Use numeric lexicographic comparators for ordered arrays and deliberate stable tie rules, rather than JS string sorting or identity-keyed chord maps. Preserve any genuinely unspecified HashMap order as unspecified, normalizing only that part of differential checks.

Borrowing is not available to protect caches. Copy and/or freeze known nested arrays at invariant-bearing ingress/egress, and keep dependent caches inaccessible. A shallow Object.freeze alone does not protect nested arrays. Immutable-return replacements are a plausible adaptation of mutable Chord/Scale setters, but must preserve atomic pattern changes, cache rebuilding and normalized inversion, with an explicit migration table. Passive reports remain distinguishable from factory-certified models. Freeze/copy implementation and mutating API adaptations remain design decisions; no promise follows from `bind` alone.

## Numeric domains and error channels

Preserve source domains at public boundaries: Pitch accidental i8; symbolic Note written octave u8; signed sound calculated before modulo reduction; finite MIDI 0..127; signed scientific OTH root octave i8; four distinct PCs 0..11 for PcChord/PcStack. Core Note does not acquire negative written octaves merely because OTH constructors accept -1. Internal calculations need explicit positive modulo rather than JS's negative remainder. Never use bitwise operations to simulate arbitrary Rust integer widths or silently truncate fractional/nonfinite input.

Number type annotations do not establish finite integral range. Production stripping removes type checks and pre/postconditions; therefore invariant validation must live in ordinary executable code, not solely assertions. Use structured expected failures with typed tags/fields and preserved nested causes. Decide the public wrong-primitive versus expected-domain error policy before writing wrappers: an automatically emitted type throw can precede a body returning Err, and stripping can otherwise change that behavior. `:any` is justified only at genuinely untyped ingestion followed by explicit validation, not as an API-wide shortcut.

Do not assume Option/Result auto-import from book prose. At the inspected 0.6 revision a standalone `(Ok 42)` emits an unbound call. Verify the post-merge compiler or explicitly define/export a shared result vocabulary. Preserve empty/absent/error distinctions and each API's validation order. A mathematical false-hypothesis verifier can legitimately return Err; do not rewrite it into success.

u64 totals and usize/u64 counts need an exactness policy. Proposed rule: compute/check exact wide values using BigInt where their source domain requires it; convert to Number only after an explicit safe-integer check. Public return and JSON encoding choices are unresolved, and the actual target host must support the selected representation. A Number-only silent loss beyond 2^53 is unacceptable; neither is an unexplained decimal-string wire break. Parent coverage exposes an exact unreduced ratio and f32 quotient; retain source float precision where observable, e.g. explicit f32 rounding after checking host support. Graph centrality is f64 with its existing meaningful tolerance, not a blanket fuzzy comparator for all results.

## Parsing, wire and output boundaries

Preserve complete-token versus maximal-prefix parsing, default recognizer policies, whitespace and accidental aliases, raw validation precedence and chosen origin. Rust regex Match exposes UTF-8 byte ranges; JS offsets are UTF-16 code units. The public Lykn prefix result must name its coordinate system and retain origin/suffix correctly, with non-BMP accidentals and Unicode whitespace controls. Do not reuse Rust offsets to slice JavaScript strings.

Runtime field naming can be idiomatic camelCase while explicit encoders retain Rust serde field/variant shapes where interchange parity is selected. Never equate JSON.stringify with validated serialization. Invariant-bearing decoders rerun factories and compare derived caches. Passive diagnostics preserve offending values rather than demanding they be valid successful input. Unknown-field, duplicate-key and direct-constructor normalization rules are type-specific. If raw JSON duplicate-key rejection is promised, ordinary JSON.parse has already discarded evidence; a token-aware ingestion path or an explicit approved boundary adaptation is required. This is a design gate, not permission to drop tests.

Preserve pure formatting and route output through an explicit sink/adapter with observable failure. Keep the Rust CLI and example SMF file writing separate from pure MIDI-number conversion. No blanket requirement to implement Rust std::io in a Bitwig host is inferred; document the equivalent usable capability.

## Capability ownership and proof

The full member inventory assigns files to arcs while distinguishing source, tests/fixtures, examples/data and manifests/license. Shared quartal graph/type re-exports should stay shared; wrappers retain direction and label policy. Split implementation by musical task, giving every increment its own public example, substantive negative cases and integration checks. Later Arc06 verifies complete consumer composition and staged bytes rather than postponing basic correctness.

Retain the source's independent finite controls: all 495 four-PC sets, all 4096 PC subsets, 228 graph vertices/600 edges, 14 orbit mappings and 52 canonical modes (56 requested rotations). Preserve exact traversal/parent/candidate order, normal-form deeper ties and top-K colexicographic ties. Use short exhaustive optimizer cases and the existing meaningful larger oracle where appropriate; do not substitute count-only checks. Large exhaustive or full-path work does not run inside a live controller callback.

Differential acceptance uses the released Rust library, exact normalized output shapes and independently sourced finite fixtures. Do not regenerate expected fixtures from the new Lykn algorithm merely to make tests pass. Widths, f32/f64, unordered maps and deliberate API adaptations need specific comparison rules. Keep a trace from each Rust capability to its Lykn export/test; a regex declaration census is only the initial navigation aid.

## External integration and release decisions

The Bitwig working reference pins Lykn release/0.6.x and explicitly leaves the backend unproven. Reconstructed GraalJS/ECMAScript results do not establish controller loading, ESM/data imports, globals, receiver binding or callback exposure. Coordinate those with `lykn/bitwig`; `bitwig-oth` owns the OTH product/visualiser, not this whole library. Do not pick a bundler, polyfill set, API version or JavaScript syntax floor from assumptions.

Before implementation dispatch: settle the invariant-preserving public values/results, exact wide-number/wire and parser-range choices, package identity and first-slice contract; reconcile incoming Lykn guide changes. Before any release: settle CLI/example application inclusion, actual host claim/gate and registry/license/distribution details. Preserve the original MIT notice for derived source/data; Lykn scaffold's Apache-2.0 default must not overwrite it.
