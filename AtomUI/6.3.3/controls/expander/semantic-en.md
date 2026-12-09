# Expander Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `body` | semantic-body | T:AtomUI.Theme.Styling.ExpanderBodyStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | optional |  |  |  |  | `6.2.0` |
| `header` | semantic-header | T:AtomUI.Theme.Styling.ExpanderHeaderStyle | T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3 |  |  |  |  |  | `6.2.0` |
| `icon` | semantic-icon | T:AtomUI.Theme.Styling.ExpanderIconStyle | T:AtomUI.Desktop.Controls.IconButton |  |  |  |  |  | `6.2.0` |
| `title` | semantic-title | T:AtomUI.Theme.Styling.ExpanderTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:Expander}`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `PART_Frame` (internal-observable)
  - `T:Avalonia.Controls.DockPanel@12.2.1` `PART_MainLayout` (internal-observable)
    - `T:Avalonia.Controls.LayoutTransformControl@12.2.1` `PART_HeaderLayoutTransform` (internal-observable)
      - `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `PART_HeaderDecorator` (internal-observable)
        - `T:Avalonia.Controls.Grid@12.2.1` `PART_HeaderLayout` (internal-observable)
          - `T:AtomUI.Desktop.Controls.IconButton` `PART_ExpandButton` (internal-observable)
          - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `PART_HeaderPresenter` (internal-observable)
          - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `PART_AddOnContentPresenter` (internal-observable)
    - `T:AtomUI.Controls.Primitives.ContentViewport@6.3.3` `PART_ContentViewport` (internal-observable)
      - `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3`
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `PART_ContentPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |
| `PART_HeaderPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |
