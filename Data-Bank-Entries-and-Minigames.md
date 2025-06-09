Data Bank Entries are what is shown in a Data Bank's gui to unlock new Data Tablet Entries. They determine the tier of that entry, and, if the field is present, also determine what minigames must be completed to unlock it. These **must** be located in `<datapack root>/data/<your namespace>/datanessence/data_tablet/data_bank_entries/`. It is also recommended to split them into tier subfolders, e.g. `tier_1` or `tier_2` for neatness.

Data Bank Entries have the following fields:
* `"icon"`: an object whose `id` field determines the item to display for the icon in the gui.
* `"tier"`: an integer that sets what tier this shows up in the gui at. Data Tablet Entries themselves can and often will determine other prerequisites for showing up. While there is technically no limit to tier numbers, it is recommended to keep it within the mod's standard 1 to 8 range.
* `"name"`: a component that contains the name to be displayed in the gui.
* `"entry"`: the id of the Data Tablet Entry that this unlocks.
* `"minigames"`: **optional**; if present this is an array of minigame objects, which are defined below.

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
As noted before, the `minigames` field is an array of minigame objects. You must always define the `type` of minigame, but some types have additional parameters.

Built-in minigame types as of alpha-earlygame13:
* `datanessence:minesweeper`: a somewhat nonstandard variant of Minesweeper. Available parameters: `bombs` (integer) sets the bomb count; `size` (integer) sets the board size.
* `datanessence:wire`: a connections puzzle. Available parameters: `tiles` (tile object array) determines what tiles are where on the board. A tile has the following fields:
  * `x`: the X position of the tile.
  * `y`: the Y position of the tile.
  * `type`: integer determining tile type. 1 is a start point of a connection; 2 is an end point; and 3 is an intermediate midpoint.
  * `essence`: integer determining what sprite set and line color to use for this tile. From 0 to 3, they are Industrial, Lunar, Natural, and Exotic.
* `datanessence:traces`: a flow puzzle. Available parameters: `size` (integer) sets the board size; `tiles` (tile object array) determines what tiles are where on the board. A tile has the following fields:
  * `x`: the X position of the tile.
  * `y`: the Y position of the tile.
  * `type`: integer determining tile type. 1 is a start point of a connection; 2 is an end point.
  * `essence`: integer determining what sprite set and line color to use for this tile. From 0 to 3, they are Industrial, Lunar, Natural, and Exotic.
* `datanessence:color_mixing`: a puzzle based on CMYK color mixing. Available parameters: `colorLevels` (integer) sets how many notches the intensity slider has; `maxManipulations` (integer) sets move count; `startColor` (integer array) the 3 integers determine R, G, and B of the starting color; `colorManipulations` (color manipulation object array) determines the color the player needs to mix - not always the only way of getting that particular color;  A color manipulation has the following fields:
  * `maxIntensity`: integer, should be the same as `colorLevels`.
  * `intensity`: integer, what the intensity slider has been set to for this manipulation.
  * `color`: an array of 3 integers that set the R, G, and B of this color manipulation. Should be one of magenta `[255, 0, 255]`, cyan `[0, 255, 255]`, or yellow `[255, 255, 0]`.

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