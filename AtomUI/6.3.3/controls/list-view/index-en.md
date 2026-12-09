# ListView

> Displays a scrollable list of data items in ListViewItem containers, with selection, grouping, filtering, sorting and paging.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `AutoScrollToSelectedItem` | `bool` | true | Scrolls the selection anchor into view when the list is attached to a visual tree or its template is applied. The scroll runs at most once per template application, and only when the anchor item is in the current view. The default is true. |  |
| `BottomPagination` | `AbstractPagination?` |  | Gets or sets the pager shown below the items, or null to show none. The list keeps the pager in step with the paged collection view and pages the view when the pager requests another page. |  |
| `BottomPaginationAlign` | `PaginationAlign` | PaginationAlign.End | Gets or sets the horizontal alignment of BottomPagination, End by default. The value is relayed to the pager. |  |
| `CustomOperatingIndicator` | `object?` |  | Gets or sets the content that replaces the default spinning indicator while IsOperating is true. |  |
| `CustomOperatingIndicatorTemplate` | `IDataTemplate?` |  | Gets or sets the template that builds the custom operating indicator from CustomOperatingIndicator. |  |
| `EmptyIndicator` | `object?` |  | Gets or sets the content shown when the list is empty and IsShowEmptyIndicator is true. The theme's default empty indicator is replaced as soon as this property or EmptyIndicatorTemplate is set. |  |
| `EmptyIndicatorPadding` | `Thickness` |  | Gets or sets the padding around the empty indicator. The theme derives it from SizeType: the large size uses a wider padding than the other sizes. |  |
| `EmptyIndicatorTemplate` | `IDataTemplate?` |  | Gets or sets the template that builds the custom empty indicator from EmptyIndicator. Setting it replaces the theme's default empty indicator. |  |
| `Filter` | `IValueFilter?` |  | Gets or sets the filter that decides which items stay visible while FilterValue is set. It receives the value that FilterValueSelector reads from an item and hides the item when it returns false. Filtering needs both this property and FilterValue. |  |
| `FilterValue` | `object?` |  | Gets or sets the value the items are filtered by while Filter is set. null turns filtering off. |  |
| `FilterValueSelector` | `DefaultFilterValueSelector?` |  | Gets or sets the function that reads the value of an item which Filter receives. Unless one is set, the Content of an IListItemData item is used. |  |
| `GroupItemTemplate` | `IDataTemplate?` |  | Gets or sets the template that builds the header row of a group. The theme supplies a default template that shows the Content of the group header item. |  |
| `GroupPropertySelector` | `DefaultFilterValueSelector?` |  | Gets or sets the function that returns the group key of an item while IsGroupEnabled is true; items with the same key form one group. It is applied when the item source changes, when grouping is switched on and when the selector itself is replaced. Unless one is set, the list uses the Group of an IGroupHeader item. |  |
| `IsBorderless` | `bool` | false | Gets or sets whether the list is drawn without the border set by BorderThickness. A borderless list keeps the split line under the last item row; a bordered list drops it there unless BottomPagination is set. |  |
| `IsFiltering` | `bool` |  | Gets whether the items are currently filtered, which requires both Filter and FilterValue to be set. |  |
| `IsGroupEnabled` | `bool` | false | Gets or sets whether the items are grouped, with a header row in front of each group. The group key comes from GroupPropertySelector. |  |
| `IsGroupExpansionEnabled` | `bool` |  | Allows users to expand and collapse generated group headers when grouping is enabled. Groups start expanded. The default is false. |  |
| `IsHideOnSinglePage` | `bool` |  | Gets or sets whether the pagers hide their content while the items fit on one page. The value is relayed to TopPagination and BottomPagination; it is false by default. |  |
| `IsMotionEnabled` | `bool` |  | Gets or sets whether item rows animate their state changes. The theme follows the global EnableMotion token, and the value is forwarded to the item containers and the pagers. |  |
| `IsOperating` | `bool` |  | Gets or sets whether the operating indicator spins over the list content, which signals a running operation. It is false by default. |  |
| `IsSelectable` | `bool` | true | Gets or sets whether the user can select item rows with the pointer and the keyboard. It is true by default; setting it to false clears the selection. |  |
| `IsSelected` | `bool` |  | Identifies the IsSelected attached property, which records on an item container whether its item is selected. |  |
| `IsShowEmptyIndicator` | `bool` | true | Gets or sets whether an empty indicator replaces the item area while TotalItemCount is 0. It is true by default; with false the item area stays empty. |  |
| `IsShowSelectedIndicator` | `bool` | false | Gets or sets whether item rows show SelectedIndicator. It is false by default, and the value is forwarded to every item container. |  |
| `IsTextSearchEnabled` | `bool` | false | Enables selection by typing: text that reaches the list is appended to a search term, and the first item of the current view whose ToString() result starts with the term, ignoring case, is selected. The default is false. |  |
| `ItemClickMode` | `ClickMode` |  | Gets or sets whether an item row is clicked on the press or on the release of the left button; the default is Release. The value is forwarded to every item container. |  |
| `ItemHoverBg` | `IBrush?` |  | Gets or sets the background of a hovered item row. Group header rows do not use it. When it is cleared, the theme supplies the list's ItemHoverBgColor. null paints no background. |  |
| `ItemKeySelector` | `ListItemKeySelector?` |  | A delegate that returns the key which identifies a source item. The default is null, which sets no selector. |  |
| `ItemSelectedBg` | `IBrush?` |  | Gets or sets the background of a selected, enabled item row. Group header rows do not use it. When it is cleared, the theme supplies the list's ItemSelectedBgColor. null paints no background. |  |
| `OperatingMsg` | `string?` |  | Gets or sets the tip text shown with the operating indicator while IsOperating is true. |  |
| `PageIndex` | `int` | AbstractPagination.DefaultCurrentPage | Zero-based index of the page shown by the data view, as reported by the last page change of the view. |  |
| `PageSize` | `int` | 0 | Number of items per page. The default is 0, which turns paging off; a value greater than zero turns paging on and is handed to both pagers as well. |  |
| `PaginationVisibility` | `ListPaginationVisibility` | ListPaginationVisibility.Bottom | Gets or sets which pagers are visible; the default is Bottom. A pager stays hidden while the value excludes its side. |  |
| `SelectedIndex` | `int` |  | The source index of the active item, or -1 when there is no active item. Setting a non-negative index selects that item through the selection model; setting a negative index clears the selection. |  |
| `SelectedIndexes` | `IReadOnlyList<int>` |  | The source indexes of the selected items. |  |
| `SelectedIndicator` | `IconTemplate?` |  | Gets or sets the icon of the selected indicator of an item row, which is used while IsShowSelectedIndicator is true. The theme supplies a check icon, and the value is forwarded to every item container. |  |
| `SelectedItem` | `object?` |  | The active item, or null when there is no active item. |  |
| `SelectedItems` | `IReadOnlyList<object?>` |  | The selected items, in the order of SelectedIndexes. |  |
| `SelectedValue` | `object?` |  | The value of the active item evaluated with SelectedValueBinding, or the active item itself when no binding is set. null when there is no active item. |  |
| `SelectedValueBinding` | `BindingBase?` |  | The binding that is evaluated on the active item to produce SelectedValue. The default, null, makes SelectedValue the active item itself. |  |
| `Selection` | `IListViewSelection` |  | The selection model of the list, through which the selection is queried and changed. A change made through it updates SelectedIndex, SelectedIndexes, SelectedItem, SelectedItems and SelectedValue, and raises SelectionChanged when the selected items change. |  |
| `SelectionMode` | `SelectionMode` |  | The selection behavior, as a combination of SelectionMode flags. A plain selection always replaces the current one. SelectionMode.Multiple lets a range selection extend the selection from the anchor and lets a toggle add or remove a single item. SelectionMode.Toggle makes every selection toggle the item without the toggle modifier. SelectionMode.AlwaysSelected selects the first item of the current view when a collection change leaves the selection empty. |  |
| `SizeType` | `CustomizableSizeType` |  | Gets or sets the size step of the list; the default is Middle. The theme derives the item padding, the corner radius of the list frame and EmptyIndicatorPadding from it, and it is forwarded to every item container. |  |
| `SortDescriptions` | `IList<IListSortDescription>?` |  | Gets or sets the sort descriptions that order the items, applied in list order. null leaves the items unsorted. The entries are copied when this property or the item source changes; edits to the assigned list take effect only then. |  |
| `TopPagination` | `AbstractPagination?` |  | Gets or sets the pager shown above the items, or null to show none. The list keeps the pager in step with the paged collection view and pages the view when the pager requests another page. |  |
| `TopPaginationAlign` | `PaginationAlign` | PaginationAlign.End | Gets or sets the horizontal alignment of TopPagination, End by default. The value is relayed to the pager. |  |
| `TotalItemCount` | `int` |  | Gets the number of items the collection view holds, counted over all pages. A change raises ItemCountChanged and updates the :empty and :singleitem pseudo-classes of the list. |  |
| `WrapSelection` | `bool` | false | Makes keyboard navigation of the selection move from the last item to the first one and from the first item to the last one, instead of stopping at the ends. The default is false. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `FilterContextChanged` | `EventArgs` | No | Raised after the filter description of the collection view was rebuilt, which happens when the item source, Filter, FilterValue or FilterValueSelector changes. |
| `IsSelectedChanged` | `RoutedEventArgs` | No | Identifies the IsSelectedChanged routed event: a bubbling notification that the IsSelected attached property of an item container changed. |
| `ItemClicked` | `ListViewItemClickedEventArgs` | No | Raised when an item row is clicked, which happens on the press or on the release of the left button as ItemClickMode selects. It is raised after NotifyItemClicked has run. |
| `ItemCountChanged` | `ItemCountChangedEventArgs` | No | Raised after TotalItemCount changed; the event data carries the new count. |
| `SelectionChanged` | `ListViewSelectionChangedEventArgs` | No | Raised after the selected items change. |

