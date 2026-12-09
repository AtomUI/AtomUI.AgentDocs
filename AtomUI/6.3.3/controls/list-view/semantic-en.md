# ListView Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `groupHeader` | semantic-group-header | T:AtomUI.Theme.Styling.ListViewGroupHeaderStyle | T:AtomUI.Desktop.Controls.ListViewItem | multiple |  |  | ✓ |  | `6.2.0` |
| `item` | semantic-item | T:AtomUI.Theme.Styling.ListViewItemStyle | T:AtomUI.Desktop.Controls.ListViewItem | multiple |  |  | ✓ |  | `6.2.0` |

## Abstract template

`AtomUI.Desktop.Controls.ListView`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `Frame` (internal-observable)
  - `T:Avalonia.Controls.DockPanel@12.2.1`
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `TopPaginationPresenter` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `BottomPaginationPresenter` (internal-observable)
    - `T:AtomUI.Desktop.Controls.Spin`
      - `T:Avalonia.Controls.Panel@12.2.1`
        - `T:AtomUI.Desktop.Controls.ScrollViewer` `{x:Static atom:ListViewThemeConstants.ScrollViewerPart}` (internal-observable)
          - `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` `ItemsPresenter` (internal-observable)
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `EmptyIndicator` (internal-observable)
        - `T:AtomUI.Desktop.Controls.Empty` `DefaultEmptyIndicator` (internal-observable)
