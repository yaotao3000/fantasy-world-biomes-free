# Fantasy World Biomes · Free Starter 2.0

Three illustrated regions for an RPG journey. [Download the MIT edition](https://github.com/yaotao3000/fantasy-world-biomes-free/releases/tag/v2.0.0) or [explore all 12 biomes, 28 map designs and 18 sounds on itch.io](https://yaotao3000.itch.io/world-map-terrain-symbols).

![Elderfall, a river beneath the elven bridges](thumbnails/640x360_ui_banners/01_elven_forest.png)

| Region | Scene | 20-second stereo loop |
|---|---|---|
| Elderfall | [Forest bridges](RenPy_Web_JPG/scenes/1920x1080_jpg/01_elven_forest.jpg) | [Brook and leaves](Audio_WAV/01_leaves_and_brook.wav) |
| Bellwind Quay | [Coastal port](RenPy_Web_JPG/scenes/1920x1080_jpg/03_coastal_port.jpg) | [Gulls and breakers](Audio_WAV/03_breakers_and_gulls.wav) |
| Amberbrook | [Harvest valley](RenPy_Web_JPG/scenes/1920x1080_jpg/09_harvest_valley.jpg) | [Watermill](Audio_WAV/09_mill_by_the_river.wav) |

## Try a region

1. Open [regions_manifest.json](regions_manifest.json). Resolve paths from the repository root. The map uses a 1600 × 900 coordinate space.
2. Use the 1920 × 1080 PNG as a background or the JPG for a smaller build. Match its ID to the portrait card, landscape banner and landmark badge. Each of the nine cards is 600 × 900.
3. Loop the corresponding WAV, then crossfade to [night camp](Audio_WAV/18_night_camp.wav) after dark. Each track contains 960,000 stereo frames at 48 kHz.

In Godot, assign the image to a TextureRect set to Keep Aspect Covered and the WAV to an AudioStreamPlayer. In Unity, use a Sprite and enable Loop on the AudioSource. In Ren'Py, copy the JPG to images and the WAV to audio, then use the following lines inside a label.

```renpy
scene expression "images/01_elven_forest.jpg"
play music "audio/01_leaves_and_brook.wav" fadein 1.0 loop
```

Four classic symbols include SVG vectors, individual transparent PNGs and JSON atlases. The three matching badges also include 256 px PNGs.

## Twelve-region overview

![Thumbnail guide to all twelve regions](Preview/upgrade-poster.jpg)

Only the three regions in the table are supplied as usable scenes. The other nine appear in the thumbnail guide. The interactive Godot map belongs to the complete edition.

## License and production

Small Hours releases this repository under the [MIT license](LICENSE). Keep the copyright and license notice when redistributing files. This grant covers this repository only. Separate store downloads have their own terms.

Gemini generated the landscape illustrations, which the publisher selected by hand. AI assisted the vector work, writing, code and sound design. The audio was synthesized locally with DSP. See [production notes](AI-DISCLOSURE.txt).
