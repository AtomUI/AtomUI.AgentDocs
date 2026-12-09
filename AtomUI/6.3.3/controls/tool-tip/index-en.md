# ToolTip

> A tool tip: a content control with an arrow, shown by a popup next to its host. A host sets its tooltip through the attached properties of this class, and the tooltip service or the app opens it through IsOpenProperty. Plain tip content gets a tooltip created for it; a ToolTip instance set as the tip is used as it is and also supplies the popup with the mask and arrow geometry that the shadow follows.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)
- Name conflicts: `T:Avalonia.Controls.ToolTip`

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `BetweenShowDelay` | `int` | 100 | Identifies the BetweenShowDelay attached property: the time window in milliseconds after a tooltip closes within which the tooltip of the next host opens without waiting for ShowDelayProperty. A negative value disables the window. |  |
| `CloseMotion` | `AbstractMotion?` |  | The motion the popup plays when the tooltip closes. The ControlTheme supplies the default, and the value is relayed to the popup that shows this control. |  |
| `Color` | `Color?` |  | Identifies the Color attached property: the custom background color of the tooltip. A preset set through PresetColorProperty takes precedence. The value is read from the host, or from the ToolTip instance used as the tip when that sets it. |  |
| `HorizontalOffset` | `double` |  | Identifies the HorizontalOffset attached property: the horizontal offset of the tooltip popup from its placed position, in device-independent pixels. The value is read from the host, or from the ToolTip instance used as the tip when that sets it. |  |
| `IsArrowVisible` | `bool` | true | Identifies the IsArrowVisible attached property: whether the tooltip draws the arrow that points at the host; true is the default. The value has no effect for Center and Pointer, which have no arrow. The value is read from the host, or from the ToolTip instance used as the tip when that sets it. |  |
| `IsCustomShowAndHide` | `bool` |  | Identifies the IsCustomShowAndHide attached property: when true, the tooltip service neither shows nor hides the tooltip of the host. The app opens and closes it through IsOpenProperty. |  |
| `IsMotionEnabled` | `bool` |  | Whether the tooltip plays its OpenMotion and CloseMotion; false disables both. The ControlTheme binds the value to the EnableMotion Token. |  |
| `IsOpen` | `bool` |  | Identifies the IsOpen attached property: the requested open state of the tooltip of the host. true opens the tooltip once the host has a tip and is attached to the visual tree; false closes it. The tooltip service writes the value as the pointer moves, and it is written back to false when the popup closes for a reason other than the host being detached. A false value is ignored while the popup is pinned open by framework code. |  |
| `IsPointAtCenter` | `bool` |  | Identifies the IsPointAtCenter attached property: when true, the tooltip points at the center of the host instead of its edge. The value is read from the host, or from the ToolTip instance used as the tip when that sets it. |  |
| `IsUseOverlayHost` | `bool` |  | Identifies the IsUseOverlayHost attached property: when true, the tooltip is shown in the overlay layer of the host's window instead of a popup of its own. Only the host's value is used, and it is relayed to the popup each time the tooltip opens. |  |
| `MarginToAnchor` | `double` | 4 | Identifies the MarginToAnchor attached property: the gap between the tooltip and its host, in device-independent pixels. An explicit value on the ToolTip instance used as the tip wins over the host's value; when neither sets it, the theme's MarginToAnchor Token applies. |  |
| `OpenMotion` | `AbstractMotion?` |  | The motion the popup plays when the tooltip opens. The ControlTheme supplies the default, and the value is relayed to the popup that shows this control. |  |
| `Placement` | `PlacementMode` | PlacementMode.Top | Identifies the Placement attached property: where the tooltip popup is placed relative to the host; the default is Top. Center and Pointer cannot show an arrow. The value is read from the host, or from the ToolTip instance used as the tip when that sets it. |  |
| `PresetColor` | `PresetColorType?` |  | Identifies the PresetColor attached property: the preset color of the tooltip background, resolved from the theme's palette. It takes precedence over ColorProperty. The value is read from the host, or from the ToolTip instance used as the tip when that sets it. |  |
| `ServiceEnabled` | `bool` | true | Identifies the ServiceEnabled attached property: when false, the tooltip service does not show tooltips for the element. The value is inherited, so setting it on a container disables the tooltips of the descendants that do not set their own. |  |
| `ShowDelay` | `int` | 400 | Identifies the ShowDelay attached property: the time in milliseconds that the pointer rests on the host before the tooltip service opens its tooltip; 0 opens it at once. |  |
| `ShowOnDisabled` | `bool` | false | Identifies the ShowOnDisabled attached property: when true, a disabled element still gets its tooltip from the tooltip service. The value is inherited, so it can be set on a container for all of its descendants. |  |
| `TextTrimming` | `TextTrimming` | TextTrimming.None | Identifies the TextTrimming attached property: how the tooltip text is trimmed when it does not fit. The value is read from the host, or from the ToolTip instance used as the tip when that sets it. |  |
| `TextWrapping` | `TextWrapping` | TextWrapping.Wrap | Identifies the TextWrapping attached property: how the tooltip text wraps inside its content area. The value is read from the host, or from the ToolTip instance used as the tip when that sets it. |  |
| `Tip` | `object?` |  | Identifies the Tip attached property: the tool tip of the host element. The value is plain content, shown by a tooltip that is created for it, or a ToolTip instance, which is shown as it is. The tooltip cannot open while the value is null. |  |
| `TipHostWidth` | `double` | double.NaN | Identifies the TipHostWidth attached property: the width of the tooltip's content area, in device-independent pixels. NaN lets the content choose its width. The value is applied to the content presenter when the tooltip opens; the Slider sets it on its thumbs. |  |
| `ToolTipShadows` | `BoxShadows` |  | The shadow of the tooltip popup. The popup is a runtime-created cross-root node outside this control's ControlTheme, so the theme writes the token here and the code relays it to the popup (a ControlTheme setter cannot reach the popup's tree). A cleared value leaves the popup without a shadow. |  |
| `VerticalOffset` | `double` |  | Identifies the VerticalOffset attached property: the vertical offset of the tooltip popup from its placed position, in device-independent pixels. The value is read from the host, or from the ToolTip instance used as the tip when that sets it. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `ToolTipOpening` | `CancelRoutedEventArgs` | No | Raised on the host element before its tooltip opens, after the tip and the attachment of the host were checked and before the tooltip instance is created or shown. Cancelling the event keeps the tooltip closed and sets the host's IsOpenProperty back to false. |

