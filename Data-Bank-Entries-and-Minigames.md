## Overview
Data Bank Entries are what is shown in a Data Bank's gui to unlock new Data Tablet Entries. They determine the tier of that entry, and, if the field is present, also determine what minigames must be completed to unlock it. These **must** be located in `<datapack root>/data/<your namespace>/datanessence/data_tablet/data_bank_entries/`. It is also recommended to split them into tier subfolders, e.g. `tier_1` or `tier_2` for neatness.

Data Bank Entries have the following fields:
* `"icon"`: an object whose `id` field determines the item to display for the icon in the gui.
* `"tier"`: an integer that sets what tier this shows up in the gui at. Data Tablet Entries themselves can and often will determine other prerequisites for showing up. While there is technically no limit to tier numbers, it is recommended to keep it within the mod's standard 1 to 8 range.
* `"name"`: a component that contains the name to be displayed in the gui.
* `"entry"`: the id of the Data Tablet Entry that this unlocks.
* `"minigames"`: **optional**; if present this is an array of minigame objects, which are defined below.

### Example
An example Data Bank Entry, without any minigames:
```json
{
  "icon": {
    "id": "datanessence:data_drive"
  },
  "tier": 1,
  "name": {
    "translate": "data_tablet.pages.automation.name"
  },
  "entry": "datanessence:machinery/automation"
}
```

***
## Minigames
As noted before, the `minigames` field is an array of minigame objects. You must always define the `type` of minigame, but several types have additional fields. This list was last updated as of alpha-song_of_the_factory10:

### Built-in Minigame Types
#### Minesweeper
* Description: A somewhat nonstandard variant of minesweeper. Boards are randomly-generated based on given size and bomb count.
* Type: `datanessence:minesweeper`
* Minesweeper Field `bombs`: Integer, sets the bomb count.
* Minesweeper Field `size`: Integer, sets the radius of the board (e.g. entering 2 would give you a 5x5 board).

#### Wandering Wires
* Description: The player must connect nodes of matching Essence types from start nodes to end nodes without overlapping, using intermediate nodes as necessary.
* Type: `datanessence:wire`
* Wires Field `tiles`: An array of Tiles; sets which pieces are where on the board.
  * Tile Field `type`: Integer, may be `1` (start node), `2` (end node), `3` (intermediate node).
  * Tile Field `x`: Integer, the X coordinate of the tile.
  * Tile Field `y`: Integer, the Y coordinate of the tile.
  * Tile Field `essence`: Integer, defines what sprite set, line color, and color symbol to use for this tile. Zero-indexed, they map to Industrial, Lunar, Living, and Prime.

#### Essence Flow
* Description: A flow puzzle, involving Essence types.
* Type: `datanessence:traces`
* Traces Field `size`: Integer, sets the radius of the board (e.g. entering 2 would give you a 5x5 board).
* Traces Field `tiles`: An array of Tiles; sets which pieces are where on the board.
  * Tile Field `type`: Integer, may be `1` (start node), `2` (end node).
  * Tile Field `x`: Integer, the X coordinate of the tile.
  * Tile Field `y`: Integer, the Y coordinate of the tile.
  * Tile Field `essence`: Integer, defines what sprite set, line color, and color symbol to use for this tile. Zero-indexed, they map to Industrial, Lunar, Living, and Prime.

#### Shifting Hues
* Description: A puzzle based on CMYK color mixing, where the player has to create a target color from a limited quantity of Cyan, Magenta, and Yellow primaries. The order of the colors matters, as does what the intensity slider is set to. _This puzzle will be bypassed if the player has color assist mode on!_
* Type: `datanessence:color_mixing`
* Color Mixing Field `colorLevels`: Integer, sets how many notches the intensity slider has.
* Color Mixing Field `maxManipulations`: Integer, sets the move count - if this is exceeded the player will need to restart.
* Color Mixing Field `startColor`: Integer array, sets the RGB of the initial color. This is typically [255,255,255] (white).
* Color Mixing Field `colorManipulations`: Array of Color Manipulations, ultimately determining both the color the player needs to mix and the "intended solution" (but not necessarily the only one).
  * Color Manipulation Field `maxIntensity`: Integer, should be the same as `colorLevels`.
  * Color Manipulation Field `intensity`: Integer, which notch the intensity slider is set to for this manipulation.
  * Color Manipulation Field `color`: Integer array, sets the RGB of this color manipulation. Must be one of cyan `[0, 255, 255]`, magenta `[255, 0, 255]`, or yellow `[255, 255, 0]`.

#### Luminous Redirection
* Description: A typical use-mirrors-to-redirect-lasers puzzle, featuring a simple color mixing mechanic following the additive rule of light (RGB).
* Type: `datanessence:laser`
* Laser Field `tiles`: An array of Tiles; sets which pieces are where on the board.
  * Tile Field `x`: Integer, the X coordinate of the tile.
  * Tile Field `y`: Integer, the Y coordinate of the tile.
  * Tile Field `color`: String, the color of the tile. One of `red`, `green`, `blue`, `cyan`, `magenta`, `yellow`, `white`. Only used for Emitters, Goals, and Filters.
  * Tile Field `type`: String, the piece type. One of `emitter`, `goal`, `mirror`, `splitter`, `prism`, `filter`, `wall`.
  * Tile Field `rotation`: String, the rotation of the piece. One of `up`, `down`, `left`, `right`.

### Example
An example Data Tablet Entry with two minigames:
```json
{
  "icon": {
    "id": "datanessence:fabricator"
  },
  "tier": 1,
  "minigames": [
    {
      "type": "datanessence:traces",
      "tiles": [
        {
          "x": 5,
          "y": 5,
          "type": 1,
          "essence": 0
        },
        {
          "x": 8,
          "y": 9,
          "type": 2,
          "essence": 0
        },
        {
          "x": 6,
          "y": 8,
          "type": 1,
          "essence": 1
        },
        {
          "x": 9,
          "y": 9,
          "type": 2,
          "essence": 1
        }
      ],
      "size": 2
    },
    {
      "type": "datanessence:color_mixing",
      "colorManipulations": [
        {
          "maxIntensity": 4,
          "intensity": 4,
          "color": [
            255,
            0,
            255
          ]
        },
        {
          "maxIntensity": 4,
          "intensity": 4,
          "color": [
            0,
            255,
            255
          ]
        }
      ],
      "startColor": [
        255,
        255,
        255
      ],
      "maxManipulations": 10,
      "colorLevels": 4
    }
  ],
  "name": {
    "translate": "data_tablet.pages.fabricator.name"
  },
  "entry": "datanessence:basics/fabricator"
}