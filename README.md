# Lykn music theory

This package preserves three musical coordinates that are easy to conflate:
written spelling, written register, and signed sound. MIDI is a fourth boundary:
it accepts only finite integer sound values from 0 through 127. A checked
conversion reports an error instead of wrapping or clamping a symbolic note.

`Pitch` stores an uppercase A–G letter and an integer accidental from -128 to
127. `Note` adds a written octave from 0 to 255. The factories return
`Ok(value)` or `Err(error)`; they validate untyped input before constructing
frozen records. Explicit `pitch-equal?` and `note-equal?` compare notation,
while `pitch-enharmonic?` compares pitch class.

For example, C-flat 4 and B 3 are not the same written note, although both
have signed sound 59. B-sharp 4 and C 5 similarly have sound 72. `format-note`
keeps the source library's deliberate display convention and omits octave;
use the record's `octave` field when register is needed.

## Development setup and checks

The native build, tests, and README doctest use a locally built and staged
Lykn 0.6 SDK at revision `99a09c7f66f595b3b1135d328475b50b3e6c1a5c`. The
`SDK_PATH` below is the absolute path to that SDK checkout; `THIS_CHECKOUT` is
the absolute path to this repository checkout. First link the testing macros:

```sh
lykn link jsr:@lykn/testing "$SDK_PATH"
```

The link supplies the macro sources from the SDK's `target/lykn/dist/testing/`
directory. Keep the compiler runtime as a file override in the ignored
`project.local.json`; replace each placeholder with its corresponding absolute
path:

```json
{
  "imports": {
    "jsr:@lykn/testing": "<SDK_PATH>/target/lykn/dist/testing/",
    "jsr:@lykn/lang": "<SDK_PATH>/target/lykn/build/lang/mod.js",
    "<THIS_CHECKOUT>/target/lykn/packages/lang/mod.js": "<SDK_PATH>/target/lykn/build/lang/mod.js"
  }
}
```

The trailing slash on the testing path is significant: it maps to the macro
source directory. Both Lykn runtime overrides map to the built `mod.js` file.
The final absolute import key supplies the current docs harness, which resolves
its runtime under the effective config parent. At this pinned 0.6 cutoff,
`lykn link jsr:@lykn/lang "$SDK_PATH"` writes a directory and does not provide
the file expected by tests; the local file mappings above are required. This
documents the current runner setup, not a compiler fix.

These ignored project-local overrides are developer tooling configuration,
not dependencies of the pure runtime package. The package source imports no
Deno, Node, browser, or Lykn SDK APIs. A consumer of the built package does not
need this checkout's local test macros or compiler-runtime overrides.

After setup, run these native Lykn commands from the repository root:

```sh
lykn build
lykn test test
lykn test --docs README.md
lykn run --no-prompt examples/spelled-sound.lykn
lykn run --no-prompt examples/interval-motion.lykn
lykn run --no-prompt examples/chord-recognition-output.lykn
lykn dist
```

The example imports the public `music-theory` package map, constructs C-flat 4
and B 3, compares written identity separately from signed sound, parses C-1 as
MIDI 0, and prints the checked MIDI error for C10. The `parse-midi-pitch`
parser can read signed textual octaves such as `-1`; this does not add negative
octaves to the stored `Note` domain.

The interval example builds ascending and descending spelled-note lines from
C-flat 4, shows interval symbols and signed sounds, and demonstrates that
Pitch transposition wraps pitch class while Note motion uses the full signed
sound count to solve a written register.

```lykn,run
(import-macros "testing" (is is-equal))
(import "music-theory" (make-pitch make-note note-equal? absolute-semitones
  format-note parse-midi-pitch))
(bind cb4 (get (make-note (get (make-pitch "C" -1) "value") 4) "value"))
(bind b3 (get (make-note (get (make-pitch "B" 0) "value") 3) "value"))
(is (not (note-equal? cb4 b3)))
(is-equal (absolute-semitones cb4) 59)
(is-equal (absolute-semitones b3) 59)
(is-equal (format-note cb4) "Cb")
(is-equal (get (parse-midi-pitch "C-1") "value") 0)
```

