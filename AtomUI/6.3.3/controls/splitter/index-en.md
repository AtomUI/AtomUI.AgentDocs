# Splitter

> Lays its children out as resizable panels separated by draggable split bars, along the axis chosen by Orientation. The size, the size limits, the collapse settings and the collapse state of a panel are attached properties that are set on the panel itself, for example SizeProperty and CollapsibleProperty.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `BorderDashArray` | `IReadOnlyList<double>?` |  | The dash pattern of the frame border stroke, as alternating dash and gap lengths in device independent units. null or an empty list paints a solid border. The pattern is visible only when BorderBrush and BorderThickness give the border a stroke. |  |
| `BorderDashOffset` | `double` |  | The distance along the frame border at which the dash pattern given by BorderDashArray starts, in the same units as the pattern. It has no effect on a solid border; the default is 0. |  |
| `Children` | `Controls` |  | The panels of the splitter, in the order in which they are arranged along the split axis. This is the content property, so the direct child elements of the splitter in XAML are added here. |  |
| `CollapseNextIcon` | `IconTemplate?` |  | Template of the icon on a split bar that collapses or expands the panel after the bar. The icon is shown only when that panel is collapsible. null, the default, uses the built-in icon, which points toward that panel. |  |
| `CollapsePreviousIcon` | `IconTemplate?` |  | Template of the icon on a split bar that collapses or expands the panel before the bar. The icon is shown only when that panel is collapsible. null, the default, uses the built-in icon, which points toward that panel. |  |
| `Collapsible` | `SplitterPanelCollapsible?` |  | Attached property with the collapse settings of a panel. It is set on the direct child elements of the splitter, in XAML as Splitter.Collapsible. null, the default, keeps the panel from being collapsed or expanded from a split bar. A panel is collapsible only while IsEnabled is true in its settings, and the split bars next to it show their collapse icons as ShowCollapsibleIcon says. |  |
| `DefaultSize` | `Dimension?` |  | Attached property for the size a panel is laid out with while SizeProperty is not set on it. It is set on the direct child elements of the splitter, in XAML as Splitter.DefaultSize, and takes the same Dimension as SizeProperty. The splitter never writes into this property, so it stays the size a panel is expanded to when no earlier size is known. A panel with neither size takes its share of the length that the other panels leave. |  |
| `HandleSize` | `double` |  | Length reserved along the split axis for the handle of each split bar, in pixels. The handle is measured with this length and with the full extent of the splitter across the split axis. The theme sets it from SplitBarHandleSize. |  |
| `IsCollapsed` | `bool` |  | Attached property that tells whether a panel is collapsed. It is set on the direct child elements of the splitter, in XAML as Splitter.IsCollapsed; the default is false. A collapsed panel is laid out with no length, which the other panels take. Setting the property collapses or expands the panel. The splitter also writes the state that results from dragging or from a collapse button into this property. Bindings are two-way by default, so a bound source receives the current state. |  |
| `IsLazy` | `bool` |  | Delays the resizing of the panels until a drag ends. With true only the dragged split bar moves while the pointer moves and the panels are resized once when the drag is completed. With false, the default, the panels are resized on every drag delta. |  |
| `IsResizable` | `bool` | true | Attached property that tells whether a panel takes part in resizing. It is set on the direct child elements of the splitter, in XAML as Splitter.IsResizable; the default is true. The split bar between two panels can be dragged, and can collapse or expand one of them, only when both panels are resizable. |  |
| `LineCornerRadius` | `CornerRadius` |  | Corner radius of the divider line and of the drag bar of every split bar. The theme sets it from the BorderRadiusXS token. |  |
| `LineThickness` | `double` |  | Thickness of the divider line and of the drag bar of every split bar, measured across the split axis: the width of a vertical drag bar and the height of a horizontal one. The theme sets it from HandleLineThickness. |  |
| `MaxSize` | `Dimension?` |  | Attached property for the largest length a panel can take. It is set on the direct child elements of the splitter, in XAML as Splitter.MaxSize, and takes the same Dimension as SizeProperty. null, the default, leaves the length unbounded. Dragging, expanding and the distribution of spare length stop at it. A value below MinSizeProperty is treated as that minimum. |  |
| `MinSize` | `Dimension?` |  | Attached property for the smallest length a panel keeps. It is set on the direct child elements of the splitter, in XAML as Splitter.MinSize, and takes the same Dimension as SizeProperty. null, the default, lets the panel shrink to zero. Dragging and expanding stop at this length; it does not keep a collapsed panel open. |  |
| `Orientation` | `Orientation` | Orientation.Vertical | Direction of the split bars, and so of the axis along which the panels are sized. Vertical, the default, places the panels side by side from left to right and sizes them by width; Horizontal stacks them from top to bottom and sizes them by height. |  |
| `Size` | `Dimension?` |  | Attached property for the size of a panel. It is set on the direct child elements of the splitter, in XAML as Splitter.Size, as a Dimension in pixels or as a percentage of the length available to the panels. null, the default, leaves the size to DefaultSizeProperty. The splitter also writes sizes into this property while it resizes the panels: in the unit of this property, or of DefaultSizeProperty when the size is not set, or in pixels. Bindings are two-way by default, so a bound source receives the current size. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `DraggerDoubleClicked` | `SplitterDraggerDoubleClickedEventArgs` | No | Raised when the drag bar of a split bar is double-clicked. The splitter itself does not react to it; the event data carries the index of the double-clicked split bar. |
| `ResizeCompleted` | `SplitterResizeEventArgs` | No | Raised when a drag of a split bar ends, after the final panel sizes have been applied. The event data carries the index of the split bar and those sizes. |
| `ResizeDelta` | `SplitterResizeEventArgs` | No | Raised for every drag delta while a split bar is dragged, before the panels are resized. The event data carries the index of the split bar and the sizes the panels would have with that delta. |
| `ResizeStarted` | `SplitterResizeEventArgs` | No | Raised when a drag of a split bar starts and the drag is accepted, before the first delta is applied. The event data carries the index of the split bar and the panel sizes at that moment. |

