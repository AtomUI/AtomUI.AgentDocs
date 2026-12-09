# TabStripItem

> One tab of a tab strip or tab control. The strip creates an instance for each item of its items source, or accepts a TabStripItem that is used directly as an item as its own container. For an item that implements ITabItemData, the strip copies the values of the item onto the tab. The tab is not a token owner: the content it hosts keeps the token owner inherited from its host.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)
- Name conflicts: `T:Avalonia.Controls.Primitives.TabStripItem`

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `CloseButtonOpacity` | `double` |  | Opacity applied to the tab close button in the template, driven by auto-hide and pointer-over state. |  |
| `CloseIcon` | `PathIcon?` |  | Icon of the close button, shown only while IsClosable is true. While the tab is closable, null falls back to the default CloseOutlined icon. For an item that implements ITabItemData, the strip copies the close icon of the item onto the tab unless a value is set on the tab. |  |
| `IsAutoHideCloseButton` | `bool` |  | Whether the close button of a closable tab stays transparent until the pointer is over the tab; while transparent it still takes its place and receives clicks. It has no effect while IsClosable is false. The default is false, which paints the button as soon as the tab is closable. For an item that implements ITabItemData, the strip copies the value of the item onto the tab unless a value is set on the tab. |  |
| `IsClosable` | `bool` |  | Whether the tab shows a close button at the end of its label. Clicking the button asks the owning strip to close the tab. The default is false. For an item that implements ITabItemData, the strip copies the value of the item onto the tab unless a value is set on the tab. |  |
| `Shape` | `TabSharp` |  | The shape of the tab, which decides the control theme of the tab. The owning strip sets it when it creates the tab. A change of a tab that is attached to a logical tree applies the theme of the new shape. |  |
| `SizeType` | `SizeType` |  | The preset size of the tab; the theme derives its padding from the value. The owning strip binds the tab to its own SizeType when it prepares the tab, so the size is set on the strip, not on the tab. |  |
| `TabStripPlacement` | `Dock?` |  | Where the tab strip that owns this tab is placed. The owning strip copies its own TabStripPlacement onto the tab when it prepares the tab, so the setter is internal. The theme selects horizontal or vertical margins and padding from the value. |  |

### Inherited members

- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `ContentControl 12.2.1`: `Content`, `ContentTemplate`, `HorizontalContentAlignment`, `VerticalContentAlignment`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `ListBoxItem 12.2.1`: `IsSelected`
- Inherited from `TabStripItem 12.2.1`: `Icon`, `IconTemplate`
- Inherited from `TemplatedControl 12.2.1`: `Background`, `BackgroundSizing`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `FontFamily`, `FontFeatures`, `FontSize`, `FontStretch`, `FontStyle`, `FontVariations`, `FontWeight`, `Foreground`, `IsTemplateFocusTarget`, `LetterSpacing`, `Padding`, `Template`, `TemplateApplied`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

### TabSharp

| Member | Value | Summary |
| --- | --- | --- |
| `Line` | 0 | The tab shape of TabStrip and TabControl. A TabStripItem with this shape uses the TabStripItemTheme control theme. |
| `Card` | 1 | The tab shape of CardTabStrip and CardTabControl. A TabStripItem with this shape uses the CardTabStripItemTheme control theme. |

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
- `:pressed` 
- `:selected` 

### Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `close` | semantic-close | T:AtomUI.Theme.Styling.TabStripItemCloseStyle | T:AtomUI.Desktop.Controls.IconButton | single |  |  |  |  | `6.2.0` |
| `icon` | semantic-icon | T:AtomUI.Theme.Styling.TabStripItemIconStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | single |  |  |  |  | `6.2.0` |
| `label` | semantic-label | T:AtomUI.Theme.Styling.TabStripItemLabelStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | single |  |  |  |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
