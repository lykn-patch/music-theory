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
Pitch transposition uses modulo 12. The six core-record codec pairs and shared
ten-kind vocabulary codec are documented under Core wire formats below. Chord
recognition, generic Notes formatting/output and error Display belong to Slice04. The source reference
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

Rust `Scale::new` and `Default` map to `make-scale` and `default-scale`; read-only fields (`tonic`, `octave`, `scale_type`, `mode`, `intervals`, and `direction`) map to Scale fields; immutable tonic/octave/pattern replacement maps to `with-scale-tonic`, `with-scale-octave`, and `with-scale-pattern`. `Mode::from_regex` maps to `parse-mode-prefix`; `Scale::from_regex` and `Scale::from_regex_in_direction` map to `parse-scale` and `parse-scale-in-direction`; `Scale::identify` maps to `identify-scales`. Source Display/error helpers map to `format-scale-error`, `scale-error-cause`, and `scale-error-equal?`. The Rust `Scale` serialization boundary maps to `encode-scale` and `decode-scale`; the shared enum boundary maps to `encode-core-vocabulary` and `decode-core-vocabulary`. These mappings do not establish host compatibility.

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


## Core wire formats

The core wire functions encode checked library records as compact JSON and decode JSON into newly copied, frozen records. They preserve symbolic spelling and cached musical structure; they do not normalize a malformed cache into a valid model. Each decoder returns an Ok value or a frozen Err payload. Each encoder accepts a valid model value and throws TypeError when its value fails that model's public shape check.

### Public functions

The six model pairs are:

| Function | Signature and result |
| --- | --- |
| encode-pitch | (:object pitch) to :string |
| decode-pitch | (:any text) to Result<Pitch> |
| encode-note | (:object note) to :string |
| decode-note | (:any text) to Result<Note> |
| encode-interval | (:object interval) to :string |
| decode-interval | (:any text) to Result<Interval> |
| encode-chord | (:object chord) to :string |
| decode-chord | (:any text) to Result<Chord> |
| encode-key-signature | (:object key-signature) to :string |
| decode-key-signature | (:any text) to Result<KeySignature> |
| encode-scale | (:object scale) to :string |
| decode-scale | (:any text) to Result<Scale> |
| encode-core-vocabulary | (:string kind, :string value) to :string |
| decode-core-vocabulary | (:any kind, :any text) to Result<string> |

A decoder accepts either an object map or an ordered sequence. Sequence forms must contain every field slot, including nullable slots. The object keys and order emitted by encoders are fixed:

| Model | JSON fields in sequence order | Map policy |
| --- | --- | --- |
| Pitch | letter, accidental | Unknown fields are ignored. |
| Note | pitch, octave | Unknown fields are ignored. |
| Interval | semitone_count, quality, number, step | A missing map step becomes null; other unknown fields are ignored. |
| Chord | root, octave, intervals, quality, number, inversion | Unknown fields are rejected. |
| KeySignature | tonic, mode | A missing map mode becomes null; other unknown fields are ignored. |
| Scale | tonic, octave, scale_type, mode, intervals, direction | Every field, including mode, is required; unknown fields are rejected. |

A present sequence still needs all slots: Interval includes its step slot, KeySignature includes its mode slot, and Scale includes its mode slot even when that value is null. Null is allowed only where the model allows it. Every recognized map field may occur once; a second occurrence is invalid even if its key uses a JSON escape that decodes to the same name. Passive unknown fields are skipped without interpreting their values as model data.

Pitch accidental is an integer from -128 through 127. Note and Scale octave, Interval semitone_count, and Chord inversion are integers from 0 through 255. A known integer must use an integer JSON number token: decimal and exponent spellings such as 1.0 and 1e0, and negative zero, are rejected. Chord intervals and Scale intervals are validated as complete caches against their quality, number, pattern, mode, and direction. The decoder rejects a supplied cache or inversion that does not match the encoded model; it does not silently replace or normalize those values.

The ten kind names for the shared vocabulary pair are NoteLetter (7 values), PitchSymbol (21), IntervalQuality (5), IntervalNumber (15), IntervalStep (3), ChordQuality (8), ChordNumber (6), Mode (14), ScaleType (9), and Direction (2). A unit value may be written as its JSON string or as a one-entry object whose value is null, such as "Dorian" or {"Dorian":null}. Encoders emit the string form. Unknown values are invalid.

### Error channels and ownership

For the six model decoders, a non-string input or an unpaired surrogate in the raw input string returns InvalidInput with field text and the original value. Once the raw text is a Unicode scalar string, malformed JSON and invalid model content return InvalidWire with the exact requested model target, such as Pitch or Scale. InvalidWire has no parser cause or partial value. The vocabulary decoder checks the exact kind first; an unknown kind returns InvalidInput with field kind and expected CoreVocabulary even if the text is also invalid. For a known kind, wrong text type or raw unpaired surrogate is InvalidInput; malformed JSON or an unknown variant is InvalidWire targeted to that kind.

A JSON escape such as the ASCII characters backslash-u-d-8-0-0 is valid raw text. If it decodes to an unpaired surrogate in an ignored unknown value, that value remains opaque. If it is used as a consumed model key or enum string, decoding fails with InvalidWire. Unknown numbers likewise remain uninterpreted, so an ignored 1e99999 does not become a model number. Ignored nested values are traversed iteratively and have no fixed 128-level limit; malformed syntax, including a bad escape in an ignored value, still invalidates the document.

Successful decoders create detached copies and freeze the returned model, nested records, and arrays. Encoders validate mutable inputs but do not freeze or alter the caller's records. They emit the six models as JSON objects in the field order above, with nested pitch and interval objects using their own fixed field orders. Pitch and Note spellings, written octave, and signed sound remain separate library concepts; wire conversion does not impose MIDI limits.

### Stable keys and Rust serde migration

Each of the six `encode-*` functions returns a compact canonical JSON string. Use that string directly as a `Map` or `Set` key when you need structural identity across a freshly decoded equal record; re-encoding the decoded copy yields the same key. This keeps written spelling and octave, raw Interval metadata, Chord inversion, KeySignature mode, and Scale mode and direction distinct even when their sound or pitch-class content agrees. For example, B-sharp 4 and C 5 both sound MIDI 72, but their encoded Notes remain different keys.

Keep runtime enum values, wire text, and Display separate. A runtime `IntervalQuality` value is `Major`; `encode-core-vocabulary` encodes it as the JSON text `"Major"`; `format-interval-quality` displays it as `M`. Use the runtime primitive enum value directly as a native `Map` or `Set` key; its quoted JSON encoding is the wire representation. Decode the JSON wire spelling, not the display abbreviation. For Rust callers, these six record pairs and the shared ten-kind vocabulary pair are the Lykn-side Serialize/Deserialize boundary; use the codecs rather than generic object serialization. The core records accept the documented map and sequence forms, and the vocabulary decoder accepts its documented string and singleton-unit-object forms.

Rust's trait surface is not uniform: `Pitch`, `Note`, and `Interval` derive `Eq` and `Hash`; `Chord`, `KeySignature`, and `Scale` implement `PartialEq` without `Hash`; `PitchSymbol` has `Eq` but no `Hash`. Canonical encoded strings provide a stable structural key in Lykn without implying that every Rust type is hashable or that Rust hash bytes are serialized.

### Runnable example

This complete example uses only the public music-theory import. It checks each Result tag and own payload before reading it, round-trips all six model types, samples all ten vocabularies, and distinguishes raw-input errors from target-qualified wire errors. It also follows an eight-note C-sharp realization, identifies C major in first inversion, looks up spellings through a freshly decoded key, and traces the C255 producer error without calling the output sink.

```lykn,run
(import
  "music-theory"
  (Ok
    make-pitch
    make-note
    make-interval
    make-chord
    make-key-signature
    make-scale
    parse-scale
    scale-pitch-classes
    scale-notes
    format-pitch
    format-note
    absolute-semitones
    pitch-class
    note-equal?
    preferred-key-spelling
    key-signature-equal?
    pitch-from-symbol
    identify-chords
    chord-notes
    parse-chord
    format-produced-notes
    write-produced-notes
    format-scale-error
    scale-error-cause
    encode-pitch
    decode-pitch
    encode-note
    decode-note
    encode-interval
    decode-interval
    encode-chord
    decode-chord
    encode-key-signature
    decode-key-signature
    encode-scale
    decode-scale
    encode-core-vocabulary
    decode-core-vocabulary))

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
  (:object result :string label)
  :returns
  :any
  :body
  (if
    (or
      (not (Object:hasOwn result "tag"))
      (!= result:tag "Ok")
      (not (Object:hasOwn result "value")))
    (throw (new Error (+ label " must be Ok with its own value"))))
  result:value)

(func
  wire-error-of
  :args
  (:object result :string target)
  :returns
  :object
  :body
  (if
    (or
      (not (Object:hasOwn result "tag"))
      (!= result:tag "Err")
      (not (Object:hasOwn result "error"))
      (not (Object:hasOwn result:error "tag"))
      (not (Object:hasOwn result:error "target"))
      (!= result:error:tag "InvalidWire")
      (!= result:error:target target)
      (not (Object:isFrozen result:error)))
    (throw (new Error (+ "expected frozen InvalidWire for " target))))
  result:error)

(func
  input-error-of
  :args
  (:object result :string field :string expected)
  :returns
  :object
  :body
  (if
    (or
      (not (Object:hasOwn result "tag"))
      (!= result:tag "Err")
      (not (Object:hasOwn result "error"))
      (not (Object:hasOwn result:error "tag"))
      (not (Object:hasOwn result:error "field"))
      (not (Object:hasOwn result:error "value"))
      (not (Object:hasOwn result:error "expected"))
      (!= result:error:tag "InvalidInput")
      (!= result:error:field field)
      (!= result:error:expected expected)
      (not (Object:isFrozen result:error)))
    (throw (new Error (+ "expected frozen InvalidInput for " field))))
  result:error)

(bind pitch (value-of (make-pitch "C" 0) "C pitch"))

(bind note (value-of (make-note pitch 4) "C4 note"))

(bind
  interval
  (value-of
    (make-interval
      (obj :semitone-count 5 :quality "Augmented" :number "Fourth" :step "Half"))
    "raw augmented fourth"))

(bind
  chord
  (value-of
    (make-chord (obj :root pitch :quality "Major" :number "Triad"))
    "C major chord"))

(bind
  key-signature
  (value-of (make-key-signature (obj :tonic pitch)) "C key with omitted mode"))

(bind
  scale
  (value-of
    (make-scale
      (obj
        :tonic
        pitch
        :octave
        4
        :scale-type
        "Diatonic"
        :mode
        "Ionian"
        :direction
        "Ascending"))
    "C Ionian scale"))

(bind pitch-json (encode-pitch pitch))

(bind note-json (encode-note note))

(bind interval-json (encode-interval interval))

(bind chord-json (encode-chord chord))

(bind key-json (encode-key-signature key-signature))

(bind scale-json (encode-scale scale))

(require
  (= pitch-json "{\"letter\":\"C\",\"accidental\":0}")
  "Pitch emits its fixed field order")

(require
  (=
    (encode-pitch (value-of (decode-pitch pitch-json) "decoded Pitch"))
    pitch-json)
  "Pitch round trip")

(require
  (= (encode-note (value-of (decode-note note-json) "decoded Note")) note-json)
  "Note round trip")

(require
  (=
    (encode-interval
      (value-of (decode-interval interval-json) "decoded Interval"))
    interval-json)
  "Interval round trip")

(require
  (=
    (encode-chord (value-of (decode-chord chord-json) "decoded Chord"))
    chord-json)
  "Chord round trip")

(require
  (=
    (encode-key-signature
      (value-of (decode-key-signature key-json) "decoded KeySignature"))
    key-json)
  "KeySignature round trip")

(require
  (=
    (encode-scale (value-of (decode-scale scale-json) "decoded Scale"))
    scale-json)
  "Scale round trip")

(require (= key-signature:mode null) "KeySignature map mode defaults to null")

(bind
  _vocabularies
  (array
    (array "NoteLetter" "C")
    (array "PitchSymbol" "Bs")
    (array "IntervalQuality" "Augmented")
    (array "IntervalNumber" "Fourteenth")
    (array "IntervalStep" "Tritone")
    (array "ChordQuality" "Suspended4")
    (array "ChordNumber" "Thirteenth")
    (array "Mode" "Dorian")
    (array "ScaleType" "Octatonic")
    (array "Direction" "Descending")))

(for-of
  pair
  _vocabularies
  (bind kind (get pair 0))
  (bind value (get pair 1))
  (bind wire (encode-core-vocabulary kind value))
  (require
    (= (value-of (decode-core-vocabulary kind wire) "decoded vocabulary") value)
    "core vocabulary wire round trip"))

(bind
  malformed
  (wire-error-of (decode-pitch "{\"letter\":\"C\",\"accidental\":1e0}") "Pitch"))

(require
  (= malformed:target "Pitch")
  "well-formed text with a non-integer token is InvalidWire")

(bind wrong-type (input-error-of (decode-pitch 12) "text" "string"))

(require (= wrong-type:value 12) "wrong text primitive is InvalidInput")

(bind
  _bad-kind
  (input-error-of
    (decode-core-vocabulary "Unknown" "not JSON")
    "kind"
    "CoreVocabulary"))

(require (= _bad-kind:value "Unknown") "vocabulary kind is checked before text")

(console:log "Pitch:" pitch-json)

(console:log "Note:" note-json)

(console:log "Interval:" interval-json)

(console:log "Chord:" chord-json)

(console:log "KeySignature:" key-json)

(console:log "Scale:" scale-json)

(console:log "Ten vocabulary wire forms round-tripped:")

(for-of
  pair
  _vocabularies
  (console:log (get pair 0) (encode-core-vocabulary (get pair 0) (get pair 1))))

(console:log "InvalidWire Pitch:" malformed)

(console:log "InvalidInput text:" wrong-type)

(func
  error-of
  :args
  (:object result)
  :returns
  :object
  :body
  (if
    (or
      (not (Object:hasOwn result "tag"))
      (!= result:tag "Err")
      (not (Object:hasOwn result "error")))
    (throw (new Error "expected Err with own error")))
  result:error)

(func
  append-wire-field
  :args
  (:string _source :string key :any value)
  :returns
  :string
  :body
  (template
    (_source:substring 0 (- _source:length 1))
    ",\""
    key
    "\":"
    (JSON:stringify value)
    "}"))

(func
  replace-wire-pattern
  :args
  (:string _source :any matcher :string replacement)
  :returns
  :string
  :body
  (_source:replace matcher replacement))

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

(bind c-sharp-scale (value-of (parse-scale "C# Ionian") "parsed C-sharp Ionian"))

(bind
  _c-sharp-notes
  (value-of (scale-notes c-sharp-scale) "C-sharp realized notes"))

(require
  (same-array? (scale-pitch-classes c-sharp-scale) (array 1 3 5 6 8 10 0 1))
  "C-sharp Ionian pitch classes include the octave closure")

(bind
  c-sharp-expected
  (array
    (array "C#" 4 61 1)
    (array "D#" 4 63 3)
    (array "E#" 4 65 5)
    (array "F#" 4 66 6)
    (array "G#" 4 68 8)
    (array "A#" 4 70 10)
    (array "B#" 4 72 0)
    (array "C#" 5 73 1)))

(require (= _c-sharp-notes:length c-sharp-expected:length) "C-sharp note count")

(for-of
  (array index actual)
  (_c-sharp-notes:entries)
  (bind expected (get c-sharp-expected index))
  (bind written-pitch actual:pitch)
  (require
    (= (format-pitch written-pitch) (get expected 0))
    "C-sharp written spelling")
  (require (= actual:octave (get expected 1)) "C-sharp written octave")
  (require
    (= (absolute-semitones actual) (get expected 2))
    "C-sharp signed sound")
  (require (= (pitch-class written-pitch) (get expected 3)) "C-sharp pitch class"))

(bind
  pitch-symbol-wire
  (value-of
    (decode-core-vocabulary "PitchSymbol" "{\"Bs\":null}")
    "PitchSymbol variant"))

(require (= pitch-symbol-wire "Bs") "PitchSymbol singleton value")

(bind
  b-sharp-pitch
  (value-of (pitch-from-symbol pitch-symbol-wire) "decoded B-sharp symbol"))

(require
  (= (format-pitch b-sharp-pitch) "B#")
  "PitchSymbol maps through checked Pitch factory")

(bind b-sharp4 (value-of (make-note b-sharp-pitch 4) "B-sharp 4"))

(bind c5-pitch (value-of (make-pitch "C" 0) "C pitch"))

(bind c5 (value-of (make-note c5-pitch 5) "C 5"))

(require (= (absolute-semitones b-sharp4) 72) "B-sharp 4 sound")

(require (= (absolute-semitones c5) 72) "C 5 sound")

(require
  (not (note-equal? b-sharp4 c5))
  "Enharmonic notes remain written-distinct")

(require
  (!= (encode-note b-sharp4) (encode-note c5))
  "Enharmonic Note encodings remain distinct")

(bind e-pitch (value-of (make-pitch "E" 0) "E pitch"))

(bind g-pitch (value-of (make-pitch "G" 0) "G pitch"))

(bind c-pitch (value-of (make-pitch "C" 0) "C pitch"))

(bind
  identified
  (value-of
    (identify-chords (array e-pitch g-pitch c-pitch))
    "first-inversion recognition"))

(require (= identified:length 1) "E G C identifies one ordered chord")

(bind first-inversion (get identified 0))

(require (= first-inversion:root:letter "C") "recognized root is C")

(require (= first-inversion:quality "Major") "recognized quality is Major")

(require (= first-inversion:number "Triad") "recognized number is Triad")

(require (= first-inversion:inversion 1) "E is the first-inversion bass")

(require
  (same-array?
    (first-inversion:intervals:map
      (fn (:object chord-interval) chord-interval:semitone-count))
    (array 4 3))
  "C-major recipe retains ordered intervals 4 and 3")

(bind
  first-inversion-notes
  (value-of (chord-notes first-inversion) "first-inversion notes"))

(bind
  _first-inversion-expected
  (array (array "E" 4 64) (array "G" 4 67) (array "C" 5 72)))

(require (= first-inversion-notes:length 3) "first-inversion note count")

(for-of
  (array index actual)
  (first-inversion-notes:entries)
  (bind expected (get _first-inversion-expected index))
  (bind written-pitch actual:pitch)
  (require
    (= (format-pitch written-pitch) (get expected 0))
    "first-inversion spelling")
  (require (= actual:octave (get expected 1)) "first-inversion octave")
  (require
    (= (absolute-semitones actual) (get expected 2))
    "first-inversion sound"))

(bind
  decoded-key
  (value-of
    (decode-key-signature
      (encode-key-signature
        (value-of (make-key-signature (obj :tonic first-inversion:root)) "C key")))
    "decoded C key"))

(bind
  original-key
  (value-of
    (make-key-signature (obj :tonic first-inversion:root))
    "original C key"))

(require
  (key-signature-equal? original-key decoded-key)
  "decoded key equals source key")

(bind
  preferred-symbols
  (first-inversion-notes:map
    (fn
      (:object preferred-note)
      (preferred-key-spelling decoded-key preferred-note:pitch))))

(require
  (same-array? preferred-symbols (array "E" "G" "C"))
  "actual spelling lookup uses the freshly decoded key")

(bind _spelling-map (new Map))

(bind original-key-wire (encode-key-signature original-key))

(bind decoded-key-wire (encode-key-signature decoded-key))

(_spelling-map:set original-key-wire preferred-symbols)

(bind map-result (_spelling-map:get decoded-key-wire))

(require
  (same-array? map-result (array "E" "G" "C"))
  "canonical KeySignature JSON retrieves the spelling-map value")

(bind
  ignored-json
  (template
    "{\"letter\":\"C\",\"accidental\":0,\"extra\":{\""
    (String:fromCharCode 92)
    "ud800\":[1e99999]}}"))

(bind
  ignored-value
  (value-of (decode-pitch ignored-json) "passive ignored subtree"))

(require
  (= (encode-pitch ignored-value) "{\"letter\":\"C\",\"accidental\":0}")
  "ignored unknown data stays opaque")

(bind
  typed-json
  (template "{\"letter\":\"" (String:fromCharCode 92) "ud800\",\"accidental\":0}"))

(bind _typed-error (wire-error-of (decode-pitch typed-json) "Pitch"))

(require
  (= _typed-error:target "Pitch")
  "consumed lone surrogate is target InvalidWire")

(bind raw-lone (String:fromCharCode 55296))

(bind
  _raw-error
  (input-error-of (decode-pitch raw-lone) "text" "Unicode scalar string"))

(require (= _raw-error:value raw-lone) "raw lone surrogate is InvalidInput")

(bind
  _strict-chord-error
  (wire-error-of (decode-chord (append-wire-field chord-json "extra" 1)) "Chord"))

(require (= _strict-chord-error:target "Chord") "Chord rejects unknown fields")

(bind
  cache-json
  (replace-wire-pattern scale-json (regex "\"step\":\"Whole\"") "\"step\":null"))

(bind _cache-error (wire-error-of (decode-scale cache-json) "Scale"))

(require
  (= _cache-error:target "Scale")
  "Scale rejects a mismatched serialized cache")

(bind
  c255-model
  (value-of
    (make-scale
      (obj
        :tonic
        (value-of (make-pitch "C" 0) "C255 tonic")
        :octave
        255
        :scale-type
        "Diatonic"
        :mode
        "Ionian"
        :direction
        "Ascending"))
    "C255 scale model"))

(bind
  c255-decoded
  (value-of (decode-scale (encode-scale c255-model)) "decoded C255 scale"))

(bind c255-result (scale-notes c255-decoded))

(bind c255-error (error-of c255-result))

(require (Object:hasOwn c255-error "tag") "Scale Note error owns tag")

(require (Object:hasOwn c255-error "family") "Scale Note error owns family")

(require (Object:hasOwn c255-error "cause") "Scale Note error owns NoteError")

(require (= c255-error:tag "Note") "C255 Scale retains Note error tag")

(require (= c255-error:family "Scale") "C255 Scale error family")

(bind c255-cause (scale-error-cause c255-error))

(require
  (= c255-cause c255-error:cause)
  "Scale cause accessor retains identical NoteError")

(require (Object:hasOwn c255-cause "tag") "NoteError owns tag")

(require
  (= c255-cause:tag "UnrepresentableNote")
  "C255 cause is UnrepresentableNote")

(require (Object:hasOwn c255-cause "pitch") "NoteError owns failing Pitch")

(require
  (Object:hasOwn c255-cause "absoluteSemitones")
  "NoteError owns target sound")

(bind _c255-failed-pitch c255-cause:pitch)

(require (= _c255-failed-pitch:letter "C") "C255 failed spelling")

(require (= c255-cause:absolute-semitones 3084) "C255 target sound")

(require
  (=
    (format-scale-error c255-error)
    "pitch C cannot represent absolute semitone 3084 in a written octave")
  "C255 error formatter")

(bind formatted-error (error-of (format-produced-notes (fn () c255-result))))

(require
  (= formatted-error c255-error)
  "formatter wrapper preserves exact source error")

(bind sink-calls (cell 0))

(bind
  production
  (write-produced-notes
    (fn () c255-result)
    (fn (:string output) (reset! sink-calls (+ (express sink-calls) 1)) (Ok null))))

(bind production-error (error-of production))

(require (Object:hasOwn production-error "tag") "Production error owns tag")

(require (Object:hasOwn production-error "family") "Production error owns family")

(require
  (Object:hasOwn production-error "cause")
  "Production error owns original cause")

(require
  (= production-error:tag "Production")
  "Notes writer reports producer failure")

(require (= production-error:family "NotesOutput") "Notes writer error family")

(bind production-cause production-error:cause)

(require
  (= production-cause c255-error)
  "Production keeps exact Scale error identity")

(bind production-scale-cause (scale-error-cause production-cause))

(require
  (= production-scale-cause c255-cause)
  "Production retains exact nested NoteError identity")

(require (= (express sink-calls) 0) "failed producer never reaches the sink")

(console:log "C# Ionian full written notes:" c-sharp-expected)

(console:log "B#4 and C5 both sound 72 but note-equal? is false")

(console:log "recognized C-major first inversion:" first-inversion-notes)

(console:log "freshly decoded C-key spelling lookup:" preferred-symbols)

(console:log "C255 exact Scale.Note cause:" c255-cause)

(bind
  parsed-first-inversion
  (value-of (parse-chord "C major/E") "parsed C major slash chord"))

(require (= parsed-first-inversion:root:letter "C") "slash chord parsed root C")

(require
  (= parsed-first-inversion:quality "Major")
  "slash chord parsed Major quality")

(require (= parsed-first-inversion:number "Triad") "slash chord parsed Triad")

(require (= parsed-first-inversion:inversion 1) "slash chord parsed inversion 1")

(require
  (same-array?
    (parsed-first-inversion:intervals:map
      (fn (:object chord-interval) chord-interval:semitone-count))
    (array 4 3))
  "slash chord parsed recipe [4,3]")

(bind
  parsed-first-inversion-notes
  (value-of (chord-notes parsed-first-inversion) "parsed slash chord notes"))

(require
  (= parsed-first-inversion-notes:length 3)
  "parsed slash chord note count")

(for-of
  (array index actual)
  (parsed-first-inversion-notes:entries)
  (bind expected (get _first-inversion-expected index))
  (bind written-pitch actual:pitch)
  (require
    (= (format-pitch written-pitch) (get expected 0))
    "parsed slash chord spelling")
  (require (= actual:octave (get expected 1)) "parsed slash chord octave")
  (require
    (= (absolute-semitones actual) (get expected 2))
    "parsed slash chord sound"))

(console:log "parse-chord C major/E:" parsed-first-inversion-notes)
```

