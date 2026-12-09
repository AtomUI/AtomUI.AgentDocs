# NotificationCard

> The card that WindowNotificationManager shows for one notification: a status icon, a title, the description and an optional actions area, with a close button at the top right corner and an optional progress bar at the bottom. A card created without a manager is standalone and gets no hover pause.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `Actions` | `object?` |  | Content of the actions area at the bottom of the card, aligned to the right. The area is visible only while the value is not null. |  |
| `ActionsTemplate` | `IDataTemplate?` |  | The data template used to present Actions. |  |
| `BoxShadow` | `BoxShadows` |  | Shadow of the card surface, painted by the frame of the template. The frame reads the value from the card, so a value set on the card, including one from an owner-scoped semantic style, reaches the frame. The theme supplies the shadow of NotificationType. |  |
| `EnterMotion` | `AbstractMotion?` |  | The entry motion. An explicit null disables this direction. |  |
| `Expiration` | `TimeSpan?` |  | Gets the expiration time of the notification after which it will automatically close. If the value is null then the notification will remain open until the user closes it. |  |
| `Icon` | `PathIcon?` |  | Icon shown in front of the title and description. While the application sets none, the card supplies the filled status icon of NotificationType (none for Default) and replaces it when the type changes. Setting an icon here shows that one; setting null restores the status icon. |  |
| `IsClosed` | `bool` |  | Reports that the card has closed. The card sets it when the close motion has finished, then raises NotificationClosed. The theme uses it to drop the card's margin. |  |
| `IsClosing` | `bool` |  | Reports that the card has started closing. It becomes true when Close is called and stays so; the close motion starts at that moment, and IsClosed is set when it has finished. |  |
| `IsMotionEnabled` | `bool` |  | Controls the motion of the card: the transitions of the theme, the close motion and the stack collapse snapshot. The theme sets it from the EnableMotion token when no value is set on the card. |  |
| `IsShowProgress` | `bool` |  | Shows a progress bar along the bottom edge of the card that runs down while the card is shown. The bar exists only while Expiration is not null: its total is the Expiration value present when the bar is created, and later values are taken as the remaining time. |  |
| `LeaveMotion` | `AbstractMotion?` |  | The exit motion. An explicit null disables this direction. |  |
| `NotificationType` | `NotificationType` | NotificationType.Default | Severity of the notification; Default when not set. It selects the shadow and status icon color of the theme, and the card supplies a matching filled status icon unless the application sets Icon. |  |
| `Title` | `string` |  | The title shown above the description in the content area of the card. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `NotificationClosed` | `RoutedEventArgs` | No | Raised after IsClosed changes while the card is closing or closed, which is normally the end of the close motion. The event bubbles and cannot be canceled; WindowNotificationManager handles it and invokes OnClose. |

### Methods

| Signature | Summary |
| --- | --- |
| `void Close()` | Starts closing the card by setting IsClosing, which starts the close motion. When that motion has finished, the card sets IsClosed and raises NotificationClosed. A call while the card is already closing returns at once. |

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

### NotificationType

| Member | Value | Summary |
| --- | --- | --- |
| `Default` | -1 | No severity. The card shows no status icon and keeps the default frame colors and shadows. |
| `Information` | 0 | Shows the information icon and paints the card with the information colors. |
| `Success` | 1 | Shows the success icon and paints the card with the success colors. |
| `Warning` | 2 | Shows the warning icon and paints the card with the warning colors. |
| `Error` | 3 | Shows the error icon and paints the card with the error colors. |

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
- `:empty` 
- `:error` The :error pseudo-class, set by NotificationCard while its type is NotificationType.Error.
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:information` The :information pseudo-class, set by NotificationCard while its type is NotificationType.Information.
- `:pointerover` 
- `:success` The :success pseudo-class, set by NotificationCard while its type is NotificationType.Success.
- `:warning` The :warning pseudo-class, set by NotificationCard while its type is NotificationType.Warning, and by input controls while their status is InputControlStatus.Warning.

### Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `actions` | semantic-actions | T:AtomUI.Theme.Styling.NotificationCardActionsStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `close` | semantic-close | T:AtomUI.Theme.Styling.NotificationCardCloseStyle | T:AtomUI.Desktop.Controls.IconButton |  |  |  |  |  | `6.2.0` |
| `description` | semantic-description | T:AtomUI.Theme.Styling.NotificationCardDescriptionStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `icon` | semantic-icon | T:AtomUI.Theme.Styling.NotificationCardIconStyle | T:AtomUI.Controls.IconPresenter@6.3.3 |  |  |  |  |  | `6.2.0` |
| `progress` | semantic-progress | T:AtomUI.Theme.Styling.NotificationCardProgressStyle | T:Avalonia.Controls.Control@12.2.1 |  |  |  | ✓ |  | `6.2.0` |
| `section` | semantic-section | T:AtomUI.Theme.Styling.NotificationCardSectionStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `title` | semantic-title | T:AtomUI.Theme.Styling.NotificationCardTitleStyle | T:AtomUI.Desktop.Controls.SelectableTextBlock |  |  |  |  |  | `6.2.0` |
| `wrapper` | semantic-wrapper | T:AtomUI.Theme.Styling.NotificationCardWrapperStyle | T:Avalonia.Controls.DockPanel@12.2.1 |  |  |  |  |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
