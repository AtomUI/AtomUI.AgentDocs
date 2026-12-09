# Expander

> A panel with a header that shows or hides the content in the direction of ExpandDirection. The element that toggles the expander is selected with TriggerType.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)
- Name conflicts: `T:Avalonia.Controls.Expander`

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `AddOnContent` | `object?` |  | Extra content in the header, placed after the title. With End as icon position, the expand icon sits to its right. |  |
| `AddOnContentTemplate` | `IDataTemplate?` |  | Template used to present AddOnContent. When null, the presenter shows a control as it is and any other value as text. |  |
| `ContentPadding` | `Thickness?` |  | Padding inside the content area, between the body frame and the expanded content. When null, the padding of the SizeType preset is used. |  |
| `ExpandIcon` | `PathIcon?` |  | Icon shown by the expand icon button. null gives the built-in default, a right-pointing arrow. The button turns a quarter turn while the expander is expanded. |  |
| `ExpandIconPosition` | `ExpanderIconPosition` |  | Side of the header that holds the expand icon. When HeaderPadding is set, the margin between the icon and the title is taken from that padding instead of the theme spacing. |  |
| `HeaderPadding` | `Thickness?` |  | Padding inside the header, around the expand icon, the title and the add-on content. When null, the padding of the SizeType preset is used. A value replaces it for every size and also sets the spacing between the expand icon and the title. |  |
| `IsBorderless` | `bool` |  | Value for the look without a border: the frame border and the divider between header and content are not drawn, and the content paints the header background instead of the content background. |  |
| `IsGhostStyle` | `bool` |  | Value for the ghost look: header and content paint no background, and the frame border and the divider between header and content are not drawn. It takes precedence over IsBorderless. |  |
| `IsMotionEnabled` | `bool` |  | Value for the motion of the expander, set on the control and not inherited. While false, the content appears and disappears without the expand and collapse motion. The value is also passed to the expand icon button. The theme takes it from the EnableMotion token. |  |
| `IsShowExpandIcon` | `bool` | true | Value for showing the expand icon in the header. While false, the icon is hidden. When TriggerType is Icon, the button is the only trigger, so the hidden icon leaves setting IsExpanded as the only way to expand or collapse. |  |
| `SizeType` | `CustomizableSizeType` |  | Size preset of the expander. It selects the padding of the header and of the content and the font size and line height of the header title. Custom uses the values of Middle, and Small its font. An explicit HeaderPadding or ContentPadding replaces the padding of the preset. |  |
| `TriggerType` | `ExpanderTriggerType` |  | Element that toggles the expanded state and takes keyboard focus. With Header it is the whole header: a left mouse press anywhere on it toggles, and Enter and Space without modifiers toggle while the expander has focus. A click on the content gives the expander focus but keeps those keys off until the header is pressed again or the keyboard or code moves the focus to it. With Icon it is the expand icon button alone, and the expander itself is not a keyboard stop. |  |

### Inherited members

- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `ContentControl 12.2.1`: `Content`, `ContentTemplate`, `HorizontalContentAlignment`, `VerticalContentAlignment`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `Expander 12.2.1`: `ContentTransition`, `ExpandDirection`, `IsExpanded`, `Collapsed`, `Collapsing`, `Expanded`, `Expanding`
- Inherited from `HeaderedContentControl 12.2.1`: `Header`, `HeaderTemplate`
- Inherited from `TemplatedControl 12.2.1`: `Background`, `BackgroundSizing`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `FontFamily`, `FontFeatures`, `FontSize`, `FontStretch`, `FontStyle`, `FontVariations`, `FontWeight`, `Foreground`, `IsTemplateFocusTarget`, `LetterSpacing`, `Padding`, `Template`, `TemplateApplied`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

### ExpanderIconPosition

| Member | Value | Summary |
| --- | --- | --- |
| `Start` | 0 | Before the title. |
| `End` | 1 | After the title and the add-on content. |

### ExpanderTriggerType

| Member | Value | Summary |
| --- | --- | --- |
| `Header` | 0 | The whole header toggles the expander and is the keyboard stop of the control. |
| `Icon` | 1 | Only the expand icon button toggles the expander; the button is the keyboard stop instead of the control. |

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

### ExpandDirection

| Member | Value | Summary |
| --- | --- | --- |
| `Down` | 0 | Opens down. |
| `Up` | 1 | Opens up. |
| `Left` | 2 | Opens left. |
| `Right` | 3 | Opens right. |

## Theming and Styling

### Pseudo-classes

- `:disabled` 
- `:down` Set when the content expands downward, below the header.
- `:empty` 
- `:expanded` Set while the expander is expanded.
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:left` Set when the content expands to the left of the header.
- `:pointerover` 
- `:right` Set when the content expands to the right of the header.
- `:up` Set when the content expands upward, above the header.

### Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `body` | semantic-body | T:AtomUI.Theme.Styling.ExpanderBodyStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | optional |  |  |  |  | `6.2.0` |
| `header` | semantic-header | T:AtomUI.Theme.Styling.ExpanderHeaderStyle | T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3 |  |  |  |  |  | `6.2.0` |
| `icon` | semantic-icon | T:AtomUI.Theme.Styling.ExpanderIconStyle | T:AtomUI.Desktop.Controls.IconButton |  |  |  |  |  | `6.2.0` |
| `title` | semantic-title | T:AtomUI.Theme.Styling.ExpanderTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
