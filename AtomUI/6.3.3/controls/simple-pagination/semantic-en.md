# SimplePagination Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `info` | semantic-info | T:AtomUI.Theme.Styling.SimplePaginationInfoStyle | T:AtomUI.Desktop.Controls.TextBlock | single |  |  |  |  | `6.2.0` |
| `item` | semantic-item | T:AtomUI.Theme.Styling.SimplePaginationItemStyle | T:Avalonia.Controls.ContentControl@12.2.1 | multiple |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:SimplePagination}`

- `T:AtomUI.Controls.Primitives.DashedBorder@6.3.3`
  - `T:Avalonia.Controls.StackPanel@12.2.1` `PART_RootLayoutPart` (internal-observable)
    - `T:AtomUI.Desktop.Controls.PaginationNavItem` `PART_PreviousNavItem` (internal-observable)
    - `T:AtomUI.Desktop.Controls.QuickJumpEdit` `PART_QuickJumper` (internal-observable)
    - `T:AtomUI.Desktop.Controls.TextBlock` `PART_InfoIndicator` (internal-observable)
    - `T:AtomUI.Desktop.Controls.PaginationNavItem` `PART_NextNavItem` (internal-observable)
