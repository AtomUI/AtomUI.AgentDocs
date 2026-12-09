# RangeDateViewer Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `body` | semantic-body | T:AtomUI.Theme.Styling.RangeDateViewerBodyStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  |  |  |  | `6.2.2` |
| `cell` | semantic-cell | T:AtomUI.Theme.Styling.RangeDateViewerCellStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | multiple |  |  | ✓ |  | `6.2.2` |
| `cellContent` | semantic-cell-content | T:AtomUI.Theme.Styling.RangeDateViewerCellContentStyle | T:Avalonia.Controls.ContentControl@12.2.1 | multiple |  |  | ✓ |  | `6.2.2` |
| `content` | semantic-content | T:AtomUI.Theme.Styling.RangeDateViewerContentStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | multiple |  |  |  |  | `6.2.2` |
| `header` | semantic-header | T:AtomUI.Theme.Styling.RangeDateViewerHeaderStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | multiple |  |  |  |  | `6.2.2` |

## Abstract template

`AtomUI.Desktop.Controls.RangeDateViewer`

- `T:Avalonia.Controls.Border@12.2.1`
  - `T:Avalonia.Controls.DockPanel@12.2.1`
    - `T:Avalonia.Controls.StackPanel@12.2.1`
      - `T:AtomUI.Desktop.Controls.Internal.DateViewer.DateViewerHeader`
      - `T:AtomUI.Desktop.Controls.Internal.DateViewer.DateViewerHeader`
    - `T:Avalonia.Controls.StackPanel@12.2.1`
      - `T:AtomUI.Desktop.Controls.Internal.DateViewer.DatePanel` `PART_PrimaryPanel` (internal-observable)
      - `T:AtomUI.Desktop.Controls.Internal.DateViewer.DatePanel` `PART_SecondaryPanel` (internal-observable)
