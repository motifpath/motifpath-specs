# Practice drill catalog

The drill templates, the generated fretboard cells, the diagram shape families and the timed
thresholds that every MotifPath environment starts with, production included. The data lives
in `practice-drills.yaml`; this page holds the rules it follows and what an installation must
guarantee.

## Drill templates

A drill template is a way of asking: what is shown, what the student answers, whether the
answer is timed, and which rung of the practice ladder it trains (ADR-057). Thresholds and felt
questions are per template, never per item.

- **The ladder**, in order: `know`, `hear`, `play_clean`, `play_in_time`, `move`, `target`,
  `use`. Every template names its `rung`. Kinds with no template take a fixed rung:

  | Kind | Rung |
  |---|---|
  | play-along | `play_in_time` |
  | progression key tour | `move` |
  | chord change | `play_in_time` |
  | single chord, self-rated | `play_clean` |
  | song | `use` |

- **Second way.** A generated template that asks among options names its `second_way`: another
  template of the same item kind that asks the same item another way. The composer asks an item
  the way with fewer right answers, so a lucky guess meets the other way. A template with no
  second way of its own instead brings its item back later in the same session, after at least
  three other items. A template marked `comes_back` does both: an ear drill's second way is
  seen, not heard, so the item also comes back by ear in the same session.

- **Fretboard cells** have three templates, one for each way of asking about a cell:
  - `fretboard_cell:name_the_note`: the cell is shown, and the student names its note.
  - `fretboard_cell:find_the_note`: a note and string are named, and the student taps the
    cell.
  - `fretboard_cell:find_every_instance`: the cell's note is named, and the student taps every
    place of it in the fret window. One answer is graded on every cell it covers (see
    "Find every instance").
- **Diagram shapes** have two templates:
  - `diagram_shape:name_the_shape`: the shape is shown without its name, and the student
    picks which member of its family it is.
  - `diagram_shape:find_the_degree`: the shape is shown with its root marked and its other
    positions unlabelled, and the student taps the asked degree.
- **Authored exercises** are grouped into families by exercise type, one template each:
  `exercise:<exercise_type>`. They are `know`, or `hear` when the student answers what they hear
  (`audio_recognition`, `audio_selection`). A family's exercises share one threshold, since one exercise
  rarely gathers enough answers to calibrate on its own.
- **Guide tones** have one template, `guide_tone:tap_the_third`. It isn't timed: a guide tone
  is measured in tempo, like a play-along (see "Guide tones"), so it has no fluent time and no
  felt question.
- **Play-alongs and chord changes** have no template. A play-along is measured in tempo,
  against the target its music sets; a chord change in the tempo of its clean takes, against
  the catalog's change target (see "Chord drills").
- An answer's template comes from its item kind and response type (and, for exercises, the
  exercise's type; for a generated question asked among options, the way it was asked:
  `diatonic_chord:numeral_to_chord`). Keys never change.

## Challenge rules

Every generated question must test the skill it names (ADR-057). A planned item is valid only
when:

1. **No marked answer.** Nothing in the stimulus sets the right answer(s) apart: no label, marker
   shape, colour, highlight, size or position unique to them. What the question gives (the root
   in find the degree) may be marked, and is never asked.
2. **Plausible distractors.** Options are near misses a learner confuses, and none can be ruled
   out without the skill: a numeral question offers only chords of the asked key; a progression
   question offers its confusable progressions (`progressions.yaml`).
3. **The answer is never in the wording.** Neither the prompt nor an option's name contains it.
4. **Asked twice.** A template asked among options has a second way, or brings the item back
   later in the session.
5. **Harder as the level rises.** A template may list **variants** by the student's level on
   the item (more keys, no cadence, a faster tempo). The level picks the variant.

They bind generated drills only: authored exercises are their author's responsibility. A family
whose generator can produce an invalid item is not installed: its property test runs over every
item of the catalog, every way and every variant.

## Drill families v2

Declared by ADR-057 and built one slice at a time. The item key schemes, response types,
graders and golden cases of every family are specified together (`PracticeItemKey` and the
responses in the practice schemas; `golden/practice-graders/`), so each is graded alike from
the start. Each slice then adds its templates and fluent times to `practice-drills.yaml` (with
fixed IDs) and its generator; until then a family installs nothing. The P1 harmony families
and the P2 ear families are installed (see "Harmony drills" and "Ear drills" below), and so
are the P3 chord families (see "Chord drills"), the P4 key tours ("Progression key tours"),
the P5 guide tones ("Guide tones") and the P6 songs ("Songs"). Every family has a bass version on the
`electric-bass` layout: chord boxes become chord symbols, or the answer is a chord tone tapped
on the bass fretboard, at positions computed from the chord's formula and the tuning.

