# Drawer

> A panel that opens at an edge of the area given by OpenOn and shows a title, extra content, body content and an optional footer. Set IsOpen to show or hide it. The mask and the panel are drawn by a container that is created when the drawer opens and is hosted in a presentation layer outside the visual tree of this control. The container takes its state from the properties of this control.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `CloseMotion` | `AbstractMotion?` |  | The closing motion. An explicit null disables this direction. |  |
| `Content` | `object?` |  | The body content shown below the header. XAML children of the drawer become this value. Use ContentTemplate to build the visuals of a value that is not a control. |  |
| `ContentPadding` | `Thickness` |  | Insets the body (Content) from the inner edge of the panel. The header and the footer are not affected; they use their own tokens. The theme sets the value from ContentPadding; an explicit value replaces it. |  |
| `ContentTemplate` | `IDataTemplate?` |  | The template used to present Content. When it is null, the content presenter falls back to its default presentation of the value. |  |
| `DialogSize` | `Dimension` |  | The size of the panel measured from its anchored edge: the width of a Left or Right drawer, the height of a Top or Bottom one. An absolute value is used as it is. A percentage is resolved against the visible size of OpenOn and follows when OpenOn resizes; while OpenOn is null the percentage is not resolved and the previous size stays in use. The theme binds the value to the size token selected by SizeType. A local value takes precedence over the binding. |  |
| `EdgeBorderColor` | `IBrush?` |  | The color of the border drawn on the side of the panel that touches the edge of the host area. The theme binds the value to EdgeBorderColor, which is transparent by default, so the Ant Design rendering draws no border. A local value takes precedence over the binding. |  |
| `EdgeBorderThickness` | `double` |  | The thickness of the border drawn on the side of the panel that touches the edge of the host area. The theme binds the value to EdgeBorderThickness, which is 0 by default, so no border is drawn. A local value takes precedence over the binding. |  |
| `Extra` | `object?` |  | The extra content at the end of the header, shown only while this value is set. Use ExtraTemplate to build its visuals. |  |
| `ExtraTemplate` | `IDataTemplate?` |  | The template used to present Extra. |  |
| `Footer` | `object?` |  | The footer content shown at the bottom of the panel, below a separator. The footer and its separator are shown only while this value is set. Use FooterTemplate to build the visuals. |  |
| `FooterTemplate` | `IDataTemplate?` |  | The template used to present Footer. |  |
| `IsCloseOnMaskClick` | `bool` | true | Whether a click on the mask closes the drawer by setting IsOpen to false. It has no effect while IsPinnedOpen is true. |  |
| `IsDragToCloseEnabled` | `bool` |  | Adds a handle that closes a bottom drawer when the user releases it at or beyond the drag threshold. Defaults to false. Pinned drawers return to their open position. |  |
| `IsMotionEnabled` | `bool` |  | Whether the mask and the panel animate when the drawer opens and closes. A drawer nested in another drawer follows the parent drawer's value unless it sets its own. |  |
| `IsOpen` | `bool` | false | Whether the drawer is shown. Setting it opens or closes the drawer; the change takes effect when the control is attached, and a drawer that is set open beforehand opens on attachment. The property binds two-way by default, so a mask click or the close button that closes the drawer also updates the bound source. |  |
| `IsPinnedOpen` | `bool` |  | Keeps the drawer open for as long as it is true: the mask, close button and drag handle cannot change IsOpen to false. Setting IsOpen to false from code still closes the drawer. It is meant for semantic previews, which need the drawer to stay open. This matches the always-open state of the drawers in the semantic demos of upstream Ant Design. |  |
| `IsShowCloseButton` | `bool` | true | Whether the close button is shown at the start of the header. |  |
| `IsShowMask` | `bool` | true | Whether the mask that dims the host area is shown while the drawer is open. |  |
| `OpenMotion` | `AbstractMotion?` |  | The opening motion. An explicit null disables this direction. |  |
| `OpenOn` | `Control?` |  | The control whose area the drawer opens in. The presentation layer that hosts the mask and the panel is resolved from it, and a percentage DialogSize is resolved against its visible size. A TopLevel opens the drawer in that TopLevel's own presentation layer; another control scopes the drawer to that control. The value can be changed while the drawer is open. Without a value, a drawer nested in another drawer follows the parent drawer's value, and any other drawer opens on its nearest TopLevel ancestor. |  |
| `Placement` | `DrawerPlacement` | DrawerPlacement.Right | The edge of the host area the drawer opens at. A Left or Right drawer stretches over the full height and uses DialogSize as its width; a Top or Bottom drawer stretches over the full width and uses it as its height. The value can be changed while the drawer is open. |  |
| `PushOffsetPercent` | `double` |  | The share of this drawer's own width (Left and Right) or height (Top and Bottom) by which it is pushed aside when a drawer nested in its content opens over it. 0 leaves it in place. The theme binds the value to PushOffsetPercent; a local value takes precedence. |  |
| `SizeType` | `CustomizableSizeType` | CustomizableSizeType.Small | The size preset that selects the drawer size token bound to DialogSize. The default is Small. With Custom the small token is still used, so set DialogSize explicitly for a custom size. |  |
| `Title` | `string` |  | The text shown in the header of the drawer. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `Closed` | `EventArgs` | No | Raised when the drawer has finished closing, after the close motion has completed and the drawer container has left its presentation layer. IsOpen is already false, and CrossRootsChanged follows right after. |
| `CrossRootsChanged` | `EventArgs` | No | Raised when the set of visuals returned by GetCrossRoots changes: once the drawer container has been opened, after the drawer is closed, and when the drawer container is about to be released. |
| `Opened` | `EventArgs` | No | Raised when the drawer has finished opening, after the open motion has completed. |

