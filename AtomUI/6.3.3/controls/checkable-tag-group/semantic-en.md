# CheckableTagGroup Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `item` | semantic-item | T:AtomUI.Theme.Styling.CheckableTagGroupItemStyle | T:AtomUI.Desktop.Controls.CheckableTag | multiple |  |  | ✓ |  | `6.2.0` |

## Abstract template

`{x:Type atom:CheckableTagGroup}`

- `T:AtomUI.Desktop.Controls.CheckableTagItemsControl` `PART_CheckableTagItems` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_CheckableTagItems` | `T:Avalonia.Controls.Primitives.SelectingItemsControl@12.2.1` | internal-observable |
