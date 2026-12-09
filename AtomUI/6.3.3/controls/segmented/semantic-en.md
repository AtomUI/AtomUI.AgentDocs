# Segmented Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `icon` | semantic-icon | T:AtomUI.Theme.Styling.SegmentedIconStyle | T:AtomUI.Controls.IconPresenter@6.3.3 | multiple |  |  | ✓ |  | `6.2.0` |
| `item` | semantic-item | T:AtomUI.Theme.Styling.SegmentedItemStyle | T:AtomUI.Desktop.Controls.SegmentedItem | multiple |  |  | ✓ |  | `6.2.0` |
| `label` | semantic-label | T:AtomUI.Theme.Styling.SegmentedLabelStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |

## Abstract template

`{x:Type atom:Segmented}`

- `T:Avalonia.Controls.Border@12.2.1` `Frame` (internal-observable)
  - `T:Avalonia.Controls.Panel@12.2.1`
    - `T:AtomUI.Controls.Commons.SegmentedThumb@6.3.3` `PART_SelectedThumb` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` `PART_ItemsPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_SelectedThumb` | `T:AtomUI.Controls.Commons.SegmentedThumb@6.3.3` | internal-observable |
