# TreeViewFlyoutPresenter

> Shows the items of a TreeViewFlyout in its popup: a FloatableTreeView that renders its items inside the ArrowDecoratedBox of its template and answers the shadow mask queries GetMaskCornerRadius, GetMaskBounds and GetMaskBackground from that box.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `ArrowPosition` | `ArrowPosition` |  | Gets or sets the edge of the box that carries the indicator arrow and, for the edge-aligned values, the end of the edge it sits toward. The value moves only the arrow; where the box lies next to its target is up to the host. The theme forwards the value to the box. A hosting TreeViewFlyout relays its own arrow position here. Without a value, the default of ArrowDecoratedBox, the owner of the property, applies. |  |
| `IsArrowVisible` | `bool` |  | Gets or sets whether the box of the template shows its indicator arrow. While it is false, the arrow is not laid out and the outline of a bordered box leaves it out. The theme forwards the value to the box. A hosting TreeViewFlyout relays its own arrow visibility here. Without a value, the default of ArrowDecoratedBox, the owner of the property, applies. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `TreeViewItemClicked` | `FlyoutTreeViewItemClickedEventArgs` | No | Raised by the Click handler this presenter attaches to its MenuItem items, when the clicked item is a TreeViewItem. The event bubbles up from this presenter and carries the clicked node in ViewItem. |

### Methods

| Signature | Summary |
| --- | --- |
| `IBrush? GetMaskBackground()` | Returns the brush the shadow mask uses: the Background of the box of the template, or null while the template is not applied or has no ArrowDecoratorPart. |
| `Rect GetMaskBounds()` | Returns the bounds of the shadow mask in the coordinates of this presenter: the content area of the box of the template, which leaves out the arrow, or the Bounds of this presenter while the template is not applied or has no ArrowDecoratorPart. |
| `CornerRadius GetMaskCornerRadius()` | Returns the corner radius the shadow mask follows: the CornerRadius of the box of the template, or a radius of 0 while the template is not applied or has no ArrowDecoratorPart. |

### Inherited members

- Inherited from [FloatableTreeView](../floatable-tree-view/index-en.md): `IsOpen`, `TreeViewFlyout`, `Closed`, `Opened`, `Close`
- Inherited from [TreeView](../tree-view/index-en.md): `AsyncLoadTimeout`, `Behavior`, `CheckedItems`, `CloseMotion`, `DataLoader`, `DefaultCheckedPaths`, `DefaultExpandedPaths`, `DefaultSelectedPaths`, `EmptyIndicator`, `EmptyIndicatorPadding`, `EmptyIndicatorTemplate`, `Filter`, `FilterHighlightForeground`, `FilterResultCount`, `FilterStrategy`, `FilterValue`, `FilterValueSelector`, `IsAutoExpandParent`, `IsCheckStrictly`, `IsDefaultExpandAll`, `IsDraggable`, `IsMotionEnabled`, `IsSelectOnRightClick`, `IsSelectable`, `IsShowEmptyIndicator`, `IsShowIcon`, `IsShowLeafIcon`, `IsShowLine`, `IsSwitcherRotation`, `NodeHoverMode`, `OpenMotion`, `SelectedItems`, `SwitcherCollapseIcon`, `SwitcherExpandIcon`, `SwitcherLeafIcon`, `SwitcherLoadingIcon`, `SwitcherRotationIcon`, `ToggleType`, `CheckedItemsChanged`, `ItemClicked`, `ItemCollapsed`, `ItemContextMenuRequest`, `ItemDragCompleted`, `ItemDragEnter`, `ItemDragLeave`, `ItemDragOver`, `ItemDragStarted`, `ItemDropped`, `ItemExpanded`, `TreeItemLoaded`, `CheckedSubTree`, `CollapseAll`, `DoUnCheckedSubTree`, `ExpandAll`, `FilterTreeNode`, `UnCheckedSubTree`
- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `ItemsControl 12.2.1`: `DisplayMemberBinding`, `ItemContainerTheme`, `ItemCount`, `ItemTemplate`, `ItemsPanel`, `ItemsSource`
- Inherited from `TemplatedControl 12.2.1`: `Background`, `BackgroundSizing`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `FontFamily`, `FontFeatures`, `FontSize`, `FontStretch`, `FontStyle`, `FontVariations`, `FontWeight`, `Foreground`, `IsTemplateFocusTarget`, `LetterSpacing`, `Padding`, `Template`, `TemplateApplied`
- Inherited from `TreeView 12.2.1`: `AutoScrollToSelectedItem`, `SelectedItem`, `SelectionMode`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