| Family (item kind) | One item is | Templates (rung) | Second way | Nodes | Slice |
|---|---|---|---|---|---|
| `diatonic_chord` | a numeral in a major key | `numeral_to_chord` (know): "In G, which chord is vi?", pick the chord · `chord_to_numeral` (know): a chord and a key, pick the numeral | each other | `diatonic-chords`, `roman-numerals` | P1 |
| `chord_function` | a numeral in a major key | `chord_to_function` (know): "In G, D is…", pick tonic, subdominant or dominant · `function_to_chord` (know): pick a chord with the asked function | each other | `chord-function` | P1 |
| `chart_progression` | a progression (`progressions.yaml`) | `chart_to_numbers` (know): its chart in a key, pick the progression · `numbers_to_chart` (know): a progression and a key, pick its chart | each other | `read-chord-charts`, `common-progressions` | P1 |
| `heard_chord` | a numeral in a major key | `cadence_then_chord` (hear): a cadence sets the key, a chord plays, pick the numeral; the tonic alone once accurate · `see_then_name` (hear): a key and the chord drawn, pick the numeral | each other, and comes back by ear | `hear-chord-quality`, `hear-progressions` | P2 |
| `heard_progression` | a 4-bar progression | `progression_by_number` (hear): four chords in a random key, pick the progression, each option named by every bar heard; confusable progressions offered | comes back | `hear-progressions`, `common-progressions` | P2 |
| `heard_chord_quality` | a chord quality: major, minor, dominant7, minor7, major7, diminished or augmented | `chord_quality_by_ear` (hear): one chord alone, on a root picked each time, pick its quality | comes back | `hear-chord-quality` | MOT-197, MOT-201 |
| `chord_voicing` | a chord voicing (bass: a chord's root and fifth) | none, self-rated (play_clean) | — | `play-open-chords` (bass: `play-root-fifth-lines`) | P3 |
| `chord_change` | two chords (bass: their roots) | none, ten cycles at a tempo rated by their clean share (play_in_time) | — | `change-chords` (bass: `play-root-notes`) | P3 |
| `progression_keys` | a progression (`progressions.yaml`) on a layout | none, self-rated at a tempo; the key moves on after a clean take (move) | — | `common-progressions`, `play-shapes-in-any-key` (bass: `play-chord-tone-lines`) | P4 |
| `guide_tone` | a progression on a layout | `tap_the_third` (target): over the playback, tap the 3rd of each chord as it arrives; the 7th once accurate | — (not asked among options) | `target-chord-tones`, `voice-lead` (bass: `play-chord-tone-lines`) | P5 |
| `song` | a published song chart whose sections are tagged with the progressions they play, on a layout | none, self-rated (use) | — | its sections' progressions' nodes (`common-progressions`, and `cadences` or `blues-form`) | P6 |
| `fretboard_cell` | a cell (string and fret) on a layout | `find_every_instance` (know): the cell's note is named, tap every place of it in the fret window; graded on every cell in the window | — (not asked among options) | `find-notes-root-strings`, `find-notes-top-strings` (the cells' own) | P7 |

**Item keys and graders.** A key is part of the item when the fact differs per key (the vi of
G is not the vi of E♭); a relative skill is one item in every key, and the key is picked each
time it is asked and sent back with the answer. The same goes for a guide tone's tone and tempo,
and for a fretboard cell's fret window.

