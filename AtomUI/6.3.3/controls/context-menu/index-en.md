# ContextMenu

> A context menu: the menu that a control attaches through its ContextMenu property. An item that is a MenuSeparatorData is shown as a MenuSeparator; every other item becomes a MenuItem. The items are shown in a Popup owned by the menu, to which the shadow and motion settings of the menu are handed.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)
- Name conflicts: `T:Avalonia.Controls.ContextMenu`

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `CloseMotion` | `AbstractMotion?` |  | Motion played when the popup of the menu closes, or null to close it without motion. The value is handed to the popup through a binding. The theme sets PopupMotionDefaults.DropdownClose. |  |
| `DisplayPageSize` | `int` | 10 | Number of item rows the popup shows at most. It takes effect only while IsScrollEnabled is true: the height of the popup is then limited to this many item heights plus the padding of the menu, and further rows are reached by scrolling. The value is bound through to every MenuItem. The theme sets 8. |  |
| `IsMotionEnabled` | `bool` |  | Enables the open and close motion of the popup of the menu. The theme sets it from the EnableMotion token of the context menu. The value is handed to the popup and bound through to every MenuItem, so the entries and their popups follow it. |  |
| `IsScrollEnabled` | `bool` |  | Whether the items are hosted in a scroll viewer. With it, a menu with more than DisplayPageSize rows is limited to that many item heights plus the padding of the menu and scrolls. Without it the popup gets no height limit from the menu and the items are shown without a scroll viewer. The value inherits, so the menu items follow the value set on the context menu. The default is true. |  |
| `MotionDuration` | `TimeSpan` |  | Duration of the open and close motion of the popup of the menu. The value is handed to the popup through a binding. The theme sets it from the MotionDurationMid token of the context menu. |  |
| `OpenMotion` | `AbstractMotion?` |  | Motion played when the popup of the menu opens, or null to open it without motion. The value is handed to the popup through a binding. The theme sets PopupMotionDefaults.DropdownOpen. |  |
| `OverlayHostShadow` | `BoxShadows` |  | Shadow around the frame of the popup of the menu while the popup is hosted in the overlay layer of the window, which is the case while ShouldUseOverlayPopup is true. The value is handed to the popup through a binding. The theme sets it from the MenuPopupShadows token of the context menu, the same value as PopupRootShadow. |  |
| `PopupRootShadow` | `BoxShadows` |  | Shadow around the frame of the popup of the menu while the popup is not hosted in the overlay layer, which is the case while ShouldUseOverlayPopup is false. The value is handed to the popup through a binding. The theme sets it from the MenuPopupShadows token of the context menu, the same value as OverlayHostShadow. |  |
| `ShouldUseOverlayPopup` | `bool` | true | Whether the popup of the menu is hosted in the overlay layer of the window (true) or outside it (false). The theme sets it to true. The value is handed to the popup and bound through to every MenuItem, which hands it to its own popup. |  |
| `SizeType` | `CustomizableSizeType` |  | Size preset of the menu items, bound through to every MenuItem the menu creates, whose theme applies the preset. Set it on the context menu: the value does not inherit. The theme of the context menu sets no value, so the default is Middle. |  |

### Inherited members

- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `ContextMenu 12.2.1`: `CustomPopupPlacementCallback`, `HorizontalOffset`, `Placement`, `PlacementAnchor`, `PlacementConstraintAdjustment`, `PlacementGravity`, `PlacementRect`, `PlacementTarget`, `VerticalOffset`, `WindowManagerAddShadowHint`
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

### PlacementMode

