Data Tablet Tabs organize the entries in the Data Tablet. Entries must be sorted into one of these.

Data Tablet Tabs have the following fields:
* `"icon"`: an object whose `id` field determines what item to use for gui display.
* `"name"`: a component that determines what name to display.
* `"placement"`: an object that controls sorting order of this tab. It has the following fields:
  * `"place_before"`: **optional** string that must be either the identifier of another tab, or `datanessence:all` - this tab will appear _before_ either the specified tab, or every other tab. If omitted, `place_after` must exist!
  * `"place_after"`: **optional** string that must be either the identifier of another tab, or `datanessence:all` - this tab will appear _after_ either the specified tab, or every other tab. If omitted, `place_before` must exist!

An example Data Tablet Tab:
```json
{
  "icon": {
    "id": "datanessence:data_tablet"
  },
  "name": {
    "translate": "data_tablet.tabs.basics.name"
  },
  "placement": {
    "place_before": "datanessence:all"
  }
}
```