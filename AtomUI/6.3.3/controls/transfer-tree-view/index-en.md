# TransferTreeView

> The tree view of one panel of a tree transfer. It shows the nodes of the panel as TransferTreeViewItem containers, keeps SelectedKeys in step with the checked nodes, and leaves the nodes masked by MaskKeys out of checking. The item decorator of the panel drives the view through ITransferView. The view has neither pagination nor node removal, and the decorator shows no select menu.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `IsSupportItemTemplate` | `bool` |  | Always true: the view renders an item template, so the item decorator forwards its own template through ITransferView.SetItemTemplate. |  |
| `IsSupportPagination` | `bool` |  | Always false: the item decorator forwards neither a pagination setting nor a page size to the view, and the methods that would apply them do nothing. |  |
| `MaskKeys` | `ISet<EntityKey>?` |  | The keys of the nodes that are masked. The owning TreeTransfer passes its target keys through ITransferTreeView.SetMaskedItems, which replaces the value with a set built from them. A masked node is drawn as disabled. Clicking it does not change the checked nodes, it is neither checked nor unchecked with an ancestor's subtree, and it is left out of SelectedKeys and of the count reported through ItemCountChanged. null masks nothing. |  |
| `SelectedKeys` | `IList<EntityKey>?` |  | The keys of the nodes checked in this panel. The owning transfer reads and sets the value through ITransferView. The value and the checked nodes follow each other: a new value replaces the checked nodes with the nodes whose keys it contains, and a change of the checked nodes replaces the value with a new list of the keys of the checked nodes that are enabled and not masked, or with null when no node is checked. While the view is attached, a collection that implements INotifyCollectionChanged has its change notifications applied to the checked nodes as well. |  |
| `ViewType` | `TransferViewType` |  | The panel the view belongs to. The item decorator of the panel sets it, and the view adds the class of that panel, SourceItemClass or TargetItemClass, to every node container. The default is Source. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `ItemCountChanged` | `ItemCountChangedEventArgs` | No | Raised when MaskKeys or the items source changes, with the number of nodes at every depth that are not masked. |
| `ItemsRemoved` | `TransferItemsRemovedEventArgs` | No | Never raised: the tree view has no control that removes nodes. It exists only to satisfy ItemsRemoved. |
| `SelectedKeyChanged` | `EventArgs` | No | Raised after SelectedKeys changed, before the checked nodes are made to follow it. Also raised when the current collection raises CollectionChanged. |
| `SelectionCountChanged` | `SelectionCountChangedEventArgs` | No | Raised after SelectedKeys changed or was rebuilt from the checked nodes, with the number of keys it holds. |

### Methods

| Signature | Summary |
| --- | --- |
| `void DeselectAll()` | Unchecks every node at every depth by walking the root items and their subtrees by data. |
| `void SelectAll()` | Checks every node at every depth. It walks the root items and their subtrees by data, so nodes whose container is not realized are checked too. It hides the SelectAll of the base class, which runs instead when the caller is typed as TreeView. |

### Inherited members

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

### TransferViewType

| Member | Value | Summary |
| --- | --- | --- |
| `Source` | 0 | The panel that lists the items to choose from. |
| `Target` | 1 | The panel that lists the chosen items. |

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
