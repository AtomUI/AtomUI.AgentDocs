# Slider

> A slider that lets the user pick one value, or one value per handle while IsRangeMode is set, by moving a thumb along a track. Each thumb shows a tooltip with its value, and the rail can carry marks.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)
- Name conflicts: `T:Avalonia.Controls.Slider`

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `DisabledHandles` | `IReadOnlyList<bool>?` |  | Handles that the user cannot move, one entry per handle in the order of RangeValues. A disabled handle gets a disabled thumb and is never picked by a press on the track. While a handle is disabled, the range cannot be dragged as a whole. null, the default, leaves every handle movable. |  |
| `IsDirectionReversed` | `bool` |  | Flips the direction in which the values grow along the track: the minimum then lies at the right end of a horizontal slider and at the top of a vertical one, instead of at the left end and at the bottom. The value is passed to the track by a template binding; the track mirrors the positions of the handles accordingly. |  |
| `IsDraggableTrack` | `bool` |  | In range mode, lets the user move all handles together by pressing the track and dragging. It has no effect outside range mode and while a handle is disabled. The theme does not set it, so the default is false. |  |
| `IsIncluded` | `bool` |  | Whether the strip that TracksBrush paints and the filled range segments of the track are shown, and whether marks inside the selected range are drawn as included. true by default. |  |
| `IsInteractionEffectEnabled` | `bool` |  | Whether interaction feedback is enabled. This is the IsInteractionEffectEnabled styled property that InteractionEffectAwareControlProperty defines, owned by the slider as well. The templates of the slider, of its track and of its thumbs do not read the value. |  |
| `IsMotionEnabled` | `bool` |  | Enables the transitions of the slider. While it is set, the brushes of the groove and of the filled track segments change with a transition instead of at once, and the theme of the thumb applies its motion styles. The value is passed to the track by a template binding and from there to the thumbs. When the value is cleared, the theme sets it from the EnableMotion token. |  |
| `IsRangeMode` | `bool` |  | Switches the slider to a range: RangeValues holds one value per handle and replaces Value as the value that the Form item reads and writes. |  |
| `IsSnapToTickEnabled` | `bool` |  | Rounds every value that the user picks with the keyboard or by moving a handle to the nearest tick of the grid that TickFrequency defines. A keyboard step that would stay on the same tick moves to the adjacent tick instead. When both are set, IsSnapToMarksOnly takes precedence. Values that are set directly are not rounded. |  |
| `Marks` | `List<SliderMark>?` |  | Marks that are drawn on the rail at the value of each entry, with the label of the entry beside it. A mark that lies inside the selected range is drawn as included. null, the default, and an empty list draw none. |  |
| `Orientation` | `Orientation` |  | Direction in which the track is laid out: horizontal by default. A vertical slider fills the height of its parent and aligns to the left; a horizontal one fills the width and aligns to the top. The tooltip of a thumb opens to the right of a vertical slider and above it otherwise. |  |
| `RangeValues` | `IReadOnlyList<double>?` |  | Values of the handles while IsRangeMode is set, in ascending order. Every value is clamped to the range from Minimum to Maximum, and values that are out of order are sorted when the list is assigned. null, the default, and a list with fewer than two values place the handles at Minimum. A list that contains a value that is not finite is rejected and the previous list is kept. Binds two-way by default. |  |
| `TickFrequency` | `double` |  | Distance between the ticks on the rail, in the units of Value. Ticks are drawn at Minimum, at every multiple of the distance and at Maximum, but only while IsDotsVisible is set. The default, 0, and any value that is not finite draw no ticks; with IsSnapToTickEnabled set they make every value that the user picks snap to the nearer end of the range. |  |
| `TrackBarBrush` | `IBrush?` |  | Brush of the filled track segments. The theme sets it to the TrackBg token, to TrackHoverBg while the pointer is over the slider and to TrackBgDisabled while the slider is disabled. A value that is set on the slider replaces these colors in every state; when it is cleared, the colors of the theme apply again. |  |
| `TracksBrush` | `IBrush?` |  | Brush of the strip behind the filled range segments. The strip is shown only while IsIncluded is set and spans the selected range: from the first handle to the last one while IsRangeMode is set, and from Minimum to Value otherwise. null, the default, leaves it unpainted. |  |
| `ValueFormatTemplate` | `string` | "{0:0}" | Composite format string for the value in the tooltip of a thumb; item 0 is the value. The default is {0:0}. The width of the tooltip is the width of the formatted Maximum plus ten percent, measured with the font of the slider. |  |

### Inherited members

- Inherited from `AbstractSlider 6.3.3`: `IsDotsVisible`, `IsSnapToMarksOnly`
- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `RangeBase 12.2.1`: `LargeChange`, `Maximum`, `Minimum`, `SmallChange`, `Value`, `ValueChanged`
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
- `:horizontal` The :horizontal pseudo-class, set by Slider, SliderTrack and Steps while their Orientation is horizontal.
- `:pointerover` 
- `:pressed` The :pressed pseudo-class, set for example by HyperLinkTextBlock and PaginationNavItem while their IsPressed is true.
- `:vertical` The :vertical pseudo-class, set by Slider, SliderTrack and Steps while their Orientation is vertical.

### Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `handle` | semantic-handle | T:AtomUI.Theme.Styling.SliderHandleStyle | T:AtomUI.Desktop.Controls.SliderThumb | multiple |  |  | ✓ |  | `6.2.0` |
| `rail` | semantic-rail | T:AtomUI.Theme.Styling.SliderRailStyle | T:Avalonia.Controls.Border@12.2.1 | single |  |  | ✓ |  | `6.2.0` |
| `track` | semantic-track | T:AtomUI.Theme.Styling.SliderTrackStyle | T:Avalonia.Controls.Border@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `tracks` | semantic-tracks | T:AtomUI.Theme.Styling.SliderTracksStyle | T:Avalonia.Controls.Border@12.2.1 | single |  |  | ✓ |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
