# A1.31 OctaBam — LFO Designer Randomizer

**Firmware:** A1.31 · **Build:** 32 · **Base:** A1.30 / OctaBam OS 1.40C

A custom Octatrack firmware build. A1.31 adds an immediate LFO Designer
randomizer: hold **LFO**, then tap **T1–T8** or **M1–M8**. The selected
track's 16 Designer values are randomized; its interpolation settings and
other tracks stay unchanged. The track key still selects the tapped track.
The display shows `T# LFO RND` or `M# LFO RND`.

## Release assets

Upload these six files to the GitHub Release. Choose the KazOT identity that
matches your setup.

| Identity | Serial | BIN | SYX | RMX |
|---|---|---|---|---|
| KazOT1 | `000000000001` | `A1.31_OCTABAM_LFO_DESIGNER_RANDOM_KazOT1.bin` | `A1.31_OCTABAM_LFO_DESIGNER_RANDOM_KazOT1.syx` | `A1.31_OCTABAM_LFO_DESIGNER_RANDOM_KazOT1.RMX` |
| KazOT2 | `000000000002` | `A1.31_OCTABAM_LFO_DESIGNER_RANDOM_KazOT2.bin` | `A1.31_OCTABAM_LFO_DESIGNER_RANDOM_KazOT2.syx` | `A1.31_OCTABAM_LFO_DESIGNER_RANDOM_KazOT2.RMX` |

## Verification

The ColdFire build completed. Both SYX containers report firmware version
1.31 and valid checksums. Both BIN files passed payload and checksum
round-trip checks and independent decoding. Each identity's extracted SYX
image matches its RMX image byte for byte.

**Hardware status:** A1.31 has not yet been verified on an Octatrack. The
build and container checks do not confirm hardware behavior.

## SHA-256

Verify downloaded files against these hashes:

```text
a6c00c8d5e234cc22389755e420cf40e8a0fd3973b2f09d093a6c352d22a2e2c  A1.31_OCTABAM_LFO_DESIGNER_RANDOM_KazOT1.bin
e51ad84dcd3bccc04bc346db6b031df6cc9e3cc298d333645f23fa99413b4114  A1.31_OCTABAM_LFO_DESIGNER_RANDOM_KazOT2.bin
a6a152b7b31db4820c0bccc4d113babd901cf8b5fb578fd66834b2331d15e5d8  A1.31_OCTABAM_LFO_DESIGNER_RANDOM_KazOT1.syx
ac6a1a964fca595d43fdfbbce0f7f0e9199fee6bb9901fa1df17e5f98a3d32d5  A1.31_OCTABAM_LFO_DESIGNER_RANDOM_KazOT2.syx
8484ddf929ad4262b6e25d1d91d9d2e6fa60d67ee232211d8919cde2487a590a  A1.31_OCTABAM_LFO_DESIGNER_RANDOM_KazOT1.RMX
b96547011706fecef0f22596014f9330e44e773f7e7291fa35e0af926976a01b  A1.31_OCTABAM_LFO_DESIGNER_RANDOM_KazOT2.RMX
```

## Project notes

The release package should include the cumulative `A1.31_SHORTCUTS.md`,
`A1.31_BUILD_CHECK.md`, `A1.31_HARDWARE_TEST.md`, and
`A1.31_MODULE_PROVENANCE.md` alongside the source snapshot. Keep the hardware
test status current if the build is later tested on a device.

**Suggested GitHub release title:** `A1.31 OctaBam — LFO Designer Randomizer`

**Suggested tag:** `A1.31`