| Kind | Item key | Picked each time | Response | Grader |
|---|---|---|---|---|
| `diatonic_chord` | `diatonic_chord:<key>:<numeral>` | — | `generated_choice` | `generated_choice.v1` |
| `chord_function` | `chord_function:<key>:<numeral>` | — | `generated_choice` | `generated_choice.v1` |
| `chart_progression` | `chart_progression:<progression key>` | key | `generated_choice` | `generated_choice.v1` |
| `heard_chord` | `heard_chord:<numeral>` | key | `generated_choice` | `generated_choice.v1` |
| `heard_progression` | `heard_progression:<progression key>` | key | `generated_choice` | `generated_choice.v1` |
| `heard_chord_quality` | `heard_chord_quality:<quality>` | root (no key) | `generated_choice` | `generated_choice.v2` |
| `chord_voicing` | `chord_voicing:<diagram id>` | — | `self_rating`, no measure | `self_rating.v2` |
| `root_fifth` (bass) | `root_fifth:<layout id>:<chord>` | window | `self_rating` + tempo | `self_rating.v2` |
| `root_change` (bass) | `root_change:<layout id>:<from chord>:<to chord>` | window | `self_rating` + tempo and clean share | `self_rating.v2` |
| `progression_keys` | `progression_keys:<layout id>:<progression key>` | key (the tour's); on bass, each key's window | `self_rating` + tempo and key | `self_rating.v2` |
| `guide_tone` | `guide_tone:<layout id>:<progression key>` | key, tone, tempo and note value | `timed_taps` | `timed_taps.v1` |
| `song` | `song:<layout id>:<song chart id>` | — | `self_rating`, no measure | `self_rating.v2` |
| `fretboard_cell` (find every instance) | `fretboard_cell:<layout id>:<string>:<fret>` | fret window | `multi_tap` | `multi_tap.v2`, on every cell in the window |

The bass versions of the harmony and ear families are the same items: only how an option is
drawn changes (a chord symbol instead of a chord box). `play_along` keeps its key and grader.

## Harmony drills

`diatonic_chord`, `chord_function` and `chart_progression` are generated from the major keys
and the progression catalog, never authored, and recalled in the head on every instrument.

- **Items:**
  - `diatonic_chord` and `chord_function`: the numerals ii iii IV V vi viio in each of the 12
    major keys, 72 items each. The tonic is never an item: its chord is the key's own name, so
    a question about it would answer itself. The I chord still appears as an option and in
    every chart.
  - `chart_progression`: every progression of the progression catalog, asked in a key picked
    each time. A drill progression has 2 to 16 bars, in a major or a minor key.
  - **A minor progression is asked in minor keys, a major one in major keys.** A minor key is
    written as its tonic chord, with the roots spelled as the chord catalog spells them: `Cm
    Dbm Dm Ebm Em Fm F#m Gm Abm Am Bbm Bm`. Its chart is spelled from that tonic, so in A minor
    `i–♭VII–♭VI–V` is Am–G–F–E. Apps show a minor key by its name, "A minor" ("Lá menor").
  - They roll up to the nodes of the families table, and a chart progression also to its
    progression's nodes. They suit every instrument, so a student who plays guitar and bass
    practises one set. Like fretboard cells, they are practised in the head only.
  - **They count toward their nodes like any item, from the day they are installed.** Unseen
    ones count as new. A node a student made accurate through lessons and exercises can
    therefore show a lower level, and the readiness that requires it can drop, until the
    drills are practised: the level says what is still to do.
- **The chords** are the key's triads: major on I IV V, minor on ii iii vi, diminished on viio,
  spelled as the chord catalog spells roots. A progression's I7, IV7 and V7 are dominant
  sevenths. A chord function question asks the triad, never a seventh, which would give the
  dominant away.
- **The options** are shuffled, four at most:
  - numeral to chord: the answer and the three chords of the key whose numerals are nearest
    the asked one around the scale (one step away, then two), so every option is a chord of
    the key;
  - chord to numeral: the answer and the three numerals nearest it;
  - chord to function: tonic, subdominant and dominant;
  - function to chord: one chord of the key with the asked function, and three of the key's
    chords with other functions;
  - read the chart and pick the chart: four options for a progression of up to four bars, two
    for a longer one. They are the progression, then its confusables, then theirs, all with as
    many bars as the progression and in its mode; then, when those are too few, wrong answers
    made up for this question (below).
  - **A made-up wrong answer** is the asked progression with one bar changed, picked at random
    each time the question is planned. The new chord is first one the progression already plays
    in another bar, so a blues keeps its dominant sevenths; when those give too few, a triad of
    the mode: `I ii iii IV V vi vii°` in major, `i ii° ♭III iv v ♭VI ♭VII` in minor. Its chart
    is never the answer's, another option's or any drill progression's of that length. It is
    offered as the progression it would be if an admin created it: its key (`major/I-ii-IV-V`),
    its name (its numerals joined by –) and its chart. It is never an item, and never asked next
    to its progression in a session.

  A tie between equally near options is broken at random.
- **The prompt** names the key and what the question gives (the numeral, the chord, the
  function or the progression), never the answer.
- **How it is drawn:**
  - On guitar, a chord is a chord box, unnamed until answered. A chord always gets the same
    box: its open voicing if the chord catalog has one, else its lowest-difficulty voicing,
    the lowest fret on a tie. The plan names the voicing, so every client draws the same box.
  - On bass, a chord is its chord symbol.
  - A chart of up to four bars is drawn as boxes on guitar and as symbols on bass. A longer
    chart is drawn as symbols on every instrument, in lines of four, as a blues is written.
  - **Which reading a session uses:** harmony items are recalled in the head, where no
    instrument is in hand, so a session takes its reading from the student's fretboard
    layouts. With one of `guitar` and `electric-bass`, always that one. With both, sessions in
    the head take turns: guitar when the student has started an even number of sessions in the
    head so far, bass when odd, so both readings get practised. With neither, chord symbols.
    Every harmony item of a session is drawn the same way.
- **New items come key by key,** around the circle of fifths from C (C G F D B♭ A E♭ E A♭ B D♭
  F#). A student is offered the new numerals of a key before any of the next key.
- **The key of a chart question** (rule 5) is picked among C G D F A while the student is new
  or learning on the item, and among all 12 keys from accurate on. A minor progression's key is
  picked among their relative minors, Am Em Bm Dm F#m, then among all 12 minor keys.
- **Ways:** each family's two templates are each other's second way. With no right answers
  yet, numeral to chord, chord to function and read the chart come first.

## Ear drills

`heard_chord` and `heard_progression` are generated from the major keys and the progression
catalog, like the harmony drills, and recognised by ear in the head on every instrument.
`heard_chord_quality` (MOT-197) is the simplest of them: one chord alone, its quality picked.

- **Items:**
  - `heard_chord`: the numerals ii iii IV V vi viio, 6 items, each asked in a key picked each
    time among all 12. The tonic is never an item, since the cadence ends on it.
  - `heard_progression`: every progression of the progression catalog with 2 to 4 bars, in a
    key of its mode picked each time among all 12. Longer ones are never asked by ear: they are
    too long to hold before answering.
  - `heard_chord_quality`: the qualities major, minor, dominant7, minor7, major7, diminished and
    augmented, 7 items (minor7 and major7 since MOT-201), each asked on a root picked each time
    among all 12, in no key. It rolls up to
    `hear-chord-quality` only, beside that node's heard chords.
  - They roll up to the nodes of the families table, and a heard progression also to its
    progression's nodes. Like the harmony drills, they count toward their nodes from the day
    they are installed, and suit every instrument.
- **The playback** is in 4/4, one chord a bar, in the chords' voicings (the voicing rule of
  the harmony drills):
  - `cadence_then_chord`: I IV V I, then the asked chord, while the student is new or learning
    on the item. From accurate on, the tonic chord alone, for one bar, then the asked chord: a
    numeral still needs a key, and the tonic is the least it takes.
  - `progression_by_number`: the progression's bars, with no cadence, in either mode: the
    progression sets its own key.
  - `chord_quality_by_ear`: one bar, the chord alone, in root position; nothing sets a key.
  - The bars that set the key show their numerals; the asked chord's bar shows "?", and a
    progression's bars show nothing. The chords are sounded, never named.
  - On a session that reads chords on bass, each chord's root also plays under it in the bass
    voice. The chords keep their guitar voicing.
- **The tempo** starts at 70 BPM in eighths, two chords a bar (as fast as 140 in quarters), for
  every question and every level: the tempo is never graded, so a faster start by level would
  not make the question harder. The level hardens what is asked instead (the cadence, the
  options). The student may change the tempo and the note value (quarters, eighths, triplets,
  sixteenths) before or between plays. A note value is a
  speed factor, as for play-alongs: eighths play two chords a bar. Neither is graded; the
  latency is judged net of the sound heard once, at the speed it was played (`audio_ms`).
- **The options:**
  - `cadence_then_chord` and `see_then_name`: the answer and the three numerals nearest it
    around the scale (one step away, then two), until the student is fluent on the item; then
    all seven numerals, the tonic included, in scale order.
  - `progression_by_number`: four, chosen like a chart question's: the progression, then its
    confusables, then theirs, all of its length and mode, then made-up wrong answers. Confusable
    progressions are asked next to each other in a session. Each option is named by every bar's
    numeral in order (IV–V–I–I), never by the catalog name, so the numerals shown always match
    the chords heard (MOT-197).
  - `chord_quality_by_ear`: major, minor and dominant7 until the student is fluent on all three
    (the app shows a locked fourth row, "More kinds unlock later"). Minor7, major7, diminished and
    augmented are not asked before then. From then on every question offers four qualities: the
    item's own, its closest look-alike (minor ↔ minor7, major ↔ major7, dominant7 ↔ minor7,
    minor7 ↔ dominant7, major7 ↔ major, diminished ↔ minor, augmented ↔ major) and two others
    picked at random. Always in the order major, minor, dominant7, minor7, major7, diminished,
    augmented: where one sits says nothing (MOT-201).