### Methods

| Signature | Summary |
| --- | --- |
| `IReadOnlyList<Visual> GetCrossRoots()` | Returns the container that holds the mask and the panel while it is hosted in a presentation layer. The container lives outside the visual tree of this control. |
| `Drawer? GetDrawer(Visual element)` | Returns the drawer that owns the drawer container surrounding the given element. |

### Inherited members

- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

### DrawerPlacement

| Member | Value | Summary |
| --- | --- | --- |
| `Left` | 0 | Docked to the left edge; the drawer slides in from the left. |
| `Top` | 1 | Docked to the top edge; the drawer slides in from the top. |
| `Right` | 2 | Docked to the right edge; the drawer slides in from the right. This is the default placement. |
| `Bottom` | 3 | Docked to the bottom edge; the drawer slides in from the bottom. |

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

### FlowDirection

| Member | Value | Summary |
| --- | --- | --- |
| `LeftToRight` | 0 |  |
| `RightToLeft` | 1 |  |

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
| `body` | semantic-body | T:AtomUI.Theme.Styling.DrawerBodyStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `close` | semantic-close | T:AtomUI.Theme.Styling.DrawerCloseStyle | T:AtomUI.Desktop.Controls.IconButton |  |  | ✓ | ✓ |  | `6.2.0` |
| `dragHandle` | semantic-drag-handle | T:AtomUI.Theme.Styling.DrawerDragHandleStyle | T:Avalonia.Controls.Border@12.2.1 | optional |  | ✓ | ✓ |  | `6.3.2` |
| `extra` | semantic-extra | T:AtomUI.Theme.Styling.DrawerExtraStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `footer` | semantic-footer | T:AtomUI.Theme.Styling.DrawerFooterStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `header` | semantic-header | T:AtomUI.Theme.Styling.DrawerHeaderStyle | T:Avalonia.Controls.Grid@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `mask` | semantic-mask | T:AtomUI.Theme.Styling.DrawerMaskStyle | T:Avalonia.Controls.Border@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |
| `section` | semantic-section | T:AtomUI.Theme.Styling.DrawerSectionStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `title` | semantic-title | T:AtomUI.Theme.Styling.DrawerTitleStyle | T:AtomUI.Desktop.Controls.TextBlock |  |  | ✓ | ✓ |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