### Methods

| Signature | Summary |
| --- | --- |
| `bool GetIsSelected(Control control)` | Returns whether the container is marked as selected. |
| `void SetIsSelected(Control control, bool value)` | Marks the container as selected or not selected. |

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

### ListPaginationVisibility

| Member | Value | Summary |
| --- | --- | --- |
| `None` | 0 | Hides both pagers. |
| `Top` | 1 | Shows only the top pager (TopPagination). |
| `Bottom` | 2 | Shows only the bottom pager (BottomPagination). |
| `Both` | 3 | Shows both pagers. |

### PaginationAlign

| Member | Value | Summary |
| --- | --- | --- |
| `Start` | 0 | The pager sits at the left edge of the width its parent provides. This is the default of Align. |
| `Center` | 1 | The pager is centered in the width its parent provides. |
| `End` | 2 | The pager sits at the right edge of the width its parent provides. |

### CustomizableSizeType

| Member | Value | Summary |
| --- | --- | --- |
| `Large` | 0 | The large preset. |
| `Middle` | 1 | The middle preset. |
| `Small` | 2 | The small preset. |
| `Custom` | 3 | No preset. The control uses the sizes the application sets on it. A size that the application does not set falls back to the middle preset or stays unchanged, depending on the control. |

### ClickMode

