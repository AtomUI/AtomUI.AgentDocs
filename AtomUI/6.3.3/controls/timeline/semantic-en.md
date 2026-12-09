# Timeline Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `item` | semantic-item | T:AtomUI.Theme.Styling.TimelineItemStyle | T:AtomUI.Desktop.Controls.TimelineItem | multiple |  |  | ✓ |  | `6.2.0` |
| `itemContent` | semantic-item-content | T:AtomUI.Theme.Styling.TimelineItemContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemHeader` | semantic-item-header | T:AtomUI.Theme.Styling.TimelineItemHeaderStyle | T:Avalonia.Controls.StackPanel@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemIcon` | semantic-item-icon | T:AtomUI.Theme.Styling.TimelineItemIconStyle | T:Avalonia.Controls.Border@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemRail` | semantic-item-rail | T:AtomUI.Theme.Styling.TimelineItemRailStyle | T:Avalonia.Controls.Border@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemSection` | semantic-item-section | T:AtomUI.Theme.Styling.TimelineItemSectionStyle | T:Avalonia.Controls.Panel@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemTitle` | semantic-item-title | T:AtomUI.Theme.Styling.TimelineItemTitleStyle | T:AtomUI.Desktop.Controls.TextBlock | multiple |  |  | ✓ |  | `6.2.0` |
| `itemWrapper` | semantic-item-wrapper | T:AtomUI.Theme.Styling.TimelineItemWrapperStyle | T:Avalonia.Controls.Panel@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |

## Abstract template

`{x:Type atom:Timeline}`

- `T:Avalonia.Controls.Border@12.2.1` `Frame` (internal-observable)
  - `T:AtomUI.Desktop.Controls.ScrollViewer` `ScrollViewer` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` `ItemsPresenter` (internal-observable)
