# ButtonSpinner

> An input frame with a handle of increase and decrease buttons at its left or right edge. The control holds no value itself: it only raises SpinEvent, and a handler of that event changes the value.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)
- Name conflicts: `T:Avalonia.Controls.ButtonSpinner`

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `ButtonSpinnerLocation` | `ButtonSpinnerLocation` | ButtonSpinnerLocation.Right | Gets or sets the edge of the input frame that holds the spinner handle. The right edge is the default. Changing the value also switches the left and right pseudo-classes of the control. |  |
| `InnerLeftContent` | `object?` |  | Gets or sets the content shown inside the input frame, to the left of the main content. The slot is hidden while this value and InnerLeftContentTemplate are both null. A PathIcon value is wrapped in the same way as for LeftAddOn. |  |
| `InnerLeftContentTemplate` | `IDataTemplate?` |  | Gets or sets the template that builds InnerLeftContent when it is not a control. |  |
| `InnerRightContent` | `object?` |  | Gets or sets the content shown inside the input frame, to the right of the main content. The slot is hidden while this value and InnerRightContentTemplate are both null. A PathIcon value is wrapped in the same way as for LeftAddOn. |  |
| `InnerRightContentTemplate` | `IDataTemplate?` |  | Gets or sets the template that builds InnerRightContent when it is not a control. |  |
| `IsButtonSpinnerFloatable` | `bool` | false | Gets or sets whether the spinner handle stays out of sight until the pointer is over the control; the default is false. The handle then slides in on hover and the content shifts aside for it. A disabled control keeps the handle in view. The property has no visible effect while IsButtonSpinnerVisible is false. |  |
| `IsButtonSpinnerVisible` | `bool` | true | Gets or sets whether the spinner handle is shown. When false, the buttons and the divider next to them are transparent and the content area reserves no room for them. Spinning by keyboard and mouse wheel does not depend on this property. |  |
| `IsMotionEnabled` | `bool` |  | Gets or sets whether the input frame and the spinner handle play their transitions, such as the frame colors and the fading of the handle. When the value is not set on the control, the theme supplies the EnableMotion token of the owning control. |  |
| `IsSpinEnabled` | `bool` | true | Gets or sets whether the increase and decrease buttons, the Up and Down keys and the mouse wheel raise SpinEvent. When false, both buttons are disabled whatever the valid spin direction allows. |  |
| `LeftAddOn` | `object?` |  | Gets or sets the content of the add-on box attached to the left of the input frame. The box is absent while this value and LeftAddOnTemplate are both null. A PathIcon value is replaced by a presenter that sizes the icon according to SizeType. |  |
| `LeftAddOnTemplate` | `IDataTemplate?` |  | Gets or sets the template that builds LeftAddOn when it is not a control. |  |
| `RightAddOn` | `object?` |  | Gets or sets the content of the add-on box attached to the right of the input frame. The box is absent while this value and RightAddOnTemplate are both null. A PathIcon value is wrapped in the same way as for LeftAddOn. |  |
| `RightAddOnTemplate` | `IDataTemplate?` |  | Gets or sets the template that builds RightAddOn when it is not a control. |  |
| `SizeType` | `CustomizableSizeType` |  | Gets or sets the preset size of the control; Middle is the default. It selects the corner radius of the frame and the handle and the size of the icons assigned to the add-on and inner content properties. |  |
| `SpinnerHandleWidth` | `double` |  | Gets or sets the width of the spinner handle in DIPs. While the handle is shown and not floatable, the frame reserves this width beside the content. When the value is not set on the control, the theme supplies the ButtonSpinner HandleWidth token. |  |
| `Status` | `InputControlStatus` |  | Gets or sets the validation state painted by the input frame; Default is the default value. Any other value recolors the frame with the colors of that state. |  |
| `StyleVariant` | `InputControlStyleVariant` |  | Gets or sets the frame style of the control; Outlined is the default. The input frame and the spinner handle both follow it. |  |

### Inherited members

- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `ContentControl 12.2.1`: `Content`, `ContentTemplate`, `HorizontalContentAlignment`, `VerticalContentAlignment`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `TemplatedControl 12.2.1`: `Background`, `BackgroundSizing`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `FontFamily`, `FontFeatures`, `FontSize`, `FontStretch`, `FontStyle`, `FontVariations`, `FontWeight`, `Foreground`, `IsTemplateFocusTarget`, `LetterSpacing`, `Padding`, `Template`, `TemplateApplied`
- Inherited from `Spinner 12.2.1`: `ValidSpinDirection`, `Spin`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

### ButtonSpinnerLocation

| Member | Value | Summary |
| --- | --- | --- |
| `Left` | 0 | The spinner handle is placed at the left edge of the control. |
| `Right` | 1 | The spinner handle is placed at the right edge of the control. This is the default. |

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

### InputControlStatus

| Member | Value | Summary |
| --- | --- | --- |
| `Default` | 0 | The frame is painted without a validation state. |
| `Warning` | 1 | The frame is painted in the warning colors. |
| `Error` | 2 | The frame is painted in the error colors. |

### InputControlStyleVariant

| Member | Value | Summary |
| --- | --- | --- |
| `Outlined` | 0 | A border on all four edges. This is the default. |
| `Filled` | 1 | A filled background without a visible border. A transparent border keeps the control as high as Outlined. |
| `Borderless` | 2 | No border is drawn. |
| `Underlined` | 3 | A border on the bottom edge only. |

### ValidSpinDirections

| Member | Value | Summary |
| --- | --- | --- |
| `None` | 0 | Can not increase nor decrease. |
| `Increase` | 1 | Can increase. |
| `Decrease` | 2 | Can decrease. |

## Theming and Styling

### Pseudo-classes

- `:disabled` 
- `:empty` 
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:left` Pseudo-class of a ButtonSpinner while its ButtonSpinnerLocation is Left.
- `:pointerover` 
- `:right` Pseudo-class of a ButtonSpinner while its ButtonSpinnerLocation is Right.

### Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `actions` | semantic-actions | T:AtomUI.Theme.Styling.ButtonSpinnerActionsStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 |  |  |  |  |  | `6.2.0` |
| `content` | semantic-content | T:AtomUI.Theme.Styling.ButtonSpinnerContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `decreaseButton` | semantic-decrease-button | T:AtomUI.Theme.Styling.ButtonSpinnerDecreaseButtonStyle | T:AtomUI.Desktop.Controls.IconButton |  |  |  |  |  | `6.2.0` |
| `increaseButton` | semantic-increase-button | T:AtomUI.Theme.Styling.ButtonSpinnerIncreaseButtonStyle | T:AtomUI.Desktop.Controls.IconButton |  |  |  |  |  | `6.2.0` |
| `innerLeftContent` | semantic-inner-left-content | T:AtomUI.Theme.Styling.ButtonSpinnerInnerLeftContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `innerRightContent` | semantic-inner-right-content | T:AtomUI.Theme.Styling.ButtonSpinnerInnerRightContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
