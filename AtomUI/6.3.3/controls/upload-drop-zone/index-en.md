# UploadDropZone

> A drag-and-drop target for the Upload above it in the visual tree: dropped files and folders are handed to that Upload for processing, and a click opens its picker unless IsOpenFileDialogOnClick is false. Its constructor makes the zone a drop target, and it reports a drag through DragState and the UploadDropZonePseudoClass pseudo-classes.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `DirectoryDropMode` | `UploadDirectoryDropMode` | UploadDirectoryDropMode.Reject | What the owning Upload takes from a dropped folder: nothing with Reject (the default), only the files directly inside it with TopLevelFiles, or the files of its whole tree with RecursiveFiles, as far as MaxDirectoryDepth allows. A folder that is not taken is reported as a rejected item. Dropped files are not affected. |  |
| `DragState` | `UploadDragState` |  | State of the drag over the zone: Accepting or Rejecting while a drag is over the zone and the dragged data can, or cannot, be taken. It is None when no drag is over it, when a drop was made, and while the zone is disabled, file drop is off or no Upload is above it. Each value sets the matching pseudo-class of UploadDropZonePseudoClass, for styles to show the drag feedback. |  |
| `IsDropProcessing` | `bool` |  | Whether an operation started by a drop on this zone is still running. It becomes true as soon as the drop is passed to the owning Upload, and false on the UI thread when the last operation it started ends, whether it succeeded, failed or was canceled. |  |
| `IsFileDropEnabled` | `bool` | true | Enables accepting dragged files and folders; the default is true. While it is false or the zone is disabled, a drag over the zone is refused and DragState stays None. A click still opens the picker. |  |
| `IsOpenFileDialogOnClick` | `bool` | true | When true, the default, releasing the left button of the primary pointer over the zone opens the picker of the owning Upload and handles the event. When false, the zone ignores clicks. |  |
| `MaxDirectoryDepth` | `int` | 32 | Number of folder levels expanded below a dropped folder; the default is 32 and values below 0 are rejected by validation. It applies with RecursiveFiles only. With 0, only the files directly inside the dropped folder are taken; a folder that lies deeper is reported as a rejected item. |  |
| `MaxEnumeratedItems` | `int` | 10_000 | Limit on the items enumerated below dropped folders; the default is 10000 and values below 1 are rejected by validation. Each item enumerated past the limit is reported as a rejected item instead of being taken. |  |
| `SourceKind` | `UploadSourceKind` |  | Picker that a click opens on the owning Upload: Files (the default) adds the picked files; Directories adds the files directly inside the picked folders. Dropped items are not affected. |  |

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

### UploadDirectoryDropMode

| Member | Value | Summary |
| --- | --- | --- |
| `Reject` | 0 | The folder is not taken; it is rejected with DirectoryNotAllowed. This is the default of the drop zone. |
| `TopLevelFiles` | 1 | Only the files directly inside the folder are taken. A nested folder is rejected with DirectoryNotAllowed. |
| `RecursiveFiles` | 2 | The files of the whole folder tree are taken, as deep as MaxDirectoryDepth allows. A nested folder beyond that depth is rejected with DirectoryDepthExceeded, and one that was already visited with DirectoryCycleDetected. |

### UploadDragState

| Member | Value | Summary |
| --- | --- | --- |
| `None` | 0 | No drag feedback is shown: no drag is over the zone, a drop was made, or the zone takes no drop because it is disabled, IsFileDropEnabled is false or no Upload is above it. |
| `Accepting` | 1 | A drag is over the zone and the dragged data can be taken, so the zone shows its accepting feedback. |
| `Rejecting` | 2 | A drag is over the zone but the dragged data cannot be taken, so the zone shows its refusing feedback. |

### UploadSourceKind

| Member | Value | Summary |
| --- | --- | --- |
| `Files` | 0 | Clicking opens the file picker; the picked files are added to the upload. |
| `Directories` | 1 | Clicking opens the folder picker; the files directly inside the picked folders are added to the upload. |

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
- `:drag-accepting` Set while a drag is over the zone and the dragged data is accepted.
- `:drag-over` Set while a drag is over the zone, whether the dragged data is accepted or rejected.
- `:drag-rejecting` Set while a drag is over the zone and the dragged data is rejected.
- `:drop-processing` Set from the moment an accepted drop is handed to the upload until the dropped items are processed.
- `:empty` 
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:pointerover` 

### Customization boundary

[Semantic structure](./semantic-en.md)
