# SeparatorRail

> Draws a single Separator rail line segment. Two instances (start and end) are arranged around the title by AbstractSeparator; each instance renders one horizontal or vertical line across its own bounds, honoring the separator variant (solid, dotted, dashed) and render scale.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Controls`
- C#: `AtomUI.Controls.Commons`
- AXAML: `https://atomui.net/common-controls` (`atom.commons`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `LineColor` | `IBrush?` |  | Brush that paints this rail. The separator's template binds the value to its own LineColor; an explicit null leaves the rail unpainted. |  |
| `LineWidth` | `double` | 1 | Design thickness of the line in DIPs, 1 by default. The rail scales it by the render scaling before drawing. The separator's template binds the value to its own LineWidth. |  |
| `Orientation` | `Orientation` |  | Direction of the line: across the width when Horizontal, the default, and down the height when Vertical, each at the center of the bounds. The separator's template binds the value to its own Orientation. |  |
| `Variant` | `SeparatorVariant` | SeparatorVariant.Solid | Line style of the rail, Solid by default. The separator's template binds the value to its own Variant. |  |

### Inherited members

- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

### SeparatorVariant

| Member | Value | Summary |
| --- | --- | --- |
| `Solid` | 0 | A continuous line. |
| `Dotted` | 1 | A line of dots: dashes of 1 and gaps of 1. |
| `Dashed` | 2 | A line of dashes: dashes of 4 and gaps of 2. |

### HorizontalAlignment

| Member | Value | Summary |
| --- | --- | --- |
| `Stretch` | 0 | The control stretches to fill the width of the parent control. |
| `Left` | 1 | The control aligns itself to the left of the parent control. |
| `Center` | 2 | The control centers itself in the parent control. |
| `Right` | 3 | The control aligns itself to the right of the parent control. |

### Orientation

| Member | Value | Summary |
| --- | --- | --- |
| `Horizontal` | 0 | Horizontal orientation. |
| `Vertical` | 1 | Vertical orientation. |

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

### SeparatorVariant

| Member | Value | Summary |
| --- | --- | --- |
| `Solid` | 0 | A continuous line. |
| `Dotted` | 1 | A line of dots: dashes of 1 and gaps of 1. |
| `Dashed` | 2 | A line of dashes: dashes of 4 and gaps of 2. |

## Theming and Styling

### Pseudo-classes

- `:disabled` 
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:pointerover`
