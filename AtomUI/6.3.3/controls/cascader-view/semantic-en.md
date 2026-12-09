# CascaderView Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`AtomUI.Desktop.Controls.CascaderView`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `Frame` (internal-observable)
  - `T:Avalonia.Controls.Panel@12.2.1`
    - `T:Avalonia.Controls.Panel@12.2.1`
      - `T:AtomUI.Desktop.Controls.ScrollViewer`
        - `T:AtomUI.Desktop.Controls.CascaderViewFrame`
          - `T:Avalonia.Controls.StackPanel@12.2.1` `PART_ItemsPanel` (internal-observable)
            - `T:AtomUI.Desktop.Controls.CascaderViewLevelList` `PART_RootLevelList` (internal-observable)
      - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `EmptyIndicator` (internal-observable)
      - `T:AtomUI.Desktop.Controls.Empty` `DefaultEmptyIndicator` (internal-observable)
    - `T:AtomUI.Desktop.Controls.CascaderViewFilterList` `PART_FilterList` (internal-observable)
