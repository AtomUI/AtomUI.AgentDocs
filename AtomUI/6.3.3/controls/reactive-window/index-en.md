# ReactiveWindow

> A ReactiveUI Window that implements the IViewFor interface and will activate your ViewModel automatically if the view model implements IActivatableViewModel. When the DataContext property changes, this class will update the ViewModel property with the new DataContext value, and vice versa.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `ViewModel` | `TViewModel?` |  | The ViewModel. |  |

### Inherited members

- Inherited from [Window](../window/index-en.md): `ContentFrameBackground`, `ContentFrameLayer`, `ContentFrameLayerOpacity`, `ContentFrameLayerTemplate`, `FullScreenTitleBar`, `FullScreenTitleBarMode`, `FullScreenTitleBarMouseEnterDelay`, `FullScreenTitleBarMouseLeaveDelay`, `FullScreenTitleBarTemplate`, `IsCloseCaptionButtonVisible`, `IsFullScreenCaptionButtonVisible`, `IsFullScreenTitleBarOpen`, `IsMaximizeCaptionButtonVisible`, `IsMinimizeCaptionButtonVisible`, `IsMoveEnabled`, `IsPinCaptionButtonVisible`, `IsTitleBarVisible`, `IsTitleVisible`, `LeftAddOn`, `LeftAddOnTemplate`, `Logo`, `LogoTemplate`, `LogoVisibility`, `MediaBreakPoint`, `OsType`, `OsVersion`, `RightAddOn`, `RightAddOnTemplate`, `TitleAlignment`, `TitleBarFrameBackground`, `TitleBarFrameLayer`, `TitleBarFrameLayerOpacity`, `TitleBarFrameLayerTemplate`, `WindowFrameLayer`, `WindowFrameLayerOpacity`, `WindowFrameLayerTemplate`, `MediaBreakPointChanged`, `GetMainWindow`, `Show`, `ShowDialog`, `ToggleFullScreen`
- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `ContentControl 12.2.1`: `Content`, `ContentTemplate`, `HorizontalContentAlignment`, `VerticalContentAlignment`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `TemplatedControl 12.2.1`: `Background`, `BackgroundSizing`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `FontFamily`, `FontFeatures`, `FontSize`, `FontStretch`, `FontStyle`, `FontVariations`, `FontWeight`, `Foreground`, `IsTemplateFocusTarget`, `LetterSpacing`, `Padding`, `Template`, `TemplateApplied`
- Inherited from `TopLevel 12.2.1`: `ActualThemeVariant`, `ActualTransparencyLevel`, `AutoSafeAreaPadding`, `ClientSize`, `FrameSize`, `RequestedThemeVariant`, `SystemBarColor`, `TransparencyBackgroundFallback`, `TransparencyLevelHint`, `BackRequested`
- Inherited from `Window 12.2.1`: `CanMaximize`, `CanMinimize`, `CanResize`, `ClosingBehavior`, `ExtendClientAreaTitleBarHeightHint`, `ExtendClientAreaToDecorationsHint`, `Icon`, `IsExtendedIntoWindowDecorations`, `OffScreenMargin`, `ShowActivated`, `ShowInTaskbar`, `SizeToContent`, `Title`, `WindowDecorationMargin`, `WindowDecorations`, `WindowDecorationsTheme`, `WindowStartupLocation`, `WindowState`, `WindowClosed`, `WindowOpened`
- Inherited from `WindowBase 12.2.1`: `IsActive`, `Owner`, `Topmost`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

### FullScreenTitleBarMode

| Member | Value | Summary |
| --- | --- | --- |
| `Hidden` | 0 | No managed full-screen title bar is presented. The application owns all full-screen chrome and exit entry points. |
| `AutoHide` | 1 | The title bar is closed by default, opens from the top edge of the window, overlays the content and closes again when nothing keeps it open. |
| `Pinned` | 2 | The title bar stays open and overlays the content. The content area keeps the same size as in AutoHide. |
| `Docked` | 3 | The title bar stays open above the content, and the content area starts below it. |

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

### MediaBreakPoint

| Member | Value | Summary |
| --- | --- | --- |
| `ExtraSmall` | 0 | The breakpoint for widths below Small, written xs in responsive values. |
| `Small` | 576 | The breakpoint for widths below Medium, written sm in responsive values. |
| `Medium` | 768 | The breakpoint for widths below Large, written md in responsive values. |
| `Large` | 992 | The breakpoint for widths below ExtraLarge, written lg in responsive values. It is the default value of MediaBreakPointProperty. |
| `ExtraLarge` | 1200 | The breakpoint for widths below ExtraExtraLarge, written xl in responsive values. |
| `ExtraExtraLarge` | 1600 | The breakpoint for widths below ExtraExtraExtraLarge, written xxl in responsive values. |
| `ExtraExtraExtraLarge` | 1920 | The widest breakpoint, written xxxl in responsive values. |

### SizeToContent

| Member | Value | Summary |
| --- | --- | --- |
| `Manual` | 0 | The window will not automatically size itself to fit its content. |
| `Width` | 1 | The window will size itself horizontally to fit its content. |
| `Height` | 2 | The window will size itself vertically to fit its content. |
| `WidthAndHeight` | 3 | The window will size itself horizontally and vertically to fit its content. |

### WindowClosingBehavior

| Member | Value | Summary |
| --- | --- | --- |
| `OwnerAndChildWindows` | 0 | When the owner window is closed, the child windows' Closing event will be raised, followed by the owner window's Closing events. A child canceling the close will result in the owner Window's close being cancelled. |
| `OwnerWindowOnly` | 1 | When the owner window is closed, only the owner window's Closing event will be raised. This behavior is the same as WPF's. |

### WindowDecorations

| Member | Value | Summary |
| --- | --- | --- |
| `None` | 0 | No decorations |
| `BorderOnly` | 1 | Window border without titlebar |
| `Full` | 2 | Fully decorated (default) |

### WindowStartupLocation

| Member | Value | Summary |
| --- | --- | --- |
| `Manual` | 0 | The startup location is defined by the Position property. |
| `CenterScreen` | 1 | The startup location is the center of the screen. |
| `CenterOwner` | 2 | The startup location is the center of the owner window. If the owner window is not specified, the startup location will be Manual. |

### WindowState

| Member | Value | Summary |
| --- | --- | --- |
| `Normal` | 0 | The window is neither minimized or maximized. |
| `Minimized` | 1 | The window is minimized. |
| `Maximized` | 2 | The window is maximized. |
| `FullScreen` | 3 | The window is fullscreen. |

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

- `:disabled` 
- `:empty` 
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:pointerover` 

### Customization boundary

[Semantic structure](./semantic-en.md)
