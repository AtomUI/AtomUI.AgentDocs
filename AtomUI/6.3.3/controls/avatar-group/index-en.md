# AvatarGroup

> Lays out the avatars in Children in one row, each one overlapping the previous one. When MaxDisplayCount hides avatars, a "+N" avatar at the end opens them in a flyout. The size, shape and motion settings of the group are passed down to every avatar in it.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `Children` | `Controls` |  | The avatars to lay out, from left to right. Only items of type Avatar are sized and styled by the group. Do not clear the collection: a reset action makes the group throw a NotSupportedException. |  |
| `FoldAvatarFlyoutTriggerType` | `FlyoutTriggerType` | FlyoutTriggerType.Hover | Interaction that opens the flyout of folded avatars; Hover by default. With Click the "+N" avatar shows a hand cursor, otherwise an arrow. |  |
| `FoldInfoAvatarBackground` | `IBrush?` |  | Background of the "+N" avatar that stands in for the avatars hidden by MaxDisplayCount. The default theme sets it from a design token, which applies again when the value is cleared. null leaves the "+N" avatar without a background. |  |
| `FoldInfoAvatarForeground` | `IBrush?` |  | Foreground of the "+N" avatar that stands in for the avatars hidden by MaxDisplayCount. The default theme sets it from a design token, which applies again when the value is cleared. null leaves the "+N" avatar without a foreground. |  |
| `IsMotionEnabled` | `bool` |  | Whether the group and every avatar in it take part in motion. The value is bound to each avatar, so the avatars follow the group rather than their own theme. |  |
| `MaxDisplayCount` | `int?` |  | Maximum number of avatars shown in the row. When the group holds more, the rest move into a flyout and a "+N" avatar closes the row. A value of 0 or less hides every avatar. null, the default, shows all avatars. |  |
| `Shape` | `AvatarShape` |  | Shape of every avatar in the group, including the "+N" avatar: the value is bound to each avatar. The default is a circle. |  |
| `Size` | `double` |  | Width and height, in DIPs, of every avatar in the group, including the "+N" avatar. Each avatar uses them while its size type is Custom. NaN, the default, leaves the size to SizeType. |  |
| `SizeType` | `CustomizableSizeType` |  | Size preset of every avatar in the group, including the "+N" avatar: the value is bound to each avatar, so it must be set on the group and not on an individual avatar. |  |

### Inherited members

- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `TemplatedControl 12.2.1`: `Background`, `BackgroundSizing`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `FontFamily`, `FontFeatures`, `FontSize`, `FontStretch`, `FontStyle`, `FontVariations`, `FontWeight`, `Foreground`, `IsTemplateFocusTarget`, `LetterSpacing`, `Padding`, `Template`, `TemplateApplied`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

### AvatarShape

| Member | Value | Summary |
| --- | --- | --- |
| `Circle` | 0 | Fully round frame; the default shape. |
| `Square` | 1 | Rectangular frame with rounded corners; the corner radius follows the size preset. |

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

### AvatarShape

| Member | Value | Summary |
| --- | --- | --- |
| `Circle` | 0 | Fully round frame; the default shape. |
| `Square` | 1 | Rectangular frame with rounded corners; the corner radius follows the size preset. |

### FlyoutTriggerType

| Member | Value | Summary |
| --- | --- | --- |
| `Hover` | 0 | Opens the flyout after the pointer has rested on the anchor for the enter delay of the control, and closes it after the pointer has left the anchor and the flyout for its leave delay. |
| `Click` | 1 | A button toggles the flyout on its Click event. Other anchors toggle it on pointer press or when the focused anchor receives Enter or Space. A click outside the flyout closes it. |
| `Focus` | 2 | Opens the flyout when the anchor receives focus or is pressed while the flyout is closed, and closes it when focus leaves the anchor and the flyout. A pointer press outside the flyout closes it at once. |

## Theming and Styling

### Pseudo-classes

- `:disabled` 
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:pointerover`
