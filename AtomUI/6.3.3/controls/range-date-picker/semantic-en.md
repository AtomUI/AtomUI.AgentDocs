# RangeDatePicker Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `clear` | semantic-clear | T:AtomUI.Theme.Styling.RangeDatePickerClearStyle | T:AtomUI.Desktop.Controls.IconButton |  |  |  |  |  | `6.2.0` |
| `input` | semantic-input | T:AtomUI.Theme.Styling.RangeDatePickerInputStyle | T:AtomUI.Desktop.Controls.TextBox |  |  |  |  |  | `6.2.0` |
| `popup.body` | semantic-body | T:AtomUI.Theme.Styling.RangeDatePickerPopupBodyStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.cell` | semantic-cell | T:AtomUI.Theme.Styling.RangeDatePickerPopupCellStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.container` | semantic-popup-container | T:AtomUI.Theme.Styling.RangeDatePickerPopupContainerStyle | T:Avalonia.Controls.DockPanel@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.content` | semantic-content | T:AtomUI.Theme.Styling.RangeDatePickerPopupContentStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.footer` | semantic-popup-footer | T:AtomUI.Theme.Styling.RangeDatePickerPopupFooterStyle | T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.header` | semantic-header | T:AtomUI.Theme.Styling.RangeDatePickerPopupHeaderStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.RangeDatePickerPopupRootStyle | T:AtomUI.Desktop.Controls.ArrowDecoratedBox |  |  | ✓ |  |  | `6.2.0` |
| `prefix` | semantic-prefix | T:AtomUI.Theme.Styling.RangeDatePickerPrefixStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `secondaryInput` | semantic-secondary-input | T:AtomUI.Theme.Styling.RangeDatePickerSecondaryInputStyle | T:AtomUI.Desktop.Controls.TextBox |  |  |  |  |  | `6.2.0` |
| `suffix` | semantic-suffix | T:AtomUI.Theme.Styling.RangeDatePickerSuffixStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:RangeDatePicker}`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:AtomUI.Desktop.Controls.AddOnDecoratedBox` `{x:Static atom:AddOnDecoratedBox.AddOnDecoratedBoxPart}` (internal-observable)
    - `T:Avalonia.Controls.Grid@12.2.1`
      - `T:AtomUI.Desktop.Controls.InfoPickerTextBox` `PART_InfoInputBox` (internal-observable)
      - `T:AtomUI.Icons.AntDesign.SwapRightOutlined@6.3.3` `PART_RangePickerArrow` (internal-observable)
      - `T:AtomUI.Desktop.Controls.InfoPickerTextBox` `PART_SecondaryInfoInputBox` (internal-observable)
  - `T:Avalonia.Controls.Canvas@12.2.1`
    - `T:Avalonia.Controls.Shapes.Rectangle@12.2.1` `PART_RangePickerIndicator` (internal-observable)
  - `T:AtomUI.Desktop.Controls.Popup` `PART_Popup` (internal-observable)
    - `T:AtomUI.Desktop.Controls.DualMonthArrowDecoratedBox`