- **`see_then_name`** names the key and draws the chord, a box on guitar and a symbol on bass,
  by the session's reading (the harmony drills' rule). It plays nothing. It is the ear drill's
  second way, so a lucky guess by ear meets the chord's numeral by sight; the item also comes
  back by ear later in the same session.
- **Ways:** `cadence_then_chord` comes first. When an item comes back in the same session, it
  is asked by ear again, in a newly picked key.

## Chord drills

`chord_voicing` and `chord_change` (on bass, `root_fifth` and `root_change`) are played with the
instrument in hand and rated, never recalled in the head.

- **Items** are a curated set (`chord_drills`), not every voicing of the chord catalog:
  - single chords: the open voicings of C, A, G, E, D, Am, Em and Dm, keyed
    `chord_voicing:<voicing diagram id>`;
  - changes: ten pairs of those chords (Am–C, C–G, G–D, D–A, A–E, Am–E, Em–G, D–Em, Am–Dm,
    Em–C), keyed `chord_change:<from diagram id>:<to diagram id>` in the order listed. A pair is
    one item, practised both ways in the same take;
  - on bass, the same chords by symbol on the `electric-bass` layout:
    `root_fifth:<layout id>:<chord>` and `root_change:<layout id>:<from chord>:<to chord>`.
  - They roll up to the nodes of the families table: `play-open-chords` and `change-chords` on
    guitar, `play-root-fifth-lines` and `play-root-notes` on bass. A chord voicing suits the
    instruments its diagram is linked to; a bass item suits the instruments of its layout.
  - They are offered like any node's items: a path skill's as new, whatever it requires (no
    prerequisite in practice), and other nodes' as stretch. Which chords a student has met is
    not tracked.
- **In a session** they are focus items of an in-hand session, never in the head, never the
  warm-up or the application ending. At most 4 single chords and 2 changes a session. A single
  chord takes 20 seconds, a change 45 (a bar of count-in, ten cycles and the share). On guitar,
  a single chord comes before a change that uses it in the same session.
- **How they are drawn:** a guitar chord is its voicing's chord box, named (playing it is the
  skill, so the name gives nothing away). On bass, every place is inside a five-fret window
  whose first fret the plan picks each time from 0 to 9 (`bass_window_start_frets`), so a
  student doesn't always play at the nut; the root is on the lowest string that holds it in the
  window (for a root and fifth, with the fifth above it in the window too, which a five-fret
  window always allows on a four-string bass). A root and fifth marks the root, the fifth above it (played) and the fifth below it
  (marked only, when the window reaches it); a root change marks both roots (MOT-197).
- **How they sound:** every chord drill shows the Metronome tool's row (beat dots, tempo control
  with note values). On bass, a drill sounds only the notes it asks for, in the bass's voice,
  never a chord: a root and fifth plays the root then the fifth, a half note each, from
  `root_fifth_tempo_bpm`; a root change plays each root on its beat. On guitar, a change keeps
  the metronome alone.
- **A single chord** is fretted, strummed once and rated clean, almost or struggled by the
  student. It has no measure, so a clean take is fully fluent and accuracy alone decides its
  level. **A root and fifth** is rated the same way and also sends the tempo it was played at;
  the tempo isn't graded.