### Methods

| Signature | Summary |
| --- | --- |
| `void AddToolTipClosingHandler(Control element, EventHandler<RoutedEventArgs> handler)` | Adds a handler for ToolTipClosingEvent. The event is raised on the host element only, so element must be the host. |
| `void AddToolTipOpeningHandler(Control element, EventHandler<CancelRoutedEventArgs> handler)` | Adds a handler for ToolTipOpeningEvent. The event is raised on the host element only, so element must be the host. |
| `int GetBetweenShowDelay(Control element)` | Reads BetweenShowDelayProperty from element. |
| `Color? GetColor(Control element)` | Reads ColorProperty from element. |
| `double GetHorizontalOffset(Control element)` | Reads HorizontalOffsetProperty from element. |
| `bool GetIsArrowVisible(Control element)` | Reads IsArrowVisibleProperty from element. |
| `bool GetIsCustomShowAndHide(Control element)` | Reads IsCustomShowAndHideProperty from element. |
| `bool GetIsOpen(Control element)` | Reads IsOpenProperty from element. |
| `bool GetIsPointAtCenter(Control element)` | Reads IsPointAtCenterProperty from element. |
| `bool GetIsUseOverlayHost(Control element)` | Reads IsUseOverlayHostProperty from element. |
| `double GetMarginToAnchor(Control element)` | Reads MarginToAnchorProperty from element. |
| `PlacementMode GetPlacement(Control element)` | Reads PlacementProperty from element. |
| `PresetColorType? GetPresetColor(Control element)` | Reads PresetColorProperty from element. |
| `bool GetServiceEnabled(Control element)` | Reads ServiceEnabledProperty from element. |
| `int GetShowDelay(Control element)` | Reads ShowDelayProperty from element. |
| `bool GetShowOnDisabled(Control element)` | Reads ShowOnDisabledProperty from element. |
| `TextTrimming GetTextTrimming(Control element)` | Reads TextTrimmingProperty from element. |
| `TextWrapping GetTextWrapping(Control element)` | Reads TextWrappingProperty from element. |
| `object? GetTip(Control element)` | Reads TipProperty from element. |
| `double GetTipHostWidth(Control element)` | Reads TipHostWidthProperty from element. |
| `double GetVerticalOffset(Control element)` | Reads VerticalOffsetProperty from element. |
| `void RemoveToolTipClosingHandler(Control element, EventHandler<RoutedEventArgs> handler)` | Removes a ToolTipClosingEvent handler that AddToolTipClosingHandler added. |
| `void RemoveToolTipOpeningHandler(Control element, EventHandler<CancelRoutedEventArgs> handler)` | Removes a ToolTipOpeningEvent handler that AddToolTipOpeningHandler added. |
| `void SetBetweenShowDelay(Control element, int value)` | Writes BetweenShowDelayProperty on element. |
| `void SetColor(Control element, Color? color)` | Writes ColorProperty on element. |
| `void SetHorizontalOffset(Control element, double value)` | Writes HorizontalOffsetProperty on element. |
| `void SetIsArrowVisible(Control element, bool flag)` | Writes IsArrowVisibleProperty on element. |
| `void SetIsCustomShowAndHide(Control element, bool flag)` | Writes IsCustomShowAndHideProperty on element. |
| `void SetIsOpen(Control element, bool value)` | Writes IsOpenProperty on element. true opens the tooltip of the host, false closes it; the tooltip service writes this value as the pointer moves. |
| `void SetIsPointAtCenter(Control element, bool flag)` | Writes IsPointAtCenterProperty on element. |
| `void SetIsUseOverlayHost(Control element, bool value)` | Writes IsUseOverlayHostProperty on element. |
| `void SetMarginToAnchor(Control element, double margin)` | Writes MarginToAnchorProperty on element. |
| `void SetPlacement(Control element, PlacementMode value)` | Writes PlacementProperty on element. |
| `void SetPresetColor(Control element, PresetColorType color)` | Writes PresetColorProperty on element. |
| `void SetServiceEnabled(Control element, bool value)` | Writes ServiceEnabledProperty on element. |
| `void SetShowDelay(Control element, int value)` | Writes ShowDelayProperty on element. |
| `void SetShowOnDisabled(Control element, bool value)` | Writes ShowOnDisabledProperty on element. |
| `void SetTextTrimming(Control element, TextTrimming value)` | Writes TextTrimmingProperty on element. |
| `void SetTextWrapping(Control element, TextWrapping value)` | Writes TextWrappingProperty on element. |
| `void SetTip(Control element, object? value)` | Writes TipProperty on element. Setting a tip while the tooltip of the element is open replaces what is shown; clearing it closes the tooltip. |
| `void SetTipHostWidth(Control element, double value)` | Writes TipHostWidthProperty on element. |
| `void SetVerticalOffset(Control element, double value)` | Writes VerticalOffsetProperty on element. |

