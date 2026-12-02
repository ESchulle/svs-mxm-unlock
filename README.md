# SVS MxM Unlock Mod

Enables **Male x Male H-scenes** and possibly more scenes too (in early testing).

## Two Versions of the mod

**Silent** `SVS_MalexMale_S_v1.0` for all males to be silent in hscenes <br>
**"Deeper tone" female breath sounds** `SVS_MalexMale_v1.0` for all males to moan and make noises in hscenes

!! NONE PLAY NORMAL DIALOGUE IN SCENES !!

## Status

- [x] MxM H-scenes run
- [?] MxMxM H-scenes run
- [x] Expressions fixed for missing male personality IDs
- [x] Female voice replaced with silence or breaths
- [x] Female dialogue text cleared
- [ ] Custom rewritten lines (TODO)
- [ ] Optional real male voice clips (TODO)

## How it works

For each personality ID (example `100`):

`abdata/h/list/voice/breath/c100/000_01.unity3d` |  Handles breathing noises and facial motions in Hscenes.<br>
`abdata/h/list/voice/general/c100/000_01.unity3d` |  Handles voice lines and facial motions in Hscenes.<br>
`abdata/h/list/voice/heart/c100/000_01.unity3d` |  Handles voice lines as well? (maybe the inner dialogue lines) and facial motions in Hscenes.<br>
`abdata/sound/data/pcm/c100/000_01/002/00.unity3d` |  The audio itself (testing how relevant).<br>
`abdata/sound/data/pcm/c100/000_01/003/00.unity3d` |  The audio itself (testing how relevant).

## Installation

1. Copy the mod files into your game directory.

## Do it yourself

To pick and choose which personalities have and do not have noises:

1. **SVS_MaleSilence** and **SVS_MaleBreathF** are additional folders that contain a `000_01.unity3d` file. Pick one file from the two.
2. In `abdata/h/list/voice/breath` find the personality you wish to edit, and replace the file in that folder with the new file.
   1. c100
   1. c101
   1. c102
   1. c103
3. Done.

## Known issues

- Many, will update soon. Report issues above.

## Disclaimer

This mod is fan-made and not affiliated with ILLGAMES.
Use at your own risk.
