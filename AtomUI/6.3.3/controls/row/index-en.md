# Row

> A panel that lays its children out as columns on a 24-column grid, from left to right and, by default, wrapped onto further lines when they do not fit in the width of the row.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Controls`
- C#: `AtomUI.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `Align` | `RowAlign` | RowAlign.Stretch | How the columns of a line are placed in the height of that line: at the top, in the middle or at the bottom. The default, Stretch, makes every column as high as the tallest column of its line. |  |
| `AlignInfo` | `GridRowAlignInfo?` |  | The Align value per breakpoint. A breakpoint uses the value of the largest breakpoint that is configured and is not larger than it; Align is used when there is none. |  |
| `Gutter` | `GridGutter` | new GridGutter() | The spacing between the columns and between the lines, resolved for the current breakpoint. Half of the horizontal gutter is put on both sides of every column, so two columns are one full gutter apart and the content of a line that fills the row stays flush with the edges of the row. The vertical gutter is the gap between two lines. |  |
| `IsWrapped` | `bool` | true | Whether a column that does not fit in the width of its line starts a new line below the previous one, with the vertical gutter between the two lines. The default is true. With false, all columns stay on the first line even when they do not fit. |  |
| `Justify` | `RowJustify` | RowJustify.Start | How a line of columns uses the width it leaves unused: packed at the start, at the end or in the middle, or spread with gaps of equal width. SpaceBetween puts the gaps only between the columns, SpaceAround puts half a gap at both ends, and SpaceEvenly puts the same gap at both ends as between the columns. |  |
| `JustifyInfo` | `GridRowJustifyInfo?` |  | The Justify value per breakpoint. A breakpoint uses the value of the largest breakpoint that is configured and is not larger than it; Justify is used when there is none. |  |

### Inherited members

- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `Panel 12.2.1`: `Background`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

### RowAlign

| Member | Value | Summary |
| --- | --- | --- |
| `Top` | 0 | Places every column at the top of the line, with the height of its content. |
| `Middle` | 1 | Centers every column in the height of the line, with the height of its content. |
| `Bottom` | 2 | Places every column at the bottom of the line, with the height of its content. |
| `Stretch` | 3 | Gives every column the full height of its line. |

### RowJustify

| Member | Value | Summary |
| --- | --- | --- |
| `Start` | 0 | Packs the columns at the start of the line and leaves the unused width at its end. |
| `Center` | 1 | Centers the columns in the line. |
| `End` | 2 | Packs the columns at the end of the line and leaves the unused width at its start. |
| `SpaceBetween` | 3 | Keeps the first column at the start and the last at the end of the line, and spreads the unused width equally over the gaps between adjacent columns. A line with one column is treated like Start. |
| `SpaceAround` | 4 | Gives every column the same amount of width on both of its sides, so a gap between two columns is twice as wide as the unused width at the ends of the line. |
| `SpaceEvenly` | 5 | Splits the unused width into equally wide gaps, also before the first and after the last column. |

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
