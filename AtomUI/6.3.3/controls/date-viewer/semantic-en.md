# DateViewer Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `body` | semantic-body | T:AtomUI.Theme.Styling.DateViewerBodyStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  |  |  |  | `6.2.2` |
| `cell` | semantic-cell | T:AtomUI.Theme.Styling.DateViewerCellStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | multiple |  |  | ✓ |  | `6.2.2` |
| `cellContent` | semantic-cell-content | T:AtomUI.Theme.Styling.DateViewerCellContentStyle | T:Avalonia.Controls.ContentControl@12.2.1 | multiple |  |  | ✓ |  | `6.2.2` |
| `content` | semantic-content | T:AtomUI.Theme.Styling.DateViewerContentStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | multiple |  |  |  |  | `6.2.2` |
| `footer` | semantic-footer | T:AtomUI.Theme.Styling.DateViewerFooterStyle | T:AtomUI.Controls.Primitives.DashedBorder@6.3.3 | optional |  |  |  |  | `6.2.2` |
| `header` | semantic-header | T:AtomUI.Theme.Styling.DateViewerHeaderStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | optional |  |  |  |  | `6.2.2` |

## Abstract template

`AtomUI.Desktop.Controls.DateViewer`

- `T:Avalonia.Controls.Border@12.2.1`
  - `T:Avalonia.Controls.DockPanel@12.2.1`
    - `T:AtomUI.Desktop.Controls.Internal.DateViewer.DateViewerHeader`
    - `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `PART_DefaultFooter` (internal-observable)
      - `T:AtomUI.Desktop.Controls.Button` `PART_StandaloneTodayButton` (internal-observable)
    - `T:Avalonia.Controls.Panel@12.2.1`
      - `T:AtomUI.Desktop.Controls.Internal.DateViewer.DatePanel` `PART_PrimaryPanel` (internal-observable)