- **A change** is ten cycles at a tempo, one change on every beat (MOT-197, ADR-074): a cycle is
  from, to and back, so a take is 20 changes:
  - the student sets the tempo before the take (the metronome ticks while they try it), starts
    it after a bar of count-in, and when the tenth cycle ends picks the share of changes that
    rang clean from four buttons: 25, 50, 75 or 100 %. Nothing is counted while playing;
  - the take sends the tempo and the share. Its rating follows from the share: clean at 100,
    almost at 75, struggled at 50 or 25. The student doesn't rate it, so the share and the
    rating never disagree;
  - **the ladder** runs across sessions, since a session plays a change once. The plan starts a
    change at the tempo of its last take: 5 BPM up after two clean takes in a row, 5 down after
    a struggled one, never below 20. A change never played starts at 40;
  - **the target** is the catalog's change target, the same for every pair and instrument, read
    as a tempo: a clean take at 60 BPM (version 1). A clean take's fluency is its tempo ÷ the
    target. The best clean tempo is the student's edge: a take that isn't clean above it doesn't
    count against them, as for a play-along's tempo;
  - **a minute kept before ten-cycle takes** reads as a take at its tempo whose share is
    changes ÷ tempo, rounded down to a share (below 25 % reads as 25), and is rated from that.
- **Not asked among options**, so the challenge rules on options and second ways don't apply.

## Progression key tours

`progression_keys` is played with the instrument in hand and rated. The student plays one
progression of the progression catalog along with its backing, key after key around the cycle of
fourths, and so learns it by number instead of by one fingering (MOT-150).

- **Items:** every progression of the progression catalog on each of the `guitar` and
  `electric-bass` layouts, keyed `progression_keys:<layout id>:<progression key>`, 20 items.
  - Each item rolls up to `common-progressions` and its progression's nodes, plus
    `play-shapes-in-any-key` on guitar or `play-chord-tone-lines` on bass.
  - An item suits the instruments of its layout.
  - Items are offered like any node's: a path skill's as new, with no prerequisite in practice.
- **In a session**, a tour is a focus item of an in-hand session:
  - never in the head, never the warm-up and never the application ending. Sessions in the head
    practise the same progressions through the harmony and ear drills;
  - at most 1 a session, played over up to 3 takes;
  - it is sized like a play-along. Each take is a bar of count-in plus its bars at the start
    tempo, then about 10 seconds to rate it.
- **A take** plays the progression as many whole times as fit in 16 bars, and at least once: 8
  times for a two-bar progression, four times for a four-bar one, once for a 12-bar blues.
  - It is in 4/4, one chord a bar, after a bar of count-in.
  - The backing plays the chords in their voicings (the harmony drills' voicing rule) at the
    take's tempo and note value.
- **The key order** is the cycle of fourths from C, the same on every instrument: C F B♭ E♭ A♭
  D♭ F# B E A D G. Keys are spelled as the chord catalog spells roots. A minor progression tours
  the minor keys, each major key replaced by its relative minor: Am Dm Gm Cm Fm B♭m E♭m A♭m D♭m
  F#m Bm Em. "C" below is then "Am".
- **The tour** keeps one tempo for the item, across sessions.
  - **A clean key:** a key is clean when a take in it is rated clean at an effective speed at or
    above the tour tempo. A clean take slower than the tour tempo, at a tempo the student chose,
    doesn't make its key clean.
  - **The next take:** after a clean take, it is in the next key of the cycle that isn't clean
    yet, at the same tempo. After an almost or a struggle, it stays in the key.
  - **A struggle** at or below the tour tempo lowers it by 5 BPM, never below 60% of the target.
    Keys already clean stay clean, since they were clean faster. A struggle above the tour tempo,
    at a tempo the student chose, is exploring and changes nothing, as for a play-along's best
    clean tempo.
  - **A finished tour:** when all 12 keys are clean, the tour tempo goes up 5 BPM and the tour
    starts again at C, with no key clean. By itself it never climbs past the target.
  - **Choosing a tempo:** the student may choose any tempo for a take, as on a play-along.
  - **The start:** a session starts the item at the first key of the cycle not yet clean, at the
    tour tempo, in the note value of the last clean take (quarters with none). A tour never
    played starts at C, at 60% of the target rounded down to 5 BPM.
  - **The target** is 100 BPM in quarters, the same for every progression and instrument
    (`progression_keys.target_tempo_bpm`).
- **How it is drawn** (Figma 17k; bass 18z):
  - the progression's name; the last clean key and tempo with the key to play ("Clean in G at
    84 BPM · now in A");
  - the chart in chord symbols, in the take's key (a chart of more than four bars in lines of
    four);
  - the key line: five keys of the cycle around the current one, with the clean ones ticked;
  - the tempo control.
  - **On guitar**, each chord's box is shown on demand (the chord card), from the harmony drills'
    voicing rule, so every client draws the same box.
  - **On bass** (MOT-197, ADR-074), the board marks each chord's root, and its third and fifth
    both above and below it, so the student sees each interval up and down and whether the
    chord is major or minor. Every tone is inside the key's five-fret window, whose first fret
    the plan picks from 0 to 9 for each key; the root is on the lowest string that holds it
    there, and a tone no string reaches in the window is left out. The seventh is marked only
    for the seventh pattern: the chord's own (♭7 on a 7 chord, 7 on a maj7, the key's seventh on
    a triad).
  - **The bass pattern:** a bass take plays one pattern on every bar, by the student's level on
    the tour (`progression_keys.bass_patterns`): the root, a whole note (new, learning); root
    and fifth, half notes (accurate); root, third, fifth, third, quarters (fluent); root,
    third, fifth, seventh, quarters (retained). The line above the chart names it. The take
    sounds exactly those notes in the bass's voice, over the metronome, and never a chord.