### Inherited members

- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `ContentControl 12.2.1`: `Content`, `ContentTemplate`, `HorizontalContentAlignment`, `VerticalContentAlignment`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `TemplatedControl 12.2.1`: `Background`, `BackgroundSizing`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `FontFamily`, `FontFeatures`, `FontSize`, `FontStretch`, `FontStyle`, `FontVariations`, `FontWeight`, `Foreground`, `IsTemplateFocusTarget`, `LetterSpacing`, `Padding`, `Template`, `TemplateApplied`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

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

### TextWrapping

| Member | Value | Summary |
| --- | --- | --- |
| `NoWrap` | 0 | Text should not wrap. |
| `Wrap` | 1 | Text can wrap. |
| `WrapWithOverflow` | 2 | Line-breaking occurs if the line overflows the available block width. However, a line may overflow the block width if the line breaking algorithm cannot determine a break opportunity, as in the case of a very long word. |

### PresetColorType

| Member | Value | Summary |
| --- | --- | --- |
| `Red` | 0 | The red preset. |
| `Volcano` | 1 | The volcano preset. |
| `Orange` | 2 | The orange preset. |
| `Gold` | 3 | The gold preset. |
| `Yellow` | 4 | The yellow preset. |
| `Lime` | 5 | The lime preset. |
| `Green` | 6 | The green preset. |
| `Cyan` | 7 | The cyan preset. |
| `Blue` | 8 | The blue preset. |
| `GeekBlue` | 9 | The geek blue preset. |
| `Purple` | 10 | The purple preset. |
| `Pink` | 11 | The pink preset. It has the same color as Magenta but is a different type. |
| `Magenta` | 12 | The magenta preset. It has the same color as Pink but is a different type. |
| `Grey` | 13 | The gray preset. |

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
- `:empty` 
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:open` 
- `:pointerover` 

### Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `arrow` | semantic-arrow | T:AtomUI.Theme.Styling.ToolTipArrowStyle | T:AtomUI.Controls.ArrowIndicator@6.3.3 | optional |  |  |  |  | `6.2.0` |
| `container` | semantic-container | T:AtomUI.Theme.Styling.ToolTipContainerStyle | T:Avalonia.Controls.Border@12.2.1 |  |  |  |  |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
