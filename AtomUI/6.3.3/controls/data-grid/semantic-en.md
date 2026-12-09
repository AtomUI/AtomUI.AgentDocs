# DataGrid Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `body.cell` | semantic-body-cell | T:AtomUI.Theme.Styling.DataGridBodyCellStyle | T:AtomUI.Desktop.Controls.DataGridCell | multiple |  |  | ✓ |  | `6.2.0` |
| `body.row` | semantic-body-row | T:AtomUI.Theme.Styling.DataGridBodyRowStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `body.wrapper` | semantic-body-wrapper | T:AtomUI.Theme.Styling.DataGridBodyWrapperStyle | T:AtomUI.Desktop.Controls.DataGridRowsPresenter |  |  |  |  |  | `6.2.0` |
| `content` | semantic-content | T:AtomUI.Theme.Styling.DataGridContentStyle | T:Avalonia.Controls.Grid@12.2.1 |  |  |  |  |  | `6.2.0` |
| `footer` | semantic-footer | T:AtomUI.Theme.Styling.DataGridFooterStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `header.cell` | semantic-header-cell | T:AtomUI.Theme.Styling.DataGridHeaderCellStyle | T:Avalonia.Controls.ContentControl@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `header.wrapper` | semantic-header-wrapper | T:AtomUI.Theme.Styling.DataGridHeaderWrapperStyle | T:Avalonia.Controls.Border@12.2.1 |  |  |  |  |  | `6.2.0` |
| `pagination.item` | semantic-item | T:AtomUI.Theme.Styling.DataGridPaginationItemStyle | T:Avalonia.Controls.ContentControl@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `pagination.root` | semantic-pagination-root | T:AtomUI.Theme.Styling.DataGridPaginationRootStyle | T:AtomUI.Desktop.Controls.Pagination@6.3.3 | multiple |  |  |  |  | `6.2.0` |
| `section` | semantic-section | T:AtomUI.Theme.Styling.DataGridSectionStyle | T:Avalonia.Controls.Border@12.2.1 |  |  |  |  |  | `6.2.0` |
| `title` | semantic-title | T:AtomUI.Theme.Styling.DataGridTitleStyle | T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3 |  |  |  |  |  | `6.2.0` |

## Abstract template

`AtomUI.Desktop.Controls.DataGrid`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `Frame` (internal-observable)
  - `T:Avalonia.Controls.Border@12.2.1` `FrameContentClip` (internal-observable)
    - `T:AtomUI.Desktop.Controls.Spin@6.3.3`
      - `T:Avalonia.Controls.DockPanel@12.2.1` `GridContent` (internal-observable)
        - `T:Avalonia.Controls.DockPanel@12.2.1` `{x:Static atom:DataGridThemeConstants.TopPaginationPanelPart}` (internal-observable)
          - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `{x:Static atom:DataGridThemeConstants.TopPaginationExtraContentPart}` (internal-observable)
          - `T:AtomUI.Desktop.Controls.Pagination@6.3.3` `{x:Static atom:DataGridThemeConstants.TopPaginationPart}` (internal-observable)
        - `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `TitleFrame` (internal-observable)
          - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `Title` (internal-observable)
        - `T:Avalonia.Controls.DockPanel@12.2.1` `{x:Static atom:DataGridThemeConstants.BottomPaginationPanelPart}` (internal-observable)
          - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `{x:Static atom:DataGridThemeConstants.BottomPaginationExtraContentPart}` (internal-observable)
          - `T:AtomUI.Desktop.Controls.Pagination@6.3.3` `{x:Static atom:DataGridThemeConstants.BottomPaginationPart}` (internal-observable)
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `Footer` (internal-observable)
        - `T:Avalonia.Controls.Grid@12.2.1`
          - `T:Avalonia.Controls.Border@12.2.1` `ColumnHeadersPresenterFrame` (internal-observable)
            - `T:Avalonia.Controls.Grid@12.2.1`
              - `T:AtomUI.Desktop.Controls.DataGridTopLeftColumnHeader` `{x:Static atom:DataGridThemeConstants.TopLeftCornerPart}` (internal-observable)
              - `T:Avalonia.Controls.Panel@12.2.1`
                - `T:AtomUI.Desktop.Controls.DataGridColumnHeadersPresenter` `{x:Static atom:DataGridThemeConstants.ColumnHeadersPresenterPart}` (internal-observable)
                - `T:AtomUI.Desktop.Controls.DataGridGroupColumnHeadersPresenter` `{x:Static atom:DataGridThemeConstants.GroupColumnHeadersPresenterPart}` (internal-observable)
          - `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `ColumnHeadersAndRowsSeparator` (internal-observable)
          - `T:Avalonia.Controls.Grid@12.2.1`
            - `T:Avalonia.Controls.Panel@12.2.1` `BodyViewport` (internal-observable)
              - `T:AtomUI.Desktop.Controls.DataGridRowsPresenter` `{x:Static atom:DataGridThemeConstants.RowsPresenterPart}` (internal-observable)
              - `T:AtomUI.Desktop.Controls.DataGridRowSeparators` `RowSeparators` (internal-observable)
              - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `EmptyIndicator` (internal-observable)
            - `T:Avalonia.Controls.Shapes.Rectangle@12.2.1` `{x:Static atom:DataGridThemeConstants.BottomRightCornerPart}` (internal-observable)
            - `T:AtomUI.Desktop.Controls.ScrollBar@6.3.3` `{x:Static atom:DataGridThemeConstants.VerticalScrollbarPart}` (internal-observable)
            - `T:AtomUI.Desktop.Controls.ScrollBar@6.3.3` `{x:Static atom:DataGridThemeConstants.HorizontalScrollbarPart}` (internal-observable)
            - `T:AtomUI.Desktop.Controls.DataGridColumnDraggingOverIndicator` `{x:Static atom:DataGridThemeConstants.DraggingOverIndicatorPart}` (internal-observable)
          - `T:AtomUI.Desktop.Controls.DataGridFrozenColumnShadow` `FrozenColumnShadow` (internal-observable)
          - `T:Avalonia.Controls.Border@12.2.1` `DisabledVisualElement` (internal-observable)
