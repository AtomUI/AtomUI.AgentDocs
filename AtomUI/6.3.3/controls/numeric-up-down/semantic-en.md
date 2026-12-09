# NumericUpDown Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `clear` | semantic-clear | T:AtomUI.Theme.Styling.NumericUpDownClearStyle | T:Avalonia.Controls.Button@12.2.1 |  |  |  |  |  | `6.2.0` |
| `input` | semantic-input | T:AtomUI.Theme.Styling.NumericUpDownInputStyle | T:AtomUI.Desktop.Controls.TextBox |  |  |  |  |  | `6.2.0` |
| `prefix` | semantic-prefix | T:AtomUI.Theme.Styling.NumericUpDownPrefixStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `suffix` | semantic-suffix | T:AtomUI.Theme.Styling.NumericUpDownSuffixStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:NumericUpDown}`

- `T:AtomUI.Desktop.Controls.NumericUpDownSpinner` `PART_Spinner` (internal-observable)
  - `T:AtomUI.Desktop.Controls.NumericUpDownInputPanel` `PART_InputPanel` (internal-observable)
    - `T:Avalonia.Controls.DockPanel@12.2.1`
      - `T:Avalonia.Controls.StackPanel@12.2.1` `PART_SuffixGroup` (internal-observable)
        - `T:AtomUI.Desktop.Controls.InputClearIconButton` `PART_ClearButton` (internal-observable)
        - `T:AtomUI.Desktop.Controls.AddOnContentPresenter` `PART_InnerRightContentPresenter` (internal-observable)
      - `T:AtomUI.Desktop.Controls.EmbeddedTextBox` `PART_TextBox` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_Spinner` | `T:Avalonia.Controls.Spinner@12.2.1` | internal-observable |
| `PART_TextBox` | `T:Avalonia.Controls.TextBox@12.2.1` | internal-observable |
