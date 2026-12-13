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

`format-produced-notes(producer) -> Result<string>` calls a zero-argument producer once and formats its successful Notes as `Notes:` followed by numbered pitch lines. `write-produced-notes(producer, sink) -> Result<null>` uses a synchronous protocol: the producer has shape `() -> Result<Array<Note>>`, and the sink has shape `(string) -> Result<null>`. A successful sink returns `Ok(null)`; a failed sink returns `Err(cause)`. The writer formats the complete output before its one sink call. A production error becomes a `Production` NotesOutput error and skips the sink; a sink error becomes an `Output` NotesOutput error. Both retain their exact cause. For Production, the cause is the producer's original `Err` payload, which may itself be a family-wrapped Chord.Note error; for Output, it is the sink's original error payload. The writer does not freeze or copy either cause. An `Err` cause may be `null` or `undefined`. The phase-matching payload must be an own property (`error` for `Err`); an extra field for the opposite phase is ignored. Malformed Results, invalid Notes, and non-callable callbacks raise persistent `TypeError`s. Exceptions thrown by callbacks pass through unchanged.

`format-notes-output-error(error, format-cause)` validates the phase wrapper, calls the supplied formatter with its cause, and returns that formatter's primitive string directly, with no phase prefix. `notes-output-error-cause(error)` returns the retained payload. NotesOutput has no equality helper for arbitrary causes. The exact source-error calls are `format-note-error(error)`, `format-interval-error(error)`, `format-chord-error(error)`; `note-error-cause(error)`, `interval-error-cause(error)`, `chord-error-cause(error)`; and `note-error-equal?(a, b)`, `interval-error-equal?(a, b)`, `chord-error-equal?(a, b)`.

The quality API is `parse-chord-quality-prefix(text) -> Ok({tag: "ChordQualityRecognition", quality, prefix: Prefix | null})`; unknown quality returns Major with a null prefix. The number API is `parse-chord-number-prefix(text) -> Ok(Prefix)` or `Err({tag: "InvalidRegex", family: "Chord"})` when absent. A returned Prefix is frozen and exposes the Lykn members `value`, `origin`, `token`, `suffix`, `start-utf16`, `end-utf16`, `start-utf8`, and `end-utf8` (the emitted JavaScript keys are `startUtf16`, `endUtf16`, `startUtf8`, `endUtf8`). Prefix coordinates refer to that exact call's origin string. For `parse-chord-quality-prefix(" minor tail")`, the token is `min`, suffix is `or tail`, and the range is UTF-16 `[1, 4)` / UTF-8 `[3, 6)`. For `parse-chord-number-prefix("𝄞seventh")`, the token is `seventh`, suffix is empty, and the range is UTF-16 `[2, 9)` / UTF-8 `[4, 11)`. Quality search skips leading Rust-whitespace characters, trims trailing Rust whitespace for token matching, and defaults to Major with no prefix if unknown. Number matching searches the complete origin in fixed priority: Triad, MajorSeventh, Seventh, Ninth, Eleventh, Thirteenth; absence is an error. In `parse-chord`, quality and number parsing use distinct suffix origins, so their stored origins and coordinates remain separate. Both new text APIs reject unpaired UTF-16 surrogates before matching.

```lykn,run
(import "music-theory"
  (Ok Err make-pitch make-chord parse-chord identify-chords chord-notes
    format-pitch absolute-semitones format-produced-notes write-produced-notes
    format-chord-error format-notes-output-error notes-output-error-cause))
(func require :args (:boolean condition :string message) :returns :void :body
  (if (not condition) (throw (new Error message))))
(func value-of :args (:object _result :string context) :returns :any :body
  (if (or (!= _result:tag "Ok") (not (Object:hasOwn _result "value")))
    (throw (new Error (+ context " must be an Ok Result with its own value"))))
  _result:value)
(func error-of :args (:object _result :string context) :returns :any :body
  (if (or (!= _result:tag "Err") (not (Object:hasOwn _result "error")))
    (throw (new Error (+ context " must be an Err Result with its own error"))))
  _result:error)
(func same-array? :args (:array _actual :array expected) :returns :boolean :body
  (if (!= _actual:length expected:length) (return false))
  (for-of (array index value) (_actual:entries)
    (if (!= value (get expected index)) (return false)))
  true)
(bind chord (value-of (parse-chord "C# minor major seventh") "parse-chord"))
(bind notes-result (chord-notes chord))
(bind _notes (value-of notes-result "chord-notes"))
(bind spellings (_notes:map (fn (:object note) (format-pitch note:pitch))))
(require (same-array? spellings (array "C#" "E" "G#" "B#")) "spellings")
(require (same-array? (_notes:map (fn (:object note) note:octave)) (array 4 4 4 4)) "octaves")
(require (same-array? (_notes:map absolute-semitones) (array 61 64 68 72)) "sounds")
(bind text "Notes:\n  1: C#\n  2: E\n  3: G#\n  4: B#\n")
(bind formatted-result (format-produced-notes (fn () notes-result)))
(require (= (value-of formatted-result "format-produced-notes") text) "format")
(bind calls (cell 0))
(bind _output (write-produced-notes (fn () notes-result)
  (fn (:string complete-text) (swap! calls (fn (:number count) (+ count 1))) (console:log complete-text) (Ok null))))
(require (= (value-of _output "write-produced-notes") null) "sink result")
(require (= (express calls) 1) "one sink call")
(bind identified (value-of (identify-chords (array
  (value-of (make-pitch "E" 0) "make-pitch E")
  (value-of (make-pitch "G" 0) "make-pitch G")
  (value-of (make-pitch "C" 0) "make-pitch C"))) "identify-chords"))
(bind candidate (get identified 0))
(require (= candidate:quality "Major") "identified quality")
(require (= candidate:number "Triad") "identified number")
(require (= candidate:inversion 1) "identified inversion")
(require (= candidate:root:accidental 0) "identified natural root")
(require (same-array? (candidate:intervals:map (fn (:object i) i:semitone-count))
  (array 4 3)) "identified recipe")
(bind candidate-notes-result (chord-notes candidate))
(bind _identified-notes (value-of candidate-notes-result "chord-notes candidate"))
(require (same-array? (_identified-notes:map (fn (:object note) note:octave))
  (array 4 4 5)) "identified written octaves")
(require (same-array? (_identified-notes:map absolute-semitones)
  (array 64 67 72)) "identified sounds")
(bind high (value-of (make-chord (obj
  :root (value-of (make-pitch "B" 0) "make-pitch B")
  :quality "Major" :number "Triad" :octave 255)) "make-chord B255"))
(bind production-note-result (chord-notes high))
(require (= production-note-result:tag "Err") "B255 chord notes Err")
(bind original-production-error (error-of production-note-result "B255 chord-notes"))
(require (= original-production-error:tag "Note") "B255 Chord.Note wrapper")
(require (= original-production-error:family "Chord") "B255 Chord family")
(require (Object:hasOwn original-production-error "cause") "B255 own Note cause")
(bind sink-calls (cell 0))
(bind _production (write-produced-notes (fn () production-note-result)
  (fn (:string ignored) (swap! sink-calls (fn (:number count) (+ count 1))) (Ok null))))
(require (= _production:tag "Err") "write production Err")
(bind production-error (error-of _production "write-produced-notes production"))
(require (= production-error:tag "Production") "production phase")
(require (= production-error:cause original-production-error) "original cause identity")
(require (= production-error:cause:cause:pitch:letter "D") "D-sharp error spelling")
(require (= production-error:cause:cause:pitch:accidental 1) "D-sharp accidental")
(require (= production-error:cause:cause:absolute-semitones 3087) "absolute sound")
(require (= (express sink-calls) 0) "no sink after production failure")
(require (= (format-notes-output-error production-error format-chord-error)
  (format-chord-error original-production-error)) "delegated display")
(bind sink-cause (obj :tag "SinkFailure"))
(bind _output-error (write-produced-notes (fn () notes-result)
  (fn (:string ignored) (Err sink-cause))))
(require (= _output-error:tag "Err") "write output Err")
(bind output-error (error-of _output-error "write-produced-notes output"))
(require (= output-error:tag "Output") "output phase")
(require (= (notes-output-error-cause output-error) sink-cause) "output cause")
(require (not (Object:isFrozen sink-cause)) "caller-owned cause")
(require (= sink-cause:tag "SinkFailure") "unchanged cause")
(require (= (format-notes-output-error output-error
  (fn (:any cause) "sink display")) "sink display") "caller display")
```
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

