# Result Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `body` | semantic-body | T:AtomUI.Theme.Styling.ResultBodyStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `extra` | semantic-extra | T:AtomUI.Theme.Styling.ResultExtraStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `icon` | semantic-icon | T:AtomUI.Theme.Styling.ResultIconStyle | T:Avalonia.Controls.Control@12.2.1 | multiple |  |  |  |  | `6.2.0` |
| `subTitle` | semantic-sub-title | T:AtomUI.Theme.Styling.ResultSubTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `title` | semantic-title | T:AtomUI.Theme.Styling.ResultTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:Result}`

- `T:AtomUI.Controls.Primitives.DashedBorder@6.3.3` `Frame` (internal-observable)
  - `T:Avalonia.Controls.StackPanel@12.2.1` `RootLayout` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `PART_StatusIconPresenter` (internal-observable)
    - `T:Avalonia.Svg.Svg@12.0.0` `PART_ErrorCodeImage` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `Header` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `SubHeader` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ExtraContent` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `Content` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |
