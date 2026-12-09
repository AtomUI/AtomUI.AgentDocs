# TextReveal

> Reveals display text without changing its layout or accessibility semantics.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Controls`
- C#: `AtomUI.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `Delay` | `TimeSpan` | TimeSpan.Zero | The wait before the first part appears. |  |
| `Granularity` | `TextRevealGranularity` |  | The preferred grouping of text for slide and fade. |  |
| `IsMotionEnabled` | `bool` | true | Whether this control permits motion. |  |
| `Mode` | `TextRevealMode` |  | The visual treatment used during the entrance. |  |
| `MotionDuration` | `TimeSpan` | TimeSpan.FromMilliseconds(420) | The time taken by a single part of the entrance. |  |
| `RepeatOnViewportEntry` | `bool` | false | Whether the viewport trigger can replay after the text leaves completely. |  |
| `StaggerDelay` | `TimeSpan` | TimeSpan.FromMilliseconds(35) | The requested delay between parts, subject to the total stagger limit. |  |
| `Trigger` | `TextRevealTrigger` |  | When the entrance may play automatically. |  |
| `ViewportThreshold` | `double` | 0.45 | The fraction of the reachable viewport area that triggers entry. Partly visible text that stays below it while the viewport is still reveals after a short pause. |  |

### Methods

| Signature | Summary |
| --- | --- |
| `void Replay()` | Restarts the entrance if the text is already laid out, visible, and allowed to animate. |

### Inherited members

- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `TextBlock 12.2.1`: `Background`, `BaselineOffset`, `FontFamily`, `FontFeatures`, `FontSize`, `FontStretch`, `FontStyle`, `FontVariations`, `FontWeight`, `Foreground`, `Inlines`, `LetterSpacing`, `LineHeight`, `LineSpacing`, `MaxLines`, `Padding`, `Text`, `TextAlignment`, `TextDecorations`, `TextTrimming`, `TextWrapping`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

### TextRevealGranularity

| Member | Value | Summary |
| --- | --- | --- |
| `Auto` | 0 | Uses safe word or shaped cluster boundaries when available. |
| `WholeText` | 1 | Animates the entire text together. |
| `Line` | 2 | Animates one formatted line at a time. |
| `Word` | 3 | Prefers words and falls back to lines when they cannot be isolated safely. |

### TextRevealMode

| Member | Value | Summary |
| --- | --- | --- |
| `Slide` | 0 | Moves text upward and fades it in. |
| `Fade` | 1 | Fades text in at its final position. |
| `Wipe` | 2 | Reveals text with a clip moving along its flow direction. |

### TextRevealTrigger

| Member | Value | Summary |
| --- | --- | --- |
| `OnAttached` | 0 | Plays once after attachment and a visible layout. |
| `OnEnterViewport` | 1 | Waits for the text to cross the configured viewport threshold. |
| `Manual` | 2 | Plays only when explicitly replayed. |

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

### TextAlignment

| Member | Value | Summary |
| --- | --- | --- |
| `Left` | 0 | The text is left-aligned. |
| `Center` | 1 | The text is centered. |
| `Right` | 2 | The text is right-aligned. |
| `Start` | 3 | The beginning of the text is aligned to the edge of the available space. |
| `End` | 4 | The end of the text is aligned to the edge of the available space. |
| `DetectFromContent` | 5 | Text alignment is inferred from the text content. |
| `Justify` | 6 | Text is justified within the available space. |

### TextWrapping

| Member | Value | Summary |
| --- | --- | --- |
| `NoWrap` | 0 | Text should not wrap. |
| `Wrap` | 1 | Text can wrap. |
| `WrapWithOverflow` | 2 | Line-breaking occurs if the line overflows the available block width. However, a line may overflow the block width if the line breaking algorithm cannot determine a break opportunity, as in the case of a very long word. |

## Theming and Styling

### Pseudo-classes

- `:disabled` 
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:pointerover`
