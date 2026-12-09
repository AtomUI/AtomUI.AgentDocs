# TreeSelect

> A select control whose drop-down shows a tree. In single selection the selection box shows the header of SelectedItem as text; with IsMultiple it shows the nodes of SelectedItems as tags.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `AutoScrollToSelectedItem` | `bool` |  | Whether the drop-down tree scrolls its selected node into view when the selection changes. The value is passed on to that tree view only. |  |
| `DataLoader` | `ITreeItemNodeLoader?` |  | The loader that supplies the children of a node of the drop-down tree when that node is expanded, for trees whose nodes are loaded on demand. The value is passed on to that tree view. When it is null, nothing is loaded and a node shows only the children it already holds. |  |
| `Filter` | `IValueFilter?` |  | The filter that decides which nodes of the drop-down tree match the filter text typed into the selection box. The value is passed on to that tree view. When it is still null when the control is initialized, a Contains filter is set as the current value. While it is null, typed text does not filter the tree. |  |
| `FilterHighlightForeground` | `IBrush?` |  | The foreground of the highlighted match in the header of a node of the drop-down tree. The value is passed on to that tree view. When it is not set, the theme supplies TreeSelectToken.FilterHighlightColor. |  |
| `FilterStrategy` | `TreeFilterStrategy` |  | How the drop-down tree presents the result of filtering. The flags choose whether a matching node is highlighted as a whole (HighlightedWhole), whether the match is shown bold (BoldedMatch), whether the ancestors of a matching node are expanded (ExpandPath) and whether nodes without a match are hidden (HideUnMatched). The value is passed on to that tree view. The default combines all four flags. |  |
| `FilterValueSelector` | `DefaultFilterValueSelector?` |  | Not read by the current implementation: the value is stored and its changes are raised, but the control does not pass it on to the drop-down tree, so it has no effect on filtering. |  |
| `IsDefaultExpandAll` | `bool` |  | Whether all nodes of the drop-down tree are expanded by default. The value is passed on to that tree view only. The default is false. |  |
| `IsMultiple` | `bool` |  | Whether more than one node can be selected. When true, the nodes of SelectedItems are shown as tags in the selection box. When false, the header of SelectedItem is shown there as text, and that text box accepts typed filter text while the drop-down is open and IsFilterEnabled is set. The default is false. |  |
| `IsShowIcon` | `bool` |  | Whether the nodes of the drop-down tree show their icon. The value is passed on to that tree view only. The default is false. |  |
| `IsShowLeafIcon` | `bool` |  | Whether nodes without children show their icon in the drop-down tree. The value is passed on to that tree view only. The default is false. |  |
| `IsShowLine` | `bool` |  | Whether the drop-down tree draws lines that connect a node to its children. The value is passed on to that tree view only. The default is false. |  |
| `IsShowTreeLine` | `bool` |  | Not read by the current implementation: the value is stored and its changes are raised, but neither the control nor its themes use it. IsShowLine is the property that is passed on to the drop-down tree. The default is false. |  |
| `IsSwitcherRotation` | `bool` | true | Whether the switcher of a node rotates when that node is expanded or collapsed in the drop-down tree. The value is passed on to that tree view only. The default is true. |  |
| `IsTreeCheckStrictly` | `bool` | false | Whether the check box of a node works independently of its parent and children while IsTreeCheckable is set. Otherwise checking a node also changes the check state of its parent and children. The value is passed on to the drop-down tree only. The default is false. |  |
| `IsTreeCheckable` | `bool` |  | Whether every node of the drop-down tree shows a check box and nodes are selected by checking them instead of by highlighting them. Changing this property also sets IsMultiple to true, switches the drop-down tree to check boxes and clears the selection of a tree view that already exists. The default is false. |  |
| `ItemTemplate` | `IDataTemplate?` |  | The template that renders a node of the drop-down tree; its data context is the node. The value is passed on to that tree view. When it is not set, the theme supplies a tree template that shows the Header of a node as text and takes its children from its Children collection. |  |
| `Items` | `ItemCollection` |  | The root nodes of the drop-down tree. Nodes declared as XAML content are collected here, and the collection assigned to ItemsSource is merged into it while one is assigned. |  |
| `ItemsSource` | `IEnumerable<ITreeItemNode>?` |  | The root nodes of the drop-down tree. When it is replaced, the selection is carried over to the nodes of the new source that have the same ItemKey or Value along their ancestor path; a selected node that cannot be matched this way is dropped from the selection. null leaves only the nodes of Items. |  |
| `ItemsView` | `ItemsSourceView` |  | A view of Items for enumerating the root nodes of the drop-down tree and for observing changes of that collection. |  |
| `SelectedItem` | `ITreeItemNode?` |  | The selected node while IsMultiple is false; its header is shown in the selection box. Setting it selects the node in the drop-down tree, and selecting a node there updates this property. The binding is two-way by default. The drop-down tree does not update it in multiple selection. |  |
| `SelectedItems` | `IList<ITreeItemNode>?` |  | The selected nodes while IsMultiple is true; they are shown as tags in the selection box, limited to the nodes chosen by ShowCheckedStrategy. Selecting or checking nodes in the drop-down tree replaces the list with a new one, and closing a tag removes that node and its descendants. When the assigned list notifies collection changes, adding or removing a node in place is applied to the tags and the drop-down tree as well. The binding is two-way by default. null means that nothing is selected. |  |
| `ShowCheckedStrategy` | `TreeSelectCheckedStrategy` | TreeSelectCheckedStrategy.All | Chooses which of the SelectedItems are listed as tags in the selection box while IsMultiple is true. All lists every selected node, ShowParent lists the topmost node of a fully selected subtree in place of the nodes below it, and ShowChild lists only the selected nodes that have no children. The flags can be combined; the default is All. |  |
| `TreeDefaultExpandedPaths` | `IList<TreeNodePath>?` |  | Not read by the current implementation: the value is stored and its changes are raised, but neither the control nor its themes use it, so setting it expands no node. The default is null. |  |