`make-interval(options)` takes an object with all four required fields:
`:semitone-count` (integer 0–255), `:quality`, `:number`, and `:step`. The
quality, number, and step values are checked independently; `:step` must be
present and may be `null` to represent no step. This creates a raw interval,
so its valid spelling metadata is preserved even when it differs from the
canonical interval for that count. For example, this is a valid raw spelling
of five semitones, not a canonical perfect fourth:

```lykn
(import "music-theory" (make-interval))
(make-interval
  (obj :semitone-count 5 :quality "Augmented" :number "Second" :step "Half"))
```

`interval-from-semitone(count)` instead constructs the canonical interval for
counts 0 through 24; `intervals-from-semitones(counts)` constructs a nonempty
array of those canonical intervals. Pitch transposition uses the interval
count modulo 12 and canonicalizes the resulting pitch, including for count
zero. Note motion adds or subtracts the full count. At count zero it copies
the input note's written pitch and octave; at a nonzero count it selects the
canonical-sharp target pitch class and solves the written octave from the
target sound. It returns `UnrepresentableNote` when that octave cannot fit the
stored range, without imposing a MIDI-range limit. Thus moving C-flat 4 up one
semitone yields C 4 at sound 60, while zero motion preserves an unusual
spelling such as C+13 at octave 7. Interval sequences include a copied root as their
first note and preserve input order; the reverse sequence walks the supplied
intervals backward and descends.

The interval functions' argument order is `second-note-from(interval, note)`
and `second-note-down-from(interval, note)`; `intervals-to-notes(root,
intervals)` and `intervals-to-notes-reverse(root, intervals)`; and
`transpose-pitch-up(pitch, interval)` / `transpose-pitch-down(pitch,
interval)`. `pitch-from-interval(pitch, interval)` and
`pitch-from-interval-down(pitch, interval)` are aliases for the two Pitch
transposition functions.

```lykn,run
(import "music-theory" (make-pitch make-note interval-from-semitone
  intervals-to-notes format-note absolute-semitones transpose-pitch-up
  format-pitch))
(bind cb4 (get (make-note (get (make-pitch "C" -1) "value") 4) "value"))
(bind semitone (get (interval-from-semitone 1) "value"))
(bind line (get (intervals-to-notes cb4 (array semitone)) "value"))
(console:log (line:map format-note))
(console:log (line:map absolute-semitones))
(console:log (format-pitch (transpose-pitch-up cb4:pitch semitone)))
```

## Programmatic chords

`make-chord(options)` accepts a `root` Pitch, `quality`, and `number`, with
optional `octave` and `inversion`. The quality vocabulary is `Major`, `Minor`,
`Diminished`, `Augmented`, `HalfDiminished`, `Dominant`, `Suspended2`, and
`Suspended4`; number selects `Triad`, `Seventh`, `MajorSeventh`, `Ninth`,
`Eleventh`, or `Thirteenth`. The default octave is 4 and inversion is 0. Both
stored byte fields accept integers 0–255; inversion is reduced modulo the
recipe's actual tone count after validation. Each recipe uses canonical full
Interval records, including nullable step metadata.

Construction validates `options`, `root`, `quality`, `number`, `octave`, then
`inversion`, and returns `Ok(Chord)` or `Err(InvalidInput)`. The factory copies
the root and freezes the Chord, its root, interval array, and every interval.
The options object and supplied root stay caller-owned. `chord-pitch-classes`
rotates the spelled chord tones without imposing a written-register or MIDI
limit. `chord-notes` returns notes in the requested inversion and solves their
written octaves; a spelling that cannot fit the Note domain is returned as
`Err({tag: "Note", family: "Chord", cause: NoteError})`. MIDI range remains a
separate conversion boundary.

