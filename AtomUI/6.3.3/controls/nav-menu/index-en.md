# NavMenu

> A navigation menu that shows a tree of INavMenuNode entries, with optional groups and dividers. Mode selects the layout and how submenus open: in place below the parent in the inline layout, as popups in the horizontal and vertical layouts. The menu is a single keyboard stop and draws its own keyboard focus outline.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `CollapsedTooltipBetweenShowDelay` | `int` | 100 | Gets or sets the time, in milliseconds, between two tooltips being shown in which the second tooltip appears without waiting for CollapsedTooltipShowDelay. It applies to the tooltips of a collapsed inline menu. |  |
| `CollapsedTooltipPlacement` | `PlacementMode` | PlacementMode.Right | Gets or sets where the tooltip of an item is placed relative to the item while an inline menu is collapsed. |  |
| `CollapsedTooltipShowDelay` | `int` | 400 | Gets or sets the time, in milliseconds, that the pointer rests on an item of a collapsed inline menu before its tooltip appears. |  |
| `DefaultOpenPaths` | `IList<TreeNodePath>?` |  | Gets or sets the paths, matched against the ItemKey of the items, whose submenus are open after the menu loads. They are applied once, on the first load; a path whose items are not built yet is retried on the following layout passes. An inline menu that is collapsed at that time keeps the paths and applies them when it expands. |  |
| `DefaultSelectedPath` | `TreeNodePath?` |  | Gets or sets the path of the node that is selected when the menu loads while SelectedItem is null. The segments of the path are matched against the ItemKey of the items. The path is applied again on every load until a node is selected. |  |
| `Footer` | `object?` |  | Gets or sets the content shown below the items, or to their right in the horizontal layout. It is hidden while the value is null, and in an inline menu while the menu is collapsed. |  |
| `FooterTemplate` | `IDataTemplate?` |  | Gets or sets the template used to display Footer. |  |
| `Header` | `object?` |  | Gets or sets the content shown above the items, or to their left in the horizontal layout. It is hidden while the value is null. |  |
| `HeaderTemplate` | `IDataTemplate?` |  | Gets or sets the template used to display Header. |  |
| `InlineCollapsedWidth` | `double` |  | Gets or sets the width of the menu while IsInlineCollapsed is in effect. It then replaces the Width of the menu and caps MinWidth; a negative or non-finite value counts as 0. The theme supplies the InlineCollapsedWidth token when no value is set. |  |
| `IsAccordionMode` | `bool` | false | Gets or sets whether at most one top-level submenu is open: opening one closes the others. It applies in the horizontal and vertical layouts, also in a collapsed inline menu, and turning it on closes the submenus that are open. |  |
| `IsCollapsedTooltipEnabled` | `bool` | true | Gets or sets whether a top-level item without a submenu shows a tooltip while an inline menu is collapsed. The tooltip shows the tooltip of the item or else its header; an item that disables its own tooltip shows none. |  |
| `IsDarkStyle` | `bool` | false | Gets or sets whether the menu, its items and its submenu popups are painted with the dark NavMenuToken colors, such as DarkMenuBg, DarkItemColor and DarkMenuPopupBg, instead of the light ones. |  |
| `IsInlineCollapsed` | `bool` |  | Gets or sets whether an inline menu shows only its top-level items. It takes effect only while Mode is Inline: the menu then behaves as a vertical menu whose submenus open as popups, takes InlineCollapsedWidth in place of its own width and hides the footer. Collapsing closes the open submenus and expanding reopens them; the selection is kept. |  |
| `IsItemBackgroundEnabled` | `bool` | true | Gets or sets whether the child items of an item that expands in place in an inline menu are drawn on their own background, SubMenuItemBg. When it is false that area is transparent. |  |
| `IsMotionEnabled` | `bool` |  | Gets or sets whether the menu and its items play their motion, such as the expand and collapse of submenus and the width change when an inline menu collapses or expands. The theme supplies the EnableMotion token when no value is set. Setting it to false ends a running width motion. |  |
| `IsPopupPinnedOpen` | `bool` |  | Gets or sets a value indicating whether the submenu popup remains open without requiring user interaction. Gallery semantic previews pin the popup open this way so the popup parts can be inspected and highlighted. |  |
| `ItemSpacing` | `double` |  | Gets or sets the gap between the top-level items and between the items inside each submenu and group. The inline and vertical layouts take the value from the VerticalItemsPanelSpacing token when no value is set; the horizontal layout has no gap unless a value is set. |  |
| `Mode` | `NavMenuMode` | NavMenuMode.Inline | Gets or sets the layout of the menu and the way its submenus open. The default is Inline. Changing it closes the open submenus and keeps the selection. |  |
| `SelectedItem` | `INavMenuNode?` |  | Gets or sets the selected node, or null to clear the selection. Setting a node selects its item and marks the items on its path once they are built. |  |
| `ShouldUseOverlayPopup` | `bool` |  | Gets or sets whether the submenus open in the overlay layer of the window instead of as native popup windows. When it is true, a submenu can open only where an overlay layer is available. The theme sets it to true; the default is false. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `NavMenuItemClick` | `NavMenuItemClickEventArgs` | No | Raised after an activated item was selected, which follows the item's own Click event and NavMenuNodeSelected. Activating an item so that its submenu opens does not raise it. |
| `NavMenuNodeSelected` | `NavMenuNodeSelectedEventArgs` | No | Raised after the selection is committed: SelectedItem holds the node and the items on its path are marked. It is raised for a node that the user activated, that was assigned to SelectedItem or that was reached through DefaultSelectedPath, and not when SelectedItem does not hold the node afterwards. |

