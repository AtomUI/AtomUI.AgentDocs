# TreeViewItem Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `item` | semantic-item | T:AtomUI.Theme.Styling.TreeViewItemItemStyle | T:AtomUI.Desktop.Controls.TreeViewItem | multiple |  |  | ✓ |  | `6.2.0` |
| `itemIcon` | semantic-item-icon | T:AtomUI.Theme.Styling.TreeViewItemItemIconStyle | T:AtomUI.Controls.IconPresenter@6.3.3 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemIndicator` | semantic-item-indicator | T:AtomUI.Theme.Styling.TreeViewItemItemIndicatorStyle | T:Avalonia.Controls.Primitives.ToggleButton@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemSwitcher` | semantic-item-switcher | T:AtomUI.Theme.Styling.TreeViewItemItemSwitcherStyle | T:Avalonia.Controls.Primitives.ToggleButton@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemTitle` | semantic-item-title | T:AtomUI.Theme.Styling.TreeViewItemItemTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |

## Abstract template

`AtomUI.Desktop.Controls.TreeViewItem`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:AtomUI.Desktop.Controls.TreeViewItemDecoration` `PART_Decoration` (internal-observable)
  - `T:Avalonia.Controls.StackPanel@12.2.1`
    - `T:AtomUI.Desktop.Controls.TreeViewItemHeader` `Header` (internal-observable)
    - `T:AtomUI.Controls.Primitives.ContentViewport@6.3.3` `PART_ChildrenViewport` (internal-observable)
      - `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` `ItemsPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_Header` | `T:Avalonia.Controls.Control@12.2.1` | internal-observable |
| `PART_HeaderPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |
