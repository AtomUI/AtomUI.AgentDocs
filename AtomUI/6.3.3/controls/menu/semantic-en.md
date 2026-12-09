# Menu Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `item` | semantic-item | T:AtomUI.Theme.Styling.MenuItemStyle | T:AtomUI.Desktop.Controls.MenuItem | multiple |  |  | ✓ |  | `6.2.0` |
| `itemContent` | semantic-item-content | T:AtomUI.Theme.Styling.MenuItemContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemIcon` | semantic-item-icon | T:AtomUI.Theme.Styling.MenuItemIconStyle | T:AtomUI.Controls.IconPresenter@6.3.3 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemTitle` | semantic-item-title | T:AtomUI.Theme.Styling.MenuItemTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `list` | semantic-list | T:AtomUI.Theme.Styling.MenuListStyle | T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.MenuPopupRootStyle | T:Avalonia.Controls.Border@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `subMenu.item` | semantic-sub-menu-item | T:AtomUI.Theme.Styling.MenuSubMenuItemStyle | T:AtomUI.Desktop.Controls.MenuItem | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `subMenu.itemContent` | semantic-sub-menu-item-content | T:AtomUI.Theme.Styling.MenuSubMenuItemContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `subMenu.itemIcon` | semantic-sub-menu-item-icon | T:AtomUI.Theme.Styling.MenuSubMenuItemIconStyle | T:AtomUI.Controls.IconPresenter@6.3.3 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `subMenu.itemTitle` | semantic-sub-menu-item-title | T:AtomUI.Theme.Styling.MenuSubMenuItemTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `subMenu.list` | semantic-sub-menu-list | T:AtomUI.Theme.Styling.MenuSubMenuListStyle | T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |

## Abstract template

`{x:Type atom:Menu}`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3`
  - `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` `PART_ItemsPresenter` (internal-observable)