## Other pitch-class representations

The OTH APIs model four different things: a canonical unordered pitch-class set, an ordered modular stack, a raw quintal interval tuple, and a raw quartal interval tuple. Pitch classes are integer values from 0 through 11. These models carry no written note spelling, octave, or signed sound. Use the Pitch and Interval APIs when spelling and interval quality matter; a stack step of six semitones does not establish a written diminished fifth, and a seven-semitone step does not establish a written perfect fifth.

| Model | Public value | Stored order | Factory |
| --- | --- | --- | --- |
| PcChord | Four distinct pitch classes | Sorted numeric order | make-pc-chord(pcs) -> Result<PcChord> |
| PcStack | Four distinct pitch classes plus Quintal or Quartal | Supplied traversal order | make-pc-stack(kind, pcs) -> Result<PcStack>; pc-stack-from-intervals(kind, root-pc, steps) -> Result<PcStack> |
| IntervalStructure | Three raw byte values | Supplied tuple order | make-interval-structure(intervals) -> Result<IntervalStructure> |
| QuartalIntervalStructure | Three raw byte values | Supplied tuple order | make-quartal-interval-structure(intervals) -> Result<QuartalIntervalStructure> |

Constructors copy caller arrays, freeze returned records and known child arrays, and leave caller-owned objects mutable. PcChord equality compares the sorted four values. PcStack equality includes kind and all four traversal positions. The two tuple equalities compare all three raw bytes; tuple legality is a separate query. Comparators return exactly -1, 0, or 1: sets use numeric lexicographic order, stacks use STACK-KINDS order (Quintal before Quartal) then numeric traversal order, and each tuple comparator uses numeric tuple order.

### Sets, selection, and rendering

make-pc-chord, pc-chord-equal?, compare-pc-chords, and pc-chord-legal? take respectively (pcs), (a,b), (a,b), and (chord); they return a Result<PcChord>, boolean, comparator number, and boolean. The selector queries pc-chord-quintal-stack(chord), pc-chord-quartal-stack(chord), and pc-chord-quartal-stack-from-quintal(chord) each return PcStack|null. The first two select independently; the third reverses the selected quintal traversal and changes its kind. Reversal makes a legal quintal walk a legal quartal walk, so both selectors agree on whether a set is stackable; they can choose different traversals and roots.

pc-chord-interval-structure(chord) -> IntervalStructure|null reports the selected quintal walk's three upward modular steps. pc-chord-quartal-intervals(chord) -> QuartalIntervalStructure|null reports the selected quintal dual's steps. The quartal renderer instead follows the independently selected quartal walk. render-pcset-dashed(chord), render-chord-dashed(chord), and render-quartal-chord-dashed(chord) return a string; when a stack cannot be selected, each stack renderer falls back to the sorted set rendering. pc-to-note-name(pc) -> string uses sharps and reduces byte values modulo 12.

For sorted set [0,2,7,9], the quintal walk is [0,7,2,9] with steps [7,7,7], and both the independent quartal selection and paired dual are [9,2,7,0]. The three open stack steps sum to 21 semitones; a PcStack has no registered span and no fourth closing step. These are distinct from the four cyclic set gaps [2,5,2,3] used by the later Arc02 Slice03 ChordScale work. A C-root fourth recipe [5,5,5] projects to the different sorted set [0,3,5,10], whose independent quartal walk is [0,5,10,3].

The asymmetric set [0,1,6,7] makes the independent policies visible: quintal [0,6,1,7], independent quartal [1,7,0,6], and paired quartal [7,1,6,0]. Their renderings are C–F#–C#–G, C#–G–C–F#, and the sorted set C–C#–F#–G. The two quartal operations are not interchangeable.

### Stacks and raw tuples

pc-stack-from-intervals(kind, root-pc, intervals) checks the kind first, then the root byte and root pitch-class range, then exactly three byte steps, then each raw step's family range in supplied index order, and only then accumulates pitch classes modulo 12 and checks duplicates. Quintal steps are 6–8; quartal steps are 4–6. For example, raw recipe [19,7,7] fails at index 0 with Stack.IllegalStep(kind: Quintal, semitones: 19); it is not reduced modulo 12 first. make-pc-stack(kind, pcs) checks byte ingress, all PC ranges, duplicates, then the first illegal upward modular step.

Raw tuple factories validate only a dense three-element array of byte values. They accept [255,17,0] even though interval-structure-legal? returns false. Direct conversion signatures are quintal-to-quartal-interval(semitones) -> byte, quartal-to-quintal-interval(semitones) -> byte, quintal-to-quartal-structure(tuple) -> QuartalIntervalStructure, and quartal-to-quintal-structure(tuple) -> IntervalStructure. Structure conversions reverse the tuple and complement each byte modulo 12: [255,17,0] converts to [0,7,9], then back to [3,5,0]. render-quartal-is(structure) formats a validated quartal tuple as dashed numbers. compare-quartal-interval-structures(a,b) -> -1|0|1 is the numeric quartal tuple comparator.

The remaining stack signatures are pc-stack-equal?(a,b) -> boolean, compare-pc-stacks(a,b) -> -1|0|1, pc-stack-upward-intervals(stack) -> byte[3], pc-stack-to-pc-chord(stack) -> PcChord, and dual-pc-stack(stack) -> PcStack. The stack-to-set function is a direct projection, not a Result. from-stacked-fourths(root-pc, intervals) -> Result<PcChord> preserves the legacy quartal pitch-class constructor. pure-quartal-stack(root-pc) -> PcChord is its typed convenience form and throws TypeError for invalid root use.

### Errors and diagnostics

Factories and decoders use the shared Ok/Err Result constructors. A source-validation Err.error is a frozen passive error with own tag, family, and variant payload fields. Primitive or shape ingress failures instead return InvalidInput. A decoder returns InvalidInput for the wrong input primitive or raw invalid Unicode; scalar-valid malformed JSON or a value rejected by the target schema returns InvalidWire with that exact target name. Passive source errors record diagnostics; they do not certify that the payload would trigger the named failure. Payloads must still fit their source field domains: bytes are 0..=255, signed pitches are -32768..=32767, usize values are a safe nonnegative Number or a BigInt through 18446744073709551615, and stack kinds are known values. Thus PitchClassOutOfRange(0), MidiPitchOutOfRange(pitch:60), and IllegalStep(kind:Quintal,semitones:7) are valid passive records; byte 256, an i16 overflow, an unsafe Number, or an unknown kind is rejected.

| Family | Variants and own payloads |
| --- | --- |
| Quintal | PitchClassOutOfRange(pitchClass: byte), DuplicatePitchClasses, WrongCardinality(cardinality: usize), MidiPitchOutOfRange(voice: usize, pitch: i16), NotAscending, NoLegalStacking |
| Quartal | IllegalInterval(interval: byte), WrongIntervalCount(count: usize), NotAscending, DuplicatePitchClasses, PitchClassOutOfRange(pitchClass: byte), NoLegalStacking, MidiPitchOutOfRange(voice: usize, pitch: i16), WrongCardinality(cardinality: usize), StackValidation(cause: StackError) |
| Stack | PitchClassOutOfRange(pitchClass: byte), DuplicatePitchClasses, IllegalStep(kind: StackKind, index: usize, semitones: byte) |

format-oth-error(error) -> string follows the pinned Rust Display text, including distinct NoLegalStacking messages: “pitch-class chord has no legal quintal stacking” for Quintal and “pitch-class chord has no legal quartal stacking” for Quartal. oth-error-cause(error) -> StackError|null returns the exact nested cause only for Quartal.StackValidation. oth-error-equal?(a,b) -> boolean compares family, variant, every numeric payload, and nested StackError values. It does not invent equality for arbitrary causes. quintal-error-to-quartal(error) -> QuartalError preserves the variant and known payloads; stack-error-to-quartal(error) -> QuartalError wraps the exact supplied cause. Neither converter freezes caller-owned input.

Quintal and Quartal source errors have distinct variant sets even when names overlap. Only Quartal has IllegalInterval, WrongIntervalCount, and StackValidation; IllegalStep belongs to Stack. Formatting, equality, conversions, and wire encoding preserve those families and full fields.

### Wire forms and migration

| Decoder | Accepted map/object form | Accepted sequence form | Canonical encoder |
| --- | --- | --- | --- |
| decode-pc-chord(text) -> Result<PcChord> | {"pcs":[0,1,6,7]} | [[0,1,6,7]] | Sorted {"pcs":[...]} |
| decode-pc-stack(text) -> Result<PcStack> | {"kind":"quintal","pitch_classes_in_stack_order":[0,6,1,7]} | ["quintal",[0,6,1,7]] | Supplied kind and traversal |
| decode-interval-structure(text) -> Result<IntervalStructure> | Array only | [a,b,c] | [a,b,c] |
| decode-quartal-interval-structure(text) -> Result<QuartalIntervalStructure> | Array only | [a,b,c] | [a,b,c] |
| decode-oth-vocabulary(kind,text) -> Result<string> | StackKind singleton {"quintal":null} | Enum strings are scalar values | Lowercase JSON string such as "quintal" |

encode-pc-chord, encode-pc-stack, encode-interval-structure, and encode-quartal-interval-structure take their matching model and return canonical JSON strings. encode-oth-vocabulary(kind,value) encodes StackKind; both standalone enum forms decode to runtime "Quintal" or "Quartal". Runtime kind strings are native primitive keys; quoted lowercase JSON strings are wire text. Model encoder strings make structural Map keys within their own model type: an equal reconstructed model retrieves the same key, while stack kind or traversal changes the key even if its projected set is unchanged. Canonical strings define key equality, not string sort order.

encode-oth-error(error) -> string emits the Rust externally tagged enum form. decode-oth-error(family,text) -> Result<OTHError> accepts unit variants as strings or singleton {variant:null} objects, and struct variants as maps or exact field sequences. Nested StackValidation retains the full Stack variant. PcChord and PcStack are strict about unknown or duplicate fields; passive struct-error inner maps ignore unknown fields and duplicate unknown keys, but reject duplicated known fields. Known integer fields reject decimal/exponent spellings and -0; passive unknown values are skipped opaquely. usize integers decode exactly: values through 9007199254740991 are Numbers, larger values through 18446744073709551615 are BigInts. Encoders emit exact unquoted decimal digits, never a rounded Number or quoted integer. i16 accepts the full signed endpoints. Type-invalid byte/i16/usize/kind payloads are rejected even when the error record is passive.

The Rust model types derive Debug, Clone, Copy, PartialEq, Eq, Hash, PartialOrd, and Ord; Serde derives/implementations vary by type and include validated custom PcStack deserialization. In Lykn, call the explicit equality and comparator functions instead of relying on object identity or a JavaScript object-key hash. Use each model's canonical encoder as its structural Map-key adapter. Error values use explicit oth-error-equal?; the nested Stack cause remains the same object reference through oth-error-cause and conversion.

The tuple query signatures are interval-structure-legal?(tuple) -> boolean, interval-structure-equal?(a,b) -> boolean, compare-interval-structures(a,b) -> -1|0|1, quartal-interval-structure-legal?(tuple) -> boolean, quartal-interval-structure-equal?(a,b) -> boolean, and compare-quartal-interval-structures(a,b) -> -1|0|1. Both structure conversions take one tuple and directly return its opposite tuple. format-oth-error(error) -> string and oth-error-cause(error) -> StackError|null each take one argument; oth-error-equal?(a,b) -> boolean takes two; quintal-error-to-quartal(error) and stack-error-to-quartal(error) each take one and directly return QuartalError. The wire surface has paired one-argument encode/decode functions for PcChord, PcStack, IntervalStructure, and QuartalIntervalStructure; encoders return strings and decoders return Results. encode-oth-vocabulary(kind,value) returns a string, decode-oth-vocabulary(kind,text) returns Result<string>, encode-oth-error(error) returns a string, and decode-oth-error(family,text) returns a Result. Malformed model shapes passed to validated queries or encoders produce TypeError. Factory Err may hold InvalidInput or a family source error; decoder Err may hold InvalidInput or exact-target InvalidWire.

```lykn,run
(import
  "music-theory"
  (Ok
    Err
    STACK-KINDS
    make-pc-chord
    pc-chord-equal?
    compare-pc-chords
    pc-chord-quintal-stack
    pc-chord-quartal-stack
    pc-chord-quartal-stack-from-quintal
    pc-chord-interval-structure
    pc-chord-quartal-intervals
    make-pc-stack
    pc-stack-from-intervals
    pc-stack-equal?
    compare-pc-stacks
    pc-stack-upward-intervals
    pc-stack-to-pc-chord
    dual-pc-stack
    render-pcset-dashed
    render-chord-dashed
    render-quartal-chord-dashed
    make-interval-structure
    make-quartal-interval-structure
    interval-structure-legal?
    quartal-interval-structure-legal?
    quintal-to-quartal-structure
    quartal-to-quintal-structure
    format-oth-error
    oth-error-equal?
    encode-pc-chord
    decode-pc-chord
    encode-pc-stack
    decode-pc-stack
    encode-interval-structure
    decode-interval-structure
    encode-quartal-interval-structure
    decode-quartal-interval-structure
    encode-oth-vocabulary
    decode-oth-vocabulary
    encode-oth-error
    decode-oth-error))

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
  (:object result :string label)
  :returns
  :any
  :body
  (if
    (or
      (not (Object:hasOwn result "tag"))
      (!= result:tag "Ok")
      (not (Object:hasOwn result "value")))
    (throw (new Error (+ label " must be Ok with its own value"))))
  result:value)

(func
  error-of
  :args
  (:object result :string label)
  :returns
  :object
  :body
  (if
    (or
      (not (Object:hasOwn result "tag"))
      (!= result:tag "Err")
      (not (Object:hasOwn result "error")))
    (throw (new Error (+ label " must be Err with its own error"))))
  result:error)

(func
  same-array?
  :args
  (:array a :array b)
  :returns
  :boolean
  :body
  (if (!= a:length b:length) (return false))
  (for-of
    index
    (Array:from (obj :length a:length) (fn (:any ignored :number index) index))
    (if (!= (get a index) (get b index)) (return false)))
  true)

(bind supplied-pcs (array 9 0 7 2))

(bind chord (value-of (make-pc-chord supplied-pcs) "unordered set"))

(require
  (same-array? chord:pcs (array 0 2 7 9))
  "PcChord sorts its copied pitch classes")

(require
  (not (Object:isFrozen supplied-pcs))
  "construction leaves the caller's array mutable")

(Reflect:set supplied-pcs 0 11)

(require
  (same-array? chord:pcs (array 0 2 7 9))
  "later caller mutation cannot change the stored set")

(require (Object:isFrozen chord) "the returned known model is frozen")

(require (Object:isFrozen chord:pcs) "the returned known child array is frozen")

(bind quintal (pc-chord-quintal-stack chord))

(bind _quartal (pc-chord-quartal-stack chord))

(bind paired (pc-chord-quartal-stack-from-quintal chord))

(require
  (same-array? quintal:pitch-classes-in-stack-order (array 0 7 2 9))
  "quintal walk")

(require
  (same-array? _quartal:pitch-classes-in-stack-order (array 9 2 7 0))
  "independent quartal walk")

(require
  (same-array? paired:pitch-classes-in-stack-order (array 9 2 7 0))
  "paired dual reverses the selected quintal walk")

(require
  (not (pc-stack-equal? quintal paired))
  "a kind change makes stacks unequal")

(require
  (!= (encode-pc-stack quintal) (encode-pc-stack paired))
  "canonical stack keys preserve kind even for the same projected set")

(require
  (pc-chord-equal? chord (pc-stack-to-pc-chord paired))
  "the paired walk projects to the same unordered set")

(bind
  c-root-fourths
  (value-of (pc-stack-from-intervals "Quartal" 0 (array 5 5 5)) "C-root fourths"))

(bind _fourth-set (pc-stack-to-pc-chord c-root-fourths))

(require
  (same-array? _fourth-set:pcs (array 0 3 5 10))
  "C-root [5,5,5] fourths project to their own set")

(require
  (= (render-quartal-chord-dashed _fourth-set) "C–F–A#–D#")
  "quartal rendering of the separate C-fourths set")

(bind
  numeric-late
  (value-of (make-pc-chord (array 0 2 10 11)) "numeric comparator witness"))

(bind
  numeric-early
  (value-of (make-pc-chord (array 0 2 3 11)) "numeric comparator witness"))

(require
  (= (compare-pc-chords numeric-late numeric-early) 1)
  "PcChord comparison follows numeric ascending order")

(require
  (same-array? STACK-KINDS (array "Quintal" "Quartal"))
  "StackKind comparison uses its declared family order")

(bind
  root-nine-quintal
  (value-of
    (pc-stack-from-intervals "Quintal" 9 (array 7 7 7))
    "kind-order comparator witness"))

(require
  (= (get root-nine-quintal:pitch-classes-in-stack-order 0) 9)
  "Quintal witness begins at pitch class 9")

(require
  (= (get c-root-fourths:pitch-classes-in-stack-order 0) 0)
  "Quartal witness begins at pitch class 0")

(require
  (= (compare-pc-stacks root-nine-quintal c-root-fourths) -1)
  "stack comparison follows StackKind order before opposing first pitch classes")

(require
  (same-array? (pc-stack-upward-intervals quintal) (array 7 7 7))
  "three open modular stack steps are each seven semitones (sum 21)")

(console:log "sorted set:" chord:pcs)

(console:log "selected quintal:" quintal:pitch-classes-in-stack-order)

(console:log "independent quartal:" _quartal:pitch-classes-in-stack-order)

(console:log "paired quartal:" paired:pitch-classes-in-stack-order)

(console:log "rendered set:" (render-pcset-dashed chord))

(console:log "rendered quintal:" (render-chord-dashed chord))

(console:log "rendered independent quartal:" (render-quartal-chord-dashed chord))

(require (= (render-pcset-dashed chord) "C–D–G–A") "sorted-set renderer")

(require (= (render-chord-dashed chord) "C–G–D–A") "quintal renderer")

(require
  (= (render-quartal-chord-dashed chord) "A–D–G–C")
  "quartal renderer")

(bind asymmetric (value-of (make-pc-chord (array 0 1 6 7)) "asymmetric set"))

(require
  (= (render-pcset-dashed asymmetric) "C–C#–F#–G")
  "asymmetric sorted rendering")

(require
  (= (render-chord-dashed asymmetric) "C–F#–C#–G")
  "asymmetric quintal rendering")

(require
  (= (render-quartal-chord-dashed asymmetric) "C#–G–C–F#")
  "asymmetric quartal rendering")

(bind _asymmetric-q5 (pc-chord-quintal-stack asymmetric))

(bind _asymmetric-q4 (pc-chord-quartal-stack asymmetric))

(bind _asymmetric-paired (pc-chord-quartal-stack-from-quintal asymmetric))

(require
  (same-array? _asymmetric-q5:pitch-classes-in-stack-order (array 0 6 1 7))
  "asymmetric Q5 traversal")

(require
  (same-array? _asymmetric-q4:pitch-classes-in-stack-order (array 1 7 0 6))
  "asymmetric independent Q4 traversal")

(require
  (same-array? _asymmetric-paired:pitch-classes-in-stack-order (array 7 1 6 0))
  "asymmetric paired Q4 traversal")

(console:log
  "asymmetric renderers:"
  (render-chord-dashed asymmetric)
  (render-quartal-chord-dashed asymmetric))

(bind
  raw
  (value-of (make-interval-structure (array 255 17 0)) "raw interval tuple"))

(require
  (same-array? raw:intervals (array 255 17 0))
  "raw factory retains each byte and its order")

(require
  (not (interval-structure-legal? raw))
  "raw tuples need not be legal stack recipes")

(bind as-quartal (quintal-to-quartal-structure raw))

(bind _back-to-quintal (quartal-to-quintal-structure as-quartal))

(require
  (same-array? as-quartal:intervals (array 0 7 9))
  "reverse then complement each step")

(require
  (same-array? _back-to-quintal:intervals (array 3 5 0))
  "the opposite conversion is direct")

(bind
  q-edges
  (value-of (make-interval-structure (array 6 7 8)) "quintal edge tuple"))

(bind _q-edges-dual (quintal-to-quartal-structure q-edges))

(require
  (same-array? _q-edges-dual:intervals (array 4 5 6))
  "[6,7,8] converts to [4,5,6]")

(bind
  q-repeat
  (value-of (make-interval-structure (array 7 7 8)) "repeated quintal tuple"))

(bind _q-repeat-dual (quintal-to-quartal-structure q-repeat))

(require
  (same-array? _q-repeat-dual:intervals (array 4 5 5))
  "[7,7,8] converts to [4,5,5]")

(for-of
  n
  (Array:from (obj :length 256) (fn (:any ignored :number index) index))
  (bind
    raw-walk
    (value-of (make-interval-structure (array n 17 (- 255 n))) "byte tuple sweep"))
  (bind converted (quintal-to-quartal-structure raw-walk))
  (bind expected (array (% (- 12 (% (- 255 n) 12)) 12) 7 (% (- 12 (% n 12)) 12)))
  (require
    (same-array? converted:intervals expected)
    "all 256 raw tuple conversions preserve reverse-complement order")
  (bind doubled (quartal-to-quintal-structure converted))
  (bind expected-double (array (% n 12) 5 (% (- 255 n) 12)))
  (require
    (same-array? doubled:intervals expected-double)
    "all 256 reverse-complement round trips preserve the independent modulo oracle"))

(bind
  recipe-error
  (error-of
    (pc-stack-from-intervals "Quintal" 0 (array 19 7 7))
    "raw stack recipe"))

(require (= recipe-error:tag "IllegalStep") "recipe rejects an illegal raw step")

(require (= recipe-error:family "Stack") "step error family")

(require (= recipe-error:kind "Quintal") "step error kind")

(require (= recipe-error:index 0) "step error preserves the original index")

(require
  (= recipe-error:semitones 19)
  "step error preserves the unmodded raw value")

(require
  (=
    (format-oth-error recipe-error)
    "illegal Quintal step at index 0: 19 semitones")
  "exact recipe diagnostic")

(bind quintal-no-stack (obj :tag "NoLegalStacking" :family "Quintal"))

(bind quartal-no-stack (obj :tag "NoLegalStacking" :family "Quartal"))

(console:log
  "family display controls:"
  (format-oth-error quintal-no-stack)
  (format-oth-error quartal-no-stack))

(require
  (=
    (format-oth-error quintal-no-stack)
    "pitch-class chord has no legal quintal stacking")
  "Quintal family Display")

(require
  (=
    (format-oth-error quartal-no-stack)
    "pitch-class chord has no legal quartal stacking")
  "Quartal family Display")

(bind set-wire (encode-pc-chord chord))

(require (= set-wire "{\"pcs\":[0,2,7,9]}") "canonical PcChord wire")

(bind set-from-map (value-of (decode-pc-chord set-wire) "PcChord map decoder"))

(bind
  _set-from-sequence
  (value-of (decode-pc-chord "[[9,0,7,2]]") "PcChord sequence decoder"))

(require
  (same-array? set-from-map:pcs _set-from-sequence:pcs)
  "map and exact sequence forms share the sorted model")

(bind _set-key-map (new Map))

(_set-key-map:set set-wire "unordered set")

(require
  (= (_set-key-map:get (encode-pc-chord set-from-map)) "unordered set")
  "canonical PcChord wire keys retrieve an equal model")

(bind stack-wire (encode-pc-stack quintal))

(require
  (=
    stack-wire
    "{\"kind\":\"quintal\",\"pitch_classes_in_stack_order\":[0,7,2,9]}")
  "canonical PcStack wire retains supplied walk")

(bind
  stack-from-sequence
  (value-of
    (decode-pc-stack "[{\"quintal\":null},[0,7,2,9]]")
    "PcStack enum-object sequence decoder"))

(require
  (pc-stack-equal? quintal stack-from-sequence)
  "sequence wire preserves stack kind and order")

(bind _stack-key-map (new Map))

(_stack-key-map:set stack-wire "selected quintal")

(bind
  equal-stack-copy
  (value-of (decode-pc-stack stack-wire) "equal PcStack copy"))

(require
  (= (_stack-key-map:get (encode-pc-stack equal-stack-copy)) "selected quintal")
  "canonical stack wire keys retrieve an equal model")

(bind
  first-walk
  (value-of
    (make-pc-stack "Quintal" (array 0 6 2 8))
    "first noncanonical legal walk"))

(bind
  second-walk
  (value-of
    (make-pc-stack "Quintal" (array 6 0 8 2))
    "second noncanonical legal walk"))

(bind _first-projection (pc-stack-to-pc-chord first-walk))

(bind _second-projection (pc-stack-to-pc-chord second-walk))

(require
  (same-array? _first-projection:pcs (array 0 2 6 8))
  "first walk projection")

(require
  (same-array? _second-projection:pcs _first-projection:pcs)
  "different legal walks retain their common projected set")

(require
  (not (pc-stack-equal? first-walk second-walk))
  "stack equality preserves distinct traversal")

(require
  (!= (encode-pc-stack first-walk) (encode-pc-stack second-walk))
  "stack wire keys preserve traversal order")

(bind tuple-wire (encode-interval-structure raw))

(require (= tuple-wire "[255,17,0]") "raw tuple canonical wire is an array")

(bind
  raw-copy
  (value-of (decode-interval-structure tuple-wire) "raw tuple decoder"))

(bind _tuple-key-map (new Map))

(_tuple-key-map:set tuple-wire "raw tuple")

(require
  (= (_tuple-key-map:get (encode-interval-structure raw-copy)) "raw tuple")
  "tuple canonical wire retrieves an equal tuple")

(bind quartal-wire (encode-quartal-interval-structure as-quartal))

(require (= quartal-wire "[0,7,9]") "quartal raw tuple canonical wire")

(bind
  quartal-copy
  (value-of
    (decode-quartal-interval-structure quartal-wire)
    "quartal tuple decoder"))

(bind _quartal-key-map (new Map))

(_quartal-key-map:set quartal-wire "quartal tuple")

(require
  (=
    (_quartal-key-map:get (encode-quartal-interval-structure quartal-copy))
    "quartal tuple")
  "quartal tuple wire retrieves an equal model")

(require
  (= (quartal-interval-structure-legal? quartal-copy) false)
  "conversion tuple remains raw even when its steps are not a quartal recipe")

(bind kind-wire (encode-oth-vocabulary "StackKind" "Quintal"))

(require (= kind-wire "\"quintal\"") "canonical enum wire is quoted lowercase")

(bind
  kind-map
  (value-of
    (decode-oth-vocabulary "StackKind" "{\"quartal\":null}")
    "singleton enum-object decoder"))

(require (= kind-map "Quartal") "enum object maps to its runtime kind")

(bind _native-kind-keys (new Map))

(_native-kind-keys:set "Quintal" "runtime kind")

(_native-kind-keys:set kind-wire "quoted wire text")

(require
  (= (_native-kind-keys:get "Quintal") "runtime kind")
  "runtime StackKind is a primitive Map key")

(require
  (= (_native-kind-keys:get kind-wire) "quoted wire text")
  "quoted enum JSON is a distinct primitive Map key")

(bind _key-order (new Map))

(_key-order:set "10" "ten")

(_key-order:set "2" "two")

(require
  (= (_key-order:get "2") "two")
  "native key lookup does not sort numeric-looking keys as canonical JSON")

(bind
  maximum-size
  (obj
    :tag
    "WrongCardinality"
    :family
    "Quintal"
    :cardinality
    18446744073709551615n))

(bind maximum-wire (encode-oth-error maximum-size))

(require
  (= maximum-wire "{\"WrongCardinality\":18446744073709551615}")
  "usize maximum is unquoted and exact")

(require
  (=
    (format-oth-error maximum-size)
    "wrong cardinality: expected 4, got 18446744073709551615")
  "large usize diagnostic formats every exact digit")

(bind
  maximum-copy
  (value-of
    (decode-oth-error "Quintal" maximum-wire)
    "maximum usize passive error"))

(require
  (= maximum-copy:cardinality 18446744073709551615n)
  "large usize decodes as its exact BigInt")

(require
  (oth-error-equal? maximum-size maximum-copy)
  "large passive error compares exactly")

(bind
  adjacent-size
  (value-of
    (decode-oth-error "Quintal" "{\"WrongCardinality\":18446744073709551614}")
    "adjacent large usize"))

(require
  (= adjacent-size:cardinality 18446744073709551614n)
  "adjacent large usize remains exact")

(require
  (not (oth-error-equal? maximum-copy adjacent-size))
  "adjacent large usize values remain distinct")

(console:log
  "canonical wire:"
  set-wire
  stack-wire
  tuple-wire
  quartal-wire
  maximum-wire)
```

See [examples/oth-sets-and-stacks.lykn](examples/oth-sets-and-stacks.lykn) for the complete task with guarded Results, ownership checks, selection and conversion witnesses, canonical Map keys, enum forms, diagnostics, and exact wide usize handling. Run it with `lykn run --no-prompt examples/oth-sets-and-stacks.lykn`.


## Physical voicings and scientific OTH roots

A `VoicedChord` is four strictly ascending MIDI pitches in voice order. It preserves absolute register and physical gaps; it does not require four distinct pitch classes or legal OTH stack steps. `voiced-chord-to-pc-chord` reduces each voice modulo 12 and can then return `DuplicatePitchClasses`. The quartal marker stores the same pitches and invariant in a separately tagged `QuartalVoicedChord`; it does not move pitches or make physical gaps “quartal.” Both records and their pitch arrays are owned frozen copies, while constructors leave caller arrays mutable.

| Public function | Signature | Result or meaning |
| --- | --- | --- |
| `make-voiced-chord` | `(pitches) -> Result<VoicedChord>` | Copy four byte pitches; require each to fit MIDI and then require strict ascent. |
| `voiced-chord-equal?`, `compare-voiced-chords` | `(a, b) -> boolean`, `(a, b) -> -1\|0\|1` | Equality and numeric lexicographic order over all four pitches. |
| `voiced-chord-interval-structure` | `(voiced) -> IntervalStructure` | Raw physical upward gaps; legality is a separate OTH query. |
| `voiced-chord-pitch-classes-in-voice-order` | `(voiced) -> byte[4]` | Reduce each MIDI pitch modulo 12 without sorting. |
| `voiced-chord-adjacent-intervals-upward` | `(voiced) -> byte[3]` | Physical adjacent MIDI differences. |
| `voiced-chord-pitches-descending` | `(voiced) -> byte[4]` | Reverse the registered MIDI tuple. |
| `voiced-chord-signed-intervals-descending` | `(voiced) -> i16[3]` | Subtract adjacent pitches in the reversed tuple; these gaps are negative. |
| `voiced-chord-to-pc-chord` | `(voiced) -> Result<PcChord>` | Project to an unordered distinct-PC set; repeated PCs fail here. |
| `quintal-root` | `(PcChord, baseOctave) -> Result<VoicedChord>` | Register the canonical selected quintal walk at a scientific i8 octave. |
| `make-quartal-voiced-chord` | `(pitches) -> Result<QuartalVoicedChord>` | Copy and validate the same ascending finite-MIDI invariant. |
| `quartal-voiced-chord-from-voiced` | `(voiced) -> QuartalVoicedChord` | Copy the same pitches under the quartal-direction tag. |
| `quartal-voiced-chord-to-voiced` | `(quartal) -> VoicedChord` | Copy back to the generic physical type without moving voices. |
| `quartal-voiced-chord-equal?` | `(a, b) -> boolean` | Compare the four stored MIDI pitches. |
| `quartal-voiced-chord-adjacent-intervals-upward` | `(quartal) -> byte[3]` | Return the same physical upward gaps as the generic carrier. |
| `quartal-voiced-chord-to-pc-chord` | `(quartal) -> Result<PcChord>` | Project voice pitch classes; report a Quartal duplicate error if needed. |
| `quartal-root` | `(PcChord, baseOctave) -> Result<QuartalVoicedChord>` | Reverse the selected quintal traversal and register its complementary steps. |
| `from-stacked-fourths-voiced` | `(rootPitch, intervals) -> Result<QuartalVoicedChord>` | Build an absolute MIDI recipe; the root is never octave shifted. |
| `encode-voiced-chord`, `encode-quartal-voiced-chord` | `(model) -> string` | Canonical `{"pitches":[...]}`; the quartal wrapper adds no wire layer. |
| `decode-voiced-chord`, `decode-quartal-voiced-chord` | `(text) -> Result<model>` | Accept that object or an exact one-field struct sequence `[[...]]`. |

### Selection, roots, and error order

The asymmetric set `[0,1,6,7]` separates the three OTH policies. Its selected quintal traversal is `[0,6,1,7]`; the independently selected quartal traversal, used by the quartal renderer, is `[1,7,0,6]`; the paired quartal traversal reverses the selected quintal walk to `[7,1,6,0]`. The paired quartal root is therefore `[67,73,78,84]` at octave 4. At octave 8 the quintal root succeeds as `[108,114,121,127]`, while the paired quartal root reports `MidiPitchOutOfRange` at voice 3, pitch 132. It does not switch to the independent renderer traversal to force a fit.

Both root functions validate the `PcChord` model first, then require an integral finite `baseOctave` in `-128..127`, then select the quintal walk, and only after that check each computed signed pitch against MIDI `0..127`. A missing stack returns that family's `NoLegalStacking` before any finite-MIDI error. Scientific octave 4 puts C at MIDI 60 in the spelling APIs and in both OTH roots; the former numeric octave-block mismatch was a corrected Rust bug. For the ordinary set `[0,2,7,9]`, octave-4 roots are `[60,67,74,81]` and `[69,74,79,84]`; octave-3 roots are `[48,55,62,69]` and `[57,62,67,72]`.

`from-stacked-fourths-voiced` is an absolute recipe, separate from the older pitch-class constructor `from-stacked-fourths`. It checks root byte input, interval array shape and length, all interval bytes, and then the first raw step outside `4..6`, before accumulating absolute MIDI pitches and checking the first out-of-range voice. Thus root 57 with `[5,5,5]` gives `[57,62,67,72]`; `[6,6,6]` at root 48 validly gives `[48,54,60,66]`, even though later PC projection finds duplicates. Root 12 is an absolute MIDI pitch, not an invalid PC root.

Direct factories and constructors report their own source `Result` errors. Physical wire decoders return `InvalidInput` for a non-string or raw nonscalar UTF-16 text. Malformed JSON syntax and well-formed JSON that fails the requested physical schema both return exact-target `InvalidWire`; a source factory error never leaks through a decoder. For example, `[0,1,2,128]` fails the MIDI range and `[0,1,1,2]` fails strict ascent at either wire boundary; a valid repeated-PC carrier such as `[0,12,24,36]` remains accepted by both codecs and only its later projection fails. JSON integer tokens retain their lexical rules, so `1.0`, `1e0`, and `-0` are not integer spellings. Physical maps reject unknown and duplicate fields; valid object/array subtrees do not relax that policy.

Each validated-object call checks its own `tag` and `pitches` fields and the dense, four-number, finite, integral, MIDI-range, strictly ascending invariant. Equality and generic comparison validate both operands before looking for a difference. Mutable caller records with valid own fields and unrelated extras are accepted without being frozen or changed; known copied outputs omit caller-only fields and `toJSON` hooks. The quartal marker has no invented ordering trait. Use the explicit numeric comparator rather than sorting encoded strings; canonical model JSON can serve as an adapter for a model's `Map` key, not as a promised global order. These OTH APIs make no written interval-quality or `Debug`-wire promise.

Reference-style `pitches()` becomes the readable frozen `.pitches` field. Rust `borrow`, `inner`, `as_voiced`, and `into_voiced` adaptations are explicit owned conversions between the quartal marker and generic voiced value: `quartal-voiced-chord-to-voiced` returns an owned copy, and `quartal-voiced-chord-from-voiced` wraps and copies without moving pitches; neither conversion aliases the pitch array. These APIs promise no aliasing, `Debug` wire shape, or `QuartalOrd` trait. A generic carrier and quartal-marked carrier may encode to the same physical JSON, while each decoder still returns its own tag; keep separate `Map` key namespaces when those model identities matter.

The numeric-factory order is byte validation for every slot, then MIDI range for every slot, then strict ascending order. Thus an invalid byte at slot 3 is reported before an earlier byte that is MIDI-invalid or out of order. Typed physical calls require their own `tag` and `pitches`; root calls instead require a valid `PcChord` with own `tag` and `pcs`. Core `Note` written octaves are `u8`; OTH root octaves are `i8`. These range domains use the same scientific octave convention: C4 is MIDI 60 in both APIs. The former block-4/MIDI-48 root is scientific octave 3. A runtime numeric `-0` is accepted as MIDI zero and canonicalizes to JSON `0`; the JSON lexeme `-0` is not an integer spelling accepted by the strict wire visitor.

The step bands `6..8` for quintal and `4..6` for quartal describe modular pitch-class traversals. They do not name spelled diminished, perfect, or augmented interval qualities. For CGDA, the three open step values sum to 21; they store neither register nor span nor a fourth closing step. The four cyclic pitch-class gaps `[2,5,2,3]` sum to 12 and are a separate observation. Arc02 Slice03 delivers these cyclic scales and finite fiber operations; Arc04 geometry and Arc05 assignment remain future work. The inherited N01, typing, host, and publication limits remain in force.

The complete public example below exercises the spelled C4/MIDI-60 boundary, all three selection policies, paired registered roots at octave 4, the asymmetric octave-8 error, physical gap direction, repeated-PC projection, an absolute fourths recipe, copy ownership, and both wire round trips.

```lykn,run
(import
  "music-theory"
  (Ok
    Err
    make-note
    make-pitch
    midi-pitch
    format-note
    make-pc-chord
    pc-chord-quintal-stack
    pc-chord-quartal-stack
    pc-chord-quartal-stack-from-quintal
    render-quartal-chord-dashed
    render-pcset-dashed
    make-interval-structure
    interval-structure-legal?
    make-quartal-interval-structure
    quintal-to-quartal-structure
    pc-stack-upward-intervals
    make-voiced-chord
    voiced-chord-equal?
    voiced-chord-interval-structure
    voiced-chord-pitch-classes-in-voice-order
    voiced-chord-adjacent-intervals-upward
    voiced-chord-pitches-descending
    voiced-chord-signed-intervals-descending
    voiced-chord-to-pc-chord
    quintal-root
    make-quartal-voiced-chord
    quartal-voiced-chord-from-voiced
    quartal-voiced-chord-to-voiced
    quartal-voiced-chord-equal?
    quartal-voiced-chord-adjacent-intervals-upward
    quartal-voiced-chord-to-pc-chord
    from-stacked-fourths-voiced
    from-stacked-fourths
    quartal-root
    encode-voiced-chord
    decode-voiced-chord
    encode-quartal-voiced-chord
    decode-quartal-voiced-chord))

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
  (:object result :string label)
  :returns
  :any
  :body
  (if
    (or
      (not (Object:hasOwn result "tag"))
      (!= result:tag "Ok")
      (not (Object:hasOwn result "value")))
    (throw (new Error (+ label " must be Ok with its own value"))))
  result:value)

(func
  error-of
  :args
  (:object result :string label)
  :returns
  :object
  :body
  (if
    (or
      (not (Object:hasOwn result "tag"))
      (!= result:tag "Err")
      (not (Object:hasOwn result "error")))
    (throw (new Error (+ label " must be Err with its own error"))))
  result:error)

(func
  same-array?
  :args
  (:array _a :array b)
  :returns
  :boolean
  :body
  (if (!= _a:length b:length) (return false))
  (bind equal? (cell true))
  (for-of
    (array index value)
    (_a:entries)
    (if (!= value (get b index)) (reset! equal? false)))
  (express equal?))

(bind
  c4-note
  (value-of (make-note (value-of (make-pitch "C" 0) "C pitch") 4) "C4 note"))

(require (= (format-note c4-note) "C") "C4 keeps its written spelling")

(require (= (value-of (midi-pitch c4-note) "C4 MIDI") 60) "core C4 is MIDI 60")

(bind cgda (value-of (make-pc-chord (array 9 0 7 2)) "CGDA set"))

(bind _quintal (pc-chord-quintal-stack cgda))

(bind _independent-quartal (pc-chord-quartal-stack cgda))

(bind paired-quartal (pc-chord-quartal-stack-from-quintal cgda))

(require (!= _quintal null) "CGDA has a selected quintal stack")

(require (!= _independent-quartal null) "CGDA has an independent quartal stack")

(require (!= paired-quartal null) "CGDA has a paired quartal stack")

(require
  (same-array? _quintal:pitch-classes-in-stack-order (array 0 7 2 9))
  "canonical quintal order")

(require
  (same-array? _independent-quartal:pitch-classes-in-stack-order (array 9 2 7 0))
  "independent quartal order")

(require
  (same-array? (pc-stack-upward-intervals _quintal) (array 7 7 7))
  "selected CGDA quintal has three open seven-semitone steps")

(require
  (same-array? (pc-stack-upward-intervals _independent-quartal) (array 5 5 5))
  "independent CGDA fourths have three open five-semitone steps")

(require
  (same-array? paired-quartal:pitch-classes-in-stack-order (array 9 2 7 0))
  "quartal root pairs with the selected quintal order")

(require
  (same-array? (pc-stack-upward-intervals paired-quartal) (array 5 5 5))
  "selected quintal dual has positive quartal steps")

(bind _q5-four (value-of (quintal-root cgda 4) "CGDA octave 4 quintal root"))

(bind _q4-four (value-of (quartal-root cgda 4) "CGDA octave 4 quartal root"))

(require (same-array? _q5-four:pitches (array 60 67 74 81)) "CGDA Q5 octave 4")

(require
  (same-array? _q4-four:pitches (array 69 74 79 84))
  "CGDA paired Q4 octave 4")

(require
  (same-array? _q5-four:pitches (array 60 67 74 81))
  "C4 root also begins at MIDI 60")

(require
  (same-array?
    (get (value-of (quintal-root cgda 3) "CGDA octave 3") "pitches")
    (array 48 55 62 69))
  "CGDA scientific octave 3 begins at MIDI 48")

(require
  (same-array?
    (get (value-of (quartal-root cgda 3) "CGDA paired octave 3") "pitches")
    (array 57 62 67 72))
  "CGDA paired Q4 uses the same scientific octave 3")

(bind c-fourths (value-of (make-pc-chord (array 0 3 5 10)) "C-fourths set"))

(bind _c-fourths-q5 (pc-chord-quintal-stack c-fourths))

(require (!= _c-fourths-q5 null) "C-fourths has a selected quintal stack")

(require
  (same-array? _c-fourths-q5:pitch-classes-in-stack-order (array 3 10 5 0))
  "C-fourths selected Q5 walk is separate from its unordered set")

(bind _c-fourths-q4 (pc-chord-quartal-stack c-fourths))

(require (!= _c-fourths-q4 null) "C-fourths has an independent quartal stack")

(bind _c-fourths-paired (pc-chord-quartal-stack-from-quintal c-fourths))

(require (!= _c-fourths-paired null) "C-fourths has a paired quartal stack")

(require
  (same-array? _c-fourths-q4:pitch-classes-in-stack-order (array 0 5 10 3))
  "C-fourths independent Q4 order")

(require
  (same-array? _c-fourths-paired:pitch-classes-in-stack-order (array 0 5 10 3))
  "C-fourths paired Q4 order")

(require
  (same-array? c-fourths:pcs (array 0 3 5 10))
  "C-fourths remains a distinct unordered pitch-class set")

(require
  (same-array?
    (get (value-of (quintal-root c-fourths 4) "C-fourths Q5 root") "pitches")
    (array 63 70 77 84))
  "C-fourths Q5 registered root")

(bind asymmetric (value-of (make-pc-chord (array 0 1 6 7)) "asymmetric set"))

(bind _asym-q5 (pc-chord-quintal-stack asymmetric))

(bind _asym-independent (pc-chord-quartal-stack asymmetric))

(bind _asym-paired (pc-chord-quartal-stack-from-quintal asymmetric))

(require (!= _asym-q5 null) "asymmetric set has a selected Q5")

(require (!= _asym-independent null) "asymmetric set has an independent Q4")

(require (!= _asym-paired null) "asymmetric set has a paired Q4")

(require
  (same-array? _asym-q5:pitch-classes-in-stack-order (array 0 6 1 7))
  "asymmetric selected Q5")

(require
  (same-array? _asym-independent:pitch-classes-in-stack-order (array 1 7 0 6))
  "asymmetric independent Q4")

(require
  (same-array? _asym-paired:pitch-classes-in-stack-order (array 7 1 6 0))
  "asymmetric paired Q4")

(require
  (= (render-quartal-chord-dashed asymmetric) "C#–G–C–F#")
  "independent Q4 renderer follows its own selected walk")

(require
  (same-array?
    (get
      (value-of (quintal-root asymmetric 8) "asymmetric Q5 octave 8")
      "pitches")
    (array 108 114 121 127))
  "Q5 succeeds at octave 8")

(require
  (same-array?
    (get
      (value-of (quintal-root asymmetric 4) "asymmetric Q5 octave 4")
      "pitches")
    (array 60 66 73 79))
  "asymmetric Q5 registered octave 4")

(bind
  _asym-q4-four
  (value-of (quartal-root asymmetric 4) "asymmetric paired Q4 octave 4"))

(require
  (and
    (= _asym-q4-four:tag "QuartalVoicedChord")
    (same-array? _asym-q4-four:pitches (array 67 73 78 84)))
  "asymmetric paired Q4 root4 is a guarded owned quartal value")

(bind q4-error (error-of (quartal-root asymmetric 8) "asymmetric Q4 octave 8"))

(require
  (and
    (= q4-error:tag "MidiPitchOutOfRange")
    (= q4-error:family "Quartal")
    (= q4-error:voice 3)
    (= q4-error:pitch 132))
  "paired Q4 reports the first exact signed MIDI failure")

(bind physical-input (array 48 54 61 69))

(bind physical (value-of (make-voiced-chord physical-input) "physical carrier"))

(require
  (same-array?
    (voiced-chord-pitch-classes-in-voice-order physical)
    (array 0 6 1 9))
  "physical pitch classes follow voice order")

(require
  (same-array? (voiced-chord-adjacent-intervals-upward physical) (array 6 7 8))
  "physical gaps are adjacent MIDI subtraction")

(require
  (same-array? (voiced-chord-pitches-descending physical) (array 69 61 54 48))
  "descending view reverses actual MIDI")

(require
  (same-array?
    (voiced-chord-signed-intervals-descending physical)
    (array -8 -7 -6))
  "descending signed gaps stay negative")

(bind copy-input (array 48 55 62 69))

(bind owned-generic (value-of (make-voiced-chord copy-input) "owned generic"))

(bind owned-marker (quartal-voiced-chord-from-voiced owned-generic))

(bind owned-roundtrip (quartal-voiced-chord-to-voiced owned-marker))

(require
  (and
    (Object:isFrozen owned-generic)
    (Object:isFrozen owned-generic:pitches)
    (Object:isFrozen owned-marker)
    (Object:isFrozen owned-marker:pitches)
    (Object:isFrozen owned-roundtrip:pitches))
  "factory and conversion outputs own frozen model and pitch arrays")

(require
  (and
    (not (Object:is owned-generic:pitches owned-marker:pitches))
    (not (Object:is owned-marker:pitches owned-roundtrip:pitches)))
  "both model conversions copy rather than alias pitch arrays")

(require (not (Object:isFrozen copy-input)) "input array remains caller-owned")

(Reflect:set copy-input 0 49)

(require
  (and
    (same-array? owned-generic:pitches (array 48 55 62 69))
    (same-array? owned-marker:pitches (array 48 55 62 69))
    (same-array? owned-roundtrip:pitches (array 48 55 62 69)))
  "later mutation of the original array leaves all owned models unchanged")

(bind
  raw-physical-structure
  (value-of
    (make-interval-structure (array 6 7 8))
    "ascending physical interval triple"))

(bind modular-structure (quintal-to-quartal-structure raw-physical-structure))

(require
  (same-array? modular-structure:intervals (array 4 5 6))
  "modular fourth steps differ from the signed descending view")

(bind
  wide-physical
  (value-of (make-voiced-chord (array 0 1 2 127)) "wide finite carrier"))

(bind
  wide-marker
  (value-of
    (make-quartal-voiced-chord (array 0 1 2 127))
    "wide quartal-marked carrier"))

(require
  (same-array? wide-physical:pitches (array 0 1 2 127))
  "wide registered carrier is valid without a four-PC projection")

(require
  (same-array?
    (get (voiced-chord-interval-structure wide-physical) "intervals")
    (array 1 1 125))
  "wide carrier preserves all three raw physical gaps")

(require
  (not
    (interval-structure-legal? (voiced-chord-interval-structure wide-physical)))
  "physical finite-MIDI validity does not require OTH interval legality")

(require
  (same-array? wide-marker:pitches (array 0 1 2 127))
  "wide quartal marker preserves its physical pitches")

(bind
  nonroot-marker
  (value-of
    (make-quartal-voiced-chord (array 50 57 67 72))
    "nonroot quartal marker"))

(require
  (same-array? nonroot-marker:pitches (array 50 57 67 72))
  "quartal marker does not impose a root policy")

(require
  (same-array?
    (quartal-voiced-chord-adjacent-intervals-upward nonroot-marker)
    (array 7 10 5))
  "nonroot marker retains its physical adjacent gaps")

(bind
  physical-copy
  (value-of (decode-voiced-chord (encode-voiced-chord physical)) "physical wire"))

(require
  (same-array? physical-copy:pitches physical:pitches)
  "generic wire round trip")

(bind
  marker
  (value-of (make-quartal-voiced-chord physical:pitches) "quartal marker"))

(require
  (same-array? marker:pitches physical:pitches)
  "marker does not move pitches")

(bind
  _marker-copy
  (value-of
    (decode-quartal-voiced-chord (encode-quartal-voiced-chord marker))
    "quartal wire"))

(require
  (same-array? _marker-copy:pitches marker:pitches)
  "quartal marker uses the same canonical physical wire shape")

(bind
  physical-sequence-copy
  (value-of
    (decode-voiced-chord "[[48,54,61,69]]")
    "generic exact struct sequence"))

(require
  (and
    (= physical-sequence-copy:tag "VoicedChord")
    (Object:hasOwn physical-sequence-copy "pitches")
    (same-array? physical-sequence-copy:pitches (array 48 54 61 69))
    (Object:isFrozen physical-sequence-copy)
    (Object:isFrozen physical-sequence-copy:pitches))
  "generic sequence decoding returns a complete guarded owned model")

(bind
  marker-sequence-copy
  (value-of
    (decode-quartal-voiced-chord "[[48,54,61,69]]")
    "quartal exact struct sequence"))

(require
  (and
    (= marker-sequence-copy:tag "QuartalVoicedChord")
    (Object:hasOwn marker-sequence-copy "pitches")
    (same-array? marker-sequence-copy:pitches (array 48 54 61 69))
    (Object:isFrozen marker-sequence-copy)
    (Object:isFrozen marker-sequence-copy:pitches))
  "quartal sequence decoding returns a complete guarded owned model")

(bind
  repeated
  (value-of (make-voiced-chord (array 0 12 24 36)) "repeated-PC carrier"))

(require
  (same-array? repeated:pitches (array 0 12 24 36))
  "physical carrier permits repeated pitch classes")

(bind
  _repeated-error
  (error-of (voiced-chord-to-pc-chord repeated) "repeated-PC projection"))

(require
  (and
    (= _repeated-error:tag "DuplicatePitchClasses")
    (= _repeated-error:family "Quintal"))
  "generic projection reports the distinct-PC requirement later")

(bind
  repeated-q4
  (value-of
    (make-quartal-voiced-chord (array 0 12 24 36))
    "repeated-PC quartal carrier"))

(bind
  _repeated-q4-error
  (error-of
    (quartal-voiced-chord-to-pc-chord repeated-q4)
    "quartal duplicate projection"))

(require
  (and
    (= _repeated-q4-error:tag "DuplicatePitchClasses")
    (= _repeated-q4-error:family "Quartal"))
  "quartal projection reports its own family")

(bind
  _native-fourths
  (value-of
    (from-stacked-fourths-voiced 57 (array 5 5 5))
    "absolute fourths recipe"))

(require
  (same-array? _native-fourths:pitches (array 57 62 67 72))
  "root MIDI stays absolute")

(bind
  _repeated-recipe
  (value-of
    (from-stacked-fourths-voiced 48 (array 6 6 6))
    "physical 6/6/6 recipe"))

(require
  (same-array? _repeated-recipe:pitches (array 48 54 60 66))
  "legal physical recipe need not project to four PCs")

(bind
  repeated-recipe-projection
  (error-of
    (quartal-voiced-chord-to-pc-chord _repeated-recipe)
    "repeated recipe's own projection"))

(require
  (and
    (= repeated-recipe-projection:tag "DuplicatePitchClasses")
    (= repeated-recipe-projection:family "Quartal"))
  "the 6/6/6 carrier succeeds before its quartal projection rejects duplicates")

(bind
  absolute-twelve
  (value-of
    (from-stacked-fourths-voiced 12 (array 5 5 5))
    "absolute MIDI root 12"))

(require
  (same-array? absolute-twelve:pitches (array 12 17 22 27))
  "absolute MIDI root 12 remains distinct from pitch class 12")

(bind
  legacy-twelve-error
  (error-of (from-stacked-fourths 12 (array 5 5 5)) "legacy pitch-class root"))

(require
  (and
    (= legacy-twelve-error:tag "PitchClassOutOfRange")
    (= legacy-twelve-error:family "Quartal")
    (= legacy-twelve-error:pitchClass 12))
  "legacy pitch-class constructor still rejects root 12")

(bind
  input-before-step
  (error-of
    (from-stacked-fourths-voiced 250 (array 19 5 256))
    "byte validation before illegal recipe step"))

(require
  (and
    (= input-before-step:tag "InvalidInput")
    (= input-before-step:field "intervals[2]")
    (= input-before-step:value 256)
    (= input-before-step:expected "integer 0..255"))
  "recipe byte at input index 2 wins before illegal step 19")

(bind
  illegal-before-midi
  (error-of
    (from-stacked-fourths-voiced 250 (array 19 5 5))
    "illegal recipe before MIDI check"))

(require
  (and
    (= illegal-before-midi:tag "IllegalInterval")
    (= illegal-before-midi:family "Quartal")
    (= illegal-before-midi:interval 19))
  "byte-valid illegal step 19 wins before MIDI range")

(bind _canonical-map (new Map))

(_canonical-map:set (encode-voiced-chord physical) "generic")

(require
  (= (_canonical-map:get (encode-voiced-chord physical-copy)) "generic")
  "equal generic values share a canonical Map key")

(require
  (= (_canonical-map:get (encode-voiced-chord physical-sequence-copy)) "generic")
  "a fresh equal struct-sequence decode uses the generic canonical Map key")

(bind _canonical-quartal-map (new Map))

(_canonical-quartal-map:set (encode-quartal-voiced-chord marker) "quartal")

(require
  (=
    (_canonical-quartal-map:get (encode-quartal-voiced-chord _marker-copy))
    "quartal")
  "equal quartal values share their canonical Map key")

(require
  (=
    (_canonical-quartal-map:get
      (encode-quartal-voiced-chord marker-sequence-copy))
    "quartal")
  "a fresh equal struct-sequence decode uses the quartal canonical Map key")

(require
  (= (encode-voiced-chord physical) (encode-quartal-voiced-chord marker))
  "both model namespaces intentionally share the same physical wire shape")

(require
  (= (_canonical-map:get (encode-voiced-chord physical)) "generic")
  "generic Map namespace retains its own value")

(require
  (= (_canonical-quartal-map:get (encode-quartal-voiced-chord marker)) "quartal")
  "quartal Map namespace retains its own value")

(bind
  shifted
  (value-of (make-voiced-chord (array 60 66 73 81)) "shifted carrier"))

(require
  (not (voiced-chord-equal? physical shifted))
  "registered carriers shifted by an octave remain distinct")

(bind shifted-marker (quartal-voiced-chord-from-voiced shifted))

(require
  (not (quartal-voiced-chord-equal? marker shifted-marker))
  "quartal-tagged carriers shifted by an octave remain distinct")

(require
  (same-array?
    (voiced-chord-adjacent-intervals-upward physical)
    (voiced-chord-adjacent-intervals-upward shifted))
  "octave-shifted carriers preserve their adjacent gaps")

(require
  (same-array?
    (get
      (value-of (voiced-chord-to-pc-chord physical) "physical projection")
      "pcs")
    (get (value-of (voiced-chord-to-pc-chord shifted) "shifted projection") "pcs"))
  "octave-shifted carriers preserve pitch classes")

(require
  (= (_canonical-map:get (encode-voiced-chord shifted)) undefined)
  "the shifted registered carrier has a different generic key")

(require
  (not
    (=
      (encode-quartal-voiced-chord marker)
      (encode-quartal-voiced-chord (quartal-voiced-chord-from-voiced shifted))))
  "the shifted registered carrier has a different quartal key")

(console:log
  "OTH physical models and roots:"
  _q5-four:pitches
  _q4-four:pitches
  _asym-q5:pitch-classes-in-stack-order
  _asym-independent:pitch-classes-in-stack-order
  _asym-paired:pitch-classes-in-stack-order
  q4-error
  _native-fourths:pitches)
```

