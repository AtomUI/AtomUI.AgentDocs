# ImageGroupPreviewer Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `cover` | semantic-cover | T:AtomUI.Theme.Styling.ImageGroupPreviewerCoverStyle | T:Avalonia.Controls.Border@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `image` | semantic-image | T:AtomUI.Theme.Styling.ImageGroupPreviewerImageStyle | T:Avalonia.Controls.Control@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `popup.actions` | semantic-popup-actions | T:AtomUI.Theme.Styling.ImageGroupPreviewerPopupActionsStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.body` | semantic-popup-body | T:AtomUI.Theme.Styling.ImageGroupPreviewerPopupBodyStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.footer` | semantic-popup-footer | T:AtomUI.Theme.Styling.ImageGroupPreviewerPopupFooterStyle | T:Avalonia.Controls.Control@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.mask` | semantic-popup-mask | T:AtomUI.Theme.Styling.ImageGroupPreviewerPopupMaskStyle | T:Avalonia.Controls.Panel@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.ImageGroupPreviewerPopupRootStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |

## Abstract template

`{x:Type atom:ImageGroupPreviewer}`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3`
  - `T:Avalonia.Controls.ItemsControl@12.2.1` `PART_CoverItemsControl` (internal-observable)
