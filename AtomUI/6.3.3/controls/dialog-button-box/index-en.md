# DialogButtonBox

> Lays out the action buttons of a dialog: the standard buttons selected by StandardButtons and the buttons of CustomButtons.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `AbortButtonText` | `string?` |  | Text of the standard button for Abort. While it is not set on the box, the theme supplies the localized text; a value set on the box replaces it. |  |
| `ApplyButtonText` | `string?` |  | Text of the standard button for Apply. While it is not set on the box, the theme supplies the localized text; a value set on the box replaces it. |  |
| `CancelButtonText` | `string?` |  | Text of the standard button for Cancel. While it is not set on the box, the theme supplies the localized text; a value set on the box replaces it. |  |
| `CloseButtonText` | `string?` |  | Text of the standard button for Close. While it is not set on the box, the theme supplies the localized text; a value set on the box replaces it. |  |
| `CustomButtons` | `AvaloniaList<DialogButton>` |  | The buttons the caller supplies, shown in addition to the standard buttons. Each goes to the group of its Role and raises the same click events; a button listed more than once is shown once. The layout follows each change of the collection. |  |
| `DefaultStandardButton` | `DialogStandardButton` |  | Names the standard button that is shown as the primary button and that the Enter key triggers in a dialog. The default is NoButton, which selects none. A button is shown as primary only while StandardButtons contains it. |  |
| `DiscardButtonText` | `string?` |  | Text of the standard button for Discard. While it is not set on the box, the theme supplies the localized text; a value set on the box replaces it. |  |
| `EscapeStandardButton` | `DialogStandardButton` |  | Names the standard button that the Escape key triggers in a dialog. The default is NoButton: while the property is not set, no button is the escape button and a dialog falls back to its Cancel button when StandardButtons contains it. |  |
| `HelpButtonText` | `string?` |  | Text of the standard button for Help. While it is not set on the box, the theme supplies the localized text; a value set on the box replaces it. |  |
| `IgnoreButtonText` | `string?` |  | Text of the standard button for Ignore. While it is not set on the box, the theme supplies the localized text; a value set on the box replaces it. |  |
| `IsMotionEnabled` | `bool` |  | Whether the standard buttons the box creates animate their state changes. The value is relayed to each of them; the buttons in CustomButtons keep their own. The theme takes it from the EnableMotion token. |  |
| `NoButtonText` | `string?` |  | Text of the standard button for No. While it is not set on the box, the theme supplies the localized text; a value set on the box replaces it. |  |
| `NoToAllButtonText` | `string?` |  | Text of the standard button for NoToAll. While it is not set on the box, the theme supplies the localized text; a value set on the box replaces it. |  |
| `OkButtonText` | `string?` |  | Text of the standard button for Ok. While it is not set on the box, the theme supplies the localized text; a value set on the box replaces it. |  |
| `OpenButtonText` | `string?` |  | Text of the standard button for Open. While it is not set on the box, the theme supplies the localized text; a value set on the box replaces it. |  |
| `ReloadButtonText` | `string?` |  | Text of the standard button for Reload. While it is not set on the box, the theme supplies the localized text; a value set on the box replaces it. |  |
| `ResetButtonText` | `string?` |  | Text of the standard button for Reset. While it is not set on the box, the theme supplies the localized text; a value set on the box replaces it. |  |
| `RestoreDefaultsButtonText` | `string?` |  | Text of the standard button for RestoreDefaults. While it is not set on the box, the theme supplies the localized text; a value set on the box replaces it. |  |
| `RetryButtonText` | `string?` |  | Text of the standard button for Retry. While it is not set on the box, the theme supplies the localized text; a value set on the box replaces it. |  |
| `SaveAllButtonText` | `string?` |  | Text of the standard button for SaveAll. While it is not set on the box, the theme supplies the localized text; a value set on the box replaces it. |  |
| `SaveButtonText` | `string?` |  | Text of the standard button for Save. While it is not set on the box, the theme supplies the localized text; a value set on the box replaces it. |  |
| `StandardButtons` | `DialogStandardButtons` | DialogStandardButton.NoButton | Selects the standard buttons the box creates, in addition to CustomButtons. The default is an empty set, which creates none. |  |
| `YesButtonText` | `string?` |  | Text of the standard button for Yes. While it is not set on the box, the theme supplies the localized text; a value set on the box replaces it. |  |
| `YesToAllButtonText` | `string?` |  | Text of the standard button for YesToAll. While it is not set on the box, the theme supplies the localized text; a value set on the box replaces it. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `Accepted` | `EventArgs` | No | Raised when a button with the AcceptRole role is clicked, after Clicked. A button with the YesRole role does not raise it. |
| `Clicked` | `DialogButtonClickedEventArgs` | No | Raised when any button in the box is clicked, before the event of the button's role. The argument carries the clicked button as SourceButton. Setting Handled does not keep the role event from being raised. |
| `HelpRequested` | `EventArgs` | No | Raised when a button with the HelpRole role is clicked, after Clicked. |
| `Rejected` | `EventArgs` | No | Raised when a button with the RejectRole role is clicked, after Clicked. A button with the NoRole role does not raise it. |

### Inherited members

- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `TemplatedControl 12.2.1`: `Background`, `BackgroundSizing`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `FontFamily`, `FontFeatures`, `FontSize`, `FontStretch`, `FontStyle`, `FontVariations`, `FontWeight`, `Foreground`, `IsTemplateFocusTarget`, `LetterSpacing`, `Padding`, `Template`, `TemplateApplied`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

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

### Customization boundary

[Semantic structure](./semantic-en.md)
