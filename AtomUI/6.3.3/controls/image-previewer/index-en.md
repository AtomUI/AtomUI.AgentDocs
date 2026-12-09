# ImagePreviewer

> Image previewer that shows a single cover while closed and opens the full preview of ItemsSource. The cover is the item at CoverIndex, clamped into the range of the items. The theme sizes the cover with CoverWidth and CoverHeight.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `CoverIndicatorContent` | `object?` |  | Data that CoverIndicatorContentTemplate builds the cover indicator from. The indicator is drawn on the cover mask, which appears on pointer over and only while IsShowCoverMask is true. The default is null. The theme's default template does not use this value. |  |
| `CoverIndicatorContentTemplate` | `IDataTemplate?` |  | Template that builds the cover indicator from CoverIndicatorContent. With no local value, including after the value is cleared, the theme supplies its default template, which shows an eye icon and the preview label. |  |
| `CoverLoadError` | `ImageLoadError?` |  | Error of the thumbnail load of the current cover, or null when the cover has no load error. |  |
| `CoverLoadProgress` | `ImageLoadProgress?` |  | Progress of the thumbnail load of the current cover, or null when the cover reports no progress. |  |
| `CoverLoadState` | `ImageLoadState` |  | Load state of the thumbnail of the current cover. It is Idle when there is no cover entry. |  |
| `IsCoverFailed` | `bool` |  | Whether the thumbnail load of the current cover has failed. |  |
| `IsCoverLoaded` | `bool` |  | Whether the thumbnail of the current cover has been loaded. |  |
| `IsCoverLoading` | `bool` |  | Whether the thumbnail of the cover is loading, or is still missing while its load has not failed. It is false when there is no cover entry. While it is true and no image is available, the cover shows its loading placeholder. |  |
| `IsShowCoverMask` | `bool` | true | Whether the cover has its mask, the layer that carries the cover indicator. The mask is transparent at rest and appears while the pointer is over the cover, with a hand cursor. The default is true. The mask is independent of the loading, image and failure states. |  |

### Methods

| Signature | Summary |
| --- | --- |
| `void ReloadCover()` | Requests the thumbnail of the current cover entry again at high priority, with the decode size that follows from the current cover size. The request forces a new load even when one is already running for that size. Does nothing while there is no cover entry. |

### Inherited members

- Inherited from `AbstractImagePreviewer`: `CoverHeight`, `CoverIndex`, `CoverWidth`, `CurrentIndex`, `CurrentItem`, `CurrentLoadError`, `CurrentLoadProgress`, `CurrentLoadState`, `ErrorContent`, `ErrorContentTemplate`, `ImageMaxScale`, `ImageMinScale`, `ImageScaleStep`, `ImageSwitchMode`, `IsCurrentFailed`, `IsCurrentLoaded`, `IsCurrentLoading`, `IsDialogModal`, `IsDialogTopmost`, `IsImageMovable`, `IsMotionEnabled`, `IsOpen`, `IsWheelZoomEnabled`, `ItemsSource`, `LoadingContent`, `LoadingContentTemplate`, `PreloadCount`, `PreviewTitle`, `PreviewTitleIcon`, `PreviewTitleResolver`, `CrossRootsChanged`, `DialogClosed`, `DialogClosing`, `DialogOpened`, `ImageFailed`, `ImageOpened`, `GetCrossRoots`, `OpenDialog`, `ReloadCurrent`, `ReloadItem`
- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `TemplatedControl 12.2.1`: `Background`, `BackgroundSizing`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `FontFamily`, `FontFeatures`, `FontSize`, `FontStretch`, `FontStyle`, `FontVariations`, `FontWeight`, `Foreground`, `IsTemplateFocusTarget`, `LetterSpacing`, `Padding`, `Template`, `TemplateApplied`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

### ImageLoadState

| Member | Value | Summary |
| --- | --- | --- |
| `Idle` | 0 | No load is running and no image is shown, for example because no source is set. |
| `Loading` | 1 | A load is running. |
| `Loaded` | 2 | An image is shown. It is the fallback image when the main source failed. |
| `Failed` | 3 | The load ended with an error and no image is shown. |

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

### ImageSwitchMode

| Member | Value | Summary |
| --- | --- | --- |
| `Immediate` | 0 | Clears the displayed image at once after the switch and shows the loading state. This is the default. |
| `WaitForLoaded` | 1 | Keeps the previously loaded image displayed until the target image has loaded, then switches to it at once. |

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
| `cover` | semantic-cover | T:AtomUI.Theme.Styling.ImagePreviewerCoverStyle | T:Avalonia.Controls.Border@12.2.1 |  |  |  |  |  | `6.2.0` |
| `image` | semantic-image | T:AtomUI.Theme.Styling.ImagePreviewerImageStyle | T:Avalonia.Controls.Control@12.2.1 |  |  |  |  |  | `6.2.0` |
| `popup.actions` | semantic-popup-actions | T:AtomUI.Theme.Styling.ImagePreviewerPopupActionsStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.body` | semantic-popup-body | T:AtomUI.Theme.Styling.ImagePreviewerPopupBodyStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.footer` | semantic-popup-footer | T:AtomUI.Theme.Styling.ImagePreviewerPopupFooterStyle | T:Avalonia.Controls.Control@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.mask` | semantic-popup-mask | T:AtomUI.Theme.Styling.ImagePreviewerPopupMaskStyle | T:Avalonia.Controls.Panel@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.ImagePreviewerPopupRootStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
