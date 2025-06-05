Data Tablet Tabs organize the entries in the Data Tablet. Entries must be sorted into one of these.

Data Tablet Tabs have the following fields:
* `"icon"`: an object whose `id` field determines what item to use for gui display.
* `"name"`: a component that determines what name to display.
* `"priority"`: an integer that determines the ordering of this tab in the gui. Note that higher numbers are placed higher, and lower numbers are placed lower. Negatives are supported.

An example Data Tablet Tab:
```json
{
  "icon": {
    "id": "datanessence:data_tablet"
  },
  "name": {
    "translate": "data_tablet.tabs.basics.name"
  },
  "priority": 5
}
```