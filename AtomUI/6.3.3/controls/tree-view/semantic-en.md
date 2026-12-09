# TreeView Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `item` | semantic-item | T:AtomUI.Theme.Styling.TreeViewItemStyle | T:AtomUI.Desktop.Controls.TreeViewItem | multiple |  |  | ✓ |  | `6.2.0` |

## Abstract template

`AtomUI.Desktop.Controls.TreeView`

- `T:Avalonia.Controls.Border@12.2.1` `Frame` (internal-observable)
  - `T:Avalonia.Controls.Panel@12.2.1`
    - `T:AtomUI.Desktop.Controls.ScrollViewer`
      - `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` `ItemsPresenter` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `EmptyIndicator` (internal-observable)
    - `T:AtomUI.Desktop.Controls.Empty` `DefaultEmptyIndicator` (internal-observable)
