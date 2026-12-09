# Mentions

> Multi-line text input that opens a list of candidates when one of the TriggerPrefix characters is typed. Picking a candidate inserts its text into the input. The candidates come from OptionsSource, filtered by the text typed after the trigger, or from OptionsAsyncLoader. Value holds the resulting plain text.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `AsyncLoadDebounce` | `TimeSpan` | TimeSpan.Zero | Time the control waits before it populates the candidate list after the list opened. A new request that arrives during the wait restarts it. The default, Zero, populates immediately. Negative values are rejected. |  |
| `AsyncLoadTimeout` | `TimeSpan` | TimeSpan.FromSeconds(10) | Time after which a load started through OptionsAsyncLoader is canceled. When it elapses, OptionsLoaded receives a result with the timeout status and the candidates stay unchanged. The default is 10 seconds. |  |
| `ClearIcon` | `PathIcon?` |  | Icon of the clear button that IsAllowClear shows. When it is null when the control initializes, the control uses a CloseCircleFilled icon. |  |
| `ContentLeftAddOn` | `object?` |  | Content shown in the add-on area at the left end of the input frame. The value is passed to the inner text area. |  |
| `ContentLeftAddOnTemplate` | `IDataTemplate?` |  | Template that presents ContentLeftAddOn. When it is null, the content is shown without a template. |  |
| `ContentRightAddOn` | `object?` |  | Content shown in the add-on area at the right end of the input frame. The value is passed to the inner text area. |  |
| `ContentRightAddOnTemplate` | `IDataTemplate?` |  | Template that presents ContentRightAddOn. When it is null, the content is shown without a template. |  |
| `DefaultValue` | `string?` |  | Text that becomes Value while Value is null when the control initializes. A change afterwards has no effect. |  |
| `DisplayCandidateCount` | `int` | 10 | Number of candidates the list shows before it scrolls. The popup is at most as high as this many candidate rows plus the popup padding. The default is 10. |  |
| `EmptyIndicator` | `object?` |  | Content shown in place of the candidate list when no candidate matches. The default theme does not read this value, so it takes effect only in a template that passes it on to the candidate list. |  |
| `EmptyIndicatorPadding` | `Thickness` |  | Padding around the empty indicator. The default theme does not read this value, so it takes effect only in a template that passes it on to the candidate list. |  |
| `EmptyIndicatorTemplate` | `IDataTemplate?` |  | Template that presents EmptyIndicator. The default theme does not read this value, so it takes effect only in a template that passes it on to the candidate list. |  |
| `Filter` | `IValueFilter?` |  | Decides whether a candidate matches the text typed after the trigger. It receives the candidate's filter text, see FilterValueSelector, and the typed text, which is never blank. When it is null, the control keeps a candidate when its filter text contains the typed text. The filter also runs over candidates that OptionsAsyncLoader loaded. |  |
| `FilterValueSelector` | `DefaultFilterValueSelector?` |  | Function that returns the text of a candidate that Filter matches against the typed text. When it is null, the control uses the first non-null of the option's Header, Value and Key. |  |
| `IsAllowClear` | `bool` |  | Shows a clear button in the suffix of the input frame while true. The value is passed to the inner text area. |  |
| `IsAutoFocus` | `bool` |  | Moves focus to the input area when the control is loaded. The focus call is posted to the dispatcher. |  |
| `IsAutoSize` | `bool` |  | Lets the height of the input area follow its text while true, within the bounds of MinLines and MaxLines. The value is passed to the inner text area. |  |
| `IsDropDownOpen` | `bool` |  | Whether the candidate list is open. Setting it to true opens the list with the candidates that match the current filter text. The control resets it when a candidate is inserted, the list is canceled, the window is deactivated or the control becomes invisible or disabled. While IsPopupPinnedOpen is true, setting it to false is undone. |  |
| `IsLoading` | `bool` |  | true while the control waits for candidates: from when Populating is raised or an asynchronous load starts until the load finished or the pending populate was canceled. Meanwhile the popup shows a loading indicator in place of the candidate list. |  |
| `IsMotionEnabled` | `bool` |  | Enables the motion of the inner text area and of the candidate list while true. The theme initializes the value from the Mentions EnableMotion token. |  |
| `IsPopupPinnedOpen` | `bool` |  | Keeps the candidate list open while true: closing is refused, so setting IsDropDownOpen to false restores the previous value, and the popup does not pass pointer input on its surface through to the text area. Changing the value to true opens the list when it is closed. The value is relayed to the popup. |  |
| `IsReadOnly` | `bool` |  | Makes the input read-only while true. The inner text area then cannot take focus, so tab navigation skips the input. |  |
| `IsShowEmptyIndicator` | `bool` | true | Whether the candidate list shows the empty indicator when no candidate matches; the default is true. The default theme does not read this value, so it takes effect only in a template that passes it on to the candidate list. |  |
| `Lines` | `int` | 2<br>1 | Number of text rows that sets the height of the input area while IsAutoSize is false. The value is passed to the inner text area. The default is 1. |  |
| `MaxLines` | `int` |  | Upper limit for the height of the input area in text rows; a value that is not positive leaves the height unlimited. The value is passed to the inner text area. |  |
| `MinLines` | `int` |  | Lower limit for the height of the input area in text rows; a smaller height counts as this many rows. The value is passed to the inner text area. |  |
| `OptionTemplate` | `IDataTemplate?` |  | Template that presents one candidate in the list; its data type is IMentionOption. The default theme supplies a template that shows the Header of the candidate as text. |  |
| `OptionsAsyncLoader` | `IMentionOptionsAsyncLoader?` |  | Loads the candidates for the text typed after the trigger. While it is set, the control asks it for the candidates instead of raising Populating, and a successful result replaces OptionsSource. A newer request, closing the list or detaching the control cancels a running load. |  |
| `OptionsSource` | `IEnumerable<IMentionOption>?` |  | The candidates that the control filters by the text typed after the trigger. The control caches the items when the value is assigned or the control is attached. A collection that implements INotifyCollectionChanged keeps the cache current; after any other collection changed its items, assign it again. null leaves the list without candidates. A successful load through OptionsAsyncLoader replaces the value. |  |
| `PlaceholderText` | `string?` |  | Text that the input area shows while it contains no text. The value is passed to the inner text area. |  |
| `Placement` | `MentionsPlacementMode` | MentionsPlacementMode.Bottom | Side of the trigger character's line at which the candidate list opens: Bottom places it below the line and Top above it. In both cases the left edge of the list aligns with the trigger character. The default is Bottom. |  |
| `ShouldUseOverlayPopup` | `bool` | true | Renders the candidate list in the overlay layer of the window while true, the default, so that no ancestor clips or covers it. false renders it inside the control's own visual tree. |  |
| `SizeType` | `CustomizableSizeType` |  | Size preset of the input area, for example Small, Middle or Large. The value is passed to the inner text area. |  |
| `Split` | `string?` |  | Text that is inserted after a picked candidate, for example a space. null inserts the candidate text alone. |  |
| `Status` | `InputControlStatus` |  | Status of the input frame, such as Error or Warning, which the inner text area shows in the color of its border. The value is passed to the inner text area. |  |
| `StyleVariant` | `InputControlStyleVariant` |  | Appearance of the input frame: Outlined, Filled or Borderless. The value is passed to the inner text area. |  |
| `TriggerPrefix` | `IList<string>?` |  | Characters that open the candidate list when one of them is typed, such as @ or #. The value is passed to the inner text area. When it is null when the control initializes, the control uses a list that contains only @. |  |
| `Value` | `string?` |  | The text of the input, with inserted candidates as plain text. The property binds two-way by default and receives data validation errors from its binding. While it is null when the control initializes, DefaultValue is assigned to it. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `CandidateTriggered` | `MentionCandidateTriggeredEventArgs` | No | Raised when a trigger character was typed in the text area, right before the control places and opens the candidate list. The arguments carry the trigger character. |
| `DropDownClosed` | `EventArgs` | No | Raised after the candidate list closed and a pending populate was canceled. |
| `DropDownClosing` | `CancelEventArgs` | Yes | Raised after IsDropDownOpen changed to false and before the candidate list closes. Cancelling the arguments keeps the list open and restores IsDropDownOpen. |
| `DropDownOpened` | `EventArgs` | No | Raised after the candidate list opened. Focus returns to the text area right after the event. |
| `DropDownOpening` | `CancelEventArgs` | Yes | Raised after IsDropDownOpen changed to true and before the candidate list opens. Cancelling the arguments keeps the list closed and restores IsDropDownOpen. |
| `OptionsLoaded` | `MentionOptionsLoadedEventArgs` | No | Raised with the outcome of each asynchronous load that was not superseded by a newer request, including a load that timed out or failed. It is raised before a successful result replaces OptionsSource; any other outcome leaves the candidates unchanged. |
| `Populated` | `MentionsPopulatedEventArgs` | No | Raised after the filtered candidates were given to the candidate list, at the end of PopulateComplete. IsLoading is false by then. The arguments carry the filtered candidates. |
| `Populating` | `MentionsPopulatingEventArgs` | Yes | Raised when the candidate list is about to be populated, which is when it opens and after the AsyncLoadDebounce delay, while OptionsAsyncLoader is null. IsLoading is true while the event is raised. A handler that cancels the arguments filters on its own and calls PopulateComplete to show the result; otherwise the control filters and raises Populated itself. |