| Member | Value | Summary |
| --- | --- | --- |
| `Release` | 0 | The Click event is raised when the pointer is released. |
| `Press` | 1 | The Click event is raised when the pointer is pressed. |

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

### SelectionMode

| Member | Value | Summary |
| --- | --- | --- |
| `Single` | 0 | One item can be selected. |
| `Multiple` | 1 | Multiple items can be selected. |
| `Toggle` | 2 | Item selection can be toggled by tapping/spacebar. |
| `AlwaysSelected` | 4 | An item will always be selected as long as there are items to select. |

### PaginationAlign

| Member | Value | Summary |
| --- | --- | --- |
| `Start` | 0 | The pager sits at the left edge of the width its parent provides. This is the default of Align. |
| `Center` | 1 | The pager is centered in the width its parent provides. |
| `End` | 2 | The pager sits at the right edge of the width its parent provides. |

## Theming and Styling

### Pseudo-classes

- `:disabled` 
- `:empty` 
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:pointerover` 
- `:singleitem` 

### Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `groupHeader` | semantic-group-header | T:AtomUI.Theme.Styling.ListViewGroupHeaderStyle | T:AtomUI.Desktop.Controls.ListViewItem | multiple |  |  | ✓ |  | `6.2.0` |
| `item` | semantic-item | T:AtomUI.Theme.Styling.ListViewItemStyle | T:AtomUI.Desktop.Controls.ListViewItem | multiple |  |  | ✓ |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
