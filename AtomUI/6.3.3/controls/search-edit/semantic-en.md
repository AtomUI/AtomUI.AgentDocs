# SearchEdit Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `button` | semantic-button | T:AtomUI.Theme.Styling.SearchEditButtonStyle | T:AtomUI.Desktop.Controls.Button |  |  |  | ✓ |  | `6.2.0` |
| `clear` | semantic-clear | T:AtomUI.Theme.Styling.SearchEditClearStyle | T:Avalonia.Controls.Button@12.2.1 |  |  |  |  |  | `6.2.0` |
| `input` | semantic-input | T:AtomUI.Theme.Styling.SearchEditInputStyle | T:Avalonia.Controls.Presenters.TextPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `prefix` | semantic-prefix | T:AtomUI.Theme.Styling.SearchEditPrefixStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `suffix` | semantic-suffix | T:AtomUI.Theme.Styling.SearchEditSuffixStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:SearchEdit}`

- `T:AtomUI.Desktop.Controls.SearchEditDecoratedBox` `{x:Static atom:AddOnDecoratedBox.AddOnDecoratedBoxPart}` (internal-observable)
  - `T:AtomUI.Desktop.Controls.ScrollViewer` `PART_ScrollViewer` (internal-observable)
    - `T:Avalonia.Controls.Panel@12.2.1`
      - `T:AtomUI.Desktop.Controls.TextBlock` `Placeholder` (internal-observable)
      - `T:Avalonia.Controls.Presenters.TextPresenter@12.2.1` `PART_TextPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ScrollViewer` | `T:Avalonia.Controls.ScrollViewer@12.2.1` | internal-observable |
| `PART_TextPresenter` | `T:Avalonia.Controls.Presenters.TextPresenter@12.2.1` | internal-observable |
