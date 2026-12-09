# CardTabControl

> A tab control with card tabs. The tabs have rounded corners on the edge away from the content, an add-tab button can be shown next to them, and each item is hosted in a card-shaped TabItem.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `CardBorderThickness` | `Thickness` |  | Border thickness applied to card tabs and the add-tab button in the card tab control template. |  |
| `EffectiveCardBorderRadius` | `CornerRadius` |  | Corner radius applied to card tabs and the add-tab button for the active tab strip placement. |  |
| `IsShowAddTabButton` | `bool` |  | Shows the add-tab button next to the tabs; the default is false. Clicking the button raises AddTabRequest; the control adds no tab itself. The button is the add semantic part and is styled with CardTabControlAddStyle. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `AddTabRequest` | `RoutedEventArgs` | No | Raised when the add-tab button is clicked. The event bubbles up and carries no data. The control does not add a tab itself; a handler adds it. |

### Inherited members

- Inherited from `AbstractTabControl 6.3.3`: `IndicatorFixedLength`, `IndicatorMode`, `IndicatorMotionMode`, `IsIndicatorLengthAnimated`, `IsSelectedItemCentered`
- Inherited from [BaseTabControl](../base-tab-control/index-en.md): `BorderDashArray`, `BorderDashOffset`, `ContentPadding`, `ContentTemplate`, `HeaderEndEdgePadding`, `HeaderEndExtraContent`, `HeaderEndExtraContentTemplate`, `HeaderStartEdgePadding`, `HeaderStartExtraContent`, `HeaderStartExtraContentTemplate`, `HorizontalContentAlignment`, `IsMotionEnabled`, `IsTabAutoHideCloseButton`, `IsTabClosable`, `IsTabReorderEnabled`, `OverflowPopupTemplate`, `SelectedContent`, `SelectedContentTemplate`, `SizeType`, `TabActivationTrigger`, `TabAlignmentCenter`, `TabAndContentGutter`, `TabStripMargin`, `TabStripPlacement`, `VerticalContentAlignment`, `Closed`, `Closing`, `TabReordered`, `TabReordering`, `CloseTab`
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

### TabActivationTrigger

| Member | Value | Summary |
| --- | --- | --- |
| `PointerReleased` | 0 | A tab is selected when the left mouse button is released on it. This is the default. |
| `PointerPressed` | 1 | A tab is selected when the left mouse button is pressed on it. |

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

### IndicatorMotionMode

| Member | Value | Summary |
| --- | --- | --- |
| `None` | 0 | Snaps the indicator directly to the new selection without motion. |
| `Slide` | 1 | Slides the indicator position smoothly to the new selection. |
| `Stretch` | 2 | Animates both indicator position and span length to match the new selection. |

### TabIndicatorMode

| Member | Value | Summary |
| --- | --- | --- |
| `Full` | 0 | The indicator spans the whole selected tab item. |
| `Content` | 1 | The indicator spans the header of the selected tab item; when the header cannot be found or has no size, it spans the whole item. |
| `Fixed` | 2 | The indicator has the length of IndicatorFixedLength and is centered on the header of the selected tab item; when the header cannot be found or has no size, it is centered on the whole item. |

### SizeType

| Member | Value | Summary |
| --- | --- | --- |
| `Large` | 0 | The large preset. |
| `Middle` | 1 | The middle preset, between the large and the small one. |
| `Small` | 2 | The small preset. |

### Dock

| Member | Value | Summary |
| --- | --- | --- |
| `Left` | 0 |  |
| `Bottom` | 1 |  |
| `Right` | 2 |  |
| `Top` | 3 |  |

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
| `add` | semantic-add | T:AtomUI.Theme.Styling.CardTabControlAddStyle | T:AtomUI.Desktop.Controls.IconButton | single |  |  |  |  | `6.2.0` |
| `content` | semantic-content | T:AtomUI.Theme.Styling.CardTabControlContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | single |  |  |  |  | `6.2.0` |
| `header` | semantic-header | T:AtomUI.Theme.Styling.CardTabControlHeaderStyle | T:Avalonia.Controls.Border@12.2.1 | single |  |  |  |  | `6.2.0` |
| `item` | semantic-item | T:AtomUI.Theme.Styling.CardTabControlItemStyle | T:AtomUI.Desktop.Controls.TabItem | multiple |  |  | ✓ |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
