# RangeDatePicker

> Two-part input for choosing a range of dates, or of dates with a time, in a calendar popup. Each endpoint is shown in its own input box and can also be typed. The endpoints of a range committed from the popup are ordered by date before they are written to RangeStartSelectedDate and RangeEndSelectedDate.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `ClockIdentifier` | `ClockIdentifierType` | ClockIdentifierType.HourClock24 | Gets or sets whether the time uses a 12-hour or a 24-hour clock. It selects the default time format and the AM/PM designators, so it has an effect only when the input text shows a time. |  |
| `Format` | `string?` |  | Gets or sets the .NET date and time format string used to show both endpoints in the input boxes and to parse typed text, which must match the displayed format in full. null selects a built-in format for the PickerMode. In Date mode it is yyyy-MM-dd, plus the time when IsShowTime is true. A string that is not null is used as is. |  |
| `IsNeedConfirm` | `bool` |  | Gets or sets whether endpoints picked in the panel become the value only after the user presses the confirm button. The popup shows that button also when IsShowTime is true in Date mode, and the endpoints then need confirmation regardless of this property. Each endpoint is written as soon as it is confirmed, and a typed endpoint that is not confirmed is discarded when the popup closes. Without the confirm button, a picked endpoint is committed at once, and a typed endpoint that was accepted is kept when the popup closes unless the edit is canceled. |  |
| `IsShowNow` | `bool` | true | Gets or sets whether the popup shows the Today button, or the Now button when the time selection is visible. The button appears only in Date mode. |  |
| `IsShowTime` | `bool` | false | Gets or sets whether the user also selects a time for each endpoint. The time selection is shown only in Date mode, and the default input format then includes the time. |  |
| `MaxDate` | `DateTime?` |  | Gets or sets the latest selectable date for both endpoints; the boundary date itself can be selected. The bound is normalized to the unit of the PickerMode. null leaves the range open on this side, and an earlier MinDate narrows the selectable range to that date. |  |
| `MinDate` | `DateTime?` |  | Gets or sets the earliest selectable date for both endpoints; the boundary date itself can be selected. The bound is normalized to the unit of the PickerMode. null leaves the range open on this side, and a value later than MaxDate narrows the selectable range to this single date. |  |
| `PickerDisplayDate` | `DateTime?` |  | Gets or sets the date the calendar panel is positioned on when the popup opens. |  |
| `PickerMode` | `DatePickerMode` |  | Gets or sets the unit of the selectable value: a day, a week, a month, a quarter or a year. The mode selects the panel layout and, when Format is null, the format of the input text. |  |
| `RangeEndDefaultDate` | `DateTime?` |  | Gets or sets the date and time that Reset restores for the end of the range. It is also assigned to RangeEndSelectedDate when the control attaches to the logical tree and no end is selected. Clear does not apply it. |  |
| `RangeEndSelectedDate` | `DateTime?` |  | Gets or sets the end of the selected range, or null while no end is chosen. The second input box shows it formatted for display. Bindings to it are two-way by default. |  |
| `RangeStartDefaultDate` | `DateTime?` |  | Gets or sets the date and time that Reset restores for the start of the range. It is also assigned to RangeStartSelectedDate when the control attaches to the logical tree and no start is selected. Clear does not apply it. |  |
| `RangeStartSelectedDate` | `DateTime?` |  | Gets or sets the start of the selected range, or null while no start is chosen. The first input box shows it formatted for display. Bindings to it are two-way by default. |  |

### Methods

| Signature | Summary |
| --- | --- |
| `void Reset()` | Assigns RangeStartDefaultDate and RangeEndDefaultDate to the two endpoints. A default of null clears its endpoint. |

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

### DatePickerMode

| Member | Value | Summary |
| --- | --- | --- |
| `Date` | 0 | Selects a day. This is the only mode in which the time selection and the Now and Today buttons appear. |
| `Week` | 1 | Selects a week. |
| `Month` | 2 | Selects a month. |
| `Quarter` | 3 | Selects a quarter of a year. |
| `Year` | 4 | Selects a year. |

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
| `clear` | semantic-clear | T:AtomUI.Theme.Styling.RangeDatePickerClearStyle | T:AtomUI.Desktop.Controls.IconButton |  |  |  |  |  | `6.2.0` |
| `input` | semantic-input | T:AtomUI.Theme.Styling.RangeDatePickerInputStyle | T:AtomUI.Desktop.Controls.TextBox |  |  |  |  |  | `6.2.0` |
| `popup.body` | semantic-body | T:AtomUI.Theme.Styling.RangeDatePickerPopupBodyStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.cell` | semantic-cell | T:AtomUI.Theme.Styling.RangeDatePickerPopupCellStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.container` | semantic-popup-container | T:AtomUI.Theme.Styling.RangeDatePickerPopupContainerStyle | T:Avalonia.Controls.DockPanel@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.content` | semantic-content | T:AtomUI.Theme.Styling.RangeDatePickerPopupContentStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.footer` | semantic-popup-footer | T:AtomUI.Theme.Styling.RangeDatePickerPopupFooterStyle | T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.header` | semantic-header | T:AtomUI.Theme.Styling.RangeDatePickerPopupHeaderStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.RangeDatePickerPopupRootStyle | T:AtomUI.Desktop.Controls.ArrowDecoratedBox |  |  | ✓ |  |  | `6.2.0` |
| `prefix` | semantic-prefix | T:AtomUI.Theme.Styling.RangeDatePickerPrefixStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `secondaryInput` | semantic-secondary-input | T:AtomUI.Theme.Styling.RangeDatePickerSecondaryInputStyle | T:AtomUI.Desktop.Controls.TextBox |  |  |  |  |  | `6.2.0` |
| `suffix` | semantic-suffix | T:AtomUI.Theme.Styling.RangeDatePickerSuffixStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  |  |  |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
