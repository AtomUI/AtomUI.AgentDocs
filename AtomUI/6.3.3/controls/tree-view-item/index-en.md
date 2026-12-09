# TreeViewItem

> The container of one node in a TreeView: it hosts the node header and the children viewport, mirrors the state of the item data it was prepared from, and routes checking, selection and expansion through the interaction handler of the owning tree.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)
- Name conflicts: `T:Avalonia.Controls.TreeViewItem`

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `GroupName` | `string?` |  | The radio group of the node's check indicator, shared with GroupName. Nodes that share a group name accept only one checked node among them. Set it on the item or on its node data. A change moves the item from its previous group to the new one in the group manager of the owning tree; a change to null or an empty string only removes the item from its previous group. |  |
| `Icon` | `PathIcon?` |  | The icon shown in the node row. It is visible only while IsShowIcon is true; null shows no icon. The value is copied from the node data when the container is prepared and follows later changes of a BindableTreeItemNode. |  |
| `IsChecked` | `bool?` | false | The check state of the node: true for checked and false for unchecked; null reads as false through IsChecked. A change that is not part of applying node data is reported to the interaction handler of the owning tree as a check toggle. The default is false. |  |
| `IsIndicatorEnabled` | `bool` | true | Whether the check indicator of the node accepts input. With false the indicator is disabled and the node is not checkable, whatever ToggleType is. Set it on the item or on its node data; the default is true. |  |
| `IsLeaf` | `bool` |  | Whether the node has no children. The header uses it to present the node as a leaf, with the leaf icon in place of the switcher when the tree shows leaf icons. The value comes from the node data and is recomputed from ItemCount when the item count changes: without a data loader a node is a leaf when it has no children, with a data loader only once its asynchronous load has finished. |  |
| `IsLoading` | `bool` | false | Whether the children of the node are being loaded asynchronously. The owning tree sets it while a data loader request runs, the header is bound to it, and RequestToggleExpand returns false while it is true. |  |
| `ItemKey` | `EntityKey?` |  | The key that identifies the node in node paths. A path segment matches this key, or the string form of Value when this is null. Set it on the item or on its node data. |  |
| `ToggleType` | `ItemToggleType` |  | The kind of check indicator the node shows: none, a check box or a radio button. The owning TreeView forwards its value to every item container, so set it there and not on a single node. A change updates the pseudo-classes of the item and re-registers it with its radio group. |  |
| `Value` | `object?` |  | A value the application stores with the node. It is copied from the node data when the container is prepared and, while ItemKey is null, its string form identifies the node in node paths. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `Click` | `RoutedEventArgs` | No | Raised when the left mouse button is released inside the node header. The default interaction handler of the tree calls NotifyHeaderClick first and then raises this event, which carries a plain RoutedEventArgs. |
| `ContextMenuRequest` | `RoutedEventArgs` | No | Raised when the right mouse button is released inside the node header. The default interaction handler raises it after it closed the context menus open in the tree and, when IsSelectOnRightClick is on, after it selected the node. The event tunnels and bubbles; the owning TreeView handles it and raises ItemContextMenuRequest. |

### Inherited members

- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `ItemsControl 12.2.1`: `DisplayMemberBinding`, `ItemContainerTheme`, `ItemCount`, `ItemTemplate`, `ItemsPanel`, `ItemsSource`
- Inherited from `HeaderedItemsControl 12.2.1`: `Header`, `HeaderTemplate`
- Inherited from `TemplatedControl 12.2.1`: `Background`, `BackgroundSizing`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `FontFamily`, `FontFeatures`, `FontSize`, `FontStretch`, `FontStyle`, `FontVariations`, `FontWeight`, `Foreground`, `IsTemplateFocusTarget`, `LetterSpacing`, `Padding`, `Template`, `TemplateApplied`
- Inherited from `TreeViewItem 12.2.1`: `IsExpanded`, `IsSelected`, `Level`, `Collapsed`, `Expanded`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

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

### ItemToggleType

| Member | Value | Summary |
| --- | --- | --- |
| `None` | 0 | No toggle control is shown. |
| `CheckBox` | 1 | A check box in front of the item that toggles it between checked and unchecked. |
| `Radio` | 2 | A radio button in front of the item. Checking an item clears the item that was checked before, so that only one item of a group is checked. |

## Theming and Styling

### Pseudo-classes

- `:disabled` 
- `:empty` 
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:keyboard-active` Set on a node and on its header while the node is the keyboard active node of the tree view.
- `:pointerover` 
- `:pressed` 
- `:radio` Set on a node and on its header while the node's ItemToggleType is Radio.
- `:selected` 
- `:singleitem` 
- `:toggle` Set on a node and on its header while the node's ItemToggleType is CheckBox.

### Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `item` | semantic-item | T:AtomUI.Theme.Styling.TreeViewItemItemStyle | T:AtomUI.Desktop.Controls.TreeViewItem | multiple |  |  | ✓ |  | `6.2.0` |
| `itemIcon` | semantic-item-icon | T:AtomUI.Theme.Styling.TreeViewItemItemIconStyle | T:AtomUI.Controls.IconPresenter@6.3.3 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemIndicator` | semantic-item-indicator | T:AtomUI.Theme.Styling.TreeViewItemItemIndicatorStyle | T:Avalonia.Controls.Primitives.ToggleButton@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemSwitcher` | semantic-item-switcher | T:AtomUI.Theme.Styling.TreeViewItemItemSwitcherStyle | T:Avalonia.Controls.Primitives.ToggleButton@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemTitle` | semantic-item-title | T:AtomUI.Theme.Styling.TreeViewItemItemTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