`default-chord()` creates C4 Major Triad. `with-chord-root`,
`with-chord-octave`, `with-chord-kind`, and `with-chord-inversion` validate an
existing Chord and construct a new one. They return Results and leave the
original value unchanged if replacement fails. `chord-equal?` compares
spelling, register, kind, inversion, and full interval metadata.

```lykn,run
(import "music-theory" (make-pitch make-chord chord-pitch-classes chord-notes
  format-pitch absolute-semitones with-chord-kind))
(bind root (get (make-pitch "C" 0) "value"))
(bind major (get (make-chord
  (obj :root root :quality "Major" :number "Triad" :inversion 1)) "value"))
(bind minor (get (with-chord-kind major "Minor" "Triad") "value"))
(bind major-notes (get (chord-notes major) "value"))
(console:log (chord-pitch-classes major))
(console:log (major-notes:map (fn (:object note) (format-pitch note:pitch))))
(console:log (major-notes:map absolute-semitones))
(console:log (chord-pitch-classes minor))
(console:log major:quality)
```

## Chord recognition and Notes output

`chord-from-intervals(root, steps)` recognizes the source library's 24 named
ordered patterns. Each step is checked as a byte before recognition; unknown
patterns such as `[3, 4, 3, 4]` return `UnknownIntervalPattern`. These
recognition patterns are separate from the 48 recipes accepted by
`make-chord(options)`. `chord-from-string(text)` removes commas, reads
whitespace-separated complete Pitch tokens in order, and recognizes the
intervals from the first note. It does not deduplicate repeated notes.

`identify-chords(pitches)` checks each supplied Pitch and considers roots in
the supplied order. It returns only recognized candidates, preserving the
first supplied pitch as the bass when choosing each candidate's inversion.
For example, `[E, G, C]` identifies C Major Triad in first inversion; its
ordered recipe is `[4, 3]` and its realized sounds are `[64, 67, 72]`.

`parse-chord(text)` follows the source's prefix grammar. For example,
`C# minor major seventh` is C-sharp Minor/MajorSeventh. The source's compact
forms `C7`, `Cm7`, and `Cmaj7` retain their Major/Triad defaults; a recognized
quality must precede the extension (`C minor seventh`). Slash suffixes accept
a checked byte inversion (`C/+7`) or a maximal spelled bass Pitch prefix
(`C/G trailing`). Parsing is symbolic and does not require a MIDI-representable
register.

`format-produced-notes(producer)` calls a zero-argument producer once and
formats its successful Notes as `Notes:` followed by numbered pitch lines.
`write-produced-notes(producer, sink)` formats the complete output before
calling a synchronous sink once. A production error becomes a
`Production` NotesOutput error without calling the sink; a sink error becomes
an `Output` NotesOutput error. Both retain their exact cause for the caller.
`format-notes-output-error(error, format-cause)` delegates cause display to a
caller-supplied formatter returning a primitive string directly.

`format-note-error`, `format-interval-error`, and `format-chord-error` preserve
the source Display text. Their matching `*-error-equal?` functions compare
payloads structurally, while `note-error-cause`, `interval-error-cause`, and
`chord-error-cause` expose the source cause (if present). NotesOutput exposes
formatting and cause access; it has no equality function for arbitrary causes.
Interval and Chord errors are family-qualified so equal tag names from different domains remain distinct.

```lykn,run
(import "music-theory" (parse-chord chord-notes format-produced-notes
  format-pitch absolute-semitones))
(bind chord (get (parse-chord "C# minor major seventh") "value"))
(bind notes (get (chord-notes chord) "value"))
(console:log (notes:map (fn (:object note) (format-pitch note:pitch))))
(console:log (notes:map absolute-semitones))
(console:log (get (format-produced-notes (fn () (chord-notes chord))) "value"))
```

## Rust API mapping and current ownership

The first four slices cover the Rust Pitch, Note, Interval, recognized and
programmatic Chord, Notes output, and source error surfaces:

