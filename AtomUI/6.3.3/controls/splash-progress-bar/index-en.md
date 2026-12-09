# SplashProgressBar

> Progress bar of the splash. It has no template: Render paints the track and the determinate progress, while the indeterminate progress is advanced frame by frame on the render thread by a custom composition visual attached to this control, so it keeps moving while the UI thread is blocked by the commit. The Offset of a layout child cannot be animated instead: Visual.SynchronizeCompositionProperties rewrites properties such as the Offset of the composition visual of a layout element on every synchronization and removes the animations on it, so the indicator would stop at the layout origin. The composition visual can only be created and sized in code: it depends on the compositor and on the layout result that are available after attachment, which a ControlTheme cannot express.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Controls`
- C#: `AtomUI.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `CornerRadius` | `CornerRadius` |  | Corner radius of the track, of the indicator and of the moving indicator. Only the top-left corner is used. The default splash theme sets it to 2. |  |
| `IndicatorBrush` | `IBrush?` |  | Brush of the indicator: the filled part of the track while IsIndeterminate is false, and the moving indicator while it is true. The default theme sets it to the ColorPrimary Token; null paints no indicator in either mode. |  |
| `IsIndeterminate` | `bool` | true | While true, the default, an indicator loops over the track and Value is ignored; while false, the bar shows the indicator for Value. The loop runs only while the control is effectively visible and continues from the position where it stopped once the control is visible again. The default theme binds the value to IsIndeterminate. |  |
| `TrackBrush` | `IBrush?` |  | Brush of the track, the whole area of the control. The default theme sets it to the ColorFillSecondary Token; null paints no track. |  |
| `Value` | `double` |  | Completed fraction of the bar, from 0 to 1; values outside that range are clamped to it. While IsIndeterminate is false, the indicator is painted from the left edge up to this fraction of the width, as long as the value is greater than 0. The default theme binds the value to Progress. |  |

### Inherited members

- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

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

### FlowDirection

| Member | Value | Summary |
| --- | --- | --- |
| `LeftToRight` | 0 |  |
| `RightToLeft` | 1 |  |

## Theming and Styling

### Pseudo-classes

- `:disabled` 
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:pointerover`
