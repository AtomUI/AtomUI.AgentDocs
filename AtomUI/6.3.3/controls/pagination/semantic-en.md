# Pagination Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `item` | semantic-item | T:AtomUI.Theme.Styling.PaginationItemStyle | T:Avalonia.Controls.ContentControl@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |

## Abstract template

`{x:Type atom:Pagination}`

- `T:AtomUI.Controls.Primitives.DashedBorder@6.3.3`
  - `T:Avalonia.Controls.StackPanel@12.2.1` `PART_RootLayout` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `PART_TotalInfoPresenter` (internal-observable)
    - `T:AtomUI.Desktop.Controls.PaginationNav` `PART_Nav` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `PART_SizeChangerPresenter` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `PART_QuickJumperBarPresenter` (internal-observable)
