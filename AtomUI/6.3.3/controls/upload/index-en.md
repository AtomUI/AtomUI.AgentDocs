# Upload

> A file upload control. It collects files through a trigger, for example a picker or a drop area, shows them in a list with their upload progress and uploads them through the UploadTransport. Every step is reported by an event, and the control provides its files as the value of a form item.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `AdmissionPolicy` | `IUploadAdmissionPolicy?` |  | Gets or sets a policy that evaluates every incoming file before it is added to the list. It is called once per file with the file and the batch and source the file came with. null runs no custom policy. |  |
| `AllowedFileTypes` | `IReadOnlyList<FilePickerFileType>?` |  | Gets or sets the file types an incoming file may have. The storage picker offers them as its filter, and a file from any source that matches none of them is rejected when it is added. null sets no restriction. |  |
| `AutoUpload` | `bool` | true | Gets or sets whether an accepted file is queued for upload as soon as it was added to the list. While it is false the control does not upload accepted files. The value is read for each file after UploadTaskAboutToScheduling was raised, so files that were added while it was false are not uploaded when it is turned on later. |  |
| `CountOverflowBehavior` | `UploadCountOverflowBehavior` | UploadCountOverflowBehavior.RejectExcess | Gets or sets how a batch of incoming files is treated when it has more files than the list has room for under MaxCount. RejectExcess, the default, accepts the files that fit and rejects the rest; RejectBatch rejects the whole batch; ReplaceExisting replaces the files in the list with the new ones. |  |
| `ExtraContext` | `object?` |  | Gets or sets a value the control copies to UserData of each item it creates for an accepted file. It is read when the item is created, so a later change does not reach existing items. |  |
| `FileValueMode` | `UploadFileValueMode` | UploadFileValueMode.SuccessfulFiles | Gets or sets what a form reads as the value of the control, see NotifyGetFormValue. AllFiles returns every item of the list; SuccessfulFiles, the default, returns the items whose upload succeeded; Results returns the results of those items. |  |
| `Files` | `IList<UploadFileItem>?` |  | Gets or sets the list of the files that the control shows and uploads. The control adds an item for each accepted file and removes it when the file is removed. A list that implements INotifyCollectionChanged is kept in sync with the changes the app makes to it; a plain list is read only when it is assigned. Assigning another list cancels the uploads of the files that are then no longer listed. null switches back to the control's own list. |  |
| `IsImageFilePredicate` | `Func<UploadFileInfo, bool>?` |  | Gets or sets a function that decides whether an accepted file is an image. It replaces the built-in check of the file name's extension. The result is copied to IsImageFile when the control creates the item. |  |
| `IsMotionEnabled` | `bool` |  | Gets or sets whether the control and the items of its file list play their motion. The theme forwards the value to the list and to each item. |  |
| `IsMultipleEnabled` | `bool` |  | Gets or sets whether several files can be taken at once. When it is true, the storage picker lets the user select several files or folders and a batch of several files is accepted; otherwise such a batch is rejected. |  |
| `IsShowUploadList` | `bool` | true | Gets or sets whether the file list is shown. For the Text and Picture list types the whole list is hidden; for PictureCard and PictureCircle the value is bound to the visibility of the list items. The default is true. |  |
| `IsTaskRunning` | `bool` |  | Gets or sets whether a file of the list is being uploaded. The control keeps the value in step with the statuses of the items: it changes when the first upload starts and when the last one ends. |  |
| `ListMaxHeight` | `double` | double.PositiveInfinity | Gets or sets the maximum height of the file list area, in device-independent pixels. A longer list is cut off at that height unless ListScrollBarVisibility lets it scroll. The default is PositiveInfinity, which leaves the height unbounded. |  |
| `ListScrollBarVisibility` | `ScrollBarVisibility` | ScrollBarVisibility.Disabled | Gets or sets when the file list shows its vertical scroll bar. The default is Disabled: the list never scrolls, so a list that is taller than ListMaxHeight is cut off. |  |
| `ListType` | `UploadListType` |  | Gets or sets how the file list and its items are presented. Text and Picture show the trigger content and a list of rows; PictureCard and PictureCircle show picture tiles, with the trigger content as the last tile. |  |
| `MaxConcurrentTasks` | `int` | 3 | Gets or sets how many uploads run at the same time; the other queued files wait for a free slot. The default is 3. A change is passed to the upload queue. |  |
| `MaxCount` | `int` | int.MaxValue | Gets or sets the largest number of files the list holds. A batch with more files than there is room for is cut down or rejected as CountOverflowBehavior says. The default is MaxValue, which sets no limit; a value of 0 or less accepts no file. |  |
| `PendingText` | `string?` |  | Gets or sets the text that an item shows while its file waits for its upload. The value is copied to PendingText when the control creates the item for an accepted file. |  |
| `SuccessAutoRemoveDelay` | `TimeSpan?` |  | Gets or sets how long a file stays in the list after its upload succeeded; then the control removes it through RemoveFileAsync. It applies to a file at the moment its status becomes Success. null, the default, keeps successful files. |  |
| `TriggerContent` | `object?` |  | Gets or sets the content of the trigger area, where the user starts adding files. Put an UploadTrigger here to get the built-in picker button. For the PictureCard and PictureCircle list types it is appended as the last item of the tile list. null shows no trigger content. |  |
| `TriggerContentTemplate` | `IDataTemplate?` |  | Gets or sets the IDataTemplate used to display TriggerContent. |  |
| `UploadTransport` | `IFileUploadTransport?` |  | Gets or sets the transport that performs the uploads. The control hands it to its upload queue and passes a change to the queue. The default is null, in which case the queue does not start the upload of a file. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `InputBatchCompleted` | `UploadInputBatchCompletedEventArgs` | No | Raised on the UI thread after a batch of incoming files was processed, whatever source it came from. The arguments report the outcome of the batch, the accepted files and the rejected files. |
| `UploadTaskAboutToScheduling` | `UploadTaskAboutToSchedulingEventArgs` | No | Raised on the UI thread after UploadTaskCreated, once for each accepted file and before the control acts on the file. The handler chooses the outcome through Result: Schedule queues the file for upload, but only while AutoUpload is true; Cancel and CancelWithInTaskList keep the file out of the queue and give its item the status Failed with the cancellation reason as the error message. |
| `UploadTaskCancelled` | `UploadTaskCancelledEventArgs` | No | Raised on the UI thread after the upload of a file was canceled. The item already has the status Cancelled, the result and its user-friendly message as the error text. |
| `UploadTaskCompleted` | `UploadTaskCompletedEventArgs` | No | Raised on the UI thread after the upload of a file succeeded. The item already has the status Success and its result; the auto-removal is scheduled afterwards. |
| `UploadTaskCreated` | `UploadTaskCreatedEventArgs` | No | Raised on the UI thread after the control added an item for an accepted file to the list, and before anything is decided about its upload. It is raised for every accepted file, also while AutoUpload is false. |
| `UploadTaskFailed` | `UploadTaskFailedEventArgs` | No | Raised on the UI thread after the upload of a file failed. The item already has the status Failed, the failed result, and its user-friendly message as the error text. |
| `UploadTaskProgress` | `UploadTaskProgressEventArgs` | No | Raised on the UI thread when the transport reports progress for a file. The item already has the status Uploading and the new progress value. Progress that arrives after the item reached a final status is dropped without raising the event. |
| `UploadTaskRemoved` | `UploadTaskRemovedEventArgs` | No | Raised after an item was taken out of the list by RemoveFileAsync, which also covers the auto-removal of successful files and the remove request of an item. It is not raised for items that leave the list in another way, for example when Files is replaced or cleared. |

