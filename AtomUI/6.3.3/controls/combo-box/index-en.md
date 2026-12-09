# ComboBox

> An Ant Design style combo box: a drop-down list of options with an optional editable text box that filters the options, add-ons outside and inside the input frame, and a clear button. It reports its selected item to a form and shows the feedback of that form.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)
- Name conflicts: `T:Avalonia.Controls.ComboBox`

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `CloseMotion` | `AbstractMotion?` |  | Motion played when the drop-down closes. The theme sets it to PopupMotionDefaults.SelectClose, the template hands it to the drop-down popup, and clearing a local value falls back to the theme value. |  |
| `ContentLeftAddOn` | `object?` |  | Content of the add-on inside the input frame, to the left of the text. LeftAddOn is the add-on attached outside the frame. |  |
| `ContentLeftAddOnTemplate` | `IDataTemplate?` |  | Template used to build ContentLeftAddOn. |  |
| `ContentRightAddOn` | `object?` |  | Content of the add-on inside the input frame, to the right of the text and before the form feedback icon and the action group with the clear button and the arrow handle. RightAddOn is the add-on attached outside the frame. |  |
| `ContentRightAddOnTemplate` | `IDataTemplate?` |  | Template used to build ContentRightAddOn. |  |
| `DropDownDisplayPageSize` | `int` | 10 | Number of option rows the drop-down shows before it scrolls; the default is 10. The maximum drop-down height is this number times ItemHeight, plus the top and bottom padding of the popup content. |  |
| `EmptyIndicator` | `object?` |  | Custom empty content. The default Empty is shown when both content and template are null. |  |
| `EmptyIndicatorPadding` | `Thickness` |  | Padding around empty content. Defaults to zero; the default theme supplies SharedToken.Padding. |  |
| `EmptyIndicatorTemplate` | `IDataTemplate?` |  | Template for empty content, including null content when only a template is specified. The template must match the supplied content through IDataTemplate.Match. |  |
| `Filter` | `IValueFilter?` |  | Filter that decides whether an option item matches the typed text: it receives the item's filter value and the current FilterValue. It is used while IsFilterEnabled is in effect and FilterValue is not empty. A null filter is replaced by a contains filter when the control is initialized. |  |
| `FilterValue` | `object?` |  | Text the filter compares the option items with. While filtering is in effect it follows Text (an empty text gives null, which leaves every item visible); a value set directly is overwritten by the next text change. |  |
| `FilterValueSelector` | `DefaultFilterValueSelector?` |  | Chooses the value of an item that Filter compares with FilterValue. When it is null, the display text of the item is used. |  |
| `IsAllowClear` | `bool` |  | Shows the clear button inside the input frame. It appears only while there is a value to clear, the control is enabled, and the pointer is over the control or the focus is within it. Clicking it clears the typed text and the selection. |  |
| `IsFilterEnabled` | `bool` |  | Hides the option items that do not match the typed text. It takes effect only while IsEditable is true: FilterValue then follows Text, and an item stays visible while Filter accepts it. |  |
| `IsMotionEnabled` | `bool` |  | Switch for the motion of the control. The drop-down popup, the input frame, the arrow handle, the clear button and the option item containers all receive this value. The theme supplies the token value. |  |
| `IsPopupPinnedOpen` | `bool` |  | Keeps the candidate popup open: while true, light-dismiss close requests (an outside click or Escape) are ignored, and clearing IsDropDownOpen re-opens the drop-down. The drop-down still closes while the control is detached and opens again when it is attached. Setting it to true opens a closed drop-down. The Gallery semantic part preview uses it to keep the popup.* parts highlighted. |  |
| `IsShowEmptyIndicator` | `bool` | true | Whether to show the empty indicator when the source is empty or filtering has no visible matches. Defaults to true and does not change filtering or selection. |  |
| `IsShowOverflowTip` | `bool` | true | Shows a tip with the text of the selected item when that text does not fit the selection area of the input frame. The default is true. |  |
| `LeftAddOn` | `object?` |  | Content of the add-on attached outside the input frame, on its left. The add-on box is shown only while this value is not null. ContentLeftAddOn places content inside the frame. |  |
| `LeftAddOnTemplate` | `IDataTemplate?` |  | Template used to build LeftAddOn. |  |
| `OpenMotion` | `AbstractMotion?` |  | Motion played when the drop-down opens. The theme sets it to PopupMotionDefaults.SelectOpen, the template hands it to the drop-down popup, and clearing a local value falls back to the theme value. |  |
| `OptionFontSize` | `double` |  | Font size of the option items in the drop-down; it is bound to every item container. The theme supplies the token value. |  |
| `OverflowTipDelay` | `int` | 1200 | Time in milliseconds the pointer must rest on the selection before its overflow tip appears. The default is 1200. |  |
| `OverflowTipPlacement` | `PlacementMode` | PlacementMode.TopEdgeAlignedLeft | Position of the overflow tip relative to the input frame. The default is TopEdgeAlignedLeft. |  |
| `RightAddOn` | `object?` |  | Content of the add-on attached outside the input frame, on its right. The add-on box is shown only while this value is not null. ContentRightAddOn places content inside the frame. |  |
| `RightAddOnTemplate` | `IDataTemplate?` |  | Template used to build RightAddOn. |  |
| `ShouldUseOverlayPopup` | `bool` | true | Value handed to the drop-down popup as ShouldUseOverlayLayer. When true, the default, the popup is hosted in the overlay layer of the window. |  |
| `SizeType` | `CustomizableSizeType` |  | Size of the control. The template passes it to the input frame, and every option item container follows it. Large and Small use the large and small font sizes; Middle and Custom use the middle font size. |  |
| `Status` | `InputControlStatus` |  | Status that the input frame shows, such as error or warning. The template passes it to the frame, and the :warning pseudo-class follows the status resolved from this value and FormStatus. |  |
| `StyleVariant` | `InputControlStyleVariant` |  | Visual style of the input frame: outlined, filled or borderless. The template passes it to the frame. With the filled and borderless styles, the selected text takes the error or warning color under the :error or :warning state. |  |

### Inherited members

- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `ComboBox 12.2.1`: `HorizontalContentAlignment`, `IsDropDownOpen`, `IsEditable`, `MaxDropDownHeight`, `PlaceholderForeground`, `PlaceholderText`, `SelectionBoxItem`, `SelectionBoxItemTemplate`, `Text`, `VerticalContentAlignment`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `ItemsControl 12.2.1`: `DisplayMemberBinding`, `ItemContainerTheme`, `ItemCount`, `ItemTemplate`, `ItemsPanel`, `ItemsSource`
- Inherited from `SelectingItemsControl 12.2.1`: `AutoScrollToSelectedItem`, `IsSelected`, `IsTextSearchEnabled`, `SelectedIndex`, `SelectedItem`, `SelectedValue`, `SelectedValueBinding`, `WrapSelection`, `IsSelectedChanged`, `SelectionChanged`
- Inherited from `TemplatedControl 12.2.1`: `Background`, `BackgroundSizing`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `FontFamily`, `FontFeatures`, `FontSize`, `FontStretch`, `FontStyle`, `FontVariations`, `FontWeight`, `Foreground`, `IsTemplateFocusTarget`, `LetterSpacing`, `Padding`, `Template`, `TemplateApplied`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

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
- `:dropdownopen` 
- `:empty` 
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:pointerover` 
- `:pressed` 
- `:singleitem` 

### Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `clear` | semantic-clear | T:AtomUI.Theme.Styling.ComboBoxClearStyle | T:AtomUI.Desktop.Controls.IconButton |  |  |  |  |  | `6.2.14` |
| `content` | semantic-content | T:AtomUI.Theme.Styling.ComboBoxContentStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `frame` | semantic-frame | T:AtomUI.Theme.Styling.ComboBoxFrameStyle | T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3 |  |  |  |  |  | `6.2.0` |
| `indicator` | semantic-indicator | T:AtomUI.Theme.Styling.ComboBoxIndicatorStyle | T:AtomUI.Desktop.Controls.IconButton |  |  |  |  |  | `6.2.0` |
| `input` | semantic-input | T:AtomUI.Theme.Styling.ComboBoxInputStyle | T:Avalonia.Controls.TextBox@12.2.1 |  |  |  |  |  | `6.2.0` |
| `placeholder` | semantic-placeholder | T:AtomUI.Theme.Styling.ComboBoxPlaceholderStyle | T:Avalonia.Controls.TextBlock@12.2.1 |  |  |  |  |  | `6.2.0` |
| `popup.empty` | semantic-popup-empty | T:AtomUI.Theme.Styling.ComboBoxPopupEmptyStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ |  |  | `6.2.0` |
| `popup.list` | semantic-popup-list | T:AtomUI.Theme.Styling.ComboBoxPopupListStyle | T:Avalonia.Controls.ScrollViewer@12.2.1 |  |  | ✓ |  |  | `6.2.0` |
| `popup.listItem` | semantic-popup-list-item | T:AtomUI.Theme.Styling.ComboBoxPopupListItemStyle | T:AtomUI.Desktop.Controls.ComboBoxItem | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.ComboBoxPopupRootStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ |  |  | `6.2.0` |
| `prefix` | semantic-prefix | T:AtomUI.Theme.Styling.ComboBoxPrefixStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `suffix` | semantic-suffix | T:AtomUI.Theme.Styling.ComboBoxSuffixStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  |  |  |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
