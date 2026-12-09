# TourStep

> One step of a Tour: a popup card with a title, a cover, a description and a close button, plus the options that tell the Tour which control to point at and how to show this step. Put instances into Tour.Steps, or give the Tour other ITourStepOption items and it creates a step for each of them. A step is visible only while it is the current step. A null option makes the step use the value of the Tour. The Tour copies its value into every step option that is still null when the Tour is initialized and whenever its steps change, so the step then holds that copy instead of null.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `CloseIcon` | `PathIcon?` |  | Icon shown by the close button in the header of the step; null shows the button without an icon. The Tour passes its own CloseIcon template down to the step, and the step builds this value from it each time that template changes, which replaces a value set here. |  |
| `Cover` | `object?` |  | Content shown at the top of the body of the step, above the description; null shows no cover. |  |
| `CoverTemplate` | `IDataTemplate?` |  | Template that builds the cover from Cover. null (the default) presents the cover without an explicit template. |  |
| `Description` | `object?` |  | Content shown in the body of the step, below the cover; null shows no description. |  |
| `DescriptionTemplate` | `IDataTemplate?` |  | Template that builds the description from Description. null (the default) presents the description without an explicit template. |  |
| `IsArrowVisible` | `bool?` |  | Overrides IsArrowVisible for this step: whether the popup shows an arrow while this step is current. null (the default) uses the value of the Tour. A step without a Target never shows an arrow. |  |
| `IsPointAtCenter` | `bool?` |  | Per-step value of IsPointAtCenter. null (the default) uses the value of the Tour, which the tour copies into its steps. No code evaluates the value of a single step at present. |  |
| `IsScrollIntoView` | `bool?` |  | Per-step value of IsScrollIntoView. null (the default) uses the value of the Tour, which the tour copies into its steps. No code evaluates the value of a single step at present. |  |
| `IsShowMask` | `bool?` |  | Overrides IsShowMask for this step: whether the mask is shown while this step is current. null (the default) uses the value of the Tour. |  |
| `MaskColor` | `IBrush?` |  | Overrides MaskColor for this step: the color of the mask while this step is current. null (the default) uses the value of the Tour, which the theme binds to the ColorBgMask token. Unlike the other options, the Tour does not copy its value into the step. |  |
| `Placement` | `TourPlacementMode?` |  | Overrides Placement for this step: the position of the popup relative to Target while this step is current. null (the default) uses the value of the Tour. A step without a target is centered, whatever this value is. |  |
| `StyleType` | `TourStyleType?` |  | Overrides StyleType for this step: the visual style of the popup while this step is current. null (the default) uses the value of the Tour. |  |
| `Target` | `Control?` |  | Control this step points at while it is current: the popup is placed next to it and the mask leaves it uncovered. null (the default) shows the step as a centered popup without an arrow, whatever Placement and IsArrowVisible are set to. |  |
| `Title` | `object?` |  | Content shown in the header of the step, to the left of the close button; null shows no title. |  |
| `TitleTemplate` | `IDataTemplate?` |  | Template that builds the title from Title. null (the default) presents the title without an explicit template. |  |

### Inherited members

- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `ContentControl 12.2.1`: `Content`, `ContentTemplate`, `HorizontalContentAlignment`, `VerticalContentAlignment`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `TemplatedControl 12.2.1`: `Background`, `BackgroundSizing`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `FontFamily`, `FontFeatures`, `FontSize`, `FontStretch`, `FontStyle`, `FontVariations`, `FontWeight`, `Foreground`, `IsTemplateFocusTarget`, `LetterSpacing`, `Padding`, `Template`, `TemplateApplied`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

### TourPlacementMode

| Member | Value | Summary |
| --- | --- | --- |
| `Center` | 0 | The popup is centered over the target. |
| `Left` | 1 | The popup is placed to the left of the target. |
| `LeftTop` | 2 | The popup is placed to the left of the target, with its top edge aligned to the target's top edge. |
| `LeftBottom` | 3 | The popup is placed to the left of the target, with its bottom edge aligned to the target's bottom edge. |
| `Right` | 4 | The popup is placed to the right of the target. |
| `RightTop` | 5 | The popup is placed to the right of the target, with its top edge aligned to the target's top edge. |
| `RightBottom` | 6 | The popup is placed to the right of the target, with its bottom edge aligned to the target's bottom edge. |
| `Top` | 7 | The popup is placed above the target. |
| `TopLeft` | 8 | The popup is placed above the target, with its left edge aligned to the target's left edge. |
| `TopRight` | 9 | The popup is placed above the target, with its right edge aligned to the target's right edge. |
| `Bottom` | 10 | The popup is placed below the target. |
| `BottomLeft` | 11 | The popup is placed below the target, with its left edge aligned to the target's left edge. |
| `BottomRight` | 12 | The popup is placed below the target, with its right edge aligned to the target's right edge. |

### TourStyleType

| Member | Value | Summary |
| --- | --- | --- |
| `Default` | 0 | The standard look: the step card uses the elevated background color of the theme. |
| `Primary` | 1 | The emphasized look: the step card uses the primary color as its background and light text, and the indicator and the buttons of the card follow that color. |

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

### Customization boundary

[Semantic structure](./semantic-en.md)
