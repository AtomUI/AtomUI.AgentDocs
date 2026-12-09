# TextArea Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `clear` | semantic-clear | T:AtomUI.Theme.Styling.TextAreaClearStyle | T:Avalonia.Controls.Button@12.2.1 |  |  |  |  |  | `6.2.0` |
| `count` | semantic-count | T:AtomUI.Theme.Styling.TextAreaCountStyle | T:AtomUI.Desktop.Controls.TextBlock |  |  |  |  |  | `6.2.0` |
| `textarea` | semantic-textarea | T:AtomUI.Theme.Styling.TextAreaTextareaStyle | T:Avalonia.Controls.Presenters.TextPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`AtomUI.Desktop.Controls.TextArea`

- `T:AtomUI.Controls.InputAccessoryDockPanel@6.3.3`
  - `T:Avalonia.Controls.Panel@12.2.1`
    - `T:AtomUI.Desktop.Controls.TextAreaDecoratedBox` `{x:Static atom:AddOnDecoratedBox.AddOnDecoratedBoxPart}` (internal-observable)
      - `T:Avalonia.Controls.Panel@12.2.1` `ContentLayout` (internal-observable)
        - `T:AtomUI.Desktop.Controls.TextBlock` `Placeholder` (internal-observable)
        - `T:Avalonia.Controls.Presenters.TextPresenter@12.2.1` `PART_TextPresenter` (internal-observable)
    - `T:AtomUI.Desktop.Controls.ResizeHandle` `PART_ResizeHandle` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ScrollViewer` | `T:Avalonia.Controls.ScrollViewer@12.2.1` | internal-observable |
| `PART_TextPresenter` | `T:Avalonia.Controls.Presenters.TextPresenter@12.2.1` | internal-observable |