### Methods

| Signature | Summary |
| --- | --- |
| `void Clear()` | Clears the selection by setting SelectedItem and SelectedItems to null. The nodes of Items are not affected. The clear button of the selection box calls this method. |

### Inherited members

- Inherited from `AbstractSelect`: `ClearIcon`, `CloseMotion`, `ContentLeftAddOn`, `ContentLeftAddOnTemplate`, `ContentRightAddOn`, `ContentRightAddOnTemplate`, `DisplayPageSize`, `EmptyIndicator`, `EmptyIndicatorPadding`, `EmptyIndicatorTemplate`, `FilterValue`, `IsAllowClear`, `IsAutoClearSearchValue`, `IsDefaultOpen`, `IsDropDownOpen`, `IsFilterEnabled`, `IsLoading`, `IsMotionEnabled`, `IsPopupMatchSelectWidth`, `IsPopupPinnedOpen`, `IsResponsiveTagMode`, `IsShowEmptyIndicator`, `IsShowMaxCountIndicator`, `IsShowOverflowTip`, `LeftAddOn`, `LeftAddOnTemplate`, `MaxCount`, `MaxTagCount`, `MaxTagPlaceholder`, `OpenMotion`, `OverflowTipDelay`, `OverflowTipPlacement`, `PlaceholderForeground`, `PlaceholderText`, `Placement`, `RightAddOn`, `RightAddOnTemplate`, `ShouldUseOverlayPopup`, `SizeType`, `Status`, `StyleVariant`, `SuffixIcon`, `SuffixLoadingIcon`, `DropDownClosed`, `DropDownClosing`, `DropDownOpened`, `DropDownOpening`
- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `TemplatedControl 12.2.1`: `Background`, `BackgroundSizing`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `FontFamily`, `FontFeatures`, `FontSize`, `FontStretch`, `FontStyle`, `FontVariations`, `FontWeight`, `Foreground`, `IsTemplateFocusTarget`, `LetterSpacing`, `Padding`, `Template`, `TemplateApplied`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

### SelectPopupPlacement

