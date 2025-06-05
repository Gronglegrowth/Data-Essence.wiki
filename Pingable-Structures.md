The Signal Tracker can seek out any structure properly registered as a Pingable Structure. Pingable Structures are defined in a datapack registry, with the file name acting as its identifier and its contents telling the game what structure to locate, some progression criteria, and display parameters. These must be located at `<datapack root>/data/<your namespace>/datanessence/pingable_structures`.

Pingable Structures have the following fields:
* `structure`: the id of the structure to locate.
* `advancement`: the advancement that must be completed for this structure to show its proper icon, instead of a `?`.
* `requiredAdvancement`: **optional** advancement that must be completed for this structure to be revealed in the Signal Tracker at all.
* `icon`: has three fields - `texture` is the identifier of an icon sheet; `u` and `v` are from where to take a 16x icon texture from that sheet.
* `color1`: an array of 3 integers that sets the RGB of the first color of a pair to fade between.
* `color2`: an array of 3 integers that sets the RGB of the second color of a pair to fade between.

Here is an example Pingable Structure:
```json
{
  "structure": "datanessence:abandoned_factory",
  "advancement": "datanessence:exploration/find_abandoned_factory",
  "requiredAdvancement": "datanessence:datanessence",
  "color1": [
    169,
    0,
    215
  ],
  "color2": [
    255,
    111,
    224
  ],
  "icon": {
    "texture": "datanessence:textures/gui/structure_icons.png",
    "u": 48,
    "v": 0
  }
}
```