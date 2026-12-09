# PopupConfirm

> A flyout host whose popup asks the user to confirm or cancel with an icon, a title, a description, an OK button and a Cancel button. The popup opens at the content of this control; the properties of this control provide what it shows. Clicking a button raises Confirmed or Cancelled on this control and then starts closing the popup.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `CancelText` | `string` |  | The text of the Cancel button of the popup, which is shown only while IsShowCancelButton is true. When no value is set, the theme supplies the localized text for Cancel. |  |
| `ConfirmContent` | `object?` |  | The description shown under the title of the popup. While this is null, the description is hidden and the theme removes the margin around the action buttons. A string is shown as text. |  |
| `ConfirmContentTemplate` | `IDataTemplate?` |  | The template that presents ConfirmContent in the popup. It applies only while that is not null; null leaves the choice of the template to the content presenter. |  |
| `ConfirmStatus` | `PopupConfirmStatus` | PopupConfirmStatus.Warning | The status of the popup. It selects the color of the popup icon, which does not change with the status: the primary color for Info, the warning color for Warning and the error color for Error. The default is Warning. |  |
| `Icon` | `PathIcon?` |  | The icon shown at the leading side of the popup, next to the title and the description. null shows a default filled exclamation-circle icon. ConfirmStatus selects the color of the icon. |  |
| `IsShowCancelButton` | `bool` | true | Whether the popup shows its Cancel button. true, the default, shows the button; false hides it and leaves the OK button as the only action button. |  |
| `OkButtonType` | `ButtonType` | ButtonType.Primary | The type of the OK button of the popup. The default is Primary. |  |
| `OkText` | `string` |  | The text of the OK button of the popup. When no value is set, the theme supplies the localized text for OK. |  |
| `Title` | `string` |  | The title shown above the description of the popup. With the default theme, a null or empty value leaves the title element in the layout with its margin but without text. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `Cancelled` | `RoutedEventArgs` | No | Raised on this control when the user clicks the Cancel button of the popup, before PopupClick. Closing the popup starts after both events have been raised. Marking the event as handled does not keep the popup open. |
| `Confirmed` | `RoutedEventArgs` | No | Raised on this control when the user clicks the OK button of the popup, before PopupClick. Closing the popup starts after both events have been raised. Marking the event as handled does not keep the popup open. |
| `PopupClick` | `PopupConfirmClickEventArgs` | No | Raised on this control after Confirmed or Cancelled when the user clicks the OK or the Cancel button of the popup; IsConfirmed tells which one. Closing the popup starts after this event has been raised. |

### Inherited members

- Inherited from [FlyoutHost](../flyout-host/index-en.md): `CloseMotion`, `Flyout`, `IsArrowVisible`, `IsMotionEnabled`, `IsPointAtCenter`, `IsPopupPinnedOpen`, `MarginToAnchor`, `MotionDuration`, `MouseEnterDelay`, `MouseLeaveDelay`, `OpenMotion`, `OverlayHostShadow`, `Placement`, `PlacementAnchor`, `PlacementGravity`, `PopupRootShadow`, `ShouldUseOverlayPopup`, `Trigger`, `TriggerType`, `HideFlyout`, `ShowFlyout`
- Inherited from `Animatable 12.2.1`: `Transitions`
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

### PopupConfirmStatus

| Member | Value | Summary |
| --- | --- | --- |
| `Info` | 0 | Information. The icon of the popup uses the primary color. |
| `Warning` | 1 | Warning. The icon of the popup uses the warning color. |
| `Error` | 2 | Error. The icon of the popup uses the error color. |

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

- `:disabled` 
- `:empty` 
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:pointerover` 

### Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `popup.actions` | semantic-popup-actions | T:AtomUI.Theme.Styling.PopupConfirmPopupActionsStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.arrow` | semantic-popup-arrow | T:AtomUI.Theme.Styling.PopupConfirmPopupArrowStyle | T:AtomUI.Controls.ArrowIndicator@6.3.3 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.container` | semantic-popup-container | T:AtomUI.Theme.Styling.PopupConfirmPopupContainerStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.content` | semantic-popup-content | T:AtomUI.Theme.Styling.PopupConfirmPopupContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.description` | semantic-popup-description | T:AtomUI.Theme.Styling.PopupConfirmPopupDescriptionStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.icon` | semantic-popup-icon | T:AtomUI.Theme.Styling.PopupConfirmPopupIconStyle | T:AtomUI.Controls.IconPresenter@6.3.3 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.PopupConfirmPopupRootStyle | T:AtomUI.Desktop.Controls.FlyoutPresenter |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.title` | semantic-popup-title | T:AtomUI.Theme.Styling.PopupConfirmPopupTitleStyle | T:Avalonia.Controls.TextBlock@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
