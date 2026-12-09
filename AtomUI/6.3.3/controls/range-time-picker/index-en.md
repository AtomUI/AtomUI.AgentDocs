# RangeTimePicker

> An input field for a range of times of day. Each of its two text boxes, the start and the end, takes a typed time or picks it in a popup with hour, minute, second and AM/PM columns; the results are RangeStartSelectedTime and RangeEndSelectedTime.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `ClockIdentifier` | `ClockIdentifierType` | ClockIdentifierType.HourClock24 | Gets or sets the hour notation of the popup, of the two input texts and of the parsing of typed text. The default is HourClock24. |  |
| `IsChangeOnScroll` | `bool` |  | Gets or sets whether turning the mouse wheel over a column of the popup changes the time picked for the active endpoint. The default is false, which keeps scrolling from changing it. |  |
| `IsNeedConfirm` | `bool` | true | Gets or sets whether the popup has an OK button that commits the time it shows for the active endpoint. When true, the footer shows that button, and closing the popup or switching to the other endpoint leaves the selected times unchanged. When false, there is no OK button, the Now button is centered, and closing the popup or switching to the other endpoint commits the time the popup shows for the active endpoint; a close that reverts the edit commits nothing. |  |
| `IsShowNow` | `bool` | true | Gets or sets whether the popup footer shows a Now button, which moves the time shown for the active endpoint to the current time with the minutes and seconds rounded down to MinuteIncrement and SecondIncrement. The default is true. |  |
| `MinuteIncrement` | `int` | 1 | Gets or sets the step, in minutes, between the minute options offered in the popup. The Now button also rounds the current minute down to a multiple of it. Valid values are 1 to 59; any other value throws an ArgumentOutOfRangeException. The default is 1. |  |
| `RangeEndDefaultTime` | `TimeSpan?` |  | Gets or sets the time that becomes the selected end time when the picker joins the logical tree with no selected end time, that Reset restores and that the end input shows while no end time is selected. Clear does not apply it. The default is null. |  |
| `RangeEndSelectedTime` | `TimeSpan?` |  | Gets or sets the picked end time of day, or null when the end is not selected. Setting it rewrites the end input with the value formatted for ClockIdentifier and notifies a hosting form of the new value. Clearing it makes the end input show the formatted RangeEndDefaultTime, or nothing when no default is set. While the popup is open, the end input follows the time the popup shows for the end, and the popup writes the end time it confirms here. Binds two-way by default. |  |
| `RangeStartDefaultTime` | `TimeSpan?` |  | Gets or sets the time that becomes the selected start time when the picker joins the logical tree with no selected start time, that Reset restores and that the start input shows while no start time is selected. Clear does not apply it. The default is null. |  |
| `RangeStartSelectedTime` | `TimeSpan?` |  | Gets or sets the picked start time of day, or null when the start is not selected. Setting it rewrites the start input with the value formatted for ClockIdentifier and notifies a hosting form of the new value. Clearing it makes the start input show the formatted RangeStartDefaultTime, or nothing when no default is set. While the popup is open, the start input follows the time the popup shows for the start, and the popup writes the start time it confirms here. Binds two-way by default. |  |
| `SecondIncrement` | `int` | 1 | Gets or sets the step, in seconds, between the second options offered in the popup. The Now button also rounds the current second down to a multiple of it. Valid values are 1 to 59; any other value throws an ArgumentOutOfRangeException. The default is 1. |  |

### Methods

| Signature | Summary |
| --- | --- |
| `void Reset()` | Sets the selected start time and end time to RangeStartDefaultTime and RangeEndDefaultTime, so an endpoint without a default time ends up not selected. |

### Inherited members

- Inherited from `InfoPickerInput`: `CloseMotion`, `ContentLeftAddOn`, `ContentLeftAddOnTemplate`, `ContentRightAddOn`, `ContentRightAddOnTemplate`, `InfoIcon`, `IsArrowVisible`, `IsMotionEnabled`, `IsPickerOpen`, `IsPointAtCenter`, `IsPopupPinnedOpen`, `IsReadOnly`, `LeftAddOn`, `LeftAddOnTemplate`, `MarginToAnchor`, `OpenMotion`, `PickerPlacement`, `PickerPresenter`, `PlaceholderText`, `RightAddOn`, `RightAddOnTemplate`, `SizeType`, `Status`, `StyleVariant`, `Clear`, `ClosePickerFlyout`
- Inherited from `RangeInfoPickerInput`: `SecondaryPlaceholderText`
- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `TemplatedControl 12.2.1`: `Background`, `BackgroundSizing`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `FontFamily`, `FontFeatures`, `FontSize`, `FontStretch`, `FontStyle`, `FontVariations`, `FontWeight`, `Foreground`, `IsTemplateFocusTarget`, `LetterSpacing`, `Padding`, `Template`, `TemplateApplied`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

### ClockIdentifierType

| Member | Value | Summary |
| --- | --- | --- |
| `HourClock12` | 0 | The 12-hour notation, with an AM/PM column in the popup and an AM or PM marker in the text. |
| `HourClock24` | 1 | The 24-hour notation. It is the default of ClockIdentifier. |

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

- `:choosing` Set on the picker input while its picker panel reports that a choice is still in progress.
- `:disabled` 
- `:flyout-open` Set on the picker input while its picker flyout is open.
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:pointerover` 

### Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `clear` | semantic-clear | T:AtomUI.Theme.Styling.RangeTimePickerClearStyle | T:AtomUI.Desktop.Controls.IconButton |  |  |  |  |  | `6.2.0` |
| `input` | semantic-input | T:AtomUI.Theme.Styling.RangeTimePickerInputStyle | T:AtomUI.Desktop.Controls.TextBox |  |  |  |  |  | `6.2.0` |
| `popup.column` | semantic-time-column | T:AtomUI.Theme.Styling.RangeTimePickerPopupColumnStyle | T:Avalonia.Controls.Panel@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.container` | semantic-popup-container | T:AtomUI.Theme.Styling.RangeTimePickerPopupContainerStyle | T:Avalonia.Controls.DockPanel@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.content` | semantic-time-content | T:AtomUI.Theme.Styling.RangeTimePickerPopupContentStyle | T:Avalonia.Controls.Grid@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.footer` | semantic-popup-footer | T:AtomUI.Theme.Styling.RangeTimePickerPopupFooterStyle | T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.item` | semantic-time-item | T:AtomUI.Theme.Styling.RangeTimePickerPopupItemStyle | T:Avalonia.Controls.ListBoxItem@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.RangeTimePickerPopupRootStyle | T:AtomUI.Desktop.Controls.ArrowDecoratedBox |  |  | ✓ |  |  | `6.2.0` |
| `prefix` | semantic-prefix | T:AtomUI.Theme.Styling.RangeTimePickerPrefixStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `secondaryInput` | semantic-secondary-input | T:AtomUI.Theme.Styling.RangeTimePickerSecondaryInputStyle | T:AtomUI.Desktop.Controls.TextBox |  |  |  |  |  | `6.2.0` |
| `suffix` | semantic-suffix | T:AtomUI.Theme.Styling.RangeTimePickerSuffixStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  |  |  |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
