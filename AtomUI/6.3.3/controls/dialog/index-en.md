# Dialog

> A dialog with a header, a body and a footer that holds buttons, shown in the overlay layer of a window or in a window of its own, as DialogHostType selects. The control holds the state of the open dialog; its host creates the visible surface and lays it out.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `BeforeCloseAsync` | `Func<DialogClosingContext, ValueTask<bool>>?` |  | Gets or sets a callback that is awaited before the dialog closes and decides whether the close proceeds. It receives a DialogClosingContext that describes the pending close and returns true to close the dialog or false to keep it open. It is not called for a forced close or when a Closing handler has already canceled the close. The default, null, closes without asking. |  |
| `ButtonsConfigure` | `Action<IReadOnlyList<DialogButton>>?` |  | Gets or sets a callback that receives the buttons of the footer so that their properties can be set in code. It is called with the buttons whenever the host of the dialog creates them, and at once with the current buttons when this property is set while they exist. |  |
| `CloseMotion` | `AbstractMotion?` |  | The closing motion. An explicit null disables this direction. |  |
| `Content` | `object?` |  | Gets or sets the content of the body of the dialog. In XAML, child elements of the dialog are assigned here. |  |
| `ContentTemplate` | `IDataTemplate?` |  | Gets or sets the template that builds the body of the dialog from Content. The default, null, uses the data template that matches the content. A control is shown as it is. |  |
| `CustomButtons` | `AvaloniaList<DialogButton>` |  | Gets the custom buttons that the footer shows in addition to StandardButtons. Changes to the list take effect while the dialog is open. The footer is shown only when this list is not empty or StandardButtons has a button. |  |
| `DefaultStandardButton` | `DialogStandardButton` |  | Gets or sets the standard button that the Enter key triggers and that is shown as the primary button. It takes effect only while StandardButtons contains it. The default, NoButton, selects none. |  |
| `DependencyResolver` | `IAvaloniaDependencyResolver?` |  | Gets or sets an optional IAvaloniaDependencyResolver for this dialog. The dialog and its presenters do not read this value. The default is null. |  |
| `DialogHostType` | `DialogHostType` | DialogHostType.Overlay | Gets or sets whether the dialog is shown in the overlay layer of a window or in a window of its own. The value is read when the dialog opens. Window falls back to Overlay on platforms without native window support. |  |
| `EscapeStandardButton` | `DialogStandardButton` |  | Gets or sets the standard button that the Escape key triggers. It takes effect only while StandardButtons contains it. The default, NoButton, is not set: while it stays so, the Cancel button takes the role when StandardButtons contains it, and no button does once NoButton is set. |  |
| `HorizontalOffset` | `Dimension?` |  | Gets or sets the distance of the dialog from the left edge of the owner area that Custom uses. It is resolved against the width of the owner area; null counts as 0. |  |
| `HorizontalStartupLocation` | `DialogHorizontalAnchor` | DialogHorizontalAnchor.Center | Gets or sets the horizontal anchor of the dialog within the owner area when the dialog is shown. Custom places it by HorizontalOffset. |  |
| `HostHeight` | `double` | double.NaN | Gets or sets the height of the whole dialog, header and footer included, in DIPs. NaN lets the content determine the height. |  |
| `HostMaxHeight` | `double` | double.PositiveInfinity | Gets or sets the maximum height of the whole dialog, header and footer included, in DIPs. PositiveInfinity sets no upper bound. |  |
| `HostMaxWidth` | `double` | double.PositiveInfinity | Gets or sets the maximum width of the whole dialog, header and footer included, in DIPs. PositiveInfinity sets no upper bound. |  |
| `HostMinHeight` | `double` | 0d | Gets or sets the minimum height of the whole dialog, header and footer included, in DIPs. 0 sets no lower bound. |  |
| `HostMinWidth` | `double` | 0d | Gets or sets the minimum width of the whole dialog, header and footer included, in DIPs. 0 sets no lower bound. |  |
| `HostWidth` | `double` | double.NaN | Gets or sets the width of the whole dialog, header and footer included, in DIPs. NaN lets the content determine the width. |  |
| `IsClosable` | `bool` | true | Gets or sets whether the dialog has a usable close button: the one in the header for the Overlay host, or the caption button of the window for the Window host. The other ways to close the dialog are not affected. |  |
| `IsConfirmLoading` | `bool` |  | Gets or sets whether close requests that the user initiates are ignored, such as the click on a button of the footer. Use it while an asynchronous action runs. A close requested in code, for example by setting IsOpen to false, still closes the dialog. |  |
| `IsDragMovable` | `bool` | true | Gets or sets whether the user can move the dialog by dragging its header. In the Overlay host this does not work while the dialog is maximized. |  |
| `IsFooterVisible` | `bool` | true | Gets or sets whether the footer of the dialog is shown. The footer is shown only while the dialog is not loading and has at least one standard or custom button. |  |
| `IsLoading` | `bool` |  | Gets or sets whether the body of the dialog shows a loading skeleton in place of Content. While it is true, the footer is hidden. |  |
| `IsMaskClosable` | `bool` | true | Gets or sets whether a click on the mask of a modal dialog, outside the surface, starts closing it. This applies to the Overlay host only: the Window host has no mask, so a click outside never closes a dialog there. The close button is controlled by IsClosable instead. |  |
| `IsMaximizable` | `bool` |  | Gets or sets whether the user can maximize the dialog. In the Overlay host this enables the maximize button in the header. In the Window host the window can be maximized only while HostMaxWidth and HostMaxHeight are not limited. |  |
| `IsMinimizable` | `bool` | true | Gets or sets whether the user can minimize the dialog. It applies to the Window host only, and only while the dialog is not modal. |  |
| `IsModal` | `bool` | true | Gets or sets whether the dialog is modal. In the Overlay host a modal dialog is shown with a mask behind it. In the Window host it is shown as a modal window of its owner where the platform supports window modal dialogs. A modal dialog cannot be minimized, whatever IsMinimizable says. |  |
| `IsMotionEnabled` | `bool` |  | Gets or sets whether motion is played for the dialog. The value is passed to the parts that the template creates, such as the header. Without a local value, the theme takes it from the EnableMotion token. |  |
| `IsOpen` | `bool` |  | Gets or sets whether the dialog is open. true opens the dialog, and false requests a close with the reason Programmatic that raises Closing and can be stopped there or by BeforeCloseAsync. A session can start only while the placement target or the dialog control is attached. The dialog sets the value itself, to false once a close is committed and back to true when a close is stopped. A binding receives these writes because the default binding mode is two-way. |  |
| `IsPinnedOpen` | `bool` |  | Gets or sets whether the dialog stays open whatever the user does; the semantic preview uses this. While it is true, the close entries that the user has no longer request a close: the close button in the header, a click on the mask, Escape and the buttons of the footer. Setting IsOpen to false in code still closes the dialog. It applies to the Overlay host only: the Window host follows the close flow of the native window and ignores this value. |  |
| `IsResizable` | `bool` |  | Gets or sets whether the user can resize the dialog: with the resizer that the Overlay host shows, or by resizing the window in the Window host. |  |
| `IsTopmost` | `bool` |  | Gets or sets whether the host window of the dialog stays above the other windows. The Window host binds the value to Topmost of its window; the Overlay host does not use it. |  |
| `OpenMotion` | `AbstractMotion?` |  | The opening motion. An explicit null disables this direction. |  |
| `OverlayScope` | `Control?` |  | Gets or sets a control that confines the overlay host of the dialog to a scope. The mask, the size of the surface and its centering are then bounded by that scope, as in the inline mode of the antd Modal. The default, null, keeps the host in the overlay layer of the owning TopLevel. The Window host ignores the value. When the scope has no usable scope layer, the host falls back to the TopLevel host. A scoped host has no window frame contract, so it takes no part in the inset within the frame or in the suppression of the drawn window chrome. |  |
| `PlacementTarget` | `Control?` |  | Gets or sets the control from which the overlay layer that hosts the dialog and the anchor of its motion are resolved. When it is null, a static method uses the placement target that was passed to it. |  |
| `Result` | `object?` |  | Gets or sets the value the dialog closes with. A close requested in code, such as by setting IsOpen to false, closes with the current value, and every close replaces the value with the result of its close request before Finished is raised. |  |
| `StandardButtons` | `DialogStandardButtons` | DialogStandardButton.NoButton | Gets or sets the standard buttons that the footer creates, as a flag combination. The default, NoButton, shows none of them. |  |
| `Title` | `string?` |  | Gets or sets the text shown in the header of the dialog. The Window host uses it as the title of its window. |  |
| `TitleIcon` | `PathIcon?` |  | Gets or sets the icon shown in the header of the dialog. The Window host uses it as the logo of its window. |  |
| `VerticalOffset` | `Dimension?` |  | Gets or sets the distance of the dialog from the top edge of the owner area that Custom uses. It is resolved against the height of the owner area; null counts as 0. |  |
| `VerticalStartupLocation` | `DialogVerticalAnchor` | DialogVerticalAnchor.Center | Gets or sets the vertical anchor of the dialog within the owner area when the dialog is shown. Custom places it by VerticalOffset. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `Accepted` | `EventArgs` | No | Raised when the dialog closes with the result Accepted, after Accept or the click of a button whose role requests this result. The close is already committed; Finished is raised next. |
| `ButtonClicked` | `DialogButtonClickedEventArgs` | No | Raised when a button of the dialog is clicked, before the role of the button acts on the click. Set Handled to keep the role of the button from requesting a close. |
| `Closed` | `EventArgs` | No | Raised when the dialog has closed and its host window or overlay has closed. It is the last event of a close and follows Finished. |
| `Closing` | `CancelEventArgs` | Yes | Raised when a close is requested, before the dialog starts closing. Set Cancel to keep the dialog open. A forced close raises the event too, but closes the dialog regardless. |
| `CrossRootsChanged` | `EventArgs` | No | Raised when a root returned by GetCrossRoots appears or disappears. The Window host raises it once its window is shown and again when the surface of the dialog is ready. |
| `Finished` | `DialogFinishedEventArgs` | No | Raised for every close that is committed, after Accepted or Rejected and before the host of the dialog is closed. The arguments carry the result of the close request, which is null when the dialog closed without a result. |
| `Opened` | `EventArgs` | No | Raised when the dialog has been shown and has received the input focus. |
| `Rejected` | `EventArgs` | No | Raised when the dialog closes with the result Rejected, after Reject or the click of a button whose role requests this result. The close is already committed; Finished is raised next. |

