# Window

> Desktop window whose template draws an AtomUI frame: a default WindowTitleBar with caption buttons, logo and add-on areas, the content area, and optional decorative layers behind the window, the title bar and the content. Client-side decorations are always enabled on Windows, enabled on Linux only when the windowing platform needs managed decorations, and disabled on macOS.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)
- Name conflicts: `T:Avalonia.Controls.Window`

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `ContentFrameBackground` | `IBrush?` |  | Brush painted behind the window content, inside the area that ContentFrameLayer occupies. The default is null, which leaves the background of the window visible there. |  |
| `ContentFrameLayer` | `object?` |  | Decorative content drawn behind the window content. Its area is the content area below the title bar, minus the space that a Docked full-screen title bar reserves above the content, and it clips the layer. |  |
| `ContentFrameLayerOpacity` | `double` | 1.0 | Opacity of the layer behind the window content. The default is 1, fully opaque. It applies to ContentFrameLayer and to ContentFrameBackground alike, because one presenter carries both; the window content itself is not affected. |  |
| `ContentFrameLayerTemplate` | `IDataTemplate?` |  | Template used to present ContentFrameLayer. |  |
| `FullScreenTitleBar` | `object?` |  | Custom content of the full-screen title bar. When this or FullScreenTitleBarTemplate is set it replaces the default title bar in full screen. |  |
| `FullScreenTitleBarMode` | `FullScreenTitleBarMode` | FullScreenTitleBarMode.AutoHide | How the title bar is presented while the window is full screen. Defaults to AutoHide on every platform. |  |
| `FullScreenTitleBarMouseEnterDelay` | `int` | 150 | Milliseconds the pointer rests in the top trigger band before an AutoHide title bar opens. Negative values act as 0. |  |
| `FullScreenTitleBarMouseLeaveDelay` | `int` | 300 | Milliseconds between the last hold ending and an AutoHide title bar closing. Negative values act as 0. |  |
| `FullScreenTitleBarTemplate` | `IDataTemplate?` |  | Template used to present FullScreenTitleBar in the full-screen title bar. Setting only this counts as a custom full-screen title bar and replaces the default title bar in full screen. |  |
| `IsCloseCaptionButtonVisible` | `bool` | true | Whether the default title bar shows the close caption button. The default is true. |  |
| `IsFullScreenCaptionButtonVisible` | `bool` |  | Whether the default title bar shows the full-screen caption button. The default is false. The button also needs the platform to support full screen, and it runs the same operation as ToggleFullScreen. |  |
| `IsFullScreenTitleBarOpen` | `bool` |  | Whether the full-screen title bar is currently presented. Writing true or false opens or closes an AutoHide title bar; in every other state the value is coerced (always open for Pinned and Docked, always closed when not full screen or Hidden). |  |
| `IsMaximizeCaptionButtonVisible` | `bool` | true | Whether the default title bar shows the maximize caption button. The default is true. The window also forwards CanMaximize to the title bar, so this is a request rather than a guarantee. |  |
| `IsMinimizeCaptionButtonVisible` | `bool` | true | Whether the default title bar shows the minimize caption button. The default is true. The window also forwards CanMinimize to the title bar, so this is a request rather than a guarantee. |  |
| `IsMoveEnabled` | `bool` | true | Whether dragging the default title bar moves the window. The default is true. Dragging is refused while the window is full screen whatever the value, and changing the value cancels a drag in progress. |  |
| `IsPinCaptionButtonVisible` | `bool` |  | Whether the default title bar shows the pin caption button, which toggles Topmost. The default is false. The button also needs the platform to support pinning. |  |
| `IsTitleBarVisible` | `bool` | true | Whether the title bar is presented. When it is false, the default title bar, the TitleBarFrameLayer and the title bar parts of the drawn decorations are hidden, and with client-side decorations enabled the content grows into the space that the title bar would have occupied. The default is true. |  |
| `IsTitleVisible` | `bool` | true | Whether the default title bar shows the title text. The default is true. Setting false hides only the text inside the title bar; the operating system still shows the window title in the taskbar and window switching. |  |
| `LeftAddOn` | `object?` |  | Content of the left add-on area of the default title bar, meant for controls owned by the application such as buttons. It is forwarded to the title bar at template priority, so a value set directly on the title bar replaces it. |  |
| `LeftAddOnTemplate` | `IDataTemplate?` |  | Template used to present LeftAddOn in the left add-on area of the default title bar. |  |
| `Logo` | `object?` |  | Logo shown in the default title bar; LogoVisibility decides whether it appears. When this and LogoTemplate are both null, the title bar shows the Icon of this window instead, then the explicit logo of the main window and last the Icon of the main window. Nothing is shown when all of them are absent. |  |
| `LogoTemplate` | `IDataTemplate?` |  | Template used to present Logo in the default title bar. Setting it alone counts as an explicit logo, so the icon fallback of Logo does not apply. |  |
| `LogoVisibility` | `WindowTitleBarLogoVisibility` | WindowTitleBarLogoVisibility.Auto | When the default title bar shows the logo. The default is Auto, which shows the logo when one is set, except on macOS when the title bar has no visible title. Always shows it whenever a logo or logo template is set and Never hides it. |  |
| `MediaBreakPoint` | `MediaBreakPoint` |  | Responsive breakpoint that matches the window width. Applications only read it: the framework updates it from the media query indicator of the template and raises MediaBreakPointChanged. |  |
| `OsType` | `OsType` |  | Operating system the window is styled for; the theme selects its template by it. The default is the running system, or Unknown on any other system. IOperationSystemAware.SetOsType changes it. |  |
| `OsVersion` | `Version` |  | Version of OsType. The default is Environment.OSVersion.Version; together with OsType it decides whether the drawn top border of Windows 10 is used. IOperationSystemAware.SetOsVersion changes it. |  |
| `RightAddOn` | `object?` |  | Content of the right add-on area of the default title bar, meant for controls owned by the application such as buttons. It is forwarded to the title bar at template priority, so a value set directly on the title bar replaces it. |  |
| `RightAddOnTemplate` | `IDataTemplate?` |  | Template used to present RightAddOn in the right add-on area of the default title bar. |  |
| `TitleAlignment` | `WindowTitleBarTitleAlignment` | WindowTitleBarTitleAlignment.Auto | Horizontal placement of the title in the default title bar. The default is Auto, which follows the host operating system: WindowCenter on macOS and Left on Windows and Linux. |  |
| `TitleBarFrameBackground` | `IBrush?` |  | Background of the title bar area. It is projected onto the default title bar at template priority, so a value assigned directly on the title bar still wins, and the drawn decorations fill their title bar background with it. The default is null, which leaves the theme background of the title bar. On Linux with client-side decorations enabled, the default title bar stays transparent while it is in the title bar row, because the drawn decorations paint the background there. |  |
| `TitleBarFrameLayer` | `object?` |  | Decorative content drawn in the title bar row behind the default title bar, clipped to that row. It is shown only while IsTitleBarVisible is true. |  |
| `TitleBarFrameLayerOpacity` | `double` | 1.0 | Opacity of TitleBarFrameLayer. The default is 1, fully opaque. It does not affect the default title bar or the window content. |  |
| `TitleBarFrameLayerTemplate` | `IDataTemplate?` |  | Template used to present TitleBarFrameLayer. |  |
| `WindowFrameLayer` | `object?` |  | Decorative content drawn inside the window frame behind everything else. It covers the whole window surface including the title bar and is clipped to the corner radius of the window. While it is set, the window does not cache its content as a bitmap. |  |
| `WindowFrameLayerOpacity` | `double` | 1.0 | Opacity of WindowFrameLayer. The default is 1, fully opaque. It does not affect the window background, the title bar or the content. |  |
| `WindowFrameLayerTemplate` | `IDataTemplate?` |  | Template used to present WindowFrameLayer. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `MediaBreakPointChanged` | `MediaBreakPointChangedEventArgs` | No | Raised after the first layout pass with the breakpoint measured then, and afterwards whenever the breakpoint of the window changes. MediaBreakPoint already holds the new value when handlers run. |

### Methods

| Signature | Summary |
| --- | --- |
| `Window? GetMainWindow()` | Returns the main window of the application when it is an AtomUI Window, otherwise null. |
| `void Show(Window owner)` | Shows a non-modal window owned by owner, with the same background, frame and initial state preparation as Show. The window adopts the theme context of the owner when the owner has one and the window does not follow it already. This member hides the base member: a caller that holds the window as Avalonia.Controls.Window gets the base implementation without that preparation. |
| `Task ShowDialog(Window owner)` | Shows the window modally, owned by owner, with the same preparation as Show(owner). This member hides the base member: a caller that holds the window as Avalonia.Controls.Window gets the base implementation without that preparation. |
| `Task<TResult> ShowDialog<TResult>(Window owner)` | Shows the window modally, owned by owner, with the same preparation as Show(owner). This member hides the base member: a caller that holds the window as Avalonia.Controls.Window gets the base implementation without that preparation. |
| `void ToggleFullScreen()` | Enters full screen, or leaves it and restores the window state from before full screen. Shares the window operation and its capability check with the full-screen caption button, so it does nothing while maximized. |

### Inherited members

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