### Methods

| Signature | Summary |
| --- | --- |
| `SplitterPanelCollapsible? GetCollapsible(Control control)` | Gets the collapse settings attached to control, or null when none are attached. |
| `Dimension? GetDefaultSize(Control control)` | Gets the start size attached to control, or null when none is attached. |
| `bool GetIsCollapsed(Control control)` | Gets whether control is collapsed. |
| `bool GetIsResizable(Control control)` | Gets whether resizing is enabled for control. |
| `Dimension? GetMaxSize(Control control)` | Gets the largest length attached to control, or null when none is attached. |
| `Dimension? GetMinSize(Control control)` | Gets the smallest length attached to control, or null when none is attached. |
| `Dimension? GetSize(Control control)` | Gets the size attached to control, or null when none is attached. |
| `void SetCollapsible(Control control, SplitterPanelCollapsible? value)` | Attaches value as the collapse settings of control. Passing null keeps the panel from being collapsed or expanded from a split bar. |
| `void SetDefaultSize(Control control, Dimension? value)` | Attaches value as the size control starts with, or removes it with null. |
| `void SetIsCollapsed(Control control, bool value)` | Collapses control or expands it, following value. |
| `void SetIsResizable(Control control, bool value)` | Lets control take part in resizing or not, following value. |
| `void SetMaxSize(Control control, Dimension? value)` | Attaches value as the largest length of control, or removes the limit with null. |
| `void SetMinSize(Control control, Dimension? value)` | Attaches value as the smallest length of control, or removes the limit with null. |
| `void SetSize(Control control, Dimension? value)` | Attaches value as the size of control, or removes the size with null. |

### Inherited members

- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `TemplatedControl 12.2.1`: `Background`, `BackgroundSizing`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `FontFamily`, `FontFeatures`, `FontSize`, `FontStretch`, `FontStyle`, `FontVariations`, `FontWeight`, `Foreground`, `IsTemplateFocusTarget`, `LetterSpacing`, `Padding`, `Template`, `TemplateApplied`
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

### Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `dragger` | semantic-dragger | T:AtomUI.Theme.Styling.SplitterDraggerStyle | T:AtomUI.Controls.Primitives.Thumb@6.3.3 | multiple |  |  | ✓ |  | `6.2.0` |
| `panel` | semantic-panel | T:AtomUI.Theme.Styling.SplitterPanelStyle | T:Avalonia.Controls.Control@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
