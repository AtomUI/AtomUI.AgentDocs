# MessageBox

> A Dialog that shows a status icon beside the message in Content, an OK button and, for Confirm, a Cancel button. Dragging is disabled by default; set IsDragMovable to allow it. The static ShowMessageBoxAsync and ShowMessageBoxModalAsync methods create a message box, show it and return the result of its close.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `CancelButtonText` | `string?` |  | Gets or sets the text of the Cancel button, which only Confirm shows. null leaves the localized standard text that the button box of the dialog provides. |  |
| `Icon` | `PathIcon?` |  | Gets or sets the status icon shown beside the message, aligned to its top. The current Style supplies this value at template priority, so a value set here replaces the icon of the preset, and clearing it returns to that icon. null hides the icon. The color of the icon follows Style, not this value. |  |
| `IsCenterOnStartup` | `bool` | true | Gets or sets whether the message box is centered in the owner area when it is shown. While it is false, the message box is placed by HorizontalOffset and VerticalOffset. The value is applied to HorizontalStartupLocation and VerticalStartupLocation at template priority, so a local value on either stays in effect. |  |
| `OkButtonStyle` | `MessageBoxOkButtonStyle` | MessageBoxOkButtonStyle.Primary | Gets or sets whether the OK button is shown as a primary button and is the standard button that the Enter key triggers. |  |
| `OkButtonText` | `string?` |  | Gets or sets the text of the OK button. null leaves the localized standard text that the button box of the dialog provides. |  |
| `Style` | `MessageBoxStyle` | MessageBoxStyle.Information | Gets or sets the preset that selects the status icon, its color, the standard buttons and the button that the Escape key activates. A change applies the preset again: Icon, StandardButtons and EscapeStandardButton are set at template priority, so a local value set on one of them stays in effect. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `Cancelled` | `EventArgs` | No | Raised when the message box closes as rejected, right after the Rejected event; the close is already committed. This happens when the user activates the Cancel button or the Escape key of Confirm, or when Cancel is called. |
| `Confirmed` | `EventArgs` | No | Raised when the message box closes as accepted, right after the Accepted event; the close is already committed. This happens when the user activates the OK button, presses the Enter key while OkButtonStyle is Primary, or calls Confirm. |

### Methods

| Signature | Summary |
| --- | --- |
| `void Cancel()` | Requests the message box to close as rejected, which raises Cancelled once the close is committed. A handler of Closing or BeforeCloseAsync can keep it open. The call has no effect unless the message box is open. |
| `void Confirm()` | Requests the message box to close as accepted, which raises Confirmed once the close is committed. A handler of Closing or BeforeCloseAsync can keep it open. The call has no effect unless the message box is open. |
| `Task<object?> ShowMessageBoxAsync(Control content, object? dataContext = null, MessageBoxOptions? options = null, TopLevel? topLevel = null, CancellationToken cancellationToken = default(CancellationToken))` | Shows a message box that is not modal, with content as its message. The task completes when the message box has closed and returns the result of the close. The method can be called from any thread. |
| `Task<object?> ShowMessageBoxAsync<TView, TViewModel>(TViewModel? dataContext, MessageBoxOptions? options = null, TopLevel? topLevel = null, CancellationToken cancellationToken = default(CancellationToken)) where TView : Control, new()` | Shows a message box that is not modal, with a new TView as its message. The task completes when the message box has closed and returns the result of the close. The method can be called from any thread. |
| `Task<object?> ShowMessageBoxModalAsync(Control content, object? dataContext = null, MessageBoxOptions? options = null, TopLevel? topLevel = null, CancellationToken cancellationToken = default(CancellationToken))` | Shows a modal message box, with content as its message. The task completes when the message box has closed and returns the result of the close. The method can be called from any thread. |
| `Task<object?> ShowMessageBoxModalAsync<TView, TViewModel>(TViewModel? dataContext, MessageBoxOptions? options = null, TopLevel? topLevel = null, CancellationToken cancellationToken = default(CancellationToken)) where TView : Control, new()` | Shows a modal message box, with a new TView as its message. The task completes when the message box has closed and returns the result of the close. The method can be called from any thread. |

### Inherited members

- Inherited from [Dialog](../dialog/index-en.md): `BeforeCloseAsync`, `ButtonsConfigure`, `CloseMotion`, `Content`, `ContentTemplate`, `CustomButtons`, `DefaultStandardButton`, `DependencyResolver`, `DialogHostType`, `EscapeStandardButton`, `HorizontalOffset`, `HorizontalStartupLocation`, `HostHeight`, `HostMaxHeight`, `HostMaxWidth`, `HostMinHeight`, `HostMinWidth`, `HostWidth`, `IsClosable`, `IsConfirmLoading`, `IsDragMovable`, `IsFooterVisible`, `IsLoading`, `IsMaskClosable`, `IsMaximizable`, `IsMinimizable`, `IsModal`, `IsMotionEnabled`, `IsOpen`, `IsPinnedOpen`, `IsResizable`, `IsTopmost`, `OpenMotion`, `OverlayScope`, `PlacementTarget`, `Result`, `StandardButtons`, `Title`, `TitleIcon`, `VerticalOffset`, `VerticalStartupLocation`, `Accepted`, `ButtonClicked`, `Closed`, `Closing`, `CrossRootsChanged`, `Finished`, `Opened`, `Rejected`, `Accept`, `Done`, `GetCrossRoots`, `OpenAsync`, `Reject`, `ShowDialogAsync`, `ShowDialogModalAsync`
- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `TemplatedControl 12.2.1`: `Background`, `BackgroundSizing`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `FontFamily`, `FontFeatures`, `FontSize`, `FontStretch`, `FontStyle`, `FontVariations`, `FontWeight`, `Foreground`, `IsTemplateFocusTarget`, `LetterSpacing`, `Padding`, `Template`, `TemplateApplied`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

