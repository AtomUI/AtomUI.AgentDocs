# FloatButtonGroup

> A group of float buttons. With Trigger set to Default, the group is a plain list of the buttons in Children; otherwise a trigger button opens and closes them as a menu. When its parent resolves to a scoped overlay layer, the group positions itself in that layer from Placement and the float offsets.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `BoxShadow` | `BoxShadows` |  | Gets or sets the shadow drawn under the list of items. Unset means no shadow, except for a square group, whose theme sets it from the FloatButtonShadows Token of the floating button. |  |
| `ButtonType` | `FloatButtonType` |  | Gets or sets the visual type of the trigger button, which selects its icon color and background in the normal, hovered and pressed states. Unset means Default. |  |
| `Children` | `Controls` |  | Gets the items of the group. Once the template is applied, changes of this collection are forwarded to the list of items in the template. Each float button added to the collection follows the Shape and IsMotionEnabled of the group. A reset of the collection is not supported once the template is applied and throws NotSupportedException. |  |
| `CloseIcon` | `PathIcon?` |  | Gets or sets the icon that the trigger button shows while the menu is open. When no icon is set when the group is initialized, a default close icon is substituted. |  |
| `FloatOffsetX` | `double` |  | Gets or sets the horizontal offset, in device-independent pixels, of the group from the position chosen by Placement. A positive value moves the group right, or left when the placement is Right, TopRight or BottomRight; a negative value moves it the other way. Unset means 0, which is no offset. |  |
| `FloatOffsetY` | `double` |  | Gets or sets the vertical offset, in device-independent pixels, of the group from the position chosen by Placement. A positive value moves the group down, or up when the placement is Bottom, BottomLeft or BottomRight; a negative value moves it the other way. Unset means 0, which is no offset. |  |
| `Icon` | `PathIcon?` |  | Gets or sets the icon of the trigger button. It applies when Trigger is Click or Hover; while the menu is open the trigger shows CloseIcon instead. When no icon is set when the group is initialized, a default file icon is substituted. Setting it to null afterwards leaves the trigger without an icon. |  |
| `IsMotionEnabled` | `bool` |  | Gets or sets whether the menu of the group animates when it opens and closes. Each float button added to Children is bound to this value as well. When unset, the theme sets it from the EnableMotion Token of the float button group. |  |
| `IsOpen` | `bool` |  | Gets or sets whether the menu of the group is open. It applies when Trigger is Click or Hover: true shows the menu and false hides it. The property binds two-way by default, and interactions change the value without replacing a binding; a disabled group ignores their requests. Unset means false. |  |
| `MenuMotionDuration` | `TimeSpan` |  | Gets or sets the duration of the animation of the menu of the group when it opens and closes. It applies when Trigger is Click or Hover and IsMotionEnabled is true. When unset, the theme sets it from the MotionDurationMid Token of the float button group. |  |
| `MenuPlacement` | `FloatButtonGroupMenuPlacement` | FloatButtonGroupMenuPlacement.Top | Gets or sets the side of the trigger button at which the menu of the group opens. It applies when Trigger is Click or Hover. Top and Bottom stack the items vertically; Left and Right lay them out horizontally. Unset means Top. |  |
| `Placement` | `FloatButtonPlacement` |  | Gets or sets the edge or corner of the scoped overlay layer that the group is anchored to. It applies when the parent of the group resolves to such a layer, as inside a floating surface host. Unset means Top. |  |
| `Shape` | `FloatButtonShape` |  | Gets or sets the shape of the group. The trigger button and the list of items take this value, and each float button added to Children is bound to it. Unset means Circle. |  |
| `Trigger` | `FloatButtonGroupTrigger` | FloatButtonGroupTrigger.Default | Gets or sets how the items of the group are shown. With Default the group is a plain list of its items. With Click a trigger button toggles the menu when it is clicked or activated with Enter or Space, and a click outside the group closes the menu; with Hover the menu is shown while the pointer is over the group. Unset means Default. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `Clicked` | `RoutedEventArgs` | No | Raised when the trigger button of the group is clicked, so only when Trigger is Click or Hover. The menu is toggled by the pointer input itself rather than by this event, so handling the event does not keep the menu from opening or closing. |
| `Closed` | `RoutedEventArgs` | No | Raised after IsOpen changes to false and the menu has been updated to match. The change is already effective when the event is raised, and it cannot be canceled. |
| `Opened` | `RoutedEventArgs` | No | Raised after IsOpen changes to true and the menu has been updated to match. The change is already effective when the event is raised, and it cannot be canceled. |

### Inherited members

- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `TemplatedControl 12.2.1`: `Background`, `BackgroundSizing`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `FontFamily`, `FontFeatures`, `FontSize`, `FontStretch`, `FontStyle`, `FontVariations`, `FontWeight`, `Foreground`, `IsTemplateFocusTarget`, `LetterSpacing`, `Padding`, `Template`, `TemplateApplied`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

### FloatButtonGroupMenuPlacement

| Member | Value | Summary |
| --- | --- | --- |
| `Top` | 0 | The menu opens above the trigger button, which stacks the items vertically. This is the value in effect when the menu placement is unset. |
| `Bottom` | 1 | The menu opens below the trigger button, which stacks the items vertically. |
| `Left` | 2 | The menu opens to the left of the trigger button, which lays the items out horizontally. |
| `Right` | 3 | The menu opens to the right of the trigger button, which lays the items out horizontally. |

### FloatButtonGroupTrigger

| Member | Value | Summary |
| --- | --- | --- |
| `Default` | 0 | The group is a plain list of its items and has neither a trigger button nor a menu. This is the value in effect when the trigger is unset. |
| `Click` | 1 | A trigger button toggles the menu when it is clicked or activated with Enter or Space, and a click outside the group closes the menu. |
| `Hover` | 2 | The menu is shown while the pointer is over the group, trigger and menu included. |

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

### FloatButtonPlacement

| Member | Value | Summary |
| --- | --- | --- |
| `Top` | 0 | The top edge of the layer. This is the value used when the placement of a button is left unset. |
| `Bottom` | 1 | The bottom edge of the layer. |
| `Left` | 2 | The left edge of the layer. |
| `Right` | 3 | The right edge of the layer. |
| `TopLeft` | 4 | The top-left corner of the layer. |
| `TopRight` | 5 | The top-right corner of the layer. |
| `BottomLeft` | 6 | The bottom-left corner of the layer. |
| `BottomRight` | 7 | The bottom-right corner of the layer. |
| `Center` | 8 | The center of the layer. |

### FloatButtonShape

| Member | Value | Summary |
| --- | --- | --- |
| `Circle` | 0 | A circle sized to the float button size of the theme. It shows only an icon. This is the value in effect when the shape is unset. |
| `Square` | 1 | A rounded rectangle. When the button has a description, the description is shown under the icon and the button grows in height to fit it. |

### FloatButtonType

| Member | Value | Summary |
| --- | --- | --- |
| `Default` | 0 | The standard type. The icon takes the DefaultIconColor token and the background keeps the base background of the theme, which becomes DefaultHoverBg when hovered and DefaultActiveBg when pressed. This is the value in effect when the type is unset. |
| `Primary` | 1 | The primary type. The background is the ColorPrimary token, or its hover and active variants, and the icon takes the PrimaryColor token. |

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
| `list` | semantic-list | T:AtomUI.Theme.Styling.FloatButtonGroupListStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 |  |  |  |  |  | `6.2.0` |
| `trigger` | semantic-trigger | T:AtomUI.Theme.Styling.FloatButtonGroupTriggerStyle | T:AtomUI.Desktop.Controls.FloatButton | optional |  |  |  |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
