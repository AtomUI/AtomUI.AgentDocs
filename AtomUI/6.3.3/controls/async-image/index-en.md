# AsyncImage

> An image that is loaded and decoded asynchronously and can show a loading placeholder, an error placeholder and a fallback image.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Controls`
- C#: `AtomUI.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `DecodeMode` | `ImageDecodeMode` | ImageDecodeMode.Auto | Gets or sets how the pixel size that the image is decoded to is chosen. |  |
| `DecodePixelHeight` | `int` |  | Gets or sets the height in pixels that the image is decoded to in Explicit. |  |
| `DecodePixelWidth` | `int` |  | Gets or sets the width in pixels that the image is decoded to in Explicit. |  |
| `ErrorContent` | `object?` |  | Gets or sets the content shown when the image load failed and no image is shown. |  |
| `ErrorContentTemplate` | `IDataTemplate?` |  | Gets or sets the template that builds ErrorContent, or null to present the content without a template. |  |
| `FallbackSource` | `ImageSource?` |  | Gets or sets the image that is shown instead when loading Source fails. |  |
| `IsFailed` | `bool` |  | Gets a value indicating whether the image load ended with an error and no image is shown. It is false while the fallback image is shown. |  |
| `IsLazy` | `bool` |  | Gets or sets whether the load of an image waits until the control is visible inside the viewport. |  |
| `IsLoaded` | `bool` |  | Gets a value indicating whether the last image load ended with a shown image, the fallback image included. It is false again while the shown image is decoded anew. This property hides IsLoaded, which tells whether the control itself is loaded in the visual tree. |  |
| `IsLoading` | `bool` |  | Gets a value indicating whether an image load is running. This includes a re-decode of the shown image, which stays visible meanwhile. |  |
| `LoadError` | `ImageLoadError?` |  | Gets why the image load failed. It is null unless LoadState is Failed. When the main image and the fallback both failed, it describes the fallback. |  |
| `LoadProgress` | `ImageLoadProgress?` |  | Gets how far the running image load has advanced. It is null unless LoadState is Loading. |  |
| `LoadState` | `ImageLoadState` |  | Gets the state of the current image load. It is Loaded also while the fallback image is shown. |  |
| `LoadingContent` | `object?` |  | Gets or sets the content shown while an image loads and none is shown yet. |  |
| `LoadingContentTemplate` | `IDataTemplate?` |  | Gets or sets the template that builds LoadingContent, or null to present the content without a template. |  |
| `Priority` | `ImageRequestPriority` | ImageRequestPriority.Normal | Gets or sets the position of this image among the loads that wait to start. |  |
| `RequestOptions` | `ImageRequestOptions?` |  | Gets or sets the options for the load request, such as the cache policies, or null to load with the defaults of ImageRequestOptions. |  |
| `Source` | `ImageSource?` |  | Gets or sets the image to load and display, or null to show no image. |  |
| `Stretch` | `Stretch` | Stretch.Uniform | Gets or sets how the image is scaled into the area of the control. |  |
| `StretchDirection` | `StretchDirection` | StretchDirection.Both | Gets or sets whether the image may be scaled up, scaled down or both when Stretch applies. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `ImageFailed` | `ImageFailedEventArgs` | No | Raised on the UI thread after a load ended with an error and no image is shown. LoadState is Failed and LoadError is set when the handler runs. When the main image and the fallback both failed, the event reports the fallback; an invalid explicit decode size fails without trying the fallback. |
| `ImageOpened` | `ImageOpenedEventArgs` | No | Raised on the UI thread after a loaded image has become the shown image and LoadState has been set to loaded, so the handler sees the final state. This includes the fallback image; IsFallback tells which image was shown. |

### Methods

| Signature | Summary |
| --- | --- |
| `void Reload()` | Loads Source again, reading the source instead of taking the cached content, so changes at the origin become visible. The image that is shown stays until the new load ends. Nothing happens while the control is detached from the visual tree, while a lazy image waits for the viewport, or while Source is null. |

### Inherited members

- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `TemplatedControl 12.2.1`: `Background`, `BackgroundSizing`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `FontFamily`, `FontFeatures`, `FontSize`, `FontStretch`, `FontStyle`, `FontVariations`, `FontWeight`, `Foreground`, `IsTemplateFocusTarget`, `LetterSpacing`, `Padding`, `Template`, `TemplateApplied`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

### ImageDecodeMode

| Member | Value | Summary |
| --- | --- | --- |
| `Auto` | 0 | Decodes to the size at which the image is displayed, in physical pixels. For a fill or uniform-to-fill stretch the decoded image covers the box. This is the default. |
| `Original` | 1 | Decodes to the original pixel size of the image. |
| `Explicit` | 2 | Decodes to the DecodePixelWidth and DecodePixelHeight of the control. The load fails when both are zero. |

### ImageLoadState

| Member | Value | Summary |
| --- | --- | --- |
| `Idle` | 0 | No load is running and no image is shown, for example because no source is set. |
| `Loading` | 1 | A load is running. |
| `Loaded` | 2 | An image is shown. It is the fallback image when the main source failed. |
| `Failed` | 3 | The load ended with an error and no image is shown. |

### ImageRequestPriority

| Member | Value | Summary |
| --- | --- | --- |
| `Critical` | 0 | The image that an image previewer shows at full size. |
| `High` | 1 | An image that is about to be shown, such as a thumbnail or a cover image. |
| `Normal` | 2 | An ordinary visible image. This is the default. |
| `Low` | 3 | An image that is not urgent. |
| `Preload` | 4 | An image that is fetched for later use. It starts only when no load of a higher priority is queued. |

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

### Stretch

| Member | Value | Summary |
| --- | --- | --- |
| `None` | 0 | The content preserves its original size. |
| `Fill` | 1 | The content is resized to fill the destination dimensions. The aspect ratio is not preserved. |
| `Uniform` | 2 | The content is resized to fit in the destination dimensions while preserving its native aspect ratio. |
| `UniformToFill` | 3 | The content is resized to completely fill the destination rectangle while preserving its native aspect ratio. A portion of the content may not be visible if the aspect ratio of the content does not match the aspect ratio of the allocated space. |

### StretchDirection

| Member | Value | Summary |
| --- | --- | --- |
| `UpOnly` | 0 | Only scales the content upwards when the content is smaller than the available space. If the content is larger, no scaling downwards is done. |
| `DownOnly` | 1 | Only scales the content downwards when the content is larger than the available space. If the content is smaller, no scaling upwards is done. |
| `Both` | 2 | Always stretches to fit the available space according to the stretch mode. |

## Theming and Styling

### Pseudo-classes

- `:disabled` 
- `:failed` 
- `:fallback` 
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:has-image` 
- `:loaded` 
- `:loading` 
- `:pointerover` 

### Customization boundary

[Semantic structure](./semantic-en.md)
