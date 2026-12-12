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

## Run the example and checks

With the Lykn CLI available on `PATH`, run these from the repository root:

```sh
lykn build
lykn test test
lykn test --docs README.md
lykn run --no-prompt examples/spelled-sound.lykn
lykn dist
```

The example imports the public `music-theory` package map, constructs C-flat 4
and B 3, compares written identity separately from signed sound, parses C-1 as
MIDI 0, and prints the checked MIDI error for C10. The `parse-midi-pitch`
parser can read signed textual octaves such as `-1`; this does not add negative
octaves to the stored `Note` domain.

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

## Rust API mapping and current ownership

This first slice covers the basic Rust `note` value and parsing surface:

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

Error values use the explicit `Result` type exported as `Ok` and `Err`;
`InvalidInput` preserves the offending value and stable field/expected names.
The parser distinguishes malformed notation (`InvalidPitch`) from valid
out-of-MIDI sound (`MidiPitchOutOfRange`).

This is not full `note` module parity yet. Interval-dependent transposition
and contextual spelling are Slice02/Slice04 work. `KeySignature` and generic
`Notes` formatting/output are also later Arc01 owners. Raw serde-like Pitch,
Note, Interval and Chord wire adapters belong to Slice03. The source reference
is `music-comp-mt` 0.7.0 at `b5fc62a80ecf242abe8596e52b31655f44e3589a`;
derived source and data retain its MIT notice in [LICENSE](LICENSE).

The provisional local identity `@lykn/music-theory` 0.1.0 is not a registry
availability, ownership, publication, or host-compatibility claim. The core has
no Deno or Bitwig API dependency; a Lykn build or test does not establish that
a particular Bitwig version loads the package.
