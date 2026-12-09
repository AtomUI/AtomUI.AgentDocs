# Masonry Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `item` | semantic-item | T:AtomUI.Theme.Styling.MasonryItemStyle | T:Avalonia.Controls.Control@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |

## Abstract template

`{x:Type atom:Masonry}`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `PART_RootBorder` (internal-observable)
  - `T:Avalonia.Controls.Grid@12.2.1`
    - `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` `PART_ItemsPresenter` (internal-observable)
    - `T:Avalonia.Controls.Canvas@12.2.1` `PART_MotionGhostLayer` (internal-observable)
