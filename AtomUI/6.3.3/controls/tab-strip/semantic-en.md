# TabStrip Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `item` | semantic-item | T:AtomUI.Theme.Styling.TabStripItemStyle | T:AtomUI.Desktop.Controls.TabStripItem | multiple |  |  | ✓ |  | `6.2.0` |

## Abstract template

`{x:Type atom:TabStrip}`

- `T:Avalonia.Controls.Border@12.2.1` `Frame` (internal-observable)
  - `T:Avalonia.Controls.Panel@12.2.1` `AlignWrapper` (internal-observable)
    - `T:Avalonia.Controls.Border@12.2.1`
      - `T:Avalonia.Controls.DockPanel@12.2.1` `HeaderLayout` (internal-observable)
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `HeaderStartExtraContent` (internal-observable)
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `HeaderEndExtraContent` (internal-observable)
        - `T:AtomUI.Desktop.Controls.TabScrollViewer` `PART_TabsContainer` (internal-observable)
          - `T:Avalonia.Controls.Panel@12.2.1`
            - `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` `PART_ItemsPresenter` (internal-observable)
            - `T:Avalonia.Controls.Border@12.2.1` `PART_SelectedItemIndicator` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ItemsPresenter` | `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` | internal-observable |
| `PART_SelectedItemIndicator` | `T:Avalonia.Controls.Border@12.2.1` | internal-observable |
| `PART_TabsContainer` | `T:Avalonia.Controls.Control@12.2.1` | internal-observable |
