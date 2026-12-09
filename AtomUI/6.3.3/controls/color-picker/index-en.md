# ColorPicker

> Color picker that edits a single color. The popup hosts a ColorPickerView, and the picker itself shows the color in its color indicator and, when IsTextVisible is true, as formatted text. While IsNeedConfirm is true (confirm mode below), the popup edits a draft, and only CommitConfirmationDraft writes that draft to Value.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls.ColorPicker`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)
- Name conflicts: `T:Avalonia.Controls.ColorPicker`

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `ColorTextFormatter` | `Func<Color, ColorFormat, string>?` |  | Identifies the ColorTextFormatter attached property, which holds a formatter that replaces the built-in color text. Any control can carry the value, it is not inherited, and the picker reads it only from itself. null selects the text built from the picker's color format; a formatter receives the selected color and the format and returns the text. |  |
| `DefaultValue` | `Color?` |  | Color that stands in for Value while that is null. It becomes Value when the control is loaded, so a Value that is already set is not replaced. Outside confirm mode the popup starts from it when Value is null, and from white when both are null. |  |
| `Value` | `Color?` |  | The selected color, or null for no color, which shows the empty-color indicator and the empty text. Binds two-way by default. Outside confirm mode the popup writes to it as ValueSyncStrategy decides, and its clear button empties it at once; in confirm mode only a committed draft is written. |  |
| `ValueSyncStrategy` | `ColorPickerValueSyncMode` | ColorPickerValueSyncMode.Immediate | Decides when a change made in the popup becomes Value outside confirm mode: at once with Immediate, the default, or once when the popup closes with OnCompleted. In confirm mode the committed draft decides instead. The popup's clear button empties Value at once, whatever the strategy. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `ValueChanged` | `ColorChangedEventArgs` | No | Raised after Value changes, whatever the source: the popup, a binding, a form item or the clear action. The arguments carry the previous and the new color. |
| `ValueSelected` | `ColorSelectedEventArgs` | No | Raised with the chosen color once it is committed: when the popup closes outside confirm mode and a confirmation operation, and when a confirmation draft is committed. It is not raised while Value is null. |

### Methods

| Signature | Summary |
| --- | --- |
| `Func<Color, ColorFormat, string>? GetColorTextFormatter(ColorPicker colorPicker)` | Returns the formatter that replaces the built-in color text, or null when the built-in text is used. |
| `void SetColorTextFormatter(ColorPicker colorPicker, Func<Color, ColorFormat, string> formatter)` | Sets the formatter that replaces the built-in color text. The text is regenerated at once through GenerateValueText, which does nothing while the text is hidden. |

### Inherited members

- Inherited from `AbstractColorPicker`: `CloseMotion`, `EmptyColorText`, `Format`, `IsAlphaEnabled`, `IsArrowVisible`, `IsClearEnabled`, `IsFormatEnabled`, `IsMotionEnabled`, `IsNeedConfirm`, `IsPaletteGroupEnabled`, `IsPointAtCenter`, `IsPopupPinnedOpen`, `IsTextVisible`, `MarginToAnchor`, `MouseEnterDelay`, `MouseLeaveDelay`, `OpenMotion`, `PaletteGroup`, `Placement`, `PlacementAnchor`, `PlacementGravity`, `ShouldUseOverlayPopup`, `SizeType`, `Status`, `StyleVariant`, `TriggerType`, `ClosePicker`, `FormatColor`
- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Button 12.2.1`: `ClickMode`, `Command`, `CommandParameter`, `Flyout`, `HotKey`, `IsCancel`, `IsDefault`, `IsPressed`, `Click`
- Inherited from `ContentControl 12.2.1`: `Content`, `ContentTemplate`, `HorizontalContentAlignment`, `VerticalContentAlignment`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `TemplatedControl 12.2.1`: `Background`, `BackgroundSizing`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `FontFamily`, `FontFeatures`, `FontSize`, `FontStretch`, `FontStyle`, `FontVariations`, `FontWeight`, `Foreground`, `IsTemplateFocusTarget`, `LetterSpacing`, `Padding`, `Template`, `TemplateApplied`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

### FlyoutTriggerType

