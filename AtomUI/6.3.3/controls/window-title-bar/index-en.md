# WindowTitleBar

> Title bar for a desktop window: the logo, the title, optional add-on content on both sides of the title and the caption buttons, laid out for the host operating system.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `IsMotionEnabled` | `bool` |  | Whether motion is enabled for the caption buttons and the title bar buttons in the add-on regions. |  |
| `IsTitleVisible` | `bool` | true | Whether the title is shown in the title bar. |  |
| `IsWindowActive` | `bool` |  | Whether the host window is active. |  |
| `LeftAddOn` | `object?` |  | Content shown between the logo and the title. |  |
| `LeftAddOnTemplate` | `IDataTemplate?` |  | Template that builds LeftAddOn. |  |
| `Logo` | `object?` |  | Logo shown at the leading end of the title bar, before the left add-on and the title. |  |
| `LogoTemplate` | `IDataTemplate?` |  | Template that builds Logo. |  |
| `LogoVisibility` | `WindowTitleBarLogoVisibility` | WindowTitleBarLogoVisibility.Auto | When the logo region of the title bar is shown. |  |
| `OsType` | `OsType` |  | Operating system the title bar is laid out for. |  |
| `OsVersion` | `Version` |  | Version of the operating system the title bar runs on. |  |
| `RightAddOn` | `object?` |  | Content shown after the title and before the caption buttons. |  |
| `RightAddOnTemplate` | `IDataTemplate?` |  | Template that builds RightAddOn. |  |
| `Title` | `object?` |  | Title shown in the title bar; TitleTemplate builds the content. |  |
| `TitleAlignment` | `WindowTitleBarTitleAlignment` | WindowTitleBarTitleAlignment.Auto | Alignment of the title within the title bar. |  |
| `TitleTemplate` | `IDataTemplate?` |  | Template that builds Title. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `MaximizeWindowRequested` | `EventArgs` | No | Occurs when the user double-clicks the title bar with the left mouse button. |

### Inherited members

- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `TemplatedControl 12.2.1`: `Background`, `BackgroundSizing`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `FontFamily`, `FontFeatures`, `FontSize`, `FontStretch`, `FontStyle`, `FontVariations`, `FontWeight`, `Foreground`, `IsTemplateFocusTarget`, `LetterSpacing`, `Padding`, `Template`, `TemplateApplied`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

### WindowTitleBarLogoVisibility

| Member | Value | Summary |
| --- | --- | --- |
| `Auto` | 0 | Shows the logo if one is set, except on macOS when the title bar has no visible title. This is the default value. |
| `Always` | 1 | Shows the logo whenever a logo or a logo template is set. |
| `Never` | 2 | Never shows the logo. |

### WindowTitleBarTitleAlignment

| Member | Value | Summary |
| --- | --- | --- |
| `Auto` | 0 | Uses the alignment of the layout strategy of the host operating system: WindowCenter on macOS and Left on Windows and Linux. This is the default value. |
| `Left` | 1 | Places the title at the left edge of the area between the leading and trailing groups. |
| `Center` | 2 | Centers the title in the area between the leading and trailing groups. |
| `WindowCenter` | 3 | Centers the title on the window's center line. The title is narrowed when it would extend beyond the area between the leading and trailing groups. |
| `Right` | 4 | Places the title at the right edge of the area between the leading and trailing groups. |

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

### OsType

| Member | Value | Summary |
| --- | --- | --- |
| `Windows` | 0 | Detected with OperatingSystem.IsWindows(). |
| `macOS` | 1 | Detected with OperatingSystem.IsMacOS() or OperatingSystem.IsMacCatalyst(). |
| `Linux` | 2 | Detected with OperatingSystem.IsLinux(). |
| `Android` | 3 | Android. The platform detection in this library never assigns this value. |
| `iOS` | 4 | iOS. The platform detection in this library never assigns this value. |
| `FreeBSD` | 5 | FreeBSD. The platform detection in this library never assigns this value; on FreeBSD a control reports Unknown instead. |
| `Unknown` | 6 | The system is not Windows, macOS or Linux, or no value has been assigned to the control yet. This is the default of the OsType properties. |

## Theming and Styling

### Pseudo-classes

- `:active` The :active pseudo-class, set by GradientColorSliderThumb while IsActivated is true and by WindowTitleBar while the window is active.
- `:disabled` 
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:fullscreen` The :fullscreen pseudo-class, set by WindowTitleBar and CaptionButtonGroup while the host window is full screen.
- `:maximized` The :maximized pseudo-class, set by WindowTitleBar and CaptionButtonGroup while the host window is maximized.
- `:minimized` The :minimized pseudo-class, set by WindowTitleBar and CaptionButtonGroup while the host window is minimized.
- `:normal` The :normal pseudo-class, set by WindowTitleBar and CaptionButtonGroup while the host window is neither minimized, maximized nor full screen.
- `:pointerover`
