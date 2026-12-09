# TransferListView

> The list view of one panel of a transfer. It shows the items of the panel as TransferListItem rows, keeps SelectedKeys in step with the checked rows, and reports rows to remove through ItemsRemoved without removing anything itself. The item decorator of the panel drives the view through ITransferView.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `IsPaginationEnabled` | `bool` |  | Whether the rows are paged. The item decorator of the panel sets it through ITransferView.SetPaginationEnabled. When it is false, the theme hides the pagination presenters and the current page actions of NotifySelectAction cover every row. |  |
| `IsSupportItemTemplate` | `bool` |  | Always true: the view renders an item template, so the item decorator forwards its own template through ITransferView.SetItemTemplate. |  |
| `IsSupportPagination` | `bool` |  | Always true: the item decorator forwards its pagination setting and page size to the view through ITransferView.SetPaginationEnabled and ITransferView.SetPageSize. |  |
| `SelectedKeys` | `IList<EntityKey>?` |  | The keys of the rows checked in this panel. The owning transfer reads and sets the value through ITransferView. The value and the row selection follow each other: a new value replaces the row selection with the rows whose items carry these keys, and a selection made in the view replaces the value with a new list of the keys of the selected rows whose item is enabled, or with null when no row is selected. Changing the items source drops the keys that the new source does not contain. While the view is attached, a collection that implements INotifyCollectionChanged has its change notifications applied to the rows as well. |  |
| `ViewType` | `TransferViewType` |  | The panel the view belongs to. The item decorator of the panel sets it, and the view adds the class of that panel, SourceItemClass or TargetItemClass, to every row. The default is Source. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `ItemsRemoved` | `TransferItemsRemovedEventArgs` | No | Raised when the remove button of a row is clicked, with the item of that row, and when NotifySelectAction receives RemoveCurrentPage, with the items of the current page. The view removes nothing itself; the owning transfer removes the reported keys from its target keys. |
| `SelectedKeyChanged` | `EventArgs` | No | Raised after SelectedKeys changed, before the rows are made to follow it. Also raised when the current collection raises CollectionChanged. |
| `SelectionCountChanged` | `SelectionCountChangedEventArgs` | No | Raised right after SelectedKeyChanged, with the number of keys SelectedKeys holds. |

### Methods

| Signature | Summary |
| --- | --- |
| `void DeselectAll()` | Clears the row selection. This replaces SelectedKeys with null unless it is already empty. |
| `void NotifySelectAction(TransferSelectAction selectAction)` | Applies a selection action of the select menu of the panel to the rows. SelectCurrentPage selects the rows of the current page, or every row when IsPaginationEnabled is false; InvertSelectCurrentPage toggles the rows of the current page; RemoveCurrentPage raises ItemsRemoved with the items of the current page and removes nothing itself. This method does nothing for the other actions. |
| `void SelectAll()` | Selects every row, which replaces SelectedKeys with the keys of the selected rows whose item is enabled. |

### Inherited members

- Inherited from [ListView](../list-view/index-en.md): `AutoScrollToSelectedItem`, `BottomPagination`, `BottomPaginationAlign`, `CustomOperatingIndicator`, `CustomOperatingIndicatorTemplate`, `EmptyIndicator`, `EmptyIndicatorPadding`, `EmptyIndicatorTemplate`, `Filter`, `FilterValue`, `FilterValueSelector`, `GroupItemTemplate`, `GroupPropertySelector`, `IsBorderless`, `IsFiltering`, `IsGroupEnabled`, `IsGroupExpansionEnabled`, `IsHideOnSinglePage`, `IsMotionEnabled`, `IsOperating`, `IsSelectable`, `IsSelected`, `IsShowEmptyIndicator`, `IsShowSelectedIndicator`, `IsTextSearchEnabled`, `ItemClickMode`, `ItemHoverBg`, `ItemKeySelector`, `ItemSelectedBg`, `OperatingMsg`, `PageIndex`, `PageSize`, `PaginationVisibility`, `SelectedIndex`, `SelectedIndexes`, `SelectedIndicator`, `SelectedItem`, `SelectedItems`, `SelectedValue`, `SelectedValueBinding`, `Selection`, `SelectionMode`, `SizeType`, `SortDescriptions`, `TopPagination`, `TopPaginationAlign`, `TotalItemCount`, `WrapSelection`, `FilterContextChanged`, `IsSelectedChanged`, `ItemClicked`, `ItemCountChanged`, `SelectionChanged`, `GetIsSelected`, `SetIsSelected`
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

### TransferSelectAction

| Member | Value | Summary |
| --- | --- | --- |
| `SelectAll` | 0 | Selects all rows of the panel. |
| `DeselectAll` | 1 | Clears the selection of the panel. |
| `SelectCurrentPage` | 2 | Selects the rows of the current page, or all rows when the panel is not paged. |
| `InvertSelectCurrentPage` | 3 | Switches the selection state of each row on the current page. |
| `RemoveCurrentPage` | 4 | Removes the rows of the current page from the target panel, which moves them back to the source panel. |
| `RemoveAll` | 5 | Removes every row from the target panel, which moves them all back to the source panel. |

### TransferViewType

| Member | Value | Summary |
| --- | --- | --- |
| `Source` | 0 | The panel that lists the items to choose from. |
| `Target` | 1 | The panel that lists the chosen items. |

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
