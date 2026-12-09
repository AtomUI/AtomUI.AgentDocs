# ScrollViewer Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:ScrollViewer}`

- `T:AtomUI.Controls.Primitives.ScopeAwareOverlayLayerPanel@6.3.3` `PART_ContentHost` (internal-observable)
  - `T:Avalonia.Controls.Grid@12.2.1` `PART_ScrollLayout` (internal-observable)
    - `T:Avalonia.Controls.Panel@12.2.1` `PART_ScrollContentHost` (internal-observable)
      - `T:Avalonia.Controls.Presenters.ScrollContentPresenter@12.2.1` `PART_ContentPresenter` (internal-observable)
    - `T:AtomUI.Desktop.Controls.ScrollBar` `PART_HorizontalScrollBar` (internal-observable)
    - `T:AtomUI.Desktop.Controls.ScrollBar` `PART_VerticalScrollBar` (internal-observable)
    - `T:Avalonia.Controls.Panel@12.2.1` `ScrollBarsSeparator` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |
| `PART_HorizontalScrollBar` | `T:Avalonia.Controls.Primitives.ScrollBar@12.2.1` | internal-observable |
| `PART_VerticalScrollBar` | `T:Avalonia.Controls.Primitives.ScrollBar@12.2.1` | internal-observable |
