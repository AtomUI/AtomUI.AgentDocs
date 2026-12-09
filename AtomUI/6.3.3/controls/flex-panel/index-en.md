# FlexPanel

> A panel that arranges child controls using CSS FlexBox principles. It organizes child items in one or more lines along a main-axis (either row or column) and provides advanced control over their sizing and layout.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Controls`
- C#: `AtomUI.Controls`
- AXAML: `https://atomui.net` (`atom`)
- Name conflicts: `T:Avalonia.Controls.FlexPanel`

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `AlignContent` | `AlignContent` | AlignContent.Stretch | Gets or sets the cross-axis alignment of lines in the FlexPanel when there is extra space. Similar to AlignItems, but for entire lines. Wrap property set to Wrap mode allows controls to be arranged on multiple lines. |  |
| `AlignItems` | `FlexAlignItems` | FlexAlignItems.Stretch | Gets or sets the cross-axis alignment of all child items inside a line of the FlexPanel. Similar to JustifyContent, but in the perpendicular direction. |  |
| `ColumnSpacing` | `double` |  | Gets or sets the minimum horizontal spacing between child items or lines, depending on main-axis direction of the FlexPanel. |  |
| `Direction` | `FlexDirection` |  | Gets or sets the direction of the FlexPanel's main-axis, determining the orientation in which child controls are laid out. |  |
| `JustifyContent` | `JustifyContent` |  | Gets or sets the main-axis alignment of child items inside a line of the FlexPanel. Typically used to distribute extra free space leftover after flexible lengths and margins have been resolved. |  |
| `RowSpacing` | `double` |  | Gets or sets the minimum vertical spacing between child items or lines, depending on main-axis direction of the FlexPanel. |  |
| `Wrap` | `FlexWrap` |  | Gets or sets the wrap mode, controlling whether the FlexPanel is single-line or multi-line. Additionally, it determines the cross-axis stacking direction for new lines. |  |

### Inherited members

- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `Panel 12.2.1`: `Background`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

### AlignContent

| Member | Value | Summary |
| --- | --- | --- |
| `FlexStart` | 0 | Lines are packed toward the start of the cross axis |
| `FlexEnd` | 1 | Lines are packed toward the end of the cross axis |
| `Center` | 2 | Lines are centered along the cross axis |
| `Stretch` | 3 | Lines are stretched to fill the cross axis |
| `SpaceBetween` | 4 | Lines are evenly distributed with first line at start, last at end |
| `SpaceAround` | 5 | Lines are evenly distributed with equal space around them |
| `SpaceEvenly` | 6 | Lines are evenly distributed with equal space between them |

### FlexWrap

| Member | Value | Summary |
| --- | --- | --- |
| `NoWrap` | 0 | All items are on one line (may overflow) |
| `Wrap` | 1 | Items wrap onto multiple lines from top to bottom in a row direction, or from left to right in a column direction. |
| `WrapReverse` | 2 | Items wrap onto multiple lines from bottom to top in a row direction, or from right to left in a column direction. |

### JustifyContent

| Member | Value | Summary |
| --- | --- | --- |
| `FlexStart` | 0 | Items are packed toward the start of the flex direction |
| `FlexEnd` | 1 | Items are packed toward the end of the flex direction |
| `Center` | 2 | Items are centered along the main axis |
| `SpaceBetween` | 3 | Items are evenly distributed with first item at start, last at end |
| `SpaceAround` | 4 | Items are evenly distributed with equal space around them |
| `SpaceEvenly` | 5 | Items are evenly distributed with equal space between them |

### FlexAlignItems

| Member | Value | Summary |
| --- | --- | --- |
| `FlexStart` | 0 | Items are aligned to the cross-axis start margin edge of the line. |
| `FlexEnd` | 1 | Items are aligned to the cross-axis end margin edge of the line. |
| `Center` | 2 | Items are aligned to the cross-axis center of the line. |
| `Stretch` | 3 | Items are stretched to fill the cross size of the line. |

### FlexDirection

| Member | Value | Summary |
| --- | --- | --- |
| `Row` | 0 | Items are placed along the horizontal axis, starting from the left |
| `RowReverse` | 1 | Items are placed along the horizontal axis, starting from the right |
| `Column` | 2 | Items are placed along the vertical axis, starting from the top |
| `ColumnReverse` | 3 | Items are placed along the vertical axis, starting from the bottom |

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
