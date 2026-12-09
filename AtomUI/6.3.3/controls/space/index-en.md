# Space

> Arranges its children with the layout of AbstractSpace, takes the gaps between items and lines from the size preset, optionally places a separator between adjacent items and paints a background and border behind them. It has no template: Render paints the background and border.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `Background` | `IBrush?` |  | Fill painted inside the border behind the items, or null to paint no fill. The default is null. |  |
| `BorderBrush` | `IBrush?` |  | Stroke of the border drawn along the edge of the control, or null to draw no border. The default is null. |  |
| `BorderDashArray` | `IReadOnlyList<double>?` |  | Dash pattern of the border stroke, as alternating dash and gap lengths. null or an empty list draws a solid border. While a pattern is set, the border is drawn as one stroke whose width is the top value of BorderThickness. The default is null. |  |
| `BorderDashOffset` | `double` |  | Offset into the dash pattern of BorderDashArray at which the border stroke starts. It has no effect while the border is solid. The default is 0. |  |
| `BorderThickness` | `Thickness` |  | Width of the border on each edge, in device-independent pixels. The items are laid out inside the border: the measured size grows by it on every edge. The default is 0. |  |
| `CornerRadius` | `CornerRadius` |  | Radius of each corner of the border and of the background inside it, in device-independent pixels. The default is 0. |  |
| `Padding` | `Thickness` |  | Insets the layout area of the items from the inner edge of the border; the measured size grows by it on every edge. Use ItemSpacing and LineSpacing for the gaps between items and between lines. The default is 0. |  |
| `SizeType` | `CustomizableSizeType` | CustomizableSizeType.Small | Size preset that selects the gap between items and between lines. Small, Middle and Large bind ItemSpacing and LineSpacing to the matching gap token; Custom applies no preset but keeps them bound to the small gap token, so set both properties directly to get other gaps. The bindings have template priority: a value set directly on the control wins, a style setter does not. The default is Small. |  |
| `SplitTemplate` | `ITemplate<Control>?` |  | Template for the separators between adjacent children, or null to omit them. One control is built from it for each gap between two adjacent children and SpaceSeparatorStyle applies to every separator. The default is null. |  |

### Inherited members

- Inherited from `AbstractSpace 6.3.3`: `IsWrap`, `ItemHeight`, `ItemSpacing`, `ItemWidth`, `ItemsAlignment`, `Justify`, `LineSpacing`, `Orientation`
- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

### CustomizableSizeType

| Member | Value | Summary |
| --- | --- | --- |
| `Large` | 0 | The large preset. |
| `Middle` | 1 | The middle preset. |
| `Small` | 2 | The small preset. |
| `Custom` | 3 | No preset. The control uses the sizes the application sets on it. A size that the application does not set falls back to the middle preset or stays unchanged, depending on the control. |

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

### SpaceItemsAlignment

| Member | Value | Summary |
| --- | --- | --- |
| `Start` | 0 | Each item is placed at the start of its line along the cross axis: at the top of a row, or at the left of a column. |
| `Center` | 1 | Each item is centered along the cross axis of its line. |
| `End` | 2 | Each item is placed at the end of its line along the cross axis: at the bottom of a row, or at the right of a column. |

### SpaceJustify

| Member | Value | Summary |
| --- | --- | --- |
| `Start` | 0 | Items are packed at the start of the line. |
| `End` | 1 | Items are packed at the end of the line. |
| `Center` | 2 | Items are packed at the center of the line. |
| `Between` | 3 | The remaining space is split evenly between adjacent items; a single item behaves as Start. |
| `Around` | 4 | Every item gets the same remaining space on both sides, so the outer gaps are half of the inner gaps. |
| `Evenly` | 5 | The remaining space is split evenly between adjacent items and the line edges. |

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
| `item` | semantic-item | T:AtomUI.Theme.Styling.SpaceItemStyle | T:Avalonia.Controls.Control@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `separator` | semantic-separator | T:AtomUI.Theme.Styling.SpaceSeparatorStyle | T:Avalonia.Controls.Control@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