### Methods

| Signature | Summary |
| --- | --- |
| `Task EnqueueFilesAsync(IEnumerable<UploadFileInfo> files, CancellationToken cancellationToken = default(CancellationToken))` | Runs files through the same admission, file type and count checks as files the user picked. An accepted file is added to the list and UploadTaskCreated and UploadTaskAboutToScheduling are raised for it. The returned task completes when the batch has been processed; it does not wait for the uploads. |
| `Task RemoveFileAsync(Guid id, CancellationToken cancellationToken = default(CancellationToken))` | Cancels the upload of a file, stops its pending auto-removal and takes its item out of the list. The task completes when the item is removed and UploadTaskRemoved has been raised. Nothing happens when the list has no item with the given id. |
| `void Reset()` | Empties the file list by running ResetAsync without waiting for it. The method returns at once; an error of the reset is written to the debug output and not thrown. |
| `Task ResetAsync(CancellationToken cancellationToken = default(CancellationToken))` | Cancels every input batch and every upload that is still running, then empties the file list. The task completes when the cancellations ended and the list was cleared on the UI thread. |
| `Task SelectDirectoriesAsync(CancellationToken cancellationToken = default(CancellationToken))` | Opens the system folder picker and feeds the files found directly inside the picked folders into the upload. The picker offers several folders only when IsMultipleEnabled is true. Nested folders are not read, and at most 10,000 items are enumerated. Nothing happens when the platform storage provider is missing or cannot open folders. |
| `Task SelectFilesAsync(CancellationToken cancellationToken = default(CancellationToken))` | Opens the system file picker and feeds the picked files into the upload. The picker uses AllowedFileTypes as its filter and offers several files only when IsMultipleEnabled is true. Nothing happens when the platform storage provider is missing or cannot open files. |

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

### UploadCountOverflowBehavior

| Member | Value | Summary |
| --- | --- | --- |
| `RejectExcess` | 0 | The files that fit are added and the remaining ones are rejected with CountLimitExceeded. This is the default. |
| `RejectBatch` | 1 | No file of the batch is added; all of them are rejected with CountLimitExceeded. |
| `ReplaceExisting` | 2 | The new files replace the files in the list. A batch longer than MaxCount is cut to that length, and the cut-off files are rejected with CountLimitExceeded. |

### UploadFileValueMode

| Member | Value | Summary |
| --- | --- | --- |
| `AllFiles` | 0 | Every file item in the list, whatever its status. |
| `SuccessfulFiles` | 1 | Only the file items whose upload succeeded. This is the default. |
| `Results` | 2 | The upload results of the files whose upload succeeded. Files without a result are left out. |

### UploadListType

| Member | Value | Summary |
| --- | --- | --- |
| `Text` | 0 | Rows with the file name, a status icon and a progress line. |
| `Picture` | 1 | Rows with an image preview of the file. |
| `PictureCard` | 2 | Items as picture cards of PictureCardSize; the trigger is a card of the same size. |
| `PictureCircle` | 3 | Items and trigger as in PictureCard, but round. |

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

### ScrollBarVisibility

| Member | Value | Summary |
| --- | --- | --- |
| `Disabled` | 0 | No scrollbars and no scrolling in this dimension. |
| `Auto` | 1 | The scrollbar should be visible only if there is more content than fits in the viewport. |
| `Hidden` | 2 | The scrollbar should never be visible. No space should ever be reserved for the scrollbar. |
| `Visible` | 3 | The scrollbar should always be visible. Space should always be reserved for the scrollbar. |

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
| `item` | semantic-item | T:AtomUI.Theme.Styling.UploadItemStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `list` | semantic-list | T:AtomUI.Theme.Styling.UploadListStyle | T:Avalonia.Controls.ItemsControl@12.2.1 | single |  |  |  |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