### Methods

| Signature | Summary |
| --- | --- |
| `void Close()` | Closes every submenu of the menu and clears the selection. The call does nothing while IsPopupPinnedOpen is true. |

### Inherited members

- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `ItemsControl 12.2.1`: `DisplayMemberBinding`, `ItemContainerTheme`, `ItemCount`, `ItemTemplate`, `ItemsPanel`, `ItemsSource`
- Inherited from `TemplatedControl 12.2.1`: `Background`, `BackgroundSizing`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `FontFamily`, `FontFeatures`, `FontSize`, `FontStretch`, `FontStyle`, `FontVariations`, `FontWeight`, `Foreground`, `IsTemplateFocusTarget`, `LetterSpacing`, `Padding`, `Template`, `TemplateApplied`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

### NavMenuMode

| Member | Value | Summary |
| --- | --- | --- |
| `Vertical` | 0 | Top-level items are stacked vertically; submenus open in a popup. |
| `Horizontal` | 1 | Top-level items are laid out in a row; submenus open in a popup. |
| `Inline` | 2 | Submenus expand inside the menu below their parent item, indented by nesting depth. |

### HorizontalAlignment

| Member | Value | Summary |
| --- | --- | --- |
| `Stretch` | 0 | The control stretches to fill the width of the parent control. |
| `Left` | 1 | The control aligns itself to the left of the parent control. |
| `Center` | 2 | The control centers itself in the parent control. |
| `Right` | 3 | The control aligns itself to the right of the parent control. |

### VerticalAlignment

| Member | Value | Summary |
| --- | --- | --- |
| `Stretch` | 0 | The control stretches to fill the height of the parent control. |
| `Top` | 1 | The control aligns itself to the top of the parent control. |
| `Center` | 2 | The control centers itself within the parent control. |
| `Bottom` | 3 | The control aligns itself to the bottom of the parent control. |

### BackdropEffectBoundsSource

| Member | Value | Summary |
| --- | --- | --- |
| `Layout` | 0 | The layout bounds of the visual. |
| `Subtree` | 1 | The bounds of the visual's subtree. |

### BackgroundSizing

| Member | Value | Summary |
| --- | --- | --- |
| `InnerBorderEdge` | 0 | The background is drawn up to the inside edge of the border. |
| `OuterBorderEdge` | 1 | The background is drawn completely to the outside edge of the border. |
| `CenterBorder` | 2 | The background is drawn to the midpoint (center) of the border. |

### FlowDirection

| Member | Value | Summary |
| --- | --- | --- |
| `LeftToRight` | 0 |  |
| `RightToLeft` | 1 |  |

### FontStretch

| Member | Value | Summary |
| --- | --- | --- |
| `Normal` | 5 |  |
| `UltraCondensed` | 1 |  |
| `ExtraCondensed` | 2 |  |
| `Condensed` | 3 |  |
| `SemiCondensed` | 4 |  |
| `SemiExpanded` | 6 |  |
| `Expanded` | 7 |  |
| `ExtraExpanded` | 8 |  |
| `UltraExpanded` | 9 |  |

### FontStyle

| Member | Value | Summary |
| --- | --- | --- |
| `Normal` | 0 | A normal font. |
| `Italic` | 1 | An italic font. |
| `Oblique` | 2 | An oblique font. |

### FontWeight

