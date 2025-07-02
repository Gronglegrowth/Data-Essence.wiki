Data Tablet Entries are what is shown in the Data Tablet as documentation.

Data Tablet Entries have the following fields:
* `"icon"`: an item whose `id` field determines what item to display in the entry browser.
* `"x"`: the X position in the entry browser.
* `"y"`: the Y position in the entry browser.
* `"name"`: component determining the name to display in both the entry browser and the page title.
* `"flavor"`: **optional** component determining "flavor text" that displays below the name in the entry browser.
* `"is_default"`: **optional** boolean, if `true` this entry does not need to be unlocked at a Data Bank to see and is there from the start. Defaults to `false`.
* `"parents"`: array of entry ids that are considered prerequisites of this entry. If a player does not have all of an entry's parents, it will not be unlockable in a Data Bank even if they are on the right tier. Entries that share a tab with their parent entries will feature glowing lines that flow from parent to child entry.
* `"critical"`: **optional**, determines if this entry is critical data - required to tier up. Defaults to `false`.
* `"pages"`: an array of page objects, which set the actual contents of the entry. A page has the following fields:
  * `type`: the type of page. The following built-in ones exist:
    * `datanessence:text`: standard text page. Use the `text` component field to set what text to display.
    * `datanessence:item`: text page with an item display. The `text` field works as before. Set the `item` field's `id` to the desired item to display.
    * `datanessence:crafting`: displays an array of recipes, as well as an optional `text` field. `recipes` is an array populated with recipe ids. Note that the data tablet can not display all recipe types; typically only DnE recipe types, and vanilla crafting and smelting, are valid.
    * `datanessence:multiblock`: displays a Databank multiblock with an in-world-preview button. The `multiblock` field should be set to the id of the desired Databank multiblock.
* `"completion_stages"`: **optional** array of completion stage objects, which allows for an entry to dynamically change its contents based on advancements. Critical entries will not count as unlocked until all completion stages have been achieved. A completion stage has the following fields:
  * `completion_advancements`: array of advancement ids required for this stage to be considered complete.
  * `name_override`: same as the proper `name` field. Overrides the name for this stage.
  * `flavor_override`: same as the proper `flavor` field. Overrides the flavor text for this stage.
  * `icon_override`: same as the proper `icon` field. Overrides the icon for this stage.
  * `pages`: same as the proper `pages` field.

Here is an example Data Tablet Entry:
```json
{
  "icon": {
    "id": "datanessence:essence_burner"
  },
  "tab": "datanessence:essence_manipulation",
  "critical": true,
  "x": 0,
  "y": 0,
  "pages": [
    {
      "type": "datanessence:text",
      "text": {
        "translate": "data_tablet.pages.essence_burner.page1.text"
      }
    },
    {
      "type": "datanessence:crafting",
      "text": {
        "translate": "data_tablet.pages.essence_burner.page2.text"
      },
      "recipes": [
        "datanessence:fabrication/essence_burner"
      ]
    }
  ],
  "name": {
    "translate": "data_tablet.pages.essence_burner.name"
  },
  "completion_stages": [
    {
      "completion_advancements": [
        "datanessence:progression/place_essence_burner"
      ],
      "pages": [
        {
          "type": "datanessence:text",
          "text": {
            "translate": "data_tablet.pages.essence_burner.page1.incomplete_text"
          }
        },
        {
          "type": "datanessence:crafting",
          "recipes": [
            "datanessence:fabrication/essence_burner"
          ]
        }
      ]
    }
  ]
}
```