- **Rating:** the student rates each take clean, almost or struggled (`self_rating.v2`). The take
  sends its tempo, its note value and the key it was played in. As for a play-along, a take's
  fluency is its effective speed ÷ the target.
- **The summary** says how many keys are clean at the tour tempo: "Clean in 3 of 12 keys at
  85 BPM".
- **Not asked among options**, so the challenge rules on options and second ways don't apply.

## Guide tones

`guide_tone` is tapped on the screen in time with a progression's playback, and so recalled in
the head (MOT-151). While each chord sounds, the student taps a chord tone of it on an empty
fretboard: its third, later its seventh. It connects the harmony to the neck, the first step of
improvising over changes.

- **Items:** every progression of the progression catalog on each of the `guitar` and
  `electric-bass` layouts, keyed `guide_tone:<layout id>:<progression key>`, 20 items.
  - Each item rolls up to `target-chord-tones`, plus `voice-lead` on guitar or
    `play-chord-tone-lines` on bass.
  - An item suits the instruments of its layout.
  - Items are offered like any node's: a path skill's as new, with no prerequisite in practice.
    A progression of more than four bars is planned only once the student is accurate on
    `target-chord-tones`; until then the shorter progressions stand in.
- **In a session**, a guide tone is a focus item of a session in the head, on a layout of the
  student's instruments:
  - never in an in-hand session: nothing is played on the instrument;
  - at most 1 a session, over up to 3 takes. The item ends after a right take, or after its third;
  - it is sized by its 3 takes at its start tempo: each a bar of count-in and the progression
    once, then 5 seconds to see the result.
- **What is asked** is picked each time the item is planned:
  - **the tone:** each chord's third until the student is accurate on the item, then its seventh
    in the key. A written seventh decides. A chord with no written seventh takes its key's: in a
    major progression, the major seventh of I and IV and the minor seventh of every other chord;
    in a minor progression, natural minor's (m7 on i, iv and v, ø7 on ii°, maj7 on ♭III and ♭VI,
    7 on ♭VII), with harmonic minor's 7 on V and °7 on vii°. Any other numeral takes the seventh
    its quality suggests: maj7 on a major chord, m7 on a minor one, ø7 on a diminished one;
  - **the key:** one of the 12 keys of the progression's mode at random, never the key of the
    item's last take. Every take of the item in a session is in the same key;
  - **the tempo:** by the student's level on the item: 60 BPM while new or learning, 72 once
    accurate, 90 once fluent. The student may change the tempo and the note value (a speed
    factor) before a take. A tempo is never graded, but it sets the take's fluency.
- **A take** is in 4/4, one chord a bar, after a bar of count-in. The progression plays once, in
  the chords' voicings (the harmony drills' voicing rule); on the `electric-bass` layout, each
  chord's root also plays under it in the bass voice. In eighths, a chord lasts half a bar, as on
  a play-along.
- **How it is drawn** (Figma 17l; bass 18l):
  - the progression with its numerals and key ("ii – V – I in G") over the playback, and the
    bars as chord symbols, the sounding one highlighted. The chords are named: tapping their
    tone is the skill;
  - the fretboard of frets 0–5 (the open string and frets 1–5), the same window on guitar and
    on bass. Every pitch class lies inside it on both layouts. Nothing is marked on it: a tap
    leaves a dot where it landed;
  - a line naming the layout, the window and the bars hit so far ("Guitar · frets 0–5 · 2 of 2
    in time so far"). A bar's result shows once the bar has passed, never while it sounds.
- **The result** of a take shows each bar's chord as hit or missed. It never names the asked
  notes or draws their places, so the next take in the same key is still asked.
- **Grading** (`timed_taps.v1`): a bar is hit when a tap within it sounds the asked tone, in any
  octave, and no tap within it sounds another note. The take is right only when every bar is
  hit. The take sends its key, tone, tempo, note value and taps.
- **Fluency:** a right take's fluency is its effective speed over the target, 90 BPM in quarters
  (`guide_tones.target_tempo_bpm`), capped at 1, as for a play-along's tempo. The take's latency
  is kept but never judged. So a student accurate at 72 BPM, the tempo the plan gives once
  accurate, reaches the fluency that `fluent` needs.
- **The summary** says how many bars the best take hit: "4 of 4 chords in time".
- **Not asked among options**, so the challenge rules on options and second ways don't apply.

## Songs

A `song` is a published song chart played whole on the instrument in hand: the `use` rung, where
a progression is applied in music (MOT-152). Teachers spend about half of practice on songs.

- **Items:** every published song chart with at least one section tagged with a progression
  (ADR-050, tagged by section since 2026-10-24), on each
  of the `guitar` and `electric-bass` layouts, keyed `song:<layout id>:<song chart id>`. A song
  on guitar and the same song on bass are two items.
  - Its nodes are the nodes, in `progressions.yaml`, of every progression its sections are tagged
    with: a chart whose verse is tagged `I-IV-V-I` rolls up to `common-progressions` and
    `cadences`.
  - A chart withdrawn later is no longer planned; its evidence stays.
- **In a session**, a song is only ever the **application ending** of an in-hand session:
  - the ending plays a subject, main first. For each, when the subject takes new items from the
    `use` rung (its current rung, or the next one with material) and a song practises it, the
    ending is that song; otherwise it is a play-along of the subject, as before;
  - so a session plays at most one song, always last, never as the warm-up, a focus item or the
    review block, and never in a session in the head;
  - a chosen session has an ending when its subtree has a play-along or a song;
  - it is sized at 2 minutes, then 10 seconds to rate it. Like any ending, it is skipped when
    longer than a quarter of the session, so it ends sessions of 10 minutes or more.
- **Which song**, among those that practise the subject: one never rated on the layout first,
  then the one rated longest ago, at random among equals. The song of the student's last in-hand
  session is taken only when no other fits.
- **How it is played** (Figma row 11, frames 11g–11k): the whole chart as written, in its concert
  key with its capo, never transposed. The item names the section that plays the subject's
  progression ("Its verse plays I–IV–I–V"), its first such section. The chart's tempo, when
  stated, is the metronome's target, an aid only (`design/patterns/self-rating.md`). On `guitar`
  the student strums the chords; on `electric-bass` the item says "Play the root of each chord",
  over the same chart, its chord symbols showing each chord's quality.
- **Grading** (`self_rating.v1`): the whole song is rated once, struggled, almost or clean, with
  no tempo, note value or key. Like a single chord, a clean rating is fully fluent: five clean
  ratings on five days make a song fluent.
- **Not asked among options**, so the challenge rules on options and second ways don't apply.

Repertoire statuses, keep-alive reviews, the Songs tile and songs in challenges belong to MOT-76,
which keeps this item and its key.

## Fretboard cells

- **Cells are generated, never authored.** For each skill, each layout lists the strings and
  the fret range whose cells serve it. Every cell in that range is a practice item, keyed
  `fretboard_cell:<layout instrument id>:<string>:<fret>`.
- **Layouts:** cells belong to the layout instrument, so a student who plays acoustic and
  electric guitar practises one set of cells. v1 has two layouts:
  - `guitar`, shared by `guitar` and `electric-guitar`;
  - `electric-bass`.
- **Strings follow the skill's name, which holds on every instrument.** "Find notes on the E
  and A strings" is strings 6 and 5 on guitar, and strings 4 and 3 on bass.
- **Frets 0 to 11:** the open string and the first eleven frets, one of each note. Fret 12
  repeats the open string an octave up, and `find_the_note` already accepts any octave on the
  asked string.
- v1 cells, at 12 frets per string:

  | Layout | `find-notes-root-strings` | `find-notes-top-strings` | Total |
  |---|---|---|---|
  | `guitar` | 24 | 48 | 72 |
  | `electric-bass` | 24 | 24 | 48 |

### Find every instance

`fretboard_cell:find_every_instance` asks a cell by its note: "Tap every A", in the drill's fret
window, on a board with nothing marked. The student taps and untaps places, then checks. How many
places the note has is never shown, since it would let a student rule places out.

- **One answer, graded on every cell it covers** (`multi_tap.v2`). The note is the planned cell's
  note. Each place of the note in the window is right on its cell when tapped and wrong when
  missed. Each other place tapped is wrong on its cell. Every cell of the window counts, whatever
  skill it serves, so an answer can move cells of both `find-notes-root-strings` and
  `find-notes-top-strings`.
- **Accuracy only.** One time covers several taps, so the way has no fluent time, its evidence
  carries no latency, and it never counts toward fluency. Naming and finding the note measure a
  cell's speed. The answer still counts as a right answer of this way on each cell it was right
  on, for choosing the way next time.
- **Asked like the other two ways.** A cell is asked the way it has the fewest right answers,
  `name_the_note`, then `find_the_note`, then `find_every_instance` on a tie. The way has its own
  fret window, picked by the same rules. It isn't asked among options, so it has no second way
  and never comes back.
- **One question per note.** In a session, no two cells of the same layout and note are asked this
  way, since one answer already covers both. The second cell is asked the way it has the next
  fewest right answers instead.
- **About 15 seconds** of the session, against 8 for naming or finding the note.

## Diagram shapes

- **Shapes come from the diagram catalog, never authored.** A family takes the catalog
  diagrams whose key matches its pattern (`basic-guitar-diagrams.md`), and the pattern's
  `{shape}` part says which member each diagram is. A diagram is one practice item, keyed
  `diagram_shape:<diagram id>`: the same shape at another root has other positions, so it is
  another item.
- **Instruments:** a shape suits the instruments its diagram is linked to. It is recalled in
  the head, and an in-hand session on one of those instruments may pick it too, like a
  fretboard cell.
- **Knowledge nodes:** a shape rolls up to its diagram's skill and concept.
- v1 families (tier A of the catalog), on standard guitar:

  | Family | Catalog diagrams | Members | Shapes | Skill |
  |---|---|---|---|---|
  | `caged-grip` | CAGED major grips | C, A, G, E, D | 52 | `map-fretboard-caged` |
  | `major-pentatonic-box` | major pentatonic boxes | Box 1–5 | 47 | `play-pentatonic-positions` |
  | `minor-pentatonic-box` | minor pentatonic boxes | Box 1–5 | 47 | `play-pentatonic-positions` |
  | `triad` | triad arpeggio maps, frets 0–12 | major, minor, diminished, augmented | 48 | `play-arpeggios` |
  | `major-scale-window` | CAGED windows of the major scale | C, A, G, E, D | 52 | `play-scale-positions` |
  | `natural-minor-scale-window` | CAGED windows of the natural minor scale | C, A, G, E, D | 52 | `play-scale-positions` |

  298 shapes in all. Not every member fits inside frets 0–12 at every root (B has no C-shape
  grip there), so a family has fewer than 12 × its members.
- **Name the shape: the options are every member of the family**, in the catalog's order,
  whether or not that member exists at this root. Member names never mention the root, so
  the root shown never gives the answer away.
- **Find the degree: the asked degree** is picked at random among the shape's intervals other
  than its root. The root is shown, so it is never asked.
- Tiers B and C (modes, 3NPS, extensions, substitutions) and "name the degree" (a marker is
  lit and the student names its interval) come later.

## Timed thresholds

- **What a threshold is:** the time a fluent student spends *knowing* the answer: latency
  minus the student's tap time. A student who never did a tap check has a tap time of 0.
  For an exercise with audio, the audio the student has to hear once is also taken off: the
  exercise's sound, or all its sound options added together. Replays are not taken off.
- **What a version records:**
  - `template`, `version` and `effective_from`;
  - `fluent_net_ms`;
  - `source`: `default`, `benchmark` or `calibrated`;
  - the data behind it: `sessions` and `students` (both 0 for a benchmark).
- **Version 1** must be installed before a timed drill reaches students. It is either:
  - a **default**, a fluent time the team sets per drill template as a starting point. Every
    exercise family starts from one, so exercises can reach `fluent` before the team has
    measured them. Defaults (net):

    | Template | Fluent time |
    |---|---|
    | `exercise:text_response` | 6 s |
    | `exercise:image_recognition` | 5 s |
    | `exercise:image_choice` | 5 s |
    | `exercise:audio_recognition` | 4 s after the audio |
    | `exercise:audio_selection` | 4 s after the audio options |
    | `fretboard_cell:name_the_note` | 3 s |
    | `fretboard_cell:find_the_note` | 4 s |
    | `diagram_shape:name_the_shape` | 4 s |
    | `diagram_shape:find_the_degree` | 4 s |
    | `diatonic_chord:numeral_to_chord` | 4 s |
    | `diatonic_chord:chord_to_numeral` | 4 s |
    | `chord_function:chord_to_function` | 3 s |
    | `chord_function:function_to_chord` | 4 s |
    | `chart_progression:chart_to_numbers` | 6 s |
    | `chart_progression:numbers_to_chart` | 8 s |
    | `heard_chord:cadence_then_chord` | 3 s after the sound |
    | `heard_chord:see_then_name` | 4 s |
    | `heard_progression:progression_by_number` | 5 s after the sound |
    | `heard_chord_quality:chord_quality_by_ear` | 2.5 s after the sound |

    The fretboard, diagram shape, harmony and ear defaults stand in until the team benchmarks the drill,
    which needs the drill built first; the benchmark is their version 2.

  - or a **benchmark**, twice the team's median net time on the drill.
- **A benchmark after a default** is added as the next version. It doesn't replace the default.
- **Fluent times are configuration.** Adjusting one means adding a version with a later
  `effective_from` to the catalog. It needs no code change, and an installed version is never
  edited.
- **Calibration** finds the net time that best separates sessions that felt "hard" from the
  rest, and blends it with the current version by sample size.
  - It runs only once a template has **at least 100 felt-rated sessions from at least 20
    students**.
  - One step changes the threshold by at most **±25%**.
  - A new version starts at its `effective_from` and never replaces an older one.
- **Forward only:**
  - Each timed answer is judged by the version in force when it was given, so a new version
    never takes back a level.
  - An answer given before a template has any version counts for accuracy, never for fluency.
    That's why version 1 must be installed before a timed drill reaches students.
  - An untimed template has no fluent time. A guide tone is measured in tempo instead (see
    "Guide tones"); a cell's find every instance answers count for accuracy only.

## Felt questions

- After a session, at most **two** "How did it feel? Easy / About right / Hard" questions, for
  the timed templates practised in that session that have the fewest felt-rated sessions.
- Felt ratings calibrate thresholds and **never** count toward the student's mastery.

## Acceptance

- Every template names a rung of the ladder, and a `second_way` names another template of the
  same item kind.
- Every heard question starts at the same tempo and note value, whatever the level.
- Every chord drill names an open voicing of the chord catalog that exists, every change pair
  names two of the chord drills' voicings, and no pair is listed twice in either order.
- The chord drills' chord symbols are the chords of their voicings.
- A change target version 1 is installed before chord changes reach students.
- `guide_tones` gives a tempo for every knowledge level, and its fret window holds every pitch
  class on each of its layouts.
- `progression_keys.key_order` holds each of the 12 major keys once. Its layouts exist, and
  every bass tour's chord tones fall inside their key's window on the `electric-bass` layout.
- `progression_keys.bass_patterns` names a pattern for every knowledge level.
- For every start in `chord_drills.bass_window_start_frets`, every bass chord drill's root and
  the fifth above it, and both roots of every root change, fit one window of the
  `electric-bass` layout.

- Installing on an empty database twice gives identical template and threshold IDs.
- The generated cells for a layout are exactly the strings and frets listed. A string the
  layout's instrument doesn't have fails the installation.
- Every `skill` key exists in the knowledge map and suits the layout's instruments.
- Every family matches at least one catalog diagram, every matched diagram's `{shape}` is
  one of its family's members, and no diagram belongs to two families.
- Installing aborts if a row with a fixed ID already exists with different data.
- Every chord a harmony item can draw on guitar (every key's triads, every progression's chords
  in every key) has an active voicing in the chord catalog.
