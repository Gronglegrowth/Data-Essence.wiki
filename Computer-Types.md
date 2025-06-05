Computers use a `type` field in their block data to determine what contents they show, which must match the id of a Computer Type. Computer Types are defined in a datapack registry, with the file name acting as its identifier and its contents telling the game which files to show for that type. They must be located at `<datapack root>/data/datanessence/computer_types/`.

Computer Types have the following fields:
* `files`: an array of file objects. Each file has a `type` field, and one or more parameters for that type. As of alpha-earlygame13, there is only one file type, `datanessence:text`, which has a `text` component field that sets the text to display and an optional `rtl` boolean for RTL text rendering (used in the mod for text in the ancient font).

Here is an example Computer Type with several files and RTL text rendering:
```json
{
  "files": [
    {
      "type": "datanessence:text",
      "text": {
        "translate": "computer.generic.signal_from_mountains"
      }
    },
    {
      "type": "datanessence:text",
      "text": {
        "translate": "computer.generic.poem_01",
        "font": "datanessence:ancient"
      },
      "rtl": true
    },
    {
      "type": "datanessence:text",
      "text": {
        "translate": "computer.astronomy_tower_01.lunar_strikes_1"
      }
    },
    {
      "type": "datanessence:text",
      "text": {
        "translate": "computer.astronomy_tower_01.lunar_strikes_2"
      }
    },
    {
      "type": "datanessence:text",
      "text": {
        "translate": "computer.astronomy_tower_01.lunar_strikes_3"
      }
    }
  ]
}
```