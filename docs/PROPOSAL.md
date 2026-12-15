# Proposed Changes
In general, I would like to half the width of all fonts. This would help expand the text size without overreaching the space they would normally take.

I can also override the kana graphics with letters, assuming they would not be used at any point as long as this mod is activated.

## Bank C0 - Field
### Big Fonts
### Y/N Options, Gil Count
Since there are tilemaps dedicated to them, the path of least resistance is to edit them directly (see [$D340 below](#d340-tilemap)).

#### $90F7 Tileset for Y/N Window
The tilesets for setting up the Y/N options will also have to be edited, too.

#### $D340 Tilemap
The "giru" kanas can be replaced by just a "G". Showing the initial should be enough.

For the Y/N options, the tilemap contains three unique kanas total. With each using 4 (2x2) tiles, that's 12 tiles total. Each letters for localization uses 2 (1x2) tiles max, but the number of unique letters (including cases) varies:
|Lang|Yes|Size|No|Size|Total|Tiles
|---|---|---|---|---|---|-
|English|Yes|3|No|2|5|10
|German|Ja|2|Nein|4|6|12
|French|Oui|3|Non|3|6|12
|Italian|Sì|2|No|2|4|8
|Spanish|Sí|2|No|2|4|8

Fortunately, among the locazations, their max size matches the original Japanese, and that's assuming all letters use 2 tiles each.

## Bank C1 - Battle Graphics
### Big Fonts
### Small Fonts

## Bank C3 - Cutscenes
### $EB00 Big Fonts Tilemap
The tiles normally used for kana can be repurposed for latin letters.

## Bank D4
### $9E20 "Miss" Output
Just edit the kana directly in the tilemap here.