Run it with `lykn run --no-prompt examples/oth-voicings-and-roots.lykn`.

### Cyclic scales and finite fibers

`ChordScale` is an immutable `{tag:"ChordScale", pcs, steps}` value. Both four-number arrays and the containing record are frozen in returned values. `pcs` is the sorted set of four distinct pitch classes; `steps[i]` is the positive gap from `pcs[i]` to the next PC, including the wrap from the last PC to `pcs[0] + 12`. For CGDA, `[0,2,7,9]` has four cyclic gaps `[2,5,2,3]` summing to twelve. These are not the three open intervals of a quintal or quartal stack, nor the three physical gaps between MIDI voices.

| Public function | Signature | Behavior |
| --- | --- | --- |
| `make-chord-scale` | `(pcs) -> Result<ChordScale>` | Accept exactly four byte slots, check every byte before PC range/duplicate validation, then canonicalize the set. Wrong array shape is `InvalidInput(pcs, value, "array of 4 bytes")`; byte slots use `InvalidInput(pcs[i], value, "integer 0..255")`. |
| `chord-scale-equal?` | `(a, b) -> boolean` | Validate both complete scale values, then compare their canonical PCs. |
| `voiced-chord-to-chord-scale` | `(VoicedChord) -> Result<ChordScale>` | Project physical voices to the same unordered set as `voiced-chord-to-pc-chord`; repeated PCs fail with the full Quintal duplicate error. |
| `t1`, `t-minus1` | `(VoicedChord) -> Result<VoicedChord>` | Move every original MIDI voice to its cyclic successor or predecessor, checking the first out-of-range original voice before sorting the owned result. |
| `inversion-cycle` | `(VoicedChord) -> Result<VoicedChord[4]>` | Return the root plus three required upward moves; do not attempt a separate fourth move. |
| `l1-distance` | `(VoicedChord, VoicedChord) -> number` | Sum absolute differences of the four corresponding ascending physical ranks, after validating both operands. It does not project to pitch classes. |
| `t-quartal`, `t-quartal-reverse` | `(QuartalVoicedChord) -> Result<QuartalVoicedChord>` | The forward quartal operation follows the generic downward move; reverse follows upward. Both preserve full Quartal error payloads. |
| `quartal-inversion-cycle` | `(QuartalVoicedChord) -> Result<QuartalVoicedChord[4]>` | Return its root and three required predecessors, stopping before a separate fourth action. |
| `quartal-l1-distances` | `(QuartalVoicedChord) -> Result<number[4]>` | Measure the four cycle edges, with the last edge returning to the original root. |
| `encode-chord-scale`, `decode-chord-scale` | `(ChordScale) -> string`; `(text) -> Result<ChordScale>` | Use the canonical map `{"pcs":[0,2,7,9],"steps":[2,5,2,3]}` or exact struct sequence `[[0,2,7,9],[2,5,2,3]]`. Raw wire must already be sorted and carry the exact cached gaps. |
| `FIBER-CLASSES` | frozen `string[2]` | The passive vocabulary `ClassA` and `ClassB`; it does not classify a scale or compute graph membership. |

Programmatic construction accepts unsorted input and returns canonical order. Strict decoding rejects that same unsorted order and also rejects a forged same-sum cache such as `[3,4,2,3]`. Direct physical L1 accepts repeated-PC carriers: `[0,12,24,36]` against itself has distance `0`, and against `[12,24,36,48]` has distance `48`. Scale projection, actions, and cycles require four distinct PCs. For the CGDA root `[48,55,62,69]`, the four-member upward cycle is `[[48,55,62,69],[50,57,67,72],[55,60,69,74],[57,62,72,79]]`; the downward cycle is `[[48,55,62,69],[45,50,60,67],[43,48,57,62],[38,45,55,60]]`. Both cycle-cost lists close to the original root as `[12,12,12,36]`; the final `36` is not the next-forward edge cost `12`.

The value model adapts source getters to readable frozen fields, Rust `Copy` and borrow views to owned immutable copies, `Eq` to validated structural equality, and `Hash` to canonical within-model encoding. No `Ord` or `Display` promise is added for `ChordScale`; JSON keys provide a Map/Set adapter when structural identity is needed. `FiberClass` remains a pair of primitive strings with strict string/singleton wire forms, separate from the existing StackKind case conversion. A class value carries no computed classification.



For CGDA, the selected C3 quintal root is [48,55,62,69], while the paired quartal root selected from the same PC set is [57,62,67,72]. Wrapping the first pitch array in a QuartalVoicedChord marker only changes its family and is not the selected paired Q4 root. Keep those carriers distinct when checking paired root and closing-cost examples.

At the source boundary, ChordScale::new, pcs, and steps correspond to make-chord-scale and its frozen pcs/steps fields. The value behavior carries Rust Copy/Clone and borrow views into detached immutable snapshots, Eq into validated structural equality, Hash into canonical within-model encoding, and Serialize/Deserialize into the strict map/struct-sequence codec. Rust fiber::chord_scale maps to voiced-chord-to-chord-scale; the separate project operation is the existing VoicedChord::to_pc_chord / Lykn voiced-chord-to-pc-chord. t1, t_minus1, inversion_cycle, and l1_distance retain their source meanings; quartal wrappers map to the corresponding quartal::t_quartal, t_quartal_reverse, quartal_inversion_cycle, and quartal_l1_distances operations and shared physical types. No Ord or Display contract is implied.

The fixed four-slot ChordScale factory is a different ingress from the variable-cardinality make-pc-chord adapter: ChordScale shape failure is InvalidInput(pcs, value, "array of 4 bytes"), while PcChord retains its WrongCardinality source error.

Factory byte/shape validation reports InvalidInput with the original field/value; projection and movement source errors retain their complete family, voice, and signed MIDI pitch, including MidiPitchOutOfRange. Typed object misuse remains a TypeError channel (the message text is not a promise). The decoder distinguishes non-string or raw invalid Unicode input (InvalidInput, including the original text/value) from scalar-valid malformed schema, unsorted/duplicate PC arrays, or stale cache content (InvalidWire with the ChordScale target), without leaking source errors. The required JSON object field set and values are strict, while object key order is accepted; the encoder emits canonical `pcs` then `steps` order. For FiberClass, encoding and decoding receive the kind first; the canonical primitive strings and singleton-null forms are accepted for both values. StackKind keeps its separate case conversion. Native primitive ClassA/ClassB Map/Set keys differ from their quoted JSON text.

Higher-level graph/neighbour queries, computed classification, all-voicing claims, inversions and reversal verification remain Arc04 work; assignment remains Arc05. N01, forwarding declarations and any typed-facade claim remain unproved P06/Arc06 work, and Bitwig host compatibility still requires its sibling-owned host witness.

The complete public consumer below exercises both ChordScale wire forms, programmatic normalization versus strict wire rejection, finite up/down motion and stop boundaries, repeated-PC L1 versus projection errors, quartal direction and closing costs, canonical Map keys, and passive fiber vocabulary values. It imports only `music-theory` and checks every Result tag and own payload before reading it.

```lykn,run
(import
  "music-theory"
  (Ok
    Err
    make-pc-chord
    pc-chord-quintal-stack
    pc-stack-upward-intervals
    quintal-root
    quartal-root
    make-chord-scale
    chord-scale-equal?
    voiced-chord-to-chord-scale
    make-voiced-chord
    make-quartal-voiced-chord
    t1
    t-minus1
    inversion-cycle
    l1-distance
    t-quartal
    t-quartal-reverse
    quartal-inversion-cycle
    quartal-l1-distances
    encode-chord-scale
    decode-chord-scale
    encode-oth-vocabulary
    decode-oth-vocabulary))

(func
  take-ok
  :args
  (:object result :string label)
  :returns
  :any
  :body
  (if
    (or
      (not (Object:hasOwn result "tag"))
      (!= result:tag "Ok")
      (not (Object:hasOwn result "value")))
    (throw (new Error (template label " did not return Ok with own value"))))
  result:value)

(func
  take-error
  :args
  (:object result :string label)
  :returns
  :object
  :body
  (if
    (or
      (not (Object:hasOwn result "tag"))
      (!= result:tag "Err")
      (not (Object:hasOwn result "error")))
    (throw (new Error (template label " did not return Err with own error"))))
  result:error)

(func
  assert-pitches
  :args
  (:array actual :array expected :string label)
  :returns
  :void
  :body
  (if
    (or
      (!= actual:length expected:length)
      (!= (get actual 0) (get expected 0))
      (!= (get actual 1) (get expected 1))
      (!= (get actual 2) (get expected 2))
      (!= (get actual 3) (get expected 3)))
    (throw
      (new
        Error
        (template
          label
          " expected "
          (JSON:stringify expected)
          " got "
          (JSON:stringify actual)))))
  null)

(bind chord (take-ok (make-pc-chord (array 9 0 7 2)) "unordered PC set"))

(assert-pitches chord:pcs (array 0 2 7 9) "unordered PC set")

(bind stack (pc-chord-quintal-stack chord))

(if
  (= stack null)
  (throw (new Error "this example set has no selected quintal stack")))

(assert-pitches
  stack:pitch-classes-in-stack-order
  (array 0 7 2 9)
  "selected Q5 stack")

(assert-pitches
  (pc-stack-upward-intervals stack)
  (array 7 7 7)
  "three open stack intervals")

(bind scale (take-ok (make-chord-scale (array 9 0 7 2)) "ChordScale factory"))

(assert-pitches scale:pcs (array 0 2 7 9) "canonical scale PCs")

(assert-pitches scale:steps (array 2 5 2 3) "four cyclic scale gaps")

(bind root (take-ok (quintal-root chord 3) "scientific C3 quintal root"))

(assert-pitches root:pitches (array 48 55 62 69) "C3 quintal root")

(bind octave-four (take-ok (quintal-root chord 4) "scientific C4 quintal root"))

(assert-pitches octave-four:pitches (array 60 67 74 81) "C4 is MIDI 60")

(if
  (not
    (chord-scale-equal?
      scale
      (take-ok (voiced-chord-to-chord-scale root) "physical projection")))
  (throw (new Error "the set and physical projection should agree")))

(bind up (take-ok (inversion-cycle root) "root plus three upward moves"))

(assert-pitches (get (get up 0) "pitches") (array 48 55 62 69) "U0")

(assert-pitches (get (get up 1) "pitches") (array 50 57 67 72) "U1")

(assert-pitches (get (get up 2) "pitches") (array 55 60 69 74) "U2")

(assert-pitches (get (get up 3) "pitches") (array 57 62 72 79) "U3")

(bind down-root (take-ok (make-voiced-chord (array 48 55 62 69)) "downward root"))

(bind down (array down-root (take-ok (t-minus1 down-root) "down 1") null null))

(Reflect:set down 2 (take-ok (t-minus1 (get down 1)) "down 2"))

(Reflect:set down 3 (take-ok (t-minus1 (get down 2)) "down 3"))

(assert-pitches (get (get down 0) "pitches") (array 48 55 62 69) "D0")

(assert-pitches (get (get down 1) "pitches") (array 45 50 60 67) "D1")

(assert-pitches (get (get down 2) "pitches") (array 43 48 57 62) "D2")

(assert-pitches (get (get down 3) "pitches") (array 38 45 55 60) "D3")

(bind u4 (take-ok (t1 (get up 3)) "unused U4 action"))

(bind d4 (take-ok (t-minus1 (get down 3)) "unused D4 action"))

(assert-pitches u4:pitches (array 60 67 74 81) "U4 is root plus 12")

(assert-pitches d4:pitches (array 36 43 50 57) "D4 is root minus 12")

(if
  (!= (l1-distance (get up 3) u4) 12)
  (throw (new Error "next forward action costs 12")))

(if
  (!= (l1-distance (get up 3) root) 36)
  (throw (new Error "cycle closure to original root costs 36")))

(bind selected-q4-root (take-ok (quartal-root chord 3) "selected paired Q4 root"))

(assert-pitches
  selected-q4-root:pitches
  (array 57 62 67 72)
  "paired Q4 root at C3")

(bind
  costs
  (take-ok
    (quartal-l1-distances selected-q4-root)
    "paired-root closed quartal costs"))

(assert-pitches costs (array 12 12 12 36) "paired Q4 closing costs")

(bind canonical (take-ok (make-chord-scale (array 0 2 7 9)) "canonical scale"))

(bind wire (encode-chord-scale canonical))

(bind _map-copy (take-ok (decode-chord-scale wire) "ChordScale map wire"))

(bind
  _sequence-copy
  (take-ok
    (decode-chord-scale "[[0,2,7,9],[2,5,2,3]]")
    "ChordScale struct sequence"))

(if
  (not (chord-scale-equal? _map-copy _sequence-copy))
  (throw (new Error "both strict wire forms should agree")))

(bind
  _unsorted-error
  (take-error
    (decode-chord-scale "{\"pcs\":[9,0,7,2],\"steps\":[2,5,2,3]}")
    "unsorted raw wire"))

(if
  (or
    (!= _unsorted-error:tag "InvalidWire")
    (!= _unsorted-error:target "ChordScale"))
  (throw (new Error "raw unsorted wire has the exact ChordScale wire error")))

(bind
  _factory-copy
  (take-ok (make-chord-scale (array 9 0 7 2)) "unsorted factory"))

(assert-pitches
  _factory-copy:pcs
  (array 0 2 7 9)
  "programmatic factory canonicalizes")

(assert-pitches
  _factory-copy:steps
  (array 2 5 2 3)
  "programmatic factory derives all gaps")

(bind
  edge
  (take-ok (make-voiced-chord (array 108 110 113 116)) "upward boundary root"))

(bind
  edge-cycle
  (take-ok (inversion-cycle edge) "required upward four-member cycle"))

(bind
  _edge-error
  (take-error (t1 (get edge-cycle 3)) "separate unused fourth action"))

(if
  (!= _edge-error:tag "MidiPitchOutOfRange")
  (throw (new Error "the unused fourth action has a full range error")))

(if
  (or
    (!= _edge-error:family "Quintal")
    (!= _edge-error:voice 3)
    (!= _edge-error:pitch 128))
  (throw (new Error "the cycle stops before Quintal voice 3 reaches 128")))

(bind
  high-cycle-root
  (take-ok (make-voiced-chord (array 120 122 124 126)) "high cycle root"))

(bind
  high-cycle-error
  (take-error (inversion-cycle high-cycle-root) "high-cycle first required move"))

(if
  (or
    (!= high-cycle-error:tag "MidiPitchOutOfRange")
    (!= high-cycle-error:family "Quintal")
    (!= high-cycle-error:voice 3)
    (!= high-cycle-error:pitch 132))
  (throw (new Error "high cycle preserves the first full Quintal error")))

(bind
  q-edge
  (take-ok
    (make-quartal-voiced-chord (array 11 15 17 19))
    "quartal boundary root"))

(bind
  q-cycle
  (take-ok (quartal-inversion-cycle q-edge) "required quartal four-member cycle"))

(bind
  _q-error
  (take-error (t-quartal (get q-cycle 3)) "separate unused quartal action"))

(if
  (or
    (!= _q-error:tag "MidiPitchOutOfRange")
    (!= _q-error:family "Quartal")
    (!= _q-error:voice 0)
    (!= _q-error:pitch -1))
  (throw (new Error "the quartal cycle stops before the unused fourth action")))

(bind
  non-oth
  (take-ok (make-voiced-chord (array 48 49 50 51)) "non-OTH physical carrier"))

(bind _non-oth-up (take-ok (t1 non-oth) "non-OTH successor"))

(assert-pitches _non-oth-up:pitches (array 49 50 51 60) "non-OTH finite action")

(bind
  repeated
  (take-ok (make-voiced-chord (array 0 12 24 36)) "repeated-PC physical carrier"))

(if
  (!= (l1-distance repeated repeated) 0)
  (throw (new Error "direct L1 does not project pitch classes")))

(bind _repeated-error (take-error (t1 repeated) "projection-dependent action"))

(if
  (or
    (!= _repeated-error:tag "DuplicatePitchClasses")
    (!= _repeated-error:family "Quintal"))
  (throw (new Error "scale action requires four distinct pitch classes")))

(bind
  _repeated-down-error
  (take-error (t-minus1 repeated) "repeated-PC predecessor"))

(if
  (or
    (!= _repeated-down-error:tag "DuplicatePitchClasses")
    (!= _repeated-down-error:family "Quintal"))
  (throw
    (new Error "projection-dependent predecessor preserves full family error")))

(bind
  _repeated-cycle-error
  (take-error (inversion-cycle repeated) "repeated-PC cycle"))

(if
  (or
    (!= _repeated-cycle-error:tag "DuplicatePitchClasses")
    (!= _repeated-cycle-error:family "Quintal"))
  (throw (new Error "projection-dependent cycle preserves full family error")))

(bind
  _paired
  (take-ok (make-voiced-chord (array 12 24 36 48)) "paired repeated-PC carrier"))

(assert-pitches _paired:pitches (array 12 24 36 48) "paired repeated-PC carrier")

(if
  (!= (l1-distance repeated _paired) 48)
  (throw (new Error "L1 compares corresponding physical ranks")))

(bind
  repeated-quartal
  (take-ok
    (make-quartal-voiced-chord (array 0 12 24 36))
    "repeated-PC quartal carrier"))

(bind
  _q-repeated-error
  (take-error
    (quartal-l1-distances repeated-quartal)
    "quartal projection-dependent costs"))

(if
  (or
    (!= _q-repeated-error:tag "DuplicatePitchClasses")
    (!= _q-repeated-error:family "Quartal"))
  (throw (new Error "quartal projection reports its full duplicate family")))

(bind
  quartal-root-value
  (take-ok (make-quartal-voiced-chord (array 48 55 62 69)) "quartal marker"))

(bind
  _quartal-down
  (take-ok (t-quartal quartal-root-value) "quartal predecessor"))

(assert-pitches
  _quartal-down:pitches
  (array 45 50 60 67)
  "same-seed marker quartal forward")

(bind
  _quartal-up
  (take-ok (t-quartal-reverse quartal-root-value) "quartal reverse"))

(assert-pitches
  _quartal-up:pitches
  (array 50 57 67 72)
  "same-seed marker quartal reverse")

(bind
  class-a
  (take-ok
    (decode-oth-vocabulary "FiberClass" "{\"ClassA\":null}")
    "passive ClassA wire"))

(bind
  class-b
  (take-ok
    (decode-oth-vocabulary "FiberClass" "\"ClassB\"")
    "passive ClassB wire"))

(if
  (!=
    (take-ok (decode-oth-vocabulary "FiberClass" "\"ClassA\"") "ClassA string")
    class-a)
  (throw (new Error "ClassA string and singleton-null forms agree")))

(if
  (!=
    (take-ok
      (decode-oth-vocabulary "FiberClass" "{\"ClassB\":null}")
      "ClassB singleton")
    class-b)
  (throw (new Error "ClassB string and singleton-null forms agree")))

(for-of
  value
  (array class-a class-b)
  (bind encoded (encode-oth-vocabulary "FiberClass" value))
  (bind native-map (new Map))
  (native-map:set value "native primitive")
  (if
    (!= (native-map:get value) "native primitive")
    (throw (new Error "native primitive Map key is retrievable")))
  (if
    (native-map:has encoded)
    (throw (new Error "quoted wire text is a different Map key")))
  (bind native-set (new Set))
  (native-set:add value)
  (if
    (not (native-set:has value))
    (throw (new Error "native primitive Set key is retrievable")))
  (if
    (native-set:has encoded)
    (throw (new Error "quoted wire text is a different Set key"))))

(if
  (!=
    class-a
    (take-ok
      (decode-oth-vocabulary
        "FiberClass"
        (encode-oth-vocabulary "FiberClass" class-a))
      "ClassA native round trip"))
  (throw (new Error "ClassA wire/native primitive value differs")))

(if (!= class-b "ClassB") (throw (new Error "ClassB is a primitive string")))

(bind mutable-pitches (array 48 55 62 69))

(bind
  mutable-root
  (obj :tag "VoicedChord" :pitches mutable-pitches :extra "retained"))

(bind
  mutable-cycle
  (take-ok (inversion-cycle mutable-root) "mutable caller cycle"))

(if
  (or
    (Object:isFrozen mutable-root)
    (Object:isFrozen mutable-pitches)
    (Object:is (get (get mutable-cycle 0) "pitches") mutable-pitches)
    (not (Object:isFrozen (get mutable-cycle 0)))
    (not (Object:isFrozen (get (get mutable-cycle 0) "pitches"))))
  (throw (new Error "cycle copies mutable input into a detached frozen root")))

(Reflect:set mutable-pitches 0 0)

(assert-pitches
  (get (get mutable-cycle 0) "pitches")
  (array 48 55 62 69)
  "detached returned root after caller mutation")

(bind _canonical-map (new Map))

(_canonical-map:set (encode-chord-scale canonical) "canonical scale")

(if
  (!=
    (_canonical-map:get
      (encode-chord-scale (take-ok (decode-chord-scale wire) "fresh equal scale")))
    "canonical scale")
  (throw (new Error "canonical within-model key should retrieve the map value")))

(console:log
  (obj
    :scale
    scale
    :upward
    up
    :downward
    down
    :closed-quartal-costs
    costs
    :class-a
    class-a
    :class-b
    class-b))
```

