# DataGridCell Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:DataGridCell}`

- `T:Avalonia.Controls.Panel@12.2.1` `RootFrame` (internal-observable)
  - `T:Avalonia.Controls.Border@12.2.1` `Frame` (internal-observable)
    - `T:Avalonia.Controls.Grid@12.2.1` `RootLayout` (internal-observable)
      - `T:Avalonia.Controls.Grid@12.2.1` `ContentLayout` (internal-observable)
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ContentPresenter` (internal-observable)
        - `T:Avalonia.Controls.Shapes.Rectangle@12.2.1` `InvalidVisualElement` (internal-observable)
      - `T:Avalonia.Controls.Shapes.Rectangle@12.2.1` `{x:Static atom:DataGridCellThemeConstants.RightGridLinePart}` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |
| `PART_RightGridLine` | `T:Avalonia.Controls.Shapes.Rectangle@12.2.1` | internal-observable |
