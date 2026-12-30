# A1.31 

**Firmware:** A1.31 · **Build:** 32 · **Base:** A1.30 / OctaBam OS 1.40C

Custom Octatrack firmware by Kazeko & Bob, built on OctaBam with modules from Modwerk. Release folders contain the firmware, source, checksums, and documentation.

## Release assets

| Identity | Serial | BIN | SYX | RMX |
|---|---|---|---|---|
| KazOT1 | `000000000001` | `A1.31_OCTABAM_LFO_DESIGNER_RANDOM_KazOT1.RMX` |
| KazOT2 | `000000000002` | `A1.31_OCTABAM_LFO_DESIGNER_RANDOM_KazOT2.RMX` |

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
