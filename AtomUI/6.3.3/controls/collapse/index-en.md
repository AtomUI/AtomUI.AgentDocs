# Collapse

> A list of collapsible panels in the Ant Design style. Each item is shown by a CollapseItem that has a header, an expand icon and a content area, and is expanded while it is selected.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `ExpandIconPosition` | `CollapseExpandIconPosition` |  | Selects on which side of the title the expand icon of a panel is placed. The value is set on the control and forwarded to every CollapseItem. The default is Start. |  |
| `IsAccordion` | `bool` |  | Whether the panels work as an accordion, so that at most one panel is expanded at a time. The default is false, which allows several panels to be expanded at once. |  |
| `IsBorderless` | `bool` |  | Whether the panels are drawn without a border: the content area is painted with the header background instead of the content background, and no separator line is drawn between the header and the content of a panel. The separator line between adjacent panels stays. |  |
| `IsGhostStyle` | `bool` |  | Whether the panels are drawn in the ghost style: the header and the content area get no fill, and the separator lines between adjacent panels and between the header and the content of a panel are omitted. |  |
| `IsMotionEnabled` | `bool` |  | Whether the expand and collapse motion of the panel content areas is enabled. The value is set on the control and forwarded to every CollapseItem, which also passes it to its expand icon. |  |
| `ItemContentPadding` | `Thickness` |  | Padding between the border and the content of every panel body. The value is set on the control and forwarded to every CollapseItem. |  |
| `ItemHeaderPadding` | `Thickness` |  | Padding between the border and the content of every panel header, which holds the expand icon, the title and the add-on content. The value is set on the control and forwarded to every CollapseItem. |  |
| `SizeType` | `CustomizableSizeType` |  | Size preset of the panels. The value is set on the control and forwarded to every CollapseItem, where it selects the tokens for the header font size and line height, the expand icon margin and the default paddings of the header and the content. Custom is treated like Middle. |  |
| `TriggerType` | `CollapseTriggerType` |  | Selects which part of a panel header toggles the panel. The value is set on the control and forwarded to every CollapseItem. The default is Header. |  |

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

### CollapseExpandIconPosition

| Member | Value | Summary |
| --- | --- | --- |
| `Start` | 0 | Before the title, at the start of the header. |
| `End` | 1 | After the title and the add-on content, at the end of the header. |

### CollapseTriggerType

| Member | Value | Summary |
| --- | --- | --- |
| `Header` | 0 | A click anywhere on the header toggles the panel, and keyboard focus lands on the header. |
| `Icon` | 1 | Only the expand icon toggles the panel: a click on the rest of the header does nothing, and keyboard focus lands on the expand icon. |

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
| `body` | semantic-body | T:AtomUI.Theme.Styling.CollapseBodyStyle | T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3 | multiple |  |  | ✓ |  | `6.2.0` |
| `header` | semantic-header | T:AtomUI.Theme.Styling.CollapseHeaderStyle | T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3 | multiple |  |  | ✓ |  | `6.2.0` |
| `icon` | semantic-icon | T:AtomUI.Theme.Styling.CollapseIconStyle | T:AtomUI.Desktop.Controls.IconButton | multiple |  |  | ✓ |  | `6.2.0` |
| `title` | semantic-title | T:AtomUI.Theme.Styling.CollapseTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
