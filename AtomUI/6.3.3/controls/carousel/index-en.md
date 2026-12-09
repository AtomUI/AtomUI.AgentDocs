# Carousel

> A desktop carousel that shows one item per page and changes the page through autoplay, the previous/next buttons, the pagination indicator or a pointer swipe. AbstractCarousel owns the paging and autoplay rules. This class decides which of these input methods are available and where the buttons and the indicator are placed.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)
- Name conflicts: `T:Avalonia.Controls.Carousel`

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `AutoPlaySpeed` | `TimeSpan` |  | Gets or sets how long each page stays on screen during autoplay. The value is shared with AutoPlaySpeed. The default is 3 seconds. A value of zero or less keeps autoplay from running. The timer applies a change immediately, also while autoplay runs. The theme forwards the value to the pagination indicator, and the autoplay progress animation on the current page takes as long. |  |
| `IsAutoPlay` | `bool` |  | Gets or sets whether the carousel advances to the next page by itself. The value is shared with IsAutoPlay. The default is false. Autoplay runs while the control is attached, enabled, visible, and active in the foreground, there are at least two pages and nothing pauses it, independently of IsMotionEnabled. In this class a tracked swipe and a minimized host window keep it from running until the swipe ends or the window is restored. |  |
| `IsInfinite` | `bool` |  | Gets or sets whether the carousel loops. The value is shared with IsInfinite. The default is true. While true, moving past the last page continues with the first page and moving before the first page continues with the last page. While false, Next and Previous stop at the last and first page, and so do the buttons and the swipe gesture. While IsShowNavButtons is true, the buttons are shown on every page. |  |
| `IsMotionEnabled` | `bool` |  | Gets or sets whether transition animations run on the carousel. The value is shared with IsMotionEnabled. The theme sets it from the EnableMotion token of the carousel tokens and forwards it to the pagination indicator. A value set on the carousel overrides the token; clearing it returns to the token. While false, page changes switch immediately without slide or fade transitions while IsAutoPlay continues advancing on schedule. |  |
| `IsShowNavButtons` | `bool` | false | Gets or sets whether the previous/next buttons are shown; one click moves one page. The default is false. While IsInfinite is false, the previous button is hidden on the first page and the next button on the last page; while it is true, both are shown on every page. |  |
| `IsShowPagination` | `bool` | true | Gets or sets whether the pagination indicator is shown. The default is true. |  |
| `IsShowTransitionProgress` | `bool` | false | Gets or sets whether the pagination indicator shows the autoplay progress on the current page. The default is false. The progress shows only while the autoplay timer runs, so it also needs IsAutoPlay to be true. One progress run takes AutoPlaySpeed. |  |
| `IsSwipeEnabled` | `bool` |  | Gets or sets whether a drag with the pointer changes the page. The value is shared with IsSwipeEnabled. The default is false. While true, a drag that starts outside the previous/next buttons and the pagination indicator and covers at least 30 device-independent pixels along the page axis, more than along the other axis, moves one page: dragging left, or up when the axis is vertical, goes to the next page, and the other way goes to the previous page. The axis follows PaginationPosition. Autoplay does not run while the carousel tracks the drag, and the carousel shows the drag-move cursor. |  |
| `PageInEasing` | `Easing` |  | Gets or sets the easing of the incoming page in the page transition. The theme sets the value to CubicEaseOut; clearing a local value returns to it. The carousel writes the value into the transition when it builds or reconfigures the transition: when the template is applied and when TransitionEffect or PaginationPosition changes. |  |
| `PageOutEasing` | `Easing` |  | Gets or sets the easing of the outgoing page in the page transition. The theme sets the value to CubicEaseOut; clearing a local value returns to it. The carousel writes the value into the transition when it builds or reconfigures the transition: when the template is applied and when TransitionEffect or PaginationPosition changes. |  |
| `PageTransition` | `IPageTransition?` |  | Gets or sets the transition that the default items panel plays when the current page changes, or null to use the transition built from TransitionEffect. The carousel acts on null when the template is applied. Duration, easings and the slide axis are applied as described for PageTransitionDuration. A transition assigned here stays in place until TransitionEffect changes. |  |
| `PageTransitionDuration` | `TimeSpan` |  | Gets or sets how long the page transition takes. The theme sets the value from the MotionDurationSlow token of the carousel tokens; clearing a local value returns to the token. The carousel writes the value into the transition when it builds or reconfigures the transition: when the template is applied and when TransitionEffect or PaginationPosition changes. |  |
| `PaginationPosition` | `CarouselPaginationPosition` | CarouselPaginationPosition.Bottom | Gets or sets the edge of the carousel on which the pagination indicator is placed. The default is Bottom. The previous/next buttons sit at the ends of the same axis: left and right for Top and Bottom, top and bottom for Left and Right. The value also selects the axis of the swipe gesture and of the Scroll transition. |  |
| `TransitionEffect` | `CarouselTransitionEffect` |  | Gets or sets which page transition the carousel builds when PageTransition is null. The default is Scroll. A change builds a new transition and replaces the current one, also one that was assigned to PageTransition. |  |

### Methods

| Signature | Summary |
| --- | --- |
| `void Next()` | Moves to the next page and reports a programmatic change as the origin, in the same way as Next. The carousel wraps to the first page while IsInfinite is true, and otherwise stays on the last page. Nothing happens while there are no items. |
| `void Previous()` | Moves to the previous page and reports a programmatic change as the origin, in the same way as Previous. The carousel wraps to the last page while IsInfinite is true, and otherwise stays on the first page. Nothing happens while there are no items. |

### Inherited members

- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `ItemsControl 12.2.1`: `DisplayMemberBinding`, `ItemContainerTheme`, `ItemCount`, `ItemTemplate`, `ItemsPanel`, `ItemsSource`
- Inherited from `SelectingItemsControl 12.2.1`: `AutoScrollToSelectedItem`, `IsSelected`, `IsTextSearchEnabled`, `SelectedIndex`, `SelectedItem`, `SelectedValue`, `SelectedValueBinding`, `WrapSelection`, `IsSelectedChanged`, `SelectionChanged`
- Inherited from `TemplatedControl 12.2.1`: `Background`, `BackgroundSizing`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `FontFamily`, `FontFeatures`, `FontSize`, `FontStretch`, `FontStyle`, `FontVariations`, `FontWeight`, `Foreground`, `IsTemplateFocusTarget`, `LetterSpacing`, `Padding`, `Template`, `TemplateApplied`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

### CarouselPaginationPosition

| Member | Value | Summary |
| --- | --- | --- |
| `Top` | 0 | Pagination indicator on the top edge of the carousel. |
| `Bottom` | 1 | Pagination indicator on the bottom edge of the carousel. This is the default. |
| `Left` | 2 | Pagination indicator on the left edge of the carousel. |
| `Right` | 3 | Pagination indicator on the right edge of the carousel. |

### CarouselTransitionEffect

| Member | Value | Summary |
| --- | --- | --- |
| `Scroll` | 0 | The pages slide in and out: horizontally when the pagination indicator is on the top or bottom edge, and vertically when it is on the left or right edge. This is the default. |
| `Fade` | 1 | The outgoing page fades out while the incoming page fades in. |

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

### Customization boundary

[Semantic structure](./semantic-en.md)
