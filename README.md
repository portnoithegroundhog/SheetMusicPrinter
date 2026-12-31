# Sheet Music Printer & Player

Import music from JSON editors, MusicXML, LilyPond, or MIDI; label structural
sections; assign each independent line a role, instrument name, voice, color,
and stereo pan; play it back; and print a proportional score with a scale
system & legend, chord table, and annotations.

## Reading the score

Horizontal position is time in seconds. Blank space is silence. Each line has
its own color. Plain D-wedge noteheads are used for unquantized music; flagged
heads (whole/half/quarter/eighth/16th/32nd) appear when the source carries
valid quantized notation. System and page breaks prefer points where every
sounding note has ended.

## Pitch fidelity

Non-12-TET intervals need a format that stores pitch itself. Editor JSON
carries exact frequencies and is the truth. MIDI carries semitone note
numbers plus per-channel pitch bend, which may not reproduce non-12-TET
intervals. LilyPond quarter-tone names are exact only to 50 cents.

## Use

Open `index.html` in a browser. Everything runs locally; imports, autosave,
and exports stay on your machine.

## Layouts

Three layouts co-exist as divisions you can combine and order:
Introduction (whole piece in order), Unique sections (each distinct section
once, with play-order instructions and variants), and Instrument sheets
(one musician's lines bold in color, the rest grayed, with a pitch list for
tuning custom instruments). Annotations (scale system & legend, chord table)
print after the score.
