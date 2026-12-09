# ToolTip Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `arrow` | semantic-arrow | T:AtomUI.Theme.Styling.ToolTipArrowStyle | T:AtomUI.Controls.ArrowIndicator@6.3.3 | optional |  |  |  |  | `6.2.0` |
| `container` | semantic-container | T:AtomUI.Theme.Styling.ToolTipContainerStyle | T:Avalonia.Controls.Border@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:ToolTip}`

- `T:AtomUI.Desktop.Controls.ArrowDecoratedBox` `{x:Static atom:ArrowDecoratedBox.ArrowDecoratorPart}` (internal-observable)
  - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `PART_ContentPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |
