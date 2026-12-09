# TabControl Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `content` | semantic-content | T:AtomUI.Theme.Styling.TabControlContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | single |  |  |  |  | `6.2.0` |
| `header` | semantic-header | T:AtomUI.Theme.Styling.TabControlHeaderStyle | T:Avalonia.Controls.Border@12.2.1 | single |  |  |  |  | `6.2.0` |
| `indicator` | semantic-indicator | T:AtomUI.Theme.Styling.TabControlIndicatorStyle | T:Avalonia.Controls.Border@12.2.1 | single |  |  |  |  | `6.2.0` |
| `item` | semantic-item | T:AtomUI.Theme.Styling.TabControlItemStyle | T:AtomUI.Desktop.Controls.TabItem | multiple |  |  | ✓ |  | `6.2.0` |

## Abstract template

`{x:Type atom:TabControl}`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `Frame` (internal-observable)
  - `T:Avalonia.Controls.DockPanel@12.2.1`
    - `T:Avalonia.Controls.Panel@12.2.1` `PART_AlignWrapper` (internal-observable)
      - `T:Avalonia.Controls.Border@12.2.1`
        - `T:Avalonia.Controls.DockPanel@12.2.1` `HeaderLayout` (internal-observable)
          - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `HeaderStartExtraContent` (internal-observable)
          - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `HeaderEndExtraContent` (internal-observable)
          - `T:AtomUI.Desktop.Controls.TabScrollViewer` `PART_TabsContainer` (internal-observable)
            - `T:Avalonia.Controls.Panel@12.2.1`
              - `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` `PART_ItemsPresenter` (internal-observable)
              - `T:Avalonia.Controls.Border@12.2.1` `PART_SelectedItemIndicator` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1`

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ItemsPresenter` | `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` | internal-observable |
| `PART_SelectedContentHost` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |
| `PART_SelectedItemIndicator` | `T:Avalonia.Controls.Border@12.2.1` | internal-observable |
| `PART_TabsContainer` | `T:Avalonia.Controls.Control@12.2.1` | internal-observable |