The first five slices cover the Rust Pitch, Note, Interval, key-signature and
contextual-pitch, recognized and programmatic Chord, Notes output, and source
error surfaces:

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
| Scale vocabulary | `MODES`, `SCALE-TYPES`, `DIRECTIONS`, `format-mode`, `format-scale-type`, `format-direction`, `mode-diatonic?`, `scale-type-from-mode` |
| Key-signature preference | `make-key-signature`, `key-signature-for-chord`, `key-signature-equal?`, `preferred-key-spelling` |
| Contextual pitch | `pitch-from-u8-with-scale-context`, `pitch-from-u8-with-direction`, `pitch-from-interval-with-context`, `pitch-from-interval-down-with-context` |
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
Pitch transposition uses modulo 12. Raw Pitch, Note, Interval, Chord and
KeySignature wire adapters belong to Slice07. Chord recognition, generic Notes formatting/output and
error Display belong to Slice04. The source reference
is `music-comp-mt` 0.7.0 at `b5fc62a80ecf242abe8596e52b31655f44e3589a`;
derived source and data retain its MIT notice in [LICENSE](LICENSE).

## Key signatures and contextual pitch

The three frozen vocabularies are exact ordered string arrays:

- `MODES = [Ionian, Dorian, Phrygian, Lydian, Mixolydian, Aeolian, Locrian, HarmonicMinor, MelodicMinor, PentatonicMajor, PentatonicMinor, Blues, Chromatic, WholeTone]`
- `SCALE-TYPES = [Diatonic, MelodicMinor, HarmonicMinor, PentatonicMajor, PentatonicMinor, Blues, Chromatic, WholeTone, Octatonic]`
- `DIRECTIONS = [Ascending, Descending]`

Their function signatures are `format-mode(mode: Mode) -> Mode`,
`format-scale-type(type: ScaleType) -> ScaleType`,
`format-direction(direction: Direction) -> Direction`,
`mode-diatonic?(mode: Mode) -> boolean`, and
`scale-type-from-mode(mode: Mode) -> ScaleType`. Formatters validate and
return the exact vocabulary string. `mode-diatonic?` is true for the first
seven modes, and `scale-type-from-mode` maps those seven to `Diatonic` while
mapping each remaining mode to its same-named scale type.

The key API signatures are `make-key-signature(options) -> Result<KeySignature>`,
`key-signature-for-chord(root, quality) -> Result<KeySignature>`,
`key-signature-equal?(a, b) -> boolean`, and
`preferred-key-spelling(key, pitch) -> PitchSymbol`. A key signature retains
the raw tonic spelling and nullable mode. Its required `tonic` must be a valid
Pitch; an omitted or `undefined` options mode defaults to `null`, while an
explicit mode must be in `MODES`. Chord-derived keys map Minor, Diminished, and
HalfDiminished to Aeolian. Factory errors are `Err(InvalidInput)` with stable
first-error order (`options` then `tonic` then `mode`; chord `root` then
`quality`); successful keys and copied tonic pitches are frozen, and
caller-owned inputs or error values are not frozen. Equality compares raw
tonic letter, accidental, and mode. Preferred spelling returns the exact
PitchSymbol name. Relative modes resolve by their reference offsets from the
raw tonic: Dorian −2, Phrygian −4, Lydian −5, Mixolydian −7, Aeolian +3,
HarmonicMinor +3, MelodicMinor +3, PentatonicMinor +3, Blues +3, and Locrian
−11 semitones. Ionian, PentatonicMajor, Chromatic, WholeTone, and null retain
the raw tonic pair. The 14 exact major-key rows are checked before fallback;
fallback prefers sharps only for the exact raw keys C/G/D/A/E/B natural and
F-sharp/C-sharp, and flats otherwise. This preserves distinctions such as
D-sharp versus E-flat Aeolian and does not canonicalize unusual tonic spellings.

