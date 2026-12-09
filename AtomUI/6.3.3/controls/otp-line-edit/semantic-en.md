# OtpLineEdit Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `cell` | semantic-cell | T:AtomUI.Theme.Styling.OtpLineEditCellStyle | T:Avalonia.Controls.ContentControl@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `cellList` | semantic-cell-list | T:AtomUI.Theme.Styling.OtpLineEditCellListStyle | T:Avalonia.Controls.ItemsControl@12.2.1 |  |  |  |  |  | `6.2.0` |
| `separator` | semantic-separator | T:AtomUI.Theme.Styling.OtpLineEditSeparatorStyle | T:Avalonia.Controls.Border@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |

## Abstract template

`{x:Type atom:OtpLineEdit}`

- `T:Avalonia.Controls.Grid@12.2.1` `PART_RootPanel` (internal-observable)
  - `T:Avalonia.Controls.StackPanel@12.2.1`
    - `T:Avalonia.Controls.ItemsControl@12.2.1` `PART_CellsHost` (internal-observable)
    - `T:AtomUI.Desktop.Controls.InputClearIconButton` `PART_ClearButton` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `PART_FormFeedBack` (internal-observable)
