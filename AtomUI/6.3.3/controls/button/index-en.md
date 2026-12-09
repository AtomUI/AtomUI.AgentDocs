# Button

> The button of the desktop library. On top of AbstractButton it adds the visual kind (ButtonType), the shape of the frame (Shape), the ghost, danger and loading looks, a size step (SizeType) and the placement, size and padding of the icon and of the content. An explicit Color and Variant replace what the kind resolves to. The button plays a wave animation when it is released while IsWaveSpiritEnabled allows it, and it takes part in a compact Space, which adjusts its corner radius to its place in the group.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)
- Name conflicts: `T:Avalonia.Controls.Button`

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `ButtonType` | `ButtonType` |  | Visual kind of the button, one of the ButtonType values. While Color or Variant is null, the value decides both through ResolveFallbackColorAndVariant; a button that sets both is painted with those instead. |  |
| `Color` | `ButtonColor?` |  | Color scheme of the button, or null to derive it. The value is used only while Variant is also set; otherwise ResolveFallbackColorAndVariant decides the color from ButtonType and IsDanger. |  |
| `ContentPadding` | `Thickness` |  | Padding between the frame and the content of a button that shows content. The default theme sets it from the content padding of the SizeType and copies it into Padding; a value set here applies to every size. It is ignored for an icon-only button and for a Circle button, which pad with the icon-only padding and the circle padding of the theme. |  |
| `EffectiveBorderThickness` | `Thickness` |  | Effective border thickness applied by the button template frame after accounting for variant, borderless states and compact-space adjustments. |  |
| `EffectiveCornerRadius` | `CornerRadius` |  | Effective corner radius applied by the button template frame after accounting for button shape, compact-space position and any host-imposed radius. |  |
| `EffectiveIconVisible` | `bool` |  | Whether the icon slot is shown: an AtomUI Icon is set, the icon is allowed and the button is not loading. Templates bind to it instead of a three-way MultiBinding. |  |
| `Icon` | `PathIcon?` |  | Icon shown next to the content, or null for no icon. The theme shows it only while it is an AtomUI Icon and the button is not loading; it is sized with IconWidth and IconHeight and painted with the foreground. An icon without content raises the icononly pseudo-class, with which the themes apply the icon-only padding. |  |
| `IconHeight` | `double` |  | Height of Icon and of the loading icon, in device-independent pixels. The default theme sets it from the icon size of the SizeType, or from the icon-only size while an icon-only button is loading. The registered value is 0, so a theme must set the property for the icon to be seen. |  |
| `IconPlacement` | `ButtonIconPlacement` |  | Side of the content the icon is placed on, Start by default. The default theme docks Icon to the left of the content for Start and to the right for End, each with its own icon margin; it has no effect on an icon-only button. |  |
| `IconWidth` | `double` |  | Width of Icon and of the loading icon, in device-independent pixels. The default theme sets it from the icon size of the SizeType, or from the icon-only size while an icon-only button is loading. The registered value is 0, so a theme must set the property for the icon to be seen. |  |
| `IsDanger` | `bool` |  | Marks the button as destructive: it raises the danger pseudo-class, and while Color or Variant is null the button is painted in the Danger color whatever its ButtonType is. |  |
| `IsGhost` | `bool` |  | Makes the button a ghost button: its background stays transparent and it casts no shadow, whatever its color and variant. A ghost button is painted in the Outlined style even when its type or Variant resolves to Solid. |  |
| `IsInteractionEffectEnabled` | `bool` |  | Enables interaction feedback while true. It runs when a pressed button is interacted with, and only while IsMotionEnabled is also true, the button is not loading and its effective variant is Solid, Outlined or Dashed. The default theme sets it from the EnableInteractionEffect token; a value set on the button replaces that. |  |
| `IsLoading` | `bool` |  | Switches the button to its loading look: it raises the loading pseudo-class, with which the themes replace Icon with a spinning loading icon, and the wave animation is not played. The button stays enabled. |  |
| `IsMotionEnabled` | `bool` |  | Enables the motion of the button while true: the color transitions of the default theme and the wave animation that runs when the button is released. The default theme sets it from the EnableMotion token; a value set on the button replaces that. |  |
| `LoadingIndicatorTemplate` | `IDataTemplate?` |  | The template used to create the indicator while the button is loading. |  |
| `Shape` | `ButtonShape` |  | Shape of the button frame. The button never measures taller than wide. Circle measures square and Round at least one and a half times as wide as high, and both take their corner radius from the measured height; Rectangular forces square corners. The default theme pads a circle with its circle padding instead of ContentPadding. |  |
| `SizeType` | `CustomizableSizeType` |  | Size step of the button, Middle by default. The default theme takes the minimum height, font size, ContentPadding, corner radius and icon size from it; Custom sets no minimum height. The value is set on the button itself and does not inherit. |  |
| `Variant` | `ButtonVariant?` |  | Painting style of the button, or null to derive it. With Color also set the pair is used as it is; otherwise ResolveFallbackColorAndVariant decides both, and a ghost button never shows Solid because NormalizeVariant turns it into Outlined. |  |

### Inherited members

- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Button 12.2.1`: `ClickMode`, `Command`, `CommandParameter`, `Flyout`, `HotKey`, `IsCancel`, `IsDefault`, `IsPressed`, `Click`
- Inherited from `ContentControl 12.2.1`: `Content`, `ContentTemplate`, `HorizontalContentAlignment`, `VerticalContentAlignment`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `TemplatedControl 12.2.1`: `Background`, `BackgroundSizing`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `FontFamily`, `FontFeatures`, `FontSize`, `FontStretch`, `FontStyle`, `FontVariations`, `FontWeight`, `Foreground`, `IsTemplateFocusTarget`, `LetterSpacing`, `Padding`, `Template`, `TemplateApplied`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

### ButtonType

| Member | Value | Summary |
| --- | --- | --- |
| `Default` | 0 | Standard button. It is outlined and neutral, or solid and primary while Variant is Solid, and it takes the danger color while IsDanger is set. |
| `Dashed` | 1 | Button with a dashed border, drawn in the Dashed style. |
| `Primary` | 2 | Button in the Solid style with the primary color, which is the danger color while IsDanger is set. |
| `Link` | 3 | Button in the Link style: text without border or background, in the link color of the theme. |
| `Text` | 4 | Button in the Text style: text without border; the background appears only while the button is hovered or pressed. |

### CustomizableSizeType

| Member | Value | Summary |
| --- | --- | --- |
| `Large` | 0 | The large preset. |
| `Middle` | 1 | The middle preset. |
| `Small` | 2 | The small preset. |
| `Custom` | 3 | No preset. The control uses the sizes the application sets on it. A size that the application does not set falls back to the middle preset or stays unchanged, depending on the control. |

### ClickMode

| Member | Value | Summary |
| --- | --- | --- |
| `Release` | 0 | The Click event is raised when the pointer is released. |
| `Press` | 1 | The Click event is raised when the pointer is pressed. |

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

### ButtonColor

| Member | Value | Summary |
| --- | --- | --- |
| `Default` | 0 | The neutral scheme, painted with the default Tokens of the button. |
| `Primary` | 1 | Paints the button in the primary color of the theme, with the hover, active, background and border colors of the primary palette. |
| `Danger` | 2 | The error color of the theme, for a destructive action. It is the color a button falls back to while IsDanger is set. |
| `Red` | 3 | Paints the button with the palette of the Red preset primary color. |
| `Volcano` | 4 | Paints the button with the palette of the Volcano preset primary color. |
| `Orange` | 5 | Paints the button with the palette of the Orange preset primary color. |
| `Gold` | 6 | Paints the button with the palette of the Gold preset primary color. |
| `Yellow` | 7 | Paints the button with the palette of the Yellow preset primary color. |
| `Lime` | 8 | Paints the button with the palette of the Lime preset primary color. |
| `Green` | 9 | Paints the button with the palette of the Green preset primary color. |
| `Cyan` | 10 | Paints the button with the palette of the Cyan preset primary color. |
| `Blue` | 11 | Paints the button with the palette of the Blue preset primary color. |
| `GeekBlue` | 12 | Paints the button with the palette of the GeekBlue preset primary color. |
| `Purple` | 13 | Paints the button with the palette of the Purple preset primary color. |
| `Pink` | 14 | Paints the button with the palette of the Pink preset primary color. |
| `Magenta` | 15 | Paints the button with the palette of the Magenta preset primary color. Its color is the same as that of Pink, but it is a different preset. |
| `Grey` | 16 | Paints the button with the palette of the Grey preset primary color. |
| `Success` | 17 | The success color of the theme and the hover, active, background and border Tokens that belong to it. |
| `Warning` | 18 | The warning color of the theme and the hover, active, background and border Tokens that belong to it. |

### ButtonIconPlacement

| Member | Value | Summary |
| --- | --- | --- |
| `Start` | 0 | Places the icon to the left of the content. This is the default of IconPlacement. |
| `End` | 1 | Places the icon to the right of the content. |

### ButtonShape

| Member | Value | Summary |
| --- | --- | --- |
| `Default` | 0 | Keeps the size measured from the content. The corner radius is the one of the theme, which a hosting control or a compact space may adjust. |
| `Circle` | 1 | Measures square and rounds the frame into a circle whose radius follows the measured height. The padding is the circle padding of the theme instead of the content padding. |
| `Round` | 2 | Measures at least one and a half times as wide as high and rounds both ends with a radius that follows the measured height, which gives the frame the shape of a pill. |
| `Rectangular` | 3 | Keeps the size measured from the content and draws square corners, ignoring the corner radius of the theme. |

### ButtonVariant

| Member | Value | Summary |
| --- | --- | --- |
| `Outlined` | 0 | Draws the text and a solid border in the scheme color, on the default background of the button. |
| `Dashed` | 1 | Draws the same colors as Outlined, with a dashed border. |
| `Solid` | 2 | Fills the background with the base color of the scheme and draws the text in the solid text color. |
| `Filled` | 3 | Draws the text in the scheme color on the light background color of the scheme, without a border. |
| `Text` | 4 | Draws the text in the scheme color without a border. The background appears only while the button is hovered or pressed. |
| `Link` | 5 | Draws the text without a border and with a transparent background. In the neutral scheme the text takes the link color of the theme, and the design language decides whether the text is underlined at rest or on hover. |

## Theming and Styling

### Pseudo-classes

- `:danger` 
- `:dashed` Set while ButtonType is Dashed.
- `:default` Set while ButtonType is Default.
- `:disabled` 
- `:empty` 
- `:flyout-open` 
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:icononly` 
- `:link` Set while ButtonType is Link.
- `:loading` 
- `:pointerover` 
- `:pressed` 
- `:primary` Set while ButtonType is Primary.
- `:text` Set while ButtonType is Text.

### Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `content` | semantic-content | T:AtomUI.Theme.Styling.ButtonContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `icon` | semantic-icon | T:AtomUI.Theme.Styling.ButtonIconStyle | T:Avalonia.Controls.Control@12.2.1 | multiple |  |  |  |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
