# Popup

> A popup with open and close motions, a shadow that follows its host kind, and anchor placement that reports when it flips. The content is shown in its own window or in the overlay layer of the parent window, and inherits the Token owner of the control that hosts it.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)
- Name conflicts: `T:Avalonia.Controls.Primitives.Popup`

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `CloseMotion` | `AbstractMotion?` |  | Motion played on the popup surface before the popup closes, or null to close without an exit animation. While it plays the close is put off; the popup closes once the motion has ended. It is skipped when the entry motion has not presented the popup yet or the placement target can no longer be located. Owning controls set it in their ControlTheme, typically from PopupMotionDefaults. |  |
| `CustomPlacementCallback` | `CustomPlacementCallback?` |  | Callback that lets the owner of the popup adjust the placement that was computed for RequestedPlacement. It runs after PositionFlipped was raised and also for a centered popup, which reports both flip values as false. null, the default, keeps the computed placement unchanged. |  |
| `IsHorizontalFlipped` | `bool` |  | Whether the last placement pass showed the popup on the other side of its target along the X axis. It is updated before PositionFlipped is raised, and a centered popup reports false. |  |
| `IsInteractionEffectEnabled` | `bool` |  | Switches interaction feedback. Popup has no interaction effect of its own and does not read this value; it only exposes the property. The default is false and the Popup theme sets no value. |  |
| `IsMotionEnabled` | `bool` |  | Enables the playback of OpenMotion and CloseMotion. Playback additionally requires Motion.IsAnimationEnabled for the motion target. Setting it to false while a motion is in progress cancels the playback and completes a close that waits for its exit motion. The Popup theme supplies the Popup token value. |  |
| `IsPointAtCenter` | `bool` |  | Moves the popup so that its arrow points at the center of the placement target. It takes effect only when the content shows an arrow and the placement allows one; it is ignored for the Pointer and Center placements. The default is false. |  |
| `IsVerticalFlipped` | `bool` |  | Whether the last placement pass showed the popup on the other side of its target along the Y axis. It is updated before PositionFlipped is raised, and a centered popup reports false. |  |
| `MarginToAnchor` | `double` |  | Gap in device-independent pixels kept between the popup and its placement target. A centered popup ignores it. The default is 0; the Popup theme supplies the Popup token value. |  |
| `MotionDuration` | `TimeSpan` |  | Duration of the OpenMotion and the CloseMotion playback. The Popup theme supplies the Popup token value; clearing a local value falls back to it. |  |
| `OpenMotion` | `AbstractMotion?` |  | Motion played on the popup surface when the popup opens, or null to show it without an entry animation. It starts after the Opened event once the surface is ready, and plays for MotionDuration only while IsMotionEnabled is true. Owning controls set it in their ControlTheme, typically from PopupMotionDefaults. |  |
| `OverlayHostShadow` | `BoxShadows` |  | Shadow used in place of PopupRootShadow while the popup is hosted in the overlay layer of its parent window. It feeds the same frame painting and placement offset. |  |
| `PopupRootShadow` | `BoxShadows` |  | Shadow painted around the frame of the popup surface while the popup is hosted in its own window; the overlay layer host uses OverlayHostShadow instead. The placement pass also takes its thickness into account when it offsets the popup from the placement target. The Popup theme supplies the Popup token value. |  |
| `RequestedPlacement` | `PlacementMode?` |  | Placement of the popup relative to its placement target, resolved by this class through Avalonia's custom placement callback. Setting Placement to a value other than Custom is redirected here and leaves Placement at Custom. Center centers the popup in the window and Pointer anchors it at the pointer position when first placed. null, the default, clears the custom placement callback and leaves Placement untouched. |  |
| `SurfaceBackground` | `IBrush?` | null | Background that the frame of the popup surface paints as a rounded rectangle together with the shadow. The value is relayed to the shadow-aware container of the content. null, the default, paints the surface transparent. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `PositionFlipped` | `PopupFlippedEventArgs` | No | Raised when the placement pass of the popup completes, with the flip result for both axes, after IsHorizontalFlipped and IsVerticalFlipped were updated and before CustomPlacementCallback runs. A centered popup raises it with both values of PopupFlippedEventArgs set to false. |

### Inherited members

- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `Popup 12.2.1`: `Child`, `CustomPopupPlacementCallback`, `HorizontalOffset`, `InheritsTransform`, `IsLightDismissEnabled`, `IsOpen`, `IsUsingOverlayLayer`, `OverlayDismissEventPassThrough`, `OverlayInputPassThroughElement`, `Placement`, `PlacementAnchor`, `PlacementConstraintAdjustment`, `PlacementGravity`, `PlacementRect`, `PlacementTarget`, `ShouldUseOverlayLayer`, `TakesFocusFromNativeControl`, `Topmost`, `VerticalOffset`, `WindowManagerAddShadowHint`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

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

### FlowDirection

| Member | Value | Summary |
| --- | --- | --- |
| `LeftToRight` | 0 |  |
| `RightToLeft` | 1 |  |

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

### PopupPositionerConstraintAdjustment

| Member | Value | Summary |
| --- | --- | --- |
| `None` | 0 | Don't alter the surface position even if it is constrained on some axis, for example partially outside the edge of an output. |
| `SlideX` | 1 | Slide the surface along the x axis until it is no longer constrained. |
| `SlideY` | 2 | Slide the surface along the y axis until it is no longer constrained. |
| `FlipX` | 4 | Invert the anchor and gravity on the x axis if the surface is constrained on the x axis. |
| `FlipY` | 8 | Invert the anchor and gravity on the y axis if the surface is constrained on the y axis. |
| `ResizeX` | 16 | Horizontally resize the surface |
| `ResizeY` | 32 | Vertically resize the surface |
| `All` | 63 |  |

## Theming and Styling

### Pseudo-classes

- `:disabled` 
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:pointerover`