| Rust API | Lykn surface |
|---|---|
| `Pitch::new` | `make-pitch` -> `Result<Pitch>` |
| `Pitch` equality / `is_enharmonic_to` | `pitch-equal?` / `pitch-enharmonic?` |
| `Pitch::as_u8` / `Pitch::from_u8` | `pitch-class` / checked `pitch-from-u8` |
| `Pitch::try_parse` / `FromStr` | `parse-pitch`; malformed text is `Err(InvalidPitch)` |
| `Pitch::from_regex` | `parse-pitch-prefix`; result keeps origin, suffix, UTF-16 and UTF-8 ranges |
| `Note::new` / equality | `make-note` / `note-equal?` |
| `Note::absolute_semitones` / `Display` | `absolute-semitones` / `format-note` (octave intentionally omitted) |
| `Note::midi_pitch` / `parse_midi_pitch` | `midi-pitch` / `parse-midi-pitch` |
| `note_from_spelling_and_absolute` | `note-from-spelling-and-absolute` |
| `NoteLetter` / `PitchSymbol` | `NOTE-LETTERS`, checked index/distance helpers, and `PITCH-SYMBOLS` with conversion/formatting helpers |
| `Interval` / checked construction | `make-interval` / `interval-from-semitone` |
| `Interval::is_compound` / `simple` / `invert` | `interval-compound?` / `simple-interval` / `invert-interval` |
| `Interval::between` / display | `interval-between` / `format-interval` and component formatters |
| spelled Note motion / interval sequences | `second-note-from`, `second-note-down-from`, `intervals-to-notes`, `intervals-to-notes-reverse` |
| Pitch transposition / `pitch_from_interval` | `transpose-pitch-up`, `transpose-pitch-down`, `pitch-from-interval`, `pitch-from-interval-down` |
| `Chord::new` / `Default` | `make-chord(options)` / `default-chord()` |
| chord kind and realized tones | `chord-intervals-for-kind(quality, number)`, `chord-pitch-classes(chord)`, `chord-notes(chord)` |
| immutable Chord replacement | `with-chord-root(chord, pitch)`, `with-chord-octave(chord, octave)`, `with-chord-kind(chord, quality, number)`, `with-chord-inversion(chord, inversion)` |
| Chord identity and enum display | `chord-equal?(a, b)`, `format-chord-quality(quality)`, `format-chord-number(number)` |
| ordered interval / note-list recognition | `chord-from-intervals(root, steps)`, `chord-from-string(text)` |
| candidate identification / symbolic grammar | `identify-chords(pitches)`, `parse-chord(text)`, `parse-chord-quality-prefix(text)`, `parse-chord-number-prefix(text)` |
| generic Notes formatting/output | `format-produced-notes(producer)`, `write-produced-notes(producer, sink)` |
| source errors | Note, Interval, and Chord `format-*`, `*-equal?`, and `*-cause`; NotesOutput formatting and cause access |

Error values use the explicit `Result` type exported as `Ok` and `Err`;
`InvalidInput` preserves the offending value and stable field/expected names.
The parser distinguishes malformed notation (`InvalidPitch`) from valid
out-of-MIDI sound (`MidiPitchOutOfRange`).

Interval spelling is preserved for raw values, while count-based construction
uses the canonical 0–24 table. Note motion has a spelling-preserving zero
case and uses the full count with canonical target spelling for nonzero motion;
Pitch transposition uses modulo 12. `KeySignature` and contextual Pitch helpers
remain later Arc01 owners. Raw Pitch, Note, Interval and Chord wire adapters
belong to Slice07. Chord recognition, generic Notes formatting/output and
error Display belong to Slice04. The source reference
is `music-comp-mt` 0.7.0 at `b5fc62a80ecf242abe8596e52b31655f44e3589a`;
derived source and data retain its MIT notice in [LICENSE](LICENSE).

The provisional local identity `@lykn/music-theory` 0.1.0 is not a registry
availability, ownership, publication, or host-compatibility claim. The core has
no Deno or Bitwig API dependency; a Lykn build or test does not establish that
a particular Bitwig version loads the package.