| Member | Value | Summary |
| --- | --- | --- |
| `Hover` | 0 | Opens the flyout after the pointer has rested on the anchor for the enter delay of the control, and closes it after the pointer has left the anchor and the flyout for its leave delay. |
| `Click` | 1 | A button toggles the flyout on its Click event. Other anchors toggle it on pointer press or when the focused anchor receives Enter or Space. A click outside the flyout closes it. |
| `Focus` | 2 | Opens the flyout when the anchor receives focus or is pressed while the flyout is closed, and closes it when focus leaves the anchor and the flyout. A pointer press outside the flyout closes it at once. |

### ColorFormat

| Member | Value | Summary |
| --- | --- | --- |
| `Hex` | 0 | A hexadecimal string. The format selector of the color input lists it as HEX. |
| `Hsva` | 1 | Hue, saturation, value and alpha components. The format selector of the color input lists it as HSV. |
| `Rgba` | 2 | Red, green, blue and alpha components. The format selector of the color input lists it as RGB. |

### ColorPickerValueSyncMode

| Member | Value | Summary |
| --- | --- | --- |
| `Immediate` | 0 | A change made in the popup is written to the value at once. This is the default. |
| `OnCompleted` | 1 | A change made in the popup is written to the value once, when the popup closes. |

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

### PopupAnchor

| Member | Value | Summary |
| --- | --- | --- |
| `None` | 0 | The center of the anchor rectangle. |
| `Top` | 1 | The top edge of the anchor rectangle. |
| `Bottom` | 2 | The bottom edge of the anchor rectangle. |
| `Left` | 4 | The left edge of the anchor rectangle. |
| `Right` | 8 | The right edge of the anchor rectangle. |
| `TopLeft` | 5 | The top-left corner of the anchor rectangle. |
| `TopRight` | 9 | The top-right corner of the anchor rectangle. |
| `BottomLeft` | 6 | The bottom-left corner of the anchor rectangle. |
| `BottomRight` | 10 | The bottom-right corner of the anchor rectangle. |
| `VerticalMask` | 3 | A mask for the vertical component flags. |
| `HorizontalMask` | 12 | A mask for the horizontal component flags. |
| `AllMask` | 15 | A mask for all flags. |

### PopupGravity

| Member | Value | Summary |
| --- | --- | --- |
| `None` | 0 | The popup will be centered over the anchor edge. |
| `Top` | 1 | The popup will be positioned above the anchor edge |
| `Bottom` | 2 | The popup will be positioned below the anchor edge |
| `Left` | 4 | The popup will be positioned to the left of the anchor edge |
| `Right` | 8 | The popup will be positioned to the right of the anchor edge |
| `TopLeft` | 5 | The popup will be positioned to the top-left of the anchor edge |
| `TopRight` | 9 | The popup will be positioned to the top-right of the anchor edge |
| `BottomLeft` | 6 | The popup will be positioned to the bottom-left of the anchor edge |
| `BottomRight` | 10 | The popup will be positioned to the bottom-right of the anchor edge |

### FlyoutTriggerType

| Member | Value | Summary |
| --- | --- | --- |
| `Hover` | 0 | Opens the flyout after the pointer has rested on the anchor for the enter delay of the control, and closes it after the pointer has left the anchor and the flyout for its leave delay. |
| `Click` | 1 | A button toggles the flyout on its Click event. Other anchors toggle it on pointer press or when the focused anchor receives Enter or Space. A click outside the flyout closes it. |
| `Focus` | 2 | Opens the flyout when the anchor receives focus or is pressed while the flyout is closed, and closes it when focus leaves the anchor and the flyout. A pointer press outside the flyout closes it at once. |

## Theming and Styling

### Pseudo-classes

- `:disabled` 
- `:empty` 
- `:flyout-open` 
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:pointerover` 
- `:pressed` 

### Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `body` | semantic-body | T:AtomUI.Theme.Styling.ColorPickerBodyStyle | T:Avalonia.Controls.Control@12.2.1 |  |  |  |  |  | `6.2.0` |
| `content` | semantic-content | T:AtomUI.Theme.Styling.ColorPickerContentStyle | T:Avalonia.Controls.Border@12.2.1 |  |  |  |  |  | `6.2.0` |
| `description` | semantic-description | T:AtomUI.Theme.Styling.ColorPickerDescriptionStyle | T:Avalonia.Controls.TextBlock@12.2.1 |  |  |  |  |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.ColorPickerPopupRootStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ |  |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
