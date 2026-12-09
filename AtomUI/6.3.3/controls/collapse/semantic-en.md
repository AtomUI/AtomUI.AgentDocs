# Collapse Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `body` | semantic-body | T:AtomUI.Theme.Styling.CollapseBodyStyle | T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3 | multiple |  |  | ✓ |  | `6.2.0` |
| `header` | semantic-header | T:AtomUI.Theme.Styling.CollapseHeaderStyle | T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3 | multiple |  |  | ✓ |  | `6.2.0` |
| `icon` | semantic-icon | T:AtomUI.Theme.Styling.CollapseIconStyle | T:AtomUI.Desktop.Controls.IconButton | multiple |  |  | ✓ |  | `6.2.0` |
| `title` | semantic-title | T:AtomUI.Theme.Styling.CollapseTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |

## Abstract template

`{x:Type atom:Collapse}`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `PART_Frame` (internal-observable)
  - `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` `PART_ItemsPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ItemsPresenter` | `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` | internal-observable |