Run it with `lykn run --no-prompt examples/oth-cyclic-fibers.lykn`.

## Pitch-class sets and set classes

A pitch-class set records which classes occur, with sorted unique classes in
`pcs`. The factory accepts integer bytes 0..255, reduces them modulo 12, and
returns an owned frozen value in an Ok/Err result. It accepts any array length.
A PcChord instead requires four distinct classes in 0..11. A selected stack
orders those classes by fifths or fourths, a voiced chord retains finite pitches
and register, and a chord scale retains cyclic gaps. The example follows
CGDA through each view.

The normal form chooses a rotation by span and then the complete successive
offsets from its first class, with the starting class breaking a tie. Prime
form compares transposed normal forms of the set and its inversion. The
six-entry interval vector counts unordered pairs by interval class 1..6.
Forte lookup covers the 41 source trichord and tetrachord labels and returns
null for other classes. Major and minor triads can share a prime form while
their written chords differ. Z-related sets can share a vector without sharing
a prime form.

`make-pitch-class-set(pitches)` returns a Result. The direct queries
`pitch-class-set-equal?(a, b)`, `pitch-class-set-size(set)`,
`pitch-class-set-empty?(set)`, and `pitch-class-set-contains?(set, byte)`
return a boolean, number, boolean, and boolean respectively. The byte
operations `transpose-pitch-class-set(set, byte)` and
`invert-pitch-class-set(set, byte)` return owned sets. The normal, prime,
and vector functions above are named `pitch-class-set-normal-form(set)`,
`pitch-class-set-prime-form(set)`, and `pitch-class-set-interval-vector(set)`
and return frozen arrays. `pitch-class-set-forte-number(set)` returns a
string or null. Invalid direct arguments throw TypeError. Valid values may be
copied structurally. Returned arrays and sets are detached and frozen.

`encode-pitch-class-set(set)` returns canonical JSON text.
`decode-pitch-class-set(text)` returns a Result with a set or a wire error.
The factory requires an Array with own entries and validates every byte
before reducing or deduplicating. Invalid input returns InvalidInput with
field pitches or pitches[i], the original value, and expected array or integer
0..255 respectively. Invalid arguments to direct typed operations throw
TypeError with assertions enabled or stripped.

The decoder accepts an object with a required pcs array or the one-element
sequence containing that array. A non-string input or a raw unpaired UTF-16
surrogate returns InvalidInput for text, with expected string or Unicode scalar
string respectively. Scalar-valid text with malformed JSON or invalid wire
data returns InvalidWire with target PitchClassSet. Known duplicate pcs keys,
including escaped spellings, fail. Unknown object fields are ignored after JSON
validation. Wire integers must use integer lexemes in 0..11, excluding -0,
decimal and exponent forms. A direct input of 12 reduces to 0 while wire 12
fails. Duplicates within pcs are normalized. Canonical
encoded text can serve as a Map key for separately constructed equal sets.
The Lykn value provides its tag and pcs fields and the named operations above.
The Rust reference derives Debug, Clone, PartialEq, Eq and Serde for this
value. No Hash, Ord, Display or Default API is provided here.

The runnable example uses the public package. Native compilation and Deno
execution do not establish Bitwig host compatibility or package publication.

```lykn,run
(import
  "music-theory"
  (make-pitch-class-set
    pitch-class-set-equal?
    pitch-class-set-size
    pitch-class-set-empty?
    pitch-class-set-contains?
    transpose-pitch-class-set
    invert-pitch-class-set
    pitch-class-set-normal-form
    pitch-class-set-prime-form
    pitch-class-set-interval-vector
    pitch-class-set-forte-number
    encode-pitch-class-set
    decode-pitch-class-set
    make-pc-chord
    pc-chord-quintal-stack
    pc-stack-upward-intervals
    quintal-root
    make-chord-scale
    make-pitch
    make-chord
    chord-pitch-classes
    chord-equal?))

(func
  take-ok
  :args
  (:object result :string label)
  :returns
  :any
  :body
  (if
    (or
      (not (Object:hasOwn result "tag"))
      (!= result:tag "Ok")
      (not (Object:hasOwn result "value")))
    (throw (new Error (template label " did not return Ok with own value"))))
  result:value)

(func
  take-error
  :args
  (:object result :string label)
  :returns
  :object
  :body
  (if
    (or
      (not (Object:hasOwn result "tag"))
      (!= result:tag "Err")
      (not (Object:hasOwn result "error")))
    (throw (new Error (template label " did not return Err with own error"))))
  result:error)

(func
  expect
  :args
  (:any actual :any expected :string label)
  :returns
  :void
  :body
  (if
    (!= (JSON:stringify actual) (JSON:stringify expected))
    (throw
      (new
        Error
        (template
          label
          " expected "
          (JSON:stringify expected)
          " got "
          (JSON:stringify actual)))))
  null)

(bind raw (array 0 7 2 9 12 255))

(bind normalized (take-ok (make-pitch-class-set raw) "normalize bytes"))

(expect normalized:pcs (array 0 2 3 7 9) "modulo and deduplication")

(expect (Reflect:set raw 0 11) true "caller remains writable")

(expect (get raw 0) 11 "caller mutation")

(expect (Object:isFrozen raw) false "caller remains unfrozen")

(expect normalized:pcs (array 0 2 3 7 9) "owned snapshot")

(expect (pitch-class-set-size normalized) 5 "size")

(expect (pitch-class-set-empty? normalized) false "nonempty")

(expect (pitch-class-set-contains? normalized 255) true "byte membership")

(bind cgda (take-ok (make-pitch-class-set (array 0 7 2 9)) "CGDA set"))

(expect cgda:pcs (array 0 2 7 9) "unordered set")

(expect (pitch-class-set-normal-form cgda) (array 7 9 0 2) "normal order")

(expect (pitch-class-set-prime-form cgda) (array 0 2 5 7) "prime form")

(expect
  (pitch-class-set-interval-vector cgda)
  (array 0 2 1 0 3 0)
  "interval vector")

(bind label (pitch-class-set-forte-number cgda))

(if (= label null) (throw (new Error "CGDA has no Forte number")))

(expect label "4-23" "Forte number")

(bind pc-chord (take-ok (make-pc-chord (array 0 7 2 9)) "four distinct PCs"))

(bind stack (pc-chord-quintal-stack pc-chord))

(if (= stack null) (throw (new Error "CGDA has no quintal stack")))

(expect stack:pitch-classes-in-stack-order (array 0 7 2 9) "fifths order")

(expect (pc-stack-upward-intervals stack) (array 7 7 7) "stack intervals")

(bind voiced (take-ok (quintal-root pc-chord 4) "C4 quintal root"))

(expect voiced:pitches (array 60 67 74 81) "registered pitches")

(bind scale (take-ok (make-chord-scale (array 0 7 2 9)) "cyclic scale"))

(expect scale:steps (array 2 5 2 3) "cyclic gaps")

(bind c (take-ok (make-pitch "C" 0) "C spelling"))

(bind
  major
  (take-ok (make-chord (obj :root c :quality "Major" :number "Triad")) "C major"))

(bind
  minor
  (take-ok (make-chord (obj :root c :quality "Minor" :number "Triad")) "C minor"))

(bind
  major-set
  (take-ok (make-pitch-class-set (chord-pitch-classes major)) "major PCs"))

(bind
  minor-set
  (take-ok (make-pitch-class-set (chord-pitch-classes minor)) "minor PCs"))

(expect (chord-equal? major minor) false "written chords differ")

(expect
  (pitch-class-set-prime-form major-set)
  (pitch-class-set-prime-form minor-set)
  "shared prime")

(bind tie (take-ok (make-pitch-class-set (array 0 1 5 6 8)) "deep tie"))

(expect
  (pitch-class-set-normal-form tie)
  (array 5 6 8 0 1)
  "whole-offset normal order")

(expect (pitch-class-set-prime-form tie) (array 0 1 3 7 8) "prime of deep tie")

(bind za (take-ok (make-pitch-class-set (array 0 1 4 6)) "Z first"))

(bind zb (take-ok (make-pitch-class-set (array 0 1 3 7)) "Z second"))

(expect (pitch-class-set-interval-vector za) (array 1 1 1 1 1 1) "Z vector")

(expect (pitch-class-set-interval-vector zb) (array 1 1 1 1 1 1) "other Z vector")

(bind za-label (pitch-class-set-forte-number za))

(bind zb-label (pitch-class-set-forte-number zb))

(if
  (or (= za-label null) (= zb-label null))
  (throw (new Error "Missing Z labels")))

(expect za-label "4-z15" "first Z class")

(expect zb-label "4-z29" "second Z class")

(bind edge (take-ok (make-pitch-class-set (array 0 11)) "byte edge"))

(bind t255 (transpose-pitch-class-set edge 255))

(bind i255 (invert-pitch-class-set edge 255))

(expect t255:pcs (array 2 3) "T255")

(expect i255:pcs (array 3 4) "I255")

(bind direct (take-ok (make-pitch-class-set (array 12)) "direct modulo"))

(expect direct:pcs (array 0) "direct 12")

(bind
  rejected
  (take-error (decode-pitch-class-set "{\"pcs\":[12]}") "wire range"))

(expect
  rejected
  (obj :tag "InvalidWire" :target "PitchClassSet")
  "wire rejects 12")

(bind
  from-map
  (take-ok (decode-pitch-class-set "{\"pcs\":[7,0,7,2],\"ignored\":true}") "map"))

(bind from-sequence (take-ok (decode-pitch-class-set "[[7,0,7,2]]") "sequence"))

(expect from-map:pcs (array 0 2 7) "map normalization")

(expect (pitch-class-set-equal? from-map from-sequence) true "sequence agrees")

(expect (encode-pitch-class-set from-map) "{\"pcs\":[0,2,7]}" "canonical wire")

(bind index (new Map))

(index:set (encode-pitch-class-set from-map) "same set")

(bind fresh (take-ok (make-pitch-class-set (array 7 2 0)) "fresh equal"))

(expect (index:get (encode-pitch-class-set fresh)) "same set" "canonical map key")

(console:log "Pitch-class set analysis completed")
```

## Diatonic context and compatible scales

`common-tones(a, b)` returns pitches from the first array whose pitch
classes occur in the second. It preserves the first array's spelling,
order and repetitions. Both arrays must be dense and contain valid pitches.

`diatonic-triads(tonic, mode)` and `diatonic-sevenths(tonic, mode)` return
seven ordered reports for Ionian, Dorian, Phrygian, Lydian, Mixolydian,
Aeolian and Locrian. Other valid modes return an empty array. The first
root retains the supplied spelling, including unusual accidentals. Later
roots follow the key-signature spelling policy. Chords use octave 4 and
inversion 0. `compatible-scales(chord)` returns frozen [tonic, mode] pairs
in increasing scale-size order, retaining the source scan order within ties.
It tests pitch-class containment and makes no claim about harmonic function.

`make-diatonic-chord(options)` returns a Result. Supply all five own fields
`degree`, `root`, `quality`, `number` and `chord`. Degree is an integer
byte from 0 through 255. The other fields are a Pitch, ChordQuality,
ChordNumber and complete Chord. These are independent passive fields, even
when they disagree. The factory returns InvalidInput for the first invalid
field, with \`field\`, \`value\` and \`expected\` identifying the original
offending value and its required domain. It copies the known fields and
freezes the returned value without freezing the caller or the offending
value. Generated reports use degrees 1 through 7.

`diatonic-chord-equal?(a, b)` compares all five fields, including the
complete nested chord. The source derives Debug, Clone, PartialEq and
Serde. Lykn exposes readable frozen values, owned copies, explicit equality
and the wire functions. Canonical wire text also serves as a within-model
Map key. Typed queries and encoders throw TypeError for malformed values
in both normal and assertion-stripped builds.

`encode-diatonic-chord(report)` returns compact JSON with fields in the
order degree, root, quality, number, chord. `decode-diatonic-chord(text)`
returns a Result and accepts the five-field object or exact five-slot
sequence. Unknown outer fields are ignored and duplicate known fields
reject after decoding their key spellings, including escaped aliases.
Ignored values must still be valid JSON. Their numbers and escaped strings
remain opaque, while every consumed key must be a Unicode scalar string.
Unit enums accept strings or singleton-null objects. The nested Chord
retains its strict field, interval-cache and inversion checks. Degree
requires an integer JSON lexeme from 0 through 255. Negative zero, decimal
and exponent forms reject even when numerically integral.

A non-string input returns InvalidInput with field \`text\` and expected
\`string\`. A raw unpaired UTF-16 surrogate returns the same field with
expected \`Unicode scalar string\`. Both retain the original input value.
Malformed or invalid wire data returns InvalidWire with target
DiatonicChord. A wire degree of 256 rejects, while 255 is valid.

The complete task below combines the new functions with core chords,
general set analysis and an OTH pitch-class chord.

```lykn,run
(import
  "music-theory"
  (make-pitch
    chord-pitch-classes
    make-pitch-class-set
    pitch-class-set-forte-number
    make-pc-chord
    common-tones
    diatonic-triads
    diatonic-sevenths
    compatible-scales
    make-diatonic-chord
    diatonic-chord-equal?
    encode-diatonic-chord
    decode-diatonic-chord))

(func
  take-ok
  :args
  (:object result :string label)
  :returns
  :any
  :body
  (if
    (or
      (not (Object:hasOwn result "tag"))
      (!= result:tag "Ok")
      (not (Object:hasOwn result "value")))
    (throw (new Error (template label " expected Ok with own value"))))
  result:value)

(func
  take-error
  :args
  (:object result :string label)
  :returns
  :object
  :body
  (if
    (or
      (not (Object:hasOwn result "tag"))
      (!= result:tag "Err")
      (not (Object:hasOwn result "error")))
    (throw (new Error (template label " expected Err with own error"))))
  result:error)

(func
  expect
  :args
  (:any actual :any expected :string label)
  :returns
  :void
  :body
  (if
    (!= (JSON:stringify actual) (JSON:stringify expected))
    (throw (new Error (template label " did not match"))))
  null)

(func
  roots
  :args
  (:array reports)
  :returns
  :array
  :body
  (bind rows (array))
  (for-of
    report
    reports
    (rows:push (array report:root:letter report:root:accidental)))
  rows)

(func
  kinds
  :args
  (:array reports)
  :returns
  :array
  :body
  (bind rows (array))
  (for-of
    report
    reports
    (rows:push (array report:degree report:quality report:number)))
  rows)

(bind c (take-ok (make-pitch "C" 0) "C"))

(bind cb (take-ok (make-pitch "C" -1) "C flat"))

(bind b (take-ok (make-pitch "B" 0) "B"))

(bind a (take-ok (make-pitch "A" 0) "A"))

(bind common (common-tones (array cb a b cb) (array b)))

(expect common (array cb b cb) "first spelling and repeated common tones")

(bind triads (diatonic-triads c "Ionian"))

(bind sevenths (diatonic-sevenths c "Ionian"))

(expect
  (kinds triads)
  (array
    (array 1 "Major" "Triad")
    (array 2 "Minor" "Triad")
    (array 3 "Minor" "Triad")
    (array 4 "Major" "Triad")
    (array 5 "Major" "Triad")
    (array 6 "Minor" "Triad")
    (array 7 "Diminished" "Triad"))
  "C Ionian triads")

(expect
  (kinds sevenths)
  (array
    (array 1 "Major" "MajorSeventh")
    (array 2 "Minor" "Seventh")
    (array 3 "Minor" "Seventh")
    (array 4 "Major" "MajorSeventh")
    (array 5 "Dominant" "Seventh")
    (array 6 "Minor" "Seventh")
    (array 7 "HalfDiminished" "Seventh"))
  "C Ionian sevenths")

(for-of
  report
  (array 1 2 3 4 5 6 7)
  (bind triad (get triads (- report 1)))
  (bind seventh (get sevenths (- report 1)))
  (expect triad:chord:root triad:root "triad root")
  (expect seventh:chord:root seventh:root "seventh root")
  (expect
    (array triad:chord:octave triad:chord:inversion)
    (array 4 0)
    "triad register")
  (expect
    (array seventh:chord:octave seventh:chord:inversion)
    (array 4 0)
    "seventh register"))

(bind cs (take-ok (make-pitch "C" 1) "C sharp"))

(bind unusual (take-ok (make-pitch "C" 13) "raw tonic"))

(expect
  (roots (diatonic-triads cs "Ionian"))
  (array
    (array "C" 1)
    (array "D" 1)
    (array "E" 1)
    (array "F" 1)
    (array "G" 1)
    (array "A" 1)
    (array "B" 1))
  "C sharp spelling")

(expect
  (roots (diatonic-sevenths unusual "Ionian"))
  (array
    (array "C" 13)
    (array "E" -1)
    (array "F" 0)
    (array "G" -1)
    (array "A" -1)
    (array "B" -1)
    (array "C" 0))
  "raw tonic spelling")

(expect (diatonic-triads c "HarmonicMinor") (array) "non-diatonic mode")

(bind major (get triads 0))

(bind pcs (chord-pitch-classes (get major "chord")))

(bind set (take-ok (make-pitch-class-set pcs) "pitch class set"))

(expect (pitch-class-set-forte-number set) "3-11" "Forte label")

