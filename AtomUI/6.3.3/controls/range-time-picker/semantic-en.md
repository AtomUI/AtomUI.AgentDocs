# RangeTimePicker Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `clear` | semantic-clear | T:AtomUI.Theme.Styling.RangeTimePickerClearStyle | T:AtomUI.Desktop.Controls.IconButton |  |  |  |  |  | `6.2.0` |
| `input` | semantic-input | T:AtomUI.Theme.Styling.RangeTimePickerInputStyle | T:AtomUI.Desktop.Controls.TextBox |  |  |  |  |  | `6.2.0` |
| `popup.column` | semantic-time-column | T:AtomUI.Theme.Styling.RangeTimePickerPopupColumnStyle | T:Avalonia.Controls.Panel@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.container` | semantic-popup-container | T:AtomUI.Theme.Styling.RangeTimePickerPopupContainerStyle | T:Avalonia.Controls.DockPanel@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.content` | semantic-time-content | T:AtomUI.Theme.Styling.RangeTimePickerPopupContentStyle | T:Avalonia.Controls.Grid@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.footer` | semantic-popup-footer | T:AtomUI.Theme.Styling.RangeTimePickerPopupFooterStyle | T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.item` | semantic-time-item | T:AtomUI.Theme.Styling.RangeTimePickerPopupItemStyle | T:Avalonia.Controls.ListBoxItem@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.RangeTimePickerPopupRootStyle | T:AtomUI.Desktop.Controls.ArrowDecoratedBox |  |  | ✓ |  |  | `6.2.0` |
| `prefix` | semantic-prefix | T:AtomUI.Theme.Styling.RangeTimePickerPrefixStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `secondaryInput` | semantic-secondary-input | T:AtomUI.Theme.Styling.RangeTimePickerSecondaryInputStyle | T:AtomUI.Desktop.Controls.TextBox |  |  |  |  |  | `6.2.0` |
| `suffix` | semantic-suffix | T:AtomUI.Theme.Styling.RangeTimePickerSuffixStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:RangeTimePicker}`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:AtomUI.Desktop.Controls.AddOnDecoratedBox` `PART_AddOnDecoratedBox` (internal-observable)
    - `T:Avalonia.Controls.Grid@12.2.1`
      - `T:AtomUI.Desktop.Controls.InfoPickerTextBox` `PART_InfoInputBox` (internal-observable)
      - `T:AtomUI.Icons.AntDesign.SwapRightOutlined@6.3.3` `PART_RangePickerArrow` (internal-observable)
      - `T:AtomUI.Desktop.Controls.InfoPickerTextBox` `PART_SecondaryInfoInputBox` (internal-observable)
  - `T:Avalonia.Controls.Canvas@12.2.1`
    - `T:Avalonia.Controls.Shapes.Rectangle@12.2.1` `PART_RangePickerIndicator` (internal-observable)
  - `T:AtomUI.Desktop.Controls.Popup` `PART_Popup` (internal-observable)
    - `T:AtomUI.Desktop.Controls.ArrowDecoratedBox`
