# SplitButton

> A button whose primary part acts as a regular button and whose secondary part opens a Flyout anchored at it. The primary part shows Content and Icon, the secondary part shows OpenIndicator.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)
- Name conflicts: `T:Avalonia.Controls.SplitButton`

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `CloseMotion` | `AbstractMotion?` |  | The motion the flyout plays when it closes. The value is relayed to the flyout; without a local value the theme supplies PopupMotionDefaults.DropdownClose. It is skipped while IsMotionEnabled is false. |  |
| `Command` | `ICommand?` |  | The command that runs when the primary part is activated and the Click event was not marked handled. It runs only while it can execute with CommandParameter, and while it cannot the control is effectively disabled. |  |
| `CommandParameter` | `object?` |  | Gets or sets a parameter to be passed to the Command. |  |
| `EffectiveButtonType` | `ButtonType` |  | Effective ButtonType forwarded to the child action buttons in the split button template. |  |
| `Flyout` | `Flyout?` |  | The flyout that opens at the secondary part when the input chosen by TriggerType occurs. Its motion, placement and arrow are relayed from the properties of this control. |  |
| `GutterToFlyout` | `double` |  | The gap between the control and its flyout, in DIPs. The theme takes the value from the GutterToFlyout token and the value is relayed to the flyout as its margin to the anchor. |  |
| `HotKey` | `KeyGesture?` |  | Gets or sets an KeyGesture associated with this control |  |
| `Icon` | `PathIcon?` |  | The icon of the primary part, forwarded to its button. null shows no icon. |  |
| `IsArrowVisible` | `bool` | false | Whether the flyout draws an arrow that points at the secondary part. The value is relayed to the flyout, and the arrow is drawn only while Placement, PlacementAnchor and PlacementGravity allow one. The default is false. |  |
| `IsDanger` | `bool` |  | Draws both parts in the danger style of their button type. In the primary form it also switches the seam separator to the danger separator color. |  |
| `IsInteractionEffectEnabled` | `bool` |  | Enables the interaction feedback that both parts play when they are interacted with; it runs only while IsMotionEnabled is true. The value is forwarded to both buttons, and the theme takes it from the EnableInteractionEffect token. |  |
| `IsMotionEnabled` | `bool` |  | Switches the motion of the control on or off: the color transitions and the wave animation of both parts, and the open and close motion of the flyout. The value is forwarded to both buttons and relayed to the flyout. The theme takes it from the EnableMotion token. |  |
| `IsPointAtCenter` | `bool` |  | Moves the flyout so that its arrow points at the center of the secondary part. The value is relayed to the flyout and has an effect only while the arrow is drawn. |  |
| `IsPopupPinnedOpen` | `bool` |  | Gets or sets a value indicating whether the flyout popup stays pinned open. Used by Gallery semantic part previews to keep the cross-visual-root popup materialized. |  |
| `IsPrimaryButtonType` | `bool` |  | Draws both parts as primary buttons joined by a seam separator, instead of two adjacent default buttons. The default is false. |  |
| `MouseEnterDelay` | `int` | 200 | The time in milliseconds the pointer must rest on the secondary part before the flyout opens. It applies to the hover trigger only; 0 opens the flyout at once. The default is 200. |  |
| `MouseLeaveDelay` | `int` | 200 | The time in milliseconds the flyout stays open after the pointer has left both the secondary part and the flyout. It applies to the hover trigger only; 0 closes the flyout at once. The default is 200. |  |
| `OpenIndicator` | `PathIcon?` |  | The icon of the secondary part, forwarded to its button. A value that is still null when the control is initialized is replaced with the default ellipsis icon. |  |
| `OpenMotion` | `AbstractMotion?` |  | The motion the flyout plays when it opens. The value is relayed to the flyout; without a local value the theme supplies PopupMotionDefaults.DropdownOpen. |  |
| `Placement` | `PlacementMode` | PlacementMode.BottomEdgeAlignedRight | Where the flyout is placed relative to the secondary part. The value is relayed to the flyout as its requested placement. The default is BottomEdgeAlignedRight. |  |
| `PlacementAnchor` | `PopupAnchor` |  | The point on the secondary part at which the flyout is placed, refining Placement. The value is relayed to the flyout and also decides whether the arrow can be drawn. |  |
| `PlacementGravity` | `PopupGravity` |  | The direction in which the flyout opens from PlacementAnchor, refining Placement. The value is relayed to the flyout and also decides whether the arrow can be drawn. |  |
| `ShouldUseOverlayPopup` | `bool` | true | Whether the flyout is shown in the overlay layer of the window instead of a native popup window. The value is relayed to the flyout, which also uses the overlay layer on platforms without native popup windows. The default is true. |  |
| `SizeType` | `CustomizableSizeType` |  | The size both parts are drawn at: it is forwarded to the two buttons of the template and selects the corner radius of the control. With Custom, the Height, MinHeight, Width, MinWidth, Padding and FontSize set on this control are applied to both buttons as well. |  |
| `SplitSeparatorBrush` | `IBrush?` |  | Brush of the vertical divider between the primary and secondary action buttons of the split button. |  |
| `TriggerType` | `FlyoutTriggerType` | FlyoutTriggerType.Click | The input that opens and closes the flyout at the secondary part: a click on it, which is the default, the pointer resting on it and leaving it, timed by MouseEnterDelay and MouseLeaveDelay, or its keyboard focus. Alt+Down and F4 open the flyout regardless of this value. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `Click` | `RoutedEventArgs` | No | Occurs when the primary part is activated, by a click or by releasing Space or Enter, while the control is effectively enabled. It is raised before Command runs, and a handler that marks the event handled prevents the command from running. |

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

