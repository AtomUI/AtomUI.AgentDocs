# DropdownButton

> A button that opens the MenuFlyout set as DropdownFlyout when the user hovers over it, clicks it or focuses it, as selected by TriggerType. Its placement, arrow, motion and popup settings are forwarded to that flyout, and a click on one of its items raises MenuItemClicked.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `CloseMotion` | `AbstractMotion?` |  | Motion played when the dropdown flyout closes. The value is forwarded to the flyout, which plays it only while IsMotionEnabled is true. Without a close motion the flyout is removed at once. The theme sets it to PopupMotionDefaults.DropdownClose. |  |
| `DropdownFlyout` | `MenuFlyout?` |  | The menu flyout that the trigger opens for this button. While the button is attached to the visual tree, the flyout takes its motion, placement, arrow and popup settings from the properties of this button. Leave it null to keep the button from opening a menu. When the value changes or the button detaches, the previous flyout is closed and its bindings to this button are removed. |  |
| `IsArrowVisible` | `bool` | false | Draws an arrow on the flyout that points at the button. The value is forwarded to the flyout, which draws the arrow only when Placement, PlacementAnchor and PlacementGravity allow one. The default is false. |  |
| `IsPointAtCenter` | `bool` |  | Moves the flyout so that its arrow points at the center of the button. The value is forwarded to the flyout and has an effect only while the flyout draws an arrow. |  |
| `IsPopupMatchSelectWidth` | `bool` |  | Makes the flyout at least as wide as the button. The name follows IsPopupMatchSelectWidth of the other popup controls such as AbstractSelect. The default is false. |  |
| `IsPopupPinnedOpen` | `bool` |  | Keeps the dropdown flyout open. While it is true, the flyout ignores light-dismiss close requests, and setting it while the button is attached opens the flyout without delay. Setting it to false cancels an open that is still queued. The Gallery uses it to keep the popup.* semantic parts of a preview highlighted. |  |
| `IsShowOpenIndicator` | `bool` | true | Shows the OpenIndicator icon in the button. The default is true. |  |
| `MarginToAnchor` | `double` |  | The gap between the flyout and the button, in device-independent pixels. The value is forwarded to the flyout. The theme supplies the MarginToAnchor token of the dropdown button; without it the value is 0. |  |
| `MouseEnterDelay` | `int` | 200 | The time, in milliseconds, that the pointer must rest on the button before the flyout opens. 0 opens the flyout at once. It takes effect with the hover trigger. The default is 200. |  |
| `MouseLeaveDelay` | `int` | 200 | The time, in milliseconds, between the pointer leaving the button and the flyout closing. 0 closes the flyout at once. It takes effect with the hover trigger. The default is 200. |  |
| `OpenIndicator` | `PathIcon?` |  | The icon that marks the button as one that opens a menu. It is visible only while IsShowOpenIndicator is true. When it is left unset, the button sets it to DownOutlined when the button is initialized. |  |
| `OpenMotion` | `AbstractMotion?` |  | Motion played when the dropdown flyout opens. The value is forwarded to the flyout. The theme sets it to PopupMotionDefaults.DropdownOpen; without a value the flyout falls back to the popover open motion. |  |
| `Placement` | `PlacementMode` | PlacementMode.BottomEdgeAlignedLeft | The position of the flyout relative to the button. An explicit left or right placement names a physical edge. The default value is BottomEdgeAlignedLeft and aligns to reading start. |  |
| `PlacementAnchor` | `PopupAnchor` |  | The point on the button at which the flyout is anchored. The value is forwarded to the flyout. |  |
| `PlacementGravity` | `PopupGravity` |  | The direction in which the flyout extends from its anchor point on the button. The value is forwarded to the flyout. |  |
| `ShouldUseOverlayPopup` | `bool` | true | Shows the flyout in the overlay layer of the button's window instead of a native popup window. The value is forwarded to the flyout. The default is true. |  |
| `TriggerType` | `FlyoutTriggerType` | FlyoutTriggerType.Click | The user action that opens the flyout: hovering the button, clicking it or giving it focus. Only the click trigger lets a click outside the flyout close it. The default is Click. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `MenuItemClicked` | `FlyoutMenuItemClickedEventArgs` | No | Raised when an item of the dropdown flyout is clicked. The event bubbles up from the button, and Item holds the clicked item. |

### Inherited members

- Inherited from [Button](../button/index-en.md): `ButtonType`, `Color`, `ContentPadding`, `EffectiveBorderThickness`, `EffectiveCornerRadius`, `EffectiveIconVisible`, `Icon`, `IconHeight`, `IconPlacement`, `IconWidth`, `IsDanger`, `IsGhost`, `IsInteractionEffectEnabled`, `IsLoading`, `IsMotionEnabled`, `LoadingIndicatorTemplate`, `Shape`, `SizeType`, `Variant`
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

### FlyoutTriggerType

| Member | Value | Summary |
| --- | --- | --- |
| `Hover` | 0 | Opens the flyout after the pointer has rested on the anchor for the enter delay of the control, and closes it after the pointer has left the anchor and the flyout for its leave delay. |
| `Click` | 1 | A button toggles the flyout on its Click event. Other anchors toggle it on pointer press or when the focused anchor receives Enter or Space. A click outside the flyout closes it. |
| `Focus` | 2 | Opens the flyout when the anchor receives focus or is pressed while the flyout is closed, and closes it when focus leaves the anchor and the flyout. A pointer press outside the flyout closes it at once. |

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

### FlyoutTriggerType

| Member | Value | Summary |
| --- | --- | --- |
| `Hover` | 0 | Opens the flyout after the pointer has rested on the anchor for the enter delay of the control, and closes it after the pointer has left the anchor and the flyout for its leave delay. |
| `Click` | 1 | A button toggles the flyout on its Click event. Other anchors toggle it on pointer press or when the focused anchor receives Enter or Space. A click outside the flyout closes it. |
| `Focus` | 2 | Opens the flyout when the anchor receives focus or is pressed while the flyout is closed, and closes it when focus leaves the anchor and the flyout. A pointer press outside the flyout closes it at once. |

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
| `item` | semantic-item | T:AtomUI.Theme.Styling.DropdownButtonItemStyle | T:AtomUI.Desktop.Controls.MenuItem | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `itemContent` | semantic-item-content | T:AtomUI.Theme.Styling.DropdownButtonItemContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `itemIcon` | semantic-item-icon | T:AtomUI.Theme.Styling.DropdownButtonItemIconStyle | T:AtomUI.Controls.IconPresenter@6.3.3 |  |  | ✓ | ✓ |  | `6.2.0` |
| `itemTitle` | semantic-item-title | T:AtomUI.Theme.Styling.DropdownButtonItemTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.DropdownButtonPopupRootStyle | T:AtomUI.Desktop.Controls.ArrowDecoratedBox |  |  | ✓ | ✓ |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
