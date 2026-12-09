# DialogButton

> A button that carries the information a dialog needs to act on its click: its Role and the standard button it stands for. It is styled by the theme of the regular Button.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `IsDefaultConfirmButton` | `bool` |  | Gets or sets whether the button box treats this button as its default confirm button. The box sets it, and the Primary button type, on the standard button whose StandardButtonType equals its DefaultStandardButton. The dialog finds the button that the Enter key triggers by StandardButtonType, so setting this flag alone changes no behavior. |  |
| `IsDefaultEscapeButton` | `bool` |  | Gets or sets whether the button box treats this button as its escape button. The box sets it on the standard button whose StandardButtonType equals its EscapeStandardButton. The dialog finds the button that the Escape key triggers by StandardButtonType, so setting this flag alone changes no behavior. |  |
| `Role` | `DialogButtonRole` |  | Gets or sets what the click of this button does to the dialog. The default is CustomRole, which requests no close. |  |
| `StandardButtonType` | `DialogStandardButton?` |  | Gets or sets the standard button this button stands for, or null for a button that stands for none. The button box sets it on the buttons it creates from DialogStandardButtons, and the dialog uses it to find the button that the Enter or Escape key triggers. |  |

### Inherited members

- Inherited from [Button](../button/index-en.md): `ButtonType`, `Color`, `ContentPadding`, `EffectiveBorderThickness`, `EffectiveCornerRadius`, `EffectiveIconVisible`, `Icon`, `IconHeight`, `IconPlacement`, `IconWidth`, `IsDanger`, `IsGhost`, `IsInteractionEffectEnabled`, `IsLoading`, `IsMotionEnabled`, `LoadingIndicatorTemplate`, `Shape`, `SizeType`, `Variant`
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

### ButtonType

| Member | Value | Summary |
| --- | --- | --- |
| `Default` | 0 | Standard button. It is outlined and neutral, or solid and primary while Variant is Solid, and it takes the danger color while IsDanger is set. |
| `Dashed` | 1 | Button with a dashed border, drawn in the Dashed style. |
| `Primary` | 2 | Button in the Solid style with the primary color, which is the danger color while IsDanger is set. |
| `Link` | 3 | Button in the Link style: text without border or background, in the link color of the theme. |
| `Text` | 4 | Button in the Text style: text without border; the background appears only while the button is hovered or pressed. |

### DialogButtonRole

| Member | Value | Summary |
| --- | --- | --- |
| `AcceptRole` | 0 | Clicking the button causes the dialog to be accepted (e.g. OK). |
| `RejectRole` | 1 | Clicking the button causes the dialog to be rejected (e.g. Cancel). |
| `DestructiveRole` | 2 | Clicking the button causes a destructive change (e.g. for Discarding Changes). The click does not request the dialog to close. |
| `ActionRole` | 3 | Clicking the button causes changes to the elements within the dialog. |
| `HelpRole` | 4 | The button can be clicked to request help. |
| `YesRole` | 5 | The button is a "Yes"-like button. Clicking it requests the dialog to close with the result Accepted. |
| `NoRole` | 6 | The button is a "No"-like button. Clicking it requests the dialog to close with the result Rejected. |
| `ApplyRole` | 7 | The button applies current changes. The click also requests the dialog to close with the result Accepted. |
| `ResetRole` | 8 | The button resets the dialog's fields to default values. The click also requests the dialog to close with the result Accepted. |
| `CustomRole` | 9 | User-defined button roles |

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

### ButtonColor

| Member | Value | Summary |
| --- | --- | --- |
| `Default` | 0 | The neutral scheme, painted with the default Tokens of the button. |
| `Primary` | 1 | Paints the button in the primary color of the theme, with the hover, active, background and border colors of the primary palette. |
| `Danger` | 2 | The error color of the theme, for a destructive action. It is the color a button falls back to while IsDanger is set. |
| `Red` | 3 | Paints the button with the palette of the Red preset primary color. |
| `Volcano` | 4 | Paints the button with the palette of the Volcano preset primary color. |
| `Orange` | 5 | Paints the button with the palette of the Orange preset primary color. |
| `Gold` | 6 | Paints the button with the palette of the Gold preset primary color. |
| `Yellow` | 7 | Paints the button with the palette of the Yellow preset primary color. |
| `Lime` | 8 | Paints the button with the palette of the Lime preset primary color. |
| `Green` | 9 | Paints the button with the palette of the Green preset primary color. |
| `Cyan` | 10 | Paints the button with the palette of the Cyan preset primary color. |
| `Blue` | 11 | Paints the button with the palette of the Blue preset primary color. |
| `GeekBlue` | 12 | Paints the button with the palette of the GeekBlue preset primary color. |
| `Purple` | 13 | Paints the button with the palette of the Purple preset primary color. |
| `Pink` | 14 | Paints the button with the palette of the Pink preset primary color. |
| `Magenta` | 15 | Paints the button with the palette of the Magenta preset primary color. Its color is the same as that of Pink, but it is a different preset. |
| `Grey` | 16 | Paints the button with the palette of the Grey preset primary color. |
| `Success` | 17 | The success color of the theme and the hover, active, background and border Tokens that belong to it. |
| `Warning` | 18 | The warning color of the theme and the hover, active, background and border Tokens that belong to it. |

### ButtonIconPlacement

| Member | Value | Summary |
| --- | --- | --- |
| `Start` | 0 | Places the icon to the left of the content. This is the default of IconPlacement. |
| `End` | 1 | Places the icon to the right of the content. |

### ButtonShape

| Member | Value | Summary |
| --- | --- | --- |
| `Default` | 0 | Keeps the size measured from the content. The corner radius is the one of the theme, which a hosting control or a compact space may adjust. |
| `Circle` | 1 | Measures square and rounds the frame into a circle whose radius follows the measured height. The padding is the circle padding of the theme instead of the content padding. |
| `Round` | 2 | Measures at least one and a half times as wide as high and rounds both ends with a radius that follows the measured height, which gives the frame the shape of a pill. |
| `Rectangular` | 3 | Keeps the size measured from the content and draws square corners, ignoring the corner radius of the theme. |

### ButtonVariant

| Member | Value | Summary |
| --- | --- | --- |
| `Outlined` | 0 | Draws the text and a solid border in the scheme color, on the default background of the button. |
| `Dashed` | 1 | Draws the same colors as Outlined, with a dashed border. |
| `Solid` | 2 | Fills the background with the base color of the scheme and draws the text in the solid text color. |
| `Filled` | 3 | Draws the text in the scheme color on the light background color of the scheme, without a border. |
| `Text` | 4 | Draws the text in the scheme color without a border. The background appears only while the button is hovered or pressed. |
| `Link` | 5 | Draws the text without a border and with a transparent background. In the neutral scheme the text takes the link color of the theme, and the design language decides whether the text is underlined at rest or on hover. |

## Theming and Styling

### Pseudo-classes

- `:danger` 
- `:dashed` Set while ButtonType is Dashed.
- `:default` Set while ButtonType is Default.
- `:disabled` 
- `:empty` 
- `:flyout-open` 
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:icononly` 
- `:link` Set while ButtonType is Link.
- `:loading` 
- `:pointerover` 
- `:pressed` 
- `:primary` Set while ButtonType is Primary.
- `:text` Set while ButtonType is Text.

### Customization boundary

[Semantic structure](./semantic-en.md)