The contextual signatures are
`pitch-from-u8-with-scale-context(value, mode, direction) -> Result<Pitch>`,
`pitch-from-u8-with-direction(value, direction) -> Result<Pitch>`,
`pitch-from-interval-with-context(pitch, interval, mode, direction) -> Pitch`,
and `pitch-from-interval-down-with-context(pitch, interval, mode, direction) -> Pitch`.
The first two accept only finite integer byte values 0–255; this is distinct
from finite MIDI's 0–127 domain. The scale-context `mode` is required even
though it may explicitly be `null`; `undefined` is invalid. Only null mode uses
Direction to select the all-sharp or all-flat spelling row. Named-mode spelling
ignores Direction. In the typed motion functions, the up/down function chooses
arithmetic and Direction chooses spelling; only raw `interval.semitoneCount`
modulo 12 is used. They return a new frozen Pitch and leave both inputs
unchanged. Their explicit shape guards persist after assertion stripping and
raise `TypeError`. Factory validation order is byte then mode then direction,
or byte then direction for the convenience function. Typed queries manually
guard Pitch, raw Interval, mode, then direction; development annotations may
run first, so neither an exact TypeError message nor annotation-versus-body
precedence is promised. Context results use absolute pitch class, not a tonic
degree. For example, the ascending/descending null rows are respectively
`[C,Cs,D,Ds,E,F,Fs,G,Gs,A,As,B]` and
`[C,Db,D,Eb,E,F,Gb,G,Ab,A,Bb,B]`.

D-sharp Aeolian and E-flat Aeolian sound alike but retain different relative
major spellings. C Dorian's key preference is D-flat while its contextual
pitch at byte 1 is C-sharp. In C-sharp Ionian, a seven-pitch spelling sequence
and B-sharp/C register comparison keep written identity distinct from sound:

```lykn,run
(import
  "music-theory"
  (MODES
    SCALE-TYPES
    DIRECTIONS
    format-mode
    format-scale-type
    format-direction
    mode-diatonic?
    scale-type-from-mode
    make-pitch
    make-note
    note-equal?
    absolute-semitones
    format-note
    format-pitch
    pitch-from-symbol
    make-key-signature
    key-signature-for-chord
    key-signature-equal?
    preferred-key-spelling
    pitch-from-u8-with-scale-context
    pitch-from-u8-with-direction
    make-interval
    pitch-from-interval-with-context
    pitch-from-interval-down-with-context))

(func
  require
  :args
  (:boolean condition :string message)
  :returns
  :void
  :body
  (if (not condition) (throw (new Error message))))

(func
  value-of
  :args
  (:object _result :string context)
  :returns
  :any
  :body
  (if
    (or (!= _result:tag "Ok") (not (Object:hasOwn _result "value")))
    (throw (new Error (+ context " must be an Ok Result with its own value"))))
  _result:value)

(bind
  _modes
  (array
    "Ionian"
    "Dorian"
    "Phrygian"
    "Lydian"
    "Mixolydian"
    "Aeolian"
    "Locrian"
    "HarmonicMinor"
    "MelodicMinor"
    "PentatonicMajor"
    "PentatonicMinor"
    "Blues"
    "Chromatic"
    "WholeTone"))

(bind
  _scale-types
  (array
    "Diatonic"
    "MelodicMinor"
    "HarmonicMinor"
    "PentatonicMajor"
    "PentatonicMinor"
    "Blues"
    "Chromatic"
    "WholeTone"
    "Octatonic"))

(bind _directions (array "Ascending" "Descending"))

(require (= MODES:length 14) "Mode vocabulary length")

(require (= SCALE-TYPES:length 9) "Scale type vocabulary length")

(for-of
  (array index name)
  (_modes:entries)
  (require (= (get MODES index) name) "Exact ordered Mode vocabulary"))

(for-of
  (array index name)
  (_scale-types:entries)
  (require (= (get SCALE-TYPES index) name) "Exact ordered ScaleType vocabulary"))

(for-of
  (array index name)
  (_directions:entries)
  (require (= (get DIRECTIONS index) name) "Exact ordered Direction vocabulary"))

(require (= (format-mode "Dorian") "Dorian") "Mode formatter")

(require (= (format-scale-type "Octatonic") "Octatonic") "Scale type formatter")

(require (= (format-direction "Descending") "Descending") "Direction formatter")

(require (mode-diatonic? "Dorian") "Dorian is diatonic")

(require (= (scale-type-from-mode "Dorian") "Diatonic") "Dorian scale type")

(bind
  d-sharp-minor
  (value-of
    (make-key-signature
      (obj :tonic (value-of (make-pitch "D" 1) "D-sharp tonic") :mode "Aeolian"))
    "D-sharp Aeolian key"))

(bind
  e-flat-minor
  (value-of
    (make-key-signature
      (obj :tonic (value-of (make-pitch "E" -1) "E-flat tonic") :mode "Aeolian"))
    "E-flat Aeolian key"))

(bind f-natural (value-of (pitch-from-symbol "F") "F pitch symbol"))

(bind d-sharp-preference (preferred-key-spelling d-sharp-minor f-natural))

(bind e-flat-preference (preferred-key-spelling e-flat-minor f-natural))

(require (= d-sharp-preference "Es") "D-sharp Aeolian retains E-sharp spelling")

(require (= e-flat-preference "F") "E-flat Aeolian retains F spelling")

(bind
  c-dorian-key
  (value-of
    (make-key-signature
      (obj :tonic (value-of (make-pitch "C" 0) "C tonic") :mode "Dorian"))
    "C Dorian key"))

(bind
  c-default-key
  (value-of
    (make-key-signature
      (obj :tonic (value-of (make-pitch "C" 0) "C default tonic")))
    "C key with omitted mode"))

(bind
  c-ionian-key
  (value-of
    (make-key-signature
      (obj :tonic (value-of (make-pitch "C" 0) "C Ionian tonic") :mode "Ionian"))
    "C Ionian key"))

(require (= c-default-key:mode null) "Omitted key mode defaults to null")

(require
  (not (key-signature-equal? c-default-key c-ionian-key))
  "Raw null and Ionian key modes remain distinct")

(bind
  c-dorian-context
  (value-of
    (pitch-from-u8-with-scale-context 1 "Dorian" "Descending")
    "C Dorian PC 1"))

(require
  (= (preferred-key-spelling c-dorian-key c-dorian-context) "Db")
  "C Dorian key preference is Db")

(require (= (format-pitch c-dorian-context) "C#") "C Dorian context uses C-sharp")

(bind
  _c-sharp-ionian
  (value-of
    (make-key-signature
      (obj :tonic (value-of (make-pitch "C" 1) "C-sharp tonic") :mode "Ionian"))
    "C-sharp Ionian key"))

(bind _c-sharp-pcs (array 1 3 5 6 8 10 0))

(bind _c-sharp-symbols (array "Cs" "Ds" "Es" "Fs" "Gs" "As" "Bs"))

(bind c-sharp-formatted (array "C#" "D#" "E#" "F#" "G#" "A#" "B#"))

(for-of
  (array index pc)
  (_c-sharp-pcs:entries)
  (bind
    pc-pitch
    (value-of
      (pitch-from-u8-with-scale-context pc "Ionian" "Ascending")
      "C-sharp Ionian PC"))
  (bind key-symbol (preferred-key-spelling _c-sharp-ionian pc-pitch))
  (require
    (= key-symbol (get _c-sharp-symbols index))
    "C-sharp Ionian exact PitchSymbol names")
  (bind
    spelled-pitch
    (value-of (pitch-from-symbol key-symbol) "C-sharp Ionian spelled Pitch"))
  (require
    (= (format-pitch spelled-pitch) (get c-sharp-formatted index))
    "C-sharp Ionian written scale"))

(bind
  b-sharp4
  (value-of
    (make-note (value-of (make-pitch "B" 1) "B-sharp pitch") 4)
    "B-sharp 4"))

(bind c5 (value-of (make-note (value-of (make-pitch "C" 0) "C pitch") 5) "C 5"))

(require (= b-sharp4:pitch:letter "B") "B-sharp keeps its written letter")

(require (= b-sharp4:pitch:accidental 1) "B-sharp keeps its accidental")

(require (= b-sharp4:octave 4) "B-sharp keeps written octave 4")

(require (= c5:octave 5) "C keeps written octave 5")

(require (= (absolute-semitones b-sharp4) 72) "B-sharp 4 sounds at 72")

(require (= (absolute-semitones c5) 72) "C 5 sounds at 72")

(require
  (not (note-equal? b-sharp4 c5))
  "B-sharp 4 and C 5 remain different written notes")

(bind
  c-thirteen-ionian
  (value-of
    (make-key-signature
      (obj
        :tonic
        (value-of (make-pitch "C" 13) "C plus thirteen tonic")
        :mode
        "Ionian"))
    "C plus thirteen Ionian key"))

(bind db-pitch (value-of (pitch-from-symbol "Db") "D-flat pitch"))

(bind
  c-sharp-context
  (value-of
    (pitch-from-u8-with-scale-context 13 "Ionian" "Ascending")
    "Ionian byte 13"))

(require
  (= (preferred-key-spelling c-thirteen-ionian db-pitch) "Db")
  "C plus thirteen key fallback stays flat")

(require
  (= (format-pitch c-sharp-context) "C#")
  "Ionian context byte 13 stays sharp")

(bind
  _minor-from-chord
  (value-of
    (key-signature-for-chord
      (value-of (make-pitch "C" 1) "C-sharp chord root")
      "Minor")
    "Minor chord key signature"))

(require (= _minor-from-chord:mode "Aeolian") "Minor chord selects Aeolian")

(bind
  raw-255
  (value-of
    (make-interval
      (obj :semitoneCount 255 :quality "Major" :number "Third" :step "Half"))
    "raw 255 interval"))

(bind g (value-of (pitch-from-symbol "G") "G pitch"))

(bind g-up (pitch-from-interval-with-context g raw-255 "Dorian" "Descending"))

(bind
  g-down
  (pitch-from-interval-down-with-context g raw-255 "Dorian" "Ascending"))

(bind g-up-null (pitch-from-interval-with-context g raw-255 null "Descending"))

(bind
  g-down-null
  (pitch-from-interval-down-with-context g raw-255 null "Ascending"))

(require (= (format-pitch g-up) "Bb") "up G by raw 255, Dorian spells Bb")

(require (= (format-pitch g-down) "E") "down G by raw 255, Dorian spells E")

(require (= (format-pitch g-up-null) "Bb") "null-mode crossed up spells Bb")

(require (= (format-pitch g-down-null) "E") "null-mode crossed down spells E")

(bind
  byte-descending
  (value-of
    (pitch-from-u8-with-direction 255 "Descending")
    "null-mode descending byte 255"))

(require
  (= (format-pitch byte-descending) "Eb")
  "byte 255 is PC 3 and descends to Eb")

(require (= raw-255:semitone-count 255) "raw Interval metadata remains unchanged")

(require (= raw-255:quality "Major") "raw Interval quality remains unchanged")

(require (= raw-255:number "Third") "raw Interval number remains unchanged")

(require (= raw-255:step "Half") "raw Interval step remains unchanged")

(console:log
  "D# Aeolian and Eb Aeolian prefer:"
  d-sharp-preference
  e-flat-preference)

(console:log
  "C Dorian key/context spellings:"
  "Db"
  (format-pitch c-dorian-context))

(console:log "C# Ionian written scale:" c-sharp-formatted)

(console:log
  "B#4 and C5 written notes/sound:"
  (format-note b-sharp4)
  (format-note c5)
  (absolute-semitones b-sharp4)
  (absolute-semitones c5))

(console:log
  "C+13 key/context PC1:"
  (preferred-key-spelling c-thirteen-ionian db-pitch)
  (format-pitch c-sharp-context))

(console:log
  "Crossed-direction G motion:"
  (format-pitch g-up)
  (format-pitch g-down))
```

The provisional local identity `@lykn/music-theory` 0.1.0 is not a registry
availability, ownership, publication, or host-compatibility claim. The core has
no Deno or Bitwig API dependency; a Lykn build or test does not establish that
a particular Bitwig version loads the package.


## Scales and recognition

A Scale keeps the original tonic spelling, written octave, exact scale type, nullable Mode, direction-selected stored Interval recipe, and traversal Direction. Its cached intervals are owned frozen copies. Ascending and descending note traversal are spelled sequences; descending MelodicMinor stores the natural-minor motion. `scale-absolute-intervals` remains the ascending prefix list and omits the closing octave. Neither construction nor symbolic note realization applies the finite MIDI range.

The public scale signatures are:

| Function | Signature and result |
|---|---|
| `make-scale` | `make-scale(options: any) -> Result<Scale>` |
| `default-scale` | `default-scale() -> Scale` |
| `scale-equal?` | `scale-equal?(a: Scale, b: Scale) -> boolean` |
| `scale-pitch-classes` | `scale-pitch-classes(scale: Scale) -> array<number>`; includes the tonic closure |
| `scale-notes` | `scale-notes(scale: Scale) -> Result<array<Note>>` |
| `scale-absolute-intervals` | `scale-absolute-intervals(scale: Scale) -> array<Interval>`; ascending stored prefixes, no final12 |
| `with-scale-tonic` | `with-scale-tonic(scale: Scale, tonic: any) -> Result<Scale>` |
| `with-scale-octave` | `with-scale-octave(scale: Scale, octave: any) -> Result<Scale>` |
| `with-scale-pattern` | `with-scale-pattern(scale: Scale, scaleType: any, mode: any, direction: any) -> Result<Scale>` |

`make-scale` requires an options object with own `scaleType` and `tonic`. `octave` defaults to4, `mode` defaults to `null`, and `direction` defaults to `Ascending`; an explicitly `undefined` optional value has the same default. Only `mode` accepts explicit `null`. ScaleType, nonnull Mode, Direction, and octave are checked against their ordered vocabularies and finite integer byte domain. The first InvalidInput preserves the offending value and reports these exact field/expected pairs: `options`/`object`, `scaleType`/`ScaleType`, `tonic`/`Pitch`, `octave`/`integer 0..255`, `mode`/`Mode or null`, or `direction`/`Direction`. A well-formed but disallowed type/Mode pair returns `IncompatibleMode`. `default-scale()` is C4 Diatonic/Ionian with a nonnull Ionian mode, so it differs from the factory's nullable-mode default.

`with-scale-pattern` requires all three replacement arguments: `scaleType`, `mode`, and `direction`. It does not inherit the factory's omitted/undefined defaults; an undefined required value returns InvalidInput for that field.

All successful Scales, copied tonic Pitches, Interval records, cached Interval arrays, pitch-class arrays, absolute-prefix arrays, and successful note arrays are frozen. Caller options, tonic, mutable structural Scale values and error payloads stay caller-owned. `with-scale-*` validates the existing Scale, creates a fresh canonical cache on success, and leaves the prior value intact on failure. Typed Scale queries and error consumers raise `TypeError` for malformed shapes; exact annotation-versus-body TypeError message order is not promised.

Realized notes retain the raw tonic as the first Note, then spell every later pitch-class traversal—including the closing tonic—through KeySignature preference and checked PitchSymbol conversion. The finite major-key table covers exactly fourteen rows; other spellings use the source's bounded raw-tonic fallback, so this API does not promise theoretical letter-correct spelling for every tonic/mode. For example, Ab Aeolian4 ends on G-sharp, while raw C+13 Ionian ends on D-flat after its initial raw C with thirteen sharps spelling. Written spelling, register and signed sound remain separate, and MIDI conversion remains its own finite 0–127 check.

Recognition and query signatures are:

| Function | Signature and result |
|---|---|
| `parse-mode-prefix` | `parse-mode-prefix(text: any) -> Result<Prefix>`; preserves the captured token, origin, suffix and UTF-16/UTF-8 spans |
| `parse-scale` | `parse-scale(text: any) -> Result<Scale>`; default traversal is ascending |
| `parse-scale-in-direction` | `parse-scale-in-direction(text: any, direction: any) -> Result<Scale>` |
| `identify-scales` | `identify-scales(pitches: any) -> Result<array<[Pitch, Mode]>>` |
| `format-scale-error` | `format-scale-error(error: object) -> string` |
| `scale-error-cause` | `scale-error-cause(error: object) -> any` |
| `scale-error-equal?` | `scale-error-equal?(a: object, b: object) -> boolean` |

The parser accepts only Unicode scalar strings. Text validation reports `text`/`string` or `text`/`Unicode scalar string`; direction validation reports `direction`/`Direction`. It follows the source mode-pattern priority and Rust `White_Space` set; NEL is whitespace and BOM is not. The case-sensitive `M` and `m` short forms require source whitespace or end-of-input; short `har minor` and `mel minor` aliases use one literal ASCII space. Thus `major harmonic minor` selects Ionian with capture `maj`, and `minor blues` selects Blues. `parse-scale` trims the complete text once, reads the maximal Pitch prefix, and matches the exact remaining suffix. A missing mode is an error; there is no implicit Ionian fallback or octave syntax. Text/scalar validation precedes Direction validation. Root `InvalidPitch` becomes `InvalidRegex`; other Note errors remain `Scale.Note`; a missing Mode is `ModeFromRegex`.