| Member | Value | Summary |
| --- | --- | --- |
| `Thin` | 100 | Specifies a "thin" font weight. |
| `ExtraLight` | 200 | Specifies an "extra light" font weight. |
| `UltraLight` | 200 | Specifies an "ultra light" font weight. |
| `Light` | 300 | Specifies a "light" font weight. |
| `SemiLight` | 350 | Specifies a "semi light" font weight. |
| `Normal` | 400 | Specifies a "normal" font weight. |
| `Regular` | 400 | Specifies a "regular" font weight. |
| `Medium` | 500 | Specifies a "medium" font weight. |
| `DemiBold` | 600 | Specifies a "demi-bold" font weight. |
| `SemiBold` | 600 | Specifies a "semi-bold" font weight. |
| `Bold` | 700 | Specifies a "bold" font weight. |
| `ExtraBold` | 800 | Specifies an "extra bold" font weight. |
| `UltraBold` | 800 | Specifies an "ultra bold" font weight. |
| `Black` | 900 | Specifies a "black" font weight. |
| `Heavy` | 900 | Specifies a "heavy" font weight. |
| `Solid` | 900 | Specifies a "solid" font weight. |
| `ExtraBlack` | 950 | Specifies an "extra black" font weight. |
| `UltraBlack` | 950 | Specifies an "ultra black" font weight. |

### PlacementMode

| Member | Value | Summary |
| --- | --- | --- |
| `Pointer` | 0 | The popup is placed at the pointer position. |
| `Bottom` | 1 | Preferred location is below the target element. |
| `Right` | 2 | Preferred location is to the right of the target element. |
| `Left` | 3 | Preferred location is to the left of the target element. |
| `Top` | 4 | Preferred location is above the target element. |
| `Center` | 5 | Preferred location is centered over the target element. |
| `AnchorAndGravity` | 6 | The popup is placed according to PlacementAnchor and PlacementGravity rules. |
| `TopEdgeAlignedLeft` | 7 | Preferred location is above the target element, with the left edge of the popup aligned with the left edge of the target element. |
| `TopEdgeAlignedRight` | 8 | Preferred location is above the target element, with the right edge of popup aligned with right edge of the target element. |
| `BottomEdgeAlignedLeft` | 9 | Preferred location is below the target element, with the left edge of popup aligned with left edge of the target element. |
| `BottomEdgeAlignedRight` | 10 | Preferred location is below the target element, with the right edge of popup aligned with right edge of the target element. |
| `LeftEdgeAlignedTop` | 11 | Preferred location is to the left of the target element, with the top edge of popup aligned with top edge of the target element. |
| `LeftEdgeAlignedBottom` | 12 | Preferred location is to the left of the target element, with the bottom edge of popup aligned with bottom edge of the target element. |
| `RightEdgeAlignedTop` | 13 | Preferred location is to the right of the target element, with the top edge of popup aligned with top edge of the target element. |
| `RightEdgeAlignedBottom` | 14 | Preferred location is to the right of the target element, with the bottom edge of popup aligned with bottom edge of the target element. |
| `Custom` | 15 | A position and repositioning behavior that is defined by the CustomPopupPlacementCallback property. |

## Theming and Styling

### Pseudo-classes

- `:dark` Set while IsDarkStyle is true.
- `:disabled` 
- `:empty` 
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:horizontal-mode` Set while Mode is Horizontal.
- `:inline-collapsed` Set while IsEffectiveInlineCollapsed is true.
- `:inline-mode` Set while Mode is Inline.
- `:light` Set while IsDarkStyle is false, so that exactly one of this class and DarkStyle is set.
- `:pointerover` 
- `:singleitem` 
- `:vertical-mode` Set while Mode is Vertical.

### Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `item` | semantic-item | T:AtomUI.Theme.Styling.NavMenuItemStyle | T:Avalonia.Controls.Primitives.HeaderedSelectingItemsControl@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemContent` | semantic-item-content | T:AtomUI.Theme.Styling.NavMenuItemContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemIcon` | semantic-item-icon | T:AtomUI.Theme.Styling.NavMenuItemIconStyle | T:AtomUI.Controls.IconPresenter@6.3.3 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemTitle` | semantic-item-title | T:AtomUI.Theme.Styling.NavMenuItemTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `list` | semantic-list | T:AtomUI.Theme.Styling.NavMenuListStyle | T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.NavMenuPopupRootStyle | T:Avalonia.Controls.Border@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `subMenu.item` | semantic-sub-menu-item | T:AtomUI.Theme.Styling.NavMenuSubMenuItemStyle | T:Avalonia.Controls.Primitives.HeaderedSelectingItemsControl@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `subMenu.itemContent` | semantic-sub-menu-item-content | T:AtomUI.Theme.Styling.NavMenuSubMenuItemContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `subMenu.itemIcon` | semantic-sub-menu-item-icon | T:AtomUI.Theme.Styling.NavMenuSubMenuItemIconStyle | T:AtomUI.Controls.IconPresenter@6.3.3 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `subMenu.itemTitle` | semantic-sub-menu-item-title | T:AtomUI.Theme.Styling.NavMenuSubMenuItemTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `subMenu.list` | semantic-sub-menu-list | T:AtomUI.Theme.Styling.NavMenuSubMenuListStyle | T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