### Methods

| Signature | Summary |
| --- | --- |
| `void PopulateComplete()` | Finishes a populate sequence: it filters OptionsSource with Filter and the text typed after the trigger, gives the result to the candidate list and raises Populated. The control calls it itself after Populating when that was not canceled, and after a successful asynchronous load. A handler that cancels Populating calls it after providing the candidates, for example through OptionsSource. |

### Inherited members

- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `TemplatedControl 12.2.1`: `Background`, `BackgroundSizing`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `FontFamily`, `FontFeatures`, `FontSize`, `FontStretch`, `FontStyle`, `FontVariations`, `FontWeight`, `Foreground`, `IsTemplateFocusTarget`, `LetterSpacing`, `Padding`, `Template`, `TemplateApplied`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

### MentionsPlacementMode

| Member | Value | Summary |
| --- | --- | --- |
| `Top` | 0 | The popup opens above the line that holds the trigger character. |
| `Bottom` | 1 | The popup opens below the line that holds the trigger character; this is the default of Placement. |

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

## Theming and Styling

### Pseudo-classes

- `:candidateopen` Set while the candidate popup of a Mentions is open; it follows IsDropDownOpen.
- `:disabled` 
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:pointerover` 

### Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `clear` | semantic-clear | T:AtomUI.Theme.Styling.MentionsClearStyle | T:Avalonia.Controls.Button@12.2.1 |  |  |  |  |  | `6.2.0` |
| `content` | semantic-content | T:AtomUI.Theme.Styling.MentionsContentStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `input` | semantic-textarea | T:AtomUI.Theme.Styling.MentionsInputStyle | T:Avalonia.Controls.Presenters.TextPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `placeholder` | semantic-placeholder | T:AtomUI.Theme.Styling.MentionsPlaceholderStyle | T:AtomUI.Desktop.Controls.TextBlock |  |  |  |  |  | `6.2.0` |
| `popup.list` | semantic-popup-list | T:AtomUI.Theme.Styling.MentionsPopupListStyle | T:AtomUI.Desktop.Controls.Primitives.CandidateList |  |  | ✓ |  |  | `6.2.0` |
| `popup.listItem` | semantic-popup-list-item | T:AtomUI.Theme.Styling.MentionsPopupListItemStyle | T:AtomUI.Desktop.Controls.Primitives.CandidateListItem | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.MentionsPopupRootStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ |  |  | `6.2.0` |
| `prefix` | semantic-prefix | T:AtomUI.Theme.Styling.MentionsPrefixStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