`identify-scales` validates the array and every Pitch left-to-right. Invalid input reports `pitches`/`array` or `pitches[i]`/`Pitch`. It then compares pitch-class sets, visiting canonical sharp tonic pitches in C, C-sharp, D … B order and the exact Mode order, keeping only candidates whose set contains the input set, and stable-sorting by set size. It returns every matching frozen `[Pitch, Mode]` pair in a frozen array; permutations and enharmonic duplicates do not change the list. Empty input returns `Ok([])`. This is a set query, not an ordered chord or scale match.

Scale errors are passive records with own `tag` and `family: "Scale"`: `InvalidInterval` formats as `cannot determine scale intervals`; `ModeFromRegex` as `cannot determine mode`; `InvalidRegex` as `invalid scale regex`; `IncompatibleMode` includes its exact ScaleType and Mode; and `Note` retains the exact nested NoteError and delegates its display and equality. `scale-error-cause` returns that exact nested cause for `Note`, otherwise `null`. A valid `IncompatibleMode` diagnostic may describe a pair that would be accepted by the factory. Unknown tags, wrong families, missing or malformed fields, and malformed nested NoteErrors throw `TypeError`; the caller's object is not frozen.

Rust `Scale::new` and `Default` map to `make-scale` and `default-scale`; read-only fields (`tonic`, `octave`, `scale_type`, `mode`, `intervals`, and `direction`) map to Scale fields; immutable tonic/octave/pattern replacement maps to `with-scale-tonic`, `with-scale-octave`, and `with-scale-pattern`. `Mode::from_regex` maps to `parse-mode-prefix`; `Scale::from_regex` and `Scale::from_regex_in_direction` map to `parse-scale` and `parse-scale-in-direction`; `Scale::identify` maps to `identify-scales`. Source Display/error helpers map to `format-scale-error`, `scale-error-cause`, and `scale-error-equal?`. Slice07 owns raw Scale wire/serde adapters; this API makes no serialization or host-compatibility claim.

The complete public consumer below is also [examples/scale-realization.lykn](examples/scale-realization.lykn). It parses C-sharp Ionian, realizes written register and sound separately, shows raw C+13 spelling and key-preference differences, and carries a C255 terminal spelling failure through the Notes producer without calling the sink.

```lykn,run
(import
  "music-theory"
  (make-pitch
    make-note
    make-scale
    scale-pitch-classes
    scale-notes
    scale-absolute-intervals
    with-scale-pattern
    parse-scale
    parse-scale-in-direction
    identify-scales
    make-key-signature
    key-signature-for-chord
    preferred-key-spelling
    pitch-from-u8-with-scale-context
    pitch-from-symbol
    format-pitch
    format-note
    absolute-semitones
    pitch-class
    note-equal?
    format-scale-error
    scale-error-cause
    format-produced-notes
    write-produced-notes
    Ok))

(func
  require
  :args
  (:boolean condition :string message)
  :returns
  :void
  :body
  (if (not condition) (throw (new Error message))))

(func
  value-of
  :args
  (:object result :string context)
  :returns
  :any
  :body
  (if
    (or (!= result:tag "Ok") (not (Object:hasOwn result "value")))
    (throw (new Error (+ context " expected Ok with own value"))))
  result:value)

(func
  error-of
  :args
  (:object result :string context)
  :returns
  :any
  :body
  (if
    (or (!= result:tag "Err") (not (Object:hasOwn result "error")))
    (throw (new Error (+ context " expected Err with own error"))))
  result:error)

(func
  note-record
  :args
  (:object note)
  :returns
  :array
  :body
  (bind written-pitch note:pitch)
  (array
    written-pitch:letter
    written-pitch:accidental
    note:octave
    (absolute-semitones note)
    (pitch-class written-pitch)))

(func
  same-array?
  :args
  (:array _left :array right)
  :returns
  :boolean
  :body
  (if (!= _left:length right:length) (return false))
  (bind matches (cell true))
  (for-of
    (array index value)
    (_left:entries)
    (if (!= value (get right index)) (reset! matches false)))
  (express matches))

(bind
  c-sharp-ionian
  (value-of (parse-scale "C# Ionian") "parsed C-sharp Ionian scale"))

(bind c-sharp-pcs (scale-pitch-classes c-sharp-ionian))

(bind _expected-pcs (array 1 3 5 6 8 10 0 1))

(require (= c-sharp-pcs:length _expected-pcs:length) "C-sharp pitch-class length")

(bind
  _c-sharp-key
  (value-of
    (make-key-signature
      (obj
        :tonic
        (value-of (make-pitch "C" 1) "C-sharp key tonic")
        :mode
        "Ionian"))
    "C-sharp Ionian key"))

(bind _expected-symbols (array "Cs" "Ds" "Es" "Fs" "Gs" "As" "Bs"))

(bind _expected-spellings (array "C#" "D#" "E#" "F#" "G#" "A#" "B#"))

(bind written-symbols (cell (array)))

(bind written-scale (cell (array)))

(for-of
  (array index pc)
  (c-sharp-pcs:entries)
  (require (= pc (get _expected-pcs index)) "C-sharp exact pitch classes")
  (if
    (< index 7)
    (do
      (bind
        contextual
        (value-of
          (pitch-from-u8-with-scale-context pc "Ionian" "Descending")
          "C-sharp contextual pitch"))
      (bind symbol (preferred-key-spelling _c-sharp-key contextual))
      (bind spelled (value-of (pitch-from-symbol symbol) "key-spelled Pitch"))
      (swap! written-symbols (fn (:array values) (conj values symbol)))
      (swap!
        written-scale
        (fn (:array values) (conj values (format-pitch spelled))))
      (require (= symbol (get _expected-symbols index)) "C-sharp key symbol")
      (require
        (= (format-pitch spelled) (get _expected-spellings index))
        "C-sharp written name"))))

(bind
  _c-sharp-notes
  (value-of (scale-notes c-sharp-ionian) "C-sharp scale notes"))

(bind
  c-sharp-note-spellings
  (_c-sharp-notes:map
    (fn (:object note) (bind pitch note:pitch) (format-pitch pitch))))

(require
  (same-array?
    c-sharp-note-spellings
    (array "C#" "D#" "E#" "F#" "G#" "A#" "B#" "C#"))
  "C-sharp realization includes written octave closure")

(bind
  _expected-c-sharp-notes
  (array
    (array "C" 1 4 61 1)
    (array "D" 1 4 63 3)
    (array "E" 1 4 65 5)
    (array "F" 1 4 66 6)
    (array "G" 1 4 68 8)
    (array "A" 1 4 70 10)
    (array "B" 1 4 72 0)
    (array "C" 1 5 73 1)))

(bind c-sharp-records (_c-sharp-notes:map note-record))

(require
  (= c-sharp-records:length _expected-c-sharp-notes:length)
  "C-sharp written note count")

(for-of
  (array index expected)
  (_expected-c-sharp-notes:entries)
  (bind actual-row (get c-sharp-records index))
  (require (= actual-row:length expected:length) "C-sharp note row length")
  (for-of
    (array column expected-value)
    (expected:entries)
    (require
      (= (get (get c-sharp-records index) column) expected-value)
      "C-sharp complete written/sound/PC row")))

(bind
  b-sharp4
  (value-of (make-note (value-of (make-pitch "B" 1) "B-sharp") 4) "B-sharp 4"))

(bind c5 (value-of (make-note (value-of (make-pitch "C" 0) "C-natural") 5) "C 5"))

(require (= (absolute-semitones b-sharp4) 72) "B-sharp 4 signed sound")

(require (= (absolute-semitones c5) 72) "C 5 signed sound")

(require
  (not (note-equal? b-sharp4 c5))
  "Equal sound does not erase written identity")

(require (= b-sharp4:octave 4) "B-sharp written octave")

(require (= c5:octave 5) "C written octave")

(bind
  _minor-derived-key
  (value-of
    (key-signature-for-chord
      (value-of (make-pitch "C" 0) "Minor-chord root")
      "Minor")
    "Minor-chord key signature"))

(require (= _minor-derived-key:mode "Aeolian") "Minor chord selects Aeolian")

(bind
  raw-thirteen
  (value-of
    (make-scale
      (obj
        :scale-type
        "Diatonic"
        :tonic
        (value-of (make-pitch "C" 13) "raw C plus thirteen tonic")
        :octave
        4
        :mode
        "Ionian"))
    "raw C plus thirteen scale"))

(bind
  _raw-thirteen-notes
  (value-of (scale-notes raw-thirteen) "raw C plus thirteen notes"))

(bind
  _expected-raw-thirteen
  (array
    (array "C" 13 4 73 1)
    (array "E" -1 5 75 3)
    (array "F" 0 5 77 5)
    (array "G" -1 5 78 6)
    (array "A" -1 5 80 8)
    (array "B" -1 5 82 10)
    (array "C" 0 6 84 0)
    (array "D" -1 6 85 1)))

(bind raw-thirteen-records (_raw-thirteen-notes:map note-record))

(require
  (= raw-thirteen-records:length _expected-raw-thirteen:length)
  "raw tonic full vector length")

(for-of
  (array index expected)
  (_expected-raw-thirteen:entries)
  (for-of
    (array column expected-value)
    (expected:entries)
    (require
      (= (get (get raw-thirteen-records index) column) expected-value)
      "raw tonic full written/register/sound/PC vector")))

(bind
  raw-key
  (value-of
    (make-key-signature
      (obj :tonic (value-of (make-pitch "C" 13) "raw key tonic") :mode "Ionian"))
    "raw C plus thirteen key"))

(bind db (value-of (pitch-from-symbol "Db") "D-flat preferred spelling"))

(require
  (= (preferred-key-spelling raw-key db) "Db")
  "raw key preferred spelling stays flat")

(bind
  contextual-thirteen
  (value-of
    (pitch-from-u8-with-scale-context 13 "Ionian" "Ascending")
    "contextual byte thirteen"))

(require
  (= (format-pitch contextual-thirteen) "C#")
  "contextual byte uses C-sharp")

(bind parsed (value-of (parse-scale "C melodic minor") "parse melodic minor"))

(bind
  descending
  (value-of
    (parse-scale-in-direction "C melodic minor" "Descending")
    "parse descending melodic minor"))

(bind
  _descending-notes
  (value-of (scale-notes descending) "descending melodic-minor notes"))

(bind descending-sounds (_descending-notes:map absolute-semitones))

(require
  (same-array? descending-sounds (array 60 58 56 55 53 51 50 48))
  "descending traversal uses natural-minor motion")

(bind _stored-prefixes (scale-absolute-intervals descending))

(require
  (same-array?
    (_stored-prefixes:map (fn (:object interval) interval:semitone-count))
    (array 0 2 3 5 7 8 10))
  "stored absolute intervals remain ascending prefixes")

(bind
  _replaced
  (value-of
    (with-scale-pattern parsed "MelodicMinor" "MelodicMinor" "Descending")
    "successful immutable pattern replacement"))

(require (= parsed:direction "Ascending") "original Scale remains unchanged")

(require
  (= _replaced:direction "Descending")
  "replacement has requested direction")

(bind
  failed-replacement
  (with-scale-pattern parsed "Diatonic" "Blues" "Ascending"))

(bind
  _failed-replacement-error
  (error-of failed-replacement "failed pattern replacement"))

(require
  (= _failed-replacement-error:tag "IncompatibleMode")
  "failed replacement reports incompatibility")

(require
  (= parsed:mode "MelodicMinor")
  "failed replacement leaves original intact")

(bind
  c-major
  (value-of
    (make-scale
      (obj
        :scale-type
        "Diatonic"
        :tonic
        (value-of (make-pitch "C" 0) "C-major tonic")
        :octave
        4
        :mode
        "Ionian"))
    "C-major scale"))

(bind _c-major-pcs (scale-pitch-classes c-major))

(bind c-major-pitches (cell (array)))

(for-of
  (array ignored pc)
  (_c-major-pcs:entries)
  (bind
    pitch
    (value-of
      (pitch-from-u8-with-scale-context pc "Ionian" "Ascending")
      "C-major pitch"))
  (swap! c-major-pitches (fn (:array values) (conj values pitch))))

(bind
  _identified
  (value-of
    (identify-scales (express c-major-pitches))
    "identify C major pitches"))

(bind
  expected-nineteen
  (array
    (array "C" 0 "Ionian")
    (array "D" 0 "Dorian")
    (array "E" 0 "Phrygian")
    (array "F" 0 "Lydian")
    (array "G" 0 "Mixolydian")
    (array "A" 0 "Aeolian")
    (array "B" 0 "Locrian")
    (array "C" 0 "Chromatic")
    (array "C" 1 "Chromatic")
    (array "D" 0 "Chromatic")
    (array "D" 1 "Chromatic")
    (array "E" 0 "Chromatic")
    (array "F" 0 "Chromatic")
    (array "F" 1 "Chromatic")
    (array "G" 0 "Chromatic")
    (array "G" 1 "Chromatic")
    (array "A" 0 "Chromatic")
    (array "A" 1 "Chromatic")
    (array "B" 0 "Chromatic")))

(require
  (= _identified:length expected-nineteen:length)
  "C-major identify result has exact ordered population")

(for-of
  (array index expected)
  (expected-nineteen:entries)
  (bind pair (get _identified index))
  (bind tonic (get pair 0))
  (require (= tonic:letter (get expected 0)) "identify tonic letter")
  (require (= tonic:accidental (get expected 1)) "identify tonic accidental")
  (require (= (get pair 1) (get expected 2)) "identify mode"))

(bind
  c255
  (value-of
    (make-scale
      (obj
        :scale-type
        "Diatonic"
        :tonic
        (value-of (make-pitch "C" 0) "C255 tonic")
        :octave
        255
        :mode
        "Ionian"))
    "C255 Scale"))

(bind c255-result (scale-notes c255))

(bind c255-error (error-of c255-result "C255 scale notes"))

(require (= c255-error:tag "Note") "C255 retains Scale.Note")

(require (= c255-error:family "Scale") "C255 error family")

(require (Object:hasOwn c255-error "cause") "Scale.Note owns exact NoteError")

(bind c255-cause (scale-error-cause c255-error))

(require
  (= c255-cause c255-error:cause)
  "Scale cause accessor preserves own field identity")

(require (= c255-cause:tag "UnrepresentableNote") "C255 retains Note error")

(require (Object:hasOwn c255-cause "pitch") "NoteError owns its Pitch")

(require
  (Object:hasOwn c255-cause "absoluteSemitones")
  "NoteError owns its signed target")

(bind _c255-cause-pitch c255-cause:pitch)

(require (= _c255-cause-pitch:letter "C") "C255 exact failed spelling")

(require (= c255-cause:absolute-semitones 3084) "C255 exact failed sound")

(require
  (=
    (format-scale-error c255-error)
    "pitch C cannot represent absolute semitone 3084 in a written octave")
  "Scale error formatting is exact")

(bind formatted-failure (format-produced-notes (fn () c255-result)))

(bind forwarded-error (error-of formatted-failure "format-produced-notes"))

(require
  (= forwarded-error c255-error)
  "formatting preserves the original Scale error")

(bind sink-calls (cell 0))

(bind
  production
  (write-produced-notes
    (fn () c255-result)
    (fn
      (:string text)
      (swap! sink-calls (fn (:number count) (+ count 1)))
      (Ok null))))

(bind _production-error (error-of production "write-produced-notes"))

(require (= _production-error:tag "Production") "C255 fails in producer phase")

(require (= _production-error:family "NotesOutput") "Production error family")

(require (Object:hasOwn _production-error "cause") "Production owns Scale cause")

(bind production-cause _production-error:cause)

(require
  (= production-cause c255-error)
  "Production retains exact Scale error identity")

(bind _production-scale-cause (scale-error-cause production-cause))

(require
  (= _production-scale-cause c255-cause)
  "Production retains exact NoteError identity")

(require
  (Object:hasOwn _production-scale-cause "pitch")
  "Production NoteError owns Pitch")

(require
  (Object:hasOwn _production-scale-cause "absoluteSemitones")
  "Production NoteError owns target")

(bind _production-note-cause-pitch _production-scale-cause:pitch)

(require
  (= _production-scale-cause:tag "UnrepresentableNote")
  "Production retains exact Note cause")

(require
  (= _production-note-cause-pitch:letter "C")
  "Production retains C spelling")

(require
  (= _production-scale-cause:absolute-semitones 3084)
  "Production retains C3084")

(require (= (express sink-calls) 0) "failed producer never calls sink")

(console:log "C# Ionian pitch classes:" c-sharp-pcs)

(console:log "C# Ionian key symbols:" (express written-symbols))

(console:log "C# Ionian written names:" (express written-scale))

(console:log "C# Ionian realized note spellings:" c-sharp-note-spellings)

(console:log "C# scale register/sound/PC rows:" c-sharp-records)

(console:log
  "B#4 and C5 sounds:"
  (absolute-semitones b-sharp4)
  (absolute-semitones c5))

(console:log "raw C+13 terminal vector:" raw-thirteen-records)

(console:log
  "C+13 preferred/contextual byte 13:"
  (preferred-key-spelling raw-key db)
  (format-pitch contextual-thirteen))

(console:log
  "descending melodic-minor sounds/prefixes:"
  descending-sounds
  (scale-absolute-intervals descending))

(console:log "ordered C-major identify pairs:" expected-nineteen)

(console:log "C255 error:" (format-scale-error c255-error))
```