(bind
  EXPECTED-40
  (array
    (array "C" 0 "PentatonicMajor")
    (array "A" 0 "PentatonicMinor")
    (array "A" 0 "Blues")
    (array "C" 0 "Ionian")
    (array "C" 0 "Lydian")
    (array "C" 0 "Mixolydian")
    (array "D" 0 "Dorian")
    (array "D" 0 "Mixolydian")
    (array "D" 0 "Aeolian")
    (array "E" 0 "Phrygian")
    (array "E" 0 "Aeolian")
    (array "E" 0 "Locrian")
    (array "E" 0 "HarmonicMinor")
    (array "F" 0 "Ionian")
    (array "F" 0 "Lydian")
    (array "F" 0 "HarmonicMinor")
    (array "F" 0 "MelodicMinor")
    (array "F" 1 "Locrian")
    (array "G" 0 "Ionian")
    (array "G" 0 "Dorian")
    (array "G" 0 "Mixolydian")
    (array "G" 0 "MelodicMinor")
    (array "A" 0 "Dorian")
    (array "A" 0 "Phrygian")
    (array "A" 0 "Aeolian")
    (array "A" 1 "Lydian")
    (array "B" 0 "Phrygian")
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

(func
  pair-rows
  :args
  (:array pairs)
  :returns
  :array
  :body
  (bind rows (array))
  (for-of
    pair
    pairs
    (bind tonic (get pair 0))
    (rows:push (array tonic:letter tonic:accidental (get pair 1))))
  rows)

(bind scales (compatible-scales (get major "chord")))

(expect (pair-rows scales) EXPECTED-40 "ordered compatible scales")

(bind first-seventh (get sevenths 0))

(bind seventh-pcs (chord-pitch-classes (get first-seventh "chord")))

(bind
  pc-chord
  (take-ok (make-pc-chord seventh-pcs) "four distinct pitch classes"))

(expect (get pc-chord "pcs") (array 0 4 7 11) "seventh pitch classes")

(bind caller-root (obj :tag "Pitch" :letter "C" :accidental 1))

(bind
  options
  (obj
    :degree
    255
    :root
    caller-root
    :quality
    "Suspended4"
    :number
    "Thirteenth"
    :chord
    (get major "chord")))

(bind passive (take-ok (make-diatonic-chord options) "passive report"))

(bind canonical (encode-diatonic-chord passive))

(bind decoded (take-ok (decode-diatonic-chord canonical) "map report"))

(bind
  sequence
  "[255,[\"C\",1],{\"Suspended4\":null},\"Thirteenth\",[[\"C\",0],4,[[4,\"Major\",\"Third\",null],[3,\"Minor\",\"Third\",null]],\"Major\",\"Triad\",0]]")

(bind from-sequence (take-ok (decode-diatonic-chord sequence) "sequence report"))

(expect (diatonic-chord-equal? passive decoded) true "map equality")

(expect (diatonic-chord-equal? passive from-sequence) true "sequence equality")

(expect decoded:degree 255 "full byte degree")

(expect decoded:quality "Suspended4" "passive quality")

(expect decoded:chord:quality "Major" "independent chord quality")

(expect (encode-diatonic-chord from-sequence) canonical "canonical wire")

(bind
  failure
  (take-error
    (decode-diatonic-chord (canonical:replace "\"degree\":255" "\"degree\":256"))
    "degree 256"))

(expect failure (obj :tag "InvalidWire" :target "DiatonicChord") "wire error")

(bind index (new Map))

(expect (instanceof index Map) true "canonical map")

(index:set canonical "same report")

(expect (index:get (encode-diatonic-chord decoded)) "same report" "canonical key")

(expect (Object:isFrozen caller-root) false "caller remains mutable")

(expect (Reflect:set caller-root "accidental" 2) true "caller writable")

(expect caller-root:accidental 2 "caller changed")

(expect passive:root:accidental 1 "detached root")

(expect (encode-diatonic-chord passive) canonical "detached wire")

(func
  check-ionian
  :args
  (:array reports :array steps)
  :returns
  :void
  :body
  (bind letters (array "C" "D" "E" "F" "G" "A" "B"))
  (for-of
    (array i letter)
    (letters:entries)
    (bind report (get reports i))
    (bind chord report:chord)
    (expect report:tag "DiatonicChord" "report tag")
    (expect report:degree (+ i 1) "degree")
    (expect
      (array report:root:tag report:root:letter report:root:accidental)
      (array "Pitch" letter 0)
      "root")
    (expect
      (array chord:tag chord:quality chord:number chord:octave chord:inversion)
      (array "Chord" report:quality report:number 4 0)
      "chord metadata")
    (expect
      (array chord:root:tag chord:root:letter chord:root:accidental)
      (array "Pitch" letter 0)
      "chord root")
    (bind expected (get steps i))
    (expect chord:intervals:length expected:length "interval count")
    (for-of
      (array j step)
      (expected:entries)
      (bind interval (get chord:intervals j))
      (expect
        (array
          interval:tag
          interval:semitone-count
          interval:quality
          interval:number
          interval:step)
        (array "Interval" step (? (= step 4) "Major" "Minor") "Third" null)
        "complete interval"))))

(check-ionian
  triads
  (array
    (array 4 3)
    (array 3 4)
    (array 3 4)
    (array 4 3)
    (array 4 3)
    (array 3 4)
    (array 3 3)))

(check-ionian
  sevenths
  (array
    (array 4 3 4)
    (array 3 4 3)
    (array 3 4 3)
    (array 4 3 4)
    (array 4 3 3)
    (array 3 4 3)
    (array 3 3 4)))

(console:log "Diatonic context completed")
```


## Harmonic labels and pivots

`roman-numeral(tonic, mode, chord)` returns a RomanNumeral or null. It finds the first matching root pitch class and labels the supplied chord quality and number. A C minor triad in C Ionian is therefore `i` even though E flat is outside the key. Diminished triads and sevenths use ° and °7, half-diminished sevenths use ø7, and augmented triads and sevenths use + and +7. Other numbers use 7, Δ7, 9, 11, 13 or no suffix.

`secondary-dominant(tonic, mode, chord)` returns a SecondaryDominant or null. Only Major and Dominant qualities qualify. The root must be seven semitones above a diatonic target other than degree 1. Only Seventh and Ninth add a suffix. D major seventh in C is `V/V`, and F sharp with Major quality and number Seventh is `V7/vii`. The target retains its complete diatonic chord. No subsequent resolution is implied.

`pivot-chords(tonicA, modeA, tonicB, modeB)` returns a frozen array of PivotChord reports. It compares unordered pitch-class sets in A-then-B source order, retaining the A chord spelling and computing each Roman from its own key's chord. C and G Ionian share the ordered pairs I/IV, iii/vi, V/I and vi/ii. Reversing enharmonic C sharp and D flat keys changes the stored spelling. Valid nondiatonic modes yield null for the first two functions and an empty array for pivots. All arguments are validated even when analysis is absent.

The supplied number MajorSeventh has no secondary suffix, so D with Major quality and number MajorSeventh gives `V/V`. The strict unregistered four-class PcChord in the task illustrates a separate pitch-class contract. It carries no octave or MIDI voice order.

The checked constructors `make-roman-numeral(options)`, `make-secondary-dominant(options)` and `make-pivot-chord(options)` return Results. RomanNumeral has degree, label, quality and number. SecondaryDominant has label, targetDegree and targetChord. PivotChord has chord, romanInA and romanInB. Each report requires its own tag and fields when supplied as a model. Constructor options require their own data fields. Each degree independently accepts an integer from 0 through 255. Labels accept any Unicode scalar string, including empty strings and controls, with no normalization. Passive fields may disagree with each other and with the nested chord. The constructors preserve those claims.

`roman-numeral-equal?(a, b)`, `secondary-dominant-equal?(a, b)` and `pivot-chord-equal?(a, b)` compare every field, including nested values. The matching `encode-roman-numeral(report)`, `encode-secondary-dominant(report)` and `encode-pivot-chord(report)` return compact canonical JSON strings suitable as keys within their respective models. Roman wire fields are degree, label, quality and number. Secondary uses label, target_degree and target_chord. Pivot uses chord, roman_in_a and roman_in_b. Runtime tags are omitted.

`decode-roman-numeral(text)`, `decode-secondary-dominant(text)` and `decode-pivot-chord(text)` accept required-field maps or exact-length sequences in that order, including nested representations. Unknown map fields are ignored, and duplicate known fields are rejected. Labels must be scalar strings. Enum fields also accept singleton-null objects. Invalid primitive input or a raw unpaired surrogate yields InvalidInput with the original value. Malformed or invalid wire data yields InvalidWire for the requested outer model. Invalid typed arguments throw TypeError, including in equality and encoding.

Factories validate options in source field order. InvalidInput carries the field, the original offending value and the expected string. The options expectation is `object`. Degrees expect `integer 0..255`. A non-string label expects `string` and an unpaired surrogate expects `Unicode scalar string`. Quality and number expect `ChordQuality` and `ChordNumber`. Nested fields expect `DiatonicChord`, `Chord` or `RomanNumeral` as appropriate. Missing or inherited-only options fields yield undefined. Errors leave offending objects untouched. Typed guards remain active when assertions are stripped.

The source models derive Debug, Clone, PartialEq, Serialize and Deserialize. They provide no source Eq, Hash, Ord, Display or Default contract. Canonical strings serve as keys within each model.

Wire degree lexemes must be integers from 0 through 255. Negative zero, decimal and exponent forms are rejected. Escaped duplicate known keys are rejected after decoding the key. Typed keys and labels require Unicode scalars, while ignored values may contain escaped unpaired surrogates. Invalid JSON escapes still fail. Nested Chord fields retain strict cache, inversion and key validation. Passive report fields remain independent. Text input errors use field `text` with expectation `string` or `Unicode scalar string` and retain the original input.

Results own deeply frozen copies of known fields. Caller objects remain mutable. Core pitches, chords and intervals retain their accepted inherited-field behavior, while reports require own fields. Chord caches and inversions are validated. A label describes the source predicate and supplied kind, without certifying full scale containment or voice leading.

The complete task below exercises the public functions and both wire forms.

```lykn,run
(import
  "music-theory"
  (make-pitch
    make-chord
    pitch-class
    chord-pitch-classes
    make-pitch-class-set
    pitch-class-set-contains?
    pitch-class-set-forte-number
    pc-chord-legal?
    make-pc-chord
    diatonic-triads
    make-diatonic-chord
    encode-diatonic-chord
    encode-chord
    roman-numeral
    secondary-dominant
    pivot-chords
    make-roman-numeral
    make-secondary-dominant
    make-pivot-chord
    roman-numeral-equal?
    secondary-dominant-equal?
    pivot-chord-equal?
    encode-roman-numeral
    decode-roman-numeral
    encode-secondary-dominant
    decode-secondary-dominant
    encode-pivot-chord
    decode-pivot-chord))

(func
  take-ok
  :args
  (:object result :string label)
  :returns
  :any
  :body
  (if
    (or
      (not (Object:hasOwn result "tag"))
      (!= result:tag "Ok")
      (not (Object:hasOwn result "value")))
    (throw (new Error (template label " expected Ok with own value"))))
  result:value)

(func
  take-error
  :args
  (:object result :string label)
  :returns
  :object
  :body
  (if
    (or
      (not (Object:hasOwn result "tag"))
      (!= result:tag "Err")
      (not (Object:hasOwn result "error")))
    (throw (new Error (template label " expected Err with own error"))))
  result:error)

(func
  present
  :args
  (:any value :string label)
  :returns
  :object
  :body
  (if (= value null) (throw (new Error (template label " expected a report"))))
  value)

(func
  expect
  :args
  (:any actual :any expected :string label)
  :returns
  :void
  :body
  (if
    (!= (JSON:stringify actual) (JSON:stringify expected))
    (throw (new Error (template label " did not match"))))
  null)

(func
  describe-chord
  :args
  (:object chord)
  :returns
  :array
  :body
  (bind intervals (array))
  (for-of
    interval
    chord:intervals
    (intervals:push
      (array
        interval:tag
        interval:semitone-count
        interval:quality
        interval:number
        interval:step)))
  (array
    chord:tag
    chord:root:tag
    chord:root:letter
    chord:root:accidental
    chord:octave
    chord:quality
    chord:number
    chord:inversion
    intervals))

(func
  describe-roman
  :args
  (:object r)
  :returns
  :array
  :body
  (array r:tag r:degree r:label r:quality r:number))

(func
  describe-target
  :args
  (:object target)
  :returns
  :array
  :body
  (array
    target:tag
    target:degree
    target:root:tag
    target:root:letter
    target:root:accidental
    target:quality
    target:number
    (describe-chord target:chord)))

(func
  describe-secondary
  :args
  (:object secondary)
  :returns
  :array
  :body
  (array
    secondary:tag
    secondary:label
    secondary:target-degree
    (describe-target secondary:target-chord)))

(func
  describe-pivot
  :args
  (:object pivot)
  :returns
  :array
  :body
  (array
    pivot:tag
    (describe-chord pivot:chord)
    (describe-roman pivot:roman-in-a)
    (describe-roman pivot:roman-in-b)))

(func
  literal-triad
  :args
  (:string letter :string quality)
  :returns
  :array
  :body
  (bind
    major-intervals
    (array
      (array "Interval" 4 "Major" "Third" null)
      (array "Interval" 3 "Minor" "Third" null)))
  (bind
    minor-intervals
    (array
      (array "Interval" 3 "Minor" "Third" null)
      (array "Interval" 4 "Major" "Third" null)))
  (array
    "Chord"
    "Pitch"
    letter
    0
    4
    quality
    "Triad"
    0
    (? (= quality "Major") major-intervals minor-intervals)))

(func
  literal-roman
  :args
  (:number degree :string label :string quality)
  :returns
  :array
  :body
  (array "RomanNumeral" degree label quality "Triad"))

(bind c (take-ok (make-pitch "C" 0) "C"))

(expect (pitch-class c) 0 "C pitch class")

(bind g (take-ok (make-pitch "G" 0) "G"))

(bind d (take-ok (make-pitch "D" 0) "D"))

(bind cs (take-ok (make-pitch "C" 1) "C sharp"))

(bind db (take-ok (make-pitch "D" -1) "D flat"))

(bind
  c-minor
  (take-ok (make-chord (obj :root c :quality "Minor" :number "Triad")) "C minor"))

(bind
  d-major
  (take-ok
    (make-chord (obj :root d :quality "Major" :number "MajorSeventh"))
    "D major seventh"))

(bind r (present (roman-numeral c "Ionian" c-minor) "Roman"))

(expect
  (describe-roman r)
  (array "RomanNumeral" 1 "i" "Minor" "Triad")
  "supplied minor")

(bind
  pcs
  (take-ok (make-pitch-class-set (chord-pitch-classes c-minor)) "minor set"))

(expect pcs:pcs (array 0 3 7) "minor pitch classes")

(expect (pitch-class-set-forte-number pcs) "3-11" "minor set class")

(bind
  c-minor-seventh
  (take-ok
    (make-chord (obj :root c :quality "Minor" :number "Seventh"))
    "C minor seventh"))

(bind
  pc-set-chord
  (take-ok
    (make-pc-chord (chord-pitch-classes c-minor-seventh))
    "four-class chord"))

(expect (pc-chord-legal? pc-set-chord) true "four-class legality")

(expect pc-set-chord:pcs (array 0 3 7 10) "unregistered four-class chord")

(bind
  key-set
  (take-ok (make-pitch-class-set (array 0 2 4 5 7 9 11)) "C Ionian set"))

(expect (pitch-class-set-contains? key-set 3) false "E flat is outside C Ionian")

(expect
  (roman-numeral
    c
    "Ionian"
    (take-ok
      (make-chord
        (obj
          :root
          (take-ok (make-pitch "F" 1) "F sharp")
          :quality
          "Major"
          :number
          "Triad"))
      "F sharp chord"))
  null
  "absent root")

(expect (roman-numeral c "Chromatic" c-minor) null "nondiatonic context")

(bind secondary (present (secondary-dominant c "Ionian" d-major) "secondary"))

(expect secondary:tag "SecondaryDominant" "secondary tag")

(expect secondary:label "V/V" "major seventh has no secondary suffix")

(expect secondary:target-degree 5 "target degree")

(expect
  (describe-secondary secondary)
  (array
    "SecondaryDominant"
    "V/V"
    5
    (array
      "DiatonicChord"
      5
      "Pitch"
      "G"
      0
      "Major"
      "Triad"
      (literal-triad "G" "Major")))
  "complete literal secondary")

(bind target (get (diatonic-triads c "Ionian") 4))

(expect secondary:target-chord target "full target")

(expect
  (describe-chord secondary:target-chord:chord)
  (describe-chord target:chord)
  "target chord")

(bind fs (take-ok (make-pitch "F" 1) "F sharp"))

(bind
  fs-major
  (take-ok
    (make-chord (obj :root fs :quality "Major" :number "Seventh"))
    "F sharp seventh"))

(bind
  diminished-target
  (present (secondary-dominant c "Ionian" fs-major) "leading target"))

(expect diminished-target:label "V7/vii" "target has no diminished sign")

(expect diminished-target:target-chord:quality "Diminished" "target quality")

(expect diminished-target:label "V7/vii" "Major quality and Seventh number")

(bind
  fs-major-seventh
  (take-ok
    (make-chord (obj :root fs :quality "Major" :number "MajorSeventh"))
    "F sharp major seventh"))

(bind
  fs-other
  (present
    (secondary-dominant c "Ionian" fs-major-seventh)
    "leading target with major seventh"))

(expect fs-other:label "V/vii" "MajorSeventh number has no secondary suffix")

(bind pivots (pivot-chords c "Ionian" g "Ionian"))

(bind pairs (array))

(for-of p pivots (pairs:push (array p:roman-in-a:label p:roman-in-b:label)))

(expect
  pairs
  (array (array "I" "IV") (array "iii" "vi") (array "V" "I") (array "vi" "ii"))
  "ordered pivots")

(bind actual-pivots (pivots:map (fn (:object p) (describe-pivot p))))

(bind
  expected-pivots
  (array
    (array
      "PivotChord"
      (literal-triad "C" "Major")
      (literal-roman 1 "I" "Major")
      (literal-roman 4 "IV" "Major"))
    (array
      "PivotChord"
      (literal-triad "E" "Minor")
      (literal-roman 3 "iii" "Minor")
      (literal-roman 6 "vi" "Minor"))
    (array
      "PivotChord"
      (literal-triad "G" "Major")
      (literal-roman 5 "V" "Major")
      (literal-roman 1 "I" "Major"))
    (array
      "PivotChord"
      (literal-triad "A" "Minor")
      (literal-roman 6 "vi" "Minor")
      (literal-roman 2 "ii" "Minor"))))

(expect actual-pivots expected-pivots "complete literal ordered pivots")

(bind first (get pivots 0))

(bind c-triad (get (diatonic-triads c "Ionian") 0))

(expect
  (describe-chord first:chord)
  (describe-chord c-triad:chord)
  "stored A chord")

(expect first:roman-in-a:degree 1 "A degree")

(expect first:roman-in-b:degree 4 "B degree")

(for-of
  pivot
  pivots
  (bind
    restored
    (take-ok (decode-pivot-chord (encode-pivot-chord pivot)) "produced pivot"))
  (expect
    (describe-pivot restored)
    (describe-pivot pivot)
    "complete produced pivot"))

(expect
  (describe-secondary
    (take-ok
      (decode-secondary-dominant (encode-secondary-dominant secondary))
      "produced secondary"))
  (describe-secondary secondary)
  "complete produced secondary")

(expect
  (describe-roman
    (take-ok (decode-roman-numeral (encode-roman-numeral r)) "produced Roman"))
  (describe-roman r)
  "complete produced Roman")

(bind sharp-pivots (pivot-chords cs "Ionian" db "Ionian"))

(bind flat-pivots (pivot-chords db "Ionian" cs "Ionian"))

(bind sharp-first (get sharp-pivots 0))

(bind flat-first (get flat-pivots 0))

(expect
  (array sharp-first:chord:root:letter sharp-first:chord:root:accidental)
  (array "C" 1)
  "A sharp spelling")

(expect
  (array flat-first:chord:root:letter flat-first:chord:root:accidental)
  (array "D" -1)
  "A flat spelling")

(expect sharp-first:roman-in-b:label "I" "B analysis")

(bind caller-root (obj :tag "Pitch" :letter "C" :accidental 1 :extra "caller"))

(bind
  passive-target
  (take-ok
    (make-diatonic-chord
      (obj
        :degree
        255
        :root
        caller-root
        :quality
        "Suspended4"
        :number
        "Thirteenth"
        :chord
        c-triad:chord))
    "passive target"))

(bind
  a
  (take-ok
    (make-roman-numeral
      (obj :degree 0 :label "" :quality "Minor" :number "Ninth"))
    "passive A"))

(bind
  b
  (take-ok
    (make-roman-numeral
      (obj :degree 255 :label "é𝄪" :quality "Major" :number "Triad"))
    "passive B"))

(bind
  passive-secondary
  (take-ok
    (make-secondary-dominant
      (obj
        :label
        "arbitrary\nlabel"
        :target-degree
        0
        :target-chord
        passive-target))
    "passive secondary"))

(bind
  passive-pivot
  (take-ok
    (make-pivot-chord (obj :chord c-triad:chord :roman-in-a a :roman-in-b b))
    "passive pivot"))

(bind r-text (encode-roman-numeral a))

(bind s-text (encode-secondary-dominant passive-secondary))

(bind p-text (encode-pivot-chord passive-pivot))

(bind r-map (take-ok (decode-roman-numeral r-text) "Roman map"))

(bind s-map (take-ok (decode-secondary-dominant s-text) "secondary map"))

(bind p-map (take-ok (decode-pivot-chord p-text) "pivot map"))

(bind r-seq-text (template "[0,\"\",\"Minor\",\"Ninth\"]"))

(bind
  s-seq-text
  (template
    "[\"arbitrary\\nlabel\",0,"
    (encode-diatonic-chord passive-target)
    "]"))

(bind b-seq (template "[255," (JSON:stringify b:label) ",\"Major\",\"Triad\"]"))

(bind
  p-seq-text
  (template "[" (encode-chord c-triad:chord) "," r-seq-text "," b-seq "]"))

(bind r-seq (take-ok (decode-roman-numeral r-seq-text) "Roman sequence"))

(bind s-seq (take-ok (decode-secondary-dominant s-seq-text) "secondary sequence"))

(bind p-seq (take-ok (decode-pivot-chord p-seq-text) "pivot sequence"))

(expect
  (describe-roman r-map)
  (array "RomanNumeral" 0 "" "Minor" "Ninth")
  "passive Roman fields")

(expect
  (array
    s-map:tag
    s-map:label
    s-map:target-degree
    s-map:target-chord:degree
    s-map:target-chord:root:letter
    s-map:target-chord:root:accidental
    s-map:target-chord:quality
    s-map:target-chord:number)
  (array
    "SecondaryDominant"
    "arbitrary\nlabel"
    0
    255
    "C"
    1
    "Suspended4"
    "Thirteenth")
  "passive secondary fields")

(expect
  (describe-chord s-map:target-chord:chord)
  (describe-chord c-triad:chord)
  "independent nested chord")

(expect (describe-chord p-map:chord) (describe-chord c-triad:chord) "pivot chord")

(expect (describe-roman p-map:roman-in-a) (describe-roman a) "pivot A")

(expect (describe-roman p-map:roman-in-b) (describe-roman b) "pivot B")

(expect
  (describe-secondary s-map)
  (describe-secondary passive-secondary)
  "complete passive secondary")

(expect
  (describe-pivot p-map)
  (describe-pivot passive-pivot)
  "complete passive pivot")

(expect (roman-numeral-equal? a r-map) true "Roman map equality")

(expect (roman-numeral-equal? a r-seq) true "Roman sequence equality")

(expect
  (secondary-dominant-equal? passive-secondary s-map)
  true
  "secondary map equality")

(expect
  (secondary-dominant-equal? passive-secondary s-seq)
  true
  "secondary sequence equality")

(expect (pivot-chord-equal? passive-pivot p-map) true "pivot map equality")

(expect (pivot-chord-equal? passive-pivot p-seq) true "pivot sequence equality")

(bind index (new Map))

(index:set p-text "same pivot")

(expect (index:get (encode-pivot-chord p-seq)) "same pivot" "canonical key")

(expect (encode-roman-numeral r-seq) r-text "Roman canonical")

(expect (encode-secondary-dominant s-seq) s-text "secondary canonical")

(expect (encode-pivot-chord p-seq) p-text "pivot canonical")

(bind
  invalid
  (take-error
    (decode-roman-numeral "[0,{\"V/V\":null},\"Major\",\"Triad\"]")
    "enum label"))

(expect invalid (obj :tag "InvalidWire" :target "RomanNumeral") "invalid wire")

(bind bad-label (String:fromCharCode 55296))

(bind
  invalid-input
  (take-error
    (make-roman-numeral
      (obj :degree 0 :label bad-label :quality "Major" :number "Triad"))
    "unpaired surrogate"))

(expect
  (array invalid-input:tag invalid-input:field invalid-input:expected)
  (array "InvalidInput" "label" "Unicode scalar string")
  "invalid input")

(expect (Object:is invalid-input:value bad-label) true "original input")

(expect (Object:isFrozen caller-root) false "caller remains mutable")

(expect caller-root:accidental 1 "caller before")

(expect (Reflect:set caller-root "accidental" 2) true "caller write")

(expect caller-root:accidental 2 "caller after")

(expect passive-target:root:accidental 1 "detached root")

(expect (Object:isFrozen passive-target:root) true "frozen root")

(expect (encode-secondary-dominant passive-secondary) s-text "detached canonical")

(console:log "Harmonic labels and pivots completed")
```

## Neo-Riemannian triad transformations

`NR-OPERATIONS` is the frozen source-order array `["P","R","L"]`. The values
are primitive strings with direct equality and work as Map or Set keys.

* `nr-transform(chord, operation)` returns `Ok(Chord)` or `Err(NRError)`.
* `nr-transform-chain(chord, operations)` returns `Ok(frozen Chord array)` or
  `Err(NRError)`. The array includes the original and every intermediate.
* `make-nr-error(message)` returns `Ok(NRError)` or `Err(InvalidInput)`.
  Any primitive Unicode scalar string is accepted unchanged.
* `format-nr-error(error)` returns the message verbatim.
* `nr-error-cause(error)` returns null for every valid NRError.
* `encode-nr-operation(operation)` returns JSON text.
* `decode-nr-operation(text)` returns `Ok(operation)` or
  `Err(InvalidInput | InvalidWire)`.

Only major and minor triads support P, R and L. A valid unsupported chord
returns the exact message `Neo-Riemannian operations only apply to major/minor triads`.
The source error is a public String wrapper with Debug and Display and no
Clone, Eq or Serde contract. The native diagnostic is a frozen
`{tag:"NRError",message}` record. Formatting and cause access require own
fields on a nonarray object and ignore extra fields. Malformed typed values
throw TypeError in both normal and assertion-stripped builds. Factory ingress
reports the original value in InvalidInput, with expected `string` or
`Unicode scalar string` for an unpaired surrogate. There is no NRError codec.

The typed operations take a Chord and an operation string, or a Chord and an
array of operations. Format and cause take an NRError record, and encoding
takes an operation string. These typed boundaries throw TypeError on misuse.
The error factory and decoder instead accept untyped input and return the
documented Result channels. Chord fields and interval slots may be inherited
under the existing Chord contract. Operation slots and NRError tag/message
must be own properties. Pitch accidentals are signed integers from -128
through 127, written octaves are unsigned integers from 0 through 255, and
the complete interval cache and normalized inversion must agree with the
chord kind. These symbolic ranges make no finite MIDI guarantee.

The chord and every own dense operation slot are validated before eligibility
is checked. An empty chain skips eligibility and returns an owned frozen copy
of the original, even for a seventh or diminished triad. A nonempty
unsupported chain returns the error without a partial path. Caller objects and
arrays remain mutable and are never frozen or changed by these operations.

Every real transformation rebuilds the root using the canonical sharp
spelling of the new pitch class, with octave 4 and inversion 0. Major P/R/L
use root offsets 0/9/4 and become minor. Minor P/R/L use 0/3/8 and become
major. These root coordinates differ from the physical voice that moves.
Canonical default triads are full-object involutions. A custom D-flat major
at octave 255/inversion 2 returns to C-sharp major at octave 4/inversion 0
after two P operations, so its full written metadata differs.

The operation wire accepts a JSON string such as `"P"` or a single-entry
null-valued object such as `{"P":null}`, including valid escaped spellings.
Encoding always produces the JSON string. Unknown, duplicate, extra or
non-null fields are InvalidWire targeting NROperation. A nonstring or raw
nonscalar input is InvalidInput, with the original value retained. This
contract describes symbolic theory and local Lykn execution. It does not
establish Bitwig host compatibility.

The complete public task below also connects a transformed triad to its
Forte class and Roman degree. A four-class minor seventh is a strict
pitch-class chord, not a registered MIDI voicing.

```lykn,run
(import
  "music-theory"
  (make-pitch
    make-chord
    chord-equal?
    chord-pitch-classes
    make-pitch-class-set
    pitch-class-set-forte-number
    make-pc-chord
    roman-numeral
    NR-OPERATIONS
    nr-transform
    nr-transform-chain
    make-nr-error
    format-nr-error
    nr-error-cause
    encode-nr-operation
    decode-nr-operation))

(func
  take-ok
  :args
  (:object result :string label)
  :returns
  :any
  :body
  (if
    (or
      (not (Object:hasOwn result "tag"))
      (!= result:tag "Ok")
      (not (Object:hasOwn result "value")))
    (throw (new Error (template label " expected Ok with own value"))))
  result:value)

(func
  take-error
  :args
  (:object result :string label)
  :returns
  :object
  :body
  (if
    (or
      (not (Object:hasOwn result "tag"))
      (!= result:tag "Err")
      (not (Object:hasOwn result "error")))
    (throw (new Error (template label " expected Err with own error"))))
  result:error)

(func
  expect
  :args
  (:any actual :any expected :string label)
  :returns
  :void
  :body
  (if
    (!= (JSON:stringify actual) (JSON:stringify expected))
    (throw (new Error (template label " did not match"))))
  null)

(func
  describe
  :args
  (:object chord)
  :returns
  :array
  :body
  (bind intervals (array))
  (for-of
    i
    chord:intervals
    (intervals:push (array i:tag i:semitone-count i:quality i:number i:step)))
  (array
    chord:tag
    chord:root:tag
    chord:root:letter
    chord:root:accidental
    chord:octave
    chord:quality
    chord:number
    chord:inversion
    intervals))

(func
  literal-triad
  :args
  (:string
    letter
    :number
    accidental
    :number
    octave
    :string
    quality
    :number
    inversion)
  :returns
  :array
  :body
  (bind
    intervals
    (?
      (= quality "Major")
      (array
        (array "Interval" 4 "Major" "Third" null)
        (array "Interval" 3 "Minor" "Third" null))
      (array
        (array "Interval" 3 "Minor" "Third" null)
        (array "Interval" 4 "Major" "Third" null))))
  (array
    "Chord"
    "Pitch"
    letter
    accidental
    octave
    quality
    "Triad"
    inversion
    intervals))

(func
  make-triad
  :args
  (:object root :string quality :number octave :number inversion)
  :returns
  :object
  :body
  (take-ok
    (make-chord
      (obj
        :root
        root
        :quality
        quality
        :number
        "Triad"
        :octave
        octave
        :inversion
        inversion))
    "triad"))

(bind c (take-ok (make-pitch "C" 0) "C"))

(bind major (make-triad c "Major" 4 0))

(expect NR-OPERATIONS (array "P" "R" "L") "operation order")

(bind path (take-ok (nr-transform-chain major NR-OPERATIONS) "P R L"))

(expect path:length 4 "complete path")

(expect (describe (get path 0)) (literal-triad "C" 0 4 "Major" 0) "original")

(expect (describe (get path 1)) (literal-triad "C" 0 4 "Minor" 0) "P")

(expect (describe (get path 2)) (literal-triad "D" 1 4 "Major" 0) "R")

(expect (describe (get path 3)) (literal-triad "G" 0 4 "Minor" 0) "L")

(for-of
  op
  NR-OPERATIONS
  (bind once (take-ok (nr-transform major op) "first operation"))
  (bind twice (take-ok (nr-transform once op) "second operation"))
  (expect (chord-equal? major twice) true "canonical involution")
  (bind
    expected
    (?
      (= op "P")
      (literal-triad "C" 0 4 "Minor" 0)
      (?
        (= op "R")
        (literal-triad "A" 0 4 "Minor" 0)
        (literal-triad "E" 0 4 "Minor" 0))))
  (expect (describe once) expected "standalone operation")
  (bind wire (encode-nr-operation op))
  (expect
    (take-ok (decode-nr-operation wire) "string wire")
    op
    "string operation")
  (bind singleton (template "{" wire ":null}"))
  (expect
    (take-ok (decode-nr-operation singleton) "object wire")
    op
    "object operation")
  (expect
    (encode-nr-operation (take-ok (decode-nr-operation singleton) "canonical"))
    wire
    "canonical wire"))

(bind keys (new Map))

(keys:set "P" "parallel")

(expect
  (keys:get (take-ok (decode-nr-operation "\"P\"") "native key"))
  "parallel"
  "direct key")

(bind db (take-ok (make-pitch "D" -1) "D flat"))

(bind custom (make-triad db "Major" 255 2))

(bind
  custom-path
  (take-ok (nr-transform-chain custom NR-OPERATIONS) "custom path"))

(expect
  (describe (get custom-path 0))
  (literal-triad "D" -1 255 "Major" 2)
  "written original")

(expect
  (describe (get custom-path 1))
  (literal-triad "C" 1 4 "Minor" 0)
  "canonical P")

(expect
  (describe (get custom-path 2))
  (literal-triad "E" 0 4 "Major" 0)
  "canonical R")

(expect
  (describe (get custom-path 3))
  (literal-triad "G" 1 4 "Minor" 0)
  "canonical L")

(bind twice (take-ok (nr-transform (get custom-path 1) "P") "custom twice"))

(expect (chord-equal? custom twice) false "metadata reset")

(for-of
  (array accidental targets)
  (array
    (array -128 (array (array "E" 0) (array "C" 1) (array "G" 1)))
    (array 13 (array (array "C" 1) (array "A" 1) (array "F" 0)))
    (array 127 (array (array "G" 0) (array "E" 0) (array "B" 0))))
  (bind raw-root (take-ok (make-pitch "C" accidental) "raw pitch"))
  (bind raw (make-triad raw-root "Major" 255 2))
  (bind raw-empty (take-ok (nr-transform-chain raw (array)) "raw empty"))
  (expect (chord-equal? (get raw-empty 0) raw) true "raw original")
  (for-of
    (array i op)
    (NR-OPERATIONS:entries)
    (bind root (get targets i))
    (bind result (take-ok (nr-transform raw op) "raw operation"))
    (expect
      (describe result)
      (literal-triad (get root 0) (get root 1) 4 "Minor" 0)
      "raw reset")))

(bind
  diminished
  (take-ok
    (make-chord (obj :root c :quality "Diminished" :number "Triad"))
    "diminished"))

(bind
  seventh
  (take-ok
    (make-chord (obj :root c :quality "Minor" :number "Seventh"))
    "minor seventh"))

(for-of
  unsupported
  (array diminished seventh)
  (bind
    empty
    (take-ok (nr-transform-chain unsupported (array)) "empty unsupported"))
  (expect (chord-equal? (get empty 0) unsupported) true "empty retains chord")
  (bind
    err
    (take-error (nr-transform-chain unsupported (array "P")) "unsupported"))
  (expect (Object:isFrozen err) true "frozen error")
  (expect
    err
    (obj
      :tag
      "NRError"
      :message
      "Neo-Riemannian operations only apply to major/minor triads")
    "whole error")
  (expect
    (format-nr-error err)
    "Neo-Riemannian operations only apply to major/minor triads"
    "display")
  (expect (nr-error-cause err) null "source"))

(bind diagnostic (take-ok (make-nr-error "  arbitrary 𝄞 text  ") "diagnostic"))

(expect (format-nr-error diagnostic) "  arbitrary 𝄞 text  " "verbatim display")

(expect (nr-error-cause diagnostic) null "diagnostic source")

(bind offender (obj :message "caller"))

(bind invalid (take-error (make-nr-error offender) "invalid message"))

(expect
  (array invalid:tag invalid:field invalid:expected)
  (array "InvalidInput" "message" "string")
  "input channel")

(expect (Object:is invalid:value offender) true "input identity")

(expect (Object:isFrozen offender) false "caller remains mutable")

(bind
  invalid-wire
  (take-error (decode-nr-operation "{\"P\":null,\"R\":null}") "invalid wire"))

(expect
  (array invalid-wire:tag invalid-wire:target)
  (array "InvalidWire" "NROperation")
  "wire channel")

(bind minor (get path 1))

(bind
  pcs
  (take-ok (make-pitch-class-set (chord-pitch-classes minor)) "minor set"))

(expect (pitch-class-set-forte-number pcs) "3-11" "Forte class")

(bind roman (roman-numeral c "Ionian" minor))

(if (= roman null) (throw (new Error "Expected a Roman numeral")))

(expect (array roman:degree roman:label) (array 1 "i") "root-degree label")

(bind
  four
  (take-ok (make-pc-chord (chord-pitch-classes seventh)) "four distinct PCs"))

(expect four:pcs (array 0 3 7 10) "unregistered four-class chord")

(expect (Object:isFrozen path) true "frozen path")

(expect (Object:isFrozen minor:intervals) true "frozen interval cache")

(console:log "Triad transformations completed")
```

## Set and harmonic analysis

The public task starts with C-flat 4 and B 3. Both sound at MIDI 59, while their written notes remain distinct. It builds C Ionian triads and sevenths, checks their complete chord caches, and carries the generated tonic into a parallel transformation. C major and C minor have different pitch-class sets but share prime form `[0,3,7]` and the implemented Forte label `3-11`. The normal order retains the original PCs. Prime form compares zero-based forms across transpositions and inversions. The interval vector counts unordered pairs. The Forte lookup covers the source's 12 trichord and 29 tetrachord entries. A missing label can accompany a valid set.

General sets accept byte values modulo 12 and discard repetition and order. Their wire decoder requires PCs below 12, accepts repeated PCs and ignores unknown fields. The strict OTH `PcChord` instead requires four distinct in-range PCs. A named `PcStack` keeps traversal order and a voiced chord keeps finite ascending MIDI pitches. The task derives `[0,2,6,10]` from spelled pitches, then compares the selected quintal walk, independently selected quartal walk and paired quartal dual. Their orders differ. The steps `[6,8,8]` are legal altered quintal steps, and PC distances alone do not establish written fifth qualities. The root factories use scientific octave 4 and the selected bottom PC. Their finite pitches carry a different contract from the unordered set and its four cyclic gaps.

Common tones retain the first input's spelling, order and repetitions. Compatible scales return ordered tonic/mode pairs by PC containment. Roman analysis identifies the supplied root's degree and labels the supplied chord kind, even when some tones lie outside the key. A secondary dominant identifies a non-tonic target without proving a later resolution. Pivot matching compares diatonic PC sets, stores the A-context chord and computes the B-context Roman from B's own chord. The task follows the G target through a pivot and a leading-tone transformation.

Each real P/R/L step constructs an all-sharp canonical root at octave 4 and inversion 0. The initial chain element preserves the complete original chord. A canonical default triad returns to its full value after the same operation twice. A custom spelling, register or inversion can be lost on the first step. An empty chain retains even a valid non-major/minor-triad chord. A nonempty transformation of that chord returns the fixed `NRError` message. The error factory also accepts arbitrary Unicode scalar strings, and its display preserves the message with a null cause.

Diatonic, Roman, secondary and pivot factories also accept independently supplied passive fields. Their values own frozen snapshots. Their explicit equality functions compare complete values. The map and positional-sequence decoders validate their respective shapes and nested chord caches, and encoding returns the canonical map form. Known labels require Unicode scalar strings. Untyped primitive or Unicode-scalar input failures retain the offending value in `InvalidInput`. Scalar-valid malformed wire data yields the corresponding `InvalidWire`. Malformed typed values raise a persistent `TypeError`, while valid but musically ineligible operations use their documented error results. The operation codec accepts a string or a single null-valued variant and rejects extra fields. Use canonical encodings as keys within the relevant model's own index. A general set and a strict PC chord can produce identical JSON text while retaining different contracts.

The Rust source has 19 public callables across these four modules. The Lykn facade exposes 44 names for the adapted constructors, operations, equality, wires and operation vocabulary. Private Forte lookup and source-derived traits have separate responsibilities. The runnable task below uses public interfaces and literal expected results. Run it with `lykn run examples/set-and-harmonic-analysis.lykn`. Use `lykn test test` for the full suite and `lykn build --dist` to stage the package. A successful task prints its completion message. These development checks do not establish Bitwig host compatibility.

```lykn,run
(import
  "music-theory"
  (make-pitch
    make-note
    note-equal?
    absolute-semitones
    midi-pitch
    pitch-class
    make-chord
    chord-pitch-classes
    chord-equal?
    encode-chord
    make-pc-chord
    pc-chord-legal?
    pc-chord-quintal-stack
    pc-chord-quartal-stack
    pc-chord-quartal-stack-from-quintal
    pc-chord-interval-structure
    pc-chord-quartal-intervals
    pc-stack-upward-intervals
    pc-stack-to-pc-chord
    quintal-root
    quartal-root
    voiced-chord-to-pc-chord
    quartal-voiced-chord-to-pc-chord
    encode-pc-chord
    decode-pc-chord
    pc-chord-equal?
    voiced-chord-to-chord-scale
    chord-scale-equal?
    make-pitch-class-set
    pitch-class-set-equal?
    pitch-class-set-size
    pitch-class-set-empty?
    pitch-class-set-contains?
    transpose-pitch-class-set
    invert-pitch-class-set
    pitch-class-set-normal-form
    pitch-class-set-prime-form
    pitch-class-set-interval-vector
    pitch-class-set-forte-number
    encode-pitch-class-set
    decode-pitch-class-set
    common-tones
    diatonic-triads
    diatonic-sevenths
    compatible-scales
    make-diatonic-chord
    diatonic-chord-equal?
    encode-diatonic-chord
    decode-diatonic-chord
    roman-numeral
    secondary-dominant
    pivot-chords
    make-roman-numeral
    make-secondary-dominant
    make-pivot-chord
    roman-numeral-equal?
    secondary-dominant-equal?
    pivot-chord-equal?
    encode-roman-numeral
    decode-roman-numeral
    encode-secondary-dominant
    decode-secondary-dominant
    encode-pivot-chord
    decode-pivot-chord
    NR-OPERATIONS
    nr-transform
    nr-transform-chain
    make-nr-error
    format-nr-error
    nr-error-cause
    encode-nr-operation
    decode-nr-operation))

(func join-parts :args (:array parts) :returns :string :body (parts:join ""))

(func
  take-ok
  :args
  (:object r :string label)
  :returns
  :any
  :body
  (if
    (or
      (not (Object:hasOwn r "tag"))
      (!= r:tag "Ok")
      (not (Object:hasOwn r "value")))
    (throw (new Error (join-parts (array label " expected Ok with own value")))))
  r:value)

(func
  take-error
  :args
  (:object r :string label)
  :returns
  :object
  :body
  (if
    (or
      (not (Object:hasOwn r "tag"))
      (!= r:tag "Err")
      (not (Object:hasOwn r "error")))
    (throw (new Error (join-parts (array label " expected Err with own error")))))
  r:error)

(func
  present
  :args
  (:any x :string label)
  :returns
  :object
  :body
  (if
    (= x null)
    (throw (new Error (join-parts (array label " expected a value")))))
  x)

(func
  expect
  :args
  (:any actual :any expected :string label)
  :returns
  :void
  :body
  (if
    (!= (JSON:stringify actual) (JSON:stringify expected))
    (throw (new Error (join-parts (array label " did not match")))))
  null)

(func
  pitch-row
  :args
  (:object p)
  :returns
  :array
  :body
  (array p:tag p:letter p:accidental))

(func
  chord-row
  :args
  (:object c)
  :returns
  :array
  :body
  (bind intervals (array))
  (for-of
    i
    c:intervals
    (intervals:push (array i:tag i:semitone-count i:quality i:number i:step)))
  (array
    c:tag
    (pitch-row c:root)
    c:octave
    c:quality
    c:number
    c:inversion
    intervals))

(func
  roman-row
  :args
  (:object r)
  :returns
  :array
  :body
  (array r:tag r:degree r:label r:quality r:number))

(func
  target-row
  :args
  (:object d)
  :returns
  :array
  :body
  (array d:tag d:degree (pitch-row d:root) d:quality d:number (chord-row d:chord)))

(func
  secondary-row
  :args
  (:object s)
  :returns
  :array
  :body
  (array s:tag s:label s:target-degree (target-row s:target-chord)))

(func
  pivot-row
  :args
  (:object p)
  :returns
  :array
  :body
  (array
    p:tag
    (chord-row p:chord)
    (roman-row p:roman-in-a)
    (roman-row p:roman-in-b)))

(bind M3 (array "Interval" 4 "Major" "Third" null))

(bind m3 (array "Interval" 3 "Minor" "Third" null))

(func
  literal-chord
  :args
  (:string
    letter
    :number
    accidental
    :number
    octave
    :string
    quality
    :string
    number
    :number
    inversion
    :array
    intervals)
  :returns
  :array
  :body
  (array
    "Chord"
    (array "Pitch" letter accidental)
    octave
    quality
    number
    inversion
    intervals))

(func
  literal-triad
  :args
  (:string letter :number accidental :string quality)
  :returns
  :array
  :body
  (literal-chord
    letter
    accidental
    4
    quality
    "Triad"
    0
    (?
      (= quality "Major")
      (array M3 m3)
      (? (= quality "Minor") (array m3 M3) (array m3 m3)))))

(func
  literal-roman
  :args
  (:number degree :string label :string quality :string number)
  :returns
  :array
  :body
  (array "RomanNumeral" degree label quality number))

(bind c (take-ok (make-pitch "C" 0) "C"))

(bind cb (take-ok (make-pitch "C" -1) "C flat"))

(bind b (take-ok (make-pitch "B" 0) "B"))

(bind a (take-ok (make-pitch "A" 0) "A"))

(bind g (take-ok (make-pitch "G" 0) "G"))

(bind cb4 (take-ok (make-note cb 4) "Cb4"))

(bind b3 (take-ok (make-note b 3) "B3"))

(expect (note-equal? cb4 b3) false "written identity")

(expect
  (array
    (absolute-semitones cb4)
    (absolute-semitones b3)
    (take-ok (midi-pitch cb4) "Cb4 MIDI")
    (take-ok (midi-pitch b3) "B3 MIDI"))
  (array 59 59 59 59)
  "equal sound")

(expect
  (common-tones (array cb a b cb) (array b))
  (array cb b cb)
  "first spelling and repeated common tones")

(bind triads (diatonic-triads c "Ionian"))

(bind sevenths (diatonic-sevenths c "Ionian"))

(bind roots (array "C" "D" "E" "F" "G" "A" "B"))

(bind tq (array "Major" "Minor" "Minor" "Major" "Major" "Minor" "Diminished"))

(bind
  sq
  (array "Major" "Minor" "Minor" "Major" "Dominant" "Minor" "HalfDiminished"))

(bind
  sn
  (array
    "MajorSeventh"
    "Seventh"
    "Seventh"
    "MajorSeventh"
    "Seventh"
    "Seventh"
    "Seventh"))

(bind
  si
  (array
    (array M3 m3 M3)
    (array m3 M3 m3)
    (array m3 M3 m3)
    (array M3 m3 M3)
    (array M3 m3 m3)
    (array m3 M3 m3)
    (array m3 m3 M3)))

(expect (array triads:length sevenths:length) (array 7 7) "seven degrees")

(for-of
  (array i letter)
  (roots:entries)
  (bind tr (get triads i))
  (bind sr (get sevenths i))
  (bind quality (get tq i))
  (bind seventh-quality (get sq i))
  (bind seventh-number (get sn i))
  (bind
    triad-row
    (literal-chord
      letter
      0
      4
      quality
      "Triad"
      0
      (?
        (= quality "Major")
        (array M3 m3)
        (? (= quality "Minor") (array m3 M3) (array m3 m3)))))
  (bind
    seventh-row
    (literal-chord letter 0 4 seventh-quality seventh-number 0 (get si i)))
  (expect
    (target-row tr)
    (array
      "DiatonicChord"
      (+ i 1)
      (array "Pitch" letter 0)
      quality
      "Triad"
      triad-row)
    "complete diatonic triad")
  (expect
    (target-row sr)
    (array
      "DiatonicChord"
      (+ i 1)
      (array "Pitch" letter 0)
      seventh-quality
      seventh-number
      seventh-row)
    "complete diatonic seventh"))

(expect (diatonic-triads c "HarmonicMinor") (array) "non-diatonic triads")

(expect (diatonic-sevenths c "HarmonicMinor") (array) "non-diatonic sevenths")

(bind tonic (get triads 0))

(bind
  major-set
  (take-ok (make-pitch-class-set (chord-pitch-classes tonic:chord)) "major set"))

(expect
  (array
    major-set:pcs
    (pitch-class-set-normal-form major-set)
    (pitch-class-set-prime-form major-set)
    (pitch-class-set-interval-vector major-set)
    (pitch-class-set-forte-number major-set))
  (array (array 0 4 7) (array 0 4 7) (array 0 3 7) (array 0 0 1 1 1 0) "3-11")
  "major set class")

(bind minor (take-ok (nr-transform tonic:chord "P") "parallel"))

(expect (chord-row minor) (literal-triad "C" 0 "Minor") "parallel complete")

(bind
  minor-set
  (take-ok (make-pitch-class-set (chord-pitch-classes minor)) "minor set"))

(expect
  (array
    minor-set:tag
    minor-set:pcs
    (pitch-class-set-prime-form minor-set)
    (pitch-class-set-interval-vector minor-set)
    (pitch-class-set-forte-number minor-set))
  (array "PitchClassSet" (array 0 3 7) (array 0 3 7) (array 0 0 1 1 1 0) "3-11")
  "minor set class")

(expect
  (pitch-class-set-normal-form minor-set)
  (array 0 3 7)
  "minor normal order")

(expect
  (pitch-class-set-equal? major-set minor-set)
  false
  "distinct major and minor sets")

(expect
  (pitch-class-set-prime-form major-set)
  (pitch-class-set-prime-form minor-set)
  "shared T/I class")

(bind key-set (take-ok (make-pitch-class-set (array 0 2 4 5 7 9 11)) "key set"))

(expect (pitch-class-set-contains? key-set 3) false "E flat outside key")

(expect
  (roman-row (present (roman-numeral c "Ionian" minor) "minor Roman"))
  (literal-roman 1 "i" "Minor" "Triad")
  "root-only minor label")

(bind fs (take-ok (make-pitch "F" 1) "F sharp"))

(bind
  fs-major
  (take-ok
    (make-chord (obj :root fs :quality "Major" :number "Triad"))
    "F sharp major"))

(expect (roman-numeral c "Ionian" fs-major) null "absent root")

(expect (roman-numeral c "HarmonicMinor" minor) null "non-diatonic context")

(bind
  EXPECTED-40
  (array
    (array "C" 0 "PentatonicMajor")
    (array "A" 0 "PentatonicMinor")
    (array "A" 0 "Blues")
    (array "C" 0 "Ionian")
    (array "C" 0 "Lydian")
    (array "C" 0 "Mixolydian")
    (array "D" 0 "Dorian")
    (array "D" 0 "Mixolydian")
    (array "D" 0 "Aeolian")
    (array "E" 0 "Phrygian")
    (array "E" 0 "Aeolian")
    (array "E" 0 "Locrian")
    (array "E" 0 "HarmonicMinor")
    (array "F" 0 "Ionian")
    (array "F" 0 "Lydian")
    (array "F" 0 "HarmonicMinor")
    (array "F" 0 "MelodicMinor")
    (array "F" 1 "Locrian")
    (array "G" 0 "Ionian")
    (array "G" 0 "Dorian")
    (array "G" 0 "Mixolydian")
    (array "G" 0 "MelodicMinor")
    (array "A" 0 "Dorian")
    (array "A" 0 "Phrygian")
    (array "A" 0 "Aeolian")
    (array "A" 1 "Lydian")
    (array "B" 0 "Phrygian")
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

(bind scales (compatible-scales tonic:chord))

(bind scale-rows (array))

(for-of
  pair
  scales
  (bind root (get pair 0))
  (expect root:tag "Pitch" "scale tonic tag")
  (scale-rows:push (array root:letter root:accidental (get pair 1))))

(expect scale-rows EXPECTED-40 "all forty compatible scales")

(bind raw (array 255 12 7 3 0))

(bind normalized (take-ok (make-pitch-class-set raw) "raw set"))

(expect raw (array 255 12 7 3 0) "caller bytes unchanged")

(expect (Object:isFrozen raw) false "caller remains mutable")

(expect (Reflect:set raw 0 8) true "caller can write")

(expect raw (array 8 12 7 3 0) "caller write succeeded")

(expect normalized (obj :tag "PitchClassSet" :pcs (array 0 3 7)) "detached set")

(expect
  (array
    (pitch-class-set-size normalized)
    (pitch-class-set-empty? normalized)
    (pitch-class-set-contains? normalized 255)
    (pitch-class-set-equal? normalized minor-set)
    (Object:isFrozen normalized)
    (Object:isFrozen normalized:pcs))
  (array 3 false true true true true)
  "set properties")

(bind edge (take-ok (make-pitch-class-set (array 0 11)) "edge"))

(bind edge-t (transpose-pitch-class-set edge 255))

(expect edge-t:pcs (array 2 3) "byte transpose")

(bind edge-i (invert-pitch-class-set edge 255))

(expect edge-i:pcs (array 3 4) "byte inversion")

(bind empty (take-ok (make-pitch-class-set (array)) "empty"))

(expect
  (array
    (pitch-class-set-empty? empty)
    (pitch-class-set-normal-form empty)
    (pitch-class-set-prime-form empty)
    (pitch-class-set-interval-vector empty)
    (pitch-class-set-forte-number empty))
  (array true (array) (array) (array 0 0 0 0 0 0) null)
  "empty analysis")

(bind tie (take-ok (make-pitch-class-set (array 0 1 5 6 8)) "deep tie"))

(expect
  (array
    (pitch-class-set-normal-form tie)
    (pitch-class-set-prime-form tie)
    (pitch-class-set-interval-vector tie)
    (pitch-class-set-forte-number tie))
  (array (array 5 6 8 0 1) (array 0 1 3 7 8) (array 2 1 1 2 3 1) null)
  "deep tie")

(bind direct-twelve (take-ok (make-pitch-class-set (array 12)) "direct twelve"))

(expect direct-twelve:pcs (array 0) "direct modulo")

(expect
  (take-error (decode-pitch-class-set "{\"pcs\":[12]}") "strict wire")
  (obj :tag "InvalidWire" :target "PitchClassSet")
  "strict wire boundary")

(bind
  set-map
  (take-ok
    (decode-pitch-class-set "{\"pcs\":[7,0,7,3],\"ignored\":true}")
    "set map"))

(bind set-seq (take-ok (decode-pitch-class-set "[[7,0,7,3]]") "set sequence"))

(expect
  (array set-map:pcs set-seq:pcs)
  (array (array 0 3 7) (array 0 3 7))
  "set wire values")

(expect (pitch-class-set-equal? set-map set-seq) true "set wire equality")

(expect (encode-pitch-class-set set-seq) "{\"pcs\":[0,3,7]}" "set canonical wire")

(bind set-index (new Map))

(set-index:set (encode-pitch-class-set set-map) "C minor class")

(expect
  (set-index:get (encode-pitch-class-set set-seq))
  "C minor class"
  "set-local key")

(bind d (take-ok (make-pitch "D" 0) "D"))

(bind a-sharp (take-ok (make-pitch "A" 1) "A sharp"))

(bind four-pitches (array c d fs a-sharp))

(bind four-pcs (array))

(for-of p four-pitches (four-pcs:push (pitch-class p)))

(expect four-pcs (array 0 2 6 10) "derived four PCs")

(bind four-set (take-ok (make-pitch-class-set four-pcs) "four set"))

(bind four (take-ok (make-pc-chord four-pcs) "strict four"))

(expect
  (array four-set:tag four:tag four-set:pcs four:pcs)
  (array "PitchClassSet" "PcChord" (array 0 2 6 10) (array 0 2 6 10))
  "distinct models")

(expect
  (array
    (pitch-class-set-normal-form four-set)
    (pitch-class-set-prime-form four-set)
    (pitch-class-set-interval-vector four-set)
    (pitch-class-set-forte-number four-set))
  (array (array 10 0 2 6) (array 0 2 4 8) (array 0 2 0 3 0 1) "4-24")
  "four set class")

(func
  stack-row
  :args
  (:object s)
  :returns
  :array
  :body
  (array
    s:tag
    s:kind
    s:pitch-classes-in-stack-order
    (pc-stack-upward-intervals s)))

(bind q5 (present (pc-chord-quintal-stack four) "Q5"))

(bind q4 (present (pc-chord-quartal-stack four) "independent Q4"))

(bind paired (present (pc-chord-quartal-stack-from-quintal four) "paired Q4"))

(expect
  (stack-row q5)
  (array "PcStack" "Quintal" (array 0 6 2 10) (array 6 8 8))
  "Q5")

(expect
  (stack-row q4)
  (array "PcStack" "Quartal" (array 0 6 10 2) (array 6 4 4))
  "independent Q4")

(expect
  (stack-row paired)
  (array "PcStack" "Quartal" (array 10 2 6 0) (array 4 4 6))
  "paired Q4")

(bind i5 (present (pc-chord-interval-structure four) "Q5 structure"))

(bind i4 (present (pc-chord-quartal-intervals four) "Q4 structure"))

(expect
  (array i5:tag i5:intervals i4:tag i4:intervals)
  (array
    "IntervalStructure"
    (array 6 8 8)
    "QuartalIntervalStructure"
    (array 4 4 6))
  "stack structures")

(expect (pc-chord-legal? four) true "legal four")

(for-of
  stack
  (array q5 q4 paired)
  (bind projected (pc-stack-to-pc-chord stack))
  (expect projected (obj :tag "PcChord" :pcs (array 0 2 6 10)) "projected set"))

(bind physical5 (take-ok (quintal-root four 4) "Q5 root"))

(bind physical4 (take-ok (quartal-root four 4) "Q4 root"))

(expect
  physical5
  (obj :tag "VoicedChord" :pitches (array 60 66 74 82))
  "scientific Q5")

(expect
  physical4
  (obj :tag "QuartalVoicedChord" :pitches (array 70 74 78 84))
  "scientific paired Q4")

(bind
  projected5
  (take-ok (voiced-chord-to-pc-chord physical5) "physical Q5 projection"))

(bind
  projected4
  (take-ok (quartal-voiced-chord-to-pc-chord physical4) "physical Q4 projection"))

(expect projected5 (obj :tag "PcChord" :pcs (array 0 2 6 10)) "physical Q5 PCs")

(expect projected4 (obj :tag "PcChord" :pcs (array 0 2 6 10)) "physical Q4 PCs")

(expect
  (array (pc-chord-equal? projected5 four) (pc-chord-equal? projected4 four))
  (array true true)
  "physical projections")

(bind scale (take-ok (voiced-chord-to-chord-scale physical5) "cyclic scale"))

(expect
  scale
  (obj :tag "ChordScale" :pcs (array 0 2 6 10) :steps (array 2 4 4 2))
  "cyclic gaps")

(expect
  (chord-scale-equal?
    scale
    (take-ok (voiced-chord-to-chord-scale physical5) "scale again"))
  true
  "scale equality")

(expect
  (take-error (make-pc-chord (array 12 2 6 10)) "strict PC range")
  (obj :tag "PitchClassOutOfRange" :family "Quintal" :pitch-class 12)
  "strict PC error")

(bind
  general-range
  (take-ok (make-pitch-class-set (array 12 2 6 10)) "general PC range"))

(expect general-range:pcs (array 0 2 6 10) "general modulo")

(bind four-index (new Map))

(four-index:set (encode-pitch-class-set four-set) "general")

(expect
  (four-index:get (encode-pitch-class-set four-set))
  "general"
  "general model key")

(bind pc-index (new Map))

(pc-index:set (encode-pc-chord four) "strict")

(bind
  four-decoded
  (take-ok (decode-pc-chord (encode-pc-chord four)) "strict wire"))

(expect (pc-chord-equal? four four-decoded) true "strict equality")

(expect (pc-index:get (encode-pc-chord four-decoded)) "strict" "strict model key")

(expect
  (encode-pc-chord four)
  (encode-pitch-class-set four-set)
  "same text in separate model namespaces")

(bind perfect (take-ok (make-pc-chord (array 0 2 7 9)) "perfect set"))

(bind perfect5 (present (pc-chord-quintal-stack perfect) "perfect Q5"))

(bind
  perfect4
  (present (pc-chord-quartal-stack-from-quintal perfect) "perfect paired Q4"))

(expect
  (stack-row perfect5)
  (array "PcStack" "Quintal" (array 0 7 2 9) (array 7 7 7))
  "perfect fifths")

(expect
  (stack-row perfect4)
  (array "PcStack" "Quartal" (array 9 2 7 0) (array 5 5 5))
  "perfect fourths")

(expect
  (take-ok (quintal-root perfect 4) "perfect root")
  (obj :tag "VoicedChord" :pitches (array 60 67 74 81))
  "perfect physical root")

(bind
  g-major
  (take-ok (make-chord (obj :root g :quality "Major" :number "Triad")) "G major"))

(bind
  d-major7
  (take-ok
    (make-chord (obj :root d :quality "Major" :number "MajorSeventh"))
    "D major seventh"))

(bind
  d-seven
  (take-ok
    (make-chord (obj :root d :quality "Major" :number "Seventh"))
    "D seventh"))

(expect
  (chord-row d-major7)
  (literal-chord "D" 0 4 "Major" "MajorSeventh" 0 (array M3 m3 M3))
  "D major seventh cache")

(expect
  (chord-row d-seven)
  (literal-chord "D" 0 4 "Major" "Seventh" 0 (array M3 m3 M3))
  "D seventh cache")

(expect
  (roman-row (present (roman-numeral c "Ionian" d-major7) "D Roman"))
  (literal-roman 2 "IIΔ7" "Major" "MajorSeventh")
  "D Roman")

(bind sec (present (secondary-dominant c "Ionian" d-major7) "D secondary"))

(bind
  sec7
  (present (secondary-dominant c "Ionian" d-seven) "D seventh secondary"))

(bind
  g-target
  (array
    "DiatonicChord"
    5
    (array "Pitch" "G" 0)
    "Major"
    "Triad"
    (literal-triad "G" 0 "Major")))

(expect
  (secondary-row sec)
  (array "SecondaryDominant" "V/V" 5 g-target)
  "V/V target")

(expect
  (secondary-row sec7)
  (array "SecondaryDominant" "V7/V" 5 g-target)
  "V7/V target")

(bind pivots (pivot-chords c "Ionian" g "Ionian"))

(bind pivot-rows (array))

(for-of p pivots (pivot-rows:push (pivot-row p)))

(expect
  pivot-rows
  (array
    (array
      "PivotChord"
      (literal-triad "C" 0 "Major")
      (literal-roman 1 "I" "Major" "Triad")
      (literal-roman 4 "IV" "Major" "Triad"))
    (array
      "PivotChord"
      (literal-triad "E" 0 "Minor")
      (literal-roman 3 "iii" "Minor" "Triad")
      (literal-roman 6 "vi" "Minor" "Triad"))
    (array
      "PivotChord"
      (literal-triad "G" 0 "Major")
      (literal-roman 5 "V" "Major" "Triad")
      (literal-roman 1 "I" "Major" "Triad"))
    (array
      "PivotChord"
      (literal-triad "A" 0 "Minor")
      (literal-roman 6 "vi" "Minor" "Triad")
      (literal-roman 2 "ii" "Minor" "Triad")))
  "complete ordered pivots")

(bind g-pivot (get pivots 2))

(expect (chord-equal? g-major g-pivot:chord) true "generated G and pivot")

(expect
  (chord-row sec:target-chord:chord)
  (chord-row g-pivot:chord)
  "target and pivot")

(bind b-minor (take-ok (nr-transform g-pivot:chord "L") "G leading exchange"))

(expect (chord-row b-minor) (literal-triad "B" 0 "Minor") "B minor")

(expect
  (roman-row (present (roman-numeral c "Ionian" b-minor) "B Roman"))
  (literal-roman 7 "vii" "Minor" "Triad")
  "supplied kind")

(bind cs (take-ok (make-pitch "C" 1) "C sharp"))

(bind db (take-ok (make-pitch "D" -1) "D flat"))

(bind sharp-first (get (pivot-chords cs "Ionian" db "Ionian") 0))

(bind flat-first (get (pivot-chords db "Ionian" cs "Ionian") 0))

(expect
  (pitch-row sharp-first:chord:root)
  (array "Pitch" "C" 1)
  "A sharp spelling")

(expect
  (pitch-row flat-first:chord:root)
  (array "Pitch" "D" -1)
  "A flat spelling")

(expect
  (roman-row sharp-first:roman-in-b)
  (literal-roman 1 "I" "Major" "Triad")
  "B analysis")

(bind raw-c (take-ok (make-pitch "C" 127) "raw C"))

(bind
  raw-chord
  (take-ok
    (make-chord
      (obj :root raw-c :quality "Major" :number "Triad" :octave 255 :inversion 2))
    "raw chord"))

(expect
  (chord-row raw-chord)
  (literal-chord "C" 127 255 "Major" "Triad" 2 (array M3 m3))
  "raw chord")

(expect
  (roman-row (present (roman-numeral raw-c "Ionian" raw-chord) "raw major Roman"))
  (literal-roman 1 "I" "Major" "Triad")
  "raw major degree")

(bind raw-minor (take-ok (nr-transform raw-chord "P") "raw parallel"))

(expect (chord-row raw-minor) (literal-triad "G" 0 "Minor") "canonical G minor")

(expect
  (roman-row (present (roman-numeral raw-c "Ionian" raw-minor) "raw minor Roman"))
  (literal-roman 1 "i" "Minor" "Triad")
  "raw minor degree")

(bind
  db-chord
  (take-ok
    (make-chord
      (obj :root db :quality "Major" :number "Triad" :octave 255 :inversion 2))
    "custom D flat"))

(bind path (take-ok (nr-transform-chain db-chord NR-OPERATIONS) "custom chain"))

(expect path:length 4 "path length")

(expect
  (chord-row (get path 0))
  (literal-chord "D" -1 255 "Major" "Triad" 2 (array M3 m3))
  "original")

(expect (chord-row (get path 1)) (literal-triad "C" 1 "Minor") "P")

(expect (chord-row (get path 2)) (literal-triad "E" 0 "Major") "R")

(expect (chord-row (get path 3)) (literal-triad "G" 1 "Minor") "L")

(expect (Object:isFrozen path) true "owned path")

(expect NR-OPERATIONS (array "P" "R" "L") "operation vocabulary")

(expect (Object:isFrozen NR-OPERATIONS) true "frozen operation vocabulary")

(for-of
  (array op-index op)
  (NR-OPERATIONS:entries)
  (bind once (take-ok (nr-transform tonic:chord op) "canonical operation"))
  (bind twice (take-ok (nr-transform once op) "canonical inverse"))
  (expect (chord-equal? tonic:chord twice) true "canonical involution")
  (bind wire (encode-nr-operation op))
  (expect
    wire
    (get (array "\"P\"" "\"R\"" "\"L\"") op-index)
    "literal operation wire")
  (expect
    (take-ok (decode-nr-operation wire) "operation string")
    op
    "string operation")
  (bind singleton (join-parts (array "{" wire ":null}")))
  (expect
    (take-ok (decode-nr-operation singleton) "operation object")
    op
    "object operation")
  (expect
    (encode-nr-operation
      (take-ok (decode-nr-operation singleton) "operation canonical"))
    wire
    "canonical operation"))

(bind twice-custom (take-ok (nr-transform (get path 1) "P") "custom inverse"))

(expect
  (chord-row twice-custom)
  (literal-triad "C" 1 "Major")
  "canonical C sharp")

(expect (chord-equal? db-chord twice-custom) false "custom metadata differs")

(bind operations-index (new Map))

(operations-index:set "P" "parallel")

(expect
  (operations-index:get (take-ok (decode-nr-operation "\"P\"") "native P"))
  "parallel"
  "native key")

(expect
  (operations-index:has (encode-nr-operation "P"))
  false
  "quoted wire differs")

(expect
  (take-error (decode-nr-operation "{\"P\":null,\"R\":null}") "strict operation")
  (obj :tag "InvalidWire" :target "NROperation")
  "operation wire error")

(bind
  diminished
  (take-ok
    (make-chord (obj :root c :quality "Diminished" :number "Triad"))
    "diminished"))

(bind
  minor7
  (take-ok
    (make-chord (obj :root c :quality "Minor" :number "Seventh"))
    "minor seventh"))

(bind nr-message "Neo-Riemannian operations only apply to major/minor triads")

(for-of
  (array unsupported expected-chord)
  (array
    (array
      diminished
      (literal-chord "C" 0 4 "Diminished" "Triad" 0 (array m3 m3)))
    (array minor7 (literal-chord "C" 0 4 "Minor" "Seventh" 0 (array m3 M3 m3))))
  (bind
    empty-path
    (take-ok (nr-transform-chain unsupported (array)) "empty chain"))
  (expect empty-path:length 1 "empty path length")
  (expect (Object:isFrozen empty-path) true "frozen empty path")
  (bind retained (get empty-path 0))
  (expect (chord-row retained) expected-chord "retained original")
  (expect (Object:isFrozen retained) true "frozen retained chord")
  (expect (Object:isFrozen retained:intervals) true "frozen retained cache")
  (expect (Object:is (get empty-path 0) unsupported) false "owned original")
  (bind err (take-error (nr-transform unsupported "P") "unsupported transform"))
  (bind
    chain-error
    (take-error (nr-transform-chain unsupported (array "P")) "unsupported chain"))
  (bind expected-error (obj :tag "NRError" :message nr-message))
  (expect err expected-error "whole transform error")
  (expect chain-error expected-error "whole chain error")
  (expect (Object:isFrozen chain-error) true "frozen chain error")
  (expect
    (array (format-nr-error err) (nr-error-cause err) (Object:isFrozen err))
    (array nr-message null true)
    "error display and cause"))

(for-of
  message
  (array "" "é𝄪" "  arbitrary\ntext  ")
  (bind diagnostic (take-ok (make-nr-error message) "scalar error"))
  (expect
    (array
      diagnostic:tag
      diagnostic:message
      (format-nr-error diagnostic)
      (nr-error-cause diagnostic))
    (array "NRError" message message null)
    "passive error"))

(bind bad-message (obj :message "caller"))

(bind input-error (take-error (make-nr-error bad-message) "invalid message"))

(expect
  (array input-error:tag input-error:field input-error:expected)
  (array "InvalidInput" "message" "string")
  "message type")

(expect (Object:is input-error:value bad-message) true "offender identity")

(expect (Object:isFrozen bad-message) false "offender remains mutable")

(bind lone (String:fromCharCode 55296))

(bind scalar-error (take-error (make-nr-error lone) "unpaired message"))

(expect
  (array
    scalar-error:tag
    scalar-error:field
    scalar-error:value
    scalar-error:expected)
  (array "InvalidInput" "message" lone "Unicode scalar string")
  "scalar boundary")

(bind caller-root (obj :tag "Pitch" :letter "C" :accidental 1 :extra "caller"))

(bind
  caller-options
  (obj
    :degree
    255
    :root
    caller-root
    :quality
    "Suspended4"
    :number
    "Thirteenth"
    :chord
    tonic:chord
    :extra
    "options"))

(bind pd (take-ok (make-diatonic-chord caller-options) "passive diatonic"))

(bind
  ra
  (take-ok
    (make-roman-numeral
      (obj :degree 0 :label "" :quality "Minor" :number "Ninth"))
    "Roman A"))

(bind
  rb
  (take-ok
    (make-roman-numeral
      (obj :degree 255 :label "é𝄪" :quality "Major" :number "Triad"))
    "Roman B"))

(bind
  ps
  (take-ok
    (make-secondary-dominant
      (obj :label "arbitrary\nlabel" :target-degree 0 :target-chord pd))
    "passive secondary"))

(bind
  pp
  (take-ok
    (make-pivot-chord (obj :chord db-chord :roman-in-a ra :roman-in-b rb))
    "passive pivot"))

(bind
  pd-literal
  (array
    "DiatonicChord"
    255
    (array "Pitch" "C" 1)
    "Suspended4"
    "Thirteenth"
    (literal-triad "C" 0 "Major")))

(bind ra-literal (literal-roman 0 "" "Minor" "Ninth"))

(bind rb-literal (literal-roman 255 "é𝄪" "Major" "Triad"))

(bind ps-literal (array "SecondaryDominant" "arbitrary\nlabel" 0 pd-literal))

(bind
  pp-literal
  (array
    "PivotChord"
    (literal-chord "D" -1 255 "Major" "Triad" 2 (array M3 m3))
    ra-literal
    rb-literal))

(expect (target-row pd) pd-literal "passive diatonic fields")

(expect (roman-row ra) ra-literal "passive A fields")

(expect (roman-row rb) rb-literal "passive B fields")

(expect (secondary-row ps) ps-literal "passive secondary fields")

(expect (pivot-row pp) pp-literal "passive pivot fields")

(expect
  (array
    caller-options:degree
    caller-options:quality
    caller-options:number
    caller-options:extra
    caller-root:tag
    caller-root:letter
    caller-root:accidental
    caller-root:extra)
  (array 255 "Suspended4" "Thirteenth" "options" "Pitch" "C" 1 "caller")
  "caller values")

(expect
  (array
    (Object:is caller-options:root caller-root)
    (Object:is caller-options:chord tonic:chord)
    (Object:isFrozen caller-options)
    (Object:isFrozen caller-root))
  (array true true false false)
  "caller identity and mutability")

(bind pd-text (encode-diatonic-chord pd))

(bind ra-text (encode-roman-numeral ra))

(bind rb-text (encode-roman-numeral rb))

(bind ps-text (encode-secondary-dominant ps))

(bind pp-text (encode-pivot-chord pp))

(bind
  pd-map-text
  (join-parts
    (array
      "{\"degree\":255,\"root\":{\"letter\":\"C\",\"accidental\":1},\"quality\":\"Suspended4\",\"number\":\"Thirteenth\",\"chord\":"
      (encode-chord tonic:chord)
      "}")))

(bind
  ra-map-text
  (join-parts
    (array
      "{\"degree\":0,\"label\":\"\",\"quality\":\"Minor\",\"number\":\"Ninth\"}")))

(bind
  ps-map-text
  (join-parts
    (array
      "{\"label\":\"arbitrary\\nlabel\",\"target_degree\":0,\"target_chord\":"
      pd-map-text
      "}")))

(bind
  pp-map-text
  (join-parts
    (array
      "{\"chord\":"
      (encode-chord db-chord)
      ",\"roman_in_a\":"
      ra-text
      ",\"roman_in_b\":"
      rb-text
      "}")))

(expect
  (array pd-text ra-text ps-text pp-text)
  (array pd-map-text ra-map-text ps-map-text pp-map-text)
  "canonical report maps")

(bind
  pd-seq-text
  (join-parts
    (array
      "[255,{\"letter\":\"C\",\"accidental\":1},\"Suspended4\",\"Thirteenth\","
      (encode-chord tonic:chord)
      "]")))

(bind ra-seq-text "[0,\"\",\"Minor\",\"Ninth\"]")

(bind
  rb-seq-text
  (join-parts (array "[255," (JSON:stringify "é𝄪") ",\"Major\",\"Triad\"]")))

(bind ps-seq-text (join-parts (array "[\"arbitrary\\nlabel\",0," pd-text "]")))

(bind
  pp-seq-text
  (join-parts (array "[" (encode-chord db-chord) "," ra-text "," rb-text "]")))

(bind pd-map (take-ok (decode-diatonic-chord pd-text) "diatonic map"))

(bind pd-seq (take-ok (decode-diatonic-chord pd-seq-text) "diatonic sequence"))

(bind ra-map (take-ok (decode-roman-numeral ra-text) "Roman map"))

(bind ra-seq (take-ok (decode-roman-numeral ra-seq-text) "Roman sequence"))

(bind rb-seq (take-ok (decode-roman-numeral rb-seq-text) "Roman B sequence"))

(bind ps-map (take-ok (decode-secondary-dominant ps-text) "secondary map"))

(bind
  ps-seq
  (take-ok (decode-secondary-dominant ps-seq-text) "secondary sequence"))

(bind pp-map (take-ok (decode-pivot-chord pp-text) "pivot map"))

(bind pp-seq (take-ok (decode-pivot-chord pp-seq-text) "pivot sequence"))

(for-of
  item
  (array pd-map pd-seq)
  (expect (target-row item) pd-literal "decoded complete diatonic")
  (expect (diatonic-chord-equal? pd item) true "diatonic equality")
  (expect (encode-diatonic-chord item) pd-text "diatonic canonical"))

(for-of
  item
  (array ra-map ra-seq)
  (expect (roman-row item) ra-literal "decoded complete Roman")
  (expect (roman-numeral-equal? ra item) true "Roman equality")
  (expect (encode-roman-numeral item) ra-text "Roman canonical"))

(expect (roman-row rb-seq) rb-literal "decoded Roman B")

(expect (roman-numeral-equal? rb rb-seq) true "Roman B equality")

(for-of
  item
  (array ps-map ps-seq)
  (expect (secondary-row item) ps-literal "decoded complete secondary")
  (expect (secondary-dominant-equal? ps item) true "secondary equality")
  (expect (encode-secondary-dominant item) ps-text "secondary canonical"))

(for-of
  item
  (array pp-map pp-seq)
  (expect (pivot-row item) pp-literal "decoded complete pivot")
  (expect (pivot-chord-equal? pp item) true "pivot equality")
  (expect (encode-pivot-chord item) pp-text "pivot canonical"))

(expect (Reflect:set caller-root "accidental" 2) true "caller write")

(expect caller-root:accidental 2 "caller changed")

(expect (target-row pd) pd-literal "detached diatonic")

(expect
  (array
    (Object:isFrozen pd)
    (Object:isFrozen pd:root)
    (Object:isFrozen pp:chord:intervals))
  (array true true true)
  "nested snapshots frozen")

(expect (encode-secondary-dominant ps) ps-text "detached wire")

(bind
  ignored-lone
  (join-parts
    (array
      "{\"degree\":0,\"label\":\"\",\"quality\":\"Minor\",\"number\":\"Ninth\",\"extra\":\"\\ud800\"}")))

(expect
  (roman-row (take-ok (decode-roman-numeral ignored-lone) "ignored unknown"))
  ra-literal
  "opaque unknown")

(bind known-lone (join-parts (array "[0,\"\\ud800\",\"Minor\",\"Ninth\"]")))

(expect
  (take-error (decode-roman-numeral known-lone) "known lone")
  (obj :tag "InvalidWire" :target "RomanNumeral")
  "known scalar validation")

(bind raw-lone (take-error (decode-roman-numeral lone) "raw lone"))

(expect
  (array raw-lone:tag raw-lone:field raw-lone:value raw-lone:expected)
  (array "InvalidInput" "text" lone "Unicode scalar string")
  "raw scalar validation")

(expect
  (take-error
    (decode-nr-operation "{\"P\":null,\"extra\":\"\\ud800\"}")
    "strict unknown")
  (obj :tag "InvalidWire" :target "NROperation")
  "strict enum rejects extra")

(bind report-index (new Map))

(report-index:set (encode-pivot-chord pp) "pivot")

(expect (report-index:get (encode-pivot-chord pp-seq)) "pivot" "pivot-local key")

(console:log "Set and harmonic analysis completed")
```
