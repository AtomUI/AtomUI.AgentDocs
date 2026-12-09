# WindowNotificationManager

> Shows notifications as cards at one edge of a window and closes each of them after its expiration. A manager created with a TopLevel installs itself into the feedback layer of that window; one created without a host renders inline wherever the caller places it.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `IsMotionEnabled` | `bool` |  | Controls whether the cards animate. The value is relayed to the item presenter and to every card shown, which use it for their motion. The theme takes the value from the EnableMotion design Token. Without a value from a style or the control it is false. |  |
| `IsPauseOnHover` | `bool` | true | Pauses the expiry of a card while the pointer is over it, and of all cards while the pointer is over the collapsed stack. Turning it off resumes every paused card at once. The default is true. |  |
| `IsStackEnabled` | `bool` |  | Lets the cards pile up into a stack while more than StackThreshold of them are open, instead of listing every card. The value is passed to the item presenter. The default is false. |  |
| `MaxItems` | `int` |  | The greatest number of cards that may be open at the same time. When a notification is shown and more cards are open, the oldest ones that are not closing are closed until the number fits. A value of 0 or less removes the limit; the default is 0. |  |
| `Position` | `NotificationPosition` | NotificationPosition.TopRight | The window edge where the cards appear; the card list is aligned to that corner or side. The item presenter and every card shown receive the value, and the card uses it for its entry and close motion. The theme also derives the default Padding of the manager, which becomes the margin of the card list, from the value. The default is TopRight. |  |
| `StackThreshold` | `int` | 3 | The number of open cards that may be listed before they pile up into a stack. The stack is used while more cards than this are open and IsStackEnabled is true. Values below 1 count as 1. The default is 3. |  |

### Methods

| Signature | Summary |
| --- | --- |
| `void DestroyAll()` | Closes every card, the newest first; the OnClose callback of a card runs when its close has completed. Must be called on the UI thread; does nothing after Dispose. |
| `void Dispose()` | Releases the manager. Every card is dropped without a close motion and without running its close callback, the expiry timers stop, and the manager is removed from the host layer. Later calls of Show and DestroyAll do nothing. |
| `void Show(INotification notification, string[]? classes = null)` | Adds a card that shows the values of notification and moves the manager to the top of its host layer. When the expiration of the notification is greater than Zero, the countdown to its automatic close starts; when more cards are open than MaxItems allows, the oldest ones are closed. The values are copied into the card, so changing the notification later has no effect on it. May be called before the manager is attached to a visual tree; the countdown then starts when it is attached. Must be called on the UI thread; does nothing after Dispose. |

### Inherited members

- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `TemplatedControl 12.2.1`: `Background`, `BackgroundSizing`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `FontFamily`, `FontFeatures`, `FontSize`, `FontStretch`, `FontStyle`, `FontVariations`, `FontWeight`, `Foreground`, `IsTemplateFocusTarget`, `LetterSpacing`, `Padding`, `Template`, `TemplateApplied`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

### NotificationPosition

| Member | Value | Summary |
| --- | --- | --- |
| `TopLeft` | 0 | Anchors the stack at the top-left corner of the window. |
| `TopRight` | 1 | Anchors the stack at the top-right corner of the window. This is the default of Position. |
| `BottomLeft` | 2 | Anchors the stack at the bottom-left corner of the window. |
| `BottomRight` | 3 | Anchors the stack at the bottom-right corner of the window. |
| `TopCenter` | 4 | Anchors the stack at the middle of the top edge of the window. |
| `BottomCenter` | 5 | Anchors the stack at the middle of the bottom edge of the window. |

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

## Theming and Styling

### Pseudo-classes

- `:bottomcenter` Set while the stack is anchored at the middle of the bottom edge of the window.
- `:bottomleft` Set while the stack is anchored at the bottom-left corner of the window.
- `:bottomright` Set while the stack is anchored at the bottom-right corner of the window.
- `:disabled` 
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:pointerover` 
- `:topcenter` Set while the stack is anchored at the middle of the top edge of the window.
- `:topleft` Set while the stack is anchored at the top-left corner of the window.
- `:topright` Set while the stack is anchored at the top-right corner of the window.

### Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `listContent` | semantic-list-content | T:AtomUI.Theme.Styling.WindowNotificationManagerListContentStyle | T:Avalonia.Controls.ItemsControl@12.2.1 |  |  |  |  |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
