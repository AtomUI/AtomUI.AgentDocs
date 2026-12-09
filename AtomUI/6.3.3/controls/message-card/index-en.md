# MessageCard

> One message of a WindowMessageManager: a status icon and a text that enter, stack and close with a motion.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `BoxShadow` | `BoxShadows` |  | Gets or sets the shadow painted on the card frame. |  |
| `EnterMotion` | `AbstractMotion?` |  | The entry motion. An explicit null disables this direction. |  |
| `Icon` | `PathIcon?` |  | The icon shown at the left of the message text. While the value is null, the card shows the status icon that MessageType selects. That icon is written at Template, so a value set on the card wins, and setting the property to null returns to the built-in icon. |  |
| `IsClosed` | `bool` |  | Tells that the card is closed and hidden. The card sets it when its close motion has finished, or at once when IsMotionEnabled is false. When it becomes true, MessageClosed is raised. |  |
| `IsClosing` | `bool` |  | Tells that the card is closing. Close sets it and nothing resets it: it turns true when the close starts and stays so after the card is closed. |  |
| `IsMotionEnabled` | `bool` |  | Controls whether the card plays an entry motion when it appears and a close motion when it closes; both use Position and OpenCloseMotionDuration. With false the card is shown and closed at once. The theme takes the value from the EnableMotion design Token, and WindowMessageManager relays its own value to every card it shows. |  |
| `LeaveMotion` | `AbstractMotion?` |  | The exit motion. An explicit null disables this direction. |  |
| `Message` | `string` |  | The text shown in the body of the card. |  |
| `MessageType` | `MessageType` |  | The kind of message. It selects the status icon that the card shows while Icon is null, and the colors of the card. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `MessageClosed` | `RoutedEventArgs` | No | Raised after IsClosed became true, that is, when the close has completed. WindowMessageManager handles it by removing the card and then running the close callback of the message. The event bubbles up. |

### Methods

| Signature | Summary |
| --- | --- |
| `void Close()` | Starts closing the card. With IsMotionEnabled the close motion plays, otherwise the card is closed at once; either way MessageClosed is raised once the close has completed. The call returns before that, and further calls have no effect. |

### Inherited members

- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `TemplatedControl 12.2.1`: `Background`, `BackgroundSizing`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `FontFamily`, `FontFeatures`, `FontSize`, `FontStretch`, `FontStyle`, `FontVariations`, `FontWeight`, `Foreground`, `IsTemplateFocusTarget`, `LetterSpacing`, `Padding`, `Template`, `TemplateApplied`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

### MessageType

| Member | Value | Summary |
| --- | --- | --- |
| `Information` | 0 | A neutral message. The card shows a filled info-circle icon. |
| `Success` | 1 | A message about a successful action. The card shows a filled check-circle icon. |
| `Warning` | 2 | A message about a risk. The card shows a filled exclamation-circle icon. |
| `Error` | 3 | A message about a failure. The card shows a filled close-circle icon. |
| `Loading` | 4 | A message about an action that is still running. The card shows a spinning loading icon. |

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

- `:disabled` 
- `:error` The pseudo-class that a MessageCard carries while its MessageType is Error.
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:information` The pseudo-class that a MessageCard carries while its MessageType is Information.
- `:loading` The pseudo-class that a MessageCard carries while its MessageType is Loading.
- `:pointerover` 
- `:success` The pseudo-class that a MessageCard carries while its MessageType is Success.
- `:warning` The pseudo-class that a MessageCard carries while its MessageType is Warning.

### Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `icon` | semantic-icon | T:AtomUI.Theme.Styling.MessageCardIconStyle | T:AtomUI.Controls.IconPresenter@6.3.3 |  |  |  |  |  | `6.2.0` |
| `title` | semantic-title | T:AtomUI.Theme.Styling.MessageCardTitleStyle | T:Avalonia.Controls.SelectableTextBlock@12.2.1 |  |  |  |  |  | `6.2.0` |
| `wrapper` | semantic-wrapper | T:AtomUI.Theme.Styling.MessageCardWrapperStyle | T:Avalonia.Controls.DockPanel@12.2.1 |  |  |  |  |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
