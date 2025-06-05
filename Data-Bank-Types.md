Data Banks determine their contents by the `type` field in their block data. Data Bank Types are defined in a datapack registry, with the file name acting as its identifier and its contents telling the game which entries to show for that type. These **must** be located at `<datapack root>/data/<your namespace>/datanessence/data_tablet/data_bank_types`.

Data Bank Types contain the following fields:
* `"add"`: An array of Data Bank Entries that this type should contain.
* `"remove"`: An array of Data Bank Entries that will be removed from this type's entry list. Intended for easier modification of built-in types for modpacks.

Here is an example Data Bank Type:
```{
  "add": [
    "datanessence:tier_1/charger",
    "datanessence:tier_1/essence_bombs",
    "datanessence:tier_1/essence_sword",
    "datanessence:tier_2/ancient_rock"
  ],
  "remove": [
  ]
}