| Member | Value | Summary |
| --- | --- | --- |
| `TopEdgeAlignedLeft` | 0 | Preferred location is above the target element, with the left edge of the popup aligned with the left edge of the target element. |
| `TopEdgeAlignedRight` | 1 | Preferred location is above the target element, with the right edge of popup aligned with right edge of the target element. |
| `BottomEdgeAlignedLeft` | 2 | Preferred location is below the target element, with the left edge of popup aligned with left edge of the target element. |
| `BottomEdgeAlignedRight` | 3 | Preferred location is below the target element, with the right edge of popup aligned with right edge of the target element. |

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

### TreeSelectCheckedStrategy

| Member | Value | Summary |
| --- | --- | --- |
| `ShowParent` | 1 | Shows a selected parent in place of the selected entries below it, once all of its children are selected. |
| `ShowChild` | 2 | Shows only selected entries that have no children. |
| `All` | 3 | Shows every selected entry, parents and children alike. This is the default. |

### CustomizableSizeType

| Member | Value | Summary |
| --- | --- | --- |
| `Large` | 0 | The large preset. |
| `Middle` | 1 | The middle preset. |
| `Small` | 2 | The small preset. |
| `Custom` | 3 | No preset. The control uses the sizes the application sets on it. A size that the application does not set falls back to the middle preset or stays unchanged, depending on the control. |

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

### InputControlStatus

| Member | Value | Summary |
| --- | --- | --- |
| `Default` | 0 | The frame is painted without a validation state. |
| `Warning` | 1 | The frame is painted in the warning colors. |
| `Error` | 2 | The frame is painted in the error colors. |

### InputControlStyleVariant

| Member | Value | Summary |
| --- | --- | --- |
| `Outlined` | 0 | A border on all four edges. This is the default. |
| `Filled` | 1 | A filled background without a visible border. A transparent border keeps the control as high as Outlined. |
| `Borderless` | 2 | No border is drawn. |
| `Underlined` | 3 | A border on the bottom edge only. |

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

- `:disabled` 
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:pointerover` 

### Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `clear` | semantic-clear | T:AtomUI.Theme.Styling.TreeSelectClearStyle | T:Avalonia.Controls.Button@12.2.1 |  |  |  |  |  | `6.2.0` |
| `content` | semantic-content | T:AtomUI.Theme.Styling.TreeSelectContentStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `input` | semantic-input | T:AtomUI.Theme.Styling.TreeSelectInputStyle | T:AtomUI.Desktop.Controls.TextBox |  |  |  |  |  | `6.2.0` |
| `item` | semantic-item | T:AtomUI.Theme.Styling.TreeSelectItemStyle | T:AtomUI.Desktop.Controls.Tag | multiple |  |  | ✓ |  | `6.2.0` |
| `itemContent` | semantic-item-content | T:AtomUI.Theme.Styling.TreeSelectItemContentStyle | T:AtomUI.Desktop.Controls.TextBlock |  |  |  |  |  | `6.2.0` |
| `itemRemove` | semantic-item-remove | T:AtomUI.Theme.Styling.TreeSelectItemRemoveStyle | T:AtomUI.Desktop.Controls.IconButton |  |  |  |  |  | `6.2.0` |
| `placeholder` | semantic-placeholder | T:AtomUI.Theme.Styling.TreeSelectPlaceholderStyle | T:AtomUI.Desktop.Controls.TextBlock |  |  |  |  |  | `6.2.0` |
| `popup.list` | semantic-popup-list | T:AtomUI.Theme.Styling.TreeSelectPopupListStyle | T:Avalonia.Controls.Control@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.listItem` | semantic-popup-list-item | T:AtomUI.Theme.Styling.TreeSelectPopupListItemStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.TreeSelectPopupRootStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ |  |  | `6.2.0` |
| `prefix` | semantic-prefix | T:AtomUI.Theme.Styling.TreeSelectPrefixStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `suffix` | semantic-suffix | T:AtomUI.Theme.Styling.TreeSelectSuffixStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  |  |  |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