### DialogHorizontalAnchor

| Member | Value | Summary |
| --- | --- | --- |
| `Left` | 0 | Aligns the left edge of the dialog with the left edge of the owner area. |
| `Center` | 1 | Centers the dialog horizontally in the owner area. A dialog that is wider than the owner area starts at the left edge of the owner area. |
| `Right` | 2 | Aligns the right edge of the dialog with the right edge of the owner area. A dialog that is wider than the owner area starts at the left edge of the owner area. |
| `Custom` | 3 | Takes the distance from the left edge of the owner area from HorizontalOffset, which is resolved against the width of the owner area and counts as 0 when it is null. |

### DialogHostType

| Member | Value | Summary |
| --- | --- | --- |
| `Window` | 0 | Presents the dialog in a separate native window owned by the window that hosts it. The native window owns the title bar, so the header of the dialog is hidden. Falls back to Overlay on platforms without native window support. |
| `Overlay` | 1 | Presents the dialog as an overlay above its placement target, inside the window that contains it. This is the default host. |

### DialogStandardButton

| Member | Value | Summary |
| --- | --- | --- |
| `NoButton` | 0 | No standard button: the value of an empty DialogStandardButtons set. |
| `Ok` | 1 | An "OK" button defined with the AcceptRole. |
| `Open` | 2 | An "Open" button defined with the AcceptRole. |
| `Save` | 4 | A "Save" button defined with the AcceptRole. |
| `Cancel` | 8 | A "Cancel" button defined with the RejectRole. |
| `Close` | 16 | A "Close" button defined with the RejectRole. |
| `Discard` | 32 | A "Discard" or "Don't Save" button, depending on the platform, defined with the DestructiveRole. |
| `Apply` | 64 | An "Apply" button defined with the ApplyRole. |
| `Reset` | 128 | A "Reset" button defined with the ResetRole. |
| `Reload` | 256 | A "Reload" button defined with the ActionRole. |
| `RestoreDefaults` | 512 | A "Restore Defaults" button defined with the ResetRole. |
| `Help` | 1024 | A "Help" button defined with the HelpRole. |
| `SaveAll` | 2048 | A "Save All" button defined with the AcceptRole. |
| `Yes` | 4096 | A "Yes" button defined with the YesRole. |
| `YesToAll` | 8192 | A "Yes to All" button defined with the YesRole. |
| `No` | 16384 | A "No" button defined with the NoRole. |
| `NoToAll` | 32768 | A "No to All" button defined with the NoRole. |
| `Abort` | 65536 | An "Abort" button defined with the RejectRole. |
| `Retry` | 131072 | A "Retry" button defined with the AcceptRole. |
| `Ignore` | 262144 | An "Ignore" button defined with the AcceptRole. |

### DialogVerticalAnchor

| Member | Value | Summary |
| --- | --- | --- |
| `Top` | 0 | Aligns the top edge of the dialog with the top edge of the owner area. |
| `Center` | 1 | Centers the dialog vertically in the owner area. A dialog that is taller than the owner area starts at the top edge of the owner area. |
| `Bottom` | 2 | Aligns the bottom edge of the dialog with the bottom edge of the owner area. A dialog that is taller than the owner area starts at the top edge of the owner area. |
| `Custom` | 3 | Takes the distance from the top edge of the owner area from VerticalOffset, which is resolved against the height of the owner area and counts as 0 when it is null. |

### MessageBoxOkButtonStyle

| Member | Value | Summary |
| --- | --- | --- |
| `Default` | 0 | Shows the OK button as a default button, and the Enter key triggers no standard button. |
| `Primary` | 1 | Shows the OK button as a primary button and makes it the standard button that the Enter key triggers. |

### MessageBoxStyle

| Member | Value | Summary |
| --- | --- | --- |
| `Normal` | 0 | Shows no icon and only an OK button. |
| `Confirm` | 1 | Shows an exclamation-circle icon with an OK button and a Cancel button. The Escape key activates Cancel. |
| `Information` | 2 | Shows an information icon and only an OK button. |
| `Success` | 3 | Shows a check-circle icon and only an OK button. |
| `Warning` | 4 | Shows an exclamation-circle icon and only an OK button. |
| `Error` | 5 | Shows a close-circle icon and only an OK button. |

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
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:pointerover` 

### Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `body` | semantic-body | T:AtomUI.Theme.Styling.MessageBoxBodyStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `close` | semantic-close | T:AtomUI.Theme.Styling.MessageBoxCloseStyle | T:Avalonia.Controls.Button@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |
| `container` | semantic-container | T:AtomUI.Theme.Styling.MessageBoxContainerStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `footer` | semantic-footer | T:AtomUI.Theme.Styling.MessageBoxFooterStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `header` | semantic-header | T:AtomUI.Theme.Styling.MessageBoxHeaderStyle | T:Avalonia.Controls.Border@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |
| `mask` | semantic-mask | T:AtomUI.Theme.Styling.MessageBoxMaskStyle | T:Avalonia.Controls.Border@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |
| `title` | semantic-title | T:AtomUI.Theme.Styling.MessageBoxTitleStyle | T:Avalonia.Controls.TextBlock@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |
| `wrapper` | semantic-wrapper | T:AtomUI.Theme.Styling.MessageBoxWrapperStyle | T:Avalonia.Controls.Control@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