| Member | Value | Summary |
| --- | --- | --- |
| `Pointer` | 0 | The popup is placed at the pointer position. |
| `Bottom` | 1 | Preferred location is below the target element. |
| `Right` | 2 | Preferred location is to the right of the target element. |
| `Left` | 3 | Preferred location is to the left of the target element. |
| `Top` | 4 | Preferred location is above the target element. |
| `Center` | 5 | Preferred location is centered over the target element. |
| `AnchorAndGravity` | 6 | The popup is placed according to PlacementAnchor and PlacementGravity rules. |
| `TopEdgeAlignedLeft` | 7 | Preferred location is above the target element, with the left edge of the popup aligned with the left edge of the target element. |
| `TopEdgeAlignedRight` | 8 | Preferred location is above the target element, with the right edge of popup aligned with right edge of the target element. |
| `BottomEdgeAlignedLeft` | 9 | Preferred location is below the target element, with the left edge of popup aligned with left edge of the target element. |
| `BottomEdgeAlignedRight` | 10 | Preferred location is below the target element, with the right edge of popup aligned with right edge of the target element. |
| `LeftEdgeAlignedTop` | 11 | Preferred location is to the left of the target element, with the top edge of popup aligned with top edge of the target element. |
| `LeftEdgeAlignedBottom` | 12 | Preferred location is to the left of the target element, with the bottom edge of popup aligned with bottom edge of the target element. |
| `RightEdgeAlignedTop` | 13 | Preferred location is to the right of the target element, with the top edge of popup aligned with top edge of the target element. |
| `RightEdgeAlignedBottom` | 14 | Preferred location is to the right of the target element, with the bottom edge of popup aligned with bottom edge of the target element. |
| `Custom` | 15 | A position and repositioning behavior that is defined by the CustomPopupPlacementCallback property. |

### PopupAnchor

| Member | Value | Summary |
| --- | --- | --- |
| `None` | 0 | The center of the anchor rectangle. |
| `Top` | 1 | The top edge of the anchor rectangle. |
| `Bottom` | 2 | The bottom edge of the anchor rectangle. |
| `Left` | 4 | The left edge of the anchor rectangle. |
| `Right` | 8 | The right edge of the anchor rectangle. |
| `TopLeft` | 5 | The top-left corner of the anchor rectangle. |
| `TopRight` | 9 | The top-right corner of the anchor rectangle. |
| `BottomLeft` | 6 | The bottom-left corner of the anchor rectangle. |
| `BottomRight` | 10 | The bottom-right corner of the anchor rectangle. |
| `VerticalMask` | 3 | A mask for the vertical component flags. |
| `HorizontalMask` | 12 | A mask for the horizontal component flags. |
| `AllMask` | 15 | A mask for all flags. |

### PopupGravity

| Member | Value | Summary |
| --- | --- | --- |
| `None` | 0 | The popup will be centered over the anchor edge. |
| `Top` | 1 | The popup will be positioned above the anchor edge |
| `Bottom` | 2 | The popup will be positioned below the anchor edge |
| `Left` | 4 | The popup will be positioned to the left of the anchor edge |
| `Right` | 8 | The popup will be positioned to the right of the anchor edge |
| `TopLeft` | 5 | The popup will be positioned to the top-left of the anchor edge |
| `TopRight` | 9 | The popup will be positioned to the top-right of the anchor edge |
| `BottomLeft` | 6 | The popup will be positioned to the bottom-left of the anchor edge |
| `BottomRight` | 10 | The popup will be positioned to the bottom-right of the anchor edge |

### PopupPositionerConstraintAdjustment

| Member | Value | Summary |
| --- | --- | --- |
| `None` | 0 | Don't alter the surface position even if it is constrained on some axis, for example partially outside the edge of an output. |
| `SlideX` | 1 | Slide the surface along the x axis until it is no longer constrained. |
| `SlideY` | 2 | Slide the surface along the y axis until it is no longer constrained. |
| `FlipX` | 4 | Invert the anchor and gravity on the x axis if the surface is constrained on the x axis. |
| `FlipY` | 8 | Invert the anchor and gravity on the y axis if the surface is constrained on the y axis. |
| `ResizeX` | 16 | Horizontally resize the surface |
| `ResizeY` | 32 | Vertically resize the surface |
| `All` | 63 |  |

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
