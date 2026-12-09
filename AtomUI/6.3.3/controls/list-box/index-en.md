# ListBox

> A list that presents its items as ListBoxItem rows with AtomUI sizing, split lines, an empty indicator and text filtering. The row settings of the list are forwarded to every row container.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)
- Name conflicts: `T:Avalonia.Controls.ListBox`

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `EmptyIndicator` | `object?` |  | Gets or sets the content shown in place of the list when no row is visible, i.e. the list is empty or the filter matches nothing. While it or EmptyIndicatorTemplate is set, the default empty indicator is hidden. |  |
| `EmptyIndicatorPadding` | `Thickness` |  | Gets or sets the space around the empty indicator: the padding of a custom indicator and the margin of the default one. The theme derives it from SizeType. |  |
| `EmptyIndicatorTemplate` | `IDataTemplate?` |  | Gets or sets the template that presents EmptyIndicator. Setting it hides the default empty indicator, also when EmptyIndicator is null. |  |
| `Filter` | `IValueFilter?` |  | Gets or sets the rule that decides whether an item matches FilterValue. It receives the value picked by FilterValueSelector and the filter value, and returns whether the item matches. When no filter is set at initialization, a Contains filter is set instead; clearing the property afterwards ends filtering. |  |
| `FilterHighlightForeground` | `IBrush?` |  | Gets or sets the foreground of the matched text of an item while filtering is active. The value is forwarded to every row; the theme sets it from the ListBox token FilterHighlightColor. |  |
| `FilterHighlightStrategy` | `TextBlockHighlightStrategy` | TextBlockHighlightStrategy.All | Gets or sets how a row presents the text of its item while filtering is active: whether the matched text is painted in FilterHighlightForeground, whether it is bold, and whether rows that do not match are hidden. The value is forwarded to every row. The default, All, does all three. |  |
| `FilterResultCount` | `int` |  | Gets the number of items that match the current filter, or 0 when filtering is not active. |  |
| `FilterValue` | `object?` |  | Gets or sets the value that items are matched against by Filter. Filtering is active only while both properties are set; null shows every row. |  |
| `FilterValueSelector` | `DefaultFilterValueSelector?` |  | Gets or sets a function that picks, from an item, the value passed to Filter. When it is null, the text of an IListItemData is used, or a string item itself, or otherwise the item. |  |
| `IsBorderless` | `bool` | false | Gets or sets whether the list has no frame border. When true, the frame is drawn without a border whatever its border thickness, and every row including the last one shows its split line. The default is false, which leaves the last row without a split line. |  |
| `IsFiltering` | `bool` |  | Gets whether the items are currently filtered, which is the case while both Filter and FilterValue are set. While true, each row shows the emphasized text of its item instead of its content. |  |
| `IsMotionEnabled` | `bool` |  | Gets or sets whether changes of the background and foreground of a row animate. The value is forwarded to every row; the theme sets it from the EnableMotion token. The list switches it off on a row while the row is prepared or recycled, so that restoring the state of the row does not animate. |  |
| `IsSelectable` | `bool` | true | Gets or sets whether the user can select rows with the pointer or the keyboard. The default is true. Setting the value to false clears the current selection. |  |
| `IsShowEmptyIndicator` | `bool` | true | Gets or sets whether an indicator replaces the list when no row is visible, i.e. the list is empty or the filter matches nothing. When false, no indicator is shown. The default is true. |  |
| `IsShowSelectedIndicator` | `bool` | false | Gets or sets whether a selected row shows the SelectedIndicator on its right. The value is forwarded to every row and has an effect only on rows that are selected. The default is false. |  |
| `ItemHoverBg` | `IBrush?` |  | Gets or sets the background of an enabled row while the pointer is over it. A selected row keeps its ItemSelectedBg instead. The value is forwarded to every row; the theme sets it from the ListBox token ItemHoverBgColor, and null paints no hover background. |  |
| `ItemSelectedBg` | `IBrush?` |  | Gets or sets the background of a selected row that is enabled, whether or not the pointer is over it. The value is forwarded to every row; the theme sets it from the ListBox token ItemSelectedBgColor, and null paints none. |  |
| `SelectedIndicator` | `IconTemplate?` |  | Gets or sets the icon that a selected row shows on its right when IsShowSelectedIndicator is true. The value is forwarded to every row; the theme supplies a check mark, and null shows no icon. |  |
| `SizeType` | `CustomizableSizeType` |  | Gets or sets the size step of the list. It is forwarded to every row, whose theme takes the minimum height and padding of the row from it, and selects the corner radius of the list and the padding of the empty indicator. Clearing the value restores the default of SizeTypeProperty. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `ItemClicked` | `ListBoxItemClickedEventArgs` | No | Raised when a row container of this list is clicked, after NotifyListBoxItemClicked was called for it. The argument carries the clicked row container. The event cannot be canceled. |
| `ItemCountChanged` | `ItemCountChangedEventArgs` | No | Raised after the number of items of the list changed. The argument carries the new number of items. |

### Inherited members

- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `ItemsControl 12.2.1`: `DisplayMemberBinding`, `ItemContainerTheme`, `ItemCount`, `ItemTemplate`, `ItemsPanel`, `ItemsSource`
- Inherited from `ListBox 12.2.1`: `Scroll`, `SelectedItems`, `Selection`, `SelectionMode`
- Inherited from `SelectingItemsControl 12.2.1`: `AutoScrollToSelectedItem`, `IsSelected`, `IsTextSearchEnabled`, `SelectedIndex`, `SelectedItem`, `SelectedValue`, `SelectedValueBinding`, `WrapSelection`, `IsSelectedChanged`, `SelectionChanged`
- Inherited from `TemplatedControl 12.2.1`: `Background`, `BackgroundSizing`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `FontFamily`, `FontFeatures`, `FontSize`, `FontStretch`, `FontStyle`, `FontVariations`, `FontWeight`, `Foreground`, `IsTemplateFocusTarget`, `LetterSpacing`, `Padding`, `Template`, `TemplateApplied`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

### TextBlockHighlightStrategy

| Member | Value | Summary |
| --- | --- | --- |
| `HighlightedMatch` | 1 | Gives each occurrence of the highlight words in the text its own highlighted run. |
| `HighlightedWhole` | 2 | Highlights the whole text as one run when it contains the highlight words. Ignored when HighlightedMatch is also set. |
| `BoldedMatch` | 4 | Also renders the highlighted runs in bold. Has no effect unless HighlightedMatch or HighlightedWhole is set. |
| `HideUnMatched` | 8 | Has no effect: HighlightableTextBlock never reads this flag, and text that does not match is always shown. |
| `All` | 13 | Combines HighlightedMatch, BoldedMatch and HideUnMatched. This is the default of HighlightStrategy. |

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
- `:empty` 
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:pointerover` 
- `:singleitem` 

### Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `item` | semantic-item | T:AtomUI.Theme.Styling.ListBoxItemStyle | T:AtomUI.Desktop.Controls.ListBoxItem | multiple |  |  | ✓ |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