### TreeFilterStrategy

| Member | Value | Summary |
| --- | --- | --- |
| `None` | 0 | Counts the matches only: nodes are not highlighted, shown in bold or hidden, and the expanded state from before the filter is restored. |
| `HighlightedMatch` | 1 | Highlights each occurrence of the filter value in the header of every matching node. It takes precedence over HighlightedWhole. |
| `HighlightedWhole` | 2 | Highlights the whole header of every matching node, unless HighlightedMatch is also set. |
| `BoldedMatch` | 4 | Shows the header of every matching node in bold. |
| `ExpandPath` | 8 | Leaves the tree expanded after the filter pass instead of restoring the expanded state from before it, so that the path to every match is expanded. |
| `HideUnMatched` | 16 | Hides every node that does not match and has no matching descendant. The nodes above a match stay visible. |
| `MatchedOnly` | 29 | HighlightedMatch, BoldedMatch, ExpandPath and HideUnMatched: shows only the matching nodes and the nodes above them, highlighted, in bold and expanded. |
| `FullTree` | 13 | HighlightedMatch, BoldedMatch and ExpandPath: shows every node, expanded, with the matching nodes highlighted and in bold. |
| `All` | 29 | Every option except HighlightedWhole; the same value as MatchedOnly and the default of FilterStrategy. |

### TreeItemHoverMode

| Member | Value | Summary |
| --- | --- | --- |
| `Default` | 0 | The label of the node. The background covers the header content only and is as wide as that content. |
| `Block` | 1 | The header of the node. The background covers the header content, stretched to the width available to it. |
| `WholeLine` | 2 | The whole row. The hover background is painted on the header across the full width of the row. |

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

### ArrowPosition

| Member | Value | Summary |
| --- | --- | --- |
| `Bottom` | 0 | The arrow sits in the middle of the bottom edge. |
| `Right` | 1 | The arrow sits in the middle of the right edge. |
| `Left` | 2 | The arrow sits in the middle of the left edge. |
| `Top` | 3 | The arrow sits in the middle of the top edge. |
| `TopEdgeAlignedLeft` | 4 | The arrow sits on the top edge, toward its left end; the box lies below the target, with the left edges aligned. |
| `TopEdgeAlignedRight` | 5 | The arrow sits on the top edge, toward its right end; the box lies below the target, with the right edges aligned. |
| `BottomEdgeAlignedLeft` | 6 | The arrow sits on the bottom edge, toward its left end; the box lies above the target, with the left edges aligned. |
| `BottomEdgeAlignedRight` | 7 | The arrow sits on the bottom edge, toward its right end; the box lies above the target, with the right edges aligned. |
| `LeftEdgeAlignedTop` | 8 | The arrow sits on the left edge, toward its top end; the box lies to the right of the target, with the top edges aligned. |
| `LeftEdgeAlignedBottom` | 9 | The arrow sits on the left edge, toward its bottom end; the box lies to the right of the target, with the bottom edges aligned. |
| `RightEdgeAlignedTop` | 10 | The arrow sits on the right edge, toward its top end; the box lies to the left of the target, with the top edges aligned. |
| `RightEdgeAlignedBottom` | 11 | The arrow sits on the right edge, toward its bottom end; the box lies to the left of the target, with the bottom edges aligned. |

### ItemToggleType

| Member | Value | Summary |
| --- | --- | --- |
| `None` | 0 | No toggle control is shown. |
| `CheckBox` | 1 | A check box in front of the item that toggles it between checked and unchecked. |
| `Radio` | 2 | A radio button in front of the item. Checking an item clears the item that was checked before, so that only one item of a group is checked. |

### SelectionMode

| Member | Value | Summary |
| --- | --- | --- |
| `Single` | 0 | One item can be selected. |
| `Multiple` | 1 | Multiple items can be selected. |
| `Toggle` | 2 | Item selection can be toggled by tapping/spacebar. |
| `AlwaysSelected` | 4 | An item will always be selected as long as there are items to select. |

## Theming and Styling

### Pseudo-classes

- `:disabled` 
- `:draggable` The :draggable pseudo-class, set by TreeView while IsDraggable is true.
- `:empty` 
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:pointerover` 
- `:singleitem` 

### Customization boundary

[Semantic structure](./semantic-en.md)
