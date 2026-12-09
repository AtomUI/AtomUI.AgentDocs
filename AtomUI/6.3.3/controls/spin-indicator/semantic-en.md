# SpinIndicator Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `content` | semantic-content | T:AtomUI.Theme.Styling.SpinIndicatorContentStyle | T:Avalonia.Controls.Control@12.2.1 | multiple |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:SpinIndicator}`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:AtomUI.Controls.Commons.SpinIndicatorDotPanel@6.3.3` `BuiltInIndicatorLayout` (internal-observable)
    - `T:Avalonia.Controls.Shapes.Ellipse@12.2.1`
    - `T:Avalonia.Controls.Shapes.Ellipse@12.2.1`
    - `T:Avalonia.Controls.Shapes.Ellipse@12.2.1`
    - `T:Avalonia.Controls.Shapes.Ellipse@12.2.1`
  - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `PART_CustomIndicatorPresenter` (internal-observable)
