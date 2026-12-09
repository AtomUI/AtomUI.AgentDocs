# Empty Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `description` | semantic-description | T:AtomUI.Theme.Styling.EmptyDescriptionStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `footer` | semantic-footer | T:AtomUI.Theme.Styling.EmptyFooterStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `image` | semantic-image | T:AtomUI.Theme.Styling.EmptyImageStyle | T:Avalonia.Controls.Control@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:Empty}`

- `T:AtomUI.Controls.Primitives.DashedBorder@6.3.3`
  - `T:Avalonia.Controls.StackPanel@12.2.1`
    - `T:Avalonia.Svg.Svg@12.0.0` `PART_SvgImage` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ImageContent` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `Description` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `Footer` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_SvgImage` | `T:Avalonia.Svg.Svg@12.0.0` | internal-observable |
