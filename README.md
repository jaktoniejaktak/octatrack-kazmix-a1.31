# A1.31 OctaBam — LFO Designer randomizer

A1.31 / BUILD=32 continues A1.30. Hold **LFO**, then tap an audio or MIDI
track key to randomize that track's 16 LFO Designer values immediately. The
track key still selects the track. Existing interpolation choices stay in
place. The display shows `T# LFO RND` or
`M# LFO RND`. The stock Designer setter updates the live waveform and marks
the Part dirty for normal saving. No effect or TOOLS setting changed.

Both USB identities are in `build/`: KazOT1 (`000000000001`) and KazOT2
(`000000000002`). Each has BIN, SYX, and RMX files. See
`A1.31_BUILD_CHECK.md` and `A1.31_HARDWARE_TEST.md` for build checks and
the remaining hardware test.

The source snapshot and its build notes are under
`mygit/A1.31_OCTABAM_LFO_DESIGNER_RANDOM/` in this workspace.
