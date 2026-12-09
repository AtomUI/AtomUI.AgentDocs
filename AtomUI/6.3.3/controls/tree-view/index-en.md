# TreeView

> A tree of hierarchical nodes, each shown by a TreeViewItem container. It supports selecting several nodes, check boxes, child nodes loaded on demand, filtering and dragging nodes. As a form item its value is the selection.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)
- Name conflicts: `T:Avalonia.Controls.TreeView`

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `AsyncLoadTimeout` | `TimeSpan` | TimeSpan.FromSeconds(30) | Maximum time a DataLoader call for the children of a node may take. Defaults to 30 seconds. The value is read each time a node load starts. A load that takes longer ends with a TreeItemLoaded result whose status is Timeout, and no children are added. |  |
| `Behavior` | `TreeViewBehavior?` |  | The optional policy for eligible header gestures. |  |
| `CheckedItems` | `IList` |  | Gets or sets the items of the checked nodes. A read-only collection is rejected with a NotSupportedException. Changes made to the assigned collection afterwards update the check state of the nodes. Assigning null is accepted and replaces the checked items with an empty list. |  |
| `CloseMotion` | `AbstractMotion?` |  | The motion that plays on the children of a node when it collapses. null, the default, uses the built-in close motion. |  |
| `DataLoader` | `ITreeItemNodeLoader?` |  | Loads the children of a node on demand when the node is expanded. It requires ItemsSource to be set: a load that starts without an items source throws an InvalidOperationException. Only nodes whose item implements ITreeItemNode are loaded. TreeItemLoaded reports the result of a load; on success the children are appended and the node is expanded. A load can take up to AsyncLoadTimeout. |  |
| `DefaultCheckedPaths` | `IList<TreeNodePath>?` |  | The nodes that are checked by default, as TreeNodePath values. They are applied after the first layout of the tree, and applied again when the tree is loaded while a path did not resolve to a node or the property was set to another list. |  |
| `DefaultExpandedPaths` | `IList<TreeNodePath>?` |  | The nodes that are expanded by default, as TreeNodePath values: every node on a path is expanded. It is ignored while IsDefaultExpandAll is true. |  |
| `DefaultSelectedPaths` | `IList<TreeNodePath>?` |  | The nodes that are selected by default, as TreeNodePath values. They are applied after the first layout of the tree and whenever this property is set. On the first layout the nodes are selected only while nothing is selected yet and every path resolves to a node. |  |
| `EmptyIndicator` | `object?` |  | The content shown in place of an empty tree, presented by EmptyIndicatorTemplate. The tree is empty while IsShowEmptyIndicator is true and it has no nodes or the filter matches none. The built-in indicator shows only while this property and EmptyIndicatorTemplate are both null. |  |
| `EmptyIndicatorPadding` | `Thickness` |  | Insets the empty indicator, built-in or custom, from the edge of the tree. The theme sets it from the PaddingXL token. |  |
| `EmptyIndicatorTemplate` | `IDataTemplate?` |  | The template that presents EmptyIndicator in the place of an empty tree. Setting it, even without content, replaces the built-in empty indicator. |  |
| `Filter` | `IValueFilter?` |  | Decides whether a node matches FilterValue. It receives the value that FilterValueSelector returns for the node and the filter value. While it is null, the tree is not filtered. When it is still null when the tree is initialized, it is set to a ValueFilterMode.Contains filter. |  |
| `FilterHighlightForeground` | `IBrush?` |  | The foreground of the header text that matches FilterValue while FilterStrategy includes a highlight flag. The theme binds it to the FilterHighlightBrush token of the node header; null leaves the text in the normal foreground. |  |
| `FilterResultCount` | `int` |  | The number of nodes that matched the last filter pass; 0 while no filter is applied. It is updated by FilterTreeNode and drives the empty indicator while the tree is filtered. |  |
| `FilterStrategy` | `TreeFilterStrategy` | TreeFilterStrategy.All | What the filter does with the nodes it matches, as a combination of TreeFilterStrategy flags. The default, All, shows only the matching nodes with the nodes above them, highlighted, bold and expanded. |  |
| `FilterValue` | `object?` |  | The value that the nodes are matched against while Filter is set. Changing it runs the filter again. null, or a blank string, shows every node; a value set before the tree is loaded is applied when the tree is loaded. |  |
| `FilterValueSelector` | `DefaultFilterValueSelector?` |  | Selects the value of a node that Filter compares with FilterValue. null, the default, uses the header text of the node: the header of a TreeViewItem converted to a string. |  |
| `IsAutoExpandParent` | `bool` | true | Expands the nodes above a node once it has expanded, so that it is not hidden inside a collapsed parent. |  |
| `IsCheckStrictly` | `bool` | false | Checks every node independently. While false, the default, and ToggleType is CheckBox, checking a node checks its whole subtree, and the check state of its ancestors is updated from their children. |  |
| `IsDefaultExpandAll` | `bool` |  | Expands every node when the tree is loaded and again when a new items source has been shown, instead of showing only the root nodes. It takes precedence over DefaultExpandedPaths. |  |
| `IsDraggable` | `bool` |  | Lets the user drag a node with the left mouse button onto or beside another node of this tree. The drag reports its progress through the ItemDragStarted, ItemDragEnter, ItemDragOver, ItemDragLeave, ItemDropped and ItemDragCompleted events. |  |
| `IsMotionEnabled` | `bool` |  | Plays the open and close motion when a node expands or collapses, and the turn of the switcher icon. The theme sets it from the EnableMotion token; a value set on the tree overrides the token. |  |
| `IsSelectOnRightClick` | `bool` | true | Selects the node under the pointer when it is right-clicked, before its context menu opens. While false, a right-click keeps the current selection. |  |
| `IsSelectable` | `bool` | true | Lets the user select a node by clicking it or with the keyboard. While false, clicking a node does not change the selection, and setting it to false clears the current selection. A node can still opt out on its own while this is true. |  |
| `IsShowEmptyIndicator` | `bool` | true | Shows the empty indicator while the tree has no nodes or the filter matches none. While false, an empty tree shows nothing. |  |
| `IsShowIcon` | `bool` |  | Shows the icon of each node in front of its header. |  |
| `IsShowLeafIcon` | `bool` |  | Shows SwitcherLeafIcon in front of a leaf node. While false, guide lines are drawn in the place of the leaf icon. |  |
| `IsShowLine` | `bool` |  | Shows the guide lines that connect the indentation levels of the nodes. |  |
| `IsSwitcherRotation` | `bool` | true | Uses SwitcherRotationIcon as the single icon of the switcher of a node with children, which turns when the node expands, instead of switching between SwitcherExpandIcon and SwitcherCollapseIcon. |  |
| `NodeHoverMode` | `TreeItemHoverMode` | TreeItemHoverMode.Default | Selects the region of a node row that is painted with the hover and the selection backgrounds. The default, Default, paints only the label of the node. |  |
| `OpenMotion` | `AbstractMotion?` |  | The motion that plays on the children of a node when it expands. null, the default, uses the built-in open motion. |  |
| `SelectedItems` | `IList` |  | Gets or sets the collection of selected nodes. Assigning a collection replaces the selection with its entries; assigning null is accepted and clears the selection. While SelectionMode.Multiple is selected, this collection is the value of the form item. |  |
| `SwitcherCollapseIcon` | `IconTemplate?` |  | The icon that the switcher of a collapsed node shows, in place of the icon of the theme. The value is applied to every node of the tree. |  |
| `SwitcherExpandIcon` | `IconTemplate?` |  | The icon that the switcher of an expanded node shows, in place of the icon of the theme. The value is applied to every node of the tree. |  |
| `SwitcherLeafIcon` | `IconTemplate?` |  | The icon that the switcher of a leaf node shows while IsShowLeafIcon is true. |  |
| `SwitcherLoadingIcon` | `IconTemplate?` |  | The icon that the switcher shows while the children of the node are being loaded through DataLoader. |  |
| `SwitcherRotationIcon` | `IconTemplate?` |  | The icon that the switcher of a node with children shows while IsSwitcherRotation is true. It is turned by 90 degrees while the node is expanded. null, the default, uses the built-in caret icon. |  |
| `ToggleType` | `ItemToggleType` | ItemToggleType.None | The control that is shown in front of a node to check it. CheckBox shows a check box on every checkable node, Radio a radio button on the leaf nodes only, and None, the default, none of them. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `CheckedItemsChanged` | `TreeViewCheckedItemsChangedEventArgs` | No | Raised after the items in CheckedItems were changed by an update of the check state, with the items that the update removed and added. It is not raised while an items source replay is in progress. |
| `ItemClicked` | `TreeItemClickedEventArgs` | No | Raised after a node of this tree was clicked and NotifyTreeItemClicked was called for it. |
| `ItemCollapsed` | `TreeItemCollapsedEventArgs` | No | Raised after a node of this tree was collapsed. |
| `ItemContextMenuRequest` | `TreeItemContextMenuEventArgs` | No | Raised when a context menu was requested for a node of this tree. The tree has then already closed the context menus that were open and, while IsSelectOnRightClick is true, selected the node. |
| `ItemDragCompleted` | `TreeViewDragCompletedEventArgs` | No | Raised when the drag of a node ends, whether or not the node was dropped. The tree and the node are no longer flagged as dragging, and ItemDropped has already been raised for a performed drop. |
| `ItemDragEnter` | `TreeViewDragEnterEventArgs` | No | Raised while a node is dragged and the node under the pointer changes to another node of this tree. It follows ItemDragLeave for the node the pointer left, when there was one. The new node is already flagged as drag-over. |
| `ItemDragLeave` | `TreeViewDragLeaveEventArgs` | No | Raised while a node is dragged and the pointer leaves the node it was over. That node is no longer flagged as drag-over. Ending the drag over a node does not raise this event. |
| `ItemDragOver` | `TreeViewDragOverEventArgs` | No | Raised while a node is dragged and the pointer moves within the node it is already over. The move that brings the pointer onto a node raises ItemDragEnter instead. |
| `ItemDragStarted` | `TreeViewDragStartedEventArgs` | No | Raised when a press on a node with the left mouse button moves past the drag threshold and the drag starts. The node is already flagged as dragging; the event cannot cancel the drag. |
| `ItemDropped` | `TreeViewDroppedEventArgs` | No | Raised after the dragged node was inserted at its drop target. It is not raised when the target is the dragged node or one of its descendants, nor when the tree is filled from an items source and the data did not accept the move. ItemDragCompleted follows. |
| `ItemExpanded` | `TreeItemExpandedEventArgs` | No | Raised after a node of this tree was expanded. |
| `TreeItemLoaded` | `TreeViewItemLoadedEventArgs` | No | Raised after DataLoader finished loading the children of a node, with the result of the load, whether it succeeded, timed out, was canceled or failed. It is raised before successful children are appended and the node is expanded. |

