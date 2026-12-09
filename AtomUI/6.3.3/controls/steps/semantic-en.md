# Steps Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `item` | semantic-item | T:AtomUI.Theme.Styling.StepsItemStyle | T:AtomUI.Desktop.Controls.StepsItem | multiple |  |  | ✓ |  | `6.2.0` |
| `itemContent` | semantic-item-content | T:AtomUI.Theme.Styling.StepsItemContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemIcon` | semantic-item-icon | T:AtomUI.Theme.Styling.StepsItemIconStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemRail` | semantic-item-rail | T:AtomUI.Theme.Styling.StepsItemRailStyle | T:AtomUI.Controls.Primitives.DashedBorder@6.3.3 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemSection` | semantic-item-section | T:AtomUI.Theme.Styling.StepsItemSectionStyle | T:Avalonia.Controls.Panel@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemSubtitle` | semantic-item-subtitle | T:AtomUI.Theme.Styling.StepsItemSubtitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemTitle` | semantic-item-title | T:AtomUI.Theme.Styling.StepsItemTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemWrapper` | semantic-item-wrapper | T:AtomUI.Theme.Styling.StepsItemWrapperStyle | T:Avalonia.Controls.Border@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |

## Abstract template

`{x:Type atom:Steps}`

- `T:AtomUI.Controls.Primitives.DashedBorder@6.3.3`
  - `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` `PART_ItemsPresenter` (internal-observable)
