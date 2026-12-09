# Tour

> A guided tour that leads through a list of steps. Each step points at a target control: a mask dims the surrounding area, leaves the target uncovered and shows a card next to it. The steps are the content of the control or come from StepsSource, and IsOpen controls whether the tour is shown.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `CloseIcon` | `IIconTemplate?` |  | The icon of the close button in the step card. The theme sets the CloseOutlined icon. |  |
| `CurrentIndex` | `int` |  | The index of the current step in Steps, or -1 when there are no steps. While the tour is open, setting it shows that step, and the navigation of the step card changes it. The tour returns to the first step when it closes. Any other value outside the steps throws ArgumentOutOfRangeException while the tour is open. |  |
| `CustomActions` | `ItemCollection` |  | Controls that the step card shows in its footer in front of the built-in navigation buttons. Each item must be a Control. An item that implements ITourAction receives this tour through its NotifyAttached method before it is shown. |  |
| `GapOffsetX` | `double` | 6 | The horizontal distance between the target of the current step and the edge of the mask cutout around it, in device-independent units. For a step placed to the left or right of its target it also sets the gap between the popup and the target. |  |
| `GapOffsetY` | `double` | 6 | The vertical distance between the target of the current step and the edge of the mask cutout around it, in device-independent units. For a step placed above or below its target it also sets the gap between the popup and the target. |  |
| `GapRadius` | `double` | 2 | The corner radius of the mask cutout around the target of the current step, in device-independent units. |  |
| `Indicator` | `TourIndicator?` |  | The control that shows the position of the current step. When no indicator is set when the control is initialized, a DefaultTourIndicator is created. The tour keeps the step count, the active index, the style and the motion switch of the indicator in sync with its own state. |  |
| `IsArrowVisible` | `bool` | true | Whether the popup shows an arrow that points at the target of the current step. A step overrides it with IsArrowVisible; a step that has no target shows no arrow. |  |
| `IsDisabledInteraction` | `bool` |  | Not evaluated. Neither the tour nor its themes read this value, so setting it changes no behavior. |  |
| `IsMotionEnabled` | `bool` |  | Whether changes are animated, such as the mask cutout moving to the target of the next step. The value is passed on to the step cards and the indicator. The theme sets it from the EnableMotion token. |  |
| `IsOpen` | `bool` |  | Whether the tour is shown. true opens it at CurrentIndex and false closes it and returns to the first step. The property is two-way by default, so a binding is updated when the tour closes itself. Nothing is shown while Steps is empty, and false is reverted while IsPopupPinnedOpen is true. |  |
| `IsPointAtCenter` | `bool` | false | Default for the IsPointAtCenter of steps that do not set their own value. The tour passes the value on to the step cards; nothing in the tour evaluates it. |  |
| `IsPopupPinnedOpen` | `bool` |  | Keeps the tour open so that its popup can be inspected, as Gallery semantic previews do. While it is true, the tour opens when the control is loaded or when the property becomes true, and neither setting IsOpen to false, HideTour nor the close button closes it. Detaching the control from the visual tree still closes the tour. |  |
| `IsScrollIntoView` | `bool` | true | Default for the IsScrollIntoView of steps that do not set their own value. The tour passes the value on to the step cards; nothing in the tour evaluates it. |  |
| `IsShowMask` | `bool` | true | Whether the mask covers the area around the target of the current step. A step overrides it with IsShowMask. Without the mask the popup is still shown. |  |
| `ItemTemplate` | `IDataTemplate?` |  | Template that builds the content of the step card for a step item that is a plain data object. The data context is the step item. A TourStep carries its own content and does not use the template. |  |
| `MaskColor` | `IBrush?` |  | The brush that paints the mask. A step overrides it with MaskColor. The theme sets the ColorBgMask token; a null value leaves the mask layer without a brush. |  |
| `Placement` | `TourPlacementMode` |  | Where the popup is placed relative to the target of a step. It is the default for every step; a step overrides it with Placement. A step that has no target is placed with Center. The theme sets Bottom. |  |
| `StepCount` | `int` |  | The number of steps in Steps. It is read-only and is passed on to the Indicator. |  |
| `Steps` | `ItemCollection` |  | The steps of the tour, set as the content of the control or in code. Put TourStep instances here or any object that implements ITourStepOption. Assigning StepsSource replaces the content of this collection. |  |
| `StepsSource` | `IEnumerable<ITourStepOption>?` |  | The steps of the tour as data. Assigning it closes the tour, replaces the content of Steps with the items of the source and returns to the first step; null leaves no steps. Items that are plain data objects are presented with ItemTemplate. |  |
| `StyleType` | `TourStyleType` |  | The visual style of the tour. A step overrides it with StyleType. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `CrossRootsChanged` | `EventArgs` | No | Raised when a cross-root host appears or disappears, for example when a preview window opens, closes or its surface becomes ready. |

### Methods

| Signature | Summary |
| --- | --- |
| `IReadOnlyList<Visual> GetCrossRoots()` | Returns the mask layer while it is visible, or an empty list otherwise. The layer is the shared tour layer of the visual layer manager of the top level, which lies outside the visual tree of this control; an open tour attaches it as its logical child so that semantic styles reach it. The semantic preview follows this list to refresh when the tour opens or closes. |
| `void HideTour()` | Closes the tour: it hides the mask layer, closes the popup, sets IsOpen to false and returns to the first step. It does nothing while IsPopupPinnedOpen is true or when the tour is not open. |
| `void ResetState()` | Closes the tour and returns to the first step: sets IsOpen to false and CurrentIndex to 0, or to -1 when Steps is empty. It is called when StepsSource changes. |
| `void ShowTour()` | Opens the tour at CurrentIndex: it shows the mask layer, sets IsOpen to true and opens the popup. It does nothing when the tour is already open, when Steps is empty or when the template has not been applied. An index outside the steps is reset to 0. |

### Inherited members

- Inherited from `Animatable 12.2.1`: `Transitions`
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
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:pointerover` 

### Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `popup.actions` | semantic-popup-actions | T:AtomUI.Theme.Styling.TourPopupActionsStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.close` | semantic-popup-close | T:AtomUI.Theme.Styling.TourPopupCloseStyle | T:Avalonia.Controls.Button@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.cover` | semantic-popup-cover | T:AtomUI.Theme.Styling.TourPopupCoverStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |
| `popup.description` | semantic-popup-description | T:AtomUI.Theme.Styling.TourPopupDescriptionStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |
| `popup.footer` | semantic-popup-footer | T:AtomUI.Theme.Styling.TourPopupFooterStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.header` | semantic-popup-header | T:AtomUI.Theme.Styling.TourPopupHeaderStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.indicator` | semantic-popup-indicator | T:AtomUI.Theme.Styling.TourPopupIndicatorStyle | T:Avalonia.Controls.Shapes.Ellipse@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.indicators` | semantic-popup-indicators | T:AtomUI.Theme.Styling.TourPopupIndicatorsStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |
| `popup.mask` | semantic-popup-mask | T:AtomUI.Theme.Styling.TourPopupMaskStyle | T:Avalonia.Controls.Control@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.TourPopupRootStyle | T:AtomUI.Desktop.Controls.ArrowDecoratedBox |  |  | ✓ |  |  | `6.2.0` |
| `popup.section` | semantic-container | T:AtomUI.Theme.Styling.TourPopupSectionStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.title` | semantic-popup-title | T:AtomUI.Theme.Styling.TourPopupTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