### Methods

| Signature | Summary |
| --- | --- |
| `void CheckedSubTree(TreeViewItem viewItem)` | Checks the node with all of its descendants, when the node can be checked. Unless IsCheckStrictly is true, the check state of its ancestors is then updated from their children. |
| `void CollapseAll(bool? motionEnabled = null)` | Collapses every node of the tree. |
| `ISet<object> DoUnCheckedSubTree(TreeViewItem treeViewItem)` | Unchecks the node with all of its descendants and updates its ancestors like UnCheckedSubTree does, and reports the result for the subtree. |
| `void ExpandAll(bool? motionEnabled = null)` | Expands every node of the tree. |
| `void FilterTreeNode()` | Applies the filter (Filter) with the current FilterValue to the nodes and updates FilterResultCount. Nodes are collapsed first; unless FilterStrategy includes ExpandPath, the nodes that were expanded before are expanded again. The call clears the filter instead when no filter or no filter value is set, when the value is blank, or when the control is not loaded yet. |
| `void UnCheckedSubTree(TreeViewItem viewItem)` | Unchecks the node with all of its descendants, when the node can be checked. Unless IsCheckStrictly is true, the check state of its ancestors is then updated from their children. |

### Inherited members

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

### Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `item` | semantic-item | T:AtomUI.Theme.Styling.TreeViewItemStyle | T:AtomUI.Desktop.Controls.TreeViewItem | multiple |  |  | ✓ |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
