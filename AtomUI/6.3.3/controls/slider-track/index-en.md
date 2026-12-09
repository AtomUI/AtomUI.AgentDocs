# SliderTrack

> The track of a Slider, created by the template of the slider as PART_Track. It owns the groove, the filled segments, the marks and one thumb per handle, lays them out along the rail, and maps positions and drag distances on the rail to values.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `DeferThumbDrag` | `bool` |  | While set, the track does not apply the drag of a thumb while it moves. It keeps the latest drag event and applies it once when the drag completes or when this property is cleared. It has no effect while IgnoreThumbDrag is set. |  |
| `DisabledHandles` | `IReadOnlyList<bool>?` |  | For each handle, whether it is disabled: entry i belongs to handle i. A disabled handle gets a disabled thumb that the track does not drag, and the drag of the whole range does not start while any handle is disabled. The default, null, disables no handle. |  |
| `FontFamily` | `FontFamily` |  | Identifies the MarkLabelFontFamily property. |  |
| `FontSize` | `double` |  | Identifies the MarkLabelFontSize property. |  |
| `IgnoreThumbDrag` | `bool` |  | While set, the track ignores the drag events of its thumbs and leaves Value and RangeValues untouched. The Slider sets it on the track of its template and handles the drag of a thumb itself. |  |
| `IsDirectionReversed` | `bool` |  | While set, the rail runs the other way round: Maximum lies at the left end of a horizontal rail and at the top end of a vertical one. Pointer positions, drag distances, thumbs, filled segments and marks all follow. |  |
| `IsDraggableTrack` | `bool` |  | While set, a pointer drag that starts on the filled range between the outer handles, not on a thumb, moves every handle together. It takes effect only while IsRangeMode is set with at least two handles, none of which is disabled. |  |
| `IsIncluded` | `bool` |  | Whether the filled part of the track is shown: the container behind the filled segments, the segments themselves, and the included state of the marks that lie inside the selected range. The groove and the marks stay visible while it is cleared. |  |
| `IsRangeMode` | `bool` |  | While set, the track shows one thumb per entry of RangeValues and a filled segment between adjacent thumbs. While cleared, it shows one thumb at Value and one segment from Minimum to it. |  |
| `MarkLabelBrush` | `IBrush?` |  | The brush that paints the mark labels. The theme of the track supplies the ColorText token, and the ColorTextDisabled token while the track is disabled. null leaves the labels unpainted, except for a mark that sets its own LabelBrush while the track is enabled. |  |
| `MarkLabelFontFamily` | `FontFamily` |  | The font family of the mark labels. The theme of the slider forwards the FontFamily of the slider to it, and a change re-measures the labels and the track. |  |
| `MarkLabelFontSize` | `double` |  | The font size of the mark labels. The theme of the slider forwards the FontSize of the slider to it, and a change re-measures the labels and the track. |  |
| `Marks` | `List<SliderMark>?` |  | The marks that are drawn on the rail: one dot at the value of each entry, with the label of the entry below the rail on a horizontal track and to the right of the rail on a vertical one. The largest label enlarges the measured size of the track across the rail. null or an empty list draws none of them. |  |
| `Maximum` | `double` |  | The largest value the track places on the rail. Pointer positions and drag distances are scaled to the range from Minimum to here. |  |
| `Minimum` | `double` |  | The smallest value the track places on the rail. Pointer positions and drag distances are scaled to the range from here to Maximum. |  |
| `Orientation` | `Orientation` |  | The direction of the rail. While horizontal, values grow from left to right; while vertical, from bottom to top, unless IsDirectionReversed is set. It also selects the :horizontal or :vertical pseudo-class of the track. |  |
| `RangeValues` | `IReadOnlyList<double>?` |  | The values of the handles, in ascending order, while IsRangeMode is set. Every entry places one thumb, and a filled segment runs between each pair of adjacent entries. While IsRangeMode is cleared, Value is used instead. |  |
| `TrackBarBrush` | `IBrush?` |  | The brush of each filled segment of the track. The theme supplies the TrackBg token, and the TrackHoverBg token while the slider is hovered. null leaves the segments unpainted. |  |
| `TrackGrooveBrush` | `IBrush?` |  | The brush of the groove, the full-length rail behind the filled segments, which stays visible while IsIncluded is cleared. The theme supplies the RailBg token, and the RailHoverBg token while the slider is hovered. null leaves the groove unpainted. No property of the Slider is forwarded to it, so a style that selects the track sets it. |  |
| `TracksBrush` | `IBrush?` |  | The brush of the container behind the filled segments, which is shown only while IsIncluded is set. The container spans from the first handle to the last one while IsRangeMode is set, and from Minimum to Value otherwise. TrackBarBrush paints the segments themselves. null leaves the container unpainted. |  |
| `Value` | `double` |  | The value of the only thumb and the end of the filled part while IsRangeMode is cleared. While IsRangeMode is set, RangeValues places the thumbs and the filled part instead, and this property is only the fallback for a handle that has no entry. |  |

### Methods

| Signature | Summary |
| --- | --- |
| `bool HitTest(Point point)` | Reports whether a pointer position lies within the bounds of the track. SliderTrack no longer self-draws its rail/track visuals, so it has no draw list for the compositor to hit test against. Report the whole bounds as the hit target so pointer input still routes through the track exactly as it did when the rail was self-drawn. |
| `double ValueFromDistance(double horizontal, double vertical)` | Converts a drag distance into the change of value it stands for on the rail. |

### Inherited members

- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `TemplatedControl 12.2.1`: `Background`, `BackgroundSizing`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `FontFeatures`, `FontStretch`, `FontStyle`, `FontVariations`, `FontWeight`, `Foreground`, `IsTemplateFocusTarget`, `LetterSpacing`, `Padding`, `Template`, `TemplateApplied`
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
- `:horizontal` The :horizontal pseudo-class, set by Slider, SliderTrack and Steps while their Orientation is horizontal.
- `:pointerover` 
- `:vertical` The :vertical pseudo-class, set by Slider, SliderTrack and Steps while their Orientation is vertical.