### Methods

| Signature | Summary |
| --- | --- |
| `void Accept()` | Requests the dialog to close with Accepted as the result. The request raises Closing and then consults BeforeCloseAsync; either can keep the dialog open. The request has no effect unless the dialog is open. |
| `void Done()` | Requests the dialog to close with the current value of Result as the result. The request raises Closing and then consults BeforeCloseAsync; either can keep the dialog open. The request has no effect unless the dialog is open. |
| `void Done(object? dialogResult)` | Requests the dialog to close with dialogResult as the result. The request raises Closing and then consults BeforeCloseAsync; either can keep the dialog open. The request has no effect unless the dialog is open. |
| `IReadOnlyList<Visual> GetCrossRoots()` | Returns the visual root that hosts the dialog outside the visual tree of this control: the overlay presenter while it is in a visual tree, or the host window of the Window host while that window is visible. |
| `Task OpenAsync(CancellationToken cancellationToken = default(CancellationToken))` | Opens the dialog and completes when the dialog has closed, after the Closed event. The result of the close is then in Result and the dialog can be opened again. The method can be called from any thread. An exception thrown by an Opened, Accepted, Rejected, Finished or Closed handler is thrown by the returned task, after the dialog has closed. |
| `void Reject()` | Requests the dialog to close with Rejected as the result. The request raises Closing and then consults BeforeCloseAsync; either can keep the dialog open. The request has no effect unless the dialog is open. |
| `Task<object?> ShowDialogAsync(Control content, object? dataContext = null, DialogOptions? options = null, TopLevel? topLevel = null, CancellationToken cancellationToken = default(CancellationToken))` | Shows a modeless dialog, without a mask, that hosts content, and completes when the dialog has closed. The method can be called from any thread. |
| `Task<object?> ShowDialogAsync<TView, TViewModel>(TViewModel? dataContext, DialogOptions? options = null, TopLevel? topLevel = null, CancellationToken cancellationToken = default(CancellationToken)) where TView : Control, new()` | Shows a modeless dialog, without a mask, that hosts a new instance of TView, and completes when the dialog has closed. The method can be called from any thread. |
| `Task<object?> ShowDialogModalAsync(Control content, object? dataContext = null, DialogOptions? options = null, TopLevel? topLevel = null, CancellationToken cancellationToken = default(CancellationToken))` | Shows a modal dialog, with its mask, that hosts content, and completes when the dialog has closed. The method can be called from any thread. |
| `Task<object?> ShowDialogModalAsync<TView, TViewModel>(TViewModel? dataContext, DialogOptions? options = null, TopLevel? topLevel = null, CancellationToken cancellationToken = default(CancellationToken)) where TView : Control, new()` | Shows a modal dialog, with its mask, that hosts a new instance of TView, and completes when the dialog has closed. The method can be called from any thread. |

### Inherited members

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
| `body` | semantic-body | T:AtomUI.Theme.Styling.DialogBodyStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `close` | semantic-close | T:AtomUI.Theme.Styling.DialogCloseStyle | T:Avalonia.Controls.Button@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |
| `container` | semantic-container | T:AtomUI.Theme.Styling.DialogContainerStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `footer` | semantic-footer | T:AtomUI.Theme.Styling.DialogFooterStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `header` | semantic-header | T:AtomUI.Theme.Styling.DialogHeaderStyle | T:Avalonia.Controls.Border@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |
| `mask` | semantic-mask | T:AtomUI.Theme.Styling.DialogMaskStyle | T:Avalonia.Controls.Border@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |
| `title` | semantic-title | T:AtomUI.Theme.Styling.DialogTitleStyle | T:Avalonia.Controls.TextBlock@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |
| `wrapper` | semantic-wrapper | T:AtomUI.Theme.Styling.DialogWrapperStyle | T:Avalonia.Controls.Control@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
