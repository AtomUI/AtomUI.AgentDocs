# MenuFlyoutPresenter

> Presents the items of a MenuFlyout as the menu of its popup. The theme wraps the items in an arrow decorated box and a scroll host, and limits the height of the popup to DisplayPageSize item rows while IsScrollEnabled is true. The flyout that creates the presenter relays its arrow, motion and scrolling settings to it; the presenter relays motion, size type, page size and the overlay popup switch to its menu items.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)
- Name conflicts: `T:Avalonia.Controls.MenuFlyoutPresenter`

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `ArrowPosition` | `ArrowPosition` |  | Gets or sets the edge of the popup box that carries the indicator arrow and, for the edge-aligned values, the end of the edge it sits toward. The value moves only the arrow; where the popup lies next to its target is up to the host. The theme forwards the value to the ArrowDecoratedBox of the template, and the hosting flyout relays its own arrow position here. Without a value, the default that the arrow decorated box gives the property applies. |  |
| `DisplayPageSize` | `int` | 10 | Gets or sets the number of item rows the popup shows before it scrolls. While IsScrollEnabled is true, the height of the popup is limited to this many rows of ItemHeight plus the vertical padding. The value is relayed to every MenuItem container. Without a value, the default that Menu, the owner of the property, gives it applies. |  |
| `IsArrowVisible` | `bool` |  | Gets or sets whether the popup shows its indicator arrow. The theme forwards the value to the ArrowDecoratedBox of the template: while it is false, the arrow is not laid out and the outline of a bordered box leaves it out. The hosting flyout relays its effective arrow visibility here. Without a value, the default that the arrow decorated box gives the property applies. |  |
| `IsMotionEnabled` | `bool` |  | Gets or sets whether motion is enabled for the popup. The theme forwards the value to the scroll host of the template, the presenter relays it to every MenuItem container, and the hosting flyout relays its own value here. Without a value, the EnableMotion token of the theme applies. |  |
| `IsScrollEnabled` | `bool` |  | Gets or sets whether the popup scrolls. The theme forwards the value to the scroll host of the template, and the hosting flyout relays its own value here. While it is true, the height of the popup is limited to DisplayPageSize item rows plus the padding; while it is false, the popup has no height limit. |  |
| `MenuFlyout` | `MenuFlyout?` |  | The flyout that created this presenter, or null. A flyout assigns itself here when it creates the presenter. |  |
| `ShouldUseOverlayPopup` | `bool` | true | Gets or sets the overlay popup switch of the menu. The presenter does not read the value itself: it is relayed to every MenuItem container, and the hosting flyout relays its own value here. Without a value, the default that Menu, the owner of the property, gives it applies. |  |
| `SizeType` | `CustomizableSizeType` |  | Gets or sets the size type of the menu. The presenter does not read the value itself; it is relayed to every MenuItem container. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `MenuItemClicked` | `FlyoutMenuItemClickedEventArgs` | No | Raised when the click of a MenuItem reaches the presenter. The sender is the presenter and Item is the clicked item. The event bubbles up from the presenter; the hosting flyout forwards it unchanged. |

### Methods

| Signature | Summary |
| --- | --- |
| `IBrush? GetMaskBackground()` | Returns the background of the arrow decorated box of the template, for the shadow mask, or null before the template is applied, when the template has no arrow decorated box, or when the box has no background. |
| `Rect GetMaskBounds()` | Returns the mask bounds that the arrow decorated box of the template reports, translated into the coordinate space of the presenter, for the shadow mask. Returns Bounds of the presenter before the template is applied or when the template has no arrow decorated box. |
| `CornerRadius GetMaskCornerRadius()` | Returns the corner radius of the arrow decorated box of the template, for the shadow mask. Returns a corner radius of 0 before the template is applied or when the template has no arrow decorated box. |

### Inherited members

- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `ItemsControl 12.2.1`: `DisplayMemberBinding`, `ItemContainerTheme`, `ItemCount`, `ItemTemplate`, `ItemsPanel`, `ItemsSource`
- Inherited from `MenuBase 12.2.1`: `IsOpen`, `Closed`, `Opened`
- Inherited from `SelectingItemsControl 12.2.1`: `AutoScrollToSelectedItem`, `IsSelected`, `IsTextSearchEnabled`, `SelectedIndex`, `SelectedItem`, `SelectedValue`, `SelectedValueBinding`, `WrapSelection`, `IsSelectedChanged`, `SelectionChanged`
- Inherited from `TemplatedControl 12.2.1`: `Background`, `BackgroundSizing`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `FontFamily`, `FontFeatures`, `FontSize`, `FontStretch`, `FontStyle`, `FontVariations`, `FontWeight`, `Foreground`, `IsTemplateFocusTarget`, `LetterSpacing`, `Padding`, `Template`, `TemplateApplied`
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

### ArrowPosition

| Member | Value | Summary |
| --- | --- | --- |
| `Bottom` | 0 | The arrow sits in the middle of the bottom edge. |
| `Right` | 1 | The arrow sits in the middle of the right edge. |
| `Left` | 2 | The arrow sits in the middle of the left edge. |
| `Top` | 3 | The arrow sits in the middle of the top edge. |
| `TopEdgeAlignedLeft` | 4 | The arrow sits on the top edge, toward its left end; the box lies below the target, with the left edges aligned. |
| `TopEdgeAlignedRight` | 5 | The arrow sits on the top edge, toward its right end; the box lies below the target, with the right edges aligned. |
| `BottomEdgeAlignedLeft` | 6 | The arrow sits on the bottom edge, toward its left end; the box lies above the target, with the left edges aligned. |
| `BottomEdgeAlignedRight` | 7 | The arrow sits on the bottom edge, toward its right end; the box lies above the target, with the right edges aligned. |
| `LeftEdgeAlignedTop` | 8 | The arrow sits on the left edge, toward its top end; the box lies to the right of the target, with the top edges aligned. |
| `LeftEdgeAlignedBottom` | 9 | The arrow sits on the left edge, toward its bottom end; the box lies to the right of the target, with the bottom edges aligned. |
| `RightEdgeAlignedTop` | 10 | The arrow sits on the right edge, toward its top end; the box lies to the left of the target, with the top edges aligned. |
| `RightEdgeAlignedBottom` | 11 | The arrow sits on the right edge, toward its bottom end; the box lies to the left of the target, with the bottom edges aligned. |

## Theming and Styling

### Pseudo-classes

- `:disabled` 
- `:empty` 
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:pointerover` 
- `:singleitem` 

### Customization boundary

[Semantic structure](./semantic-en.md)