### ButtonType

| Member | Value | Summary |
| --- | --- | --- |
| `Default` | 0 | Standard button. It is outlined and neutral, or solid and primary while Variant is Solid, and it takes the danger color while IsDanger is set. |
| `Dashed` | 1 | Button with a dashed border, drawn in the Dashed style. |
| `Primary` | 2 | Button in the Solid style with the primary color, which is the danger color while IsDanger is set. |
| `Link` | 3 | Button in the Link style: text without border or background, in the link color of the theme. |
| `Text` | 4 | Button in the Text style: text without border; the background appears only while the button is hovered or pressed. |

### FlyoutTriggerType

| Member | Value | Summary |
| --- | --- | --- |
| `Hover` | 0 | Opens the flyout after the pointer has rested on the anchor for the enter delay of the control, and closes it after the pointer has left the anchor and the flyout for its leave delay. |
| `Click` | 1 | A button toggles the flyout on its Click event. Other anchors toggle it on pointer press or when the focused anchor receives Enter or Space. A click outside the flyout closes it. |
| `Focus` | 2 | Opens the flyout when the anchor receives focus or is pressed while the flyout is closed, and closes it when focus leaves the anchor and the flyout. A pointer press outside the flyout closes it at once. |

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
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:pointerover` 

### Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `item` | semantic-item | T:AtomUI.Theme.Styling.SplitButtonItemStyle | T:AtomUI.Desktop.Controls.MenuItem | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `itemContent` | semantic-item-content | T:AtomUI.Theme.Styling.SplitButtonItemContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `itemIcon` | semantic-item-icon | T:AtomUI.Theme.Styling.SplitButtonItemIconStyle | T:AtomUI.Controls.IconPresenter@6.3.3 |  |  | ✓ | ✓ |  | `6.2.0` |
| `itemTitle` | semantic-item-title | T:AtomUI.Theme.Styling.SplitButtonItemTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.SplitButtonPopupRootStyle | T:AtomUI.Desktop.Controls.ArrowDecoratedBox |  |  | ✓ | ✓ |  | `6.2.0` |
| `primary` | semantic-primary | T:AtomUI.Theme.Styling.SplitButtonPrimaryStyle | T:AtomUI.Desktop.Controls.Button |  |  |  |  |  | `6.2.0` |
| `secondary` | semantic-secondary | T:AtomUI.Theme.Styling.SplitButtonSecondaryStyle | T:AtomUI.Desktop.Controls.Button |  |  |  |  |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
