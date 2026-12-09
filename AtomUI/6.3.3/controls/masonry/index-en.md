# Masonry

> A masonry (waterfall) layout control that organizes children of uneven heights into columns using stable-column assignments by default, with classic shortest-column reflow available through LayoutStrategy.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `Column` | `int?` |  | Defines the attached Masonry.Column property, which pins a child to a specific column. A null value (the default) delegates automatic placement to LayoutStrategy. |  |
| `ColumnCount` | `int` |  | Gets or sets the fixed number of columns. When greater than zero, Masonry uses a fixed column count. When less than or equal to zero, Masonry computes the effective column count from MinColumnWidth, MaxColumnCount and the available width. Defaults to 0 (container adaptive). |  |
| `ColumnGap` | `double` | 16d | Gets or sets the horizontal gap between columns. Negative, NaN and infinite values are normalized to a valid non-negative value in the effective state. Defaults to 16. |  |
| `ColumnInfo` | `ResponsiveInt?` |  | Gets or sets the responsive column count. When the current breakpoint is configured, this value takes precedence over ColumnCount. |  |
| `Gutter` | `ResponsiveGutter?` |  | Gets or sets the responsive horizontal and vertical gutter. When the current breakpoint is configured, this value takes precedence over ColumnGap and RowGap. |  |
| `LayoutStrategy` | `MasonryLayoutStrategy` | MasonryLayoutStrategy.StableColumns | Gets or sets the strategy used to assign automatic items to columns. The default StableColumns keeps existing items in their columns while the effective column count is unchanged. Reflow recomputes automatic assignments from the current shortest column on each layout calculation. |  |
| `MaxColumnCount` | `int` | 4 | Gets or sets the upper bound for the adaptive column count to prevent runaway column counts on wide screens. Defaults to 4. |  |
| `MinColumnWidth` | `double` | 320d | Gets or sets the target minimum width of a single column used by the container-adaptive column count computation. Defaults to 320. |  |
| `RowGap` | `double` | 16d | Gets or sets the vertical gap between rows. Negative, NaN and infinite values are normalized to a valid non-negative value in the effective state. Defaults to 16. |  |
| `Span` | `MasonryItemSpan` | MasonryItemSpan.Auto | Defines the attached Masonry.Span property, which controls how a child occupies columns. Defaults to Auto. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `LayoutChanged` | `MasonryLayoutChangedEventArgs` | No | Raised when the effective column assignment of children changes. The event only notifies column assignment changes, not pixel-level arrange rectangles, and is dispatched outside of the Avalonia layout pass to prevent re-entrancy. |

### Methods

| Signature | Summary |
| --- | --- |
| `int? GetColumn(Control element)` | Gets the value of the attached Masonry.Column property. |
| `MasonryItemSpan GetSpan(Control element)` | Gets the value of the attached Masonry.Span property. |
| `void SetColumn(Control element, int? value)` | Sets the value of the attached Masonry.Column property. |
| `void SetSpan(Control element, MasonryItemSpan value)` | Sets the value of the attached Masonry.Span property. |

### Inherited members

- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `ItemsControl 12.2.1`: `DisplayMemberBinding`, `ItemContainerTheme`, `ItemCount`, `ItemTemplate`, `ItemsPanel`, `ItemsSource`
- Inherited from `TemplatedControl 12.2.1`: `Background`, `BackgroundSizing`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `FontFamily`, `FontFeatures`, `FontSize`, `FontStretch`, `FontStyle`, `FontVariations`, `FontWeight`, `Foreground`, `IsTemplateFocusTarget`, `LetterSpacing`, `Padding`, `Template`, `TemplateApplied`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

### MasonryItemSpan

| Member | Value | Summary |
| --- | --- | --- |
| `Auto` | 0 | The item occupies a single column. It is placed into the column assigned via Masonry.Column when that is set, otherwise into the current shortest column, where StableColumns keeps the item container while the effective column count stays unchanged. This is the default behavior. |
| `Full` | 1 | The item occupies the full Masonry width. It is arranged after the current tallest column and advances every column height to its bottom, breaking the masonry flow rhythm. |

### MasonryLayoutStrategy

| Member | Value | Summary |
| --- | --- | --- |
| `StableColumns` | 0 | Assigns automatic items by shortest column for the first arranged layout, then keeps existing item containers in their committed columns while the effective column count stays unchanged. New item containers are placed in the current shortest column. |
| `Reflow` | 1 | Recomputes every automatic item from the current shortest column on each layout calculation. |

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

## Theming and Styling

### Pseudo-classes

- `:disabled` 
- `:empty` 
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:pointerover` 
- `:singleitem` 

### Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `item` | semantic-item | T:AtomUI.Theme.Styling.MasonryItemStyle | T:Avalonia.Controls.Control@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
